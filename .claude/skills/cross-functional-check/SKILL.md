---
name: cross-functional-check
description: Cross-functional data-consistency check on one WBS+period — 7 fail-fast steps from Forecast Payroll → Financial Summary → Timesheet hints → Save → Report → list KPIs.
---

# /cross-functional-check

Verify end-to-end data consistency for a specific WBS and period. Every step is fail-fast: on the first FAIL it stops and shows the delta; WARNs are accumulated and reported at the end.

## Invocation

```
/cross-functional-check <wbs_code> <year> <month> [dl_user] [employee_user]
```

Examples:
- `/cross-functional-check CPJ2Q001 2026 6`
- `/cross-functional-check CWH7Q001 2026 8 delivery1 employee1`

Parameters:
- `wbs_code` — WBS code (e.g. `CPJ2Q001`)
- `year` — forecast period year (e.g. `2026`)
- `month` — numeric month (e.g. `6` = June)
- `dl_user` — delivery lead dev-login (default: `delivery1`)
- `employee_user` — employee dev-login (default: `employee1`)

## Prerequisites

- Backend listening on `http://localhost:8000`
- On **Windows**: use PowerShell + `curl.exe --data-binary "@file.json"` for POST with a JSON body.
  Do not use `Invoke-RestMethod` with a JSON body (encoding issues) nor `curl.exe -d '{"single":"quotes"}'`.
  Write the JSON body to a temp file and pass it with `--data-binary "@path"`.
- `jq` on Linux/Mac; `ConvertFrom-Json` on Windows PowerShell.

---

## API structure — key fields

| Endpoint | Field | Type | Notes |
|---|---|---|---|
| `forecast/summary?wbs_codes=&period_id=` | `.items[0].header_id` | int | header ID |
| `forecast/summary` | `.items[0].forecast_cost_total` | Decimal str | **Payroll only** EAC |
| `forecast/summary` | `.items[0].forecast_revenue_total` | Decimal str | Revenue EAC |
| `forecast/{id}/lines?view=by_period` | `.eac_total` | Decimal str | Payroll+other+subco (no CC) |
| `forecast/{id}/lines` | `.periods[is_current].payroll_total` | Decimal str | Current-month payroll |
| `forecast/{id}/financial-summary` | `.rows[metric=payroll].current` | Decimal str | = `forecast_cost_total` |
| `forecast/{id}/financial-summary` | `.rows[metric=total_cost].current` | Decimal str | Payroll+other+subco+CC |
| `timesheet/me?year=&month=` | `.header.id` | int | timesheet header ID |
| `timesheet/me` | `.header.status` | str | Draft / Inviato / ... |
| `timesheet/me` | `.header.row_version` | int | for optimistic locking |
| `timesheet/me` | `.row_items[].row_tipo` | str | "WBS" or "Servizio" |
| `timesheet/me` | `.dl_forecast_hints[wbs_code=WBS].forecast_hours` | str | forecast hours |
| `timesheets/report/compliance` | `.total_forecast_hours` | Decimal str | total forecast hours |

---

## Steps

### Setup — Authentication (Windows PowerShell)

```powershell
$WBS = "CPJ2Q001"; $YEAR = 2026; $MONTH = 6
$DL_USER = "delivery1"; $EMP_USER = "employee1"
$BASE = "http://localhost:8000/api/v1"
$TMP = "$env:TEMP\cfc"
New-Item -ItemType Directory -Force -Path $TMP | Out-Null

Set-Content "$TMP\dl_login.json"  '{"user_id":"delivery1"}' -Encoding utf8
Set-Content "$TMP\emp_login.json" '{"user_id":"employee1"}' -Encoding utf8

$DL_TOKEN  = (curl.exe -s -X POST "$BASE/auth/dev-login" -H "Content-Type: application/json" --data-binary "@$TMP\dl_login.json"  | ConvertFrom-Json).access_token
$EMP_TOKEN = (curl.exe -s -X POST "$BASE/auth/dev-login" -H "Content-Type: application/json" --data-binary "@$TMP\emp_login.json" | ConvertFrom-Json).access_token
if (-not $DL_TOKEN) { Write-Host "[SETUP] FAIL"; exit }
Write-Host "=== Cross-Functional Check: $WBS · $MONTH/$YEAR ==="
```

---

### Step 1 — Find header (DL token)

First: get `period_id` from `/master/periods` (the summary does not include `period_year`/`period_month`):

