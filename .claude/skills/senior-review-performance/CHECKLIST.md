# Performance Audit Checklist — Agent Template

Use this checklist when asked to review a teammate's code for performance issues.

---

## Phase 0: Symptom & Profile ✓/✗

### User Report Verification
- [ ] Reproduce issue with realistic dataset (not toy data)
- [ ] Measure actual impact: page load time, UI lag, memory usage
- [ ] Identify threshold: when does it start failing? (100 users? 1000?)

### Query Profiling
- [ ] Enable query logging (SQLAlchemy echo=True, APM, EXPLAIN ANALYZE)
- [ ] Count total queries for single operation
- [ ] Identify patterns: N+1, cascading loops, full table scans
- [ ] Compare before/after: "4,001 queries → 5 queries = 99.9% reduction"

### Layer Analysis
- [ ] **Database layer**: Missing indexes? Full table scans? Sequential lookups?
- [ ] **API layer**: Returns full dataset? No pagination? No filtering?
- [ ] **Frontend layer**: Loads all data? Filters client-side? No virtualization?

---

## Phase 1: Root Cause Analysis ✓/✗

### Anti-Pattern Detection
- [ ] N+1 queries: Loop with sub-query per iteration
- [ ] Cascading loops: `for X in list_X: for Y in list_Y(X): ...`
- [ ] Full table scans: No indexes on (code, is_current) lookups
- [ ] Client-side filtering: Server returns all, client filters O(N)

### Impact Assessment
- [ ] **Query count**: Baseline vs expected at production volume
- [ ] **Response time**: < 300ms (cold) / < 100ms (cached) target
- [ ] **Memory usage**: Should NOT grow linearly with dataset size
- [ ] **Scalability**: Test with 1000+ entities (not 10)

---

## Phase 2: Remediation Design ✓/✗

### Three-Layer Approach

#### Layer 1: Database
- [ ] Add composite indexes: `(code, is_current)` on lookup tables
- [ ] Verify index plans with `EXPLAIN ANALYZE` (target: Index Scan)
- [ ] Add bulk lookup methods: `get_by_codes_current(codes: list[str]) -> dict[str, Entity]`
- [ ] Replace sequential calls with `WHERE IN (...)`

#### Layer 2: API/Service
- [ ] Add server-side pagination: page, page_size (max 200), total
- [ ] Add server-side filtering: LIKE search, status, role → SQL WHERE
- [ ] Implement sort_by, sort_dir parameters
- [ ] Atomic error recovery (savepoints per row for imports)

#### Layer 3: Frontend
- [ ] Update API client to use paginated endpoint
- [ ] Respect pagination querystring (don't load all data)
- [ ] Cache with proper key invalidation (include page, filters)
- [ ] Consider virtualization only if 500+ rows loaded

### Design Document
- [ ] List which CLAUDE.md invariants apply
- [ ] Sketch 3-layer approach diagram
- [ ] Estimate query count reduction % (target: 95%+)
- [ ] Identify breaking changes (API contract)

---

## Phase 3: Implementation ✓/✗

### Code Organization
- [ ] Phased delivery (don't do all layers at once)
- [ ] Phase 1 (DB): Indexes + bulk methods
- [ ] Phase 2 (API): Pagination + filtering
- [ ] Phase 3 (Service): Import batch loading
- [ ] Phase 4 (Frontend): UI polish

### Preserve Invariants
- [ ] Single write-path: All writes through repository base ✓
- [ ] Audit on save: Every change emits audit_event ✓
- [ ] Temporal correctness: Reads use as-of queries ✓
- [ ] RLS/FLS enforcement: Session GUCs applied ✓
- [ ] Money as Decimal: No float, use Decimal ✓

### Code Quality
- [ ] No N+1 anti-patterns remain
- [ ] No cascading loops without batching
- [ ] No hardcoded page limits (use constants)
- [ ] TypeScript: zero errors
- [ ] Python: PEP 8, no linting errors

---

## Phase 4: Validation ✓/✗

### Testing
- [ ] Unit tests: Bulk methods, pagination edge cases
- [ ] Integration tests: Full flow with realistic volume
- [ ] E2E tests: Browser workflows
- [ ] Performance tests: Query count baseline before/after
- [ ] Existing tests: All 350+ pass (no regressions)

### Performance Baseline
- [ ] Query count: Measure before/after (target: 95%+ reduction)
- [ ] Response time: < 300ms (cold) / < 100ms (cached)
- [ ] Memory usage: Flat, not O(N)
- [ ] Load test: 500 concurrent users, no OOM/timeout

### Temporal Correctness
- [ ] As-of queries work: Read at point-in-time ✓
- [ ] Effective-dating preserved: valid_to/sys_to closing ✓
- [ ] Historical reconstruction: Can read deleted/edited entities ✓
- [ ] Test with real Postgres (not SQLite)

### Audit & Security
- [ ] Audit events emitted ✓
- [ ] Audit details recorded ✓
- [ ] RLS policies enforced ✓
- [ ] FLS masking applied ✓
- [ ] No secrets in code/logs ✓

### Documentation
- [ ] ADR written (decision, tradeoffs, validation)
- [ ] Skill doc updated (methodology for future)
- [ ] CLAUDE.md updated (new invariants if needed)
- [ ] API endpoint documented (parameters, response)
- [ ] Migration guide written (if breaking change)

---

## Phase 5: Delivery ✓/✗

### Git & CI/CD
- [ ] Each phase: separate commit (conventional commits)
- [ ] Each phase: separate PR with tests + code review
- [ ] All checks pass: tests, linting, build, security review
- [ ] PR description includes before/after metrics

### Merge Readiness
- [ ] All 350+ tests pass
- [ ] TypeScript build succeeds
- [ ] `npm run build` succeeds (frontend)
- [ ] db_preflight.py passes (if schema changes)
- [ ] Approvals from db-specialist (if DB changes)

---

## Common Mistakes ✗ AVOID

- ✗ Optimize without profiling (assumption ≠ reality)
- ✗ Add Redis cache before fixing DB queries (band-aid)
- ✗ Load full dataset client-side then filter
- ✗ Skip indexes ("slow DB queries are fine")
- ✗ Break CLAUDE.md invariants for performance
- ✗ Deploy without db_preflight (RLS drift risk)
- ✗ Test only with toy data (10 users, not 1000)

---

## Success Criteria

✅ Query count: 4,001 → ~5 (99.9% reduction)  
✅ Import time: 1500 queries → ~3 (99.8% reduction)  
✅ Response time: 5-10s → <300ms cold / <100ms cached  
✅ All 350+ tests pass (no regressions)  
✅ All CLAUDE.md invariants preserved  
✅ ADR + training doc written  

---

## Reference Materials

- **ADR**: `docs/architecture/adr-007-performance-pagination-batching.md`
- **Training**: `.claude/skills/senior-review-performance/SKILL.md`
- **Updated CLAUDE.md**: § Performance & Scalability invariants
- **Example**: N+1 remediation in user management (2026-06-17)

---

## Questions for Code Reviewer

1. Is the root cause identified correctly?
2. Does the solution preserve all CLAUDE.md invariants?
3. Is it phased (deliverable in increments)?
4. Are tests comprehensive (unit + integration + E2E)?
5. Is performance improvement measurable (before/after query count)?
6. Are indexes verified with EXPLAIN ANALYZE?
7. Is pagination query parameter enforced by validators?
