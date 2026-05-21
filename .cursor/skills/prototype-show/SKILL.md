---
name: prototype-show
description: Shows prototype screens — dev server, URLs, optional curl checks. Use when user wants to see or share prototype state without code changes.
---

# Prototype show (Phase P)

## Steps

1. `cd {{APP_PATH}} && npm run dev` (if not running)
2. List routes from AGENTS.md or app router
3. Give user **http://localhost:3000/...** links (max 5)
4. Optional: `curl -s -o /dev/null -w "%{http_code}" http://localhost:3000/path`

## Report format

- **Conclusion:** server status (running / started)
- **Key points:** URLs to open
- **Next step:** only if auth or data setup needed

## Do not

- Change code unless user asks for fixes (`prototype-fix`)
- Commit or deploy

## Subagent hint

- **Browser MCP**: screenshot or layout when user needs visual proof
