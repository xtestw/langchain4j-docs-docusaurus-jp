---
sidebar_position: 33
---

# カスタマイズ可能なHTTPクライアント {#customizable-http-client}

OpenAI、Ollama、MCP Streamable HTTP トランスポートなど、一部の LangChain4j モジュールでは、リモート API の呼び出しに使う HTTP クライアントをカスタマイズできます。

`langchain4j-http-client` モジュールは、これらのモジュールがリモート API を呼び出すための `HttpClient` SPI を実装します。
つまり、基盤となるHTTPクライアントをカスタマイズでき、
`HttpClient` SPIを実装することで他の任意のHTTPクライアントも統合できます。

現在、次の組み込み実装があります：
- `langchain4j-http-client-jdk`モジュールの`JdkHttpClient`。
サポート対象のモジュール（例：`langchain4j-open-ai`）でほかの実装を使用しない場合のフォールバックです。
- `langchain4j-http-client-spring-boot4-restclient`/`langchain4j-http-client-spring-restclient`モジュールの`SpringRestClient`。
サポートされているモジュールのSpring Bootスターター（例：`langchain4j-open-ai-spring-boot4-starter`/`langchain4j-open-ai-spring-boot-starter`）を使用する場合、デフォルトで使用されます。
- `langchain4j-http-client-apache`モジュールの`ApacheHttpClient`。
- `langchain4j-http-client-okhttp`モジュールの`OkHttpClient`。

## HTTP クライアントの選択 {#selecting-an-http-client}

builder またはクライアントを明示的に渡さない場合、サポート対象のモジュールはクラスパス上の `HttpClientBuilderFactory` 実装を検出します。JDK クライアントはフォールバックです。

| 利用可能な実装 | 選択されるクライアント |
|---|---|
| JDK のみ | JDK |
| JDK 以外が一種類のみ | そのクライアント |
| JDK とそれ以外が一種類 | JDK 以外のクライアント |
| JDK 以外の複数の実装が最高優先度で同点 | 競合エラー |

ファクトリーは `priority()` をオーバーライドして選択に影響を与えられます。値が高いほど優先されます。デフォルトは `0`、JDK ファクトリーは `PrioritizedFactory.YIELDS_TO_OTHERS`（`-100`）です。最高優先度で同点の場合、クラスパスの順序に依存せずエラーになります。

システムプロパティ `langchain4j.http.clientBuilderFactory` を指定すると優先度より優先されます。値は利用可能なファクトリーの完全修飾クラス名です。ほかの実装があっても JDK を選ぶ例：

```text
-Dlangchain4j.http.clientBuilderFactory=dev.langchain4j.http.client.jdk.JdkHttpClientBuilderFactory
```

builder を明示的に渡すと、検出とこのシステムプロパティは使用されません。

