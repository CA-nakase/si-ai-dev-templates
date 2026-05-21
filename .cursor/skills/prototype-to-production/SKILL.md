---
name: prototype-to-production
description: Replaces prototype mocks with API-backed data in production UI phase. Use when wiring fetch, removing mocks, or connecting routes to backend.
---

# Prototype to production

## Source of truth

1. AGENTS.md — routes, input vs read-only layers
2. API spec / OpenAPI / skill for your API phase
3. `{{DOCS_UI}}` — locked colors, overflow UX, error display

## Migration flow

```
1. Confirm UI spec locked section
2. Replace mock imports with API client (match project pattern)
3. Edit routes: write only on designated screens
4. Read-only views: fetch + domain lib for display totals
5. Smoke test dev + Browser on critical paths
6. Remove mock only when all callers migrated (grep first)
```

## Rules

- Components must not inline domain aggregation; use `src/lib/{{DOMAIN_LIB}}/`
- Minimal diff in prototype folder — wire props, do not fork logic
- Map API errors (409, 400) to UX per UI spec

## Checklist

- [ ] Read-only screens have no write handlers for primary data
- [ ] Edit screens persist via API
- [ ] Error states visible for conflict/validation
- [ ] `grep mock` shows no orphaned imports

## Subagent hint

- **explore**: `grep prototype` and `grep mock` before bulk delete
- **Browser**: post-wiring interaction test
