# Detailed Design: DbAnalysysMcp.Server

## Document Control

| Field | Value |
| --- | --- |
| Target csproj | DbAnalysysMcp.Server |
| Subsystem Name | 設定管理（SS-CONF） / 検索機能（SS-SRCH）一部 |
| Related Spec | openspec/specs/config-management-spec.md, openspec/specs/search-function-spec.md |
| Version | 0.1.0 |
| Status | Draft |
| Author | GitHub Copilot |
| Reviewer | - |
| Created Date | 2026-06-24 |
| Updated Date | 2026-06-24 |

## Design Overview

本 csproj は MCP サーバーのエントリポイントであり、次の責務を持つ。

- 起動時に MCP 設定 JSON の起動引数（args）または環境変数（env）から接続文字列を読み取り、必須項目欠落チェックを行う（SS-CONF）
- バリデーション済み接続文字列を DI コンテナにシングルトンとして登録し、Infrastructure 層へ伝達する（SS-CONF）
- 6 本の MCP 検索ツールを公開し、MCP クライアントからの検索要求を Application 層へ振り分ける（SS-SRCH）
- 例外を MCP エラーレスポンスに変換し、スタックトレース・接続文字列の値を除去する（SS-SRCH）

実装順序・担当割りはここでは定義しない。

## Class Diagram

```plantuml
!include diagrams/server-class.puml
```

## Traceability Summary

> **要件 ID プレフィックス規則（REV-004 対応）** — `CONF-REQ-xxx` は openspec/specs/config-management-spec.md の `REQ-xxx`、`SRCH-REQ-xxx` は openspec/specs/search-function-spec.md の `REQ-xxx` に対応する。

| Requirement ID | Design Element ID | Class / Component | Activity ID | Error ID | Test Design ID | Coverage Status |
| --- | --- | --- | --- | --- | --- | --- |
| CONF-REQ-001 | DSG-SRV-001, DSG-SRV-002, DSG-SRV-006 | Program, McpConfigurationReader, IEnvironment | ACT-SRV-001 | ERR-SRV-001 | TST-SRV-001, TST-SRV-002, TST-SRV-003 | Covered |
| CONF-REQ-002 | DSG-SRV-002, DSG-SRV-007 | McpConfigurationReader, ConfigurationValidationException | ACT-SRV-001 | ERR-SRV-001 | TST-SRV-004 | Covered |
| CONF-REQ-003 | DSG-SRV-001, DSG-INF-005 | Program, ConnectionSettings (→ DSG-INF-005) | ACT-SRV-001 | - | TST-SRV-001 | Covered |
| CONF-REQ-004 | DSG-SRV-001, DSG-INF-005 | Program, ConnectionSettings (→ DSG-INF-005) | ACT-SRV-001 | - | TST-SRV-005 | Covered |
| SRCH-REQ-001 | DSG-SRV-004 | McpSearchTools | - | - | TST-SRV-006 | Covered |
| SRCH-REQ-003 | DSG-SRV-004 | McpSearchTools | ACT-SRV-002 | - | TST-SRV-006 | Covered |
| SRCH-REQ-007 | DSG-SRV-004 | McpSearchTools | ACT-SRV-002 | ERR-SRV-003 | TST-SRV-007 | Covered |
| SRCH-REQ-011 | DSG-SRV-005 | McpErrorConverter | ACT-SRV-002 | ERR-SRV-002, ERR-SRV-003 | TST-SRV-008, TST-SRV-009 | Covered |
| SRCH-REQ-013 | DSG-SRV-004 | McpSearchTools | - | - | TST-SRV-006 | Covered |

## Class and Component Structure

