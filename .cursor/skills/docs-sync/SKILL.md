---
name: docs-sync
description: Keeps SI docs aligned when requirements, UI rules, or requirement IDs change. Use before spec/code drift or after stakeholder agreement updates.
---

# Docs sync on change

## Source of truth (priority)

1. **Stakeholder agreement** — `{{DOCS_REQUIREMENTS}}` (signed / agreed section)
2. **UI locked rules** — `{{DOCS_UI}}` — 「確定事項」or equivalent
3. **Development plan** — `{{DOCS_PLAN}}`
4. **AGENTS.md** — agent-facing summary
5. **Code** — prototype until UI locked

## When to run

- New or changed functional requirement (`FR-xxx`)
- UI behavior change (validation, colors, period model)
- Phase transition (prototype → API → production UI)
- Code contradicts written spec

## Workflow

```
1. Identify change type (domain / UI / infra / process)
2. Update highest-priority doc first; get agreement if stakeholder-facing
3. Propagate down: UI spec → AGENTS.md → domain rule → Skills only if workflow changed
4. Implement code last unless explicitly in prototype phase
5. Record change in doc history section if present
```

## Doc map (template)

| Change | Update first | Then |
|--------|--------------|------|
| Business rule | Requirements doc | AGENTS.md, domain skill/rule |
| UX thresholds / overflow | UI spec locked section | shared constants, API behavior |
| Deploy target | NFR in requirements | ops doc, cloud-deploy skill |
| Cursor workflow only | `.cursor/README.md` | AGENTS.md skill table |

## Checklist

- [ ] No silent conflict between requirements and plan (grep old terms)
- [ ] UI locked section filled before locking API error codes
- [ ] AGENTS.md and `.cursor/README.md` skill tables match
- [ ] No drive-by doc rewrites outside the change

## Subagent hint

- **explore**: grep deprecated terms across `01-docs/` and code when syncing models
