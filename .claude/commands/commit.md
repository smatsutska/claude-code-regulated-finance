---
description: Create a Conventional Commits message for staged changes
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git commit:*), Bash(git diff:*)
argument-hint: [optional message]
model: haiku
---
## Staged
!`git diff --cached --stat`

Create a Conventional Commits message (feat/fix/refactor/test/docs/chore). If $ARGUMENTS is given, use it as the summary. Confirm Definition of Done was met before committing.
