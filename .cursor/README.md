# 00 — Cursor コンテキスト（テンプレート）

**フェーズ A:** AGENTS.md / Rules / Skills の整備  
**フォルダ名:** `.cursor`（IDE 既定のためリネームしない）

## このフォルダの役割

Cursor AI 駆動 SI 開発用の **コンテキスト層**。ドメインルールと作業手順を置き、毎回の口頭説明を減らす。

| 配下 | 和名の付け方 | 内容 |
|------|--------------|------|
| [rules/](rules/) | **和名 `.mdc`** | 短い制約（常時 / glob） |
| [skills/](skills/) | **和名フォルダ** + `SKILL.md` | 多段ワークフロー |

> Rules は `rules/*.mdc`、Skills は `skills/<フォルダ>/SKILL.md`。  
> 詳細: [templates/cursor-naming-dual-structure.md](../templates/cursor-naming-dual-structure.md)

## スラッシュコマンド（`/`）

よく使う手順は **英名フォルダ**（スラッシュ用）→ **和名フォルダ**（本体）を読む。

| `/` | 英名 | 本体（和名） |
|-----|------|--------------|
| `/docs-sync` | [docs-sync](skills/docs-sync/SKILL.md) | [文書同期](skills/文書同期/SKILL.md) |
| `/marp-slides` | [marp-slides](skills/marp-slides/SKILL.md) | [Marpスライド](skills/Marpスライド/SKILL.md) |

- 英名エントリ: `disable-model-invocation: true`（**明示的 `/` のときだけ**）
- 和名フォルダ: 文脈に応じて自動参照しうる
- `@docs-sync` でも添付可

インフラ系（`cloud-deploy` / `github-ci`）は頻度が低いためスラッシュ未作成でも可。必要なら同型で追加。

## Skill 追加時の運用

1. **本ファイル** — Skills 表に1行
2. **AGENTS.md** — スキル一覧
3. よく使う場合 — 英名スラッシュエントリ + 上表
4. 仕様変更 — [文書同期](skills/文書同期/SKILL.md) → `01-docs/`

`description` は英語1文（自動選択用）。`name:` は英語 ID。

## Rules 一覧

| ファイル（和名） | 適用 | 概要 |
|------------------|------|------|
| [表示中心の応答.mdc](rules/表示中心の応答.mdc) | 常時 | 赤見出し・短文・実況禁止 |
| [セットアップ進捗.mdc](rules/セットアップ進捗.mdc) | 常時 | install・進捗表・完了定義 |
| [強制処理実行.mdc](rules/強制処理実行.mdc) | 常時 | Run 一括提案・クリティカル個別確認 |
| [GCPターミナル操作.mdc](rules/GCPターミナル操作.mdc) | 常時 | ターミナル優先・プロジェクト確認 |
| [GCPコスト抑制.mdc](rules/GCPコスト抑制.mdc) | 常時 | dev 最小・DB 停止 |
| [stack-conventions.mdc](rules/stack-conventions.mdc) | glob 要設定 | スタック規約（英名可） |
| [domain-overview.mdc.template](rules/domain-overview.mdc.template) | 任意 | ドメイン固有（コピーして使用） |

英名版（`display-first-response.mdc` 等）も同梱。プロジェクトで和名か英名か一方に揃えてよい。

## Skills 一覧

| フォルダ | フェーズ | いつ読むか |
|----------|----------|------------|
| [文書同期](skills/文書同期/SKILL.md) | 横断 | 要件・UI・コードの整合 |
| [Marpスライド](skills/Marpスライド/SKILL.md) | 横断 | 週次報告・ステークホルダー資料 |
| [ui-prototype-review](skills/ui-prototype-review/SKILL.md) | P | UI レビュー |
| [prototype-fix](skills/prototype-fix/SKILL.md) | P | プロトタイプ修正 |
| [prototype-show](skills/prototype-show/SKILL.md) | P | 画面表示 |
| [prototype-to-production](skills/prototype-to-production/SKILL.md) | D | モック→API |
| [github-ci](skills/github-ci/SKILL.md) | G | CI/CD |
| [cloud-deploy](skills/cloud-deploy/SKILL.md) | F | デプロイ |
| [si-pr-review](skills/si-pr-review/SKILL.md) | 横断 | PR レビュー |
| [si-requirements-traceability](skills/si-requirements-traceability/SKILL.md) | 横断 | 要件トレース |

## Cursor 環境（Marp・使用量）

- [Cursor環境セットアップ.template.md](Cursor環境セットアップ.template.md)
- [01-docs/slides/README.md](../01-docs/slides/README.md)

## 学習リソース

| リソース | URL |
|----------|-----|
| Cursor AI 駆動開発（プレイリスト） | https://www.youtube.com/watch?v=epTwqBnA4M4&list=PL-1KBX2gDRujhyDRmtKCmE-4TmrMzlMR1 |
| Rules / Skills / Commands | https://zenn.dev/redamoon/articles/article38-cursor-skills-rules-commands |
| Cursor Rules 公式 | https://cursor.com/ja/docs/rules |

## 個人 Skills

`~/.cursor/skills/si-pr-review`, `si-requirements-traceability`
