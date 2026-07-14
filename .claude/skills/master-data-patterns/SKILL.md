---
name: master-data-patterns
description: Patterns for admin pages over bitemporal master data — paginated list endpoints, parent->child hierarchy (Client -> Contract -> WBS), tombstone delete/status lifecycle, cascade filters and server-side comboboxes. Use when building or changing any master-data admin table, filter panel, or hierarchy JOIN.
---
# Skill: Master Data — Hierarchical Tables, Status Lifecycle, Cascade Filters

Use this skill when working on any admin page that:
- displays a paginated table of bitemporal master data entities
- has a parent→child hierarchy (Client → Contract → WBS)
- manages entity status with a tombstone delete pattern

Full specification: `docs/frontend-guidelines.md §19–§20`. This file is a quick-reference checklist.

## Quick navigation
- **Backend only** (repository, service, migration): Sections 1–4 (list_paginated, status lifecycle, FK patterns, hierarchy JOIN)
- **Frontend only** (Autocomplete, HierarchyFilterPanel, cascade filters): Sections 5–6, 8 (filter panel rules, status display, server-side combobox)
- **Common mistakes / checklist**: Section 7 (verification before PR)

---

## 1 — Backend: new entity with status column

When adding or fixing a bitemporal entity that uses soft-delete:

### Repository checklist

```python
# Both methods MUST have status != 'Deleted' — always in sync
async def count_filtered(self, ...) -> int:
    stmt = select(func.count()).where(
        Model.is_current.is_(True),
        Model.status != "Deleted",   # ← REQUIRED
    )

async def list_paginated(self, ...) -> list[Model]:
    stmt = select(Model).where(
        Model.is_current.is_(True),
        Model.status != "Deleted",   # ← REQUIRED — must match count above
    )
```

If you add `status` to a table that didn't have it, create an Alembic migration that:
1. Adds the column nullable
2. Backfills `UPDATE table SET status = 'Active' WHERE status IS NULL`
3. Alters to `NOT NULL DEFAULT 'Active'`

Reference: `backend/app/migrations/versions/0045_macro_service_status.py`

### Service checklist

```python
async def create(self, ...) -> uuid.UUID:
    return await self.repo.create({..., "status": "Active"})  # ← explicit

async def delete(self, entity_uuid, expected_row_version, actor_id) -> None:
    # close current + insert tombstone
    await self.repo.close_and_reopen(entity_uuid, {
        ...,
        "status": "Deleted",         # ← tombstone marker
        "is_current": True,
    }, expected_row_version=expected_row_version, actor_id=actor_id)

async def update(self, entity_uuid, ...) -> uuid.UUID:
    current = await self.repo.get_current(entity_uuid)
    return await self.repo.close_and_reopen(entity_uuid, {
        ...,
        "status": current.status,    # ← preserve existing status on update
    }, ...)
```

---

## 2 — Backend: hierarchy JOIN filter

When an endpoint must accept a parent-level filter and propagate it to child rows:

### Pattern (WBS filtered by Contract and/or Client)

```python
# In CostCollectorRepository — join ContractORM to apply parent filters
from app.core.models.contract import ContractORM

if contract_codes or client_codes:
    stmt = stmt.join(
        ContractORM,
        and_(ContractORM.contract_code == CostCollectorORM.contract_code, ContractORM.is_current.is_(True)),
    )
    if contract_codes:
        stmt = stmt.where(ContractORM.contract_code.in_(contract_codes))
    if client_codes:
        stmt = stmt.where(ContractORM.client_code.in_(client_codes))
```

### Endpoint

```python
@router.get("/cost-collectors", response_model=CostCollectorPageResponse)
async def list_cost_collectors(
    client_codes: list[str] | None = Query(None),    # ← parent propagation
    contract_codes: list[str] | None = Query(None),
    wbs_codes: list[str] | None = Query(None),
    ...
):
    total = await repo.count_filtered(q=q, client_codes=client_codes, contract_codes=contract_codes, ...)
    rows  = await repo.list_paginated(q=q, client_codes=client_codes, contract_codes=contract_codes, ...)
```

**Rule**: `count_filtered` and `list_paginated` must always receive the same filter arguments — otherwise `total` will disagree with the rows returned.

---

## 3 — Frontend: `listCostCollectorsPaginated` signature

```ts
// masterAdmin.ts
listCostCollectorsPaginated(
  page, pageSize,
  q?, wbsCodes?,
  sortBy?, sortDir?,
  contractCodes?,         // ← parent; appended last for back-compat
  clientCodes?            // ← grandparent
)
```

Serialize as repeated params: `clientCodes.forEach(c => sp.append('client_codes', c))`.

---

## 4 — Frontend: tab query must pass ALL ancestor codes

```ts
// CostCollectorsTab
useQuery({
  queryKey: ['cost-collectors-page', page, rowsPerPage, sortBy, sortDir,
    applied.clientCodes, applied.contractCodes,
    applied.wbsCodes],
  queryFn: () => api.listCostCollectorsPaginated(
    page + 1, rowsPerPage, undefined,
    applied.wbsCodes.length      ? applied.wbsCodes      : undefined,
    sortBy, sortDir,
    applied.contractCodes.length ? applied.contractCodes : undefined,  // ← propagated
    applied.clientCodes.length   ? applied.clientCodes   : undefined,  // ← propagated
  ),
})
```

