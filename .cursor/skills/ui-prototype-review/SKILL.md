---
name: ui-prototype-review
description: Guides prototype UI review against UI spec — record decisions in locked section. Use with Browser MCP or manual checks before API lock-in.
---

# UI prototype review (Phase P)

## Before review

1. Start dev server in `{{APP_PATH}}`
2. Open `{{DOCS_UI}}` checklist section
3. Note UX gaps; do not change domain rules in components unless asked

## Review flow

```
1. Read-only / summary screens → layout, labels, scroll
2. Edit screens → input method, validation feedback
3. Edge cases (overflow, empty, error) → try options A–D in UI spec table
4. Fill locked decisions table in UI spec
```

## Check table (customize routes)

| Item | Check |
|------|-------|
| Headers / period columns | IDs, labels, alignment |
| Color legend | Matches cells |
| Horizontal scroll | All periods reachable |
| After edit | Aggregates update (mock or API) |

## Recording decisions

Edit **only** the locked section in `{{DOCS_UI}}`:

| Field | Example |
|-------|---------|
| Period ID format | `FY26-05-H1` |
| Overflow handling | warn-only / confirm / block (409) |
| Color thresholds | bands and emphasis |
| Who can edit | role names |

After lock: update shared constants and API behavior per chosen overflow option.

## Subagent hint

- **Browser MCP**: layout and interaction
- **explore**: find all prototype paths before production migration
