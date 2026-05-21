---
name: github-ci
description: GitHub Actions で lint・test・build・（任意）deploy を整備する。Phase G のワークフロー作成時に使用。
metadata:
  slash: /github-ci
---

# GitHub連携（Phase G）

## 正

1. `{{DOCS_PLAN}}` — Phase G チェックリスト
2. `{{DOCS_OPS}}` または `01-docs/04-ops/github-setup.md`
3. [クラウドデプロイ](../クラウドデプロイ/SKILL.md) — イメージ・サービス名

## リポジトリ

- GitHub: `{{GITHUB_ORG}}/{{REPO_NAME}}`
- ブランチ: `main`（デプロイ）、`feature/*`（開発）
- アプリ: `{{APP_PATH}}`

## ワークフロー

### ci.yml（PR / push）

```
checkout → ランタイムセットアップ → {{APP_PATH}} で install
→ lint → test → build
```

### deploy.yml（main push・任意）

```
ci 相当 → イメージ build/push → {{DEPLOY_TARGET}} へ deploy
```

## Secrets（リポジトリには名前のみ）

| Secret | 用途 |
|--------|------|
| `{{CLOUD_PROJECT_ID_SECRET}}` | クラウドプロジェクト |
| クラウド認証（WIF または SA） | push + deploy |
| `DATABASE_URL` 等 | マイグレーション / 実行時（可能なら Secret Manager） |

## チェックリスト

- [ ] PR で CI が走る
- [ ] テスト失敗でマージ不可
- [ ] `main` のデプロイ先を文書化（サービス名・リージョン）
- [ ] ops 文書に Secret 名のみ（値は書かない）
- [ ] workflow YAML に秘密のリテラルなし

## Subagent hint

- **shell**: `gh workflow`、検証（`gh` 認証済みのとき）
