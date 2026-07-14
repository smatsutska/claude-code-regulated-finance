# Dashboard UX — Layout Rules

## Page layout — Enterprise design-system rules
- **No rounded corners.** `borderRadius: 0` everywhere (theme default).
- **Flat elevation.** `Paper elevation={0}` + `border: '1px solid', borderColor: 'divider'` instead of shadows.
- **Background layers:** page-level sections use `bgcolor="background.default"` (#F1F1EF gray); bordered cards/tables use `bgcolor="background.paper"` (white) inside.
- **Corporate status colours:** Draft → `#224BFF` (info/blue), Submitted → `#2E7D32` (success/green), Created → `#616161` (grey). Match theme tokens when available.

## Width alignment — the single pattern
All page sections use the same constraint so columns align:
```
<Box bgcolor="background.default">          ← full-width background strip
  <Box maxWidth={MAX_WIDTH} px={3}>         ← constrained content, LEFT-ALIGNED (no mx="auto")
    <Paper elevation={0} sx={{ border: '1px solid', borderColor: 'divider' }}>
      {/* content */}
    </Paper>
  </Box>
</Box>
```
`MAX_WIDTH = 1440` from `web/src/constants/layout.ts`.
- **Never use `mx="auto"`** anywhere in the app (AppShell pages or LoginPage). Left-align always.
- **Never put `maxWidth` directly on the Paper** — put it on the container Box so the background fills edge-to-edge.
- **AppHeader and AppFooter inner boxes use `width="100%"`** (no `maxWidth`). This makes the right-side content (logout, copyright) stretch to the viewport edge, which is the standard enterprise pattern and avoids right-edge misalignment with the sidebar-offset content area.

## Forecast detail page layout (`/app/forecast/:id`)
This page uses `Box display="flex" flexDirection="column" height="100%"` (NOT `PageLayout`) because react-data-grid requires `flex: 1` to fill remaining viewport height. Sections in order:

1. **ForecastBreadcrumb** — gray background, `maxWidth+px=3` inner box, h5 title `ContractName >> ProjectName`, then `PeriodBanner` full-width below.
2. **ForecastKpiBar** — gray background, `maxWidth+px=3` inner box, `Paper` with 5 flex KPI cards + right-aligned status block (corporate-coloured). No `overflowX:auto`; each card `flex:1 minWidth:0`.
3. **ForecastPageTabs** — uses `pageTabContainerSx` (full-width border-bottom); Tabs inside `maxWidth+px=3` inner box.
4. **Grid content area** — `Box flex={1} maxWidth+mx+px=3`; action toolbar (`Stack direction="row" spacing={1}`) above the `Paper` grid. Toolbar is INSIDE the content area, NOT above the tabs.
5. **ValidationPanel** — gray background, same `maxWidth+px=3` inner box. No `borderTop`; background continuity provides visual separation.

## Tab bars (all admin + forecast pages)
```tsx
import { pageTabContainerSx } from '../styles/tabs'
// Container:
<Box sx={{ ...pageTabContainerSx, mb: 3 }}>   // mb only where caller needs it
  <Tabs value={tab} onChange={...}>
    <Tab label="..." />
  </Tabs>
</Box>
// For full-width pages (not inside PageLayout), add inner alignment box:
<Box sx={pageTabContainerSx}>
  <Box maxWidth={MAX_WIDTH} mx="auto" px={3}>
    <Tabs ...>
```

## Forecast page header — PeriodBanner accent
The period card uses a left purple border accent: `borderLeft: '4px solid', borderLeftColor: 'primary.main'`. This is baked into `PeriodBanner`. Do not add this accent to other places; it is specific to the period context.

## Color & accessibility (WCAG AA)
- Status badge (Created/Draft/Submitted/Approved/Rejected/Locked) = color + text.
- Severity blocking/warning/ok = icon + text, never color only. Over/under budget = sign + icon, not red/green only.
- Keyboard nav + visible focus; ARIA on grid/charts; contrast ≥4.5:1; respect prefers-reduced-motion.

## States, feedback, copy
- Always design loading (skeleton, not spinner), empty (call to action), error (what + how to fix), no-permission, stale.
- Optimistic UI with 409 conflict handling. Confirm irreversible actions (Submit, Lock, Restatement).
- Active-voice copy; same action name across the flow (button "Submit" → toast "Submitted").

## Security in UI — Field-Level Masking (FLS)
- Field visibility is server-side and configuration-driven (default: all visible). The client renders whatever the server returns; never implement masking in the client.
- Mask sensitive fields (external_unit_rate, PO/invoice/contract amounts, margin impact).

## Formatter — checklist (web/src/utils/formatters.ts)

- [ ] Hours → `fmtHours(v)` (0.5h precision, accepts null/undefined)
- [ ] Percentages → `fmtPct(v)` (already includes `%` — do not add it manually)
- [ ] Monetary values → `fmtEur(v)` or a currency-aware formatter
- [ ] FX rates → `fmtFx(v)`
- [ ] Never `Number().toFixed()`, `Intl.NumberFormat` with a hardcoded locale, or `parseFloat().toFixed()`
- [ ] Never `€`, `$`, `EUR`, `USD` hardcoded in JSX — use the formatters
- [ ] null/undefined/NaN values: the project formatters handle them → no manual guards needed
