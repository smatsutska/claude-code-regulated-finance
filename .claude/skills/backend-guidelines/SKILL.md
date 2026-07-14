---
name: backend-guidelines
description: Backend engineering rules that ENFORCE the architectural invariants (single write-path, audit, immutability, bitemporal, money-as-Decimal, optimistic locking, RLS/FLS, single validation registry) in FastAPI + SQLAlchemy + Celery + Postgres. Use for any backend service, repository, migration, worker, or API work.
---
# Backend enforcement rules (operational)

Full reference: `docs/backend-guidelines.md`. Each invariant is enforced at DB / runtime / static / test — not by discipline alone.

## Layering
api → services → domain → repositories → persistence. Domain imports no framework. Routers are thin. Enforced by import-linter in CI.

## Single write-path (R1)
All bitemporal writes go through `BitemporalRepository`. Enforce via:
- `before_flush` SQLAlchemy guard that raises if a bitemporal entity is new/dirty without an active repository unit-of-work context.
- architecture test forbidding session.add / raw SQL on bitemporal models outside `app/repositories`.

## Effective-dating & audit
- Update = close current row + insert new, one transaction. Calculations read master values via `as_of(date)` (competence date), never `is_current`.
- Audit event + field-level detail are emitted INSIDE the repository unit-of-work, same transaction. Because the write-path is single, you cannot write without auditing.

## Immutability (DB-enforced)
- Two DB roles: owner (migrations) vs app (runtime). App role has only INSERT/SELECT on audit_*/period_snapshot; BEFORE UPDATE/DELETE triggers raise. Soft delete = new Deleted event.

## Money
- `Numeric(p,s,asdecimal=True)`, Python Decimal, Pydantic condecimal at edges. Central rounding constant (Finance owns the policy — ask if unset). Ban `float` in domain via ruff/mypy/architecture test.

## Optimistic locking
- SQLAlchemy `version_id_col`; map StaleDataError → HTTP 409.

## RLS/FLS
- Per-request dependency runs `SET LOCAL app.user_id / app.role`; Postgres policies use current_setting; app connects with a non-BYPASSRLS role. Connection only via that dependency. FLS is configuration-driven per (field, role), default all-visible, applied centrally at serialization server-side (never hardcoded, never in client). Never return ORM models. See docs/role-matrix.md.

## Validation registry
- One registry in `app/validation`, reused by submit AND import. Architecture test forbids validation logic in api/workers.

## Transactions, async, batch
- One transaction per use-case; service owns it, repository does not commit; write+audit+validation atomic together.
- Async API + async SQLAlchemy; Celery workers sync; never block the event loop.
- Batch: idempotency key + staging + restartable; prepopulation skips open Drafts; late actuals on locked period → restatement.

## Errors & config
- Typed domain exceptions → 422 (validation), 409 (conflict), 403 (authz, audited), 404. No internal leaks.
- FX/rounding/SoD/thresholds are config, never hardcoded. Secrets via OpenBao/SOPS.

## Tests (no DB mocks for these)
- Testcontainers Postgres for temporal correctness, RLS, immutability. Unit tests for Decimal calculations. Contract tests for OpenAPI. Concurrency + idempotency tests.

## XLS export / import conventions

**Export:** always use `build_workbook(headers, rows, col_types=col_types)` (`app/core/excel.py`). Never stringify dates or Decimals — pass native Python objects. `col_types` tokens: `"text"` (`@`), `"date"` (`DD/MM/YYYY`), `"amount"` (`#,##0.00`, Decimal), `"integer"` (`#,##0`), `"numeric"` (`#,##0.0`), `"enum:v1,v2"` (text + DataValidation dropdown). Multi-sheet: 4-tuple `(sheet_name, headers, rows, col_types)` in `build_multi_sheet_workbook()`.

**Import:** openpyxl returns `datetime.datetime` for date-formatted cells. Always handle `isinstance(raw, datetime) → raw.date()` before the `isinstance(raw, str)` branch. Use `_parse_date()` from `_bulk_import.py` as reference.

**Upsert pattern:** import handlers lookup by natural key → `update()` if exists, `create()` if not. Pure INSERT is wrong and creates duplicates on re-import. `ImportResultResponse` tracks `inserted`, `updated`, `skipped`, `errors`.

## CI guardrails
import-linter (layers) · ruff+mypy (no float, types) · architecture tests (write-path, validation centralization, no is_current in calc) · before_flush guard · DB grants/triggers/RLS/version_id_col · Testcontainers.

## Pattern: server-side aggregates for paginated endpoints with dashboard KPIs

If a list endpoint is used by a UI that shows aggregate KPIs (totals, per-status counters, portfolio percentages) ABOVE a paginated list, the response schema **must** include aggregates computed over the whole dataset (no LIMIT/OFFSET):

```python
# Repository: 3 queries over the same base_stmt (same filter, no LIMIT)
# 1. COUNT + SUM su subquery
agg_src = base_stmt.subquery("agg_src")
agg = await session.execute(select(func.count().label("total"), func.sum(agg_src.c.amount).label("total_amount")))
# 2. GROUP BY status su subquery
sc_src = base_stmt.subquery("sc_src")
sc = await session.execute(select(sc_src.c.status, func.count()).group_by(sc_src.c.status))
# 3. Paginated rows
rows = await session.execute(base_stmt.order_by(...).limit(page_size).offset(...))
return rows, total, {"total_amount": ..., "status_counts": ..., "to_create_count": ...}

# Response schema: aggregate fields separate from pagination
class MyListResponse(BaseModel):
    items: list[MyItem]
    total: int
    page: int
    page_size: int
    # Aggregates over the whole dataset — always correct regardless of the page
    portfolio_amount_total: Decimal = Decimal("0")
    status_counts: dict[str, int] = {}
    to_create_count: int = 0
```

**FORBIDDEN anti-pattern (causes a silent bug for datasets > page_size):**
```typescript
// NEVER: compute KPIs from paginated items
const total = summary.items.reduce((s, i) => s + Number(i.amount), 0)
const draftCount = summary.items.filter(i => i.status === 'Draft').length
```

**When you change a repository method's return type**, find all consumers:
```bash
grep -rn "method_name" backend/ tests/
```
Update them ALL before committing. An un-updated consumer breaks silently.

## Backend pre-commit checklist

- [ ] All monetary fields: `Decimal` in Python, `NUMERIC(p,s)` in SQL — no `float()` or `int()` on money
- [ ] Date-range queries: include `or_(Model.valid_to.is_(None), Model.valid_to >= ref_date)`
- [ ] Non-GET endpoints on financial data or exports: `ctx.has_any(...)` present at the start of the handler
- [ ] No query in a loop — use `WHERE IN` (`get_active_batch`, `get_by_codes_current` methods) or `selectinload()`
- [ ] New list endpoint: paginated response with `page`, `page_size`, `total`
- [ ] External files/resources: errors wrapped in `HTTPException` with a diagnostic message (no raw `FileNotFoundError`)
