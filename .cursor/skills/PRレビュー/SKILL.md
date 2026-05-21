---
name: si-pr-review
description: SI 向け PR 自己レビュー — 秘密情報・スコープ・テスト・要件 ID。PR 作成前・レビュー時に使用。
metadata:
  slash: /si-pr-review
---

# PRレビュー（SI）

## いつ使うか

- `gh pr create` 前
- 機能完了後の自己レビュー
- 他者 PR のレビュー

## チェックリスト

### セキュリティ・データ

- [ ] diff に secret / `.env` / 資格情報なし
- [ ] SQL 文字列連結なし（パラメータ化 / ORM）
- [ ] 新規 API の AuthZ（誰が read/write できるか）

### 正しさ

- [ ] 4xx/5xx を握りつぶしていない
- [ ] 境界で入力検証（Zod / schema 等）
- [ ] POST の冪等性（リトライが要る場合）

### スコープ・品質

- [ ] diff が PR 説明と一致。無関係リファクタなし
- [ ] 挙動変更にテスト追加・更新
- [ ] lint / typecheck がローカル or CI で pass

### SI 成果物

- [ ] PR 本文に FR-xxx / チケット
- [ ] API・挙動変更なら文書更新
- [ ] DB 変更なら migration / rollback の記載

## PR 本文テンプレ

```markdown
## Summary
- ...

## Requirements
- FR-xxx / ticket: ...

## Test plan
- [ ] ...
```

## Subagent hint

- **shell**: test / lint を実行してから ready 宣言
- secret が diff にあれば承認しない。push 済みならローテーションを促す
