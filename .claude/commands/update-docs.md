---
description: >
  Review and update ALL documentation layers after a feature lands — from PRD to
  in-app help text — using the docs-maintainer agent. Pass the feature summary as
  argument (feature ID + one-line description of what was shipped).
argument-hint: "[feature-id] [brief description of what was implemented]"
model: sonnet
---

# Documentation update after feature delivery

Feature just shipped: **$ARGUMENTS**

Invoke the `docs-maintainer` agent with the above context. It will work through
every documentation layer in order:

1. **Business / Functional** — `docs/01-PRD.md`, `docs/feature-list.md`
2. **Technical Architecture** — `docs/03-architecture.md`, `docs/role-matrix.md`, guidelines
3. **In-app Transparency Hub** — `web/src/pages/docs/featureData.ts`, `WelcomeRoleTabs.tsx`
4. **In-app PageHelper** — all new or modified pages
5. **i18n** — any new translation keys needed

The agent must:
- Read every file before editing it
- Never invent capabilities that were not implemented
- Use the correct tone for each audience (business Italian for end-user text, technical English for architecture docs)
- Run the checklist at the end and report any item that is still open

After the agent completes, verify:
- `npx tsc --noEmit` passes (no TypeScript errors from new featureData entries or Welcome changes)
- Each new `canDo` path in `WelcomeRoleTabs.tsx` corresponds to a real route in `AppShell.tsx`
- `doneCount` in `featureData.ts` equals the count of `{ status: 'done' }` features in that EPIC
