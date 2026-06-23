# Review Record: G1 Design Review — 2026-06-24

## Review Control

| Field | Value |
| --- | --- |
| Gate Type | G1 Design Review |
| Target Document | openspec/designs/application-csproj-design.md, openspec/designs/infrastructure-csproj-design.md, openspec/designs/server-csproj-design.md |
| Target csproj | DbAnalysysMcp.Application / DbAnalysysMcp.Infrastructure / DbAnalysysMcp.Server |
| Review Date | 2026-06-24 |
| Reviewer | GitHub Copilot |
| Review Result | **Rework**（第 2 回レビュー — REV-001〜008 解消確認済。新規指摘 REV-009 Major） |

## Traceability Check Summary

| Item | Count | Notes |
| --- | --- | --- |
| Untraced Requirement IDs | 0 | 全 21 要件（CONF×4 / CONN×4 / SRCH×13）にカバレッジあり。プレフィックス規則（CONF-REQ/CONN-REQ/SRCH-REQ）適用済み（REV-004 解消） |
| Untraced Design Element IDs | 0 | DSG-APP-009・DSG-APP-012 が Application Traceability Summary に追加済み（REV-005 解消） |
| Post-G2 Notes | - | - |
| Total Findings | 11（REV-001〜011。うち REV-001〜008 Closed） | |

### 要件カバレッジ一覧

| 仕様書 | 仕様 REQ ID | 設計参照 ID | 設計書 | Status |
| --- | --- | --- | --- | --- |
| config-management-spec.md | REQ-001 | CONF-REQ-001 | server-csproj-design.md | Covered |
| config-management-spec.md | REQ-002 | CONF-REQ-002 | server-csproj-design.md | Covered |
| config-management-spec.md | REQ-003 | CONF-REQ-003 | server-csproj-design.md | Covered |
| config-management-spec.md | REQ-004 | CONF-REQ-004 | server-csproj-design.md | Covered |
| db-connection-spec.md | REQ-001 | CONN-REQ-001 | infrastructure-csproj-design.md | Covered |
| db-connection-spec.md | REQ-002 | CONN-REQ-002 | infrastructure-csproj-design.md | Covered |
| db-connection-spec.md | REQ-003 | CONN-REQ-003 | infrastructure-csproj-design.md | Covered |
| db-connection-spec.md | REQ-004 | CONN-REQ-004 | infrastructure-csproj-design.md | Covered |
| search-function-spec.md | REQ-001 | SRCH-REQ-001 | server-csproj-design.md | Covered |
| search-function-spec.md | REQ-002 | SRCH-REQ-002 | application-csproj-design.md | Covered |
| search-function-spec.md | REQ-003 | SRCH-REQ-003 | server-csproj-design.md + application-csproj-design.md | Covered |
| search-function-spec.md | REQ-004 | SRCH-REQ-004 | application-csproj-design.md | Covered |
| search-function-spec.md | REQ-005 | SRCH-REQ-005 | application-csproj-design.md | Covered |
| search-function-spec.md | REQ-006 | SRCH-REQ-006 | application-csproj-design.md | Covered |
| search-function-spec.md | REQ-007 | SRCH-REQ-007 | application-csproj-design.md + server-csproj-design.md | Covered |
| search-function-spec.md | REQ-008 | SRCH-REQ-008 | application-csproj-design.md | Covered（REV-001 解消済） |
| search-function-spec.md | REQ-009 | SRCH-REQ-009 | application-csproj-design.md | Covered |
| search-function-spec.md | REQ-010 | SRCH-REQ-010 | application-csproj-design.md | Covered |
| search-function-spec.md | REQ-011 | SRCH-REQ-011 | server-csproj-design.md | Covered |
| search-function-spec.md | REQ-012 | SRCH-REQ-012 | application-csproj-design.md | Covered（設計構造で担保・REV-006 解消済） |
| search-function-spec.md | REQ-013 | SRCH-REQ-013 | server-csproj-design.md | Covered |

## Findings

