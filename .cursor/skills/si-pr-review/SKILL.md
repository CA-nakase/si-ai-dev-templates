---
name: si-pr-review
description: SI pull-request review checklist—security, scope, tests, and error handling. Use before opening a PR, requesting review, or doing a self-review pass on a feature branch.
---

# SI PR review

## When to use

- Before `gh pr create` or equivalent
- Self-review after feature complete
- Reviewing another developer's PR

## Review checklist

### Security & data

- [ ] No secrets, tokens, `.env`, or credentials in diff
- [ ] No raw SQL string concat; parameterized queries / ORM
- [ ] AuthZ considered for new endpoints (who can read/write)

### Correctness

- [ ] Error paths handled (4xx/5xx), not silent swallow
- [ ] Input validation at boundary (schema, DTO, etc.)
- [ ] Idempotency noted for POST if retries matter

### Scope & quality

- [ ] Diff matches PR description; no unrelated refactors
- [ ] Tests added/updated for behavior change
- [ ] Lint/typecheck pass locally or in CI

### SI deliverables

- [ ] Requirement ID or ticket referenced in PR body
- [ ] Doc updates included if behavior or API contract changed
- [ ] Migration/rollback noted if DB schema changed

## PR body template

```markdown
## Summary
- ...

## Requirements
- FR-xxx / ticket: ...

## Test plan
- [ ] ...
```

## Subagent hint

- **shell**: run test/lint commands before declaring ready
- Do not approve if secrets appear in diff — block and ask author to rotate if already pushed
