---
name: cloud-deploy
description: Cloud deployment checklist for SI MVP — run deploy from terminal, cost control, smoke test. Customize provider and service names.
---

# Cloud deploy (template)

## Prerequisites

- [ ] CI builds successfully locally
- [ ] `{{DOCS_OPS}}` documents project ID, region, service name
- [ ] Secrets in platform secret manager or GitHub Secrets (names documented only)

## Placeholders

| Item | Value |
|------|-------|
| Provider | `{{CLOUD_PROVIDER}}` |
| Project | `{{CLOUD_PROJECT_ID}}` |
| Region | `{{CLOUD_REGION}}` |
| Service | `{{DEPLOY_SERVICE_NAME}}` |

## Deploy flow (generic)

```
1. Confirm target project/account (echo in terminal before mutating commands)
2. Build container or artifact per ops doc
3. Push image / deploy service
4. Run DB migration if applicable (dev/staging first)
5. Smoke: health URL + one critical user path
6. Record deploy version/tag in progress doc (04-pm)
```

## Cost control (dev)

- Use smallest instance / scale-to-zero where supported
- Stop dev databases when idle (document command in ops doc)
- Do not create prod-grade redundancy in dev without approval

## Critical ops

Confirm individually before: destroy, production DB migration, new paid SKUs.

## Subagent hint

- **shell**: CLI deploy commands — user must approve critical steps
