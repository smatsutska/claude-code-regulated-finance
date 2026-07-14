---
name: forecast-domain
description: Domain glossary, forecast lifecycle, cost models and financial formulas for the project cost forecasting system. Use for any feature involving forecast state, costs, or metrics.
---
# Forecast domain

## Lifecycle
`Created -> Draft -> Submitted -> Approved | Rejected | Locked`
- Created: auto-generated at month start (read-only). Draft: PM edits. Submitted: read-only, awaiting Finance. Approved/Rejected (reason mandatory, returns to Draft as new version). Locked: Finance closes the period.
- Each Submit creates a new immutable version. One current + one official version per header.

## Cost models
- Internal/payroll: monthly (fte*monthly_cost), daily (days*daily_cost), hourly (hours*hourly_cost), manual.
- Subcontractor: T&M (qty*rate), Fixed Price (linear/milestone/completion), Task Based (task_amount*completion_pct), Mixed.

## Metrics
- EAC = Actual + Forecast Remaining (internal + subcontractor + other).
- Variance = Budget - EAC (positive = under budget).
- Margin = Contract Value - EAC.
- PO Consumption % = (Actual_on_PO + Forecast_on_PO) / PO Amount * 100. Warning >90%, blocking >=100%.

## Period lock readiness
All forecasts Approved; actuals batch processed & reconciled; zero blocking data issues; one official version designated.
