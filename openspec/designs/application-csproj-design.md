# Detailed Design: DbAnalysysMcp.Application

## Document Control

| Field | Value |
| --- | --- |
| Target csproj | DbAnalysysMcp.Application |
| Subsystem Name | 検索機能（SS-SRCH） |
| Related Spec | openspec/specs/search-function-spec.md |
| Version | 0.1.0 |
| Status | Draft |
| Author | GitHub Copilot |
| Reviewer | - |
| Created Date | 2026-06-24 |
| Updated Date | 2026-06-24 |

## Design Overview

本 csproj は検索ビジネスロジックの中心であり、次の責務を持つ。

- 検索パラメータ（search_query / schema / match_mode / search_target）を解釈し、リポジトリへの問い合わせ条件を構成する
- リポジトリから取得したスキーマオブジェクト群に対してマッチング（exact / prefix）を行う
- 完全一致を前方一致より優先した順序で結果を返す
- 結果を共通出力形式（type / schema / name + ツール固有追加項目）へ投影する

本 csproj は DB 接続・設定読み込みを担わない。それぞれ Infrastructure 層・Server 層の責務とする。
実装順序・担当割りはここでは定義しない。

## Class Diagram

```plantuml
!include diagrams/application-class.puml
```

## Traceability Summary

> **要件 ID プレフィックス規則（REV-004 対応）** — `SRCH-REQ-xxx` は openspec/specs/search-function-spec.md の `REQ-xxx` に対応する。

| Requirement ID | Design Element ID | Class / Component | Activity ID | Error ID | Test Design ID | Coverage Status |
| --- | --- | --- | --- | --- | --- | --- |
| SRCH-REQ-002 | DSG-APP-001, DSG-APP-002 | ISearchService, SearchService | ACT-APP-001 | ERR-APP-001 | TST-APP-001, TST-APP-002 | Covered |
| SRCH-REQ-004 | DSG-APP-007, DSG-APP-011 | SearchTargetFieldSelector, SearchTarget | ACT-APP-001 | - | TST-APP-006, TST-APP-007 | Covered |
| SRCH-REQ-005 | DSG-APP-004 | SchemaObjectResult | - | - | TST-APP-009 | Covered |
| SRCH-REQ-006 | DSG-APP-004 | SchemaObjectResult | - | - | TST-APP-009, TST-APP-010 | Covered |
| SRCH-REQ-007 | DSG-APP-003, DSG-APP-010, DSG-APP-011 | SearchParameters, MatchMode, SearchTarget | ACT-APP-001 | - | TST-APP-003, TST-APP-004 | Covered |
| SRCH-REQ-008 | DSG-APP-005, DSG-APP-006, DSG-APP-010 | SearchMatcher, SearchRanker, MatchMode | ACT-APP-001 | - | TST-APP-001, TST-APP-002, TST-APP-012 | Covered |
| SRCH-REQ-009 | DSG-APP-006 | SearchRanker | ACT-APP-001 | - | TST-APP-005 | Covered |
| SRCH-REQ-010 | DSG-APP-002 | SearchService | ACT-APP-001 | - | TST-APP-008 | Covered |
| SRCH-REQ-002, SRCH-REQ-006 | DSG-APP-009 | SchemaObject | - | - | TST-APP-009 | Covered |
| SRCH-REQ-003 | DSG-APP-012 | ObjectType | - | - | TST-APP-010 | Covered |
| SRCH-REQ-012 | DSG-APP-005, DSG-APP-006, DSG-APP-007 | SearchMatcher, SearchRanker, SearchTargetFieldSelector | - | - | 設計構造で担保（実行テスト不要） | Covered |

## Class and Component Structure

