---
name: validation-rules
description: Conventions for the single validation registry implementing the 17 categories. Use when adding or changing a data-consistency rule.
---
# Validation registry

One source of truth in `app/validation`, reused by submit AND import (no duplication).

## Categories (codes)
SYN (+SYN-SUB), REF (+REF-SUB), TMP (+TMP-SUB), SEM (+SEM-SUB), WF (lifecycle), VER (versioning), CALC (+CALC-SUB), DED (dedup), AF (+AF-SUB actual vs forecast), AUD (audit), AUTH (authorization), CONC (concurrency), LOAD (batch import), RPT (reporting), EAC-SUB.

## Rule shape
Each rule declares: `code`, `category`, `severity` (blocking|warning), `message`, `predicate(context) -> bool`.
- **Blocking** prevents Submit (e.g. SYN-001 client_code NOT NULL; PO consumption >= 100%; missing valid cost collector; accrual+invoice double count).
- **Warning** is shown but does not block (e.g. PO consumption > 90%; rate mismatch without override; resource without valid payroll).

## Overrides
Override of a rule (rate mismatch, PO cap) requires an explicit `override_reason` and is always audited.

## Tests
Every rule ships with pass / blocking-fail / warning unit tests.
