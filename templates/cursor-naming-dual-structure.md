# 和名 + 英名スラッシュの二重構成

SI プロジェクトで Cursor Skills を運用するときの **命名パターン**（全 Skill 統一）。

## なぜ二重か

| 層 | 名前 | 役割 |
|----|------|------|
| **本体** | 和名フォルダ `skills/プロトタイプ修正/SKILL.md` | 手順の正。エージェントが文脈に応じて自動参照しうる |
| **入口** | 英名フォルダ `skills/proto-fix/SKILL.md` | `/proto-fix` 用。`disable-model-invocation: true` で明示時のみ |

- Rules は **和名 `.mdc` ファイル**（`rules/表示中心の応答.mdc`）
- Skills は **和名フォルダ（本体）** + **英名フォルダ（スラッシュ入口）**

## スラッシュエントリの最小形

```markdown
---
name: proto-fix
description: ...
disable-model-invocation: true
---

# プロトタイプ修正（/proto-fix）

1. [プロトタイプ修正/SKILL.md](../プロトタイプ修正/SKILL.md) を全文読み込む
2. 本体の手順に従う
3. 本体と矛盾する省略をしない
```

## 全 Skill 対応表（テンプレート）

| `/` | 英名フォルダ | 和名本体 |
|-----|--------------|----------|
| `/docs-sync` | docs-sync | 文書同期 |
| `/marp-slides` | marp-slides | Marpスライド |
| `/ui-review` | ui-review | UIプロトタイプレビュー |
| `/proto-fix` | proto-fix | プロトタイプ修正 |
| `/proto-show` | proto-show | プロトタイプ表示 |
| `/proto-prod` | proto-prod | プロトタイプ本番化 |
| `/github-ci` | github-ci | GitHub-CI |
| `/cloud-deploy` | cloud-deploy | クラウドデプロイ |
| `/si-pr-review` | si-pr-review | PRレビュー |
| `/si-requirements-traceability` | si-requirements-traceability | 要件トレーサビリティ |

## 追加時チェックリスト

- [ ] 和名 `skills/<和名>/SKILL.md` に手順を書く（`metadata.slash` に `/` 名）
- [ ] 英名 `skills/<英名>/SKILL.md` をスラッシュエントリにする
- [ ] `.cursor/README.md` の表を更新
- [ ] `AGENTS.md` のスキル一覧を更新

## ドメイン固有 Skill

業務ドメイン専用（例: 割当 API、Prisma スキーマ）は **和名本体のみ** でもよい。  
よく使うものだけ英名 `/` を追加する。
