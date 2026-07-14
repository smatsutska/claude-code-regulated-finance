---
description: Create a safe, reviewable Alembic migration
argument-hint: [short description]
allowed-tools: Bash(alembic:*), Read, Grep, Glob, Edit, Write
model: sonnet
---
Create an Alembic migration: $ARGUMENTS

Rules (db-specialist owns this):
- Reversible where possible; explicit data backfill if columns are added to bitemporal tables.
- Preserve immutability grants on audit/snapshot (no UPDATE/DELETE).
- Include/refresh RLS policies if the table is access-controlled.
Show the generated migration for review before applying.
