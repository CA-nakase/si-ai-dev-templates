---
name: cloud-deploy
description: SI MVP のクラウドデプロイ手順。ターミナル実行・コスト抑制・smoke test。Phase F で使用。
metadata:
  slash: /cloud-deploy
---

# クラウドデプロイ（Phase F）

[GCPターミナル操作](../../rules/GCPターミナル操作.mdc)・[GCPコスト抑制](../../rules/GCPコスト抑制.mdc) に従う。

## 前提

- [ ] ローカルで CI 相当（build/test）が通る
- [ ] `{{DOCS_OPS_DEPLOY}}` に project / region / サービス名
- [ ] Secret は GitHub Secrets または Secret Manager（名前のみ文書化）

## プレースホルダ

| 項目 | 値 |
|------|-----|
| プロバイダ | `{{CLOUD_PROVIDER}}` |
| プロジェクト | `{{CLOUD_PROJECT_ID}}` |
| リージョン | `{{CLOUD_REGION}}` |
| サービス | `{{DEPLOY_SERVICE_NAME}}` |

## デプロイフロー

```
1. ターミナルで project 確認（gcloud config get-value project）
2. ops 文書どおり build / push / deploy
3. DB マイグレーション（dev/staging 先行）
4. smoke: ヘルス URL + 主要ユーザパス1本
5. 04-pm 進捗にバージョン記録
```

## コスト（dev）

- 最小 SKU・scale-to-zero
- 使わない日は DB 停止（ops / `{{INFRA_PATH}}/scripts/`）
- 本番相当の HA は承認後のみ

## クリティカル（個別確認）

destroy、本番 DB マイグレーション、有料 SKU の新規作成

## Subagent hint

- **shell**: デプロイ CLI — クリティカルはユーザー承認後
