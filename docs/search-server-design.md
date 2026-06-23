## Architecture

### 1. Overview

本章では、DB解析用の検索専用 MCP サーバーの設計について記載する。

要件の中心は次の3点
- 検索対象はライブDB接続で取得する
- 返却は一覧のみとし、詳細展開はしない
- 完全一致を優先し、次に前方一致を返す

このため、検索ロジックを単純に保ちつつ、DB接続と検索処理の境界を明確にする構成を採用する。

DB 接続は検索要求ごとに都度生成し、処理完了後に破棄する。
接続の再利用は DB プロバイダ側のプール機構に委ね、アプリケーション側は接続のライフサイクルを持たない。

### 2. Language / Framework / Library

- 採用言語：C#
- 採用フレームワーク：.NET 8
- 主な利用ライブラリ：
  - MCP サーバー実装用 SDK
  - Entity Framework Core
  - Microsoft.Extensions.Hosting
  - Microsoft.Extensions.DependencyInjection
  - Microsoft.Extensions.Logging

#### 2.1 Policy

- 全文検索ライブラリは使わない
- ORM は EF Core を採用する
- クエリ表現は LINQ を中心にする
- メタデータ取得だけは必要最小限の SQL を許可する
- 外部 DB へのライブ接続を前提とする
- DB 接続は検索ごとに都度生成し、処理後に破棄する
- 検索用データはライブ問い合わせ結果をもとに一時保持する

## 3. Component Structure

今回の設計では、責務を分けつつも過剰な分割は避けるため、3つの csproj を基本とする。
- DbAnalysysMcp.Server
- DbAnalysysMcp.Application
- DbAnalysysMcp.Infrastructure

[docs/diagrams/system-architecture.puml](docs/diagrams/system-architecture.puml)

### 3.1 Common Policy

この構成では、共通する方針を先に定義し、その後に各コンポーネントの責務を説明します。

共通方針は次の通りです。

- 外部公開面は Server 層に閉じ込める
- 業務ルールは Application 層に集約する
- DB 依存と取得処理は Infrastructure 層に集約する
- 検索順位と表示項目は方針として分離する
- 接続は検索ごとに生成して破棄する
- メタデータ取得だけは必要最小限の SQL を許可する

### 3.2 Server Layer

Server 層は、MCP からの入力を受け取り、検索と取り込みのユースケースへ振り分けるインターフェースである。
外部公開面の安定性を優先し、MCP 固有の細部をこの層に閉じ込める。
MCP プロトコルの都合に引きずられないよう、起動処理、依存性注入、設定読込、ログ初期化をこの層に集約する。

### 3.3 Application Layer

Application 層は、検索条件の解釈、結果の並び替え、返却形式への整形といった業務ルールを担う。
DB の種類や接続方法に依存しない、最も変更頻度の高い方針を集める場所である。
検索順位の決定、表示項目の絞り込み、条件の組み立てをこの層で完結させ、他の層に漏れないようにする。

### 3.4 Infrastructure Layer
Infrastructure 層は、ライブ DB との接続、メタデータ取得、LINQ 実行、必要最小限の SQL 実行を担当する。
ここでは、DB プロバイダ固有の差異を吸収し、上位層が DB の違いを意識しなくて済むようにする。

検索ごとに接続を生成して破棄し、メタデータ取得だけは必要最小限の SQL を使う。
検索本体は LINQ 中心、メタデータ取得は SQL 中心という役割分担にすることで、読みやすさと取得精度の両方を確保する。

### 3.5 Common Model Policy

共通モデルは、検索対象を表す最小限の形に絞り、トークンの無駄な消費を避ける。
オブジェクト種別、スキーマ、名前、別名、コメントなど、検索結果と条件判定に必要な情報だけを持たせ、詳細表現は持ち込まない。

### 3.6 Design Patterns Adopted

- Layered Architecture
  - 依存関係を上位から下位へ一方向に保ち、DB 接続や UI の都合を業務ルールから切り離す
- Dependency Injection
  - 接続方法や取得方法を差し替えやすくし、テスト時に実 DB 依存を避けやすくする
- Policy Separation
  - 検索順位や表示項目のように変更頻度が高いルールを、個別の方針として切り出す
- Factory Pattern
  - 検索ごとに接続を生成して破棄するというライフサイクルを明確にし、接続管理を局所化する

## 4. Processing Flow

### 4.1 Import

1. 取り込みモードが接続先情報を受け取る
2. Infrastructure 層が EF Core の DbContext を生成して DB に接続する
3. Application 層が SQL で取得したメタデータを内部モデルへ変換する
4. 正規化した検索対象を CatalogIndex に格納する
5. 検索時は要求ごとに DbContext を生成し、LINQ クエリを実行した後に破棄する

### 4.2 Search

1. MCP から検索条件を受け取る
2. SearchService が CatalogIndex を走査する
3. 条件一致を抽出し、完全一致を最優先で並べる
4. 次に前方一致、その後にその他一致を並べる
5. 結果を種別、スキーマ、名前の3項目に投影して返す

## 5. Reasons for This Design

### 5.1 Easy to Adapt to Search-Specific Requirements

REQ-001、REQ-005、REQ-006 の通り、返却形式は一覧に固定されている。
そのため、リッチなオブジェクトグラフや複雑な全文検索基盤を入れる必要がない。

### 5.2 Easy to Maintain Structure Even with Live DB

REQ-002、REQ-012 を更新してライブDB接続を前提にしても、責務分離を保てば検索ロジックと接続ロジックを切り離せる。
これにより、DB 固有の差異を Infrastructure 層へ閉じ込めやすくなる。

- EF Core 
接続プール、トランザクション、プロバイダ差分の扱いを標準的な仕組みに寄せるために利用する。
DB 固有の SQL は必要最小限に抑えつつ、接続とクエリの責務を整理する。

- LINQ 
検索条件の組み立てがコード上で追いやすく、条件分岐や並び順のルールも一か所に寄せやすくするために利用する。
SQL を直接組み立てるよりも、要件変更に対する追従性と読みやすさを優先する。

- Partial use of SQL
メタデータ取得はシステムカタログや情報スキーマへの問い合わせが中心になるため、
限定的に SQL を使うことを許可する。
