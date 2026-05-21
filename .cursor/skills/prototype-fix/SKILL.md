---
name: prototype-fix
description: Implements prototype UI/mock fixes from user requests — classify scope, minimal diff, verify on localhost. Use for Phase P bug reports and UI tweaks.
---

# Prototype fix (Phase P)

Display-only → `prototype-show`. Spec lock → `ui-prototype-review`.

## User request template (prompt once if vague)

```markdown
【Prototype fix】
- Screen: /path
- Goal: (one sentence)
- Expected: (display, color, copy)
- Repro: (optional steps)
```

## Flow (every time)

```
1. Decompose request (screen / behavior / data / domain logic)
2. Scope → files to touch
3. Minimal diff implementation
4. Verify on localhost (curl or Browser MCP)
5. If spec touched → docs-sync
6. Report with display-first-response
```

## Scope map (customize paths)

| Type | Primary location |
|------|------------------|
| UI components | `{{APP_PATH}}/src/components/prototype/` |
| Routes | `{{APP_PATH}}/src/app/` |
| Domain logic | `{{APP_PATH}}/src/lib/{{DOMAIN_LIB}}/` |
| Mock data | `{{APP_PATH}}/src/lib/mock/` |
| UI spec | `{{DOCS_UI}}` |
| Requirements | `{{DOCS_REQUIREMENTS}}` |

## Out of scope

- Production DB / cloud deploy
- Unrequested large refactors
- `git commit` unless user explicitly asks

## Implementation rules

- One request → necessary files only
- No duplicated SUM/business rules in components
- Cross-screen state: prefer existing provider pattern
- Read domain types before adding fields

## Subagent hint

| Type | Use for |
|------|---------|
| explore | find usages in prototype folder |
| shell | dev server, curl, lint |
| Browser | visual check when user asks |
