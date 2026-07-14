---
description: Implement an already-planned feature end-to-end via the specialist agents
argument-hint: [feature-id]
model: opus
---
Implement feature: $ARGUMENTS

Follow the plan from /plan-feature. Delegate slices to db-specialist, backend-engineer, frontend-engineer, validation-engineer in dependency order. After implementation, invoke test-engineer, then code-reviewer and security-reviewer. Do not mark done until every Definition of Done item (CLAUDE.md) is satisfied. Stop and ask if FX/rounding/SoD policy is required but unset.

When all checks pass, invoke `/update-docs $ARGUMENTS` to update every documentation layer (PRD note, feature-list, role-matrix, featureData.ts, WelcomeRoleTabs, PageHelper, i18n) before marking the feature complete.
