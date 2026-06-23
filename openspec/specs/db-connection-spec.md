# Subsystem Spec: DB 接続管理

## Document Control

| Field | Value |
| --- | --- |
| Subsystem Name | DB 接続管理 |
| Subsystem ID | SS-CONN |
| Version | 0.1.0 |
| Status | Approved |
| Author | GitHub Copilot |
| Reviewer | Yuki Nihonyanagi |
| Created Date | 2026-06-24 |
| Updated Date | 2026-06-24 |

## Purpose

本サブシステムは、EF Core の DbContext を検索要求ごとに生成・破棄する責務を持つ。検索機能サブシステムに DB アクセス手段を提供し、DB プロバイダの差異を吸収する抽象化層として機能する。

## Scope and Boundaries

### In Scope

- 検索要求ごとの DbContext 生成と処理後破棄
- 設定管理サブシステムから受け取った接続文字列の保持
- PostgreSQL（Npgsql）プロバイダによる EF Core 接続の実装
- 将来の DB プロバイダ切り替えを想定した抽象化インターフェースの提供

### Out of Scope

- アプリケーション側での接続プール管理（EF Core / Npgsql のプール機構に委ねる）
- 接続先設定の読み取り・バリデーション（設定管理サブシステム SS-CONF の責務）
- クエリの実行・結果の取得（検索機能サブシステム SS-SRCH の責務）
- エラーのリトライ（エラーは検索機能サブシステムへ伝達して MCP エラーレスポンスとする）

### External Systems and Interfaces

| Interface ID | Target | Description | Direction | Notes |
| --- | --- | --- | --- | --- |
| IF-001 | 検索機能サブシステム（SS-SRCH） | DbContext の提供 | Inbound | 検索ごとに生成要求を受け取る |
| IF-002 | 設定管理サブシステム（SS-CONF） | 検証済み接続文字列の受け取り | Inbound | アプリ起動時に 1 回 |
| IF-003 | PostgreSQL（ライブ DB） | EF Core 経由の DB 接続 | Outbound | Npgsql プロバイダ使用 |

## Requirements

| Requirement ID | Type | Requirement | Rationale | Acceptance Criteria | Priority | Status | Source |
| --- | --- | --- | --- | --- | --- | --- | --- |
| REQ-001 | Functional | システムは検索要求ごとに DbContext を生成し、処理完了後に破棄すること | 接続ライフサイクルを検索単位に閉じ込めリソースリークを防ぐ | 1 回の検索要求に対して DbContext が 1 回生成され、検索完了後に Dispose されること | Must | Draft | search-server-design.md |
| REQ-002 | Functional | システムは設定管理サブシステムから接続文字列を受け取り、内部に保持すること | 接続情報の取得責務を分離し設定変更の影響を局所化する | 設定管理から渡された接続文字列で DB に接続できること | Must | Draft | 新規 |
| REQ-003 | Functional | 初版の DB プロバイダは PostgreSQL（Npgsql）とすること | 初版スコープとして PostgreSQL を対象に定める | PostgreSQL への接続・クエリ実行が EF Core 経由で正常に動作すること | Must | Draft | Dig セッション決定 |
| REQ-004 | Constraint | DbContext 生成はプロバイダを差し替え可能な抽象化インターフェース経由で行うこと | 将来的な RDBMS 拡張（SQL Server 等）に対応できる設計を維持する | プロバイダを変更した場合に検索機能サブシステムのコードを変更しなくてよいこと（詳細設計で検証） | Should | Draft | Dig セッション決定 |

## Requirement Notes

| Requirement ID | Notes | Open Questions |
| --- | --- | --- |
| REQ-001 | EF Core の AddDbContext / AddDbContextFactory のどちらを採用するかは詳細設計で決定する。 | - |
| REQ-004 | 抽象化の具体的な形（インターフェース名・メソッドシグネチャ）は詳細設計で定義する。 | - |

## Non-Functional Considerations

| Requirement ID | Category | Target | Measurement |
| --- | --- | --- | --- |
| REQ-001 | Maintainability | DbContext のライフサイクルが一か所で管理されていること | 詳細設計での Factory / DI 設計方針で担保 |
| REQ-004 | Maintainability | プロバイダ切り替えに必要な変更が Infrastructure 層に閉じていること | 詳細設計での責務境界設計で担保 |

## Change History

| Date | Version | Change Summary | Related Requirement IDs |
| --- | --- | --- | --- |
| 2026-06-24 | 0.1.0 | 初版作成。3 サブシステム分割時に新規作成 | REQ-001〜REQ-004 |

## Approval

| Role | Name | Decision | Date | Notes |
| --- | --- | --- | --- | --- |
| Author | - | - | - | - |
| Reviewer | - | - | - | - |
