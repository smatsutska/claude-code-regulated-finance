---
description: Verify temporal reconstruction (as-of) correctness for an entity
argument-hint: [EntityName]
model: sonnet
---
Verify as-of reconstruction for: $ARGUMENTS

Use db-specialist + test-engineer:
1. Apply an effective-dated update; confirm both historical and current rows reconstruct via as-of query.
2. Confirm a monthly snapshot reproduces certified metrics without recomputing from mutable sources.
3. Confirm seeding by temporal cut (sys_from <= T) yields the target-date picture.
This is the Phase-0 gate — breadth work must not proceed until it passes.