| Design Element ID | Class / Component | Responsibility | Inputs | Outputs | Dependencies | Related Requirement IDs |
| --- | --- | --- | --- | --- | --- | --- |
| DSG-APP-001 | ISearchService | 検索サービスの公開インターフェース。`Task<IReadOnlyList<SchemaObjectResult>> SearchAsync(ObjectType type, SearchParameters parameters, CancellationToken ct)` を定義する | - | - | - | SRCH-REQ-002 |
| DSG-APP-002 | SearchService | ISearchService を実装する。ISchemaRepository からオブジェクト一覧を取得し、SearchRanker.Rank(candidates, query, target, mode) を呼び出してマッチング・絞り込み・ランキングを行い、結果を投影する。SearchMatcher は直接参照せず SearchRanker 経由でのみ使用する。結果件数に上限を設けず全件返す | ObjectType, SearchParameters | IReadOnlyList\<SchemaObjectResult\> | ISchemaRepository, SearchRanker, SearchTargetFieldSelector | SRCH-REQ-002, SRCH-REQ-010 |
| DSG-APP-003 | SearchParameters | 検索入力パラメータを保持するイミュータブルレコード。`record SearchParameters(string Query, string? Schema, MatchMode Mode, SearchTarget Target)` | - | Query, Schema, Mode, Target | - | SRCH-REQ-007 |
| DSG-APP-004 | SchemaObjectResult | 検索結果の出力レコード。`record SchemaObjectResult(string Type, string Schema, string Name, IReadOnlyDictionary<string, string?> AdditionalProperties)`。詳細オブジェクトの展開は含めない | - | Type, Schema, Name, AdditionalProperties | - | SRCH-REQ-005, SRCH-REQ-006 |
| DSG-APP-005 | SearchMatcher | マッチングロジックを提供する静的クラス。`IsExactMatch(string field, string query)` と `IsPrefixMatch(string field, string query)` を提供する。比較は OrdinalIgnoreCase（大文字小文字を区別しない） | string field, string query | bool | - | SRCH-REQ-008 |
| DSG-APP-006 | SearchRanker | `MatchMode` に応じてマッチング結果を絞り込み・並び替える。`Rank(IEnumerable<SchemaObject> candidates, string query, SearchTarget target, MatchMode mode)` を提供する。mode=Exact の場合は完全一致のみ返す。mode=Prefix の場合は exactMatches を先頭、prefixMatches（exact 除く）を後続で結合して返す | IEnumerable\<SchemaObject\>, string query, SearchTarget, MatchMode | IReadOnlyList\<SchemaObject\> | SearchMatcher, SearchTargetFieldSelector | SRCH-REQ-008, SRCH-REQ-009 |
| DSG-APP-007 | SearchTargetFieldSelector | SearchTarget の値に応じて検索対象フィールド（Name / Comment）を選択する。PostgreSQL では alias が存在しないため name_and_alias は name_only 相当、all は name_and_comment 相当で動作する（DD-APP-001 参照） | SchemaObject, SearchTarget | IEnumerable\<string\>（検索対象フィールド値） | - | SRCH-REQ-004 |
| DSG-APP-008 | ISchemaRepository | DB からスキーマオブジェクト一覧を取得するリポジトリインターフェース。`Task<IReadOnlyList<SchemaObject>> GetObjectsAsync(ObjectType type, string? schema, CancellationToken ct)` を定義する。Infrastructure 層が実装する | - | - | - | SRCH-REQ-002 |
| DSG-APP-009 | SchemaObject | リポジトリが返す内部ドメインモデル。`record SchemaObject(ObjectType Type, string Schema, string Name, string? Comment, IReadOnlyDictionary<string, string?> Properties)` | - | Type, Schema, Name, Comment, Properties | - | SRCH-REQ-002, SRCH-REQ-006 |
| DSG-APP-010 | MatchMode | 検索モードを表す enum。`Exact`（完全一致）/ `Prefix`（前方一致）の 2 値 | - | - | - | SRCH-REQ-008 |
| DSG-APP-011 | SearchTarget | 検索対象フィールドを表す enum。`NameOnly` / `NameAndAlias` / `NameAndComment` / `All` の 4 値 | - | - | - | SRCH-REQ-004 |
| DSG-APP-012 | ObjectType | スキーマオブジェクト種別を表す enum。`Table` / `View` / `Procedure` / `Column` / `Constraint` / `Dependency` の 6 値 | - | - | - | SRCH-REQ-003 |

