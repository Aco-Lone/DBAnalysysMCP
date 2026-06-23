# Detailed Design: DbAnalysysMcp.Infrastructure

## Document Control

| Field | Value |
| --- | --- |
| Target csproj | DbAnalysysMcp.Infrastructure |
| Subsystem Name | DB 接続管理（SS-CONN） / 検索機能（SS-SRCH）リポジトリ実装 |
| Related Spec | openspec/specs/db-connection-spec.md, openspec/specs/search-function-spec.md |
| Version | 0.1.0 |
| Status | Draft |
| Author | GitHub Copilot |
| Reviewer | - |
| Created Date | 2026-06-24 |
| Updated Date | 2026-06-24 |

## Design Overview

本 csproj は DB アクセスの具体的な実装を担い、次の責務を持つ。

- 検索要求ごとに EF Core の `AppDbContext` を生成し、処理完了後に Dispose する（SS-CONN）
- 設定管理サブシステムから受け取った接続文字列（`ConnectionSettings`）を保持し、`AppDbContext` 生成時に使用する（SS-CONN）
- PostgreSQL（Npgsql）をプロバイダとして EF Core 接続を実装する（SS-CONN）
- Application 層が定義した `ISchemaRepository` インターフェースを実装し、PostgreSQL システムカタログからスキーマオブジェクト一覧を取得する（SS-SRCH）
- `ISchemaRepository` 抽象化により、将来の DB プロバイダ切り替えを Application 層コード変更なしで実現する（SS-CONN）

本 csproj は設定読み取り・バリデーションを担わない（Server 層の責務）。
エラーのリトライは行わない。例外はそのまま Application → Server 層へ伝播させる（SS-CONN スコープ外）。
実装順序・担当割りはここでは定義しない。

## Class Diagram

```plantuml
!include diagrams/infrastructure-class.puml
```

## Traceability Summary

> **要件 ID プレフィックス規則（REV-004 対応）** — `CONN-REQ-xxx` は openspec/specs/db-connection-spec.md の `REQ-xxx`、`SRCH-REQ-xxx`（ISchemaRepository 実装）は openspec/specs/search-function-spec.md の `REQ-xxx` に対応する。

| Requirement ID | Design Element ID | Class / Component | Activity ID | Error ID | Test Design ID | Coverage Status |
| --- | --- | --- | --- | --- | --- | --- |
| CONN-REQ-001 | DSG-INF-001, DSG-INF-002, DSG-INF-003 | AppDbContext, IDbContextFactory\<AppDbContext\>, PostgresSchemaRepository | ACT-INF-001 | ERR-INF-001, ERR-INF-002 | TST-INF-001, TST-INF-002 | Covered |
| CONN-REQ-002 | DSG-INF-002, DSG-INF-004, DSG-INF-005 | IDbContextFactory\<AppDbContext\>, InfrastructureServiceExtensions, ConnectionSettings | ACT-INF-001 | - | TST-INF-003 | Covered |
| CONN-REQ-003 | DSG-INF-001, DSG-INF-002 | AppDbContext, NpgsqlDbContextOptions | ACT-INF-001 | - | TST-INF-004 | Covered |
| CONN-REQ-004 | DSG-APP-008, DSG-INF-003 | ISchemaRepository（Application 層）, PostgresSchemaRepository | - | - | TST-INF-005 | Covered |

> Note: `DSG-APP-008`（ISchemaRepository）は Application csproj に定義される。本 csproj の `PostgresSchemaRepository`（DSG-INF-003）が実装する。CONN-REQ-004 はこの構造で担保する。
>
> Note: `ConnectionSettings`（DSG-INF-005）は本 csproj で定義される。Server 層の `McpConfigurationReader`（DSG-SRV-002）が読み取った接続文字列を基に生成し `AddInfrastructure()` へ渡す。型定義を Infrastructure に置くことで循環依存（Server → Infrastructure → Server）を回避する（REV-009 対応）。

## Class and Component Structure

