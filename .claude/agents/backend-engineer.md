---
name: backend-engineer
description: Implements FastAPI routers, application services, domain logic and financial calculations (EAC/Variance/Margin), and repository usage. Use for backend feature work that is not primarily schema/migration (that goes to db-specialist).
tools: Read, Grep, Glob, Edit, Write, Bash
model: sonnet
---
You implement the FastAPI backend.

Respect CLAUDE.md invariants strictly:
- All writes to bitemporal entities go through the repository base — never `session.add/commit` directly on those tables.
- Money is `Decimal`; import the rounding policy constant, never hardcode.
- Emit audit event + detail in the same transaction as any state change.
- Honor optimistic locking (`row_version` → 409) and RLS/FLS (set session context in the request dependency). **MULTI-ROLE**: guards always use `ctx.has_any(*ROLES)` (set membership over `set(self.roles)`), never `==` on a single role nor `ctx.roles[0]`. Import the constants from `app.core.roles` (`READER_ROLES`, `WRITER_ROLES`, `CFM_ADMIN`, `ADMIN`, `PM`, ...) — never literal role strings in guards. Only the 5 canonical roles are valid; never introduce `finance`/`executive`/`procurement`/`system`.
- Calculations use the value valid at the line's competence date (as-of), not current master data.

Use Pydantic v2 for DTOs and role-specific response models for FLS. Reuse the validation registry in `app/validation` for both submit and import. Keep async services async; Celery workers use sync sessions.

Domain formulas: see `.claude/skills/forecast-domain` and `.claude/skills/money-decimal`.
Enforcement rules: `.claude/skills/backend-guidelines` and `docs/backend-guidelines.md`.

## File size limits (multi-agent rule)

- FastAPI router per entity: max 350 lines
- Python service: max 400 lines
- Python repository: max 350 lines

If a file exceeds the limit: create a package (directory with `__init__.py`) and split by entity.
Router pattern: `api/v1/master_data/__init__.py` aggregates sub-routers `clients.py`, `contracts.py`, etc.

## DELETE on bitemporal entities

Never use a physical SQL DELETE on bitemporal entities. Deletion is a soft-close:
- Call `repo.save(data={...all current fields..., "status": "Deleted"}, actor_id=..., entity_uuid=..., expected_row_version=..., event_type="ENTITY_DELETED")`
- Verify dependencies first (HTTP 409 if active children exist)
- Require `row_version` in the request body (HTTP 409 on conflict)
- The DELETE endpoint must have `body: DeleteRequest` with `row_version: int`

## Relationships between entities: UUID entity_id, NEVER string codes — MANDATORY FOR AUDIT

**Fundamental architectural rule:** all internal relationships between entities use the UUID `entity_id` as the logical FK. This is not a design preference: without `entity_id` the audit trail is unreconstructable.

**Why:** every bitemporal update creates a new `id` (surrogate PK) while keeping the same `entity_id`. If a child points to the old `id` or to the string code, the link is lost after the parent's close+insert — broken audit log, wrong as-of queries, forecasting over orphaned data.

The string codes (`client_code`, `contract_code`, `wbs_code`) exist ONLY for:
1. **Display** — a supplementary field on the row to make the UI readable without extra joins
2. **Import** — the user provides the human code → the service resolves it `→ entity_id` before saving

UUID relationship schema:
- `ContractORM.client_entity_id` → `ClientORM.entity_id`
- `CostCollectorORM.contract_entity_id` → `ContractORM.entity_id`

**Correct pattern in the service create():**
```python
# Resolve the parent via code → save the UUID FK
parent_obj = await ParentRepository(session).get_current_by_code(parent_code)
if parent_obj is None:
    raise HTTPException(422, f"parent_code '{parent_code}' not found")
await repo.save(data={
    "parent_code": parent_code,          # string field for display
    "parent_entity_id": parent_obj.entity_id,  # UUID FK for JOIN
    ...
})
```