| Review ID | Severity | Return Target | Requirement IDs | Design Element IDs | Plan Item IDs | Test IDs | Cause Category | Root Cause | Finding | Action | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| REV-001 | Major | Design | SRCH-REQ-008 | DSG-APP-002, DSG-APP-006, ACT-APP-001 | - | TST-APP-001, TST-APP-002 | 要件解釈の誤り / アクティビティ図と設計本文の矛盾 | `SearchRanker.Rank()` に `MatchMode` が含まれず、match_mode=exact 時の絞り込み担当が不明確 | DSG-APP-006 に `MatchMode mode` 引数追加、ACT-APP-001 に mode 分岐を追記 | DD-APP-006 Closed。DSG-APP-006 に Rank(candidates, query, target, mode) 定義済み。ACT-APP-001 に Exact/Prefix 分岐追加済み | Closed |
| REV-002 | Major | Design | CONN-REQ-003 | DSG-INF-003 | - | TST-INF-006 | テスト設計の不足 / 要件解釈の誤り | DD-INF-004 が Open のまま。Dependency 用 `pg_depend` クエリの JOIN 条件・`deptype` フィルタが未確定 | `pg_depend` 起点の JOIN 条件・deptype フィルタを確定し DD-INF-004 を Closed にする | DD-INF-004 Closed。deptype='n'/'a'、classid/refclassid フィルタ、JOIN 条件を設計書に記載済み | Closed |
| REV-003 | Minor | Design | CONN-REQ-003 | DSG-INF-003 | - | - | テスト設計の不足 | DD-INF-005 が Open のまま。ObjectType 別コメント取得方式（LEFT JOIN vs 関数）が未確定 | ObjectType ごとの方式を確定し DD-INF-005 を Closed にする | DD-INF-005 Closed。Table/View/Procedure は LEFT JOIN pg_description、Column は col_description() 関数と設計書に記載済み | Closed |
| REV-004 | Minor | Minor Fix | 全仕様 REQ-001〜REQ-013 | 全 DSG-xxx | - | - | Traceability | 仕様書側 REQ ID が非グローバル。CONF-REQ / CONN-REQ / SRCH-REQ との対応が不明確 | Traceability Summary に「仕様書内 ID → 設計参照 ID」備考を追加するか、要件 ID をグローバル一意化する | 各設計書の Traceability Summary に「要件 ID プレフィックス規則（REV-004 対応）」注記を追加済み | Closed |
| REV-005 | Minor | Minor Fix | SRCH-REQ-002, SRCH-REQ-003 | DSG-APP-009, DSG-APP-012 | - | - | Traceability | DSG-APP-009・DSG-APP-012 が Application Traceability Summary に未記載 | Traceability Summary に DSG-APP-009・DSG-APP-012 の行を追加する | application-csproj-design.md Traceability Summary に DSG-APP-009 / DSG-APP-012 の行を追加済み | Closed |
| REV-006 | Minor | Minor Fix | SRCH-REQ-012 | DSG-APP-005, DSG-APP-006, DSG-APP-007 | - | - | Traceability | Traceability Summary の SRCH-REQ-012 行で Test Design ID が空欄なのに Coverage Status が Covered | Test Design ID 欄に説明を追記するか設計検証テスト ID を割り当てる | 「設計構造で担保（実行テスト不要）」を Test Design ID 欄に記載済み | Closed |
| REV-007 | Minor | Minor Fix | CONF-REQ-002 | DSG-SRV-002 | - | TST-SRV-004 | Output Format | DD-SRV-004 が Open のまま。エラーメッセージの言語が未確定 | エラーメッセージの言語方針を記述し DD-SRV-004 を Closed にする | DD-SRV-004 Closed。英語統一・メッセージ例を設計書に記載済み | Closed |
| REV-008 | Minor | Design | 全要件（CONF-REQ / CONN-REQ / SRCH-REQ） | 全 DSG-APP-xxx, 全 DSG-INF-xxx, 全 DSG-SRV-xxx | - | - | Output Format | 全 3 設計書に PlantUML クラス図が存在しないため依存方向の視覚的検証が不可 | 各設計書に PlantUML クラス図セクションを追加する | application-class.puml / infrastructure-class.puml / server-class.puml を作成し各設計書に include 済み | Closed |
| **REV-009** | **Major** | **Design** | CONF-REQ-001, CONF-REQ-003, CONN-REQ-002 | DSG-SRV-003, DSG-INF-004 | - | TST-SRV-001, TST-SRV-003 | Traceability / 責務境界違反 | `server-class.puml` と `infrastructure-class.puml` の両方が `ConnectionSettings` を自 csproj パッケージ内に定義している（二重定義）。DSG-SRV-003 が ConnectionSettings を Server コンポーネントとして定義している一方、`InfrastructureServiceExtensions.AddInfrastructure(ConnectionSettings)` は Infrastructure 側で定義されており、Infrastructure が Server の型を参照すると Server → Infrastructure → Server の循環依存が生じる | ConnectionSettings の帰属 csproj を Infrastructure（または Application）に一本化し、server-class.puml と DSG-SRV-003 を修正すること。infrastructure-csproj-design.md に ConnectionSettings の DSG-INF-xxx エントリを追加すること | **Open** |
| REV-010 | Minor | Minor Fix | CONF-REQ-001 | DSG-SRV-002 | - | TST-SRV-002, TST-SRV-005 | Output Format | DSG-SRV-002 の Inputs に `IEnvironment` が記載されているが、Class and Component Structure テーブルおよび server-class.puml に IEnvironment の設計要素定義が存在しない。テスタビリティの根拠（環境変数を差し替え可能にする設計判断）が設計書から確認できない | Class and Component Structure テーブルに DSG-SRV-006（IEnvironment）エントリを追加し、server-class.puml に IEnvironment インターフェースを追記すること | Open |
| REV-011 | Minor | Minor Fix | CONF-REQ-002 | DSG-SRV-002, ERR-SRV-001 | - | TST-SRV-004 | Output Format | `ConfigurationValidationException` が server-class.puml と ERR-SRV-001 で参照されているが、Class and Component Structure テーブルに DSG-SRV-xxx エントリが存在しない | Class and Component Structure テーブルに DSG-SRV-007（ConfigurationValidationException）エントリを追加すること | Open |

