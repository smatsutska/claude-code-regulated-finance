---
name: pr-preflight
description: Fail-fast pre-PR pipeline: scope → lint → typecheck → unit tests → generate gh pr create. Run before opening every PR.
---

# /pr-preflight

Full verification pipeline before opening a PR. Every step is fail-fast: if a check fails, report the problem and ask the user whether to continue or stop.

## Steps (in order)

### 1. Scope check

Run the same check as `/scope-guard`.

If there are **OUT_OF_SCOPE** files: **BLOCK**. Print the files and the `git restore` commands. Do not proceed without explicit user confirmation ("I reviewed them, these files are needed for this PR").

### 2. File count

```bash
git diff --name-only main...HEAD | wc -l
```

If > 20 files: **WARN** (does not block).
```
WARN: this PR touches <n> files. Large PRs are hard to review.
Consider splitting into smaller PRs if possible.
```

### 3. Conventional Commits

```bash
git log main...HEAD --format="%s"
```

For each line, verify the pattern: `^(feat|fix|refactor|docs|test|chore|perf|ci|build)(\(.+\))?: .+`

If a commit does not match: **WARN** (does not block, but list the invalid commits).

### 4. Ruff lint (backend)

Use the binary in the backend venv (not `uv run` — `uv` is not on the system PATH):

```powershell
cd backend; .\.venv\Scripts\ruff.exe check .
```

If errors: **BLOCK**. Show the errors and suggest `.\.venv\Scripts\ruff.exe check . --fix` for the auto-fixable ones.

### 5. Mypy (backend)

```powershell
cd backend; .\.venv\Scripts\mypy.exe app/
```

If errors: **BLOCK**. Show the first 20 errors.

### 6. TypeScript / build (frontend)

Only if there are modified files in `web/`:

```bash
cd web && npx tsc --noEmit
```

If errors: **BLOCK**.

```bash
cd web && npm run build
```

If errors: **BLOCK**.

### 7. Permission alignment

```bash
python check_permissions.py
```

If exit 1: **BLOCK**. A mismatch means the sidebar shows a link to a route that RouteGuard would block for the same role. Fix: align `access.ts` or `AppSidebar.tsx`.

### 8. Unit tests (backend)

```powershell
cd backend; .\.venv\Scripts\pytest.exe -m "not integration" -q --tb=short
```

If failures: **BLOCK**. Show the failed-test summary.

**Zero-skip policy:** If the result shows `n skipped` (non-zero), **BLOCK**. Tests marked with `skipif(condition)` outside the `tests/integration/` folder must instead get `@pytest.mark.integration` to be excluded from the nominal run, not skipped. Investigate the reason for the skip and fix it.

### 8b. Regression check on APIs with multiple consumers

If the PR changes:
- An API endpoint (`/forecast/summary`, `/master-data/...`, or any endpoint used by >1 page/component)
- The return type of a repository method or service method
- The schema of a DTO/Pydantic response

then it is **MANDATORY** to verify that ALL consumers are updated:

```bash
# Find every consumer of the changed endpoint or function
grep -rn "getForecastSummary\|list_summary_paginated\|<function-name>" backend/ web/src/
```

For each consumer found:
- Backend: verify the return-value unpacking is correct (no `rows, total = ...` if it now returns 3 values)
- Frontend: verify the TypeScript check — are the new fields used? If a field was added to the schema but no component uses it, that may be an un-updated consumer.
- Tests: every consumer must have at least one test covering the new-fields behavior.

If a consumer was not updated: **BLOCK**.

### 8c. Scalability check

If the PR introduces or changes aggregate calculations (totals, counts, percentages) over a list:

Answer: "Is this calculation correct for 5000+ WBS and 30k forecast lines?" If it runs client-side over paginated `response.items` → **BLOCK** (unacceptable band-aid). The calculation must run server-side without LIMIT/OFFSET.

Forbidden anti-patterns that must block the preflight:
- `items.reduce(...)` for portfolio KPIs
- `items.filter(...).length` for status counters
- `page_size=9999` or any attempt to "bring everything to the frontend"

### 9. Generate the PR description and gh command

Collect:
- Branch title (from the branch name, e.g. `feat/user-import-xlsx` → "feat(users): add multi-sheet xlsx import")
- Commit list: `git log main...HEAD --format="- %s"`
- Files changed, grouped by area (backend / frontend / docs / infra)

Print:

```
✅ Pre-flight complete — all checks OK.

Run this command to open the PR:

gh pr create \
  --title "<conventional-commit-title>" \
  --body "$(cat <<'BODY'
## What this PR does
<feature description>

## Changed files — are they all within the feature scope?
- [x] Yes, verified with /pr-preflight

## Checklist
- [x] No out-of-scope files
- [x] Conventional commit
- [ ] No float for money, no hardcoded rounding
- [ ] RLS not bypassed; audit event emitted if writing data
- [ ] Tests updated or new tests added
- [ ] If migrations: scripts/db_preflight.py run
BODY
)"
```

If one or more steps were WARN (not BLOCK): add a final note listing the warnings to evaluate.
