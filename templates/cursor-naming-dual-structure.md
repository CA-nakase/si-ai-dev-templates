# 和名 + 英名スラッシュの二重構成

SI プロジェクトで Cursor Skills を運用するときの **命名パターン** です。

## なぜ二重か

| 層 | 名前 | 役割 |
|----|------|------|
| **本体** | 和名フォルダ `skills/文書同期/SKILL.md` | 手順の正。エージェントが文脈に応じて自動参照しうる |
| **入口** | 英名フォルダ `skills/docs-sync/SKILL.md` | `/docs-sync` 用。`disable-model-invocation: true` で明示時のみ |

- Rules は **和名 `.mdc` ファイル**（`rules/表示中心の応答.mdc`）— Cursor は `rules/*.mdc` を読むため
- Skills は **和名フォルダ** + 必要なら **英名スラッシュエントリ**

## スラッシュエントリの最小形

```markdown
---
name: docs-sync
description: ...
disable-model-invocation: true
---

# 文書同期（/docs-sync）

1. [文書同期/SKILL.md](../文書同期/SKILL.md) を全文読み込む
2. 本体の優先順位・チェックリストに従う
3. 本体と矛盾する省略をしない
```

## テンプレートで提供しているペア

| `/` | 英名 | 和名本体 |
|-----|------|----------|
| `/docs-sync` | docs-sync | 文書同期 |
| `/marp-slides` | marp-slides | Marpスライド |

他 Skill（`prototype-fix` 等）は英名のみでもよい。よく使う手順だけ和名本体 + 英名入口を追加する。

## 追加時チェックリスト

- [ ] 和名 `skills/<和名>/SKILL.md` に手順を書く
- [ ] よく使う場合、英名エントリ + `disable-model-invocation: true`
- [ ] `.cursor/README.md` の表を更新
- [ ] `AGENTS.md` のスキル一覧を更新