```powershell
$periods   = Invoke-RestMethod -Uri "$BASE/master/periods" -Headers @{Authorization="Bearer $DL_TOKEN"}
$period    = $periods | Where-Object { $_.year -eq $YEAR -and $_.month -eq $MONTH } | Select-Object -First 1
$PERIOD_ID = $period.id

$summary     = Invoke-RestMethod -Uri "$BASE/forecast/summary?wbs_codes=$WBS&period_id=$PERIOD_ID&page=1&page_size=20" -Headers @{Authorization="Bearer $DL_TOKEN"}
if ($summary.total -eq 0) { Write-Host "[STEP 1] STOP — no header"; exit }
$h           = $summary.items[0]
$HEADER_ID   = $h.header_id
$STATUS      = $h.forecast_status
$COST_TOTAL  = [double]$h.forecast_cost_total   # payroll EAC only
$REV_TOTAL   = [double]$h.forecast_revenue_total
$CCI_SUMMARY = if ($h.cci_pct) { [double]$h.cci_pct } else { 0.0 }
Write-Host "[STEP 1] id=$HEADER_ID status=$STATUS cost=$COST_TOTAL rev=$REV_TOTAL ... PASS"
```

---

### Step 2 — Payroll lines per period (DL token)

```powershell
$lines   = Invoke-RestMethod -Uri "$BASE/forecast/$HEADER_ID/lines?view=by_period&future_months=12" -Headers @{Authorization="Bearer $DL_TOKEN"}
$EAC_TOTAL      = [double]$lines.eac_total   # payroll+other+subco, NO capital_charge
$cp             = $lines.periods | Where-Object { $_.is_current } | Select-Object -First 1
$PAYROLL_CURRENT = [double]$cp.payroll_total
$rows           = $cp.lines
$sumHours       = ($rows | ForEach-Object { if ($_.forecast_hours) { [double]$_.forecast_hours } else { [double]$_.forecast_quantity } } | Measure-Object -Sum).Sum
Write-Host "[STEP 2] EAC=$EAC_TOTAL, payroll_current=$PAYROLL_CURRENT, sum_hours=$sumHours ... PASS"
foreach ($r in $rows) { Write-Host "  → $($r.resource_name): $($r.forecast_hours)h" }
```

---

### Step 3 — Financial Summary — critical comparisons (DL token)

```powershell
$fin = Invoke-RestMethod -Uri "$BASE/forecast/$HEADER_ID/financial-summary" -Headers @{Authorization="Bearer $DL_TOKEN"}
$PAYROLL_FS  = [double](($fin.rows | Where-Object { $_.metric -eq "payroll"     } | Select-Object -First 1).current)
$REVENUE_FS  = [double](($fin.rows | Where-Object { $_.metric -eq "revenue"     } | Select-Object -First 1).current)
$OTHER_FS    = [double](($fin.rows | Where-Object { $_.metric -eq "other_cost"  } | Select-Object -First 1).current)
$SUBCO_FS    = [double](($fin.rows | Where-Object { $_.metric -eq "subco"       } | Select-Object -First 1).current)
$CCI_FS      = [double](($fin.rows | Where-Object { $_.metric -eq "cci_pct"     } | Select-Object -First 1).current)
$EAC_OP_FS   = $PAYROLL_FS + $OTHER_FS + $SUBCO_FS  # without capital_charge
```

3 mandatory comparisons (tolerance ±0.01):

| Check | Source A | Source B |
|---|---|---|
| **A** | `COST_TOTAL` (summary.forecast_cost_total, payroll only) | `PAYROLL_FS` (rows[payroll].current) |
| **B** | `REV_TOTAL` (summary.forecast_revenue_total) | `REVENUE_FS` (rows[revenue].current) |
| **C** | `EAC_TOTAL` (lines.eac_total, payroll+other+subco) | `EAC_OP_FS` (payroll+other+subco from fin-summary) |

> ⚠️ **Never compare** `EAC_TOTAL` or `COST_TOTAL` with `rows[total_cost].current`:
> `total_cost` includes the capital_charge (% of revenue) which is not in the draft lines.

Warn only (not FAIL): `CCI_SUMMARY` vs `CCI_FS` — they are computed on different bases (payroll vs total_cost).

---

### Step 4 — Timesheet hints (Employee token) — WARN, not STOP

```powershell
$tsMeRaw = curl.exe -s "$BASE/timesheet/me?year=$YEAR&month=$MONTH" -H "Authorization: Bearer $EMP_TOKEN"
$tsMe    = $tsMeRaw | ConvertFrom-Json

# Correct structure: header.id (not top-level .id)
$TS_HEADER_ID = $tsMe.header.id
$STATUS_TS    = $tsMe.header.status
$ROW_VERSION  = $tsMe.header.row_version

$hints = $tsMe.dl_forecast_hints | Where-Object { $_.wbs_code -eq $WBS }
# Compare the hint's forecast_hours vs sumHours from Step 2
```

