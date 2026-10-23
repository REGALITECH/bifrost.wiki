Bifrost は、OpenAI・Anthropic・Bedrock・Gemini など 20 以上の LLM プロバイダーを **1 つの OpenAI 互換 API** にまとめる AI ゲートウェイです。アプリは Bifrost だけを呼べばよく、プロバイダーの切り替え・API キーの管理・リトライ・フォールバック・予算管理・ログ取得は Bifrost が受け持ちます。

---

## 1. 全体像

```mermaid
flowchart TB
    CL["クライアント（アプリ）<br/>OpenAI SDK・Anthropic SDK・LangChain・curl など"]
    UI["Web UI<br/>（管理画面）"]

    subgraph BF["Bifrost ゲートウェイ"]
        H["HTTP 層<br/>ルーティング・認証・SDK 互換変換"]
        C["コアエンジン<br/>キュー・ワーカー・リトライ・フォールバック"]
        PL["プラグイン<br/>ガバナンス・ログ・メトリクス・キャッシュ"]
    end

    PV["LLM プロバイダー（20 以上）<br/>OpenAI・Anthropic・Bedrock・Gemini・Groq など"]
    MCP["MCP サーバー<br/>（外部ツール）"]
    DB[("Config Store / Log Store<br/>SQLite・Postgres")]
    VS[("Vector Store<br/>キャッシュ用")]
    OBS["監視<br/>Prometheus・OTel"]

    CL --> H
    UI --> H
    H --> C
    C <--> PL
    C --> PV
    C <--> MCP
    H -- "設定" --> DB
    PL -- "ログ・利用量" --> DB
    PL --> VS
    PL --> OBS
```

- アプリは今使っている SDK の接続先を Bifrost に向けるだけで使えます（例: `base_url` を `http://bifrost:8080/openai` にする）。
- 設定（プロバイダー・キー・仮想キーなど）は Config Store、リクエストのログは Log Store に保存されます。
- Web UI はバイナリに同梱されていて、同じポートで管理画面が開きます。

---

## 2. コードの構成（レイヤー）

```mermaid
flowchart TB
    T["transports/bifrost-http<br/>HTTP サーバー・ハンドラー・SDK 互換層・管理 API"]
    PL["plugins/*<br/>governance・logging・telemetry・semanticcache・otel など"]
    F["framework<br/>configstore・logstore・vectorstore・streaming・modelcatalog・tracing"]
    CO["core<br/>リクエスト処理の本体・MCP・各プロバイダー実装"]
    UI["ui<br/>React 製の管理画面（ビルドしてバイナリに埋め込み）"]

    T --> PL
    T --> F
    T --> CO
    PL --> F
    PL --> CO
    F --> CO
    UI -. "管理 API を呼ぶ" .-> T
```

| レイヤー | 役割 | 主なファイル |
|---|---|---|
| `core` | キュー投入・ワーカー・キー選択・リトライ・フォールバック・プラグイン実行・MCP | `core/bifrost.go`, `core/providers/*`, `core/mcp/*` |
| `framework` | 永続化やストリーミングなど、core の外側で使う部品 | `framework/configstore`, `framework/logstore`, `framework/streaming` |
| `plugins` | 差し込み式の機能（それぞれ独立した Go モジュール） | `plugins/governance`, `plugins/logging`, `plugins/telemetry` |
| `transports` | HTTP ゲートウェイとして動かすための層 | `transports/bifrost-http/server`, `handlers`, `integrations` |

`core` は単体の Go ライブラリとしても使えます（HTTP 層なしでアプリに組み込める）。

---

## 3. リクエストが処理される流れ

```mermaid
sequenceDiagram
    participant App as クライアント
    participant HTTP as HTTP 層
    participant Core as コア
    participant Plg as プラグイン
    participant Q as キュー
    participant W as ワーカー
    participant LLM as プロバイダー

    App->>HTTP: POST /v1/chat/completions
    HTTP->>HTTP: 前処理・認証
    HTTP->>HTTP: 共通形式に変換
    HTTP->>Core: ChatCompletionRequest
    Core->>Core: MCP ツール注入
    Core->>Plg: PreLLMHook（登録順）
    alt キャッシュヒット・予算超過など
        Plg-->>Core: その場で応答（LLM は呼ばない）
    else 通常
        Core->>Q: メッセージを投入
        Q->>W: ワーカーが取り出す
        W->>W: API キー選択
        W->>LLM: API 呼び出し
        LLM-->>W: レスポンス
        W-->>Core: 結果を返す
    end
    Core->>Plg: PostLLMHook（逆順）
    Core-->>HTTP: 共通形式のレスポンス
    HTTP->>HTTP: SDK の形式に戻す・後処理
    HTTP-->>App: レスポンス
```

