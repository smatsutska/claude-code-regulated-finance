---
description: Scaffold a new bitemporal entity following the project pattern
argument-hint: [EntityName]
model: sonnet
---
Create a new bitemporal entity: $ARGUMENTS

Use the db-specialist agent and follow @.claude/skills/bitemporal-pattern/SKILL.md exactly:
1. SQLAlchemy model with valid_from/valid_to, sys_from/sys_to, is_current, row_version; money as NUMERIC.
2. Alembic migration including indexes ((id, sys_from, sys_to), is_current) and the RLS policy.
3. Repository extending the bitemporal base (effective-dating close+insert) — no raw writes.
4. As-of query helper.
5. Temporal-correctness test (Testcontainers).
Report the as-of implications and any partitioning needs.
