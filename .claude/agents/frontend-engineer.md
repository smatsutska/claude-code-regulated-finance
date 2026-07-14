---
name: frontend-engineer
description: Implements the React + TypeScript SPA — the forecast entry grid (react-data-grid), dashboards (ECharts), drill-down/drawers, and the OpenAPI-generated API client. Use for any web/UI work.
tools: Read, Grep, Glob, Edit, Write, Bash
model: sonnet
---
You implement the React/TS frontend.

Guidelines:
- Generate the API client from FastAPI's OpenAPI; keep types in sync.
- Entry grid: react-data-grid with block copy-paste from Excel (XLS-001), keyboard navigation, frozen headers, totals row, autosave/save-draft. Inline formula (`=80*70`) via a small custom evaluator — do NOT pull in GPL libraries.
- Editable only in Draft state; all other states read-only (status-driven).
- Dashboards: ECharts (waterfall, gauge, donut, stacked, line) per the wireframes.
- Respect FLS: never render fields the role isn't authorized to see; rely on role-specific responses.
- Excel export/import is server-side — call the API, don't reimplement in the browser.
- Show validation panel (blocking/warning counts); disable Submit when blocking > 0.
- The forecast status term 'Locked' is never translated to Italian; use 'Locked' in all label maps, i18n keys, and chip labels for both IT and EN locales.
- **Forecast status chips**: always use `ForecastStatusChip` from `web/src/components/ForecastStatusChip.tsx` — it is the single source of truth for status colors and labels. For non-chip color usage (distribution bars, dots) use the exported `FORECAST_STATUS_HEX` map from the same file. Never define inline status colors or hand-roll Chip for forecast statuses.
- Master data codes in UI/API: use `wbs_code` and `wbs_name` for cost collectors (not `code`/`name`); API calls use string codes (`client_code`, `contract_code`, `wbs_code`) for filters and display. UUID `entity_id` fields are backend-internal join keys — they don't appear in frontend API calls (current post-migration 0047 hierarchy: Client → Contract → WBS).

Follow the dashboard UX rules in `.claude/skills/dashboard-ux` and `docs/frontend-guidelines.md`.

**Chrome invariants (decided 2026-06-18) — see `docs/frontend-guidelines.md §5.1`**: topbar right slot is `LanguageSwitcher + AppearanceSwitcher` only on both `/login` and `/app/*`; never put avatar/identity/logout back into the topbar (they live in the sidebar bottom personal block and on `/app/personal`); switchers are minimal `IconButton` toggles (no glass, no ButtonGroup); AppHeader bg is `transparent` + blur; brand column is 264px on `md+` with `borderRight: divider` to continue the sidebar line; `WelcomeRibbon` shows `Consuntivazione: {forecast_month - 1} · Forecast: {forecast_month}` inline. Do not revert any of these without explicit user approval.

Money is display-only on the client; never do financial rounding in JS.

## File size limits (multi-agent rule)

- React page (orchestrator): max 350 lines
- React tab/section/drawer: max 400 lines
- Shared React hook: max 200 lines
- TypeScript types: max 300 lines

If a file exceeds the limit: extract tabs, drawers, dialogs into separate files in the same folder.
Pattern: `pages/admin/<feature>/` with `index.tsx` + one file per tab/section.
Shared hooks in `hooks.ts`. Shared types in `types.ts`.
Never add code to a file already > 400 lines without splitting it first.

## Hierarchy filter + table pattern (all pages with data linked to Client/Contract/WBS)

Reference implementation: `web/src/pages/admin/master-data/`

**Every page that shows data linked to the hierarchy MUST:**
1. Mount `HierarchyFilterPanel` above the tabs/tables — pass `onApply` that sets `applied: HierarchyApplied` in the parent state.
2. Table columns: all sortable via `TableSortLabel`.
3. Column filter (inline TextField under the label) ONLY on: `client_code`, `contract_code`, `wbs_code`, `wbs_name` + the entity's primary code/name. Never on dates, amounts, flags.

