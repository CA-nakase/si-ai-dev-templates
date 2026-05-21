---
name: docs-sync-on-change
description: Keeps SI docs aligned when requirements, UI rules, or FR IDs change. Use when adding features or resolving spec/code conflicts.
metadata:
  slash: /docs-sync
---

# 文書同期（仕様変更時）

## 正の優先順位

1. **ステークホルダー合意** — `{{DOCS_REQUIREMENTS}}` の合意セクション
2. **UI 確定** — `{{DOCS_UI}}` の「確定事項」
3. **開発計画** — `{{DOCS_PLAN}}`
4. **AGENTS.md**
5. **コード** — プロトタイプ中は UI 確定前を例外とする

## いつ実行するか

- FR（`FR-xxx`）の追加・変更
- UI 挙動（バリデーション、色、期間モデル）の変更
- フェーズ移行（P→B→C→D 等）
- コードと文書の矛盾

## ワークフロー

```
1. 変更種別を特定（ドメイン / UI / インフラ / 運用）
2. 最優先の文書を先に更新（対外向けは合意を取る）
3. 下流へ伝播: UI → AGENTS.md → domain rule → Skills（手順が変わったときのみ）
4. コードは最後（明示的にプロトタイプ中なら例外）
5. 変更履歴セクションがあれば追記
```

## 文書マップ（テンプレート）

| 変更内容 | 最初に更新 | 次に |
|----------|------------|------|
| 業務ルール | 要件定義書 | AGENTS.md、domain skill |
| UX 閾値・エラー表示 | UI 確定 | 定数モジュール、API skill |
| デプロイ先 | 要件 NFR | ops 文書、cloud-deploy |
| Cursor 運用のみ | `.cursor/README.md` | AGENTS.md スキル一覧 |

## チェックリスト

- [ ] 要件定義書と開発プランで用語・期間モデルが矛盾していない
- [ ] API のエラーコード確定前に UI 確定が埋まっている
- [ ] AGENTS.md と `.cursor/README.md` の Skill 表が一致
- [ ] 依頼外の文書全面書き換えをしていない

## Subagent hint

- **explore**: 用語変更時は旧語句を `01-docs/` とコードで grep