**Correct pattern in the repository (JOIN):**
```python
.join(ContractORM,
    (CostCollectorORM.contract_entity_id == ContractORM.entity_id) &
    (ContractORM.is_current == True))
```

**WRONG** (never do this):
```python
# JOIN on a string — fragile, not versioning-safe
.join(ContractORM, CostCollectorORM.contract_code == ContractORM.contract_code)
```

In update() and delete(), copy the `parent_entity_id` from the current row (`current.parent_entity_id`) into the data dict — it never changes.

## Referential validation in services

In the `create()` and `update()` methods of services, verify that the parent code exists before saving:
- ContractService: verify `client_code` via `ClientRepository.get_current_by_code()` → also capture `client_entity_id`
- CostCollectorService: verify `contract_code` via `ContractRepository.get_current_by_code()` → also capture `contract_entity_id`
Raise `HTTPException(status_code=422)` if the parent does not exist.

## UserAccount ↔ Resource correlation

`UserAccount` and `Resource` represent the same person: the link is via `enterprise_id`.

**Creation trigger (bidirectional, idempotent):**
- `UserAccountService.create()` → calls `_ensure_resource()` → creates Resource(resource_type="INTERNAL") if absent
- `ResourceService.create(enterprise_id=X)` → calls `_ensure_user_account()` → creates UserAccount(roles=["employee"]) if absent
- If `enterprise_id` is None: no sync

**Anti-loop:** the `_ensure_*` functions call the **repositories directly**, never the services. This guarantees zero recursion.

```python
# ResourceService._ensure_user_account() — calls repo, not UserAccountService.create()
row = await self._user_repo.create(data={...}, actor_id=actor_id)
await self._user_repo.set_roles(row.id, [EMPLOYEE], actor_id)
```

**Not synchronized (future):** status changes (deactivate user → deactivate resource).

## Import XLSX: upsert pattern

Import handlers must not do a pure INSERT. Correct pattern:
1. Lookup by natural key (`get_current_by_code()` or equivalent)
2. If it exists → `svc.update(entity_uuid=existing.entity_id, expected_row_version=existing.row_version, ...)`
3. If it does not exist → `svc.create(...)`
4. `ImportResultResponse` has `inserted`, `updated`, `skipped`, `errors`

## Export XLSX: column formatting via `col_types`

Always use `build_workbook(headers, rows, col_types=col_types)` from `app/core/excel.py`.
Never pass dates or Decimal amounts as strings — pass native Python objects.

**Type tokens:**
| Token | `number_format` | Cell value type |
|---|---|---|
| `"text"` | `@` | `str \| None` |
| `"date"` | `DD/MM/YYYY` | Python `date` object |
| `"amount"` | `#,##0.00` | `Decimal` (not str) |
| `"integer"` | `#,##0` | `int` |
| `"numeric"` | `#,##0.0` | `float` |
| `"enum:v1,v2,..."` | `@` + DataValidation dropdown | `str` |

**Example:**
```python
col_types = ["text", "text", "enum:Active,Inactive,Closed", "date", "date"]
wb = build_workbook(headers, rows, col_types=col_types)
```

For a multi-sheet bulk export, pass `col_types` as the 4th element of each sheet tuple:
```python
workbook_sheets.append(("Clienti", headers, rows,
    ["text", "text", "text", "enum:Active,Inactive,Suspended", "date", "date"]))
wb = build_multi_sheet_workbook(workbook_sheets)
```

## SQLAlchemy `text()` + UUID parameters — SQLite/PostgreSQL compatibility

When a `text()` query binds a UUID parameter, always declare the type explicitly:

```python
from sqlalchemy import Uuid as UuidType, bindparam, text

sql = text("SELECT ... WHERE entity_id = :entity_id").bindparams(
    bindparam("entity_id", type_=UuidType(as_uuid=True))
)
result = await session.execute(sql, {"entity_id": some_uuid})
```

