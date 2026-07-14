---
description: Plan a feature and produce a delegation map across the specialist subagents
argument-hint: [feature-id or description]
model: opus
---
Plan the feature: $ARGUMENTS

1. Look it up in @docs/feature-list.md and locate its roadmap phase in @docs/04-roadmap.md.
2. Restate goal + acceptance criteria + close-critical relevance.
3. Decompose into vertical slices (DB → API → UI) plus a temporal-correctness test.
4. Produce a delegation map (which subagent owns each slice) and the execution order.
5. List prerequisites and any unset policy (FX/rounding/SoD) that must be resolved first.

Use the orchestrator agent. Do not write production code in this step.
