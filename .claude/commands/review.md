---
description: Run code review and security review on the current changes
allowed-tools: Read, Grep, Glob, Bash(git diff:*), Bash(git status:*)
model: sonnet
---
## Changes
!`git diff --stat`

Review the current changes:
1. Invoke the code-reviewer agent to enforce CLAUDE.md invariants.
2. Invoke the security-reviewer agent for RLS/FLS/SoD/audit/secrets.
Return a single prioritized findings list (blocking first) with file:line references.