| Design Element ID | Class / Component | Responsibility | Inputs | Outputs | Dependencies | Related Requirement IDs |
| --- | --- | --- | --- | --- | --- | --- |
| DSG-SRV-001 | Program | アプリ起動・IHost 構築・DI 構成の起点。McpConfigurationReader を呼び出し ConnectionSettings を singleton 登録する。バリデーション失敗時は起動を中断する | string[] args, 環境変数 | -（ホスト起動 または 起動失敗） | McpConfigurationReader, IHost, DI コンテナ | CONF-REQ-001〜004 |
| DSG-SRV-002 | McpConfigurationReader | args の `--connection-string` 名前付き引数を優先して読む。なければ環境変数 `DBANALYSIS_CONNECTION_STRING` を読む。両方未設定なら ConfigurationValidationException を投げる | string[] args, IEnvironment | ConnectionSettings（DSG-INF-005） | IEnvironment（DSG-SRV-006） | CONF-REQ-001, CONF-REQ-002 |
| DSG-SRV-004 | McpSearchTools | 6 本の `[McpServerTool]` メソッドを持つクラス。search_tables / search_views / search_procedures / search_columns / search_constraints / search_dependencies を提供する。各ツールの XML コメントにパラメータ説明・動作・デフォルト値を記載する | MCP ToolCall 引数（search_query, schema, match_mode, search_target） | MCP CallToolResponse | ISearchService, McpErrorConverter | SRCH-REQ-001, SRCH-REQ-003, SRCH-REQ-007, SRCH-REQ-013 |
| DSG-SRV-005 | McpErrorConverter | 例外を MCP エラーレスポンス（IsError=true）へ変換する。メッセージはエラー種別のみ記載し、スタックトレース・接続文字列の値を除去する | Exception | CallToolResponse (IsError=true) | - | SRCH-REQ-011 |
| DSG-SRV-006 | IEnvironment | 環境変数へのアクセスを抽象化するインターフェース。`string? GetEnvironmentVariable(string name)` を定義する。McpConfigurationReader がこのインターフェース経由で環境変数を参照することでテスト時のモック注入を可能にする（REV-010 対応） | - | string?（変数値または null） | - | CONF-REQ-001 |
| DSG-SRV-007 | ConfigurationValidationException | 接続文字列の必須項目欠落時に McpConfigurationReader が投げる例外クラス。継承元は `Exception` とする（REV-011 対応） | - | - | - | CONF-REQ-002 |

> Note: `ConnectionSettings`（DSG-INF-005）は Infrastructure csproj で定義される（旧 DSG-SRV-003 から移動）。Server 層は Infrastructure を参照してこの型を使用する。循環依存の回避については DD-SRV-006 を参照。

## Actor and Activity Design

### Actor Mapping

| Activity ID | Actor / Class | Responsibility | Trigger | Related Requirement IDs |
| --- | --- | --- | --- | --- |
| ACT-SRV-001 | Program | 起動時設定読み込みと DI 構築 | アプリ起動 | CONF-REQ-001〜004 |
| ACT-SRV-001 | McpConfigurationReader | args/env から接続文字列を取得・バリデーション | Program からの呼び出し | CONF-REQ-001, CONF-REQ-002 |
| ACT-SRV-002 | McpSearchTools | MCP 要求受け取り・パラメータ解析・ISearchService 委譲・MCP 形式への変換 | MCP クライアントからのツール呼び出し | SRCH-REQ-001, SRCH-REQ-003, SRCH-REQ-007, SRCH-REQ-013 |
| ACT-SRV-002 | McpErrorConverter | 例外を MCP エラーレスポンスへ変換 | McpSearchTools がキャッチした例外 | SRCH-REQ-011 |

### Activity Diagram

**ACT-SRV-001: 起動シーケンス**

```plantuml
!include diagrams/server-act-srv-001.puml
```

**ACT-SRV-002: 検索ツール呼び出しシーケンス**

```plantuml
!include diagrams/server-act-srv-002.puml
```

## Error Design

| Error ID | Related Requirement IDs | Related Design Element IDs | Trigger Condition | Handling Strategy | Propagation | Recovery / Logging |
| --- | --- | --- | --- | --- | --- | --- |
| ERR-SRV-001 | CONF-REQ-002 | DSG-SRV-002 | args と env の両方に接続文字列が未設定 | ConfigurationValidationException を投げる。メッセージに接続文字列の値を含めない | Program が catch し exit code 非 0 で終了 | エラー種別メッセージをコンソールへ出力 |
| ERR-SRV-002 | SRCH-REQ-011 | DSG-SRV-004, DSG-SRV-005 | DB 接続失敗・タイムアウト | McpSearchTools が例外をキャッチし McpErrorConverter へ渡す | MCP クライアントへ MCP エラーレスポンス返却。上位へ伝播しない | エラー種別のみをレスポンスに含める。スタックトレース・接続文字列値を除去する |
| ERR-SRV-003 | SRCH-REQ-011 | DSG-SRV-004, DSG-SRV-005 | 不正パラメータ（必須パラメータ search_query 欠落等） | McpSearchTools がバリデーション失敗を検出し McpErrorConverter へ渡す | MCP クライアントへ MCP エラーレスポンス返却 | エラー種別・パラメータ名のみ含める |

## Test Design

