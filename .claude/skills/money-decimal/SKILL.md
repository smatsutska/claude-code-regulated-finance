---
name: money-decimal
description: Money handling rules — Decimal/NUMERIC only, never float, explicit rounding policy. Use for any code touching amounts, rates, quantities-times-rate, or financial metrics.
---
# Money handling

- Python: `decimal.Decimal`. Postgres: `NUMERIC(p,s)`. **Never `float`** for money.
- Rounding policy is a single config constant (e.g. `ROUNDING = ROUND_HALF_EVEN`). Import it; never hardcode a mode inline. The exact policy (banker's vs half-up) is owned by Finance — if unset, ASK.
- Set Decimal context precision explicitly; do not rely on defaults.
- Conversions (FX) store the rate value, rate_type and rate date used, frozen at lock.
- Client-side: amounts are display-only; never perform financial rounding in JavaScript.

## Formulas (compute with Decimal)
- T&M: `quantity * unit_rate`.
- Fixed price: agreed_amount / months, or per milestone, or `agreed_amount * completion_pct`.
- Task based: `task_agreed_amount * completion_pct` (or full amount on acceptance).
- EAC = actual + forecast remaining (internal + subcontractor + other).
- Variance = budget - EAC. Margin = contract value - EAC.
