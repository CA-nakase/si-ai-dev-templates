---
name: prototype-fix
description: Phase P のプロトタイプ修正依頼を受け付け、最小差分で実装・localhost 確認まで行う。バグ報告・UI 変更時に使用。
metadata:
  slash: /proto-fix
---

# プロトタイプ修正（Phase P）

表示のみ → [プロトタイプ表示](../プロトタイプ表示/SKILL.md)（`/proto-show`）。仕様確定 → [UIプロトタイプレビュー](../UIプロトタイプレビュー/SKILL.md)（`/ui-review`）。

## 依頼テンプレ（曖昧なとき1回だけ）

```markdown
【プロトタイプ修正】
- 画面: /path
- やりたいこと: （1文）
- 期待: （表示・色・文言）
- 再現: （任意）
```

## フロー（毎回）

```
1. 依頼を分解（画面・挙動・データ・ドメインロジック）
2. スコープ → 触るファイル
3. 最小差分で実装
4. localhost 確認（curl または Browser MCP）
5. 仕様に触れたら [文書同期](../文書同期/SKILL.md)
6. [表示中心の応答](../../rules/表示中心の応答.mdc) で報告
```

## スコープ

| 種別 | 主な場所 |
|------|----------|
| UI | `{{APP_PATH}}/src/components/prototype/` |
| ルート | `{{APP_PATH}}/src/app/` |
| ドメイン | `{{APP_PATH}}/src/lib/{{DOMAIN_LIB}}/` |
| モック | `{{APP_PATH}}/src/lib/mock/` |
| UI 要件 | `{{DOCS_UI}}` |
| 要件 | `{{DOCS_REQUIREMENTS}}` |

## 範囲外

- 本番 DB / クラウドデプロイ
- 依頼外の大規模リファクタ
- ユーザー明示がない `git commit`

## 実装ルール

- 1依頼 → 必要ファイルのみ
- コンポーネント内に集計・業務ルールを重複させない（`{{DOMAIN_LIB}}` を利用）
- 画面横断状態は既存 Provider パターンを優先

## Subagent hint

| 種別 | 用途 |
|------|------|
| explore | prototype 内の利用箇所 |
| shell | dev、curl、lint |
| Browser | ユーザーが画面確認を求めたとき |
