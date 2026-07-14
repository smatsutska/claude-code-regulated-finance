# Cross-Functional Check — Expected-comparisons checklist

Human reference for debugging when a step fails. Every comparison is manually verifiable in the browser.

## Map: data source → endpoint

| Data | Endpoint | JSON field |
|---|---|---|
| Header ID | `GET /forecast/summary?wbs_codes=&page=1` | `items[n].header_id` |
| Forecast cost (EAC) | `GET /forecast/summary` | `items[n].forecast_cost_total` |
| Forecast revenue | `GET /forecast/summary` | `items[n].forecast_revenue_total` |
| CCI% | `GET /forecast/summary` | `items[n].cci_pct` |
| Payroll EAC (sum of draft lines) | `GET /forecast/{id}/lines?view=by_period` | `.eac_total` |
| Payroll for current period | `GET /forecast/{id}/lines?view=by_period` | `.periods[is_current].payroll_total` |
| Resources + current-period hours | `GET /forecast/{id}/lines?view=by_period` | `.periods[is_current].lines[].forecast_hours` |
| Payroll (Summary) | `GET /forecast/{id}/financial-summary` | `.rows[metric=payroll].current` |
| Revenue (Summary) | `GET /forecast/{id}/financial-summary` | `.rows[metric=revenue].current` |
| Total cost (Summary) | `GET /forecast/{id}/financial-summary` | `.rows[metric=total_cost].current` |
| Hours hints per WBS | `GET /timesheet/me?year=&month=` (employee) | `.dl_forecast_hints[wbs_code=WBS].forecast_hours` |
| Forecast-hours report | `GET /timesheets/report/compliance?year=&month=&wbs_codes=` | `.rows[].total_forecast_hours` |

---

## Value semantics (understand before comparing)

| Field | Endpoint | Semantics |
|---|---|---|
| `forecast_cost_total` | `forecast/summary` | Payroll EAC only = Σ `payroll_total` per period |
| `eac_total` | `forecast/{id}/lines?view=by_period` | Payroll + other costs + subco = Σ `period_total` (no capital_charge) |
| `rows[payroll].current` | `financial-summary` | Total payroll EAC (= `forecast_cost_total`) |
| `rows[total_cost].current` | `financial-summary` | Payroll + other + subco + capital_charge (≠ `forecast_cost_total`) |
| `cci_pct` | `forecast/summary` | (revenue − payroll) / revenue — uses payroll only |
| `rows[cci_pct].current` | `financial-summary` | (revenue − total_cost) / revenue — uses total_cost with CC |

> ⚠️ **Anti-pattern**: comparing `forecast_cost_total` or `eac_total` with `rows[total_cost].current` —
> `total_cost` includes capital_charge which is not in the draft lines; the delta is expected by design.

## Mandatory comparisons (FAIL if they don't reconcile)

| # | Source A | Source B | Tolerance | Where you see it in the browser |
|---|---|---|---|---|
| A | `summary.forecast_cost_total` | `financial-summary.rows[payroll].current` | ±0.01 | Forecast list → EAC Costi column vs Summary → "Costo Personale" row |
| B | `summary.forecast_revenue_total` | `financial-summary.rows[revenue].current` | ±0.01 | Forecast list → Revenue column vs Summary → "Ricavi" row |
| C | `lines.eac_total` | `rows[payroll]+rows[other_cost]+rows[subco]` (without CC) | ±0.01 | Operational EAC without capital_charge |
| D | `summary.forecast_cost_total` (refetch) | `financial-summary.rows[payroll].current` (refetch) | ±0.01 | Same as A at the end — verify the list is not stale |

---

## WARN comparisons (discrepancy reported but not blocking)

| # | Comparison | Tolerance | Common cause |
|---|---|---|---|
| E | `lines.periods[current].lines[r].forecast_hours` == `timesheet_hints[wbs].forecast_hours` | ±0.5h | Duplicate forecast_draft_line (fix: mig 0076); CTE per_fh_dedup not updated |
| F | `sum(lines forecast hours)` == `compliance_report.total_forecast_hours` | ±0.5h | Step 5 undo not completed; timesheet Submitted (hours no longer in Draft) |
| G | `summary.cci_pct` ≈ `financial-summary.rows[cci_pct].current` | ±5% | EXPECTED to differ: summary uses payroll only; fin-summary uses total_cost with capital_charge |

---

## Verified output example (CPJ2Q001, June 2026 — live run 2026-07-09)

```
[STEP 1] header_id=28, status=Frozen
         forecast_cost_total    = 9843.75   ← payroll EAC (only)
         forecast_revenue_total = 35000.00
         cci_pct                = 71.88%    ← (revenue-payroll)/revenue

[STEP 2] eac_total = 10233.75             ← payroll(9843.75)+other(90)+subco(300)
         current period (is_current): Jun-26
         payroll_total = 5625, period_total = 5755
         resource: Mario Rossi → 100h (cost=5625)

[STEP 3]
  Check A: forecast_cost_total=9843.75 = rows[payroll].current=9843.75 ← PASS (delta=0)
  Check B: forecast_revenue_total=35000 = rows[revenue].current=35000  ← PASS (delta=0)
  Check C: eac_total=10233.75 = rows[payroll+other+subco]=9843.75+90+300=10233.75 ← PASS
  Check G (WARN): cci_summary=71.88% vs cci_fs=60.76% (delta=11.12%, expected — CC=10%)
                  rows[total_cost].current = 13733.75 (= 9843.75+90+300+3500 CC)

[STEP 4] hints[CPJ2Q001].forecast_hours = 100 ← E: OK (delta 0h)
         tsMe.header.id=1, status=Draft

[STEP 5] Row CPJ2Q001 (row_tipo=WBS), save 1h on 2026-06-01, undo OK ← PASS

[STEP 6] total_forecast_hours=100 ← F: OK (delta 0h)
         total_timesheet_hours=9 (In compilazione — expected, timesheet Draft)

[STEP 7] forecast_cost_total=9843.75 = rows[payroll].current ← D: PASS
         forecast_revenue_total=35000 = rows[revenue].current ← PASS
```

---

## Quick debug by FAIL type

| FAIL | Most likely cause | Where to investigate |
|---|---|---|
| A: payroll mismatch | duplicate `forecast_draft_line` (inflated SUM) or stale `payroll_total` | `forecast_cost_helpers.py::get_lines_grouped_by_period`, migration 0076 |
| B: revenue mismatch | `financial-summary` uses a different source than `forecast/summary` | `financial_summary.py` vs `header.py` — compare the aggregate queries |
| C: operational-EAC mismatch | `period_total` in the grouping does not include all tabs (other/subco) | `get_lines_grouped_by_period` — verify `period_total` aggregates all types |
| D: stale list KPI | frontend cache (hard refresh) or endpoint reads from cache | Hard refresh the browser; verify the endpoint reads from the DB |
| E: hint hours != forecast | `_get_dl_forecast_hints` does not use the updated `per_fh_dedup` CTE | `timesheet_service.py` ~305; `latest_period` CTE |
| F: compliance != forecast | Timesheet already Submitted (out of Draft) or `compliance` filters by status | `timesheet_report.py` — query parameters |
