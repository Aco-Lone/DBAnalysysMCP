# Subsystem Spec: 検索機能

## Document Control

| Field | Value |
| --- | --- |
| Subsystem Name | 検索機能 |
| Subsystem ID | SS-SRCH |
| Version | 0.1.0 |
| Status | Approved |
| Author | GitHub Copilot |
| Reviewer | Yuki Nihonyanagi |
| Created Date | 2026-06-24 |
| Updated Date | 2026-06-24 |

## Purpose

本サブシステムは、MCP クライアント（各 IDE）からの検索要求を受け取り、ライブ DB に直接問い合わせてスキーマオブジェクト名の一覧を返す。検索に特化した MCP ツールを 6 本公開し、詳細展開・エクスポート・複数 DB 同時検索等は対象外とする。

## Scope and Boundaries

### In Scope

- MCP ツール 6 本の公開（search_tables / search_views / search_procedures / search_columns / search_constraints / search_dependencies）
- 検索条件の解釈・条件一致の判定・結果の並び替え
- 共通出力項目（種別・スキーマ・名前）の返却
- エラー時の MCP エラーレスポンス返却

### Out of Scope

- 詳細オブジェクト展開
- 検索結果のエクスポート（CSV・JSON 出力等）
- 複数 DB 同時検索
- DDL 生成
- レコード値検索（テーブルのデータ内容の検索）
- DB 接続の生成・保持・破棄（DB 接続管理サブシステム SS-CONN の責務）
- 接続先設定の読み取り・バリデーション（設定管理サブシステム SS-CONF の責務）
- CatalogIndex・Import フロー（本サブシステムでは採用しない）

### External Systems and Interfaces

| Interface ID | Target | Description | Direction | Notes |
| --- | --- | --- | --- | --- |
| IF-001 | MCP クライアント（IDE） | 6 本の MCP ツールを通じた検索要求・応答 | Both | MCP プロトコル準拠 |
| IF-002 | DB 接続管理サブシステム（SS-CONN） | DbContext 取得・解放 | Outbound | 検索ごとに要求 |

## Requirements

