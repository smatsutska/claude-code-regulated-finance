---
name: snapshot-restatement
description: Monthly snapshot (hash-chained) and the non-destructive restatement workflow, plus as-of reconstruction and environment seeding by temporal cut. Use for period lock, restatement, or reconstruction features.
---
# Snapshot & restatement

## Snapshot at Period Lock
- Materialize the official version + frozen calculation context (payroll, FX, PO caps, budget, contract value, cost-collector validity) as an immutable `period_snapshot` row.
- Compute `row_hash` (SHA-256 of canonical payload) and store `prev_hash` → tamper-evident chain.
- A scheduled integrity job re-verifies the chain.

## Reconstruction
- Closed month: read the snapshot (O(1)).
- Arbitrary date: bitemporal as-of query.
- Seeding a test env to date T (e.g. Jan 2026): **temporal cut** — copy rows with `sys_from <= T` + restore the T snapshot. NOT event replay.

## Restatement (non-destructive)
1. Open at a checkpoint/point in time (authorized: Finance/Admin; reason mandatory, audited).
2. Apply adjustments as NEW rows (new transaction-time) — never edit history.
3. Re-freeze and recompute metrics.
4. Emit a restatement snapshot; keep the original. Views distinguish "as reported" vs "as restated".
- No destructive rollback of live state, ever.