**Anti-pattern** — selecting a Client shows ALL WBS because `contractCodes` is empty:
```ts
// ❌ Missing clientCodes — selecting Client alone has no effect on this tab
queryFn: () => api.listCostCollectorsPaginated(page + 1, size, undefined,
  applied.contractCodes.length ? applied.contractCodes : undefined)
```

---

## 5 — Frontend: HierarchyFilterPanel rules

1. Wrap in `<Paper component="form" onSubmit={e => { e.preventDefault(); if (isPending) handleApply() }}>` (Enter key support).
2. Dirty check: `isPending = JSON.stringify(currentCodes) !== JSON.stringify(appliedSnapshot)`.
3. "Filtra" button: `disabled={!isPending}` — never active when current = applied.
4. Show `<Chip color="warning">` "Modifiche non applicate" while dirty; `<Chip color="primary">` "N filtri attivi" when applied.
5. Each child dropdown query includes the parent's selected codes in its `queryKey` so it re-fetches when the parent selection changes.
6. Cascade clearing: when a parent selection narrows, filter out any child selections whose parent code is no longer in the new set.

---

## 6 — Frontend: status display rules

```tsx
import { statusChipColor } from '../../../utils/tableStyles'

// ✅ Always use the shared helper — never hardcode per-entity chip colors
<Chip
  label={row.status}
  color={statusChipColor(row.status)}
  size="small"
  sx={{ borderRadius: 2.5, fontSize: '0.7rem' }}
/>

// ✅ RowActions disabled when row is a tombstone
<RowActions
  onEdit={() => openEdit(row)}
  onDelete={() => openDelete(row)}
  deleteVariant="delete"
  disabled={row.status === 'Deleted'}
  disabledReason={t('common.entityDeleted')}
/>
```

`statusChipColor` mapping: `Active → success`, `On Hold → warning`, `Deleted → error`, default → `default`.

---

## 8 — Frontend: Autocomplete/combobox server-side search pattern

Every `<Autocomplete>` that searches master data must use `listXxxPaginated` — **not** a flat `searchXxx` helper, and **not** `?limit=N` (the backend ignores it).

### Canonical hook

```ts
// Correct pattern — mirrors HierarchyFilterPanel WBS combobox
export function useWbsOptions(inputValue: string) {
  const { data, isLoading } = useQuery({
    queryKey: ['wbs-search', inputValue],
    queryFn: () => listCostCollectorsPaginated(1, 50, inputValue || undefined),
    enabled: inputValue.length >= 1,
    staleTime: 2 * 60 * 1000,
  })
  const options = useMemo(() => {
    if (!data) return []
    return data.items                    // ← always .items — response is PageResponse<T>
      .filter(cc => cc.is_current)
      .map(cc => ({ label: `${cc.wbs_code} — ${cc.wbs_name}`, value: cc.wbs_code }))
  }, [data])
  return { options, isLoading }
}
```

### Anti-pattern ❌

```ts
// ❌ Wrong on two counts:
//   1. ?limit=N is not a backend param — it is silently ignored
//   2. apiFetch<CostCollectorRow[]> is the wrong type — backend always returns PageResponse<T>
//      → data.filter(...) throws at runtime because data is an object, not an array
const searchCostCollectors = (q: string, limit = 50) => {
  sp.set('limit', String(limit))                         // ← ignored by backend
  return apiFetch<CostCollectorRow[]>(`/cost-collectors?${sp}`)  // ← wrong type
}
```

### Rule summary

| What to use | What NOT to use |
|---|---|
| `listXxxPaginated(1, 50, q)` + `.items` | `searchXxx(q, limit)` flat helper |
| `apiFetch<PageResponse<T>>(...)` | `apiFetch<T[]>(...)` on a paginated endpoint |
| `?page=1&page_size=50` | `?limit=50` |

Reference implementations: `HierarchyFilterPanel.tsx` (all four levels), `web/src/pages/mme/hooks.ts::useWbsOptions`.

---

## 7 — Common mistakes to check before PR

- [ ] Does `count_filtered()` include `status != 'Deleted'`?
- [ ] Does `list_paginated()` include the same filter?
- [ ] Does the migration backfill `status = 'Active'` for existing rows?
- [ ] Does the service `update()` preserve `current.status` (not hardcode `'Active'`)?
- [ ] Does `CostCollectorsTab` pass `applied.contractCodes` and `applied.clientCodes` after `sortDir`?
- [ ] Does `HierarchyFilterPanel`'s WBS query include `selContractCodes` AND `selClientCodes`?
- [ ] Is `statusChipColor` used instead of inline color logic?
- [ ] Does the confirmation dialog explain the archive/tombstone consequences?
- [ ] Does every new `<Autocomplete>` use `listXxxPaginated(1, 50, q)` + `.items`? (not `searchXxx` flat, not `?limit=N`)
