# CLAUDE.md — Project Cost Forecasting

Internal monthly **project cost forecasting** system. ~100 PMs, 300–500 projects/month.
This file is read by every Claude Code session and subagent. Treat the **invariants** below as non-negotiable.

The `code-reviewer` and `security-reviewer` agents ENFORCE these invariants — they reference this file as the single source of truth rather than restating it. When an invariant changes, change it here.

## Stack (decided)
- Frontend: **React + TypeScript + Vite**, TanStack Query, react-data-grid (entry grid), ECharts (dashboards), MUI.
- Backend: **Python 3.12+ + FastAPI** (async), SQLAlchemy 2.0 (ORM current-state + Core for as-of/reporting), Alembic, Pydantic v2.
- Async/batch: **Celery + Redis**.
- Database: **PostgreSQL 18** (native RLS, NUMERIC, partitioning, range types).
- Auth: OIDC (corporate IdP / Keycloak). Excel I/O: openpyxl (server-side).
- Everything **free/open-source only**. IaC: OpenTofu. Secrets: OpenBao/SOPS.

## Quick Rules — check before every PR

1. **Never float**: Python uses `Decimal`, Postgres `NUMERIC`. Frontend: `fmtEur / fmtFx / fmtHours / fmtPct` from `web/src/utils/formatters.ts`. Never `.toFixed()` or a locale `Intl.NumberFormat`.
2. **Always i18n**: every visible label uses `const { t } = useTranslation()`. Never hardcode IT/EN strings in JSX — titles, buttons, placeholders, snackbars, errors.
3. **Role guard on export/admin**: endpoints that return financial data or files require `ctx.has_any(*CFM_ADMIN)` at the start of the handler. The RLS session alone is not enough.
4. **No N+1**: never `await repo.get_x()` inside a `for` loop. Use batch methods (`WHERE IN`, `selectinload()`).
5. **NULL valid_to + range overlap**: open-ended dates have `valid_to IS NULL`. To check whether an entity is active during a range `[start, end]` use **both** conditions: `valid_from <= end AND (valid_to IS NULL OR valid_to >= start)`. **Anti-pattern**: `valid_from <= start` excludes entities that start *inside* the range (bug: resources added to the project after forecast_start don't appear in the export even though they have hours in those months).
6. **SCCR actuals — cutoff and Produzione semantics**: the actuals month (= `forecast_month - 1`) is called **Produzione** and **never has SCCR actuals**. Display and EAC rules:
   - Months BEFORE the actuals month (`period_date < cutoff`): use SCCR actuals; if absent, fall back to forecast.
   - The actuals month + future months (`period_date >= cutoff`): use ONLY `forecast_cost / forecast_revenue` — **never** `actual_cost / actual_revenue`.
   - The "Produzione" box in the WBS Report = `forecast_cost / forecast_revenue` of the actuals month. Anti-pattern: reading `actual_cost` for that month → always 0.
   - EAC CTD = Σ actuals (or forecast if absent) for months with `ord < actualsOrdinal - 1`; EAC Forecast = Σ forecast for months with `ord >= actualsOrdinal - 1`. **Anti-pattern**: using `ord < actualsOrdinal` as the boundary → the actuals month lands in CTD with value 0.
   - SCCR query: every `ScrActualsLineORM` in a KPI/report must filter `period_date < actuals_cutoff_date(year, month)` (helper in `backend/app/core/period_utils.py`). **Anti-pattern**: `ScrActualsLineORM` without a `period_date` filter, or `period_id == header.period_id`.
   - Forecast query for EAC/Remaining: `ForecastVersionLineORM` and `ForecastRevenueLineORM` must be filtered to lines with `period.period_start_date >= cutoff` (INNER JOIN on PeriodORM) so months already covered by CTD actuals are not double-counted. **Anti-pattern**: `SUM(ForecastVersionLineORM.forecast_cost)` over all months of the forecast round without a period filter → EAC inflated by the Jan–Jun value (double count).
   - Exceptions allowed without an SCCR filter: the admin SCCR list view (`GET /sccr-actuals`), the anti-delete WBS guard, and `aggregate_by_contract` without a period scope.
7. **Pagination is mandatory**: a dropdown with >200 items → server-side Autocomplete, never a `<Select>` that loads everything.
8. **Mapping table before FK**: before `ALTER TABLE t ADD COLUMN x_id INT NULL FK`, assess whether the relationship is or will become M:N. If so, use a dedicated mapping table (not bitemporal, with `UNIQUE(a_id, b_id)`, `is_primary`, `sort_order`). Use a direct FK only for mandatory, structurally stable 1:1 relationships.
9. **Tombstone invisible in lists**: deleted entities use `status='Deleted'` (bitemporal tombstone). Every `list_paginated()` and `count_filtered()` must filter `status != 'Deleted'`. Tombstones must never appear in list UIs — not with enabled actions, not as grayed-out rows. `RowActions` is disabled only if a tombstone appears by mistake (with `disabledReason`).
10. **Hierarchical filter propagation via JOIN**: a filter applied at the parent level (e.g. `client_codes`) must propagate automatically to child tabs through a SQL JOIN in the repository — not through frontend resolution. Pattern: `ContractRepository.list_paginated(client_codes=...)` JOINs `ClientORM`; `CostCollectorRepository.list_paginated(contract_codes=..., client_codes=...)` JOINs `ContractORM`. The frontend passes all available levels (`clientCodes`, `contractCodes`) as optional params — the backend applies only the non-None ones.
11. **Server-side combobox — correct API**: every searching `Autocomplete` uses `listXxxPaginated(1, 50, q)` + `.items`. **Never** flat `searchXxx` functions, a `?limit=N` param (ignored by the backend), or `apiFetch<EntityRow[]>` — the backend always returns `PageResponse<T>`. Canonical references: `HierarchyFilterPanel.tsx` (WBS combobox), `web/src/pages/mme/hooks.ts::useWbsOptions`.
12. **Filters — 3 separate tiers (decided 2026-06-23)**: admin pages with a paginated table have **three distinct mechanisms** that must never be mixed:
    - **Filter section** (`HierarchyFilterPanel` / filter bar): heavy filters (hierarchy, global status). Fires **only on the "Filtra" click** → calls the API. Never auto-apply on change. Enters the `queryKey`.
    - **Column filters** (inline TextField **inside the header `<TableCell>`**): filter only the in-page data, client-side over `pageData.items`. **Never call the API. Never enter the `queryKey`.** Pattern: `visible = allRows.filter(...)`. Canonical implementation: `CostCollectorsTab` (`colFilters` Record), `ContractResourcesTab`. **Forbidden anti-pattern**: putting column filters in a separate bar above the table, or including them in the queryKey.
    - **Combobox API**: `listXxxPaginated(1, 50, q)` + `.items` — separate from the table APIs; they share neither queryKey nor fetch function (see rule 11).
13. **`/pr-preflight` mandatory before every push**: run `/pr-preflight` before any `git push` to main — not only before opening a PR. It covers lint → typecheck → unit tests → code-review agent. It cannot be replaced by a manual list of agents. The `code-reviewer` agent must run over **all new files** introduced by the feature, not only the modified ones.
14. **Agent scope — don't confuse roles**: `validation-engineer` owns exclusively the validation registry in `app/validation` (SYN/REF/TMP/… categories) — **it is not a code reviewer**. For code-quality review use `code-reviewer`. For RLS/auth security use `security-reviewer`. Using the wrong agent is equivalent to having no review.
15. **PageHelper mandatory on every new user-facing page**: every page that exposes data or actions to a business user must have `<PageHelper defaultOpen={false}>` with contextual guidance in IT and EN. i18n keys go in the correct thematic module (`web/src/i18n/translations/`). Exceptions: error-only pages (403, 404), login, personal. Reference: `web/src/components/PageHelper.tsx`.
16. **Unified notification system — `useToast` + `<AppToast />`**: never use an inline `<Snackbar>` in components. Always use `const { toast, showToast, clearToast } = useToast()` + `<AppToast toast={toast} onClose={clearToast} />`. Duration rule: `error` → persistent until manually closed (`null`), `warning` → 6s, `success` → 3s, `info` → 4s. API mutation errors: `showToast(t('common.saveError'), 'error')` as fallback — never expose raw `e.message` to a business user. **Exception — structured validation errors (HTTP 422)**: use `ApiError` from `web/src/api/client.ts` which carries `detail.errors`; show blocking messages in an inline `<Alert severity="error">` (not a toast), dismissible by the user or cleared on a successful save. `showToast(t('common.saveError'), 'error')` remains the fallback for non-422 errors.
17. **Complete form validation — no silent blocking**: every required field in a data-entry drawer/dialog must have: `required` prop (MUI asterisk), `error={!!errors.field}` (red border), `helperText={errors.field}` (error text below the field). For Autocomplete, bind in `renderInput`. Validation must run real-time in `onChange`, not only on submit. The Save button may be disabled only IF the error is already visible — never silently disabled without a message. Reference pattern: `web/src/pages/mme/MmeHeaderForm.tsx`.
18. **Mypy — mandatory patterns to avoid error accumulation**: every new handler/service must follow:
   - **Import errors**: `ImportRowError(row=i, field="...", message="...", sheet="sheet_name")` from `app.api.schemas.master_data` — never a raw `dict`. The `sheet` field is mandatory in multi-sheet bulk imports. Wrap to multiline if >130 chars.
   - **ORM class attr**: `orm_class: type[Any]` in the repository base — never `type` or `type[object]`.
   - **Validation severity**: `severity: ClassVar[Literal["blocking", "warning"]] = "blocking"` with `from typing import ClassVar, Literal`.
   - **SQLAlchemy stub gap**: `# type: ignore[attr-defined]` for `.rowcount` and other ORM attributes not in stubs — **never** `[union-attr]` (that is for `Optional[X].attr`).
   - **XLS rows**: annotate `rows: list[list[Any]]` **only on the first** declaration; do not re-annotate on reassignments.
   - **Heterogeneous dicts**: `dict[str, Any]` — never `dict[str, object]` (indexing returns `object`, which is not assignable).
   - **Reused ORM variables**: rename (`existing_client`, `existing_contract`…) instead of reassigning the same variable to different types.
19. **Single source of truth for forecast statuses**: statuses live ONLY in `web/src/utils/forecastStatusColors.ts` (frontend, `STATUS_ORDER as const`) and `backend/app/core/constants.py` (backend, `ForecastStatus = Literal[...]`). `FORECAST_STATUSES` in `types.ts` imports from `forecastStatusColors.ts`; it does not redefine. **Anti-pattern**: a duplicated string array in a second file — causes silent bugs when a new status is added.
20. **Irreversible-action copy verified against the state machine**: every confirm dialog, toast, or helper text describing a state transition must name the destination state explicitly (`Frozen`, `Locked`, etc.) and it must match what `forecast_service.py` does. **Anti-pattern**: inferring the destination state from the action name (e.g. "Freeze → Locked" was wrong — Freeze leads to `Frozen`, not `Locked`). Before writing the text, read the service and verify the real transition.
21. **FEATURE.md for features with implicit cross-layer contracts**: create a `FEATURE.md` in the feature's entry-point folder when at least one is true: (a) it has XLS columns with fixed names; (b) it has a state machine with transitions and guards; (c) it changes a DTO shared across >2 endpoints; (d) it is consumed by >1 agent/session without the code being self-explanatory. FEATURE.md covers both BE and FE — do not duplicate it per layer. Do not put: logic already in CLAUDE.md, implementation details, or progress status (→ `docs/feature-list.md`).
22. **SQLAlchemy `text()` + UUID — `bindparam` with an explicit type is mandatory**: in every `text()` query that passes a UUID as a parameter, always declare the type explicitly: `sql = text("... WHERE id = :id").bindparams(bindparam("id", type_=UuidType(as_uuid=True)))`. A `str(uuid)` passed directly bypasses the `bind_processor` → on SQLite the comparison fails silently (32-char hex vs 36-char with hyphens) → zero rows returned. PostgreSQL handles both, but the explicit type is more robust. **Exception**: ORM queries (not `text()`) — conversion is automatic. Imports: `from sqlalchemy import Uuid as UuidType, bindparam, text`.
23. **Carry-forward between periods — ask before assuming**: any task that copies forecast lines from one period to the next has more implicit contracts than are visible. Before writing code, ask explicitly: (a) which source per status (draft lines vs version snapshot)?; (b) how to handle cost — recompute with `CostEngine` or raw value? manual overrides (`is_cost_override`) respected?; (c) which fields to copy — including `macro_service_entity_id`, `service_item_entity_id`?; (d) which `period_id` filter for the actuals month?; (e) duplicate rows for the same resource (different macro/service) — all preserved?; (f) which tabs (Payroll, Costs, Subco, Revenue, Billing)? **Anti-pattern**: hardcoding `forecast_cost=Decimal("0")` → EAC = 0 in the list; omitting `macro_service_entity_id`/`service_item_entity_id` → classification rows silently lost.
24. **`date.today()` only for audit and filenames — `ctx.reference_date` for everything else**: in the PCF system the "current date" for business logic is the **first day of the actuals month** (`ctx.reference_date` = `actuals_cutoff_date(current_fc.year, current_fc.month)`), **not** the calendar date. `date.today()` is acceptable ONLY for: audit timestamps (`created_at`, `opened_at`, `closed_at`, `locked_at`, `occurred_at`), export filenames, and the bootstrap fallback in `get_reference_date()` (no `PeriodORM.is_current_forecast=True`). Use `ctx.reference_date` for: default `valid_from` on MDM entities created without an explicit date; bitemporal filters on DL/MSL assignments (`valid_from ≤ ref`, `valid_to ≥ ref`); default month-navigation UX (timesheet, report); LCR/FX lookup for cost calculation; any "current date" that affects business results. **If in doubt: ask, don't assume** — using `date.today()` instead of `reference_date` produces wrong data for every session where the calendar and the actuals month diverge. Helper: `get_reference_date(session)` in `app/core/period_utils.py` (async, for code without ctx). Documented exception: `admin_service.py::seed_demo` (bootstrap). Anti-pattern: `date.today()` in an MDM handler, forecast service, or DL/MSL eligibility query.
25. **Celery + RLS — `set_rls_gucs` mandatory on Postgres**: `set_rls_context` is NOT sufficient in Celery tasks on PostgreSQL. Every Celery task that opens a DB session must call **both**:
   ```python
   token = set_rls_context(RLSContext(user_id=actor_id, roles=[...]))
   await set_rls_gucs(session, actor_id, [...])   # ← mandatory on Postgres
   ```
   `set_rls_context` sets only the Python ContextVar (used by the FastAPI middleware). The PostgreSQL RLS policy reads `current_setting('app.roles', true)`, which is empty if `set_rls_gucs` is not called → INSERT/SELECT silently blocked on Postgres, invisible on SQLite. `set_rls_gucs` must be called after `async with session.begin()`, before any ORM operation. Import: `from app.core.database import get_session_factory, set_rls_gucs`. Canonical references: `backend/app/workers/prepopulate.py` lines 529-539, `force_freeze.py` lines 24-34.
26. **Migration stamp drift — don't trust `alembic current`**: in production, migrations are sometimes stamped manually (to unblock a deploy after an error) without running the real DDL. A green `alembic current` does not guarantee the DDL was applied. Always verify with `\d <table>` via superuser psql after a remote deploy. If a migration must be applied manually after a stamp, use `sudo -u postgres psql -d forecast` (superuser, bypasses RLS) — never the app user. See `docs/deployment/migration-known-issues.md` for the known cases.

## Architecture invariants — DO NOT violate
1. **Single write-path.** All writes to bitemporal entities go through the bitemporal repository base (`app/repositories`). No raw `INSERT/UPDATE/DELETE` and no direct ORM `session.add/commit` on those tables elsewhere. (Risk R1.)
2. **Money is Decimal, never float.** Python `Decimal`, Postgres `NUMERIC(p,s)`. Rounding policy is a config constant — never hardcode, never guess. (ADR-006.)
3. **Audit on every save.** Every state change emits one `audit_event` + field-level `audit_detail`, inside the same transaction as the change.
4. **Immutability is enforced at the DB.** `audit_*` and `period_snapshot` are append-only: the app DB role has **no UPDATE/DELETE grant** on them; triggers block mutation. Corrections happen by reversal/restatement, never by editing history.
5. **Bitemporal effective-dating.** "Update" = close current row (`valid_to`/`sys_to`) + insert new row, in one transaction. Reads that need history use as-of queries (`sys_from <= T AND (sys_to > T OR sys_to IS NULL)`). Calculations read the value valid at the line's competence date, not the current value.
6. **Optimistic locking** via `row_version`; conflict → HTTP 409.
7. **RLS/FLS always on.** Per-request, set Postgres session GUCs (`app.user_id`, `app.roles`); never bypass. Field-level masking via role-specific Pydantic response models.
8. **One validation registry.** The 17 validation categories live in `app/validation` and are reused by both import and submit. Never duplicate a rule in the UI or batch path.
9. **RLS employee-self: use `person_id`, never `enterprise_id`.** The `*_employee_self` policies on `resource`, `contract_resource`, `cost_collector` and child tables must filter on `resource.person_id = current_setting('app.user_id', true)`. `enterprise_id` is nullable (SAP sync) and may be NULL → the employee would not see their own data. `person_id` is NOT NULL and coincides with the enterprise_id used for login. Canonical pattern: `WHERE r.person_id = current_setting('app.user_id', true) AND r.is_current = true LIMIT 1`. Every migration that drops or recreates tables with employee-self policies must recreate them with `person_id`.
10. **RLS — a missing policy is always silent.** FORCE ROW LEVEL SECURITY denies any access without an explicit policy: SELECT returns 0 rows (no error), INSERT/UPDATE raises `InsufficientPrivilege`. `COALESCE(SUM(...), 0)` fully masks SELECT gaps → KPIs/reports show zeros instead of real data. **Anti-pattern**: testing only locally (SQLite has no RLS). **Mandatory audit**: after every batch of RLS migrations, run `db_preflight.py` on the Postgres server and verify that the application gate and the RLS ARRAY policy include exactly the same roles.

## Performance & Scalability invariants — DO NOT violate (ADR-007)

Production datasets: ~1000 users, 5000+ projects, 30k forecast lines/month. These invariants are **load-bearing**:

1. **No N+1 queries.** Never call a query in a loop. Use:
   - `WHERE IN (...)` for batch lookups: `await repo.get_by_codes_current([code1, code2, ...])`
   - ORM `selectinload()` / `joinedload()` for relationships
   - Bulk methods instead of sequential calls
   - **Anti-pattern**: `for code in codes: get_current_by_code(code)` ❌
2. **Server-side pagination on all list endpoints.** Every list API response is paginated with `page`, `page_size`, `total`, `sort_by`, `sort_dir`, filters.
   - Default page_size: 50. Max: 200 (enforced in the Query validator).
   - Frontend respects the pagination querystring; never loads the entire dataset.
   - Filtering (LIKE search, status, role) happens server-side, not client-side.
   - **Anti-pattern**: Frontend loads all 1000 users, filters on keystroke ❌
3. **Composite indexes on lookup tables.** Master data (Client, Contract, Cost Collector, Resource) have indexes on `(code, is_current)` or `(person_id, is_current)`.
   - Enables fast lookups in imports and get-current patterns.
   - Verify with `EXPLAIN ANALYZE` — target: Index Scan, not Seq Scan.
4. **Batch import strategy.** Imports prefetch all master data codes upfront before processing rows.
   - Extract all unique codes from the entire import file → single bulk query per entity type.
   - Build in-memory maps (dict[code, entity]).
   - Session-scoped cache for repeated lookups.
   - **Anti-pattern**: Cascading lookups in nested loops per row ❌
5. **Database queries are the foundation.** Optimize layers in order: Database → API/Service → Frontend.
   - Never add a Redis cache before fixing DB queries (band-aid).
   - Measure before and after: query count, response time, memory usage.
   - See `.claude/skills/senior-review-performance/SKILL.md` for the methodology.

## Deploy invariants — DO NOT skip

**The production DB is touched by external parties (DBAs, partners, restores) without notice.** Never assume the deployed DB matches the repo's expected state.

1. **Always run `scripts/db_preflight.py` before any remote deploy AND after any external intervention on prod.** Exit 0 = safe to deploy. Exit 1 = DO NOT deploy, investigate first. Runbook: `docs/deployment/db-preflight.md`.
2. **Preflight is the source of truth on drift**, not the migration history. The 6 prod tables found with `relrowsecurity=false` on 2026-06-16 had ALL migrations applied — `alembic current` was green. RLS had been manually disabled out-of-band.
3. **A green preflight is a deploy gate, not a courtesy.** If a check fails and you deploy anyway, the new policies you add won't be enforced on the drifted tables — you ship a privacy leak you can't see in dev (SQLite has no RLS).
4. **After any manual SQL on prod**, re-run the preflight. Append-only thinking applies to deploy state too: don't rely on the memory of "I ran `ALTER TABLE … ENABLE RLS`", verify.

## Repo layout
- `backend/app/{api,core,domain,repositories,validation,services,workers,reporting,migrations}`
- `web/src` — React SPA; API client generated from the FastAPI OpenAPI.
- `docs/` — PRD, requirements addendum, architecture, roadmap, tech stack, feature list, planning.
- `.claude/{agents,commands,skills}` — multi-agent dev setup. Conventions: `.claude/CONVENTIONS.md`.

## Frontend UI/UX baseline — DO NOT REVERT

The current `web/` directory in this repository is the official frontend UI/UX baseline.

This frontend was intentionally replaced with a newer UI/UX implementation. Treat the current files in `web/` as the source of truth for all future frontend work.

Do not revert the frontend to any previous Claude-generated layout, previous plain Material UI style, or older frontend implementation.

This project may receive newer original frontend versions in the future. When that happens, merge their functional/API changes into the current `web/` baseline without losing the current UI/UX.

Backend, database, infrastructure, domain rules, audit, RLS/FLS, bitemporal logic, Decimal/money rules and architecture invariants must remain unchanged unless explicitly requested.

### Frontend scope

For frontend tasks:
- Work inside `web/` unless explicitly instructed otherwise.
- Preserve the current UI/UX baseline.
- Reuse the existing theme, layout, components, pages, dialogs, drawers, cards, tables and button styles.
- Do not replace current styled components with older original components.
- Do not regenerate the previous UI.
- Do not remove current responsive behavior, light/dark mode support, IT/EN translation support, or EUR/USD currency support.
- Do not remove existing API fields, types or endpoints.

### Current frontend visual direction

Modern enterprise SaaS UI/UX; light mode with a blue / cyan / teal visual identity; dark mode with a dark neon purple / blue identity; responsive desktop/tablet/mobile layouts; modern sidebar and topbar; soft cards with subtle borders and elevation; styled tables and sub-tables; action buttons with differentiated semantic colors and a soft elevated side-shadow; improved Rolling Forecast grid layout; shared formatting utilities; shared language and currency contexts.

### Frontend rules

When adding or changing frontend functionality:
- Preserve the current visual style; use existing theme tokens and shared styles before adding new local styles.
- All new pages must support both light and dark mode.
- All visible texts must support Italian and English; do not leave hardcoded IT/EN labels in JSX. Add translations for titles, labels, placeholders, tooltips, buttons, empty states, validation messages, errors and toasts.
- All monetary values must support EUR/USD display.
- Do not hardcode `€`, `$`, `EUR` or `USD` in JSX; use the existing currency conversion and formatter helpers.
- All new tables must follow the current table styling; wide tables must provide horizontal scrolling; mobile layouts must avoid unreadable wide tables where possible.
- Keep action buttons visually distinct from informational chips/badges.
- Do not add a topbar "Nuovo Forecast" button unless explicitly requested.

### Drawer width rules — `drawerPaperSx(N)` in `web/src/utils/tableStyles.ts`

Always call `drawerPaperSx(N)`. Never hardcode pixel widths outside that function.

| Width | When to use |
|---|---|
| 400px | Compact form — few short fields |
| **420px** | **Default** — standard master-data edit drawer |
| 480px | Medium form — many fields or wide Autocomplete |
| 520px | Form + single embedded table |
| 720px | Drawer tab with a multi-column table (≥ 5 columns) |

**Dynamic width rule**: if a drawer has a form tab AND a table tab, change width by tab:
```tsx
PaperProps={{ sx: { ...drawerPaperSx(tab === 1 ? 720 : 480), p: 0, transition: 'width 0.2s ease' } }}
```
Reference implementation: `web/src/pages/admin/master-data/contracts/ContractDrawer.tsx`.

**No Dialog over Drawer rule**: never open a MUI `<Dialog>` on top of an open `<Drawer>`. For sub-entity CRUD inside a drawer tab, use an **inline form** rendered above the table (a `<Paper variant="outlined">` with `bgcolor: 'action.hover'`, grid layout, Annulla/Salva buttons at the bottom). Inline delete confirmation goes on the table row itself — not in a separate dialog. Reference implementation: `web/src/pages/admin/master-data/contracts/ContractIncarichi.tsx`.

### Chrome invariants (decided 2026-06-18) — DO NOT REVERT

Full details in `docs/frontend-guidelines.md §5.1`. Summary:
- **Topbar right slot** = on `/login` only `LanguageSwitcher + AppearanceSwitcher`. On `/app/*` the same two switchers **plus a trailing logout `IconButton`** (added 2026-06-18 by explicit user override of the original switchers-only rule). User identity / avatar still do not belong in the topbar — they live in the sidebar personal block and on `/app/personal`. The sidebar logout button stays as a redundant entry point.
- **Switchers** are minimal `IconButton` toggles (`text.secondary`, no glass, no `ButtonGroup`). They show the **target** state (sun in dark mode = click to go light; `EN` when current is IT = click to switch).
- **AppHeader** bg is `transparent` + `backdropFilter: blur(18px)`. **Never** an opaque gradient. Brand column is 264px on `md+` with a `borderRight: divider` that visually extends the sidebar vertical line up through the header.
- **WelcomeRibbon** under the title shows `Consuntivazione: {forecast_month - 1} · Forecast: {forecast_month}`, single line, hidden on `xs`/`sm`. Actuals month derived in-component (no backend).
- **Sidebar bottom personal block**: avatar + name (→ `/app/personal`) + logout icon, in both expanded and collapsed modes.
- **`/app/personal`**: identity Surface + settings placeholder + logout. `roles: []` access. No backend dependency.

When in doubt about chrome changes, ask the user before reverting — these were deliberate after a multi-iteration cleanup.

### API merge rules for frontend updates

When the user provides a newer original frontend version: compare the new original `web/src/api` with the current one; merge missing API fields, types, endpoints and payload changes into the current frontend; never remove API fields that exist in the newer original; never remove current UI/UX improvements; integrate new business logic into the current UI style; on a conflict between old UI and new API logic, keep the current UI and merge only the functional/API changes; do not replace entire modernized pages with old pages unless explicitly requested; run TypeScript/build checks after the merge.

## How we work (multi-agent)
- Plan first: `/plan-feature <id>`. Implement: `/implement-feature <id>`. See `docs/planning/multi-agent-workflow.md`.
- The **db-specialist** owns the bitemporal/RLS/immutability patterns; schema changes and migrations require its review.
- Build **vertical slices** (DB → API → UI) per feature; reuse the repository base — do not reinvent effective-dating.
- **Phase-0 gate:** the temporal core (effective-dating + as-of + snapshot/hash) must pass `/asof-check` before breadth work starts.
- **Mandatory pre-push gate:** `/pr-preflight` must be run and resolved before every `git push`. It is not optional. Output must be green (lint + typecheck + tests + clean review).
- **Right agent for the right task:** `code-reviewer` → code quality and CLAUDE.md invariants. `security-reviewer` → RLS/auth/audit. `validation-engineer` → only the `app/validation` registry (SYN/REF/TMP… categories), **not** a code reviewer. `test-engineer` → writes and runs tests. Using the wrong agent is equivalent to having no review.

## Multi-agent file size limits

To enable parallel agent work without context overflow or merge conflicts:

| Layer | Max lines |
|---|---|
| React page orchestrator | 350 |
| React tab / section / drawer | 400 |
| FastAPI router per entity | 350 |
| Python service | 400 |
| Python repository | 350 |

**Pattern for multi-tab pages:** Use a folder (`pages/admin/<feature>/`) with `index.tsx` + one file per tab/dialog. Shared types in `types.ts`, shared hooks in `hooks.ts`.

**Pattern for large routers:** Convert to a package (`api/v1/<feature>/`) with `__init__.py` aggregating sub-routers, one file per entity.

Never add code to a file that already exceeds its limit — split first.

## Definition of Done (every change)
1. Audit event + detail emitted and tested.
2. Validation rules covered (blocking vs warning).
3. RLS/FLS applied.
4. **Temporal correctness test** against a real Postgres (Testcontainers): a historical row + the current row both reconstruct correctly.
5. Money uses Decimal/NUMERIC.
6. Batch tasks are idempotent.
7. **i18n**: every visible text uses `useTranslation()`. Verified in IT and EN.
8. **No N+1**: query-in-loop replaced by batch methods (`WHERE IN` or `selectinload()`).
9. **NULL handling**: open-ended dates (`valid_to IS NULL`) handled in queries.
10. **Export/admin endpoints**: explicit `ctx.has_any(...)` — not only the RLS session.
11. Conventional commit.
12. **UX navigability**: the page has `<PageHelper defaultOpen={false}>` with IT+EN guidance via `t()`.
13. **Notifications**: uses `useToast`/`AppToast`; errors (`severity='error'`) persist until manually closed; no raw `e.message` exposed.
14. **Form**: every required field has `required` + `error={!!errors.field}` + `helperText={errors.field}`; real-time validation in `onChange`.

## Frontend number and currency formatting

All numeric and monetary display must use `web/src/utils/formatters.ts` and the existing currency context/helpers. Never define local formatters inside components.

| Function / helper | When to use |
|---|---|
| Currency-aware formatter | Monetary values affected by the EUR/USD switch |
| Compact currency-aware formatter | KPI bars, chips, compact monetary cells |
| `fmtHours(v)` | Forecast quantity, 0.5h precision |
| `fmtPct(v)` | Percentages — already appends `%` |
| `fmtFx(v)` | FX exchange rates |

Rules: monetary values must support both EUR and USD; do not hardcode `€`, `$`, `EUR` or `USD` in JSX; do not append currency symbols manually at call sites; currency conversion must use the existing frontend currency logic; if an API value is stored in base currency, convert it only at display level unless explicitly required otherwise; all formatters must accept `number | string | null | undefined`; null, undefined or NaN values must render as `—`; `fmtPct` includes `%` — do not append it manually; hours use 1 decimal to reflect 0.5h forecast precision.

## Open decisions — ASK, never guess
- **FX policy** (which rate type per metric) and **rounding** (banker's vs half-up) are owned by Finance. If a task needs them and they're unset, stop and ask.
- **SoD on master data** (who approves payroll/rate/cap changes) must be confirmed before building master-data editors.

## Glossary & formulas
See `.claude/skills/forecast-domain/SKILL.md` (EAC, Variance, Margin, PO Consumption, cost models).
