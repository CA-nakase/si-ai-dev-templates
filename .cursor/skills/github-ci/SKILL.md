---
name: github-ci
description: Sets up GitHub Actions CI/CD — lint, test, build, optional deploy. Use when creating workflows or documenting required secrets without values.
---

# GitHub CI/CD (template)

## Source of truth

1. `{{DOCS_PLAN}}` — phase checklist for CI/CD
2. `{{DOCS_OPS}}` or `01-docs/04-ops/github-setup.md` (create if missing)
3. `cloud-deploy` skill — image and service names

## Repository placeholders

- GitHub: `{{GITHUB_ORG}}/{{REPO_NAME}}`
- Branches: `main` (deploy), `feature/*` (development)
- App path: `{{APP_PATH}}`

## Workflows

### ci.yml (PR and push)

```
checkout → setup runtime → install deps (in {{APP_PATH}})
→ lint → test → build
```

### deploy.yml (main push, optional)

```
ci steps → build image → deploy to {{DEPLOY_TARGET}}
```

## Secrets (names only in repo docs)

| Secret | Purpose |
|--------|---------|
| `{{CLOUD_PROJECT_ID_SECRET}}` | Cloud project |
| Cloud auth (WIF or SA key) | Push image + deploy |
| `DATABASE_URL` or reference | Migrations / runtime (prefer secret manager at runtime) |

## Checklist

- [ ] CI runs on PR to protected branches
- [ ] Failing test blocks merge
- [ ] `main` deploy documented (service name, region)
- [ ] Ops doc lists secrets **without values**
- [ ] No secret literals in workflow YAML

## Subagent hint

- **shell**: `gh workflow run`, validation — when `gh` is available and user has auth
