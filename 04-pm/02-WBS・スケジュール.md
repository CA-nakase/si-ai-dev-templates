# WBS・スケジュール

| 項目 | 内容 |
|------|------|
| **プロジェクト名** | {{GITHUB_ORG}}/{{REPO_NAME}} |
| **文書版** | 1.0 |
| **最終更新** | （記入） |
| **参照** | [開発プラン.md](../{{DOCS_PLAN}}) §6 |

---

## 1. WBS（作業分解構造）

### 1.1 フェーズ一覧

| WBS | フェーズ | 概要 | 担当 | 開始 | 終了 | 進捗 | 状態 |
|-----|----------|------|------|------|------|------|------|
| 1.0 | Phase 0 | Git 初期化・GitHub 連携 | | | | | |
| 2.0 | Phase A | AGENTS.md, Rules, Skills | | | | | |
| 3.0 | Phase P | UI プロトタイプ・UI要件確定 | | | | | |
| 4.0 | Phase B | Prisma, allocation/, Vitest | | | | | |
| 5.0 | Phase C | Assignment API（409 等） | | | | | |
| 6.0 | Phase D | 本番 UI（API 接続） | | | | | |
| 7.0 | Phase F | Dockerfile, Cloud SQL, Cloud Run | | | | | |
| 8.0 | Phase G | GitHub Actions CI/CD | | | | | |
| 9.0 | Phase H | Phase 2（認証・実績等） | | | | | |

### 1.2 詳細 WBS（例：Phase B）

| WBS | タスク | 成果物 | 工数(h) | 依存 | 担当 | 状態 |
|-----|--------|--------|---------|------|------|------|
| 4.1 | Prisma スキーマ設計 | schema.prisma | | 3.0 | | |
| 4.2 | マイグレーション | migrations/ | | 4.1 | | |
| 4.3 | periods.ts 実装 | lib/allocation/periods.ts | | 3.0 | | |
| 4.4 | aggregate.ts 実装 | lib/allocation/aggregate.ts | | 4.3 | | |
| 4.5 | Vitest 追加 | *.test.ts | | 4.4 | | |

※ 各フェーズについて同様の表を追加する。

---

## 2. マイルストーン

```mermaid
gantt
    title {{GITHUB_ORG}}/{{REPO_NAME}} MVP（目安）
    dateFormat YYYY-MM-DD
    section 計画・UI
    Phase 0 GitHub           :m0, 2026-05-15, 1d
    Phase A コンテキスト       :m1, 2026-05-16, 2d
    Phase P UIプロトタイプ     :m2, 2026-05-18, 2d
    section 開発
    Phase B ドメイン・DB       :m3, 2026-05-19, 2d
    Phase C API               :m4, 2026-05-21, 2d
    Phase D 本番UI            :m5, 2026-05-23, 1d
    section インフラ
    Phase F Cloud Run         :m6, 2026-05-24, 3d
    Phase G CI/CD             :m7, 2026-05-27, 2d
```

| # | マイルストーン | 完了条件 | 計画日 | 実績日 | 状態 |
|---|----------------|----------|--------|--------|------|
| MS1 | UI 要件確定 | UI要件.md に確定事項が記載 | | | |
| MS2 | ローカル API 動作 | CRUD + 409 が Postman/curl で確認 | | | |
| MS3 | ローカル E2E | プロトタイプ UI が API 接続 | | | |
| MS4 | Cloud Run 初回デプロイ | dev URL で画面表示 | | | |
| MS5 | MVP 完了 | CI/CD 自動デプロイ成功 | | | |

---

## 3. 依存関係・クリティカルパス

| 先行 | 後続 | 依存の理由 |
|------|------|------------|
| Phase P（UI要件確定） | Phase C（409 仕様） | 100% 超の API 挙動は UI 合意後 |
| Phase B（Prisma） | Phase C（API） | DB スキーマが API の前提 |
| Phase C | Phase D | UI が API に接続 |
| Phase D | Phase F | 動作確認後にコンテナ化 |
| Phase F | Phase G | デプロイ先確定後に Actions 設定 |

**クリティカルパス（目安）:** P → B → C → D → F → G

---

## 4. バッファ・切り戻し計画

| リスクシナリオ | 切り戻し（MVP 最小） | 判断者 |
|----------------|----------------------|--------|
| Cloud Run 遅延 | ローカル MVP + GitHub CI のみ | PM |
| UI 要件未確定 | Phase C は GET のみ先行、409 は後追い | テックリード |
| 工数不足 | Phase H 機能は Phase 2 に延期 | スポンサー |

---

## 5. 更新履歴

| 日付 | 版 | 変更内容 | 変更者 |
|------|-----|----------|--------|
| | 1.0 | 初版作成 | |
