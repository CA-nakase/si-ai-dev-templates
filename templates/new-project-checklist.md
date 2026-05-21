# 新規 SI プロジェクト — テンプレート適用チェックリスト

## 1. リポジトリ骨格

- [ ] `AGENTS.md` を `AGENTS.md.template` から作成し `{{...}}` をすべて置換
- [ ] `.cursor/` をコピー（または symlink）
- [ ] `01-docs/` の必要フォルダをコピー
- [ ] `04-pm/` をコピー（小規模案件は 03・04・05 のみでも可）

## 2. プレースホルダ一覧（代表）

| プレースホルダ | 例 | 置換先 |
|----------------|-----|--------|
| `{{PROJECT_NAME}}` | 顧客管理システム | プロジェクト名 |
| `{{GITHUB_ORG}}/{{REPO_NAME}}` | my-org/my-app | GitHub |
| `{{APP_PATH}}` | `02-apps/web` | アプリのルート |
| `{{DOCS_REQUIREMENTS}}` | `01-docs/01-requirements/要件定義書.md` | 要件の正 |
| `{{DOCS_UI}}` | `01-docs/03-ui/UI要件.md` | UI 確定事項 |
| `{{DOCS_PLAN}}` | `01-docs/02-plan/開発プラン.md` | 開発計画 |
| `{{CLOUD_PROVIDER}}` | GCP / AWS | インフラ |
| `{{CLOUD_PROJECT_ID}}` | my-project-dev | クラウド ID |
| `{{CLOUD_REGION}}` | asia-northeast1 | リージョン |

## 3. Rules の調整

- [ ] `stack-conventions.mdc` の `globs` を実際のソースパスに合わせる
- [ ] `force-batch-run.mdc` の「実行してよいコマンド」をプロジェクト用に更新
- [ ] ドメイン固有 Rule が必要なら `domain-overview.mdc.template` をコピーして記入

## 4. Skills の調整

- [ ] `docs-sync` / `ui-prototype-review` 内の doc パスを AGENTS.md と一致させる
- [ ] `github-ci` / `cloud-deploy` にサービス名・Secret 名を記載（値は書かない）
- [ ] よく使う Skill には英名フォルダ + `disable-model-invocation: true` のスラッシュエントリを追加

## 5. 文書の優先順位（合意）

- [ ] ステークホルダー合意 → UI 確定 → 開発プラン → AGENTS.md → コード（プロトタイプ中は例外可）
- [ ] 要件 ID（`FR-xxx`）の採番ルールを決める

## 6. 個人 Skills（任意）

`~/.cursor/skills/` にコピーすると全プロジェクトで使える:

- `si-pr-review`
- `si-requirements-traceability`

## 7. 初回コミット前

- [ ] `.env` / 秘密情報が含まれていない
- [ ] `AGENTS.md` と `.cursor/README.md` の Skill 一覧が一致
