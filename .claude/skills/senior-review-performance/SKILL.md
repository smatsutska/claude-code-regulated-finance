---
name: senior-review-performance
description: Senior review + performance-audit methodology for slow endpoints, N+1 query patterns, and datasets over ~5k entities. Use when a page/endpoint is slow, the per-request query count is high, or a high-frequency endpoint is being refactored. For normal review use code-reviewer; for security use security-reviewer.
---
# Senior Code Review & Performance Audit Methodology

**For**: Multi-agent development team  
**Date**: 2026-06-17  
**Context**: Remediation of N+1 query crisis in user management + import workflows  

## When to use this skill

Read this skill if:
- A page or endpoint is slow (>500ms, suspected N+1)
- The dataset exceeds 5,000 entities (users, resources, contracts)
- You are refactoring a high-frequency endpoint
- The per-request query count is > 20

For a normal review use `/code-review`. For a security audit use `/security-review`.

---

## Overview

This document captures the **senior developer review workflow** applied to a teammate's user-management refactoring. The goal is to systematize how to:

1. Identify performance anti-patterns
2. Root cause analysis
3. Design scalable remediation
4. Execute in phases without breaking existing invariants
5. Validate thoroughly

---

## Phase 0: Symptom & Profile

### User Report
> "With the master data volume in our local DB, the users page is slow and resource-project assignment is impractical."

### First Steps
1. **Reproduce the issue** in a realistic dataset
   - Did NOT assume the code was wrong—verified with actual data
   - Measured: page load time, UI lag, network waterfall

2. **Profile database queries**
   - Use `django-silk` / APM / `EXPLAIN ANALYZE` in Postgres
   - Count queries, identify patterns (N+1, missing indexes, full table scans)
   - Isolate which layers are bottlenecks (DB, API, frontend)

3. **Identify the threshold**
   - When does the problem start? (100 users? 1000?)
   - What's the target volume? (PR says 1000+ users, 5000+ projects)
   - Does the issue scale linearly or exponentially?

### Example: User Management Audit
```
GET /admin/users → Paginated response expected
OBSERVED:
- 1,000 users returned in one response (no pagination)
- 4,001 total queries (1 base + 4 per user)
- Response time: 5-10s
- Memory: Entire dataset loaded in RAM

ROOT CAUSE ANALYSIS:
- Layer 1 (DB): No indexes on (code, is_current) lookups → full table scans
- Layer 2 (API): Returned all users, no pagination → 4× queries per user
- Layer 3 (Frontend): Loaded all data, filtered client-side → O(N) scan per keystroke
```

---

## Phase 1: Root Cause Analysis

### Checklist
- [ ] Query profile: What queries are slowest? Which repeat?
- [ ] Data volume: How many entities? Growing?
- [ ] User expectations: Is 5s acceptable? Or must be <300ms?
- [ ] Code review: Is the slowness in the code, or design?

### Anti-Pattern Recognition

#### Anti-Pattern: N+1 Queries
```python
# WRONG: In a loop calling _full_dict()
users = await user_repo.list()  # 1 query
for user in users:
    user._full_dict()  # Calls 4 sub-queries each → 4N queries
    # Fetches: roles, projects, clients, linked_resource
```

**Fix**: Eager-load with joins or bulk queries
```python
# RIGHT: Single query with JOINs
users = await session.execute(
    select(UserAccountORM)
    .outerjoin(RoleORM).outerjoin(ProjectAccessORM)
    .options(selectinload(UserAccountORM.roles), selectinload(...))
)
```

#### Anti-Pattern: Cascading Nested Loops
```python
# WRONG: For each client, fetch contracts; for each contract, fetch WBS
for client_code in client_codes:
    contracts = await contract_repo.get_by_client(client_code)  # N queries
    for contract in contracts:
        wbs_list = await cc_repo.get_by_contract(contract.id)  # N×M queries
```

**Fix**: Batch upfront
```python
# RIGHT: Fetch all at once
all_client_codes = {row.client_code for row in import_rows}
clients_by_code = await client_repo.get_by_codes_current(list(all_client_codes))  # 1 query
contracts_by_client = await contract_repo.get_by_client_codes(list(all_client_codes))  # 1 query
wbs_by_contract = await cc_repo.get_by_contract_codes(...)  # 1 query
```

#### Anti-Pattern: Full Table Scans
```sql
-- WRONG: No index on (code, is_current)
SELECT * FROM client WHERE code = 'CLI-001' AND is_current = TRUE;
-- Query plan: Seq Scan (full table scan every time)
```

