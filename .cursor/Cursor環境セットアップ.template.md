# Cursor 環境セットアップ（{{PROJECT_NAME}}）

**対象:** Marp スライド・AI 使用量の可視化・Auto-Run

---

## 1. AI 使用量・課金の見える化

| 方法 | 手順 |
|------|------|
| **UI** | `Cmd + ,` → **Cursor Settings** → **Agent** → **Usage summary** → **Always** |
| **settings.json** | `"cursor.composer.usageSummaryDisplay": "always"` |

**設定ファイル（macOS）:**  
`~/Library/Application Support/Cursor/User/settings.json`

### 詳細ダッシュボード

| 用途 | URL |
|------|-----|
| 個人プラン・請求 | https://cursor.com/settings |
| チーム利用状況 | https://cursor.com/dashboard |

---

## 2. Agent の Run 承認（Auto-Run）

| 項目 | 内容 |
|------|------|
| 開き方 | `Cmd+Shift+J` → **Agents** → **Auto-Run** |
| **Run in Sandbox** | 安全なコマンドは自動（推奨） |
| **Run Everything** | 全自動（破壊的操作は Rule で守る） |

**エージェント側:** [強制処理実行.mdc](rules/強制処理実行.mdc)

公式: https://cursor.com/docs/agent/terminal

---

## 3. Marp スライド

| 項目 | 場所 |
|------|------|
| スライド | `01-docs/slides/` |
| テンプレ | `01-docs/slides/templates/status-report.md` |
| テーマ | `01-docs/slides/themes/si-stakeholder.css` |
| Skill | `/marp-slides` → [Marpスライド](skills/Marpスライド/SKILL.md) |

1. 拡張 **Marp for VS Code** をインストール
2. テンプレを開く → **Marp: Open Preview**
3. **Marp: Export Slide Deck**（PDF / PPTX）

参考動画（Marp + Cursor 運用の例）: https://www.youtube.com/watch?v=OX4pctIXCSs

---

## 4. モデル使い分け（運用メモ）

| 作業 | モデル例 |
|------|----------|
| 下書き・広い探索 | Composer 系 |
| 仕様・レビュー・難しいバグ | 高品質モデル |
| ルーチン修正 | 速いモデル |

---

## 5. 学習リソース（任意）

| リソース | URL |
|----------|-----|
| Cursor AI 駆動開発プレイリスト | https://www.youtube.com/watch?v=epTwqBnA4M4&list=PL-1KBX2gDRujhyDRmtKCmE-4TmrMzlMR1 |
| Rules / Skills / Commands（Zenn） | https://zenn.dev/redamoon/articles/article38-cursor-skills-rules-commands |
| Cursor Rules 公式 | https://cursor.com/ja/docs/rules |

フェーズに合わせて視聴・参照すると、AGENTS.md / Rules / Skills の設計がしやすい。