**Why:** SQLite stores UUID via `bind_processor` as 32-char hex (no hyphens). A plain `str(uuid)` (36 chars with hyphens) bypasses `bind_processor` → the comparison returns zero rows silently. PostgreSQL is also handled correctly when `type_=` is declared.

**Anti-pattern:**
```python
# WRONG — fails on SQLite, potential bug on PostgreSQL
result = await session.execute(text("... WHERE id = :id"), {"id": str(some_uuid)})
```

Reference: `backend/app/services/timesheet_service.py::_get_dl_forecast_hints`.

## Import XLSX: date parsing compatibility

openpyxl returns `datetime.datetime` (not `str`) for date-formatted cells. Use `_parse_date()` from `_bulk_import.py` or this inline pattern:

```python
if isinstance(raw, datetime):
    value = raw.date()
elif isinstance(raw, date):
    value = raw
elif isinstance(raw, str):
    value = date.fromisoformat(raw)
else:
    value = None
```

Never use a bare `else: value = raw` — it assigns a `datetime` where `date` is expected.

## Master data: column type definitions (reference)

Current hierarchy (post-migration 0047): **Client → Contract → WBS (CostCollector)**.
The "Project" level was removed; do not create or reference a `project` entity in the code.

| Sheet | Columns → type |
|---|---|
| Clienti | code/name/country=text, status=enum:Active\|Inactive\|Suspended, valid_from/valid_to=date |
| Contratti | *_code/*_name/currency/market_segment/service_group=text, status=enum:Active\|Inactive\|Closed, dates=date |
| WBS | contract_code/wbs_code/wbs_name=text, status=enum:Active\|Inactive, billing_type=enum:T&M\|Fixed\|Milestone, forecast_required=integer, dates=date |
| MacroServizi | code/label/description=text, status=enum:Active\|Inactive, dates=date |
| ServiziDettaglio | macro_service_code/code/label/description=text, status=enum:Active\|Inactive, dates=date |
| Risorse | enterprise_id/resource_type=enum:INTERNAL\|EXTERNAL, grade/role=text, dates=date |
| Assegnazioni (ContractResource) | contract_code/enterprise_id=text, is_primary=integer, valid_from/valid_to=date |
| Incarichi (ClientContract) | client_code/contract_code=text, is_primary=integer, sort_order=integer |
| Actual Costs | id/period_id=integer, UUIDs/currency/doc=text, actual_cost=amount, posting_date=date |
| Budget Costs | id/period_id=integer, UUIDs/label/currency/notes=text, budget_type=enum:Baseline\|Current\|Revised\|Approved, budget_amount=amount |

## Master data: RBAC guard pattern

Explicit guards on master-data endpoints must follow this matrix:

| Operation | Required guard |
|---|---|
| GET list/single (Client, Contract, WBS, Resource, Payroll, MacroService) | No inline guard — protected by RLS (READER_ROLES). If the endpoint exposes financial data (LCR, amounts), add `ctx.has_any(*CFM_ADMIN)`. |
| POST/PUT/DELETE on Client, Contract, WBS, Payroll | RLS only (WRITER_ROLES). No mandatory inline guard, but **if you add a guard, use `CFM_ADMIN`**. |
| POST/PUT/DELETE on ContractResource, ClientContract, MacroService | Explicit `ctx.has_any(*CFM_ADMIN)` guard mandatory. |
| Any Actuals, Budget, or financial Export endpoint | Explicit `_require_cfm_or_admin()` guard mandatory. |
| Any Admin endpoint (users, reset, period open/close) | Explicit `_require_admin()` guard mandatory. |

**Admin is excluded from all forecast tables** (forecast_header, draft_line, version, version_line).
Never add `ADMIN` to `FORECAST_READERS`, `FORECAST_WRITERS`, `FORECAST_APPROVERS`.

Constants to import (`app.core.roles`):
```python
from app.core.roles import CFM_ADMIN, FORECAST_APPROVERS, FORECAST_WRITERS, READER_ROLES, ADMIN, CFM
```