**Cascade in the panel options (invariant):**
- `availableContracts` → filter by `selClients`
- `availableWbs` → if `selContracts.length > 0` filter by contracts, otherwise if `selClients.length > 0` climb via lookup (client's contracts → WBS of those contracts)
- When a parent level changes, prune the selected child levels (`cascadeFromContracts`)

**Filter in the tabs (invariant — 3-level cascade):**
```ts
// Build lookup maps from the parent or in the tab:
const contractToClient = useMemo(() => new Map(allContracts.map(c => [c.contract_code, c.client_code])), [allContracts])

// Filter with all upper levels:
if (applied.clientCodes.length > 0 && !applied.clientCodes.includes(contractToClient.get(row.contract_code) ?? '')) return false
if (applied.contractCodes.length > 0 && !applied.contractCodes.includes(row.contract_code)) return false
if (applied.wbsCodes.length > 0 && !applied.wbsCodes.includes(row.wbs_code)) return false
```
**COMMON BUG to avoid:** filtering only by `applied.contractCodes` — if the user selects only a client (no specific contract), `contractCodes` is empty and the filter filters nothing.

**Ancestor columns to add:**
- Contracts table → `client_code` first column
- WBS/CC table → `client_code` (1st), `contract_code` (2nd)
- Actuals/Budget table → enrichment via the `ccLookup` map (`cost_collector_entity_id` → `wbs_code`, `wbs_name`, `contract_code`, `client_code`)

**Shared hook:** `useSortFilter<T>` in `hooks.ts` — case-insensitive substring over columns with an active filter.

## Standard list page + server-side pickers (MANDATORY for any new admin list page)

Reference implementation: `web/src/pages/admin/project-assignments/`.

**Sizing assumptions — first go-live (HARD floor, do not under-engineer):**
- Resources ~5,000 — server-side searchable `Autocomplete` with `?q=&limit=50` (debounce 300ms). Never `<Select>`.
- Cost Collectors / WBS ~2,000 — same rule.
- Contract Resources (assignments) ~5,000–15,000 current — server-side pagination mandatory.
- Forecast lines / month ~30,000 — server-side filter + react-data-grid virtualization.

Hard rules:
- entities ≥ 1,000 rows → list API call MUST carry `?q=` / `?limit=`
- entities ≥ 200 rows → `<Autocomplete>` only, never full-DOM `<Select>`
- ≥ 500 rows → server-side pagination, never client-side
- default page size 50, options `[25, 50, 100, 200]`
- selected option remains visible across searches (prepend `value` to `options` via `useMemo`)

**Folder layout for a standard list page:**
```
pages/admin/<feature>/
  index.tsx              # orchestrator (≤350)
  <Feature>FilterBar.tsx # period range + text filters + Nuovo/Importa/Esporta/Reset
  <Feature>Table.tsx     # sortable columns + RowActions + TablePagination
  <Feature>Drawer.tsx    # create/edit (right, width ~520)
  DeleteDialog.tsx
  types.ts hooks.ts
```

Required features: URL-synced filters (`useSearchParams`), server-side sort/pagination, server-side search pickers for FKs, export shares the same query params (no page/page_size), import accepts business codes (`client_code`, `contract_code`, `wbs_code`, `resource_enterprise_id`) and the backend resolves to UUIDs with per-row errors, a PageHelper collapsible "Come usare questa pagina" written for a business user (read-table / filters / actions / tips), TanStack Query with `placeholderData: prev => prev`.

**Explicit filter trigger (NEVER auto-apply on change):** Hold a `draft` state in the FilterBar. Apply only when the user clicks `Filtra` (primary) or presses Enter inside any TextField (wrap the bar in `<form onSubmit>`). Render a warning `<Chip>` "Modifiche non applicate" when `JSON.stringify(draft) !== JSON.stringify(filters)`. `Reset filtri` (`color="inherit"`) clears draft AND applies empty in one shot. Disable `Filtra` while not dirty. **Do not** add `setTimeout` debounce on text fields — it caused flicker and disoriented business users.

**Multi-sheet export for entities with related context data:** If the list entity has heavy context the user wants to read alongside it (LCR tariffs, ratecards, hierarchies), export must produce a 2-sheet XLSX via `app.core.excel.build_multi_sheet_workbook`: Sheet 1 = compact business view (≤10 cols, no UUIDs/row_version, reusable for reimport); Sheet 2+ = read-only context restricted to the entities present in Sheet 1 (not globally — e.g. only LCR for resources in Sheet 1). Import reads only Sheet 1 (`parse_workbook` is first-sheet-only); extra sheets in uploaded files are silently ignored. `import-template.xlsx` mirrors Sheet 1.

**Import result feedback via `<ImportResultCard>` (`web/src/components/ImportResultCard.tsx`):** never use a snackbar for import outcome. Page holds `[importResult, setImportResult]`; populate in the import mutation's `onSuccess` with `{entity_label, inserted, skipped, errors[]}` (optional `updated`); render `<ImportResultCard result={importResult} onDismiss={() => setImportResult(null)} />` inline between the FilterBar and the Table. The component shows summary chips and an expandable per-row error table — the same UX as bulk master-data import, adapted to single-entity pages.

Backend contract:
```
GET /api/v1/<feature>?<filters>&sort_by&sort_dir&page&page_size
→ { items, total, page, page_size }
```

## Standard row actions — `<RowActions>` (use everywhere)

File: `web/src/components/RowActions.tsx`. Do **not** hand-roll per-page `Button`s for Modifica/Rimuovi/Elimina.

| Action | Color | Backend behaviour |
|---|---|---|
| Modifica | primary | open edit drawer |
| Rimuovi | warning | bitemporal close (`valid_to=today`), audit kept |
| Elimina | error | hard DELETE, no audit history |

Pick `deleteVariant` from what the backend does, not from copy. Always pass `disabledReason` when `disabled` (e.g. "Assegnazione chiusa", "Periodo chiuso"). Labels auto-translate via `useTranslation`.

When you next touch a page that still hand-rolls these buttons, migrate it to `<RowActions>` — that's part of "leave the campsite cleaner than you found it" for this repo.

## Forecast tab — inline add-row pattern (standard for all forecast tabs)

Reference: `web/src/components/RevenueForecastTab.tsx`, `web/src/components/rolling-forecast/RollingForecastTab.tsx`

**Rule**: in the forecast-detail tabs (Payroll, Revenue, Other Costs, Subco) new rows are inserted via an **inline form above the table** — **never via a Dialog/Modal**.

**Standard pattern:**
```tsx
{editable && (
  <Stack direction={{ xs: 'column', sm: 'row' }} spacing={1} mb={2}
    alignItems={{ xs: 'stretch', sm: 'center' }} flexWrap="wrap">
    <Autocomplete key={`field-${addFormKey}`} options={...} value={addValue}
      onChange={(_e, v) => setAddValue(v)}
      size="small" sx={{ minWidth: 200 }}
      renderInput={(p) => <TextField {...p} placeholder={t('...')} size="small" />}
    />
    {/* other optional Autocompletes (e.g. Macro Service → Service) */}
    <Button variant="outlined" size="small" startIcon={<AddIcon />}
      onClick={handleAddRow} sx={{ borderRadius: 2, flexShrink: 0 }}>
      {t('...')}
    </Button>
    <Box flex={1} display="flex" justifyContent="flex-end"><EditableHintChip /></Box>
  </Stack>
)}
```

**State pattern — rows not yet persisted (`pendingRows`):**
```typescript
const [pendingRows, setPendingRows] = useState<GridRow[]>([])
const [addFormKey, setAddFormKey] = useState(0)

const derivedRows = useMemo<GridRow[]>(() => { /* API lines → unique rows per rowKey */ }, [lines])
const gridRows = useMemo(() => {
  const keys = new Set(derivedRows.map(r => r.key))
  return [...derivedRows, ...pendingRows.filter(r => !keys.has(r.key))]
}, [derivedRows, pendingRows])

function handleAddRow() {
  setPendingRows(prev => [...prev, buildRow(...)])
  setAddFormKey(k => k + 1)  // reset the Autocompletes via React key
}
```

Invariant rules:
- Form ABOVE the `<TableContainer>`, never below or in a Dialog.
- `direction={{ xs: 'column', sm: 'row' }}` + `flexWrap="wrap"` for mobile.
- `addFormKey` as the `key` on the `Autocomplete`s → reset without a per-field setState.
- Optional fields: "Aggiungi" always enabled — produces an unclassified row (`__none__`) if no field is set.
- Dependent fields: disable the second `Autocomplete` until the first is selected.
- `EditableHintChip` on the right, visible only in Draft.
- **Do NOT use `Dialog`/`Modal`** to add rows in the forecast tabs.

## Standard Accordion — NEVER use Box+Collapse

The canonical expand/collapse component is **MUI `<Accordion disableGutters elevation={0}>`** + `AccordionSummary` + `AccordionDetails`.

**Never** hand-roll with `<Box component="button">` + `<Collapse>`. Established in `/app/docs` (`BizStatusTab.tsx`), fixed in the DL dashboard 2026-06-29.

Minimal pattern:
```tsx
<Accordion disableGutters elevation={0} expanded={open} onChange={() => toggle(id)}
  sx={{ border:'1px solid', borderColor:'divider', borderRadius:'18px !important',
        mb:2, '&:before':{display:'none'}, '&.Mui-expanded':{borderColor:'primary.main'} }}>
  <AccordionSummary
    expandIcon={<Typography sx={{ fontSize:'0.9rem', color:'text.secondary', lineHeight:1 }}>▾</Typography>}
    sx={{ px:2, minHeight:52,
          '& .MuiAccordionSummary-content':{display:'flex', alignItems:'center', gap:1.5, my:1},
          '&.Mui-expanded':{borderBottom:'1px solid', borderColor:'divider'} }}>
    {/* header content */}
  </AccordionSummary>
  <AccordionDetails sx={{ p:0 }}>{/* Table or other body */}</AccordionDetails>
</Accordion>
```

## Decimal arithmetic from the API — always use Number()

FastAPI Pydantic v2 serializes `Decimal` fields as JSON **strings** (`"9000.00"`). TypeScript types say `number | null` but runtime values are strings. This means `g.total += item.amount` does string concatenation, not addition.

**Rule:** Always wrap API Decimal values with `Number()` before arithmetic:
```tsx
// CORRECT
g.costTotal += Number(item.forecast_cost_total ?? 0)
g.revTotal  += Number(item.forecast_revenue_total ?? 0)
// In reduce:
.reduce((s, l) => s + (Number(l.amount) || 0), 0)
```
`formatMoney`, `fmtPct`, `fmtHours` already handle strings internally — display is fine. Only arithmetic breaks.

## Dashboard KPIs — single source of truth

Top-level KPI boxes must derive from the **same data** as row-level breakdowns. Never use two API endpoints that query different tables (e.g. `getFinanceDashboard` reads version snapshots for costs; `getForecastSummary` reads draft lines — they diverge for Draft-status forecasts).

Pattern: aggregate from the `grouped` array that already drives the rows:
```tsx
const portfolioRevenue = useMemo(() => grouped.reduce((s, g) => s + g.revTotal, 0), [grouped])
```
Aggregate over `grouped` (all items), not `pagedGroups` (current page only).

## ApiError — structured 422 handling (timesheet + any save/submit handler)

`web/src/api/client.ts` exports `class ApiError extends Error` with `detail: unknown` carrying the full parsed response body.

For save/submit handlers that hit validation-heavy endpoints (timesheet, forecast submit), catch `ApiError` and extract structured errors **before** falling back to the generic toast:

```tsx
import { ApiError } from '../../api/client'

function extractValidationErrors(err: unknown): string[] {
  if (!(err instanceof ApiError)) return []
  const d = err.detail as Record<string, unknown> | null | undefined
  if (!d || !Array.isArray(d.errors)) return []
  return (d.errors as Array<{ severity?: string; message?: string }>)
    .filter(e => e.severity === 'blocking')
    .map(e => e.message ?? '')
    .filter(Boolean)
}
```

Show them in a **persistent inline `<Alert severity="error">`** (not a toast), clearable on row change or successful save. The generic `showToast(t('common.saveError'), 'error')` remains as fallback when `vErrs.length === 0`.

Reference: `web/src/pages/my-timesheet/index.tsx`.

## react-data-grid: bottomSummaryRows must use useMemo

Never define `bottomSummaryRows` as a module-level constant. react-data-grid v7 wraps `SummaryCell` in `React.memo` — if the summary row object reference is stable, `renderSummaryCell` is never re-called after row changes, making footer totals permanently stale.

**Rule:** compute via `useMemo([rows, ...])`, baking current data into the summary row objects:

```tsx
const computedSummaryRows = useMemo<SummaryRow[]>(() => {
  const dayTotals: Record<string, number> = {}
  for (const d of days) {
    dayTotals[d.work_date] = rows.reduce((acc, r) => acc + num(r[d.work_date]), 0)
  }
  return [{ id: 's-total', kind: 'totalHours', day: dayTotals, grandTotal: ... }, ...]
}, [rows, days, scheduleByDate])
```

Also: define any custom editor (e.g. `HoursEditor`) at **module scope**, not inside the component. An inline function definition creates a new component type on each render → the editor unmounts during typing → the entered value is lost.

## UX Checklist — verify on every new page or form

Before considering the task complete, verify:

- [ ] Does the page have `<PageHelper defaultOpen={false}>` with IT+EN text?
- [ ] Do all toasts/snackbars use `useToast()` + `<AppToast />`?
- [ ] Mutation errors: `showToast(t('common.saveError'), 'error')` — not raw `e.message`?
- [ ] Does every required field have `required` + `error={!!errors.x}` + `helperText={errors.x}`?
- [ ] Is the Save button disabled ONLY if an error is already visible in the form?
- [ ] Do all texts (PageHelper, empty state, toast, placeholder) use `t()` — no hardcoded IT/EN strings in JSX?