### SchemaObjectResult の AdditionalProperties 定義

| ObjectType | 追加キー | 内容 |
| --- | --- | --- |
| Table | tableType | "BASE TABLE" / "FOREIGN" 等 |
| View | （なし） | - |
| Procedure | routineType | "FUNCTION" / "PROCEDURE" |
| Column | tableName, dataType, ordinalPosition | 所属テーブル名・データ型・列順 |
| Constraint | tableName, constraintType | 所属テーブル名・"PRIMARY KEY" / "FOREIGN KEY" / "UNIQUE" / "CHECK" |
| Dependency | dependentType, referencedSchema, referencedName | 依存元種別・参照先スキーマ・参照先名 |

## Actor and Activity Design

### Actor Mapping

| Activity ID | Actor / Class | Responsibility | Trigger | Related Requirement IDs |
| --- | --- | --- | --- | --- |
| ACT-APP-001 | SearchService | 検索オーケストレーション（リポジトリ取得→マッチング→ランキング→投影） | ISearchService.SearchAsync 呼び出し（Server 層から） | SRCH-REQ-002, SRCH-REQ-004, SRCH-REQ-008, SRCH-REQ-009, SRCH-REQ-010 |
| ACT-APP-001 | SearchTargetFieldSelector | SearchTarget に基づき検索対象フィールドを選択 | SearchService からの呼び出し | SRCH-REQ-004 |
| ACT-APP-001 | SearchMatcher | exact / prefix マッチング判定 | SearchRanker からの呼び出し | SRCH-REQ-008 |
| ACT-APP-001 | SearchRanker | exact 先頭・prefix 後続の順序付け | SearchService からの呼び出し | SRCH-REQ-009 |

### Activity Diagram

**ACT-APP-001: 検索サービス処理フロー**

```plantuml
!include diagrams/application-act-app-001.puml
```

**SearchTargetFieldSelector: PostgreSQL での動作規則**

| SearchTarget 値 | 検索対象フィールド（PostgreSQL） |
| --- | --- |
| NameOnly | Name のみ |
| NameAndAlias | Name のみ（alias 非サポート、DD-APP-001 参照） |
| NameAndComment | Name または Comment |
| All | Name または Comment（alias 非サポート、DD-APP-001 参照） |

## Error Design

| Error ID | Related Requirement IDs | Related Design Element IDs | Trigger Condition | Handling Strategy | Propagation | Recovery / Logging |
| --- | --- | --- | --- | --- | --- | --- |
| ERR-APP-001 | SRCH-REQ-002 | DSG-APP-002, DSG-APP-008 | ISchemaRepository が DB 例外を投げる（接続失敗・タイムアウト等） | Application 層では例外をキャッチしない。そのまま Server 層へ伝播させる | Server 層（McpSearchTools）が受け取り McpErrorConverter で MCP エラーレスポンスへ変換する | - |

## Test Design