| Test Design ID | Related Requirement IDs | Related Design Element IDs | Scenario | Expected Result | Test Type |
| --- | --- | --- | --- | --- | --- |
| TST-SRV-001 | CONF-REQ-001, CONF-REQ-003 | DSG-SRV-002, DSG-INF-005 | args に `--connection-string <value>` を設定して McpConfigurationReader を呼ぶ | ConnectionSettings.ConnectionString に設定値が格納される | Unit |
| TST-SRV-002 | CONF-REQ-001 | DSG-SRV-002 | args なし、env `DBANALYSIS_CONNECTION_STRING=<value>` で McpConfigurationReader を呼ぶ | ConnectionSettings.ConnectionString に env 値が格納される | Unit |
| TST-SRV-003 | CONF-REQ-001 | DSG-SRV-002 | args と env に異なる値を設定して McpConfigurationReader を呼ぶ | args の値が ConnectionSettings に格納される（args 優先） | Unit |
| TST-SRV-004 | CONF-REQ-002 | DSG-SRV-002 | args と env の両方未設定で McpConfigurationReader を呼ぶ | ConfigurationValidationException が投げられ、メッセージに接続文字列の値が含まれない | Unit |
| TST-SRV-005 | CONF-REQ-004 | DSG-SRV-001, DSG-INF-005 | 起動後に env `DBANALYSIS_CONNECTION_STRING` を別の値に変更する | ConnectionSettings.ConnectionString が変わらない（起動時の値を保持） | Unit |
| TST-SRV-006 | SRCH-REQ-001, SRCH-REQ-003, SRCH-REQ-013 | DSG-SRV-004 | MCP クライアントが接続してツール一覧を取得する | search_tables / search_views / search_procedures / search_columns / search_constraints / search_dependencies の 6 ツールが存在し、検索以外のツールが含まれない。各ツールにパラメータ説明・デフォルト値が記載されている | Integration |
| TST-SRV-007 | SRCH-REQ-007 | DSG-SRV-004 | search_query のみ指定して各ツールを呼び出す | schema=全対象・match_mode=prefix・search_target=name_only のデフォルト値で処理される | Unit |
| TST-SRV-008 | SRCH-REQ-011 | DSG-SRV-004, DSG-SRV-005 | ISearchService をモックして DB 接続失敗例外を投げさせてツール呼び出し | MCP エラーレスポンスが返り、レスポンスにスタックトレース・接続文字列値が含まれない | Unit |
| TST-SRV-009 | SRCH-REQ-011 | DSG-SRV-004, DSG-SRV-005 | 必須パラメータ search_query を省略してツール呼び出し | MCP エラーレスポンスが返る | Unit |

## Design Decisions and Open Issues

| ID | Type | Description | Impacted Requirement IDs | Status |
| --- | --- | --- | --- | --- |
| DD-SRV-001 | Decision | args と env の優先順位：`--connection-string` 名前付き args を優先し、未設定の場合は env `DBANALYSIS_CONNECTION_STRING` を参照する。CONF-REQ-001 の Open Question を解決 | CONF-REQ-001 | Closed |
| DD-SRV-002 | Decision | 接続文字列の args 形式：`--connection-string <value>` の名前付き引数とする | CONF-REQ-001 | Closed |
| DD-SRV-003 | Decision | 環境変数名：`DBANALYSIS_CONNECTION_STRING` | CONF-REQ-001 | Closed |
| DD-SRV-004 | Decision | エラーメッセージは英語統一とする（REV-007 対応）。MCP クライアントが IDE（英語インターフェース前提）であるため英語が適切。例：`"Connection string is not configured. Set '--connection-string' argument or 'DBANALYSIS_CONNECTION_STRING' environment variable."` | CONF-REQ-002 | Closed |
| DD-SRV-005 | Decision | MCP SDK：ModelContextProtocol (.NET) の `[McpServerTool]` 属性を使用する | SRCH-REQ-001, SRCH-REQ-003 | Closed |
| DD-SRV-006 | Decision | ConnectionSettings の帰属 csproj を Infrastructure に変更（REV-009 対応）。旧 DSG-SRV-003 を廃止し Infrastructure csproj の DSG-INF-005 として再定義する。`InfrastructureServiceExtensions.AddInfrastructure(ConnectionSettings)` が Infrastructure に定義されているため、型定義も Infrastructure に置くことで Server → Infrastructure → Server の循環依存を回避できる | CONF-REQ-003, CONF-REQ-004 | Closed |
| DD-SRV-007 | Decision | IEnvironment 抽象化の採用（REV-010 対応）。McpConfigurationReader は `System.Environment.GetEnvironmentVariable()` を直接呼ばず、`IEnvironment`（DSG-SRV-006）経由で取得する。これにより TST-SRV-002・TST-SRV-005 のテストで環境変数をモック可能にする | CONF-REQ-001 | Closed |

## Approval

| Role | Name | Decision | Date | Notes |
| --- | --- | --- | --- | --- |
| Author | GitHub Copilot | - | 2026-06-24 | - |
| Reviewer | - | - | - | - |
