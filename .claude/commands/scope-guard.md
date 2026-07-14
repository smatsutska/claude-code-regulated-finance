---
description: Check branch scope discipline against .feature-scope before a PR.
argument-hint: [optional: base branch]
model: sonnet
---

Run the scope-discipline procedure defined in @.claude/skills/scope-guard/SKILL.md. Classify every changed file as IN_SCOPE / ALWAYS_REVIEW / OUT_OF_SCOPE and print the report. If any file is OUT_OF_SCOPE, stop and surface the git restore commands.
