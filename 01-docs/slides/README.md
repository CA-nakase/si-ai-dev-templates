# Marp スライド（SI 報告用）

Markdown から PDF / PPTX を出す。**編集は Cursor、プレビューは Marp 拡張。**

## 初回セットアップ（1回）

1. Cursor でプロジェクトを開く
2. 推奨拡張 **Marp for VS Code**（`marp-team.marp-vscode`）をインストール
3. `01-docs/slides/templates/status-report.md` を開く
4. コマンドパレット → **Marp: Open Preview**

`.vscode/extensions.json` に推奨拡張を書いておくとチームで揃えやすい（[extensions.json.template](../../.vscode/extensions.json.template)）。

## 新規スライド

```bash
cp 01-docs/slides/templates/status-report.md 01-docs/slides/YYYY-MM-DD-件名.md
```

フロントマター `theme: si-stakeholder` はそのまま使う。

## 書き方のルール

- 1スライド = 1メッセージ（箇条書きは最大5行）
- 表は 2〜4行まで
- 図は Mermaid 可（複雑なときのみ）

## エクスポート

- **Marp: Export Slide Deck** → PDF または PPTX

## AI で作るとき

チャットで `/marp-slides` または Skill **Marpスライド**。  
入力例: `04-pm/03-進捗管理.md` を元に週次報告スライドを作って。

## テーマ

| ファイル | 用途 |
|----------|------|
| [themes/si-stakeholder.css](themes/si-stakeholder.css) | 社内・ステークホルダー向け |

テーマパスは `.vscode/settings.json` の `marp.themes` に登録する。
