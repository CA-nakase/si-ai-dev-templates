# SI AI 開発テンプレート（Cursor）

SI（システムインテグレーション）開発で Cursor AI エージェントを使うときの、**汎用テンプレート集**です。  
特定プロジェクト（ドメイン・インフラ名）に依存しない形で、Rules / Skills / 文書構成 / PM 資料を抜き出しています。

## 由来

[AIDD_PJ-RMS_3G1U](https://github.com/CA-nakase/AIDD_PJ-RMS_3G1U) などの AI 駆動 SI プロジェクトで実際に使っていたコンテキストを一般化したものです。

## 使い方（新規プロジェクト）

```bash
# 1. このリポジトリをコピーまたは submodule として取り込む
git clone https://github.com/CA-nakase/si-ai-dev-templates.git _templates
cp -R _templates/.cursor your-project/.cursor
cp _templates/AGENTS.md.template your-project/AGENTS.md
# 01-docs / 04-pm は必要なフォルダだけコピーし、{{PLACEHOLDER}} を置換

# 2. プレースホルダを置換（例）
#    {{PROJECT_NAME}} {{GITHUB_ORG}}/{{REPO_NAME}} {{APP_PATH}} など
```

詳細チェックリスト: [templates/new-project-checklist.md](templates/new-project-checklist.md)

## ディレクトリ構成

```
si-ai-dev-templates/
├── README.md                 # 本ファイル
├── AGENTS.md.template        # エージェント向けプロジェクト設計書
├── .cursor/
│   ├── README.md             # Rules / Skills の運用
│   ├── rules/                # 短い制約（.mdc）
│   └── skills/               # 多段ワークフロー（SKILL.md）
├── 01-docs/                  # 要件・計画・UI（テンプレート）
├── 04-pm/                    # PM 文書（テンプレート）
└── templates/
    └── new-project-checklist.md
```

## 含まれるもの

| カテゴリ | 内容 | プロジェクト固有か |
|----------|------|-------------------|
| **Rules** | 表示中心の応答、セットアップ進捗、強制処理実行、スタック規約 | スタック規約のみ要カスタム |
| **Skills** | 文書同期、UIレビュー、プロトタイプ修正/表示/本番化、CI、クラウドデプロイ、PRレビュー、要件トレーサビリティ | パス・クラウド名は要カスタム |
| **01-docs** | 要件定義書・開発プラン・UI要件 | `{{...}}` 置換 |
| **04-pm** | 憲章・WBS・進捗・課題・リスク・変更・ステークホルダー・品質・会議録 | ほぼそのまま使える |

## Cursor 層の使い分け（要約）

| 層 | 役割 |
|----|------|
| **AGENTS.md** | 文書優先順位・リポジトリ構成・作業方針 |
| **Rules** | 常時または glob 付きの短い制約 |
| **Skills** | フェーズ横断の手順（`/slash` または自動参照） |
| **Subagents** | explore / shell / Browser への委譲 |

## ライセンス

社内・学習用途を想定。利用時は各プロジェクトの秘密情報をテンプレートに書き戻さないこと。
