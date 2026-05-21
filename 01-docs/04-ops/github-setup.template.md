# GitHub / CI セットアップ — {{REPO_NAME}}

## リポジトリ

- `{{GITHUB_ORG}}/{{REPO_NAME}}`
- デフォルトブランチ: `main`
- アプリパス: `{{APP_PATH}}`

## 必要な GitHub Secrets（値は記載しない）

| Secret | 用途 |
|--------|------|
| | |

## ワークフロー

| ファイル | トリガー | 内容 |
|----------|----------|------|
| `.github/workflows/ci.yml` | PR, push | lint, test, build |
| `.github/workflows/deploy.yml` | push main | deploy（任意） |

## 初回手順

1. リポジトリ作成・push
2. Secrets 登録（GitHub UI または `gh secret set`）
3. PR で CI が green になることを確認

## 参照

- Skill: `.cursor/skills/github-ci/SKILL.md`
- Skill: `.cursor/skills/cloud-deploy/SKILL.md`
