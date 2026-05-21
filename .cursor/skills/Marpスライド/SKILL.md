---
name: marp-slides-si
description: Creates SI stakeholder slides as Marp markdown under 01-docs/slides with si-stakeholder theme. Use for weekly report deck, review meetings, or /marp-slides.
metadata:
  slash: /marp-slides
---

# Marp スライド（SI 報告）

**目的:** `01-docs/slides/` に Marp 形式のスライドを作る。非エンジニア向け・短文・表は小さく。

## 前提

- テーマ: `si-stakeholder`（[01-docs/slides/themes/si-stakeholder.css](../../../01-docs/slides/themes/si-stakeholder.css)）
- テンプレ: [01-docs/slides/templates/status-report.md](../../../01-docs/slides/templates/status-report.md)
- 操作手順: [01-docs/slides/README.md](../../../01-docs/slides/README.md)

## いつ使うか

- 週次進捗・ステークホルダー報告・レビュー会の資料
- `04-pm/` や `01-docs/` の内容をスライドに落とす
- Marp + Skill で資料作成する運用（[Cursor 環境セットアップ](../../Cursor環境セットアップ.template.md) 参照）

## ワークフロー

```
1. 入力を特定（04-pm、要件、UI、ユーザー指定メモ）
2. Plan（任意）— 枚数・聴衆・必須スライドを確認
3. templates/status-report.md をベースに新規 .md を作成
4. 1スライド1メッセージで本文を埋める
5. ユーザーに Marp プレビューと Export の手順を1行で案内
```

## フロントマター（必須）

```yaml
---
marp: true
theme: si-stakeholder
paginate: true
header: '{{PROJECT_NAME}}'
footer: '社外秘 — ドラフト'
---
```

## スライド構成（推奨）

| # | スライド | 内容 |
|---|----------|------|
| 1 | 表紙 | タイトル・期間・作成者（`<!-- _class: lead -->`） |
| 2 | 結論 | **1文**（40字目安） |
| 3 | 進捗 | 表 2〜4行 |
| 4 | 完了 | 箇条書き 最大5 |
| 5 | 課題 | 表：内容・影響・次の一手 |
| 6 | 次週 | 番号付き 3項目 |
| 7 | 質問 | 承認・未決のみ |

## 執筆ルール

- 専門用語は初出で1語だけ補足
- コードブロックは原則入れない（10行以内なら可）
- Mermaid は複雑なフローのみ（`flowchart LR` 程度）
- ファイル名: `01-docs/slides/YYYY-MM-DD-短い件名.md`
- [表示中心の応答](../../rules/表示中心の応答.mdc) の文体に合わせる

## モデル使い分け（推奨）

| 段階 | モデル | 理由 |
|------|--------|------|
| 下書き・構成 | Composer 系 | 速い |
| 文言の最終調整 | 高品質モデル | 聴衆向けの明確さ |

## 出力後にユーザーへ伝えること

1. ファイルパス
2. **Marp: Open Preview**
3. **Marp: Export Slide Deck** → PDF/PPTX

## やらないこと

- クラウドスライドへの直接アップロード（Export 後に手動）
- 20枚超の長大デッキ（付録に分割）
- `theme` を `si-stakeholder` 以外に変える（ユーザー指示がある場合のみ）