## Gate Checklist

### G1 Design Review

- [x] Requirements are fully reflected in design.（全 21 要件に設計要素が存在）
- [x] Requirement IDs are unique and fully traced.（CONF/CONN/SRCH プレフィックス適用済み。全要件カバレッジ確認済み — REV-004 解消）
- [ ] Class responsibilities and dependency directions are valid.（ISchemaRepository の依存逆転は適切。ただし ConnectionSettings の二重定義により循環依存リスクあり — REV-009）
- [x] Activity diagram matches the document body.（全アクティビティ図が設計本文と整合。ACT-APP-001 の MatchMode 分岐追加済み — REV-001 解消）
- [x] Error design is sufficient.（全 3 設計書で異常系・伝播方針・機密情報除去が明記されている）
- [x] Test design is sufficient.（全要件にテスト設計 ID が存在。SRCH-REQ-012 は「設計構造で担保」と明示済み — REV-006 解消）
- [x] Testability is ensured.（インターフェース経由でモック可能。ISchemaRepository・ISearchService 経由の分離は適切）

## Decision Summary

| Type | Count |
| --- | --- |
| Findings to return to design | 1（REV-009） |
| Findings to return to plan | 0 |
| Findings to return to code | 0 |
| Findings to return to test | 0 |
| Minor fixes only | 2（REV-010, REV-011） |

## Approval

| Role | Name | Decision | Date | Notes |
| --- | --- | --- | --- | --- |
| Reviewer | GitHub Copilot | Rework | 2026-06-24 | REV-009（Major）の解消後に再レビューを実施すること。REV-010・011 は同回転での対応を推奨 |
| Author | - | Acknowledged | - | - |

---

## Rework 指示サマリー（第 2 回）

G1 承認に必要な対応（**Rework 必須**）：

1. **REV-009** — `ConnectionSettings` の帰属 csproj を Infrastructure（または Application）に一本化すること。
   - `server-class.puml` の `ConnectionSettings` を Server パッケージから削除し、Infrastructure または Application パッケージへの参照として表記すること
   - `server-csproj-design.md` の DSG-SRV-003 を削除または修正し、DSG-SRV-003 を正しい帰属 csproj 設計書に移動すること
   - `infrastructure-csproj-design.md` の Class and Component Structure テーブルに `ConnectionSettings` の DSG-INF-xxx エントリを追加すること
   - **根拠**: Infrastructure が `AddInfrastructure(ConnectionSettings)` を定義している以上、ConnectionSettings の型所有者は Infrastructure でなければならない。Server に置くと Server → Infrastructure → Server の循環依存が発生する

Minor Fix（同回転での対応を推奨）：

- **REV-010**: server-csproj-design.md Class 表に `IEnvironment` の DSG-SRV-006 エントリを追加し、`server-class.puml` に `IEnvironment` インターフェースと McpConfigurationReader からの依存矢印を追記すること
- **REV-011**: server-csproj-design.md Class 表に `ConfigurationValidationException` の DSG-SRV-007 エントリを追加すること

---

## 変更履歴

| 回次 | 日付 | 結果 | 変更概要 |
| --- | --- | --- | --- |
| 第 1 回 | 2026-06-24 | Rework | REV-001〜008 記録。Major: REV-001（MatchMode 欠落）, REV-002（pg_depend 未確定）。Design 返却: REV-001/002/003/008 |
| 第 2 回 | 2026-06-24 | Rework | REV-001〜008 全 Closed を確認。新規 Major REV-009（ConnectionSettings 循環依存）を追加。新規 Minor Fix REV-010/011 を追加 |
