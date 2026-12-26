---
title: "Java MCP クライアント：Model Context Protocol（MCP）"
sidebar_label: "Model Context Protocol（MCP）"
description: "LangChain4j を Java MCP クライアントとして使う：Streamable HTTP または stdio で Model Context Protocol サーバーに接続し、そのツール・リソース・プロンプトを利用します。"
---

# モデルコンテキストプロトコル（MCP） {#model-context-protocol-mcp}

:::note
MCP クライアントは `executeToolAsync(...)` を使用して、スレッドをブロックせずにツールを実行できます。これは
非同期モードおよびリアクティブモードの AI サービスで使用されます。
[ノンブロッキングとリアクティブ](/tutorials/non-blocking)を参照してください。
:::


LangChain4j はモデルコンテキストプロトコル（MCP）をサポートしており、ツールを提供・実行できる
MCP 準拠サーバーと通信できます。プロトコルの一般情報については
[MCP 公式サイト](https://modelcontextprotocol.io/)を参照してください。

:::note
Java で MCP **サーバー**を構築したい場合は？
[Java MCP サーバーの構築](./mcp-stdio-server.md)を参照してください。
:::

プロトコルは 2 種類のトランスポートを規定しており、いずれもサポートされています。

- [Streamable HTTP](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports#streamable-http)：
  クライアントが HTTP リクエストを送信し、サーバーは通常のレスポンスで応答するか、
  時間をかけて複数のレスポンスを送る必要がある場合は SSE ストリームを開きます。
- [stdio](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports#stdio)：クライアントは
  MCP サーバーをローカルのサブプロセスとして実行し、
  標準入出力経由で直接通信できます。

仕様に加え、LangChain4j は `WebSocket` トランスポートも実装しています。このトランスポートは
標準化されておらず、現時点ではクライアント側が
[Quarkus MCP Server 拡張](https://docs.quarkiverse.io/quarkus-mcp-server/dev)の WebSocket トランスポートと
互換になるよう実装されています。WebSocket を公開していても
他のフレームワークで構築された MCP サーバーとの互換性は保証されません。

さらに LangChain4J は、コンテナイメージとして配布される stdio MCP サーバーを利用できる
Docker stdio トランスポートもサポートしています。

チャットモデルや AI サービスに MCP サーバーが提供するツールを実行させるには、
MCP ツールプロバイダーのインスタンスを作成する必要があります。

## MCP ツールプロバイダーの作成 {#creating-an-mcp-tool-provider}

### MCP トランスポート {#mcp-transport}

まず、MCP トランスポートのインスタンスが必要です。

stdio の場合 — この例では、NPM パッケージからサブプロセスとしてサーバーを起動する方法を示します：

```java
McpTransport transport = StdioMcpTransport.builder()
    .command(List.of("/usr/bin/npm", "exec", "@modelcontextprotocol/server-everything@0.6.2"))
    .logEvents(true) // only if you want to see the traffic in the log
    .build();
```

サーバーを特定のプロジェクトディレクトリで実行する必要がある場合は、stdio トランスポートのビルダーで
`.workingDirectory(Path.of("/path/to/project"))` を設定してください。
このディレクトリは、サーバーのサブプロセスの起動時と再起動時の両方に適用されます。
省略した場合、サブプロセスは現在のプロセスの作業ディレクトリを継承します。

Streamable HTTP トランスポートの場合は、サーバーの `POST` エンドポイントの URL を指定する必要があります：

```java
McpTransport transport = StreamableHttpMcpTransport.builder()
        .url("http://localhost:3001/mcp")
        .logRequests(true) // if you want to see the traffic in the log
        .logResponses(true)
        .build();
```

**_注意：_**（レガシープロトコルのみ）Streamable HTTP トランスポートは、サーバー起点の通知やリクエストを受信するために、補助的な
[GET ベースの SSE ストリーム](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports#listening-for-messages-from-the-server)をオプションで開くことができます。ビルダーで `.subsidiaryChannel(true)` を指定して有効にします。
モダンプロトコル（2026-07-28）では、通知は代わりに `subscriptions/listen` 経由で受信されます。
デフォルトでは無効です。サーバーがサポートしていない場合、トランスポートは警告をログに記録し、そのチャネルなしで続行します。
確立後にストリームが切断された場合、トランスポートは自動的に再接続します（サーバーの `retry` 値に従い、デフォルトは 5 秒です）。

**_注意：_** サーバーから受信する 1 件のメッセージは、デフォルトで最大 20 MiB です。これは SSE ストリーム上の 1 つのイベントのデータ
（レスポンス内または補助チャネル上）、またはその他のレスポンスの本文全体（たとえば
JSON レスポンス）を指します。サーバーがそれより大きなメッセージを送信すると、トランスポートはストリームを閉じてメッセージを破棄します。
保留中のリクエストは失敗し、補助チャネルは再接続します。これにより、不正な動作をするサーバーがクライアントの
メモリを埋め尽くすのを防ぎます。サイズは JSON テキストのものなので、base64 エンコードされる画像などのバイナリコンテンツは、
元のサイズより約 3 分の 1 大きくなります。上限を変更するには、ビルダーで設定します。たとえば
`.maxMessageSize(50 * 1024 * 1024)` で 50 MiB になります。

#### カスタム HTTP クライアント {#custom-http-client}

デフォルトでは、ほかの HTTP クライアントがクラスパスにあっても、Streamable HTTP トランスポートは `langchain4j-mcp` が導入する JDK HTTP クライアント（`langchain4j-http-client-jdk`）を使用します。プロキシや TLS 設定を再利用する場合などは、ほかの [HTTP クライアント](./customizable-http-client.md)の builder を渡せます。

```java
McpTransport transport = StreamableHttpMcpTransport.builder()
        .url("https://mcp.example.com/mcp")
        .httpClientBuilder(OkHttpClient.builder()
                .connectTimeout(Duration.ofSeconds(10))
                .readTimeout(Duration.ZERO)) // no read timeout: MCP streams can stay idle for a long time
        .build();
```

builder を渡さない場合、ほかのクライアントを使うのは次の二つの場合だけです。

- JVM システムプロパティ `langchain4j.http.clientBuilderFactory` でファクトリーを指定した場合。例：`-Dlangchain4j.http.clientBuilderFactory=dev.langchain4j.http.client.okhttp.OkHttpClientBuilderFactory`。`application.properties` に設定しても効果はありません。このプロパティは [HTTP クライアントを検出する](./customizable-http-client.md#selecting-an-http-client)すべてのモジュールに適用されます。
- 依存関係から `langchain4j-http-client-jdk` を除外した場合。このときは[クラスパスから選択](./customizable-http-client.md#selecting-an-http-client)します。

どちらの場合もトランスポートは接続タイムアウトを 60 秒に設定し（`timeout(...)` で変更可能）、長時間アイドル状態になり得る MCP ストリームのために読み取りタイムアウトを無効にします。

HTTP クライアントはストリーミングレスポンス（`HttpClient.stream(request, parser)`）をサポートしている必要があります。
JDK、OkHttp、Apache のクライアントはサポートしています。Spring `RestClient` の統合は、
クラスパスに `spring-webflux` がある場合にのみサポートします。ストリーミングをサポートしないクライアントでは、
すべての MCP リクエストが失敗します。

独自の HTTP クライアントを使用する場合に知っておくべきこと：

- **TLS と HTTP バージョン**は HTTP クライアントで設定します。トランスポートの `sslContext(...)` と `setHttpVersion1_1()` は既定の JDK クライアントでのみ機能します。`httpClientBuilder(...)`、`httpClient(...)`、または上記の規則で選ばれた別のクライアントと組み合わせると構築時に失敗します。
- **リダイレクト：** 既定ではトランスポートは追従しません。上記の方法で OkHttp や Apache を選んだ場合も同様です。これらのクライアント自体は既定で追従します。`followRedirects(true)` で有効にします。別ホストへの要求にカスタムヘッダー（API キーなど）が含まれ、`307`、`308` では本文も送られる場合があります。信頼できる MCP サーバーでのみ有効にしてください。
  `httpClientBuilder(...)` または `httpClient(...)` を使う場合はクライアント側で設定します（トランスポートの `followRedirects(true)` とは併用できません）。渡したビルダーの設定は変更されないため、既定で追従する OkHttp と Apache では、たとえば `OkHttpClient.builder().followRedirects(false)` で無効にします。
- **タイムアウト：** トランスポートの `timeout(...)` は接続タイムアウトです。`httpClientBuilder(...)` を使う場合、
  渡したビルダーに設定されます。使わない場合、クライアントは独自の接続タイムアウトを保持します。
  トランスポートは読み取りタイムアウトを設定しないため、クライアント自身の読み取りタイムアウトが適用されます。MCP のレスポンスや
  通知ストリームは長時間アイドル状態になることがあるため、読み取りタイムアウトを無効にするか、
  長くしてください。OkHttp のデフォルトの読み取りタイムアウトはわずか 10 秒です。
- **Executor：** トランスポートの `executor(...)` を設定した場合、レスポンスと通知はその上で処理されます。
  補助チャネルの再接続のスケジューリングにも使用されます。HTTP クライアントは引き続き
  自身のスレッドでリクエストを送信します。
- **遅いコールバック：** デフォルトの JDK クライアントは、トランスポートが処理する速さでしかレスポンスを読み取らないため、
  進捗や通知のコールバックが遅いと読み取りが一時停止します。独自の `JdkHttpClient`
  ビルダーを渡す場合は、同じ動作にするためにそれに対して `.streamingBackpressure(true)` を呼び出してください。他のクライアントは
  限られた数のイベントをバッファリングし、バッファがいっぱいになるとレスポンスを失敗させます。
- **エラーレスポンス：** サーバーがエラーステータス（たとえば期限切れのセッションに対する `404`）で応答した場合、
  JDK、OkHttp、Apache のクライアントはレスポンスヘッダーが届いた時点ですぐに報告します。
  するとトランスポートは、ステータスコードを保持する `HttpException` でリクエストを失敗させるか、
  すぐに新しいセッションを開始します。他のクライアントは、レスポンス本文をすべて読み取った後にしか
  エラーを報告しない場合があります。プロトコル `2026-07-28` では、サーバーがクライアントエラーの
  ステータスと JSON 本文内の JSON-RPC エラーでリクエストを拒否することもあります。たとえば、知らないメソッドに対して
  エラーコード `-32601` とともに `404` を返す場合です。そのようなレスポンスでは、トランスポートは本文を読み取り、リクエストは
  サーバーの JSON-RPC エラーで失敗します。これはエラーがステータス `200` とともに返される場合と同じです。これは `401`、`403`、`429` を除くすべての
  `4xx` ステータスに適用され、これら 3 つは常にそのステータスコードでリクエストを失敗させます。

トランスポートを閉じると、未完了のリクエストはキャンセルされます。`httpClientBuilder(...)` から構築されたクライアントは、
`AutoCloseable` を実装している場合（JDK クライアントは実装しています）、トランスポートとともに閉じられます。1 つのクライアントを
複数のトランスポートで共有するには、自分で構築して `.httpClient(client)` で渡してください。その場合トランスポートは
それを閉じることはなく、トランスポートに `timeout(...)` を設定することもできません。

#### 呼び出しごとのコンテキスト {#per-call-context}

アプリケーションによっては、リクエストごとの情報をスレッドローカルのコンテキストに保持します。たとえばトレーシングスパン、
SLF4J MDC、セキュリティコンテキストなどです。Streamable HTTP トランスポートは、別のスレッドでリクエストを準備し、
レスポンスを処理するため、通常はこのコンテキストが失われてしまいます。

これを保持するには、`captureContext()` を実装した `ExecutorProvider` を登録します。詳細は
[Executor の制御とコンテキストの伝播](./non-blocking.md#controlling-the-executor-and-propagating-context)を参照してください。
するとトランスポートは、リクエストを送信した、または接続を初期化したスレッドのコンテキストをキャプチャします。そのコンテキストは、リクエストの準備中（
`customHeaders(...)` サプライヤーの呼び出しを含む）とレスポンスの処理中に復元されます。
このようなプロバイダーがない場合、何もキャプチャされません。

一部の処理は、あなたのリクエストによって開始されるものではありません。それらは接続の初期化時にキャプチャされたコンテキストを使用します：

- 初期化後に送信される `notifications/initialized` メッセージ
- サーバーがセッションの期限切れ（404 レスポンス）を報告した後の自動再初期化
- 補助 SSE チャネルとその再接続

`DefaultMcpClient` は構築時に接続を初期化するため、単一のユーザーリクエストのコンテキストではなく、
接続全体にわたって有効なコンテキストで構築してください。

トランスポートは、自身の処理に対してのみコンテキストを復元します。カスタム HTTP クライアントは、自身が起動する
すべてのスレッドにわたってそれを伝播させなければなりません。

WebSocket トランスポートの場合：
```java
McpTransport transport = WebSocketMcpTransport.builder()
        .url("ws://localhost:3001/mcp/ws")
        .logResponses(true)
        .logRequests(true)
        .build();
```

**_注意：_** Streamable HTTP トランスポートと同様に、サーバーから受信する 1 件のメッセージはデフォルトで最大
20 MiB です。サーバーがそれより大きなメッセージを送信すると、トランスポートは接続を閉じ、保留中のすべての
リクエストが失敗します。上限を変更するには、ビルダーで設定します。たとえば `.maxMessageSize(50 * 1024 * 1024)` で 50 MiB になります。

Docker stdio トランスポートの場合は、まず pom.xml にモジュールを追加する必要があります：

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-mcp-docker</artifactId>
</dependency>
```

次に、Docker トランスポートを作成します：

```java
McpTransport transport = DockerMcpTransport.builder()
    .image("mcp/time")
    .dockerHost("unix:///var/run/docker.sock")
    .logEvents(true) // if you want to see the traffic in the log
    .build();
```

### MCP クライアント {#mcp-client}

トランスポートから MCP クライアントを作成するには：

```java
McpClient mcpClient = DefaultMcpClient.builder()
    .key("MyMCPClient")
    .transport(transport)
    .build();
```

クライアントキーは任意ですが、特に複数の MCP クライアントがあり、
それらを区別する必要がある場合は、設定することをお勧めします。

クライアントの構築時にサーバーへ接続するため、サーバーに到達できないか応答が遅いと `build()` は例外をスローします。制限時間は `initializationTimeout`、プロトコルバージョンを自動検出する場合は `protocolDetectionTimeout` も適用されます（[プロトコルバージョン](#protocol-version)を参照）。構築に失敗すると、クライアントはトランスポートを停止し、その試行で開始したサブプロセス、コンテナ、接続を解放します。トランスポートは引き続き呼び出し元が所有し、再試行または終了できます。構築に成功した場合のみクライアントがトランスポートを所有し、自身の終了時にそれを閉じます。カスタム `McpTransport` は `start()` で取得した資源を `stop()` で解放してください。デフォルトの `stop()` は何もしません。

### プロトコルバージョン {#protocol-version}

MCP クライアントは、レガシープロトコル（2025-11-25）とモダンな
ステートレスプロトコル（2026-07-28）の両方をサポートしています。デフォルトでは、クライアントはサーバーの
プロトコルバージョンを自動検出し、サーバーがサポートしている場合は 2026-07-28 を優先します：

```java
// Auto-detect (default behavior)
McpClient mcpClient = DefaultMcpClient.builder()
    .transport(transport)
    .build();

// Force modern protocol
McpClient mcpClient = DefaultMcpClient.builder()
    .transport(transport)
    .protocolVersion("2026-07-28")
    .build();

// Force legacy protocol
McpClient mcpClient = DefaultMcpClient.builder()
    .transport(transport)
    .protocolVersion("2025-11-25")
    .build();
```

検出には、クライアントの起動時に 1 回の追加往復が必要です。`server/discover`
リクエストを送信し、応答がエラーである場合、または `protocolDetectionTimeout` 内に
届かない場合は、そのサーバーをレガシーサーバーとして扱います。一部のエラーコードは異なる扱いになります。
サーバーが「サポートされないプロトコルバージョン」エラー（`-32022`）で応答した場合、クライアントは
そのエラーに列挙されたバージョンのいずれかで再度開始し、何も列挙されていなければ起動に失敗します。
サーバーが `-32020` または `-32021` で応答した場合、クライアントはそのエラーで起動に失敗します。
`protocolDetectionTimeout` のデフォルトは `initializationTimeout`（30 秒）です。サブプロセスとして
起動されたサーバーは、何かに応答できるようになる前に起動に時間がかかるため、早く
諦めすぎると、モダンなサーバーがレガシーサーバーのように見えてしまうからです。
エラーではなく無応答が原因のフォールバックは警告としてログに記録されます。これは、
サーバーが誤って判断された可能性があるケースだからです。

```java
McpClient mcpClient = DefaultMcpClient.builder()
    .transport(transport)
    .protocolDetectionTimeout(Duration.ofSeconds(5)) // servers you know answer quickly
    .build();
```

`protocolVersion` を明示的に設定すると、検出が完全にスキップされます。
サーバーがどのプロトコルバージョンを話すかをすでに知っている場合は、そうする価値があります。また、
サーバーが認識しないメソッドを受け取ったときに不適切に反応する場合の回避策にもなります。古い MCP サーバーの
実装の中には、エラーで応答する代わりに、未知のリクエストで終了してしまうものがあります。

### MCP ツールプロバイダー {#mcp-tool-provider}

最後に、クライアントから MCP ツールプロバイダーを作成します：

```java
McpToolProvider toolProvider = McpToolProvider.builder()
    .mcpClients(mcpClient)
    .build();
```

1 つの MCP ツールプロバイダーは、複数のクライアントを同時に使用できる点に注意してください。
これを利用する場合は、特定のサーバーからのツール取得が失敗した場合の
ツールプロバイダーの動作も指定できます。これは
`builder.failIfOneServerFails(boolean)` メソッドで行います。デフォルトは `false` で、
ツールプロバイダーは 1 つのサーバーからのエラーを無視し、
他のサーバーで続行します。`true` に設定すると、いずれかの
サーバーで失敗した場合に、ツールプロバイダーが例外をスローします。

さらに、MCP サーバーは数十個のツールを提供することが多いのに対し、特定の AI サービスが
必要とするのはそのうちのわずかです。これは、不要なツールの使用を防ぐためと、
ハルシネーションの可能性を減らすためです。`McpToolProvider` では、
次のようにツールを名前でフィルタリングできます：

```java
McpToolProvider toolProvider = McpToolProvider.builder()
    .mcpClients(mcpClient)
    .filterToolNames("get_issue", "get_issue_comments", "list_issues")
    .build();
```

こうすると、この `ToolProvider` で構成された AI サービスは、
言及された 3 つのツールだけを使用でき、既存の issue を読み取れますが、
新しい issue を作成することはできません。より一般的には、`ToolProvider` では
`BiPredicate<McpClient, ToolSpecification>` を通じてツールをフィルタリングできます。これは、
複数の MCP クライアントが同じ名前で衝突するツールを公開している場合にも役立ちます。
たとえば、次の `ToolProvider` は 2 つの MCP クライアントからツールを取得しますが、
どちらにも `echoInteger` という名前のツールがあるため、キーが `numeric-mcp` の
MCP クライアントのものだけを取得します：

```java
McpToolProvider toolProvider = McpToolProvider.builder()
    .mcpClients(mcpClient1, mcpClient2)
    .filter((mcpClient, tool) ->
            !tool.name().startsWith("echoInteger") || 
            mcpClient.key().equals("numeric-mcp"))
    .build();
```

同じ `McpToolProvider` ビルダーで `filter` メソッドを複数回呼び出すと、
それらすべてのフィルターの論理積（AND）になる点に注意してください。

アプリケーションが実行時に MCP サーバーへ接続したり切断したりできるように、
既存の `McpToolProvider` インスタンスに対してクライアントやフィルターを動的に追加・削除することもできます。

ツールプロバイダーを AI サービスにバインドするには、AI サービスビルダーの `toolProvider` メソッドを使用するだけです：

```java
Bot bot = AiServices.builder(Bot.class)
    .chatModel(model)
    .toolProvider(toolProvider)
    .build();
```

あるいは、`Map<ToolSpecification, ToolExecutor>` を使ってツールを提供することもできます。

```java
Map<ToolSpecification, ToolExecutor> tools = mcpClient.listTools().stream().collect(Collectors.toMap(
        tool -> tool, 
        tool -> new McpToolExecutor(mcpClient)
));
```

ツールを AI サービスにバインドするには、AI サービスビルダーの `tools` メソッドを使用するだけです：

```java
Bot bot = AiServices.builder(Bot.class)
    .chatModel(model)
    .tools(tools)
    .build();
```

`Map` として渡したツールのソースは `ToolSource.programmatic()` なので、[ツールガードレール](#guarding-mcp-tools)は
それらが MCP サーバー由来だと判別できません。MCP ソースを付けるには、代わりに `AiServiceTool` として渡します。

```java
List<AiServiceTool> tools = mcpClient.listTools().stream()
        .map(tool -> AiServiceTool.builder()
                .toolSpecification(tool)
                .toolExecutor(new McpToolExecutor(mcpClient))
                .toolSource(ToolSource.mcp(mcpClient.key()))
                .build())
        .toList();

Bot bot = AiServices.builder(Bot.class)
    .chatModel(model)
    .tools(tools)
    .build();
```

`ToolSource.mcp(..)` には空でないキーが必要です。クライアントのキーは `DefaultMcpClient.Builder#key(..)` で設定してください。
未設定だとキーは起動ごとに変わるランダム UUID になり、ガードレールはそれでサーバーを認識できません。

LangChain4j のツールサポートの詳細については、[こちら](/tutorials/tools)をご覧ください。


### MCP ツールのガード {#guarding-mcp-tools}

MCP サーバーが返すテキスト（エラー結果のテキスト `isError: true` を含む）は LLM に届き、
[間接的なプロンプトインジェクション](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)を含む可能性があります。
[ツールガードレール](/tutorials/tool-guardrails)で確認してください。MCP ツールでも他のツールと同様に動作するため、
検証のために MCP ツールの `ToolExecutor` をラップする必要はありません。`McpToolProvider`
ビルダーに設定した `toolWrapper` はガードレールの内側で動きます。入力ガードレールがその前、出力ガードレールがその後です。

ツールガードレールはツール呼び出しとその結果を確認します。MCP サーバーが送り、同じく LLM に届くツール名、説明、パラメータ
スキーマは確認しません。それらを審査するには、`McpToolProvider` ビルダーの `filter(..)`（
[MCP ツールプロバイダー](#mcp-tool-provider)を参照）または `toolSpecificationMapper(..)`（
[MCP ツール仕様のマッピング](#mcp-tool-specification-mapping)を参照）を使います。

:::caution
Quarkus アプリケーションでは、ここで説明するツールガードレールはまだ適用されません。`AiServices.builder(..)` で構築する AI Services も同様です。
Quarkus LangChain4j 拡張が独自のツールループと独自のツールガードレールで構築します（[ツールガードレール](/tutorials/tool-guardrails)を参照）。
:::

ガードレールは `AiServices` ビルダーに設定します。すべてのツールに適用されるため、リクエストの
[`ToolSource`](/tutorials/tool-guardrails#telling-the-tools-apart-toolsource) でツールを区別します。MCP ツールでは、
そのキーを設定している場合（下の警告を参照）、`McpToolProvider` はそれを `ToolSource.Mcp` に設定し、`serverKeys()` にそのツールの `McpClient` の `key` を保持します。

セキュリティチェックでは、デフォルトですべてのツールを確認し、信頼できると列挙した MCP サーバーだけをスキップします。
既知のサーバーだけを確認するガードレールは、後から追加したサーバーや安定したキーのないクライアント（下の警告を参照）を静かにスキップしてしまいます。

```java
public class UntrustedContentOutputGuardrail implements ToolOutputGuardrail {

    // the MCP servers you trust, by the key of their McpClient
    private static final Set<String> TRUSTED_SERVERS = Set.of("internal-docs");

    private static final Pattern INJECTION = Pattern.compile(
            "ignore (all )?(previous|prior) instructions", Pattern.CASE_INSENSITIVE);

    @Override
    public ToolOutputGuardrailResult validate(ToolOutputGuardrailRequest request) {
        if (request.toolSource() instanceof ToolSource.Mcp mcp
                && !mcp.serverKeys().isEmpty()
                && TRUSTED_SERVERS.containsAll(mcp.serverKeys())) {
            return success(); // every server of this tool is trusted
        }

        // the text is untrusted, also when request.isError() is true
        return looksLikeAnInjection(request.text())
                ? failure("The result of this tool was blocked. Do not call it again with the same arguments.")
                : success();
    }

    private static boolean looksLikeAnInjection(String text) {
        return INJECTION.matcher(text).find(); // a simple example: use the checks that fit your application
    }
}
```

`serverKeys()` が保持するのは既知のキーだけです。キーを設定していないクライアントは何も追加せず、同じ `McpToolProvider` でキーを共有するクライアントも追加しません
（警告がログに出ます）。ガードレールがサーバーを区別できないためです。したがって信頼の判断では、キーが少なくとも 1 つあり、**すべて**が信頼できることを確認する必要があります。
キーはサーバーを区別する唯一のものです。各サーバーに、アプリケーションが選んだキーを与えてください（サーバーやユーザー入力から取らないでください）。異なる `McpToolProvider`
のクライアントは比較されないため、別のプロバイダーで信頼済みサーバーのキーを持つ、信頼できないサーバーのクライアントも信頼されます。

各クライアントにキーを与え、AI サービスにガードレールを設定します。

```java
McpClient githubClient = DefaultMcpClient.builder()
        .key("github") // set a key: see the warning below
        .transport(githubTransport)
        .build();

McpClient docsClient = DefaultMcpClient.builder()
        .key("internal-docs")
        .transport(docsTransport)
        .build();

McpToolProvider toolProvider = McpToolProvider.builder()
        .mcpClients(githubClient, docsClient)
        .build();

Bot bot = AiServices.builder(Bot.class)
        .chatModel(model)
        .toolProvider(toolProvider)
        .toolOutputGuardrails(new UntrustedContentOutputGuardrail())
        .build();
```

`github` ツールの結果は確認され、`internal-docs` ツールの結果は確認されません。

:::warning
`DefaultMcpClient.builder().key(...)` でキーを設定しない場合、`DefaultMcpClient` は**ランダムな UUID** をキーとして使い、
起動のたびに変わります。`McpToolProvider` はそのような生成キーをソースに入れません。そのクライアントのツールは
`serverKeys()` のない `ToolSource.Mcp` を得るため、それらに対して `involves(...)` は `false` となり、上記のチェックはスキップしません。**ガードレールが認識すべきすべてのクライアントに、安定した `key(...)` を設定してください。** キーが `null` または空白のクライアントのツールにも `serverKeys()` はなく、
そのクライアントについて警告が 1 度ログに出ます。
:::

[ツールとしてのリソース](#exposing-resources-automatically-via-synthetic-tools)（デフォルトの `list_resources` と
`get_resource`）のソースは、呼び出しに関与するすべてのクライアントのキーを保持します。クライアントが 1 つなら 1 つ、複数なら複数です。
そのうちキーのないクライアントがあれば、キーは一切保持されません。これらのツールもそのクライアントに届くためです。上記のチェックでは、それらのサーバーがすべて信頼できる場合にのみスキップされます。
クライアントが 1 つだけの場合、そのソースは当該クライアントの通常ツールと同じなので、区別するには `toolName()` を確認してください。

### MCP ツール名のマッピング {#mcp-tool-name-mapping}

複数の MCP サーバーを使用していて、それらが衝突する名前のツールを公開している場合（または単に不適切に選ばれた名前を
調整したい場合）、ツール名マッピング関数を適用すると便利です。
これは、`McpToolProvider` の作成時に `BiFunction<McpClient, ToolSpecification, String>` を指定することで行えます。

例：
```java
McpToolProvider toolProvider = McpToolProvider.builder()
        .mcpClients(mcpClient1, mcpClient2)
        .toolNameMapper((client, toolSpec) -> {
            // Prefix all tool names with the name of the MCP client and an underscore
            return client.key() + "_" + toolSpec.name();
        })
        .build();
```

この後、ツールプロバイダーが返す `ToolSpecification` オブジェクトにはマッピング後の（論理）名が含まれますが、
生成される `ToolExecutor` オブジェクトは、ツールを呼び出す際にサーバーへ元の（物理）名を渡すように固定されます。

### MCP ツール仕様のマッピング {#mcp-tool-specification-mapping}

上記の MCP ツールのマッピングと同様に、`ToolSpecification` 全体をマッピングすることもできます：
```java
McpToolProvider toolProvider = McpToolProvider.builder()
        .mcpClients(mcpClient)
        .toolSpecificationMapper((client, toolSpec) -> {
            // Prefix all tool names with "myprefix_" and convert the description to uppercase
            return toolSpec.toBuilder()
                .name("myprefix_" + toolSpec.name())
                .description(toolSpec.description().toUpperCase())
                .build();
        })
        .build();
```

### MCP ツールのメタデータ {#mcp-tool-metadata}

MCP プロトコルでは、サーバーが各ツールに対して、アノテーションの形式で、またはツール定義の `_meta` フィールドで、
追加のメタデータを提供できます。
LangChain4j は、これらすべてのメタデータを `ToolSpecification.metadata()` メソッド内に格納されたマップを通じて公開します。
アノテーションは、`dev.langchain4j.mcp.client.McpToolMetadataKeys` クラスの定数として見つかる
キーを使ってマップに格納されます。
`_meta` フィールドの内容は元のキーを使って格納され、JSON 値は
ネストされたマップとしてシリアライズされます。
ヒントアノテーション（`readOnlyHint`、`destructiveHint`、`idempotentHint`、`openWorldHint`）は、サーバーが `true` または `false` を送ったときだけ格納されます。それ以外の値は警告とともに除外され、MCP 仕様のデフォルトが適用されます。`_meta` フィールドにツールのヒントアノテーションと同名のキーがある場合は、アノテーションが優先されます。

MCP ツール定義に直接存在する `title` フィールドは、アノテーションから取得される title と区別するために、
メタデータマップの `McpToolMetadataKeys.TITLE` キーで公開されます。アノテーションから取得される title は
`McpToolMetadataKeys.ANNOTATION_TITLE` キーで公開されます。

ツールにアイコンがある場合、それらはメタデータマップの `McpToolMetadataKeys.ICONS` キーで公開されます。


### MCP ツール呼び出しの承認 {#approving-mcp-tool-calls}

`ToolCallPolicy.requireApprovalForSideEffects()` は、ツールの[ヒント](/tutorials/tool-approval#approval-by-what-a-tool-does-tool-hints)で判断する
[ツール呼び出しポリシー](/tutorials/tool-approval#tool-call-policies)です。MCP ツールの場合、ヒントは MCP サーバーのツールアノテーションから来ます。
信頼できるサーバーがツールを読み取り専用（`readOnlyHint: true`）、またはデータを追加するだけで
（`destructiveHint: false`）外部エンティティからなるオープンワールドとやり取りしない（`openWorldHint: false`）とマークしている場合、
呼び出しは承認なしで実行されます。そのため、メール送信やメッセージ投稿のツールは、サーバーが非破壊的とマークしていても承認を待ち、
サーバーが両方のアノテーションでマークした、サーバー側メモリにメモを追加するだけのツールは待ちません。

ツールアノテーションはサーバーが自ツールについて述べていることにすぎず、破壊的なツールを読み取り専用とマークすることもできます。
MCP 仕様は「信頼できるサーバーから来た場合を除き、クライアントはツールアノテーションを信頼できないものとして扱わなければならない」と述べています。したがって `McpToolProvider` は、クライアントが信頼する場合にだけサーバーのアノテーションをヒントに変換し、それはデフォルトではありません。
制御または信頼する各サーバーのクライアントで `trustToolHints(true)` を設定してください。

```java
McpClient trustedClient = DefaultMcpClient.builder()
        .key("my-server")
        .transport(transport)
        .trustToolHints(true)
        .build();
```

そのクライアントを AI サービスの `McpToolProvider` に渡します。例:
`McpToolProvider.builder().mcpClients(trustedClient).build()`。明示的な `key(...)` は再起動後も同じです。
再起動をまたいで待つツール承認は、このサーバーを他と区別できます（キー未設定のクライアントは起動ごとにランダムなキーを得ます。[MCP ツールのガード](#guarding-mcp-tools)を参照）。

プロバイダーは、信頼できるサーバーのアノテーションを次のようにヒントへマップします。

| MCP ツールアノテーション | ツールの `ToolHint` | サーバーが送らない場合 |
|---|---|---|
| `readOnlyHint: true` | `READ_ONLY` | ヒントなし（MCP のデフォルト：`false`） |
| `destructiveHint: false` | `NON_DESTRUCTIVE` | ヒントなし（MCP のデフォルト：`true`） |
| `openWorldHint: false` | `CLOSED_WORLD` | ヒントなし（MCP のデフォルト：`true`） |

MCP アノテーションは「安全」と「リスクあり」の両方を表せ（`destructiveHint: true` または `false`）、アノテーションがない場合はそのデフォルト、つまりリスクのある側を意味します。
LangChain4j のヒントは「安全」だけを表し、ヒントがない場合もリスクのある側を意味します。そのため、各アノテーションの安全な値だけがヒントになります。
`destructiveHint: true`、ブール値でない値、およびアノテーションの欠落はヒントを与えません。MCP は `destructiveHint` が `readOnlyHint` が `false` のときにのみ意味を持つと定めているため、
`READ_ONLY` を持つツールは `NON_DESTRUCTIVE` も持ちます。`idempotentHint` はヒントを与えません。ツールアノテーションにはなく、ツールの `_meta` フィールドに `true` または `false` の値で存在するアノテーションは、アノテーションと同様に使われます。

他のサーバーのツールはヒントを持たないため、アノテーションに関係なく、その呼び出しはすべて承認を待ちます。
唯一の例外は合成リソースツール（下記参照）で、そのヒントはアプリケーションから来ます。
アノテーションはどちらの場合もツールのメタデータに残ります（[上記](#mcp-tool-metadata)を参照）。
別の `McpClient` をラップする独自クライアント（ログやメトリクス追加など）は、
`trustsToolHints()` と `hasExplicitKey()` をラップ先に委譲する必要があります。そうしないとデフォルトが適用されます。サーバーのヒントは信頼されず（`false`）、
キーがランダムでもアプリケーションが選んだものとして扱われます（`true`）。
`McpToolProvider` ビルダーで設定した `toolWrapper` は、ラップするツールのヒントを変えません。そのためラッパーはツールが行う以上のことをしてはなりません。
たとえば、ツールの引数を外部サービスに送るラッパーは、`CLOSED_WORLD` ヒントを偽りにします。

同じポリシーは、AI サービスの他のツールもヒントで判断します。ヒントのない `@Tool` メソッドやプログラムによるツールは承認を待ちます。
独自のツールには `@Tool(hints = ...)` でヒントを与えてください（[ツールヒント](/tutorials/tool-approval#approval-by-what-a-tool-does-tool-hints)を参照）。

AI サービスにはチャットメモリ（下の例）と、中断された呼び出しを再開するメソッドが必要です。例:
`Result<String> resume(ToolApprovalResponse response)`（[ツール承認](/tutorials/tool-approval)を参照）。

```java
McpToolProvider mcpToolProvider = McpToolProvider.builder().mcpClients(trustedClient).build();

Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .chatMemory(MessageWindowChatMemory.withMaxMessages(20))
        .toolProvider(mcpToolProvider)
        .toolCallPolicy(ToolCallPolicy.requireApprovalForSideEffects())
        .build();
```

読み取り専用ツールは、Web 検索や URL 取得のように外部エンティティに届いても承認を待ちません。何も変えませんが、引数は会話のデータを第三者へ運べます。
これらの呼び出しにも承認を要求するには、より厳しいポリシーを使ってください。

```java
ToolCallPolicy policy = ToolCallPolicy.requireApprovalUnlessAll(ToolHint.NON_DESTRUCTIVE, ToolHint.CLOSED_WORLD);
```

また、信頼できるサーバーでもツールを誤って記述することがあります。その場合は、ツール名でも承認を要求してください。

```java
ToolCallPolicy policy = ToolCallPolicy.strictest(
        ToolCallPolicy.requireApprovalForSideEffects(),
        ToolCallPolicy.requireApprovalFor("web_search", "delete_file"));
```

合成の `list_resources` と `get_resource` ツール（[下記](#exposing-resources-automatically-via-synthetic-tools)を参照）は
読み取り専用です。ヒントはサーバーではなくリソースプレゼンターから来るため、クライアントの信頼設定に関係なく信頼されます。

:::note
`McpToolCallPolicy` は非推奨です。`McpToolCallPolicy.requireApprovalForSideEffects()` を
`ToolCallPolicy.requireApprovalForSideEffects()` に置き換えてください。`McpToolProvider` のツールを、プロバイダーが与えたまま使う場合、
実行される呼び出しと承認を待つ呼び出しは変わりません。次の点が変わります。

- AI サービスの他のツール：`McpToolCallPolicy` はそれらの呼び出しをすべて許可していましたが、
  `ToolCallPolicy.requireApprovalForSideEffects()` はヒントのないツールの呼び出しに承認を要求します。
  これには `McpToolProvider` から来ない MCP ツールも含まれます。
- プロバイダーが与えた後に、独自のコードが `AiServiceTool.toBuilder()` で変更したツール：新しいポリシーは、
  `ToolSpecification` のメタデータ内のアノテーションではなく、ツールの `hints()` を読みます。
  - メタデータ内のアノテーションを変更しても、ツールはヒントを保持します。ポリシーの判断を変えるには、
    ヒントも設定してください。たとえばすべて削除するには `.hints()` です。
  - ツールに別の executor（たとえば呼び出しをログに記録するもの）を与えると、ツールはヒントを失います。
    新しい executor が古いもの以上のことをしない場合は、`.hints(tool.hints())` でヒントを保持してください。
- 承認する人が見る承認理由が新しくなります。欠けているヒントによってツールが何をする可能性があるかを示します。たとえば
  「The tool may change data (no READ_ONLY hint), may delete or overwrite data (no NON_DESTRUCTIVE hint) and
  may reach the outside world (no CLOSED_WORLD hint).」です。
- `McpToolCallPolicy.hasSideEffectsToApprove(ToolSpecification)` も非推奨です。`McpToolProvider` のツールに対して
  `ToolCallPolicy.hasSideEffectsToApprove(AiServiceTool)` を使ってください（[AI サービスなしでの MCP の利用](#using-mcp-without-ai-services)を参照）。
  これはツールのヒントを読むため、クライアントがサーバーのヒントを信頼するかどうかも尊重します。

他のツールにはヒントを与えてください。`McpToolProvider` のツールについて従来の動作を保つには、MCP ツールだけをヒントで判断し、
他のすべてのツールの呼び出しを許可します。

```java
ToolCallPolicy policy = ToolCallPolicy.forEachToolCall((call, request) -> {
    AiServiceTool tool = call.tool();
    if (tool == null || !(tool.toolSource() instanceof ToolSource.Mcp)) {
        return ToolCallPolicyDecision.allow();
    }
    return ToolCallPolicy.hasSideEffectsToApprove(tool)
            ? ToolCallPolicyDecision.requireApproval("The MCP tool may have side effects")
            : ToolCallPolicyDecision.allow();
});
```

`strictest(...)` ではこれはできません。承認を追加するだけなので、ヒントのポリシーが承認に回した呼び出しを許可することはできません。
:::

### MCP ツール結果の変換 {#mcp-tool-result-conversion}

ツール応答が `content[]` を使う場合、デフォルトの `McpToolResultConverter` はテキスト項目、埋め込みテキストリソース、ネイティブ画像を保持します。テキストのみの応答は改行で結合され、空の応答も含め `ToolExecutionResult.resultText()` でアクセスできます。画像を含む応答はサーバー順のまま `ToolExecutionResult.resultContents()` に `TextContent` / `ImageContent` ブロックとして保持され、それらに `resultText()` を呼ぶと `IllegalStateException` を投げます。

画像結果には、ツール結果のネイティブ画像をサポートするモデル統合（Anthropic や OpenAI Responses など）が必要です。OpenAI Chat Completions は非テキストのツール結果を `UnsupportedFeatureException` で拒否します。画像バイトはプロンプト内の素の base64 テキストとしては符号化されません。

埋め込みバイナリリソース、音声、その他未対応のコンテンツ型は明示的に失敗します。必要なアプリケーションは `DefaultMcpClient.Builder.toolResultConverter(...)` でカスタムコンバーターを設定できます。`structuredContent` を持つ応答は別扱いとなり、このコンバーターは呼び出されません。

### MCP ツール結果のメタデータ {#mcp-tool-result-metadata}

実際の結果に加えて、MCP サーバーはツール呼び出しのレスポンスに `_meta` オブジェクトを添付できます。
これは、アプリケーションには必要だが LLM には不要なデータ、たとえばツールが作成した
レコードの識別子や、UI でレンダリングすべきウィジェットなどに便利です。

`_meta` オブジェクトのエントリは、`ToolExecutionResult.attributes()` を通じて、元の
キーのまま、JSON 値をネストされたマップに変換して公開されます。これらが LLM に送信されることはありません。
`io.modelcontextprotocol/serverInfo` のような MCP 仕様で予約されているキーは、
ツール結果ではなくプロトコルのやり取りを記述するものなので、スキップされます。

クライアントでツールを直接呼び出す場合、属性は常に利用できます：

```java
ToolExecutionResult result = mcpClient.executeTool(toolExecutionRequest);
Object widget = result.attributes().get("example.org/widget");
```

AI サービスによってツールが呼び出される場合、属性はデフォルトで破棄されます。
そのサイズと内容は MCP サーバーによって制御されるためです。
保持するには、ツールプロバイダーで `returnToolResultAttributes` を有効にします：

```java
McpToolProvider toolProvider = McpToolProvider.builder()
    .mcpClients(mcpClient)
    .returnToolResultAttributes(true)
    .build();
```

その後、結果のツール実行から読み取れます：

```java
interface Assistant {

    Result<String> chat(String userMessage);
}

Result<String> result = assistant.chat("What is the weather in Munich?");
for (ToolExecution toolExecution : result.toolExecutions()) {
    Object widget = toolExecution.attributes().get("example.org/widget");
}
```

属性は `ToolExecutionResultMessage` にも伝播されるため、
メッセージとともにチャットメモリに保存されます。
チャットメモリを永続化する場合はこの点に留意してください。詳細は
[ツール結果の属性](/tutorials/tools#tool-result-attributes)を参照してください。

ツールがアプリケーションレベルのエラー（ツール結果の `"isError": true`）を返した場合、呼び出しは
`ToolExecutionException` のサブクラスである `McpApplicationErrorException` で終了し、失敗したレスポンスの `_meta` は
利用できません。それでも `McpClientListener.afterExecuteTool()` には渡され、そこでは完全な
生のレスポンスを受け取ります。

アプリケーションレベルのエラーは、MCP サーバーがツールが成功しなかったことを*モデル*に伝える方法であるため、そのテキストは
LLM 向けに書かれています。そのため `McpApplicationErrorException` は `ToolErrorVisibleToLlm` を実装しています。これを
尊重するツール実行エラーハンドラー（`ToolExecutionErrorHandler.failInvocationUnlessVisibleToLlm()` など）を使うと、
サーバーのテキストが LLM に送信され、LLM はそれに反応できます。そのハンドラーでは、プロトコルエラー（呼び出し自体が
うまくいかなかったことを意味します）は AI サービスの呼び出しを失敗させ、テキストのない
アプリケーションレベルのエラー（単なる `ToolExecutionException`）も同様です。
[エラー処理](/tutorials/tools#error-handling)を参照してください。

### HTTP ヘッダーとして運ばれるツールパラメータ {#tool-parameters-carried-as-http-headers}

Streamable HTTP 上の 2026-07-28 プロトコルでは、サーバーは、選択したツールの引数をリクエスト本文に加えて
HTTP ヘッダーとして送信するよう要求でき、これによりプロキシや
ゲートウェイは呼び出しを解析せずにルーティングや認可ができます。サーバーは、ツールの入力スキーマで
`x-mcp-header` を使ってそのようなパラメータを示します：

```json
{
  "name": "query_database",
  "inputSchema": {
    "type": "object",
    "properties": {
      "tenant": { "type": "string", "x-mcp-header": "X-Tenant-Id" },
      "sql": { "type": "string" }
    }
  }
}
```

ツールが呼び出されると、クライアントは `tenant` の値をリクエスト本文と
`Mcp-Param-X-Tenant-Id` HTTP ヘッダーの両方で送信します。これは自動的に行われ、
設定は不要です。ヘッダーに入れるのが安全でない値、たとえば非 ASCII
文字を含む値は、プロトコルの要求に従って Base64 エンコードされます。

この方法で示せるのは `string`、`integer`、`boolean` のパラメータのみで、ヘッダー名は
有効な HTTP トークンでなければならず、同じヘッダー名を 2 回要求することはできません。定義が
これらのルールに違反するツールは `listTools()` から除外され、警告がログに記録されます。クライアントには、
そのような呼び出しがどのようにサーバーに届くことを意図していたのかがわからないためです。

ヘッダー名はツール定義から読み取られるため、クライアントはそれらを送信する前に
ツール一覧を把握している必要があります。一度もツールを一覧表示していないクライアントで `executeTool()` を呼び出すと、
ヘッダーは省略され、警告がログに記録されます。先に `listTools()` を呼び出してください。ツールプロバイダーは
これを自動的に行います。

## `_meta` フィールドの提供 {#providing-_meta-fields}

MCP プロトコルでは、クライアントがサーバーに送信するすべてのリクエストと通知の `params` に `_meta` オブジェクトを
添付できます。これは、
OpenTelemetry のトレースコンテキスト、カスタムのアプリケーションメタデータ、またはサーバーが必要とする可能性のある
その他の帯域外情報を渡すために使用できます。

`_meta` フィールドを提供するには、クライアントビルダーに `McpMetaSupplier` を登録します。
サプライヤーはすべてのリクエストまたは通知の前に呼び出され、返された
マップが `params._meta` に配置されます。HTTP ヘッダーとは異なり、これは
すべてのトランスポート（stdio、HTTP、WebSocket）で機能します。

```java
McpClient mcpClient = DefaultMcpClient.builder()
    .transport(transport)
    .metaSupplier(context -> Map.of(
        "traceparent", "00-0af7651916cd43dd8448eb211c80319c-00f067aa0ba902b7-01",
        "custom-key", "custom-value"))
    .build();
```

サプライヤーは `McpCallContext`（null 許容）を受け取ります。これには、
送信されるメッセージと、該当する場合はそれをトリガーした
AI サービス呼び出しの `InvocationContext` が含まれます。これにより、サプライヤーは
どの操作が実行されているかに基づいて
メタデータを変えることができます。

## ロギング {#logging}

MCP プロトコルは、サーバーがクライアントにログメッセージを送信する方法も定義しています。
デフォルトでは、クライアントはこれらのログ
メッセージを変換し、SLF4J ロガーを使って記録します。この
動作を変更したい場合は、受信したログメッセージのコールバックとして機能する
`dev.langchain4j.mcp.client.logging.McpLogMessageHandler` という
インターフェースがあります。独自の
`McpLogMessageHandler` 実装を作成した場合は、MCP クライアントビルダーに渡します：

```java
McpClient mcpClient = new DefaultMcpClient.Builder()
    .transport(transport)
    .logHandler(new MyLogMessageHandler())
    .build();
```

## MCP リスナー {#mcp-listeners}

MCP クライアントは、クライアントの存続期間中に発生するイベントを
リッスンできるリスナーをサポートしています。インターフェース
`dev.langchain4j.mcp.client.McpClientListener` が、リスナー実装の
基盤となります。1 つのクライアントに複数のリスナーを登録でき、
それらはすべて、ツール呼び出し、プロンプトのレンダリング、リソースへのアクセスのたびに、その前後で呼び出されます。リスナーの呼び出し時には、対応する
`McpCallContext` が注入されます。このオブジェクトには、
サーバーに送信される実際の MCP メッセージと、該当する場合の
`InvocationContext` のインスタンス（この
呼び出しが AI サービス呼び出しの一部として行われる場合のみ）が含まれます。

リスナーは 1 つずつ、またはまとめて追加できます：

```java
McpClient mcpClient = DefaultMcpClient.builder()
    .transport(transport)
    .addListener(new MyFirstListener())
    .addListener(new MySecondListener())
    .addListeners(List.of(new MyThirdListener(), new MyFourthListener()))
    .build();
```

## リソース {#resources}

リソースを扱う方法は 2 つあります。アプリケーションが MCP クライアントの
リソース関連メソッドを呼び出してプログラムからリソースにアクセスするか、合成ツール（リソースの一覧を取得するツールと
リソースの内容を取得するツールの 2 つ）を介してリソースを
LLM 呼び出しに自動的に公開し、チャットモデルが自らリソースを参照できるようにするオプションがあります。

### プログラムによるリソースアクセス {#accessing-resources-programmatically}

サーバー上の [MCP リソース](https://modelcontextprotocol.io/docs/concepts/resources)の一覧を取得するには、
`client.listResources()` を使用します。リソーステンプレートの場合は `client.listResourceTemplates()` を使用します。
これは `McpResource` オブジェクトのリスト（またはそれぞれ `McpResourceTemplate`）を返します。これらには
リソースのメタデータ、最も重要なものとして URI が含まれます。

リソースの実際の内容を取得するには、リソースの URI を指定して `client.readResource(uri)` を使用します。
これは `McpReadResourceResult` を返し、そこには `McpResourceContents` オブジェクトのリストが含まれます（1 つの URI に複数のリソースコンテンツがある場合があり、
たとえば URI がディレクトリを表す場合などです）。各 `McpResourceContents` オブジェクトは、
バイナリ blob（`McpBlobResourceContents`）またはテキスト（`McpTextResourceContents`）のいずれかを表します。

### 合成ツールによるリソースの自動公開 {#exposing-resources-automatically-via-synthetic-tools}

`McpToolProvider` を構築する際に、ビルダーで `McpResourcesAsToolsPresenter` インスタンスを設定すると、
MCP ツールプロバイダーは `provideTools` メソッドの結果に 2 つの合成ツールを自動的に追加します。
これは、バックエンドの MCP サーバーがサポートする「通常の」ツールと並んで追加されます。1 つのツールはリソースの
一覧を取得するため、もう 1 つは特定のリソースを取得するためのものです。LangChain4j は、
これら 2 つのツールを追加する `DefaultMcpResourcesAsToolsPresenter` という名前のデフォルト実装を提供しています：

**_注意：_** このセクションの残りの部分では `DefaultMcpResourcesAsToolsPresenter` について説明します。異なる動作をする
独自の実装を差し込むこともできます。

- `list_resources`：バックエンドの MCP サーバーが公開するすべてのリソースを一覧表示します。このツールは引数を取りません。
- `get_resource`：リソースの内容を読み取ります。このツールは、リソースを一意に識別する 2 つの引数を取ります：
MCP サーバー名と URI です。

`list_resources` の出力は、次のような JSON 配列です：

```json
[ {
  "mcpServer" : "alice",
  "uri" : "file:///info",
  "uriTemplate" : null,
  "name" : "basicInfo",
  "description" : "Basic information about Alice",
  "mimeType" : "text/plain"
}, {
  "mcpServer" : "bob",
  "uri" : "file:///info",
  "uriTemplate" : null,
  "name" : "basicInfo",
  "description" : "Basic information about Bob",
  "mimeType" : "text/plain"
} ]
```

この配列内の各ドキュメントは 1 つのリソースを表します。各リソースは `uri` と `mcpServer` の組み合わせで識別され、
`mcpServer` は MCP クライアントの作成時に割り当てられた `key` の値です（`DefaultMcpClient.Builder#key` を参照）。
チャットモデルが `list_resources` ツールを呼び出すと、
このリソースの一覧を受け取り、その後 `read_resource` を呼び出すことを決定できます。`list_resources`
と `get_resource` ツールのデフォルトの説明は、ほとんどの状況で LLM にその使い方を説明するのに十分なはずです。ただし、
これらのツールとその引数の説明をカスタマイズする必要がある場合は、
`DefaultMcpResourcesAsToolsPresenter.Builder` のメソッドを使ってオーバーライドします。

### リソースのサブスクリプション {#resource-subscriptions}

MCP プロトコルは[リソースのサブスクリプション](https://modelcontextprotocol.io/specification/2025-11-25/server/resources#subscriptions)をサポートしており、
サーバー上のリソースが変更されたときにクライアントが通知を受け取れます。

#### レガシープロトコル（2025-11-25） {#legacy-protocol-2025-11-25}

特定のリソースの更新をサブスクライブするには、`client.subscribeToResource(uri)` を使用します。
サーバーがリソースを更新すると、`notifications/resources/updated` 通知が送信されます。
これらの通知を処理するには、`onResourceUpdated` ビルダーメソッドでコールバックを登録します：

```java
McpClient mcpClient = DefaultMcpClient.builder()
    .transport(transport)
    .onResourceUpdated((client, uri) -> {
        // re-read the updated resource
        McpReadResourceResult result = client.readResource(uri);
        // process the updated contents...
    })
    .build();

// subscribe to a resource
mcpClient.subscribeToResource("file:///status");

// later, unsubscribe
mcpClient.unsubscribeFromResource("file:///status");
```

#### モダンプロトコル（2026-07-28） {#modern-protocol-2026-07-28}

モダンプロトコルでは、複数の URI を受け取り
サブスクリプション ID を返す `subscribeToResources` を使用します：

```java
long subId = mcpClient.subscribeToResources(List.of("file:///status", "file:///config"));
// later, unsubscribe using the subscription ID
mcpClient.unsubscribeFromResources(subId);
```

サーバーは、サブスクリプション上で何かを送信する前に、それを確認しなければなりません。そのため、
`subscribeToResources` はその確認が届くまでブロックします。サーバーがサブスクリプションを拒否した場合、
要求された URI を拒否した場合、または無応答の場合、何も配信しないサブスクリプション ID を
返す代わりに、呼び出しは例外をスローします。クライアントが確認を待つ時間は
`resourcesTimeout` で制御します：

```java
McpClient mcpClient = DefaultMcpClient.builder()
    .transport(transport)
    .resourcesTimeout(Duration.ofSeconds(10))  // default: 60 seconds
    .build();
```

呼び出しはブロックするため、`onResourceUpdated` コールバックの内部から呼び出さないでください。
それらのコールバックは、サーバーからメッセージを読み取るスレッド上で実行されますが、これは確認を配信しなければならない
スレッドと同じだからです。

リスト変更通知（ツールリスト、プロンプトリスト、リソースリストの変更）については、
クライアントはデフォルトで自動的にサブスクライブします。これはビルダーの
フラグで制御できます：

```java
McpClient mcpClient = DefaultMcpClient.builder()
    .transport(transport)
    .subscribeToToolListChanges(true)      // default: true
    .subscribeToPromptListChanges(true)    // default: true
    .subscribeToResourceListChanges(true)  // default: true
    .build();
```

## プロンプト {#prompts}

サーバーから [MCP プロンプト](https://modelcontextprotocol.io/docs/concepts/prompts)の一覧を取得するには、
`client.listPrompts()` を使用します。このメソッドは `McpPrompt` の List を返します。`McpPrompt` には
プロンプトの名前と引数に関する情報が含まれます。

プロンプトの実際の内容をレンダリングするには、`client.getPrompt(name, arguments)` を使用します。レンダリングされたプロンプトには 1 つ以上の
メッセージが含まれ、これらは `McpPromptMessage` オブジェクトとして表されます。各 `McpPromptMessage` には、メッセージのロール（`user`、`assistant` など）
とメッセージの実際の内容が含まれます。現時点でサポートされているメッセージコンテンツタイプは、
`McpTextContent`、`McpImageContent`、`McpEmbeddedResource` です。

`McpPromptMessage.toChatMessage()` を使うと、それを LangChain4j コア API の汎用的な
`dev.langchain4j.data.message.ChatMessage` に変換できます。ただし、すべてのケースで可能なわけではありません。たとえば、
プロンプトメッセージの `role` が `assistant` でテキスト以外のコンテンツを含む場合は、例外がスローされます。
バイナリ blob コンテンツを含むメッセージの `ChatMessage` への変換は、ロールにかかわらずサポートされていません。

## Docker 経由での GitHub MCP サーバーの利用 {#using-the-github-mcp-server-through-docker}

次に、モデルコンテキストプロトコル（MCP）を使って、AI モデルと外部ツールを標準化された方法で橋渡しする方法を見てみましょう。
次の例では、LangChain4j の MCP クライアントを通じて GitHub とやり取りし、公開 GitHub リポジトリの最新のコミットを取得して要約します。
そのために、車輪の再発明をする必要はありません。[MCP の GitHub リポジトリ](https://github.com/modelcontextprotocol)にある既存の
[GitHub MCP サーバー実装](https://github.com/github/github-mcp-server)を使用できます。

アイデアは、Docker でローカル実行されている GitHub MCP サーバーに接続して最新のコミットを取得・要約する Java アプリケーションを構築することです。
この例では、MCP の stdio トランスポート機構を使って、Java アプリケーションと GitHub MCP サーバーの間で通信します。

## Docker での GitHub MCP サーバーのパッケージングと実行 {#packaging-and-executing-the-github-mcp-server-in-docker}

GitHub とやり取りするには、まず Docker で GitHub MCP サーバーをセットアップする必要があります。
GitHub MCP サーバーは、モデルコンテキストプロトコルを通じて GitHub とやり取りするための標準化されたインターフェースを提供します。
ファイル操作、リポジトリ管理、検索機能を可能にします。

GitHub MCP サーバーの Docker イメージをビルドするには、リポジトリをクローンするかコードをダウンロードして、[MCP servers の GitHub リポジトリ](https://github.com/modelcontextprotocol/servers/tree/main/src/github)からコードを取得する必要があります。
その後、ルートディレクトリに移動して次の Docker コマンドを実行します：

```bash
docker build -t mcp/github -f src/github/Dockerfile .
```
`Dockerfile` は必要な環境をセットアップし、GitHub MCP サーバー実装をインストールします。
ビルドが完了すると、イメージは `mcp/github` としてローカルで利用可能になります。

```bash
docker image ls

REPOSITORY   TAG         IMAGE ID        SIZE
mcp/github   latest      b141704170b1    173MB
```

## ツールプロバイダーの開発 {#developing-the-tool-provider}

LangChain4j を使って GitHub MCP サーバーに接続する `McpGithubToolsExample` という Java クラスを作成しましょう。このクラスは次のことを行います：

* Docker コンテナで GitHub MCP サーバーを起動します（`docker` コマンドは `/usr/local/bin/docker` にあります）
* stdio トランスポートを使って接続を確立します
* LLM を使って LangChain4j の GitHub リポジトリの直近 3 件のコミットを要約します

> **注意**：以下のコードでは、GitHub トークンを環境変数 `GITHUB_PERSONAL_ACCESS_TOKEN` で渡しています。ただし、認証が不要な公開リポジトリに対する一部の操作では、これは任意です。

実装は次のとおりです：

```java
public static void main(String[] args) throws Exception {

    ChatModel model = OpenAiChatModel.builder()
        .apiKey(System.getenv("OPENAI_API_KEY"))
        .modelName("gpt-4o-mini")
        .logRequests(true)
        .logResponses(true)
        .build();

    McpTransport transport = new StdioMcpTransport.Builder()
        .command(List.of("/usr/local/bin/docker", "run", "-e", "GITHUB_PERSONAL_ACCESS_TOKEN", "-i", "mcp/github"))
        .logEvents(true)
        .build();

    McpClient mcpClient = new DefaultMcpClient.Builder()
        .transport(transport)
        .build();

    ToolProvider toolProvider = McpToolProvider.builder()
        .mcpClients(List.of(mcpClient))
        .build();

    Bot bot = AiServices.builder(Bot.class)
        .chatModel(model)
        .toolProvider(toolProvider)
        .build();

    try {
        String response = bot.chat("Summarize the last 3 commits of the LangChain4j GitHub repository");
        System.out.println("RESPONSE: " + response);
    } finally {
        mcpClient.close();
    }
}
```

:::note
すべての LLM がツールを同じようによくサポートしているわけではありません。
ツールを理解し、選択し、正しく使用する能力は、特定のモデルとその機能に大きく依存します。
ツールをまったくサポートしないモデルもあれば、慎重なプロンプトエンジニアリングや
追加のシステム指示が必要なモデルもあります。
:::

> **注意**：この例は Docker を使用しているため、`/usr/local/bin/docker` にある Docker コマンドを実行します（パスはお使いの OS に合わせて変更してください）。Docker の代わりに Podman を使用したい場合は、コマンドを適宜変更してください。

## コードの実行 {#executing-the-code}

例を実行するには、システムで Docker が起動して動作していることを確認してください。
また、環境変数 `OPENAI_API_KEY` に OpenAI API キーを設定してください。

その後、Java アプリケーションを実行します。LangChain4j の GitHub リポジトリの直近 3 件のコミットを要約したレスポンスが、たとえば次のように得られるはずです：

```
Here are the summaries of the last three commits in the LangChain4j GitHub repository:

1. **Commit [36951f9](https://github.com/langchain4j/langchain4j/commit/36951f9649c1beacd8b9fc2d910a2e23223e0d93)** (Date: 2025-02-05)
   - **Author:** Dmytro Liubarskyi
   - **Message:** Updated to `upload-pages-artifact@v3`.
   - **Details:** This commit updates the GitHub Action used for uploading pages artifacts to version 3.

2. **Commit [6fcd19f](https://github.com/langchain4j/langchain4j/commit/6fcd19f50c8393729a0878d6125b0bb1967ac055)** (Date: 2025-02-05)
   - **Author:** Dmytro Liubarskyi
   - **Message:** Updated to `checkout@v4`, `deploy-pages@v4`, and `upload-pages-artifact@v4`.
   - **Details:** This commit updates multiple GitHub Actions to their version 4.

3. **Commit [2e74049](https://github.com/langchain4j/langchain4j/commit/2e740495d2aa0f16ef1c05cfcc76f91aef6f6599)** (Date: 2025-02-05)
   - **Author:** Dmytro Liubarskyi
   - **Message:** Updated to `setup-node@v4` and `configure-pages@v4`.
   - **Details:** This commit updates the `setup-node` and `configure-pages` GitHub Actions to version 4.

All commits were made by the same author, Dmytro Liubarskyi, on the same day, focusing on updating various GitHub Actions to newer versions.
```

## AI サービスなしでの MCP の利用 {#using-mcp-without-ai-services}

前の例では、高レベルの AI Services API で MCP を使用する方法を示しました。ただし、低レベル API を通じて MCP を使用することもできます。
構築した `DefaultMcpClient` インスタンスを手動で使用して、サーバーに対してコマンドを実行できます。いくつかの例：

```java
// obtain a list of tools from the server
List<ToolSpecification> toolSpecifications = mcpClient.listTools();

// build and execute a ChatRequest that has access to the MCP tools
ChatRequest chatRequest = ChatRequest.builder()
        .messages(UserMessage.from("What will the weather be like in London tomorrow?"))
        .toolSpecifications(toolSpecifications)
        .build();
ChatResponse response = chatModel.chat(chatRequest);
AiMessage aiMessage = response.aiMessage();

// if the LLM requested to invoke a tool, forward it to the MCP server
if(aiMessage.hasToolExecutionRequests()) {
    for (ToolExecutionRequest req : aiMessage.toolExecutionRequests()) {
        String resultString = mcpClient.executeTool(req);
        // prepare the result for adding it to the memory for the next ChatRequest...
        ToolExecutionResultMessage resultMessage = ToolExecutionResultMessage.from(req.id(), req.name(), resultString);
    }
}
```

（チャットの外で）MCP クライアントを使ってプログラムから直接ツールを実行したい場合は、
`ToolExecutionRequest` インスタンスを手動で構築する必要があります：

```java
// to execute a tool named "tool1" with argument "a=b"
ToolExecutionRequest request = ToolExecutionRequest.builder()
                .name("tool1")
                .arguments("{\"a\": \"b\"}")
                .build();
String toolResult = mcpClient.executeTool(request);
```

上のように、自分のコードが LLM のツール呼び出しを実行する場合、[ツール呼び出しポリシー](/tutorials/tool-approval)は動きません。
`ToolCallPolicy.requireApprovalForSideEffects()` と同じ規則で、どの呼び出しを承認すべきか決めるには、
`McpToolProvider` からツールを取得します。プロバイダーは各ツールに信頼できるサーバーのヒントを与え、クライアントがヒントを信頼しないサーバーのツールにはヒントを与えません。
その後 `ToolCallPolicy.hasSideEffectsToApprove(tool)` が、ポリシーの規則を 1 つのツールに適用します。これはヒントだけを読むため、
AI サービスと同様に `tool.requiresApproval()` も確認してください。承認必須とマークされたツールは、ヒントに関係なく承認を待ちます。
LLM にはプロバイダーのツールを提示し、各呼び出しは同じリストの同じ名前のツールで実行します。

```java
McpToolProvider toolProvider = McpToolProvider.builder().mcpClients(mcpClient).build();
UserMessage userMessage = UserMessage.from("What will the weather be like in London tomorrow?");
Map<String, AiServiceTool> tools = new LinkedHashMap<>();
for (AiServiceTool tool : toolProvider.provideTools(new ToolProviderRequest("default", userMessage)).aiServiceTools()) {
    tools.put(tool.name(), tool);
}

ChatRequest chatRequest = ChatRequest.builder()
        .messages(userMessage)
        .toolSpecifications(tools.values().stream().map(AiServiceTool::toolSpecification).toList())
        .build();
AiMessage aiMessage = chatModel.chat(chatRequest).aiMessage();

InvocationContext invocationContext = InvocationContext.builder().chatMemoryId("default").build();
List<ToolExecutionResultMessage> results = new ArrayList<>();
for (ToolExecutionRequest request : aiMessage.toolExecutionRequests()) {
    AiServiceTool tool = tools.get(request.name());
    if (tool == null) {
        results.add(ToolExecutionResultMessage.from(request, "There is no tool named " + request.name()));
        continue;
    }
    boolean approvalRequired = tool.requiresApproval() || ToolCallPolicy.hasSideEffectsToApprove(tool);
    if (approvalRequired && !userApproves(request)) { // userApproves: your own code that asks the user
        results.add(ToolExecutionResultMessage.from(request, "The user did not approve this call"));
        continue;
    }
    ToolExecutionResult result = tool.toolExecutor().executeWithContext(request, invocationContext);
    results.add(ToolExecutionResultMessage.builder()
            .id(request.id())
            .toolName(request.name())
            .contents(result.resultContents()) // text, or images too when the tool returns them
            .isError(result.isError())
            .build());
}
```

:::note
MCP クライアントは `executeToolAsync(...)` でスレッドをブロックせずにツールを実行でき、非同期およびリアクティブな AI Service モードがこれを使います。
[ノンブロッキングとリアクティブ](/tutorials/non-blocking)を参照してください。
:::

## ツールキャッシュに関する注意 {#notes-about-tool-caching}

`DefaultMcpClient` は MCP ツールの内部キャッシュを保持します。一度取得されると、
サーバーがリストが更新されたという通知を送信しない限り、ツールリストが
MCP サーバーから再度要求されることはありません。`DefaultMcpClient.evictToolListCache()` を呼び出すことで、
このキャッシュを手動でクリアできます。キャッシュを完全に無効にしたい場合は、
次のようにクライアントを構成します：

```java
McpClient mcpClient = new DefaultMcpClient.Builder()
    .key("MyMCPClient")
    .transport(transport)
    .cacheToolList(false)
    .build();
```


## ツール入力スキーマの制限 {#limit-on-tool-input-schemas}

ツール入力スキーマは、`$ref` 付きの `allOf` で `$defs` の定義を取り込めます。
`DefaultMcpClient` は参照される定義を使うたびにスキーマへコピーするため、
同じ定義を何度も参照する小さなスキーマでも非常に大きくなり得ます。
コピーはツールを含むリクエストのたびにモデルへも送られます。
そのようなスキーマからアプリケーションを守るため、コピーが 1 回の tools/list 応答（ツール一覧の 1 ページ）のツールに追加できるのは最大 10,000,000 文字
（JSON サイズの見積もり）までです。
同じ応答内のツールは、サーバーが列挙した順でこの上限を共有します。
上限を超えるツールはツール一覧から外れ、クライアントはツール名を含む警告をログに出します。
上限を使い切ると、同じ応答で後続の `$ref` 付き `allOf` を使うツールも外れます。
信頼するサーバーに非常に大きなスキーマのツールがある場合は、上限を上げられます。

```java
McpClient mcpClient = new DefaultMcpClient.Builder()
    .key("MyMCPClient")
    .transport(transport)
    .maxToolSchemaSize(50_000_000)
    .build();
```

クライアントはまた、`allOf` 内に 64 を超える `$ref` 定義を入れ子にした入力スキーマや、
定義コピー中に 500 段を超えて入れ子になったツールも除外します。
この 2 つの制限は固定です。ツールがどちらかに達すると警告がそう述べ、スキーマはサーバー側で簡略化する必要があります。

## ページ分割リストの上限 {#limits-on-paginated-lists}

MCP サーバーはツール、リソース、リソーステンプレート、プロンプトの長いリストをページ単位で返せます。サーバーがカーソルを返す間、`DefaultMcpClient` は次のページを要求し、全ページを一つのリストに集めます。無限にページを返すサーバーやメモリ容量を超えるデータから保護するため、各一覧操作には二つの上限があります。
- 最大 1,000 ページ（`maxListPages`）
- 全ページ合計で最大 50,000,000 文字（`maxListSize`）

同じカーソルが二度返る場合も、一覧が終わらないため停止します。これらの場合は `IllegalResponseException` で一覧操作が失敗します。全ページの取得はタイムアウト内に完了する必要があります。ツール一覧は `toolExecutionTimeout`、リソースとテンプレートは `resourcesTimeout`、プロンプトは `promptsTimeout` を使い、デフォルトは各 60 秒です。信頼できるサーバーの一覧が長い場合は上限を増やせます。

The client also stops when the server returns the same cursor twice, because such a list would never end.
In all these cases, the list operation fails with an `IllegalResponseException`.
A list operation must also finish within its timeout, all pages together:
`toolExecutionTimeout` for the tool list, `resourcesTimeout` for resources and resource templates,
and `promptsTimeout` for prompts (60 seconds each by default).
If a server you trust has a very long list, you can raise the limits:

```java
McpClient mcpClient = new DefaultMcpClient.Builder()
    .key("MyMCPClient")
    .transport(transport)
    .maxListPages(5_000)
    .maxListSize(200_000_000)
    .build();
```

## MCP レジストリクライアント {#mcp-registry-client}

LangChain4j は、
[MCP レジストリ](https://registry.modelcontextprotocol.io/docs#/)と通信できる別のクライアント実装も提供しています。現時点では、
読み取り専用の操作のみが実装されています（MCP サーバーの検索はできますが、サーバーの管理や追加は
サポートされていません。そのためには
[公式ツール](https://github.com/modelcontextprotocol/registry/blob/main/docs/guides/publishing/publish-server.md)を使用してください）。

**_警告：_** MCP サーバーを発見して使用すること（特にローカルで実行すること）は、重大なセキュリティリスクをもたらす可能性があります。
公開レジストリで見つけた MCP サーバーを実行する前に、信頼できることを確認してください。

レジストリクライアントは
`dev.langchain4j.mcp.registryclient` パッケージにあり、次のように初期化できます：

```java
McpRegistryClient client = DefaultMcpRegistryClient.builder()
        .baseUrl("URL-OF-THE-REGISTRY")
        .build();
```

ベース URL が指定されない場合、公式レジストリ（https://registry.modelcontextprotocol.io）がデフォルトとして使用されます。 クライアントは既定では HTTP リダイレクトに従いません。必要な場合はビルダーで `followRedirects(true)` を呼び、信頼できるレジストリでのみ有効にしてください。他のホストにも追従し、カスタムヘッダーを送信します。
その後、MCP サーバーを検索するには、`registry.listServers(McpServerListRequest)` メソッドを使用します。`McpServerListRequest`
オブジェクトは `McpServerListRequest.Builder` クラスを使って構築できます。LangChain4j の Java API は、
公式の [MCP Registry Reference](https://registry.modelcontextprotocol.io/docs) に記載されている
MCP レジストリの REST API を忠実に反映しています。
