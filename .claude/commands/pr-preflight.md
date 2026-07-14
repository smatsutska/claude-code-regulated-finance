---
description: Fail-fast pre-PR gate: scope -> lint -> typecheck -> tests -> review.
model: sonnet
---

Execute the full pre-PR pipeline defined in @.claude/skills/pr-preflight/SKILL.md, in order, fail-fast. Every step must be green before opening or pushing. On the first failure, report it and ask whether to stop or continue.
