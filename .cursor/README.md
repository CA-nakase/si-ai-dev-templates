# Cursor コンテキスト（テンプレート）

SI プロジェクト向けの **Rules** と **Skills** のテンプレートです。  
新規プロジェクトでは `.cursor/` ごとコピーし、パスとドメイン記述を置換してください。

## 構成

| 配下 | 形式 | 内容 |
|------|------|------|
| [rules/](rules/) | `*.mdc` | 短い制約 |
| [skills/](skills/) | `<name>/SKILL.md` | 多段ワークフロー |

## スラッシュコマンド（任意）

よく使う Skill には英名フォルダを追加し、フロントマターに `disable-model-invocation: true` を付けると `/command` で明示呼び出しできます。  
本体は別フォルダの `SKILL.md` を読み込むパターン（プロジェクト例: `docs-sync` → `文書同期`）も可。

## Skill 追加時の運用

1. **本ファイル** — Skills 表に1行追加
2. **AGENTS.md** — スキル一覧を更新
3. 仕様に触れる場合 — `docs-sync` に従い `01-docs/` を更新

## Rules 一覧

| ファイル | 適用 | 概要 |
|----------|------|------|
| [display-first-response.mdc](rules/display-first-response.mdc) | 常時 | 非エンジニア向け・短文・実況禁止 |
| [setup-progress.mdc](rules/setup-progress.mdc) | 常時 | install / セットアップの進捗表 |
| [force-batch-run.mdc](rules/force-batch-run.mdc) | 常時 | Run 承認の一括実行提案 |
| [stack-conventions.mdc](rules/stack-conventions.mdc) | glob 要設定 | TypeScript / フレームワーク規約 |

## Skills 一覧

| フォルダ | フェーズ | いつ読むか |
|----------|----------|------------|
| [docs-sync](skills/docs-sync/SKILL.md) | 横断 | 要件・UI・コードの変更時 |
| [ui-prototype-review](skills/ui-prototype-review/SKILL.md) | P | UI レビュー・確定事項の記入 |
| [prototype-fix](skills/prototype-fix/SKILL.md) | P | プロトタイプ修正依頼 |
| [prototype-show](skills/prototype-show/SKILL.md) | P | 画面表示・確認 URL |
| [prototype-to-production](skills/prototype-to-production/SKILL.md) | D | モック→API |
| [github-ci](skills/github-ci/SKILL.md) | G | GitHub Actions |
| [cloud-deploy](skills/cloud-deploy/SKILL.md) | F | クラウドデプロイ |
| [si-pr-review](skills/si-pr-review/SKILL.md) | 横断 | PR 前レビュー |
| [si-requirements-traceability](skills/si-requirements-traceability/SKILL.md) | 横断 | 要件 ID・影響分析 |

## 個人 Skills

`si-pr-review` / `si-requirements-traceability` は `~/.cursor/skills/` に置くと全案件で使えます。  
リポジトリ内コピーは onboarding 用の重複提供です。

## ドメイン固有 Rule（任意）

[domain-overview.mdc.template](rules/domain-overview.mdc.template) を `domain-overview.mdc` にコピーし、業務ルールを記入してください。
