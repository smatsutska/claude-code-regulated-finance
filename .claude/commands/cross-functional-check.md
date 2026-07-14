---
description: End-to-end data-consistency check for one WBS + period.
argument-hint: <wbs_code> <year> <month> [dl_user] [employee_user]
model: sonnet
---

Run the 7-step fail-fast consistency procedure in @.claude/skills/cross-functional-check/SKILL.md for the given WBS and period. Stop at the first FAIL and print the delta; accumulate WARNs and report them at the end.