ポイント:

- 前処理はトレース開始 → `HTTPTransportPreHook` → 認証の順、後処理は `HTTPTransportPostHook` です（詳しくは下のミドルウェアの順番）。
- MCP ツール注入は、MCP クライアントが設定されているときだけ行います。
- API 呼び出しが失敗したときは、設定に応じてリトライします（6 章）。
- **モデルは `プロバイダー/モデル名` で指定**します（例: `openai/gpt-4o`, `anthropic/claude-sonnet-4-5`）。
- 入口は 2 種類あります。
  - Bifrost 標準 API: `/v1/chat/completions`, `/v1/responses`, `/v1/embeddings` など（OpenAI 互換）
  - SDK 互換 API: `/openai/...`, `/anthropic/v1/messages`, `/genai/...`, `/bedrock/...`, `/langchain/...` など。各 SDK の形式のまま受け付け、内部で共通形式に変換します。
- 内部ではすべて共通形式（`BifrostRequest` / `BifrostResponse`）で扱うので、「Anthropic SDK で受けて OpenAI に送る」ような組み合わせも可能です。

### HTTP 層のミドルウェアの順番（推論エンドポイント）

```mermaid
flowchart TB
    IN(["受信"]) --> G1
    subgraph G1["全エンドポイント共通"]
        direction LR
        M1["セキュリティ<br/>ヘッダー"] --> M2["CORS"] --> M3["gzip などの<br/>展開"]
    end
    G1 --> G2
    subgraph G2["推論エンドポイント（/v1/*・/openai/* など）"]
        direction LR
        M4["トレース<br/>開始"] --> M5["HTTPTransport<br/>Pre/Post フック"] --> M6["Prometheus<br/>計測"] --> M7["認証"]
    end
    G2 --> HD["ハンドラー"]
```

---

## 4. プラグインの仕組み（玉ねぎ構造）

```mermaid
flowchart LR
    REQ(["リクエスト"]) --> PRE

    subgraph PRE["PreLLMHook（上から順に）"]
        direction TB
        a1["telemetry"] --> a2["prompts"] --> a3["logging"] --> a4["governance"] --> a5["otel"] --> a6["semanticcache"] --> a7["カスタム"]
    end

    PRE --> CALL["プロバイダー<br/>呼び出し"]
    CALL --> POST

    subgraph POST["PostLLMHook（下から順に）"]
        direction BT
        b7["カスタム"] --> b6["semanticcache"] --> b5["otel"] --> b4["governance"] --> b3["logging"] --> b2["prompts"] --> b1["telemetry"]
    end

    POST --> RES(["レスポンス"])
```

- **Pre は登録順、Post は逆順**です。最初に登録したプラグインが一番外側を包む形になります。
- 組み込みプラグインの順番は固定です（telemetry → prompts → logging → governance → otel → semanticcache → compat → maxim。無効なものは飛ばされます）。カスタムプラグインは設定の `placement` で組み込みの前（`pre_builtin`）か後（`post_builtin`、既定）に入ります。
- Pre の途中で**ショートサーキット**できます。例: semanticcache がキャッシュヒットしたらその場でレスポンスを返し、governance が予算超過ならその場でエラーを返します。この場合、Pre を実行したプラグインの Post だけが逆順に実行されます。
- プラグイン自身のエラーは警告ログに出るだけで、クライアントには返りません。

| フックの種類 | 呼ばれるタイミング |
|---|---|
| `HTTPTransportPreHook` / `PostHook` | HTTP 層で、リクエスト本文を変換する前後（HTTP ゲートウェイ利用時のみ） |
| `PreLLMHook` / `PostLLMHook` | LLM を呼ぶたび（Go SDK として使う場合も実行） |
| `PreMCPHook` / `PostMCPHook` | MCP ツールを実行するたび |
| `ObservabilityPlugin.Inject` | レスポンスを返した後、非同期でトレースを送る |

---

## 5. プロバイダーキューとワーカー

```mermaid
flowchart LR
    REQ["リクエスト"] --> SW{"どのプロバイダー?"}

    SW --> QO[["openai キュー"]]
    SW --> QA[["anthropic キュー"]]
    SW --> QB[["bedrock キュー"]]

    QO --> WO1["ワーカー"]
    QO --> WO2["ワーカー"]
    QO --> WO3["ワーカー"]
    QA --> WA1["ワーカー"]
    QA --> WA2["ワーカー"]
    QB --> WB1["ワーカー"]

    WO1 --> PO["OpenAI API"]
    WO2 --> PO
    WO3 --> PO
    WA1 --> PA["Anthropic API"]
    WA2 --> PA
    WB1 --> PB["Bedrock API"]
```

