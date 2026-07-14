---
description: Add a rule to the shared validation registry with tests
argument-hint: [CODE category severity description]
model: sonnet
---
Add validation rule: $ARGUMENTS

Use the validation-engineer agent and @.claude/skills/validation-rules/SKILL.md:
- Register one rule (code, category, severity blocking|warning, message, predicate) in app/validation.
- Ensure it is exercised by BOTH submit and import paths (no duplication).
- Add unit tests: pass, blocking-fail, warning.
