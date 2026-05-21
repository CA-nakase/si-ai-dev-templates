# 00 — Cursor コンテキスト（テンプレート）

**フェーズ A:** AGENTS.md / Rules / Skills の整備

## 構成

| 配下 | 和名 | 英名（`/` 入口） |
|------|------|------------------|
| [rules/](rules/) | `*.mdc` 和名ファイル | — |
| [skills/](skills/) | 和名フォルダ = **本体** | 英名フォルダ = **スラッシュのみ** |

詳細: [templates/cursor-naming-dual-structure.md](../templates/cursor-naming-dual-structure.md)

## スラッシュ一覧（全 Skill）

| `/` | 英名 | 和名本体 |
|-----|------|----------|
| `/docs-sync` | [docs-sync](skills/docs-sync/SKILL.md) | [文書同期](skills/文書同期/SKILL.md) |
| `/marp-slides` | [marp-slides](skills/marp-slides/SKILL.md) | [Marpスライド](skills/Marpスライド/SKILL.md) |
| `/ui-review` | [ui-review](skills/ui-review/SKILL.md) | [UIプロトタイプレビュー](skills/UIプロトタイプレビュー/SKILL.md) |
| `/proto-fix` | [proto-fix](skills/proto-fix/SKILL.md) | [プロトタイプ修正](skills/プロトタイプ修正/SKILL.md) |
| `/proto-show` | [proto-show](skills/proto-show/SKILL.md) | [プロトタイプ表示](skills/プロトタイプ表示/SKILL.md) |
| `/proto-prod` | [proto-prod](skills/proto-prod/SKILL.md) | [プロトタイプ本番化](skills/プロトタイプ本番化/SKILL.md) |
| `/github-ci` | [github-ci](skills/github-ci/SKILL.md) | [GitHub-CI](skills/GitHub-CI/SKILL.md) |
| `/cloud-deploy` | [cloud-deploy](skills/cloud-deploy/SKILL.md) | [クラウドデプロイ](skills/クラウドデプロイ/SKILL.md) |
| `/si-pr-review` | [si-pr-review](skills/si-pr-review/SKILL.md) | [PRレビュー](skills/PRレビュー/SKILL.md) |
| `/si-requirements-traceability` | [si-requirements-traceability](skills/si-requirements-traceability/SKILL.md) | [要件トレーサビリティ](skills/要件トレーサビリティ/SKILL.md) |

- 英名: `disable-model-invocation: true`（明示的 `/` のときだけ読む）
- 和名: 文脈に応じて自動参照しうる
- `@proto-fix` 等でも添付可

## Skill 追加時

1. 和名本体 + 英名エントリ（上表と同型）
2. **本ファイル** と **AGENTS.md** を更新
3. 仕様変更時は [文書同期](skills/文書同期/SKILL.md)

## Rules 一覧

| 和名 | 概要 |
|------|------|
| [表示中心の応答](rules/表示中心の応答.mdc) | 赤見出し・短文・実況禁止 |
| [セットアップ進捗](rules/セットアップ進捗.mdc) | install・進捗表 |
| [強制処理実行](rules/強制処理実行.mdc) | Run 一括・クリティカル個別 |
| [GCPターミナル操作](rules/GCPターミナル操作.mdc) | ターミナル・project 確認 |
| [GCPコスト抑制](rules/GCPコスト抑制.mdc) | dev 最小・DB 停止 |
| [stack-conventions](rules/stack-conventions.mdc) | スタック規約（glob 要設定） |
| [domain-overview.mdc.template](rules/domain-overview.mdc.template) | ドメイン固有（任意） |

## Cursor 環境・学習

- [Cursor環境セットアップ.template.md](Cursor環境セットアップ.template.md)
- [01-docs/slides/README.md](../01-docs/slides/README.md)
- [YouTube — Cursor AI 駆動開発](https://www.youtube.com/watch?v=epTwqBnA4M4&list=PL-1KBX2gDRujhyDRmtKCmE-4TmrMzlMR1)
- [Zenn — Rules / Skills / Commands](https://zenn.dev/redamoon/articles/article38-cursor-skills-rules-commands)

## 個人 Skills

`~/.cursor/skills/` に置く場合は和名本体のみでも可（`PRレビュー` / `要件トレーサビリティ` の内容をコピー）。
