---
description: Verify audit-on-save and immutability invariants hold
model: sonnet
---
Verify audit & immutability:
1. Every state-changing service emits audit_event + audit_detail in the same transaction.
2. The app DB role has no UPDATE/DELETE grant on audit_* and period_snapshot; triggers block mutation.
3. Soft delete is a new Deleted event, never a mutation.
Report any path that changes state without auditing, or any mutable audit/snapshot access.
