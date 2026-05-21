---
name: prototype-show
description: プロトタイプ画面を dev サーバーで見せる。URL 案内・curl 確認。コード変更なしの表示依頼時に使用。
metadata:
  slash: /proto-show
---

# プロトタイプ表示（Phase P）

## 手順

1. `cd {{APP_PATH}} && npm run dev`（未起動時）
2. AGENTS.md または app router からルート一覧
3. ユーザーに **http://localhost:3000/...** を提示（最大5 URL）
4. 任意: `curl -s -o /dev/null -w "%{http_code}" http://localhost:3000/path`

## 報告

- **■ 結論:** サーバー起動済み / 起動した
- **■ 要点:** 開く URL
- **■ 次にやること:** 認証・データ準備が要るときのみ

## やらないこと

- 修正（→ `/proto-fix`）
- commit / デプロイ

## Subagent hint

- **Browser MCP**: スクショ・レイアウト確認が必要なとき
