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
| `{{INFRA_PATH}}` | `03-infra` | Terraform / scripts |
| `{{DOCS_OPS_DEPLOY}}` | `01-docs/04-ops/deploy-gcp.md` | デプロイ・コスト抑制 |

## 3. Rules の調整

- [ ] `stack-conventions.mdc` の `globs` を実際のソースパスに合わせる
- [ ] `force-batch-run.mdc` の「実行してよいコマンド」をプロジェクト用に更新
- [ ] ドメイン固有 Rule が必要なら `domain-overview.mdc.template` をコピーして記入

## 4. Skills / Rules の調整

- [ ] GCP Rules の `{{CLOUD_PROJECT_ID}}` を実値に（[GCPターミナル操作](../.cursor/rules/GCPターミナル操作.mdc)）
- [ ] `docs-sync` / `文書同期` の doc パスを AGENTS.md と一致
- [ ] `01-docs/slides/` と Marp 拡張（[slides/README](../01-docs/slides/README.md)）
- [ ] `Cursor環境セットアップ.template.md` → プロジェクト用にリネーム・置換
- [ ] 全 Skill が和名本体 + 英名 `/` 入口（[対応表](cursor-naming-dual-structure.md) の10組をコピー）
- [ ] `開発プラン` に学習リンク（YouTube / Zenn）を残すかプロジェクト用に差し替え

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