| Requirement ID | Type | Requirement | Rationale | Acceptance Criteria | Priority | Status | Source |
| --- | --- | --- | --- | --- | --- | --- | --- |
| REQ-001 | Functional | システムは MCP サーバーとして動作し、検索専用の MCP ツールのみを提供すること | 利用者の認知負荷を下げ実装を単純に保つ | MCP クライアントが接続したとき、検索以外のツールが公開されていないこと | Must | Draft | search-requirements.md REQ-001 |
| REQ-002 | Functional | システムは検索要求のたびにライブ DB へ直接問い合わせること（スナップショット・キャッシュ不使用） | 常に最新のスキーマ情報を返す | DB スキーマを変更した直後の検索で、変更後の情報が返ること | Must | Draft | search-requirements.md REQ-002・REQ-012（変更：CatalogIndex 削除） |
| REQ-003 | Functional | システムは search_tables / search_views / search_procedures / search_columns / search_constraints / search_dependencies の 6 ツールを提供すること | オブジェクト種別ごとに検索対象を分けることで利用者が意図を明確に伝えられる | 6 本すべてのツールが MCP ツール一覧に含まれていること | Must | Draft | search-requirements.md REQ-003 |
| REQ-004 | Functional | 各ツールは search_target パラメータ（name_only / name_and_alias / name_and_comment / all）を受け付け、検索対象フィールドを切り替えること。デフォルトは name_only | 利用者が検索対象フィールドを用途に応じて選択できる | search_target=name_only では名前フィールドのみ、all では名前・別名・コメントのすべてを対象に検索されること | Must | Draft | search-requirements.md REQ-004（変更：search_target パラメータ化） |
| REQ-005 | Functional | 各ツールは検索結果を一覧のみで返し、詳細オブジェクトの展開は行わないこと | 返却データを最小に保ちトークン消費を抑える | 検索結果にネストされた詳細情報が含まれていないこと | Must | Draft | search-requirements.md REQ-005 |
| REQ-006 | Functional | 各ツールは共通出力項目として種別・スキーマ・名前の 3 項目を返すこと。ツール固有の追加項目は詳細設計で定義する | 最小限の出力で情報の意味が伝わる | 各ツールのレスポンスに種別・スキーマ・名前が含まれていること | Must | Draft | search-requirements.md REQ-006 |
| REQ-007 | Functional | 各ツールは入力パラメータとして search_query（必須）・schema（任意、未指定時は全スキーマ対象）・match_mode（任意、デフォルト prefix）・search_target（任意、デフォルト name_only）を受け付けること | 柔軟な絞り込みを最小パラメータで実現する | schema 未指定で全スキーマが対象になること。match_mode 未指定で prefix 動作になること。search_target 未指定で name_only 動作になること | Must | Draft | search-requirements.md REQ-007（変更：search_target 追加） |
| REQ-008 | Functional | match_mode は exact（完全一致）と prefix（前方一致）の 2 値をサポートすること | 厳密な名前検索と部分的な名前探索の両方に対応する | exact 指定時は完全一致のみ返すこと。prefix 指定時は前方一致を返すこと | Must | Draft | search-requirements.md REQ-008 |
| REQ-009 | Functional | 検索結果は完全一致を最優先とし、次に前方一致の順で返すこと | 意図した対象が先頭に来ることで利用者の確認コストを下げる | 同一 search_query で完全一致と前方一致の両方が存在する場合、完全一致が前方一致より前に並ぶこと | Must | Draft | search-requirements.md REQ-009（変更：「その他の一致」削除、2 段階のみ） |
| REQ-010 | Functional | 各ツールは検索結果件数に上限を設けず、条件に一致したものをすべて返すこと | 件数制限による情報欠落を防ぐ | 条件に一致するオブジェクトが N 件あるとき、レスポンスに N 件すべてが含まれること | Should | Draft | search-requirements.md REQ-010 |
| REQ-011 | Functional | DB 接続失敗・タイムアウト・不正パラメータ入力のいずれの場合も、MCP エラーレスポンス（エラーコード・メッセージ）を返すこと。上位には伝播させない | エラー時の動作を統一し MCP クライアントが一貫したハンドリングを行える | DB 接続失敗時に MCP エラーレスポンスが返り、スタックトレース等の内部情報が含まれないこと | Must | Draft | 新規 |
| REQ-012 | Non-Functional | システムは検索ロジックを単純で保守しやすい構成に保つこと | 変更頻度の高い検索ルールを容易に修正できるようにする | 検索条件の変更が他のコンポーネントに波及しないこと（詳細設計でクラス分離方針を規定） | Should | Draft | search-requirements.md REQ-013 |
| REQ-013 | Non-Functional | 検索パラメータと結果の対応が利用者に明確に伝わること | 利用者が何を入力すると何が返るかを理解できる | MCP ツールのパラメータ説明に検索対象・動作・デフォルト値が記載されていること | Should | Draft | search-requirements.md REQ-014 |

## Requirement Notes

| Requirement ID | Notes | Open Questions |
| --- | --- | --- |
| REQ-002 | CatalogIndex および Import フローは設計書（search-server-design.md）の記述と矛盾するため本 Spec では採用しない。設計書の該当箇所は詳細設計フェーズで削除・修正する。 | - |
| REQ-004 | search_target の候補値（name_only / name_and_alias / name_and_comment / all）は確定。PostgreSQL における「別名」の意味（コメントとの区別）を詳細設計で明確化する必要がある。 | PostgreSQL で alias をサポートしない場合の name_and_alias / all の動作（無視して name_only 相当にする等）を詳細設計で定義すること |
| REQ-006 | 各ツールで追加出力項目を持てる設計とするが、共通 3 項目は必ず返す。追加項目の定義は詳細設計に委ねる。 | - |
| REQ-009 | 元 search-requirements.md REQ-009 にあった「その他の一致」は削除。並び順は完全一致→前方一致の 2 段階のみ。 | - |

## Non-Functional Considerations

| Requirement ID | Category | Target | Measurement |
| --- | --- | --- | --- |
| REQ-002 | Availability | 常に最新スキーマを返す | ライブ DB 直接検索の設計で担保（定量基準なし） |
| REQ-011 | Security | エラー時に内部情報を漏洩しない | MCP エラーレスポンスにスタックトレース・接続文字列が含まれないこと |
| REQ-012 | Maintainability | 検索ロジックの変更が局所的であること | 詳細設計での責務分離方針で担保（定量基準なし） |

## Change History

| Date | Version | Change Summary | Related Requirement IDs |
| --- | --- | --- | --- |
| 2026-06-24 | 0.1.0 | 初版作成。search-requirements.md をもとに 3 サブシステム分割・要件精査を実施 | REQ-001〜REQ-013 |

## Approval

| Role | Name | Decision | Date | Notes |
| --- | --- | --- | --- | --- |
| Author | - | - | - | - |
| Reviewer | - | - | - | - |
