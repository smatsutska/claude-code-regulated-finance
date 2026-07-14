---
name: dashboard-ux
description: Frontend and dashboard UX rules for this enterprise financial app — layout, KPIs, ECharts chart selection, react-data-grid behavior, semantic/accessible color, states, accessibility, performance, and FLS in the UI. Use for any React/UI work on dashboards, grids, or charts.
---
# Dashboard UX rules (operational)

Full reference: `docs/frontend-guidelines.md`. Non-negotiables below.

## Sub-files
- [components.md](components.md) — ECharts chart selection, react-data-grid, standard list page + RowActions patterns
- [layout.md](layout.md) — width alignment, elevation, semantic color, tab bars, FLS masking in UI, formatter checklist

## Core Principles — READ BEFORE TOUCHING ANY DASHBOARD

1. **Glanceability**: status/urgencies/variances visible in ~5s; KPIs and alerts on top.
2. **Progressive disclosure**: Client → Contract → WBS → Line → Audit. Drill-down, never dump.
3. **Consistency**: Actual/Forecast/Budget/EAC/status always same color, position, format.
4. **Action-first**: design the UX around what the user does most, not what's easiest to code.

## Numbers & Money

- Right-align numbers; use tabular figures (`font-variant-numeric: tabular-nums`).
- Locale currency formatting; k/M abbreviations with full value in tooltip.
- **Never round or do financial math in JS** — backend sends Decimal; client only formats.
- Show variance with sign + direction/icon, not color alone.

## Shared Components — REUSE, Don't Reinvent

KpiCard, StatusBadge, FilterBar (RLS/FLS-aware), DrillBreadcrumb, ValidationPanel, ChartCard, ForecastGrid, AuditDrawer, VersionCompare, EmptyState. Tokens live in the MUI theme.

**Shared components already built:**
- `web/src/components/PeriodBanner.tsx` — period header card (month name + Aperto/Chiuso chip + optional right-side `children`). Used in `/forecasts` list AND `/forecast/:id` detail. Also exports `formatPeriodFull(year, month)` helper.
- `web/src/styles/tabs.ts` → `pageTabContainerSx` — the `borderBottom: 1, borderColor: 'divider'` token used on every tab bar. Import it instead of writing the sx inline.
- `web/src/components/ForecastStatusChip.tsx` — **canonical** status chip for all forecast statuses. Exports `ForecastStatusChip` (rendered chip) and `FORECAST_STATUS_HEX` (color map for bars/dots). Never define inline status colors or roll a custom Chip for forecast statuses. Note: `Locked` is never translated — use the string `'Locked'` in IT and EN.

## Performance

- Server-side paginate/filter/sort for big datasets; TanStack Query cache + SWR; debounce filters; code-split per route/dashboard.

## i18n — Checklist for every component / page / drawer

- [ ] `import { useTranslation } from '../../i18n/LanguageContext'` (adjust the relative path)
- [ ] `const { t } = useTranslation()` inside the component
- [ ] No hardcoded Italian or English string in JSX (titles, labels, buttons, placeholders, snackbars, errors)
- [ ] Keys added for `it` and `en` in `web/src/i18n/LanguageContext.tsx`
- [ ] Snackbar messages, validation errors, empty states: all via `t()`