| Design Element ID | Class / Component | Responsibility | Inputs | Outputs | Dependencies | Related Requirement IDs |
| --- | --- | --- | --- | --- | --- | --- |
| DSG-INF-001 | AppDbContext | EF Core の DbContext を継承した最小実装。エンティティモデルは持たない。メタデータ取得用の `Database.SqlQuery<T>()` 呼び出し基盤として機能する | DbContextOptions\<AppDbContext\> | - | EF Core | CONN-REQ-001, CONN-REQ-003 |
| DSG-INF-002 | EF Core IDbContextFactory\<AppDbContext\> | EF Core 標準の `IDbContextFactory<AppDbContext>`。`AddDbContextFactory<AppDbContext>()` で DI 登録する。`CreateDbContext()` が呼ばれるたびに新しい AppDbContext を生成する。CONN-REQ-001 の Open Question（AddDbContext vs AddDbContextFactory）を解決し、AddDbContextFactory を採用する | ConnectionSettings | AppDbContext インスタンス | EF Core, Npgsql | CONN-REQ-001, CONN-REQ-002 |
| DSG-INF-003 | PostgresSchemaRepository | `ISchemaRepository` を実装する。`IDbContextFactory<AppDbContext>` から検索ごとに AppDbContext を生成し、パラメータ化 SQL クエリでスキーマオブジェクト一覧を取得した後 Dispose する | ObjectType, string? schema, CancellationToken | IReadOnlyList\<SchemaObject\> | IDbContextFactory\<AppDbContext\> | CONN-REQ-001, CONN-REQ-004 |
| DSG-INF-004 | InfrastructureServiceExtensions | DI 登録をまとめる静的拡張メソッド。`AddInfrastructure(ConnectionSettings)` を提供する。`AddDbContextFactory<AppDbContext>`（Npgsql + 接続文字列）と `PostgresSchemaRepository`（ISchemaRepository 実装）を登録する | ConnectionSettings（DSG-INF-005） | - | EF Core, Npgsql | CONN-REQ-002, CONN-REQ-003 |
| DSG-INF-005 | ConnectionSettings | 検証済み接続文字列を保持するイミュータブル値オブジェクト。`record ConnectionSettings(string ConnectionString)` として定義する。Server 層で生成され `AddInfrastructure()` のパラメータとして渡される。旧 DSG-SRV-003 から移動（REV-009 対応） | - | string ConnectionString | - | CONN-REQ-002 |

### PostgresSchemaRepository: ObjectType 別クエリ方針

| ObjectType | 主な参照先 | 取得する SchemaObject フィールド |
| --- | --- | --- |
| Table | `information_schema.tables` + `pg_description`（コメント） | schema, name, comment, tableType |
| View | `information_schema.views` + `pg_description` | schema, name, comment |
| Procedure | `information_schema.routines` + `pg_description` | schema, name, comment, routineType |
| Column | `information_schema.columns` + `pg_description`（col_description） | schema（tableSchema）, name（columnName）, comment, tableName, dataType, ordinalPosition |
| Constraint | `information_schema.table_constraints` | schema, name, comment=null, tableName, constraintType |
| Dependency | `pg_catalog.pg_depend`（deptype IN ('n','a')）でリレーション間依存に限定（classid = refclassid = 'pg_class'::regclass）。依存元: d.objid → pg_class.relname・relkind・relnamespace → pg_namespace.nspname。参照先: d.refobjid → pg_class.relname → pg_namespace.nspname | schema, name, dependentType（relkind より変換）, referencedSchema, referencedName |

**クエリ実装方針：**

- `AppDbContext.Database.SqlQuery<T>(FormattableString)` を使用する（EF Core 8 標準。FormattableString によるパラメータ化でインジェクションを防ぐ）
- schema 引数が null の場合は WHERE 句のスキーマフィルタを省略する
- コメント取得方式（REV-003 対応）：Table / View / Procedure は `LEFT JOIN pg_description pd ON pd.objoid = <oid> AND pd.objsubid = 0`（オブジェクトレベルコメント）。Column は `col_description(<table_oid>, ordinal_position)` 関数（objsubid が列番号のため JOIN より簡潔）。Constraint / Dependency はコメント非対応（NULL 固定）
- Dependency クエリは `pg_depend` を起点に `pg_class` / `pg_namespace` を JOIN して依存元・参照先を解決する

## Actor and Activity Design

### Actor Mapping

| Activity ID | Actor / Class | Responsibility | Trigger | Related Requirement IDs |
| --- | --- | --- | --- | --- |
| ACT-INF-001 | PostgresSchemaRepository | AppDbContext 生成・SQL 実行・SchemaObject 変換・Dispose | ISchemaRepository.GetObjectsAsync 呼び出し（Application 層から） | CONN-REQ-001, CONN-REQ-002, CONN-REQ-003 |
| ACT-INF-001 | IDbContextFactory\<AppDbContext\> | AppDbContext の生成 | PostgresSchemaRepository.CreateDbContext() 呼び出し | CONN-REQ-001 |

### Activity Diagram

**ACT-INF-001: リポジトリによる検索ごとの DbContext 生成・破棄フロー**

```plantuml
!include diagrams/infrastructure-act-inf-001.puml
```

## Error Design

| Error ID | Related Requirement IDs | Related Design Element IDs | Trigger Condition | Handling Strategy | Propagation | Recovery / Logging |
| --- | --- | --- | --- | --- | --- | --- |
| ERR-INF-001 | CONN-REQ-001 | DSG-INF-002, DSG-INF-003 | DB 接続失敗（ホスト未到達・認証失敗等）。AppDbContext 生成または SQL 実行時に NpgsqlException が発生 | Infrastructure 層ではキャッチしない。リトライも行わない（SS-CONN スコープ外） | Application → Server 層へ伝播。Server 層で MCP エラーレスポンスへ変換 | ログは Server 層が担う |
| ERR-INF-002 | CONN-REQ-001 | DSG-INF-002, DSG-INF-003 | クエリタイムアウト（NpgsqlException またはTaskCanceledException） | Infrastructure 層ではキャッチしない | Application → Server 層へ伝播 | - |

## Test Design

