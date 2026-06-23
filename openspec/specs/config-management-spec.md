# Subsystem Spec: 設定管理

## Document Control

| Field | Value |
| --- | --- |
| Subsystem Name | 設定管理 |
| Subsystem ID | SS-CONF |
| Version | 0.1.0 |
| Status | Approved |
| Author | GitHub Copilot |
| Reviewer | Yuki Nihonyanagi |
| Created Date | 2026-06-24 |
| Updated Date | 2026-06-24 |

## Purpose

本サブシステムは、MCP サーバー起動時に各 IDE の MCP サーバー設定 JSON（起動引数・環境変数）から接続情報を読み取り、バリデーションを行い、DB 接続管理サブシステムへ渡す責務を持つ。設定は起動時に 1 度だけ読み込みアプリ内でキャッシュする。

## Scope and Boundaries

### In Scope

- MCP 起動引数（args）および環境変数（env）からの接続文字列読み取り
- 必須項目の欠落チェック（バリデーション）
- 検証済み設定の DB 接続管理サブシステムへの受け渡し
- アプリ起動時の 1 回読み込みとキャッシュ

### Out of Scope

- 設定ファイル（appsettings.json 等）の読み取り
- 実行時の設定再読み込み（ホットリロード）
- 接続文字列の暗号化・難読化
- 設定 UI の提供
- 接続以外の設定項目の管理（検索動作設定等）

### External Systems and Interfaces

| Interface ID | Target | Description | Direction | Notes |
| --- | --- | --- | --- | --- |
| IF-001 | IDE MCP サーバー設定 JSON | 起動引数・環境変数経由の設定受け取り | Inbound | アプリ起動時に 1 回 |
| IF-002 | DB 接続管理サブシステム（SS-CONN） | 検証済み接続文字列の提供 | Outbound | アプリ起動時に 1 回渡す |

## Requirements

| Requirement ID | Type | Requirement | Rationale | Acceptance Criteria | Priority | Status | Source |
| --- | --- | --- | --- | --- | --- | --- | --- |
| REQ-001 | Functional | システムは MCP サーバー起動時に、起動引数（args）または環境変数（env）から接続文字列を読み取ること | IDE ごとの MCP 設定 JSON で接続先を指定できるようにする | args または env に接続文字列を設定した状態で起動したとき、その値が読み取られること | Must | Draft | search-requirements.md REQ-011（変更：設定ファイル → MCP 設定 JSON 起動引数/環境変数） |
| REQ-002 | Functional | システムは読み取った設定値の必須項目欠落チェックを行い、不正な場合は起動を失敗させること | 不完全な設定で起動した場合に接続エラーが検索時まで発覚しないことを防ぐ | 接続文字列が設定されていない状態で起動したとき、起動プロセスがエラーで終了すること | Must | Draft | 新規 |
| REQ-003 | Functional | システムは検証済みの接続設定を DB 接続管理サブシステムに渡すこと | 接続情報の取得責務と接続生成責務を分離する | 検証済みの接続文字列が DB 接続管理サブシステムへ正しく渡され、接続に成功すること | Must | Draft | 新規 |
| REQ-004 | Functional | システムは設定値を起動時に 1 度だけ読み込み、アプリ内でキャッシュすること | 設定読み取りの重複コストを避け、設定ソースへの依存を起動時に閉じ込める | 起動後に設定ソース（環境変数等）を変更しても、実行中の設定値が変わらないこと | Should | Draft | Dig セッション決定 |

## Requirement Notes

| Requirement ID | Notes | Open Questions |
| --- | --- | --- |
| REQ-001 | args と env の両方に値が設定されている場合の優先順位は詳細設計で定義する。 | args と env が競合した場合どちらを優先するかを詳細設計で決定すること |
| REQ-002 | 起動失敗時のエラーメッセージに接続文字列の値（パスワード等）を含めないこと。セキュリティ上の要件として扱う。 | - |

## Non-Functional Considerations

| Requirement ID | Category | Target | Measurement |
| --- | --- | --- | --- |
| REQ-002 | Security | エラーメッセージに機密情報（接続文字列の値）を含めない | 起動失敗メッセージにパスワード等の具体値が含まれないこと |
| REQ-004 | Performance | 設定読み取りを起動時の 1 回に限定する | キャッシュ設計で担保（詳細設計で確認） |

## Change History

| Date | Version | Change Summary | Related Requirement IDs |
| --- | --- | --- | --- |
| 2026-06-24 | 0.1.0 | 初版作成。3 サブシステム分割時に新規作成（search-requirements.md REQ-011 を取り込み） | REQ-001〜REQ-004 |

## Approval

| Role | Name | Decision | Date | Notes |
| --- | --- | --- | --- | --- |
| Author | - | - | - | - |
| Reviewer | - | - | - | - |
