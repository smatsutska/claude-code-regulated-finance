---
name: audit-immutability
description: How audit and immutability work — audit-on-save, append-only tables, DB grants and triggers. Use when implementing any state change or touching audit/snapshot tables.
---
# Audit & immutability

## Audit on save
Every state change emits, in the SAME transaction:
- `audit_event` (type, actor, timestamp with day + intra-day sequence, entity ref).
- one or more `audit_detail` (field, old value, new value). Sensitive fields may be masked.
Event types include: AutoCreated, Opened, Saved, Submitted, Approved, Rejected, Reopened, Locked, Deleted, Imported, Prepopulated, plus subcontractor-specific events.

## Immutability (defense in depth)
- The application connects with a DB role that has **only INSERT/SELECT** on `audit_*` and `period_snapshot` (no UPDATE/DELETE grant).
- `BEFORE UPDATE OR DELETE` triggers on those tables RAISE an exception.
- Corrections are done by reversal/restatement, never by editing history.
- Soft delete = a new `Deleted` event, not a mutation.

## Never
- Never write a service that changes state without auditing.
- Never grant UPDATE/DELETE on audit/snapshot to the app role.