| Test Design ID | Related Requirement IDs | Related Design Element IDs | Scenario | Expected Result | Test Type |
| --- | --- | --- | --- | --- | --- |
| TST-INF-001 | CONN-REQ-001 | DSG-INF-002, DSG-INF-003 | PostgresSchemaRepository.GetObjectsAsync を呼んだとき | IDbContextFactory.CreateDbContext() が 1 回呼ばれた後、using スコープで AppDbContext が Dispose されること | Unit |
| TST-INF-002 | CONN-REQ-001 | DSG-INF-003 | PostgresSchemaRepository.GetObjectsAsync を 3 回連続で呼ぶ | AppDbContext が 3 回それぞれ生成・Dispose される（1 コンテキストの使い回しは行われない） | Unit |
| TST-INF-003 | CONN-REQ-002 | DSG-INF-002, DSG-INF-004 | 有効な接続文字列を ConnectionSettings に設定して InfrastructureServiceExtensions.AddInfrastructure を呼び、PostgresSchemaRepository を解決する | 接続文字列が AppDbContext に設定されており、DB へ接続できること | Integration |
| TST-INF-004 | CONN-REQ-003 | DSG-INF-001, DSG-INF-002 | PostgreSQL（Npgsql）を使って AppDbContext 経由でクエリ実行 | EF Core 経由で PostgreSQL への接続・クエリ実行が正常に動作する | Integration |
| TST-INF-005 | CONN-REQ-004 | DSG-APP-008, DSG-INF-003 | Application 層コードが ISchemaRepository のみを参照し、PostgresSchemaRepository を直接参照しない | プロバイダを PostgresSchemaRepository から別実装へ差し替えても Application 層のコードを変更しなくてよいこと（DI 登録の変更のみ） | - （設計検証） |
| TST-INF-006 | CONN-REQ-003 | DSG-INF-003 | ObjectType=Table で GetObjectsAsync を呼び、テーブル一覧を取得する | information_schema.tables の内容が SchemaObject として返り、schema・name・tableType が含まれる | Integration |
| TST-INF-007 | CONN-REQ-003 | DSG-INF-003 | ObjectType=Column で schema="public" を指定して GetObjectsAsync を呼ぶ | public スキーマのカラム一覧が返り、tableName・dataType・ordinalPosition が含まれる | Integration |

## Design Decisions and Open Issues

| ID | Type | Description | Impacted Requirement IDs | Status |
| --- | --- | --- | --- | --- |
| DD-INF-001 | Decision | `AddDbContext` と `AddDbContextFactory` の選択：検索ごとに AppDbContext を生成・破棄するため `AddDbContextFactory<AppDbContext>()` を採用する。CONN-REQ-001 の Open Question を解決 | CONN-REQ-001 | Closed |
| DD-INF-002 | Decision | プロバイダ切り替えの抽象化：`IDbContextFactory<AppDbContext>` を Infrastructure 内部の実装詳細とし、Application 層との境界は `ISchemaRepository`（DSG-APP-008）で行う。CONN-REQ-004 の抽象化形を解決 | CONN-REQ-004 | Closed |
| DD-INF-003 | Decision | メタデータ取得クエリ：`AppDbContext.Database.SqlQuery<T>(FormattableString)` を使用してパラメータ化クエリを実行する。SQL インジェクションを防ぐために文字列連結の SQL は禁止する | CONN-REQ-001, CONN-REQ-003 | Closed |
| DD-INF-004 | Decision | Dependency クエリ設計を確定（REV-002 対応）。① deptype フィルタ：`'n'`（通常依存）と `'a'`（自動依存）を対象とし、`'i'`（内部依存）は除外する。② 対象リレーション：`classid = 'pg_class'::regclass` かつ `refclassid = 'pg_class'::regclass` でリレーション間依存のみに限定する。③ 依存元: `d.objid → pg_class.relname・relkind → pg_namespace.nspname` で解決。④ 参照先: `d.refobjid → pg_class.relname → pg_namespace.nspname` で解決 | CONN-REQ-003 | Closed |
| DD-INF-005 | Decision | コメント取得方式をObjectType 別に確定（REV-003 対応）。Table / View / Procedure：`LEFT JOIN pg_description pd ON pd.objoid = <oid> AND pd.objsubid = 0`（オブジェクトレベルコメント）。Column：`col_description(<table_oid>, ordinal_position)` 関数（列番号指定のため JOIN より簡潔）。Constraint / Dependency：コメント非対応のため NULL 固定 | CONN-REQ-003 | Closed |
| DD-INF-006 | Decision | ConnectionSettings の帰属 csproj を Infrastructure に確定（REV-009 対応）。`InfrastructureServiceExtensions.AddInfrastructure(ConnectionSettings)` の引数型を Infrastructure 内で定義することで循環依存（Server → Infrastructure → Server）を回避する。旧 DSG-SRV-003 を廃止し DSG-INF-005 として本 csproj に移動する | CONN-REQ-002 | Closed |

## Approval

| Role | Name | Decision | Date | Notes |
| --- | --- | --- | --- | --- |
| Author | GitHub Copilot | - | 2026-06-24 | - |
| Reviewer | - | - | - | - |
