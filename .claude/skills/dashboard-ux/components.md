# Dashboard UX — Component Patterns

## Charts (ECharts)
- EAC trend → line; composition → waterfall; mix → donut/stacked; PO consumption → gauge; comparisons → bar.
- Semantic, consistent palette; ≤6 colors; no many-slice pies; full-precision tooltips; loading/empty/error states; ARIA.

## Grid (react-data-grid)
- Editable only in Draft (status-driven); else read-only with clear affordance.
- Frozen header/key columns; sticky totals; full keyboard nav; block paste from Excel + fill-down; inline cell validation + validation panel; Submit disabled when blocking > 0.
- Dirty-state + autosave/Save Draft; virtualization; inline formula via custom evaluator (no GPL libs).

## Sizing assumptions — first go-live (HARD floor)

| Entity | Rows | Implication |
|---|---|---|
| Resources | ~5,000 | Server-side searchable Autocomplete only. Never `<Select>`. `?q=&limit=50` debounced 300ms. |
| Cost Collectors / WBS | ~2,000 | Same rule. |
| Projects | ~500 active/month | Server-side picker preferred. |
| Project Resources | ~5,000–15,000 | Server-side pagination mandatory. |
| Forecast lines / month | ~30,000 | Server-side filter + react-data-grid virtualization. |

Hard rules:
- entities ≥ 1,000 rows → API list call MUST carry `?q=` / `?limit=`
- entities ≥ 200 rows → use `<Autocomplete>` with server-side fetch, never `<Select>` with full DOM
- ≥ 500 rows → server-side pagination, never client-side
- default page size 50, options `[25, 50, 100, 200]`
- the selected option must remain visible across searches (prepend `value` to `options` via `useMemo`)

## Standard list page pattern
Reference: `web/src/pages/admin/project-assignments/`. Every new admin list page that browses a paginated entity set must follow it.

Required folder layout:
```
pages/admin/<feature>/
  index.tsx              # orchestrator
  <Feature>FilterBar.tsx # period range + text filters + Nuovo/Importa/Esporta/Reset
  <Feature>Table.tsx     # sortable columns + RowActions + TablePagination
  <Feature>Drawer.tsx    # create/edit drawer (right, width ~520)
  DeleteDialog.tsx
  types.ts hooks.ts
```

Mandatory features:
1. URL-synced filters (`useSearchParams`) — shareable links.
2. Server-side sort + pagination, `TablePagination` MUI, defaults [25/50/100/200], page 50.
3. Server-side search pickers for FK selection from large entity sets.
4. Export uses the same query params as the list endpoint (no `page`/`page_size`).
5. Import accepts business codes (`client_code`, `contract_code`, `wbs_code`, `resource_enterprise_id`) — backend resolves to UUIDs and returns per-row errors.
6. Row actions exclusively via `<RowActions>` (see below).
7. PageHelper at top — collapsible "Come usare questa pagina" (how to use this page) written for a business user (3–4 sections: read the table / filters / actions / tips).
8. Empty state + single-row CircularProgress loading state inside the table body. TanStack Query with `placeholderData: prev => prev`.
9. **Explicit filter trigger** — `draft` state + `Filtra` (primary, also `Enter` inside any TextField via `<form onSubmit>`) + `Reset filtri` (color="inherit"). Warning `<Chip>` "Modifiche non applicate" (unapplied changes) while `draft ≠ applied`. **No `setTimeout` debounce on change.** `Filtra` disabled while not dirty.
10. **Multi-sheet export when entity has related context data** — Sheet 1 = compact business view (≤10 cols, no UUIDs, reusable for reimport); Sheet 2+ = read-only context (LCR tariffs, ratecards, hierarchies). Use `app.core.excel.build_multi_sheet_workbook`. Import reads only Sheet 1; extra sheets silently ignored. Template mirrors Sheet 1.
11. **Import result feedback via `<ImportResultCard>`** (`web/src/components/ImportResultCard.tsx`), not snackbar. Page holds `[importResult, setImportResult]`; populate on mutation success; render inline between FilterBar and Table.

Backend contract:
```
GET /api/v1/<feature>?<filters>&sort_by&sort_dir&page&page_size
→ { items, total, page, page_size }
```

## Standard row actions — `<RowActions>` (mandatory)
File: `web/src/components/RowActions.tsx`. Use it everywhere Edit/Remove/Delete appear in a table row. Do **not** hand-roll per-page buttons.

Visual contract:
| Action | Color | Backend behaviour |
|---|---|---|
| Modifica / Edit | primary | open edit drawer |
| Rimuovi / Remove | warning | bitemporal close (`valid_to=today`), audit kept |
| Elimina / Delete | error | hard `DELETE`, no audit history |

Pick `deleteVariant` from what the backend does, not from copy. Always pass `disabledReason` when `disabled` (e.g. "Assegnazione chiusa", "Periodo chiuso"). Labels auto-translate via `useTranslation`.

Color + text is the accessibility pattern — never color alone (WCAG AA).

## Shared components already built — always reuse, never duplicate:
- `web/src/components/PeriodBanner.tsx` — period header card (month name + Aperto/Chiuso chip + optional right-side `children`). Used in `/forecasts` list AND `/forecast/:id` detail. Also exports `formatPeriodFull(year, month)` helper.
- `web/src/styles/tabs.ts` → `pageTabContainerSx` — the `borderBottom: 1, borderColor: 'divider'` token used on every tab bar. Import it instead of writing the sx inline.