If no hint for the WBS: WARN (the employee is not a resource on that WBS, change EMP_USER).
If discrepancy > 0.5h: WARN (possible duplicate rows — see migration 0076).

---

### Step 5 — Timesheet save test (Employee token, write + undo)

```powershell
# Find the CPJ2Q001 row in row_items
$cpjRow = $tsMe.row_items | Where-Object { $_.wbs_code -eq $WBS } | Select-Object -First 1

# Find the first working day not yet filled for that row
$usedDates = ($tsMe.entries | Where-Object { $_.row_entity_id -eq $cpjRow.row_entity_id }).work_date
$targetDate = ($tsMe.days | Where-Object { -not $_.is_weekend -and [double]$_.work_schedule_hours -gt 0 -and $usedDates -notcontains $_.work_date } | Select-Object -First 1).work_date

# PUT — SaveTimesheetRequest structure:
# { "row_version": N, "entries": [{ "row_entity_id": ..., "row_tipo": "WBS"|"Servizio", "work_date": "YYYY-MM-DD", "hours": N }], "work_locations": [] }
$putObj = @{
    row_version   = $ROW_VERSION
    entries       = @(@{ row_entity_id = $cpjRow.row_entity_id; row_tipo = $cpjRow.row_tipo; work_date = $targetDate; hours = 1 })
    work_locations = @()
}
Set-Content "$TMP\ts_put.json" -Value ($putObj | ConvertTo-Json -Depth 10 -Compress) -Encoding utf8
$putResp = curl.exe -s -X PUT "$BASE/timesheet/$TS_HEADER_ID" -H "Authorization: Bearer $EMP_TOKEN" -H "Content-Type: application/json" --data-binary "@$TMP\ts_put.json" | ConvertFrom-Json
# Undo: same payload with hours=0 and row_version updated from $putResp.header.row_version
```

If `STATUS_TS != "Draft"`: SKIP.
If PUT OK: undo immediately. PASS if both are 200.
If 422: FAIL, show `detail`.

---

### Step 6 — Compliance report (DL token) — WARN, not STOP

```powershell
$comp        = Invoke-RestMethod -Uri "$BASE/timesheets/report/compliance?year=$YEAR&month=$MONTH&wbs_codes=$WBS" -Headers @{Authorization="Bearer $DL_TOKEN"}
$reportHours = if ($comp.total_forecast_hours) { [double]$comp.total_forecast_hours } else { 0 }
# Compare with sumHours from Step 2; delta > 0.5h = WARN
```

The response has `.total_forecast_hours` at the top level (not in `.rows[]`).

---

### Step 7 — Forecast list KPIs (DL token)

Reuses values from Step 1 and Step 3:
- Check D: `COST_TOTAL` == `PAYROLL_FS` ±0.01 → FAIL on mismatch (same as Check A)
- Check E: `REV_TOTAL` == `REVENUE_FS` ±0.01 → FAIL on mismatch
- Check G: `CCI_SUMMARY` vs `CCI_FS` → WARN (expected to differ by ~10pp due to capital_charge)

---

## Final summary

```
=== FINAL RESULT ===
STEP 1 Header             PASS
STEP 2 Payroll lines      PASS
STEP 3 Financial Summary  PASS
STEP 4 TS hints           PASS  (or WARN)
STEP 5 TS Save            PASS  (or SKIP)
STEP 6 Compliance         PASS  (or WARN)
STEP 7 Forecast KPIs      PASS

=== ALL OK — 7/7 checks passed ===
```

On FAIL (with delta):
```
=== FAILED at Step 3 — 2/7 checks passed, 1 WARN ===
  WARN Step 4: hint delta 2h for Mario Rossi on CPJ2Q001
  FAIL Step 3 Check A: COST_TOTAL=9843.75 vs PAYROLL_FS=9500.00 delta=-343.75 ← STOP
```

---

## Operational notes

- **Decimal → float**: JSON values like `"9843.7500"` → use `[double]` in PS or `| tonumber` in jq.
- **Tolerance**: ±0.01 for amounts, ±0.5h for hours.
- **CCI% is bifurcated**: summary uses (revenue − payroll) / revenue; fin-summary uses (revenue − total_cost) / revenue.
  The ~10pp delta is expected and depends on the contract's capital_charge rate.
- **Step 5 undo**: if the PUT undo fails, WARN (not FAIL); the test hours are 1h on a free day.
- **Dev-only**: uses `/auth/dev-login` — does not work with real OIDC in production.
- **`/timesheet/me` sandbox**: on Windows the sandbox can block `Invoke-RestMethod` calls to URLs
  containing `/me`. Use `curl.exe` for that specific call.
