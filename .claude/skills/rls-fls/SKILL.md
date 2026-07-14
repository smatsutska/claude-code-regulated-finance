---
name: rls-fls
description: Row- and field-level security patterns — Postgres RLS via session GUCs and role-based field masking. Use for any data access or API response work.
---
# RLS / FLS

## RLS (row level) — MULTI-ROLE

A user can hold N roles at once (junction `user_account_role`, model in `app/core/models/user_account.py`). The entire RLS/guard system must evaluate the **union** of roles, never a single role.

### Session GUCs (set per request by `set_rls_gucs`)
- `app.user_id` — the authenticated user's id
- `app.roles` — **CSV list of ALL roles** (e.g. `"employee,pm"`) — **this is the authority for policies**
- `app.role` — only the primary role (`sorted(roles)[0]`), kept for back-compat — **DO NOT USE in new policies**

### RLS policy pattern — ALWAYS overlap, never single-role `IN`
```sql
-- ✅ CORRECT (introduced in migration 0011, extended everywhere in 0029)
USING (
  string_to_array(current_setting('app.roles', true), ',')
  && ARRAY['pm','cfm','admin','delivery_lead']
)

-- ❌ WRONG (breaks multi-role users: an [employee, pm] is rejected
--    because app.role = 'employee' comes first alphabetically)
USING ( current_setting('app.role', true) IN ('pm','cfm','admin') )
```

Canonical helper in migrations: `_overlap(*roles)` (see `0029_multirole_rls_overlap.py`).

### Application guards — ALWAYS `has_any`, never `==`
```python
# ✅ CORRECT
from app.core.roles import WRITER_ROLES, CFM_ADMIN
if not ctx.has_any(*WRITER_ROLES):
    raise HTTPException(403)

# ❌ WRONG
if ctx.roles[0] != "pm":           # ignores the other roles
if "pm" == ctx.role:                # ctx no longer has a singular .role
```

### Canonical role constants (`app/core/roles.py`)
- `ADMIN, PM, DELIVERY_LEAD, CFM, EMPLOYEE` — the 5 valid roles (the only ones)
- `CFM_ADMIN = frozenset({CFM, ADMIN})`
- `READER_ROLES = frozenset({CFM, ADMIN, DELIVERY_LEAD})` — read without self-scope
- `WRITER_ROLES = frozenset({PM, CFM, ADMIN, DELIVERY_LEAD})` — forecast write

Never use literal role strings in guards. Never introduce new role names (e.g. `finance`, `executive`, `procurement`, `system`): they are ghost roles already removed in 0030.

### Dropdown filters
Apply the same overlap/has_any filtering to global filter dropdowns (no leaking other PMs' clients).

Never bypass RLS with a superuser/service role for normal requests.

### CRITICAL — Employee self-select on timesheet tables

The following tables are read by `backend/app/repositories/_timesheet_eligibility.py` with the RLS session set to the authenticated user's role. Each table must have a `<table>_select_employee_self` policy that lets a pure-employee read only their own rows.

| Table | Policy | Migration |
|---|---|---|
| `resource` | `resource_select_employee_self` | 0031 |
| `contract_resource` | `contract_resource_select_employee_self` | 0059 |
| `cost_collector` | `cost_collector_select_employee_self` | 0059 (recreated after drop in 0047) |

**Canonical predicate for employee self-select:**
```sql
CREATE POLICY <table>_select_employee_self ON <table>
  FOR SELECT USING (
    string_to_array(current_setting('app.roles', true), ',') && ARRAY['employee']
    AND resource_entity_id IN (          -- or contract_entity_id IN (...) for cost_collector
      SELECT entity_id FROM resource
      WHERE enterprise_id = current_setting('app.user_id', true)
      AND is_current = true
    )
    AND is_current = true
  );
```

**DROP/RECREATE rule:** every migration that drops a column referenced by a `*_employee_self` policy must, in the same migration, drop the old policy AND create the equivalent policy for the new structure. Reference bug: migration 0047 dropped `cost_collector_select_employee_self` (dependency `project_entity_id`) without recreating it for `contract_entity_id`; the pure-employee timesheet stayed empty until fixed in 0059.

### CRITICAL — Self-fetch tables (`user_account_role`)

`get_session_with_rls` (`app/api/deps.py:48-52`) calls `_fetch_roles_live` **under RLS** to repopulate the GUCs fresh from the DB (bypassing the stale JWT). If the `*_select` policy on this table **does not let the user through for themselves**, the query returns `[]`, the API sets `app.roles=''` for the rest of the transaction, and **every subsequent policy that gates on `employee` fails silently**.

**Rule**: for `user_account_role` the SELECT policy **MUST** always contain a self-scope OR-clause:

```sql
-- ✅ CORRECT (pattern in 0033_user_self_role_select.py)
USING (
  string_to_array(current_setting('app.roles', true), ',') && ARRAY['pm','delivery_lead','cfm','admin']
  OR user_account_id IN (SELECT id FROM user_account WHERE enterprise_id = current_setting('app.user_id', true))
)

-- ❌ WRONG (prod bug 2026-06-16: pure-employee locks themselves out)
USING ( string_to_array(current_setting('app.roles', true), ',') && ARRAY['pm','delivery_lead','cfm','admin'] )
```

The bug is invisible in dev when testing with a mixed-role user (e.g. `pm3 = pm+employee`): the `pm` matches the staff predicate and everything looks fine. The pure-employee is the only canary. `scripts/db_preflight.py` checks this explicitly: run it before every deploy.

## FLS (field level) — configuration-driven
- DEFAULT: all roles see all fields. No masking active today.
- Build it configurable per (entity, field, role) via a `field_visibility_policy` table (empty seed = all visible). Masking is applied CENTRALLY at serialization, server-side — never in the client, never hardcoded per-role.
- Enabling masking later = config rows, no code change. Policy owner: Finance; configured by Admin/Data Steward.
- Candidate fields: payroll rate, external_unit_rate, supplier contract amount, invoice amount, PO amount, margin impact.
- See `docs/role-matrix.md` §2.

## SoD
Maker-checker on forecast (DL submits → CFM approves, RBAC v2 2026-06-25) AND on master-data changes (payroll/rate/cap not single-actor).

## Export and bulk endpoints — special rule

Endpoints that generate files (XLS, PDF, CSV) or aggregate sensitive financial data (rates, costs, margins) **always** require an application-level role check, **in addition** to the RLS session:

```python
from app.core.rls_context import get_rls_context
from app.core.roles import CFM_ADMIN

ctx = get_rls_context()
if not ctx.has_any(*CFM_ADMIN):
    raise HTTPException(status_code=403, detail="CFM or Admin role required")
```

**Why the RLS session is not enough**: the GUC filters rows per policy, but it does not stop a user with the `employee` role from calling an endpoint purpose-built to extract data in bulk. The role guard goes at the start of the handler, before any query.

**Roles authorized to see financial data**: `CFM_ADMIN` (from `app/core/roles.py`). For PM-accessible exports: extend to `CFM_ADMIN + ['pm']` and document the decision.

## Authoritative matrix
The complete RBAC action matrix, FLS field-visibility matrix, RLS data-scope, and SoD constraints live in `docs/role-matrix.md`. Implement permissions/policies from it; do not invent role rules.
