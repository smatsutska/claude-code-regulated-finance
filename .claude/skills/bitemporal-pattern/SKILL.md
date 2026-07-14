---
name: bitemporal-pattern
description: How to add and query bitemporal (effective-dated) entities in this project — the columns, the close+insert write pattern, the repository base, and as-of queries. Use whenever creating or modifying a bitemporal master/reference entity.
---
# Bitemporal pattern (effective-dating)

Neither Postgres nor SQLAlchemy provides native temporal tables here, so bitemporality is application-managed and centralized.

## Columns (every bitemporal entity)
- `valid_from date NOT NULL`, `valid_to date NULL` — business validity (day granularity).
- `sys_from timestamptz NOT NULL DEFAULT now()`, `sys_to timestamptz NULL` — transaction time.
- `is_current boolean NOT NULL` — fast current lookup.
- `row_version int NOT NULL` — optimistic locking.
- Money columns are `NUMERIC(p,s)`.

## Write = close + insert (NEVER update in place)
Inside one transaction:
1. Close the current row: set `sys_to = now()` (and `valid_to` if business validity ends).
2. Insert the new row with new values, `sys_from = now()`, `is_current = true`.
3. Emit audit_event + audit_detail.
All of this lives in the **repository base** in `app/repositories`. No other code writes these tables.

## Read
- Current: `WHERE is_current = true`.
- As-of T (transaction time): `sys_from <= :T AND (sys_to > :T OR sys_to IS NULL)`.
- Calculations: read the value valid at the line's **competence date** (valid-time), not the current value.

## Common trap: valid_to IS NULL (open-ended)

`valid_to IS NULL` means "valid forever". In SQL, `NULL >= ref_date` is `NULL` (false) —
so a `WHERE valid_to >= :d` query **silently excludes** all open-ended records.

```python
# ❌ WRONG — excludes all open-ended records (valid_to IS NULL)
.where(Model.valid_to >= ref_date)

# ✅ CORRECT
from sqlalchemy import or_
.where(or_(Model.valid_to.is_(None), Model.valid_to >= ref_date))
```

The same rule applies to `sys_to` in transaction-time as-of queries:
```python
.where(or_(Model.sys_to.is_(None), Model.sys_to > T))
```

**In the frontend**: the API type returns `valid_to: string | null`. Never compare directly:
```typescript
// ❌ WRONG — null >= "2026-06-19" is false in JS
const isEditable = lcr.valid_to >= today

// ✅ CORRECT — null = open-ended = still valid
const isEditable = lcr.valid_to == null || lcr.valid_to > today
```

## Range overlap — valid_from vs which endpoint to compare

When filtering entities active during a **date range** `[forecast_start, forecast_end]`, the correct condition is:

```python
# ✅ CORRECT — includes entities active at any point in the range
.where(
    Model.valid_from <= forecast_end,                          # started before the range ends
    or_(Model.valid_to.is_(None), Model.valid_to >= forecast_start),  # not expired before it begins
)
```

```python
# ❌ WRONG — excludes entities whose validity starts *inside* the range
.where(
    Model.valid_from <= forecast_start,   # ← uses start instead of end
    or_(Model.valid_to.is_(None), Model.valid_to >= forecast_start),
)
```

**Why it is a silent bug:** if a `ContractResource` has `valid_from = 2026-06-01` and the range is `[2026-05-31, 2026-07-11]`, the condition `2026-06-01 <= 2026-05-31` is false → the resource is excluded from the MME export even though it has June forecast hours visible on the Forecast page.

**Mnemonic rule:**
- `valid_from` is compared with `forecast_end` ("did it start before the period ends?")
- `valid_to` is compared with `forecast_start` ("is it still alive when the period begins?")

## Backdated changes
New row with `valid_from` in the past, `sys_from = now()`. Locked periods impacted → require restatement (see snapshot-restatement skill).

## Scope
Bitemporal: client, contract, cost_collector, resource, payroll, supplier, subcontractor_contract(_line), purchase_order, budget_cost, fx_rate, contract_resource.
