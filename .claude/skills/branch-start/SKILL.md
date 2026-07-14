---
name: branch-start
description: Start a new feature branch from a clean main. Pulls, creates the branch, writes .feature-scope. Invoke before any work on a feature.
---

# /branch-start

Start a development session correctly. Run the steps below in order and stop at the first problem.

## Steps

### 1. Verify a clean working tree

```bash
git status --porcelain
```

If the output is not empty: **STOP**. Print:
```
STOP: the working tree is not clean.
Modified or untracked files:
<file list>

Options:
  git stash          → set the changes aside and resume later
  git restore .      → WARNING: discards all local changes
  git add + commit   → commit first if the work is complete
```

Do not proceed until the user resolves it.

### 2. Make sure you are on main and update

```bash
git checkout main
git pull origin main
```

If `git pull` fails (e.g. conflicts, unreachable remote): **STOP** and show the error.

### 3. Ask for the feature description

Ask a single question:
```
What does this feature implement? (e.g. "XLSX user import", "hierarchical forecast-list filter")
Change type [feat/fix/refactor/docs/chore/ci]:
```

Derive the branch name in kebab-case: `<type>/<3-5-english-words>`
Examples: `feat/user-import-xlsx`, `fix/lcr-empty-state`, `docs/contributing-guide`

Show the proposed name and ask for confirmation before proceeding.

### 4. Create the branch

```bash
git checkout -b <branch-name>
```

### 5. Write .feature-scope (gitignored)

Create the `.feature-scope` file at the repo root with this content:

```
branch: <branch-name>
description: <description provided by the user>
type: <feat|fix|refactor|docs|chore|ci>
started: <ISO 8601 date, e.g. 2026-06-19>
allowed_paths:
  - <main directory, e.g. web/src/pages/admin/users/>
  - <second directory if needed>
# Add other paths here if the feature explicitly touches them
```

The `allowed_paths` must be the feature's specific paths, not the whole root.
Guidelines by type:
- Frontend admin feature: `web/src/pages/admin/<feature>/`, `web/src/api/`
- Backend feature: `backend/app/api/v1/<entity>/`, `backend/app/services/`, `backend/app/repositories/`
- Full-stack feature: both groups above
- Docs only: `docs/`

### 6. Print a summary

```
Branch created: <branch-name>
Declared scope: <allowed_paths>

You can start now. Remember:
  • Modify only files within the declared scope
  • Use /scope-guard to check during development
  • Use /pr-preflight before opening the PR
  • Conventional commit: <type>(scope): description
```