MCP Streamable HTTP トランスポートには別の規則があります。[カスタム HTTP クライアント](./mcp.md#custom-http-client)を参照してください。

## リダイレクト {#redirects}

HTTP リダイレクト（3xx 応答）の既定動作はクライアントごとに異なります。JDK は追従せず、OkHttp と Apache は追従します。ビルダーで `followRedirects(...)` を呼んで選択できます。

```java
OkHttpClientBuilder okHttpClientBuilder = OkHttpClient.builder()
        .followRedirects(false); // return 3xx responses instead of following them
```

追従時には、追加したヘッダー（API キーなど）が新しい場所への要求に含まれる場合があります。`307` と `308` では要求本文も含まれ、別のホストにも送られ得ます。信頼できるサーバーでのみ追従を有効にしてください。

JDK、OkHttp、Apache のビルダーは `followRedirects(...)` をサポートします。非対応のビルダーは `UnsupportedFeatureException` を投げます。

## JDKの`HttpClient`のカスタマイズ {#customizing-jdks-httpclient}

```java
HttpClient.Builder httpClientBuilder = HttpClient.newBuilder()
        .sslContext(...);

JdkHttpClientBuilder jdkHttpClientBuilder = JdkHttpClient.builder()
        .httpClientBuilder(httpClientBuilder);

OpenAiChatModel model = OpenAiChatModel.builder()
        .httpClientBuilder(jdkHttpClientBuilder)
        .apiKey(System.getenv("OPENAI_API_KEY"))
        .modelName("gpt-6-luna")
        .build();
```

### HTTPバージョン {#http-version}

デフォルトでは、`JdkHttpClient`は`https://`のURLに対して（サーバーが対応していれば）HTTP/2を使用し、
プレーンな`http://`のURLに対してはHTTP/1.1を使用します。プレーンHTTP上でHTTP/2を使うには`Upgrade: h2c`リクエストが必要ですが、多くのサーバーは
これを正しく処理しません。たとえば、uvicorn上で`httptools`パーサーを使用して動作するPythonサーバー
（vLLMやXinferenceなど）はリクエストボディを無視し、TomcatやReactor NettyでHTTP/2を有効にしたJavaサーバーは
大きなリクエストを拒否したり、応答を停止したりします。
典型的な症状は、リクエストボディがないというサーバーエラー（例：`Field required`）、
`Unsupported upgrade request`、`413 Request Entity Too Large`、あるいはタイムアウトするまでリクエストがハングすることです。

:::note
バージョン1.23.0より前は、`JdkHttpClient`はプレーンな`http://`のURLに対してもHTTP/2を使用していました。
古いバージョンを使用していて上記の症状が発生する場合は、以下に示すように
`.version(HttpClient.Version.HTTP_1_1)`を指定した`HttpClient.Builder`を渡してください。
:::

独自の`HttpClient.Builder`を指定した場合（たとえば、プロキシや`SSLContext`を設定するため）、
そこで設定されたHTTPバージョンがすべてのURLに使用されます。バージョンを設定しなかった場合、JDKのデフォルトは
HTTP/2であるため、プレーンな`http://`リクエストでは再び`Upgrade: h2c`リクエストが送信されます。
その場合にHTTP/1.1を使用するには、バージョンを明示的に設定します：

```java
HttpClient.Builder httpClientBuilder = HttpClient.newBuilder()
        .proxy(...)
        .version(HttpClient.Version.HTTP_1_1);

JdkHttpClientBuilder jdkHttpClientBuilder = JdkHttpClient.builder()
        .httpClientBuilder(httpClientBuilder);
```

逆に、プレーンHTTPサーバーが`Upgrade: h2c`リクエストに対応していて、HTTP/2を使用したい場合は、
`.version(HttpClient.Version.HTTP_2)`を指定したビルダーを渡してください。

:::note
`HttpClient`の実装は、ノンブロッキングの対応メソッドも提供できます。単一のレスポンス用の`executeAsync(...)`と、
パース済みのServer-Sent Eventsのコールドな`Flow.Publisher`を返す`stream(...)`です。同梱のJDK、OkHttp、
Apacheの各クライアントは両方を実装しており、`spring-webflux`がクラスパスにある場合は`SpringRestClient`も両方を実装します。
[ノンブロッキングとリアクティブ](/tutorials/non-blocking)を参照してください。
:::

## Springの`RestClient`のカスタマイズ {#customizing-springs-restclient}

```java
SpringRestClientBuilder springRestClientBuilder = SpringRestClient.builder()
        .restClientBuilder(RestClient.builder())
        .clientHttpRequestFactoryBuilder(ClientHttpRequestFactoryBuilder.httpComponents())
        .streamingRequestExecutor(new VirtualThreadTaskExecutor());

OpenAiChatModel model = OpenAiChatModel.builder()
        .httpClientBuilder(springRestClientBuilder)
        .apiKey(System.getenv("OPENAI_API_KEY"))
        .modelName("gpt-6-luna")
        .build();
```

`SpringRestClient`は、ブロッキングリクエストを`RestClient`で、ノンブロッキングリクエスト（`executeAsync(...)`と
`stream(...)`）を`WebClient`で送信します。後者にはクラスパス上の`spring-webflux`が必要です。`spring-webflux`はオプションのため、
`WebClient.Builder`は`WebClientBuilderHolder`に包んで渡します：

```java
SpringRestClientBuilder springRestClientBuilder = SpringRestClient.builder()
        .restClientBuilder(RestClient.builder())
        .webClientBuilder(WebClientBuilderHolder.of(WebClient.builder()))
        .clientHttpConnectorBuilder(ClientHttpConnectorBuilder.reactor()); // optional: pins the connector
```

`SpringRestClient`は、タイムアウトを適用するためにリクエストファクトリーとコネクターを自身で構築します。そのため、`RestClient.Builder`に設定したリクエストファクトリーや、
`WebClient.Builder`に設定したコネクターは使用されません。代わりに
`clientHttpRequestFactoryBuilder(...)`と`clientHttpConnectorBuilder(...)`でHTTPクライアントを選択してください。

SSLバンドルやリダイレクトなど、Spring BootのHTTPクライアント設定を適用するには、Spring Bootが構成する
設定Beanをインジェクトして渡します：Spring Boot 4では`httpClientSettings(...)`で`HttpClientSettings`を、
Spring Boot 3では`clientHttpRequestFactorySettings(...)`で`ClientHttpRequestFactorySettings`を、
`clientHttpConnectorSettings(...)`で`ClientHttpConnectorSettings`を渡します。これらの設定に含まれるタイムアウトはLangChain4jの
モデルでは使用されず、モデルは常に独自のタイムアウトを設定します。代わりにモデルのビルダーでタイムアウトを設定してください。

### JDKクライアントでのHTTPバージョン {#http-version-with-the-jdk-client}

JDKの`HttpClient`が使用される場合（Springが自動的に選択する場合（クラスパスにApache HttpComponents、Jetty、Reactor Nettyがない場合）も、
`clientHttpRequestFactoryBuilder(...)`または`clientHttpConnectorBuilder(...)`で自分で設定する場合も同様）、
`SpringRestClient`は`JdkHttpClient`と同じ動作をします。プレーンな`http://`リクエストはHTTP/1.1で送信され、`https://`
リクエストはサーバーが対応していればHTTP/2を使用します。これはブロッキングとノンブロッキングの両方のリクエストに適用されます。
プレーンHTTPでHTTP/2が使用されない理由については、[HTTPバージョン](#http-version)を参照してください。

:::note
バージョン1.23.0-beta33より前は、`SpringRestClient`はプレーンな`http://`のURLに対してもHTTP/2を使用していました。
古いバージョンを使用していて、[HTTPバージョン](#http-version)で説明した症状が発生する場合は、
バージョンを明示的に設定してください：

```java
SpringRestClientBuilder springRestClientBuilder = SpringRestClient.builder()
        .clientHttpRequestFactoryBuilder(ClientHttpRequestFactoryBuilder.jdk()
                .withHttpClientCustomizer(builder -> builder.version(HttpClient.Version.HTTP_1_1)))
        .clientHttpConnectorBuilder(ClientHttpConnectorBuilder.jdk() // only needed for non-blocking requests
                .withHttpClientCustomizer(builder -> builder.version(HttpClient.Version.HTTP_1_1)));
```
:::

## Apacheの`HttpClient`のカスタマイズ {#customizing-apaches-httpclient}

```java
org.apache.hc.client5.http.impl.classic.HttpClientBuilder httpClientBuilder = org.apache.hc.client5.http.impl.classic.HttpClientBuilder.create();

ApacheHttpClientBuilder apacheHttpClientBuilder = ApacheHttpClient.builder()
        .httpClientBuilder(httpClientBuilder);

OpenAiChatModel model = OpenAiChatModel.builder()
        .httpClientBuilder(apacheHttpClientBuilder)
        .apiKey(System.getenv("OPENAI_API_KEY"))
        .modelName("gpt-6-luna")
        .build();
```
