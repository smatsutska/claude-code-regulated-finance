---
name: scope-guard
description: Verify that the changed files are within the scope declared in .feature-scope. Run during development and before the PR.
---

# /scope-guard

Verify the current branch's scope discipline. Read `.feature-scope` and compare it against the files actually modified.

## Steps

### 1. Read .feature-scope

If the file does not exist:
```
WARN: .feature-scope not found.
Did you use /branch-start to create this branch?
If you already declared the scope, create .feature-scope manually (see CONTRIBUTING.md).
Proceeding without a declared scope — all files will be REVIEW.
```

Extract: `branch`, `description`, `allowed_paths`.

### 2. Get the files changed vs main

```bash
git diff --name-only main...HEAD
```

If the branch has no commits: use `git diff --name-only` (staged + unstaged).

### 3. Classify each file

For each file in the output:

**IN_SCOPE** if the path starts with one of the declared `allowed_paths`.

**ALWAYS_REVIEW** — mandatory flag regardless of the declared scope:
- `web/src/components/AppHeader.tsx`
- `web/src/theme.ts`
- `web/src/AppShell.tsx`
- `web/src/AppSidebar.tsx` (unless explicit chrome feature)
- `.claude/**` (unless explicit devops/agents feature)
- `backend/app/core/permissions.py`
- `backend/app/core/rls_context.py`

**OUT_OF_SCOPE** everything else not in `allowed_paths`.

### 4. Print the report

Format:

```
SCOPE GUARD — branch: <branch-name>
Declared scope: <allowed_paths>

IN_SCOPE (<n> files):
  ✓ web/src/pages/admin/users/UserImportDialog.tsx
  ✓ backend/app/services/user_account_service.py
  ...

ALWAYS_REVIEW (<n> files) — confirm with the lead:
  ⚠ web/src/components/AppHeader.tsx
  ...

OUT_OF_SCOPE (<n> files) — do NOT include in this PR:
  ✗ web/src/pages/admin/master-data/ClientsTab.tsx
  ✗ backend/app/repositories/client.py
  ...
```

If there are OUT_OF_SCOPE files, add:
```
To remove the out-of-scope files:
  git restore <file1> <file2> ...   # discard uncommitted changes
  git checkout main -- <file>       # restore the main version if already committed
```

If all files are IN_SCOPE: `✅ Clean scope — all files are within the declared perimeter.`
