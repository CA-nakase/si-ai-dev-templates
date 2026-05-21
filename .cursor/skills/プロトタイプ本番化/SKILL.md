---
name: prototype-to-production
description: モックを API 接続の本番 UI に置き換える（Phase D）。fetch 配線・mock 削除時に使用。
metadata:
  slash: /proto-prod
---

# プロトタイプ本番化（Phase D）

## 正

1. AGENTS.md — ルート、入力層 vs 読取層
2. API 仕様（OpenAPI / Phase C の Skill）
3. `{{DOCS_UI}}` — 色・オーバー時 UX・エラー表示

## 移行フロー

```
1. UI 要件の確定セクションを確認
2. モック import を API クライアントに（プロジェクトの既存パターンに合わせる）
3. 編集画面のみ書き込み API
4. 読取画面は fetch + {{DOMAIN_LIB}} で表示
5. dev + Browser でクリティカルパスを smoke
6. grep で mock 参照がゼロになってから mock 削除
```

## ルール

- 集計・業務ルールは `src/lib/{{DOMAIN_LIB}}/` に集約
- `prototype/` は配線中心の最小差分
- 409 / 400 は UI 要件どおりに表示

## チェックリスト

- [ ] 読取画面に primary データの write ハンドラがない
- [ ] 編集画面が API で永続化
- [ ] 競合・バリデーションエラーが UI に見える
- [ ] `grep mock` で孤児 import なし

## Subagent hint

- **explore**: `grep prototype` / `grep mock` を削除前に実行
- **Browser**: API 接続後の操作確認