**Fix**: Composite index
```sql
-- RIGHT: Index on (code, is_current)
CREATE INDEX ix_client_code_is_current ON client (code, is_current);
-- Query plan: Index Scan (seek directly to matching rows)
```

#### Anti-Pattern: Client-Side Filtering
```typescript
// WRONG: Load all 1000 users, filter on keystroke
const [allUsers, setAllUsers] = useState<User[]>([])
const [filter, setFilter] = useState('')
const filtered = allUsers.filter(u => u.name.includes(filter))  // O(N) every keystroke
```

**Fix**: Server-side pagination + filtering
```typescript
// RIGHT: Paginate server-side
const { data } = useQuery({
  queryKey: ['users', { page, pageSize, filter }],
  queryFn: () => api.listUsersPaginated(page, pageSize, { name: filter })
})
```

---

## Phase 2: Design Remediation (No Rushing)

### Three-Layer Approach

#### Layer 1: Database
- Add indexes enabling fast lookups
- Bulk lookup methods replacing sequential queries
- Single query typically beats N queries + in-memory filtering

#### Layer 2: API/Service
- Server-side pagination (limit response size)
- Server-side filtering (LIKE search, not client-side scan)
- Sorting pushed to DB (ORDER BY on indexed columns)

#### Layer 3: Frontend
- Respect pagination (don't load all data at once)
- Use virtualization for very large lists (1000+ rows)
- Cache queries with proper key invalidation

### Anti-Pattern: Over-Optimization
**Don't do this**:
- Add Redis cache before fixing the DB queries (band-aid)
- Disable query logging to hide the problem
- Microoptimize without understanding the bottleneck

**Do this**:
- Fix the root cause (indexes, batching)
- Then measure again
- If still slow, profile further

---

## Phase 3: Implementation Strategy

### Rule 1: Preserve Invariants
**CLAUDE.md invariants are non-negotiable**:
- Single write-path: All writes through repository base
- Audit on every save: All changes emit audit_event
- Temporal correctness: Reads use as-of queries
- RLS/FLS enforcement: Per-request session GUCs

### Rule 2: Phased Delivery
**Don't try to fix everything at once**:
- Phase 1: Database (indexes, bulk methods) — low risk, high impact
- Phase 2: API (pagination, filtering) — medium risk
- Phase 3: Import (batch loading) — medium risk
- Phase 4: Frontend (UI polish) — low risk

### Rule 3: Testing Strategy
- **Unit tests**: Bulk lookup methods, pagination edge cases
- **Integration tests**: Full flow with realistic data volume
- **Performance tests**: Query count before/after, response time baselines
- **E2E tests**: User workflows in actual browser

### Rule 4: Backward Compatibility
**When API changes**:
- Deprecate old endpoint if needed (support both)
- Document breaking changes in release notes
- Provide migration guide for client developers

**When DB schema changes**:
- Use Alembic migrations (reversible)
- Test reverse migration locally
- Run preflight check before prod deploy

---

## Phase 4: Validation Checklist

### Performance
- [ ] Query count reduced by target percentage (95%+ for N+1)
- [ ] Response time < 300ms (cold) / < 100ms (cached)
- [ ] Memory usage stable (not growing with dataset size)
- [ ] Load test: 500 concurrent users without OOM/timeout

### Code Quality
- [ ] All 350+ existing tests pass
- [ ] New tests added (pagination, filtering, batch lookups)
- [ ] TypeScript / linting: zero errors
- [ ] Code review approved by senior dev

### Temporal Correctness
- [ ] Reads use as-of queries where needed
- [ ] Effective-dating preserved
- [ ] Historical data reconstructs correctly
- [ ] Test with real Postgres (Testcontainers), not SQLite

### Audit & Security
- [ ] Audit events emitted for all changes
- [ ] RLS policies enforced
- [ ] FLS masking applied
- [ ] No secrets in logs or code

### Documentation
- [ ] ADR written (architecture decision recorded)
- [ ] API endpoint documented (parameters, response)
- [ ] Migration guide written (if breaking change)
- [ ] README updated

---

## Anti-Patterns & Lessons Learned

### ❌ What NOT to Do

1. **Don't optimize without profiling**
   - Assumption ≠ reality. Measure first.

2. **Don't break invariants for performance**
   - Skipping audit, disabling RLS, using raw SQL—all forbidden.
   - Scalability must come within the constraints.

3. **Don't load full dataset then filter client-side**
   - Server-side pagination is not optional; it's architecture.

4. **Don't cascade lookups without batching**
   - If you're calling the same query in a loop, refactor.

5. **Don't deploy without preflight check**
   - Run `db_preflight.py` before every remote deploy.
   - A green preflight is a deploy gate, not a courtesy.

### ✅ What TO Do

1. **Profile first, then fix**
   - Use `EXPLAIN ANALYZE`, APM, or simple timing tests.

2. **Three-layer approach always**
   - Database (fastest), API (medium), frontend (last resort).

3. **Test with realistic volume**
   - 1000 users, 5000 projects—not 10.
   - Performance at scale reveals issues that small data hides.

4. **Preserve invariants at all costs**
   - Every line of code must honor CLAUDE.md.
   - Temporal correctness, audit, RLS, money as Decimal.

5. **Phase implementation, validate thoroughly**
   - No big-bang rewrites.
   - Each phase has its own tests, PR, code review.

---

## Examples from This Remediation

### Example 1: Batch Loading Master Data
**Before** (1500+ queries):
```python
for row in import_rows:
    client = await client_repo.get_current_by_code(row.client_code)
    contract = await contract_repo.get_current_by_code(row.contract_code)
    wbs = await cc_repo.get_current_by_code(row.wbs_code)
```

**After** (~3 queries):
```python
all_client_codes = {row.client_code for row in import_rows}
all_contract_codes = {row.contract_code for row in import_rows}
all_wbs_codes = {row.wbs_code for row in import_rows}

clients_by_code = await client_repo.get_by_codes_current(list(all_client_codes))
contracts_by_code = await contract_repo.get_by_codes_current(list(all_contract_codes))
wbs_by_code = await cc_repo.get_by_codes_current(list(all_wbs_codes))

for row in import_rows:
    client = clients_by_code.get(row.client_code)  # O(1) dict lookup
    contract = contracts_by_code.get(row.contract_code)
    wbs = wbs_by_code.get(row.wbs_code)
```

### Example 2: Server-Side Pagination
**Before** (API returns all users):
```typescript
export function listUsers(): Promise<UserAccount[]> {
  return apiFetch('/admin/users')  // Returns 1000 users
}
// Frontend loops, filters, sorts client-side
```

**After** (API respects pagination):
```typescript
export function listUsersPaginated(
  page: number,
  pageSize: number,
  filters: UserFilterParams,
): Promise<UserAccountPageResponse> {
  const sp = new URLSearchParams({ page, page_size: pageSize, ...filters })
  return apiFetch(`/admin/users?${sp}`)  // Returns 50 users at a time
}
```

### Example 3: Composite Index
**Before** (full table scan):
```sql
EXPLAIN ANALYZE SELECT * FROM client WHERE code = 'CLI-001' AND is_current = TRUE;
-- Seq Scan on client (cost=0.00..1000.00)
```

**After** (index seek):
```sql
CREATE INDEX ix_client_code_is_current ON client (code, is_current);
EXPLAIN ANALYZE SELECT * FROM client WHERE code = 'CLI-001' AND is_current = TRUE;
-- Index Scan on ix_client_code_is_current (cost=0.13..0.16)
```

---

## For Multi-Agent Teams

### When to Call a Senior Review
- Performance issue: page slow, import timing out
- Architecture question: "Should we paginate or cache?"
- Risk: "This change touches auth/audit/RLS"
- Volume: "Dataset will be 10k+ entities"

### How to Prepare for Review
1. Reproduce the issue with realistic data
2. Profile queries (show query count, slow queries)
3. Propose 3 different solutions (tradeoffs)
4. List which CLAUDE.md invariants apply
5. Sketch the 3-layer approach (DB, API, client)

### What the Reviewer Checks
- Is the root cause identified correctly?
- Does the solution preserve invariants?
- Is it phased (deliverable in increments)?
- Are tests comprehensive?
- Is performance improvement measurable?

---

## Conclusion

This remediation demonstrates that **performance at scale requires systematic thinking**:

1. **Diagnose** (query profiling)
2. **Design** (three-layer approach)
3. **Execute** (phased implementation)
4. **Validate** (comprehensive tests)
5. **Document** (ADR + training)

Treat performance problems like security vulnerabilities: root cause analysis, not band-aids.