- **プロバイダーごとに専用のキュー（Go のチャネル）とワーカー群**があります。あるプロバイダーが遅い・落ちていても、ほかのプロバイダーには影響しません。
- ワーカー数とキューの長さはプロバイダーごとに設定します（`concurrency_and_buffer_size`。既定はワーカー 1000、キュー 5000）。
- キューが満杯のときは、空きを待つか、`drop_excess_requests` が有効ならすぐエラーを返します。
- 設定変更（プロバイダーの追加・更新）は再起動なしで反映されます。新しいキューとワーカーを先に起動して差し替え、古いキューに残っていたリクエストは新しいキューへ移し、古いワーカーは処理中のものが終わってから止めます。

---

## 6. キー選択とリトライ（ワーカーの中）

```mermaid
flowchart TD
    W0["ワーカーがリクエストを取り出す"] --> K["使えるキーを絞り込む<br/>（そのモデルに対応・有効なキー）"]
    K --> KS["キーを 1 つ選ぶ<br/>（weight による重み付きランダム）"]
    KS --> CALL["プロバイダー API を呼ぶ"]
    CALL --> R{"結果"}
    R -- "成功" --> OK(["結果を返す"])
    R -- "401 / 402 / 403<br/>キーが使えない" --> ROT["別のキーに切り替え<br/>待たずに再試行"]
    R -- "429<br/>レート制限" --> RL["別のキーに切り替え<br/>バックオフしてから再試行"]
    R -- "5xx・通信エラー" --> BO["同じキーで<br/>バックオフしてから再試行"]
    ROT --> CALL
    RL --> CALL
    BO --> CALL
    R -- "リトライ上限に到達<br/>または再試行しないエラー" --> NG(["エラーを返す"])
```

- 1 つのプロバイダーに複数の API キーを登録でき、`weight` に応じて分散されます。
- 特定のキーを使わせたい場合は `x-bf-api-key`（名前）や `x-bf-api-key-id`（ID）ヘッダーで指定できます。
- リトライ回数は `network_config.max_retries` で設定します（**既定は 0 = リトライしない**）。

---

## 7. フォールバック

```mermaid
flowchart TD
    S(["リクエスト<br/>model: openai/gpt-4o<br/>fallbacks: anthropic/claude-sonnet-4-5, ..."]) --> T1["primary で試す"]
    T1 --> Q1{"成功?"}
    Q1 -- "はい" --> OK(["レスポンスを返す"])
    Q1 -- "いいえ" --> F{"フォールバックしてよい?<br/>（AllowFallbacks が false でない）"}
    F -- "いいえ" --> NG(["エラーを返す"])
    F -- "はい" --> T2["次のフォールバック先で試す<br/>※プラグインも最初から実行し直す"]
    T2 --> Q2{"成功?"}
    Q2 -- "はい" --> OK
    Q2 -- "いいえ・まだ候補あり" --> T2
    Q2 -- "いいえ・候補なし" --> NG2(["primary のエラーを返す"])
```

- リトライ（同じプロバイダー内でやり直す）とフォールバック（別のプロバイダー・モデルに切り替える）は別物です。リトライを使い切って失敗したら、フォールバックに進みます。
- フォールバックのたびにプラグインが最初から再実行されます。そのため、ログやガバナンスの集計は試行ごとに 1 件ずつ記録されます。

---

## 8. ストリーミング

```mermaid
sequenceDiagram
    participant App as クライアント
    participant HTTP as HTTP 層
    participant W as ワーカー
    participant LLM as プロバイダー API

    App->>HTTP: stream: true
    HTTP->>W: キュー経由で依頼
    W->>LLM: ストリーミング用の HTTP クライアントで接続
    loop チャンクが届くたび
        LLM-->>W: SSE / イベントストリームのチャンク
        W->>W: 共通形式に変換 → PostLLMHook
        W-->>HTTP: チャンク用チャネルへ送る
        HTTP->>HTTP: HTTPTransportStreamChunkHook
        HTTP-->>App: SSE で送信
    end
    Note over W,HTTP: 最後のチャンクで全体を組み立て（accumulator）、<br/>ログやコスト計算に使う
```

- ストリーミングは通常のリクエストとは別の HTTP クライアントを使います。応答全体のタイムアウトはかけず、チャンクが一定時間来ないときだけ切断します。

---

## 9. MCP エージェントモード（ツール呼び出しの自動実行）

```mermaid
flowchart TD
    A["チャットリクエスト"] --> B["MCP サーバーのツール定義を<br/>リクエストに追加"]
    B --> C["LLM を呼ぶ"]
    C --> D{"tool_calls がある?"}
    D -- "ない" --> E(["最終回答を返す"])
    D -- "ある" --> F{"自動実行してよいツール?"}
    F -- "はい" --> G["MCP サーバーでツールを実行（並列）<br/>結果を会話履歴に追加"]
    G --> H{"最大深さ未満?"}
    H -- "はい" --> C
    H -- "いいえ" --> E
    F -- "いいえ" --> I(["tool_calls をそのまま<br/>クライアントに返す"])
```