| Test Design ID | Related Requirement IDs | Related Design Element IDs | Scenario | Expected Result | Test Type |
| --- | --- | --- | --- | --- | --- |
| TST-APP-001 | SRCH-REQ-008 | DSG-APP-005, DSG-APP-010 | リポジトリが ["foo", "foobar", "bar"] を返し match_mode=exact, query="foo" で SearchService を呼ぶ | 結果 ["foo"] のみ返る | Unit |
| TST-APP-002 | SRCH-REQ-008 | DSG-APP-005, DSG-APP-010 | リポジトリが ["foo", "foobar", "bar"] を返し match_mode=prefix, query="foo" で SearchService を呼ぶ | 結果 ["foo", "foobar"] が返る | Unit |
| TST-APP-003 | SRCH-REQ-007 | DSG-APP-003, DSG-APP-008 | schema="public" を指定して SearchService を呼ぶ | ISchemaRepository.GetObjectsAsync に schema="public" が渡る | Unit |
| TST-APP-004 | SRCH-REQ-007 | DSG-APP-003, DSG-APP-008 | schema=null（未指定）で SearchService を呼ぶ | ISchemaRepository.GetObjectsAsync に schema=null が渡り全スキーマ対象になる | Unit |
| TST-APP-005 | SRCH-REQ-009 | DSG-APP-006 | 完全一致 "foo" と前方一致 "foobar" が存在する結果に対して SearchRanker を mode=Prefix で呼ぶ | 結果先頭が "foo"（完全一致）、次に "foobar"（前方一致） | Unit |
| TST-APP-006 | SRCH-REQ-004 | DSG-APP-007, DSG-APP-011 | search_target=name_only で SearchService を呼ぶ | Name フィールドのみ検索対象となり Comment フィールドは無視される | Unit |
| TST-APP-007 | SRCH-REQ-004 | DSG-APP-007, DSG-APP-011 | search_target=name_and_comment で、Name は不一致・Comment は一致するオブジェクトを含む場合 | Comment 一致のオブジェクトが結果に含まれる | Unit |
| TST-APP-008 | SRCH-REQ-010 | DSG-APP-002 | リポジトリが N 件の一致オブジェクトを返す | 結果が N 件すべて含まれる | Unit |
| TST-APP-009 | SRCH-REQ-005, SRCH-REQ-006 | DSG-APP-004 | SearchService が返す SchemaObjectResult の構造を確認する | 各結果に Type・Schema・Name が含まれ、ネストされた詳細オブジェクトが含まれない | Unit |
| TST-APP-010 | SRCH-REQ-006 | DSG-APP-004, DSG-APP-012 | ObjectType=Table で検索した結果を確認する | 結果の Type フィールドが "TABLE" である | Unit |
| TST-APP-011 | SRCH-REQ-004 | DSG-APP-007, DSG-APP-011 | search_target=name_and_alias（PostgreSQL）で SearchService を呼ぶ | Name フィールドのみ検索対象となる（alias=name_only 相当） | Unit |
| TST-APP-012 | SRCH-REQ-008 | DSG-APP-006, DSG-APP-010 | ["foo", "foobar", "bar"] を候補として SearchRanker を mode=Exact, query="foo" で呼ぶ | 結果に "foo" のみ含まれ "foobar" は含まれない | Unit |

## Design Decisions and Open Issues

| ID | Type | Description | Impacted Requirement IDs | Status |
| --- | --- | --- | --- | --- |
| DD-APP-001 | Decision | PostgreSQL は schema オブジェクトに alias を持たないため、`SearchTarget.NameAndAlias` は `NameOnly` 相当、`SearchTarget.All` は `NameAndComment` 相当で動作させる。SRCH-REQ-004 Open Question を解決 | SRCH-REQ-004 | Closed |
| DD-APP-002 | Decision | マッチング比較は `StringComparison.OrdinalIgnoreCase`（大文字小文字を区別しない）とする | SRCH-REQ-008 | Closed |
| DD-APP-003 | Decision | 検索結果の件数上限を設けず、一致した全件を返す | SRCH-REQ-010 | Closed |
| DD-APP-004 | Decision | `SchemaObjectResult.AdditionalProperties` は `IReadOnlyDictionary<string, string?>` 型とする。ツール固有の追加項目はここに格納し、Server 層で MCP レスポンスへシリアライズする | SRCH-REQ-006 | Closed |
| DD-APP-005 | Open Issue | 将来的に PostgreSQL 以外のプロバイダを追加した場合、alias の扱い（DD-APP-001 の動作）を再検討する必要がある | SRCH-REQ-004 | Open |
| DD-APP-006 | Decision | match_mode フィルタリングは SearchRanker.Rank() が MatchMode 引数を受け取って処理する。mode=Exact は exactMatches のみ返す。mode=Prefix は exactMatches ++ prefixMatches を返す。REV-001 指摘を解消 | SRCH-REQ-008 | Closed |

## Approval

| Role | Name | Decision | Date | Notes |
| --- | --- | --- | --- | --- |
| Author | GitHub Copilot | - | 2026-06-24 | - |
| Reviewer | - | - | - | - |
