---
name: si-requirements-traceability
description: Maps SI requirements to screens, APIs, and tests with change-impact notes. Use when adding requirements, tracing FR IDs, acceptance criteria, or documenting what to update on a spec change.
---

# SI requirements traceability

## When to use

- New or changed functional requirement
- Acceptance / UAT preparation
- Impact analysis before implementation

## Traceability table (output template)

| Req ID | Summary | Screen / UI | API | Tests | Doc to update first |
|--------|---------|-------------|-----|-------|---------------------|
| FR-xxx | | | | | |

Fill one row per requirement touched in the change.

## Change-impact order

1. **Stakeholder-facing spec** (requirements doc, signed section)
2. **UI / behavior spec** (wireframes, UI rules)
3. **Technical design** (API contract, data model)
4. **Implementation**
5. **Tests** that prove the requirement

If code already exists and spec is wrong: **stop** — align spec before coding unless explicitly in prototype/explore phase.

## Checklist

- [ ] Every new feature has a Req ID or explicit "prototype-only" label
- [ ] No orphan APIs (endpoint without requirement or ADR note)
- [ ] Test names reference behavior, not implementation detail
- [ ] Breaking changes called out in impact column

## Subagent hint

- **explore**: find all callers when Req ID touches shared modules