- Bifrost は MCP クライアントとして外部の MCP サーバーにつながり、そのツールを LLM に渡します。
- 自動実行が許可されたツールだけを Bifrost が実行し、結果を付けて LLM を呼び直します。許可されていないツールは、クライアント側で判断させるためにそのまま返します。
- どのツールを使えるかは 4 段階で絞り込まれます（全体 → MCP クライアント単位 → ツール単位 → リクエストのヘッダー）。

---

## 10. ガバナンス（仮想キー・予算・レート制限）

```mermaid
flowchart TD
    R["リクエスト<br/>ヘッダー x-bf-vk: 仮想キー"] --> T["HTTPTransportPreHook<br/>仮想キーを特定し、<br/>ルーティングルールや重み付けで<br/>プロバイダー・モデルを書き換え"]
    T --> P["PreLLMHook で判定"]
    P --> C1{"仮想キーは有効?"}
    C1 -- "いいえ" --> X(["拒否してエラーを返す"])
    C1 -- "はい" --> C2{"このプロバイダー・<br/>モデルは許可?"}
    C2 -- "いいえ" --> X
    C2 -- "はい" --> C3{"レート制限の範囲内?"}
    C3 -- "いいえ" --> X
    C3 -- "はい" --> C4{"予算の範囲内?<br/>仮想キー → チーム → 顧客"}
    C4 -- "いいえ" --> X
    C4 -- "はい" --> OK["LLM を呼ぶ"]
    OK --> PO["PostLLMHook<br/>使ったトークン数とコストを集計し、<br/>予算・レート制限に反映"]
```

- **仮想キー（Virtual Key）** は、利用者やアプリごとに発行する Bifrost 独自のキーです。本物のプロバイダー API キーを配らずに済みます。
- 仮想キーごとに「使えるプロバイダー・モデル」「レート制限」「予算」を設定できます。予算は仮想キー → チーム → 顧客の階層でチェックされます。

---

## 11. 設定の流れ

```mermaid
flowchart LR
    CJ["config.json<br/>（起動時に読む）"] --> MG{"source_of_truth"}
    MG -- "split（既定）" --> S1["DB の内容とマージ"]
    MG -- "config.json" --> S2["ファイルにあるセクションは<br/>ファイルの内容を正とする<br/>（DB だけにある行は削除）"]
    S1 --> DB[("Config Store<br/>SQLite / Postgres")]
    S2 --> DB
    UI["Web UI / 管理 API"] --> DB
    DB --> MEM["メモリ上の設定"]
    MEM --> CORE["コア・プラグインへ反映<br/>（再起動なし）"]
```

- 設定は `config.json`、Web UI、管理 API のどれからでも変更できます。
- `config.json` の項目は `transports/config.schema.json` が正式な定義です。

---

## 用語集

| 用語 | 意味 |
|---|---|
| プロバイダー | OpenAI・Anthropic などの LLM 提供元 |
| キー（Key） | プロバイダーの本物の API キー。1 プロバイダーに複数登録でき、weight で分散 |
| 仮想キー（Virtual Key, VK） | Bifrost が発行する利用者向けのキー。予算・レート制限・許可モデルを持つ |
| フォールバック | 失敗したときに別のプロバイダー・モデルで試し直すこと |
| ショートサーキット | プラグインが LLM を呼ばずにその場で応答やエラーを返すこと |
| MCP | Model Context Protocol。LLM に外部ツールを使わせるための標準プロトコル |
| SDK 互換層（integrations） | OpenAI / Anthropic などの SDK の形式をそのまま受け付ける入口 |

## 参照コード

| 内容 | 場所 |
|---|---|
| リクエスト処理の本体（キュー・ワーカー・リトライ・フォールバック） | `core/bifrost.go`（`handleRequest`, `tryRequest`, `requestWorker`, `executeRequestWithRetries`） |
| プラグインの実行 | `core/bifrost.go`（`RunLLMPreHooks`, `RunPostLLMHooks`） |
| 組み込みプラグインの登録順 | `transports/bifrost-http/server/plugins.go` |
| HTTP ミドルウェアの組み立て | `transports/bifrost-http/server/server.go`（`Bootstrap`） |
| SDK 互換層 | `transports/bifrost-http/integrations/` |
| MCP エージェント | `core/mcp/agent.go` |
| ガバナンスの判定 | `plugins/governance/main.go`, `plugins/governance/resolver.go` |
| 設定の読み込み | `transports/bifrost-http/lib/config.go` |
