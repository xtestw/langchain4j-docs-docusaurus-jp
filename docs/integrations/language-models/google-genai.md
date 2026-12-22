---
sidebar_position: 8
---

# Google Gen AI（実験的） {#google-gen-ai-experimental}

https://github.com/googleapis/java-genai

> [!WARNING]  
> この統合は現在**実験的**とマークされています。API と実装は将来のリリースで変更される可能性があります。
> 新しい公式 Google Gen AI Java SDK（`com.google.genai:google-genai`）を使用します。

## 目次 {#table-of-contents}

- [Maven 依存関係](#maven-dependency)
- [API キー](#gemini-developer-api-api-key)
- [利用可能なモデル](#models-available)
- [GoogleGenAiChatModel](#googlegenaichatmodel)
    - [設定](#configuring)
- [GoogleGenAiStreamingChatModel](#googlegenaistreamingchatmodel)
    - [Executor](#executor)
- [GoogleGenAiEmbeddingModel](#googlegenaiembeddingmodel)
- [GoogleGenAiImageModel](#googlegenaiimagemodel)
- [GoogleGenAiTextToSpeechModel](#googlegenaitexttospeechmodel)
- [GoogleGenAiDecisionModel](#googlegenaidecisionmodel)
- [リクエストとレスポンスのログ](#request--response-logging)
- [Batch API](#batch-api)
- [ツール](#tools)
    - [独自ツールと組み込みツールの組み合わせ](#combining-your-tools-with-built-in-tools)
- [コード実行](#code-execution)
- [JSON Schema / 構造化出力](#json-schema--structured-outputs)
- [Grounding メタデータ](#grounding-metadata)
- [カスタムラベル](#custom-labels)
- [File API](#file-api)
- [キャッシュコンテンツのサポート](#cached-content-support)
- [Thinking モデル（Gemini 3.0+）](#thinking-models-gemini-30)
- [トークン使用量](#token-usage--automatic-continuation)
- [マルチモーダル（オーディオ、ビデオ、PDF）](#multimodality-audio-video-pdf)
- [音声文字起こし](#audio-transcription)
- [画像生成出力](#image-generation-output)
- [トークン数推定器](#token-count-estimator)
- [モデルカタログ](#model-catalog)

## Maven 依存関係 {#maven-dependency}

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-google-genai</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```

## 認証 {#authentication}

API キーまたは Google Cloud Vertex AI 認証情報を使用して Gemini モデルで認証できます。

<a id="api-key"></a>
### Gemini Developer API（API キー） {#gemini-developer-api-api-key}

API キーはこちらから無料で取得できます：https://ai.google.dev/gemini-api/docs/api-key。
`.apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))` を使用してビルダーに提供できます。

### Google Cloud Vertex AI {#google-cloud-vertex-ai}

Vertex AI を使用している場合、Google Credentials とプロジェクト ID およびロケーションを使用して認証できます。利用可能な場合、統合は Application Default Credentials（ADC）を自動的に使用します。または明示的に提供することもできます。

```java
ChatModel gemini = GoogleGenAiChatModel.builder()
    // .googleCredentials(...) // Optional: explicitly provide credentials
    .projectId("your-google-cloud-project-id")
    .location("us-central1")
    .modelName("gemini-3.8-flash")
    .build();
```

### API バージョン {#api-version}

LangChain4j が構築するクライアントは、Gemini Developer API の `v1beta` バージョンを呼び出します。別のバージョンを呼び出すには、ビルダーで
`apiVersion(...)` を設定するか、環境変数 `GOOGLE_GENAI_API_VERSION` を設定します：

```java
ChatModel gemini = GoogleGenAiChatModel.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .modelName("gemini-3.8-flash")
    .apiVersion("v1")
    .build();
```

音声生成や明示的なコンテキストキャッシュなどの一部機能、および `gemini-flash-latest` のようなモデルエイリアスは、
`v1beta` でのみ利用できます。

### 独自の `Client` を使う {#using-your-own-client}

このモジュールの各ビルダーは、事前設定済みの `com.google.genai.Client` も `.client(...)` で受け取ります。その場合の API バージョンは
クライアント側のものになり、Google GenAI SDK は Gemini Developer API 上でデフォルトで `v1` を使います。
`v1beta` でのみ利用できる機能を使うには、クライアント側で API バージョンを設定してください：

```java
Client client = Client.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .httpOptions(HttpOptions.builder().apiVersion("v1beta").build())
    .build();

ChatModel gemini = GoogleGenAiChatModel.builder()
    .client(client)
    .modelName("gemini-3.8-flash")
    .build();
```

## 利用可能なモデル {#models-available}

ドキュメントで[利用可能なモデル](https://ai.google.dev/gemini-api/docs/models/gemini)のリストを確認してください。

* `gemini-3.1-pro-preview`
* `gemini-3.1-flash-lite`
* `gemini-3-pro-preview`
* `gemini-3-flash-preview`
* `gemini-2.5-pro`
* `gemini-2.5-flash`
* `gemini-2.5-flash-lite`

（`-image`、`-tts`、`-live` などの専用プレビューモデルの完全な一覧については、[公式ドキュメント](https://ai.google.dev/gemini-api/docs/models)を参照してください）。

<a id="googlegenAichatmodel"></a>
## GoogleGenAiChatModel {#googlegenaichatmodel}

通常の `chat(...)` メソッドが利用できます。

```java
ChatModel gemini = GoogleGenAiChatModel.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .modelName("gemini-2.5-flash")
    .build();

String response = gemini.chat("Hello Gemini!");
```

および `ChatResponse chat(ChatRequest req)` メソッド:

```java
ChatModel gemini = GoogleGenAiChatModel.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .modelName("gemini-2.5-flash")
    .build();

ChatResponse chatResponse = gemini.chat(ChatRequest.builder()
    .messages(UserMessage.from(
        "How many R's are there in the word 'strawberry'?"))
    .build());

String response = chatResponse.aiMessage().text();
```

### 設定 {#configuring}

```java
ChatModel gemini = GoogleGenAiChatModel.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    // or .googleCredentials(...)
    .projectId(...)
    .location(...)
    .modelName("gemini-2.5-flash")
    .temperature(1.0)
    .topP(0.95)
    .topK(64)
    .seed(42)
    .maxOutputTokens(8192)
    .timeout(Duration.ofSeconds(60))
    .maxRetries(2)
    .stopSequences(List.of(...))
    .safetySettings(List.of(...))
    .responseFormat(ResponseFormat.JSON)
    .enableGoogleSearch(true)
    .enableGoogleMaps(true)
    .enableUrlContext(true)
    .enableCodeExecution(true)
    .includeCodeExecutionOutput(true)
    .allowedFunctionNames(List.of("getWeather"))
    .thinkingLevel("LOW")
    .listeners(...)
    .build();
```

### 高度: `GenerateContentConfig` のカスタマイズ {#advanced-customizing-the-generatecontentconfig}

ビルダーメソッドは、最も一般的なオプションをカバーしています。基盤となる Google Gen AI Java SDK のオプションのうち、ビルダーメソッドでまだ公開されていないものを設定するには、`generateContentConfigCustomizer` を登録します。これは、この統合が `GenerateContentConfig.Builder`（生成パラメータ、ツール、システム指示など）を設定し終えた後、設定が構築される直前に `GenerateContentConfig.Builder` を受け取るため、リクエストごとのツールとシステム指示を保持したまま、追加のオプションを設定したり既存のオプションを上書きしたりできます。

```java
ChatModel gemini = GoogleGenAiChatModel.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .modelName("gemini-2.5-flash")
    .generateContentConfigCustomizer(config -> config.responseLogprobs(true).logprobs(5))
    .build();
```

これは `GoogleGenAiStreamingChatModel` でも同じように機能します。

## リクエストとレスポンスのログ {#request--response-logging}

デバッグ、トラブルシューティング、監査の目的で、`GoogleGenAiChatModel`、`GoogleGenAiStreamingChatModel`、`GoogleGenAiEmbeddingModel`、`GoogleGenAiImageModel` でリクエストとレスポンスのログを有効にできます。

これらのログをキャプチャするには、モデルビルダーで `.logRequests(true)`、`.logResponses(true)`（または `.logRequestsAndResponses(true)` で両方）を設定します。

```java
ChatModel gemini = GoogleGenAiChatModel.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .modelName("gemini-2.5-flash")
    .logRequests(true)
    .logResponses(true)
    // Or: .logRequestsAndResponses(true)
    .build();
```

### ログ設定のセットアップ {#logging-configuration-setup}

Google Gen AI 統合モジュール内のすべてのログは、標準の **SLF4J** ファサードを通じてルーティングされます。実際に出力を表示するには、次を確認してください。
1. SLF4J バインディング（実装）が依存関係に存在する。
2. ログフレームワークが、パッケージ `dev.langchain4j.model.google.genai` の `INFO` レベルでログを出力するように設定されている。

以下は一般的なログ環境のセットアップパターンです。

#### 1. Logback を使用したセットアップ {#1-setup-using-logback}

プロジェクトに Logback classic 実装を追加します。

##### Maven {#maven}
```xml
<dependency>
    <groupId>ch.qos.logback</groupId>
    <artifactId>logback-classic</artifactId>
    <version>1.5.8</version> <!-- or your preferred version -->
</dependency>
```

##### Gradle {#gradle}
```groovy
implementation 'ch.qos.logback:logback-classic:1.5.8'
```

次に、`src/main/resources/logback.xml` ファイルでログレベルを設定します。例:

```xml
<configuration>
    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <!-- Configure the package specifically for Google Gen AI logging -->
    <logger name="dev.langchain4j.model.google.genai" level="INFO" />

    <root level="WARN">
        <appender-ref ref="STDOUT" />
    </root>
</configuration>
```

#### 2. Spring Boot アプリケーションでのセットアップ {#2-setup-in-spring-boot-applications}

Spring Boot は自動的に SLF4J プロバイダーを提供します。`application.properties`（または同等の `application.yml`）でログレベルを設定するだけです。

```properties
# Enable logging for Google Gen AI models {#enable-logging-for-google-gen-ai-models}
logging.level.dev.langchain4j.model.google.genai=INFO
```

#### 3. SLF4J Simple でのセットアップ {#3-setup-with-slf4j-simple}

スクリプトまたはシンプルなコマンドラインアプリケーションを作成している場合は、軽量の `slf4j-simple` バックエンドを使用できます。

##### Maven {#maven}
```xml
<dependency>
    <groupId>org.slf4j</groupId>
    <artifactId>slf4j-simple</artifactId>
    <version>2.0.13</version>
</dependency>
```

アプリケーション起動時にシステムプロパティ経由で SLF4J Simple を設定します。

```bash
java -Dorg.slf4j.simpleLogger.log.dev.langchain4j.model.google.genai=INFO -jar app.jar
```

または、`src/main/resources/` に次の内容の `simplelogger.properties` ファイルを作成します：

```properties
org.slf4j.simpleLogger.log.dev.langchain4j.model.google.genai=info
```

## GoogleGenAiStreamingChatModel {#googlegenaistreamingchatmodel}

`GoogleGenAiStreamingChatModel` を使用すると、レスポンスのテキストをトークンごとにストリーミングできます。
レスポンスは `StreamingChatResponseHandler` で処理する必要があります。

```java
StreamingChatModel gemini = GoogleGenAiStreamingChatModel.builder()
        .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
        .modelName("gemini-2.5-flash")
        .build();

CompletableFuture<ChatResponse> futureResponse = new CompletableFuture<>();

gemini.chat("Tell me a joke about Java", new StreamingChatResponseHandler() {

    @Override
    public void onPartialResponse(String partialResponse) {
        System.out.print(partialResponse);
    }

    @Override
    public void onCompleteResponse(ChatResponse completeResponse) {
        futureResponse.complete(completeResponse);
    }

    @Override
    public void onError(Throwable error) {
        futureResponse.completeExceptionally(error);
    }
});

futureResponse.join();
```

### Executor {#executor}

Google Gen AI SDK はストリーミングを**ブロッキング**の `ResponseStream` イテレータとして公開します。各チャンクはブロッキングの `next()` 呼び出しによって配信されます。したがって、`GoogleGenAiStreamingChatModel` は呼び出し元のスレッド外でその反復を駆動するために `ExecutorService` を必要とします。

渡さない場合、`DefaultExecutorProvider` の共有デフォルトが使用されます（遅延初期化、利用可能な場合は仮想スレッドを使用）。これはすぐに動作しますが、**本番環境では推奨されません**。デフォルトのエグゼキュータは無制限で、JVM 全体に及び、アプリケーションのライフサイクルに結び付けられていないため、バックプレッシャー、グレースフルシャットダウン、メトリクスでの可視性を提供しません。

ほぼ常に独自のエグゼキュータを提供すべきです。たとえば、フレームワーク管理のタスクエグゼキュータ（Spring `TaskExecutor`、Quarkus `ManagedExecutor` など）、所有する仮想スレッドエグゼキュータ、または同時実行予算に合わせて調整された有界プールです。

```java
ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor(); // or your framework's executor

StreamingChatModel gemini = GoogleGenAiStreamingChatModel.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .modelName("gemini-2.5-flash")
    .executor(executor)
    .build();
```

## ツール {#tools}

ツール（関数呼び出し）がサポートされています。LangChain4j の `AiServices` を使用して定義できます。

```java
class WeatherForecastService {
    @Tool("Get the weather forecast for a location")
    String getForecast(@P("Location to get the forecast for") String location) {
        return "The weather in " + location + " is sunny and 25°C.";
    }
}

interface WeatherAssistant {
    String chat(String userMessage);
}

WeatherForecastService weatherForecastService = new WeatherForecastService();

ChatModel gemini = GoogleGenAiChatModel.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .modelName("gemini-2.5-flash")
    .temperature(0.0)
    .build();

WeatherAssistant weatherAssistant = AiServices.builder(WeatherAssistant.class)
    .chatModel(gemini)
    .tools(weatherForecastService)
    .build();

String response = weatherAssistant.chat("What is the weather forecast for Tokyo?");
```

### 独自ツールと組み込みツールの組み合わせ {#combining-your-tools-with-built-in-tools}

独自ツールは、Google Search、Google Maps、URL コンテキスト、コード実行と同じリクエストで使えます。
モデルは先に Web を検索したりコードを実行したりしてから、その結果で独自ツールの 1 つを呼び出せます。

```java
ChatModel gemini = GoogleGenAiChatModel.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .modelName("gemini-3.8-flash")
    .enableGoogleSearch(true)
    .build();

WeatherAssistant weatherAssistant = AiServices.builder(WeatherAssistant.class)
    .chatModel(gemini)
    .tools(weatherForecastService)
    .build();

String response = weatherAssistant.chat("Which city hosts the next Summer Olympics, and what is its weather forecast?");
```

- Gemini API はこの組み合わせを Gemini 3 モデル以降でのみ受け付け、プレビュー機能として掲載しています。
- Vertex AI では、`gemini-3.8-flash` と `gemini-3.1-flash-lite` が Google Search またはコード実行と独自ツールの併用を受け付けます。
  Vertex AI は検索の `toolCall` と `toolResponse` 部分を返さないため、`AiMessage` には実行済みコードだけが残ります。
- API が返す検索、ページ読み取り、コード実行は `AiMessage` に保持され、次のリクエストで一緒に送られます。
  これは Gemini API の要件です。それらがないと、モデルが検索を再実行したり、独自ツールの呼び出しを繰り返したりする可能性があるため、
  返されたままの `AiMessage` をチャットメモリに残してください。
- これらは会話の以降の各リクエストの入力トークンにも数えられます。`gemini-3.8-flash` での検索は数十トークン程度ですが、
  Google Maps の結果は数千トークンになることもあります。

## コード実行（Code Execution） {#code-execution}

`enableCodeExecution(true)` を使用すると、Gemini は Python コードを作成し、Google がホストするサンドボックスで実行して、その結果を回答に使用できます。
計算やデータ分析に適しており、アプリケーション内では何も実行されません。

```java
ChatModel gemini = GoogleGenAiChatModel.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .modelName("gemini-3.8-flash")
    .enableCodeExecution(true)
    .includeCodeExecutionOutput(true)
    .build();

String answer = gemini.chat("What is 2 to the power of 100? Generate and run code to compute it.");
```

デフォルトでは、モデルの回答のみが返されます。`includeCodeExecutionOutput(true)` を使用すると、実行されたコードとその出力が、Gemini が返す順序で `AiMessage` のテキストに追加されます：

````text
Code executed:
```python
print(2**100)
```

Output:
```
1267650600228229401496703205376
```

2 to the power of 100 is 1267650600228229401496703205376.
````

When the code fails or runs too long, the outcome (`OUTCOME_FAILED` or `OUTCOME_DEADLINE_EXCEEDED`) and the error output are added instead of the output.

- Charts the code draws, for example with matplotlib, are returned as images: see `response.aiMessage().images()`.
- The code is Python, runs for at most 30 seconds, and can only use the libraries of the sandbox, such as numpy, pandas and matplotlib.
- The current Gemini models reject a request that combines code execution with your own tools. The same applies to Google Search.

To read the code and its result as SDK objects, use the raw response:

```java
ChatResponse response = gemini.chat(ChatRequest.builder()
    .messages(UserMessage.from("What is 2 to the power of 100? Generate and run code to compute it."))
    .build());

GoogleGenAiChatResponseMetadata metadata = (GoogleGenAiChatResponseMetadata) response.metadata();

for (Part part : metadata.rawResponse().parts()) {
    part.executableCode().ifPresent(code -> System.out.println(code.code().orElse("")));
    part.codeExecutionResult().ifPresent(result ->
        System.out.println(result.outcome().orElse(null) + ": " + result.output().orElse("")));
}
```

`GoogleGenAiStreamingChatModel` も同じオプションを受け付けますが、その生のレスポンスには最後にストリーミングされたチャンクしか含まれないため、
コードとその結果を SDK オブジェクトとして読み取るには `GoogleGenAiChatModel` を使用してください。

## JSON Schema / 構造化出力 {#json-schema--structured-outputs}

`langchain4j-google-genai` 統合は、LangChain4j の JSON スキーマ（`ResponseFormat.jsonSchema()`）を公式 Google Gen AI SDK の `ResponseSchema` に直接マップします。これにより、強く型付けされた Java レコードをネイティブに抽出できます！

```java
record WeatherForecast(
    @Description("minimum temperature") Integer minTemperature,
    @Description("maximum temperature") Integer maxTemperature,
    @Description("chances of rain") boolean rain
) { }

interface WeatherForecastAssistant {
    WeatherForecast extract(String forecast);
}

ChatModel gemini = GoogleGenAiChatModel.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .modelName("gemini-2.5-flash")
    .build();

WeatherForecastAssistant forecastAssistant = AiServices.builder(WeatherForecastAssistant.class)
    .chatModel(gemini)
    .build();

WeatherForecast forecast = forecastAssistant.extract("""
    Morning: The day dawns bright and clear in Osaka...
    Temperatures climb to a comfortable 22°C (72°F) and 
    will drop to 15°C (59°F).
    """);
```

> [!NOTE]  
> Google Gen AI API には、高度な JSON スキーマ機能（`anyOf` / ポリモーフィック型付けなど）にいくつかの制限があります。シンプルな POJO、リスト、ネストされたオブジェクトは完全にサポートされています。

## キャッシュコンテンツのサポート {#cached-content-support}

複数のリクエストにわたって再利用される非常に大きなコンテキストウィンドウ（大規模なシステムプロンプト、大きなドキュメント、または広範なコードベースなど）を扱う場合、コンテンツをキャッシュすることでコストとレイテンシを大幅に削減できます。 

公式の Google Gen AI SDK または API を使用してキャッシュコンテンツを作成したら、一意のキャッシュ識別子を LangChain4j チャットモデルビルダーに簡単に渡すことができます。

```java
// Pass your cached content URI here
String cachedContentUri = "projects/123456/locations/us-central1/cachedContents/my-cached-content-789";

ChatModel gemini = GoogleGenAiChatModel.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .modelName("gemini-2.5-pro")
    .cachedContent(cachedContentUri)
    .build();

// The model will automatically use the cached context!
String response = gemini.chat("Summarize the cached document in 3 bullet points.");
```

この機能は `GoogleGenAiChatModel`、`GoogleGenAiStreamingChatModel`、`GoogleGenAiBatchChatModel` で利用できます。

### キャッシュの作成と管理 {#creating-and-managing-caches}

帯域外でキャッシュを作成する代わりに、`GoogleGenAiCaches` を使用して LangChain4j から直接作成および管理できます。これは SDK のキャッシュライフサイクル（create / get / list / update TTL / delete）をラップします。メッセージはチャットモデルと同じ `GoogleGenAiContentMapper` を使用してキャッシュされるため、LangChain4j の `ChatMessage` ドメインに留まります。

```java
GoogleGenAiCaches caches = GoogleGenAiCaches.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .build();

// Cache a large, reusable context (a system instruction plus a long document)
CachedContent cache = caches.createCache(
    "gemini-2.5-flash",
    List.of(
        SystemMessage.from("You are a precise assistant answering questions about the attached document."),
        UserMessage.from(longDocumentText)),
    Duration.ofHours(1));

// Reuse it across many requests via cachedContent
ChatModel gemini = GoogleGenAiChatModel.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .modelName("gemini-2.5-flash")
    .cachedContent(cache.name().orElseThrow())
    .build();

String answer = gemini.chat("Summarize the cached document in 3 bullet points.");

// Manage the cache lifecycle
caches.updateCacheTtl(cache.name().orElseThrow(), Duration.ofHours(2));
caches.listCaches();
caches.deleteCache(cache.name().orElseThrow());
```

> 注意: 明示的なコンテキストキャッシュには有料ティアが必要です。無料ティアでは利用できません。

## Thinking モデル（Gemini 3.0+） {#thinking-models-gemini-30}

Gemini 3.0 モデル（`gemini-3.0-pro` や `gemini-3.0-flash` など）は、高度な推論（thinking）機能をサポートしています。 
モデル設定時に `thinkingLevel` を指定することで有効にできます。サポートされる値は `"MINIMAL"`、`"LOW"`、`"MEDIUM"`、`"HIGH"` です。

```java
ChatModel gemini = GoogleGenAiChatModel.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .modelName("gemini-3.0-pro")
    .thinkingLevel("MEDIUM")
    .build();
```

> [!NOTE]
> 以前は、thinking はトークンベースの `thinkingBudget` を使用して設定されていました。`thinkingBudget` パラメータは現在レガシーと見なされていますが、引き続きサポートされています。`thinkingLevel` と `thinkingBudget` の両方を同時に指定することはできません。

### 思考署名 {#thought-signatures}

Gemini は暗号化された[思考署名](https://ai.google.dev/gemini-api/docs/thought-signatures)を応答に含め、ツール呼び出しを伴う会話の継続などでは後続リクエストで受け取る必要があります。設定は不要です。応答の一部に署名がある場合、すべての部分が順番どおり `AiMessage` の `content_parts` 属性（`AiMessage.attributes()` を参照）に保持され、同じ順序で送り返されます。各署名は元の部分に残ります。属性は Gemini API のフィールド名を使うマップのリストです。テキスト、ツール呼び出しと引数、コード実行結果、生成メディアを含む応答全体を保持するため、保存メッセージが大きくなります。

この仕組みには `AiMessage` を返されたまま、例えば `ChatMemory` に保持してください。`ChatMessageSerializer` でメッセージを直列化するチャットメモリストアは属性を保持します。`content_parts_fingerprint` 属性はテキストと思考のハッシュを保持し、後で変更を検出します。テキスト、思考、ツール呼び出しを変更すると変更後の内容が送信され、一部の署名が失われる場合があります。両モジュールは二つの属性を同じ形式で保存するため、どちらも Gemini Developer API を呼ぶ場合はモジュールを切り替えて会話を続けられます。

### 思考の要約（Thought summaries） {#thought-summaries}

`includeThoughts(true)` を設定すると、モデルが回答とともに
[思考の要約](https://ai.google.dev/gemini-api/docs/generate-content/thinking)を返すようになり、
`returnThinking(true)` を設定すると、それが `AiMessage.thinking()` にマッピングされます：

```java
ChatModel gemini = GoogleGenAiChatModel.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .modelName("gemini-3.1-pro-preview")
    .thinkingLevel("MEDIUM")
    .includeThoughts(true)
    .returnThinking(true)
    .build();

ChatResponse response = gemini.chat(UserMessage.from("What is 6 times 7?"));

String thinking = response.aiMessage().thinking();
String answer = response.aiMessage().text();
```

ストリーミング時、思考の要約は `StreamingChatResponseHandler.onPartialThinking()` を通じて配信され、
回答は引き続き `onPartialResponse()` を通じて届きます。

後続のリクエストで思考の要約をモデルに送り返すには `sendThinking(true)` を設定します。思考署名（上記参照）は `returnThinking` と `sendThinking` に関係なく常に保持され、送り返されます。

> [!NOTE]
> `returnThinking` はデフォルトで無効です。その場合、モデルが返した思考の要約は破棄され、
> `AiMessage.text()` や `content_parts` 属性には現れません。

<a id="token-usage"></a>
## トークン使用量と自動継続（Token Usage & Automatic Continuation） {#token-usage--automatic-continuation}

レスポンスには `GoogleGenAiTokenUsage` が含まれます。これは、標準の入力・出力・合計のトークン数に、Gemini が報告する thinking、キャッシュされたコンテンツ、
ツール結果、マルチホップの継続に関するトークン数を追加したものです：

```java
GoogleGenAiTokenUsage tokenUsage = (GoogleGenAiTokenUsage) response.metadata().tokenUsage();

Integer thoughtsTokenCount = tokenUsage.thoughtsTokenCount();
Integer cachedContentTokenCount = tokenUsage.cachedContentTokenCount();
Integer toolUsePromptTokenCount = tokenUsage.toolUsePromptTokenCount();
Integer initialPromptTokenCount = tokenUsage.initialPromptTokenCount();
```

モデルが報告しない場合、各項目は `null` になります。`cachedContentTokenCount` は `inputTokenCount()` のサブセットですが、
`toolUsePromptTokenCount` と `thoughtsTokenCount` はそれに加えてカウントされます：
Gemini は合計を `inputTokenCount + outputTokenCount + toolUsePromptTokenCount + thoughtsTokenCount` と定義しています。

Gemini は、`CONTINUATION` の終了理由で長いレスポンスを途中で終了することがあります。デフォルトでは、Google Gen AI SDK は
その後、継続トークンを付けて同じリクエストを、モデルが完了するまで再送信し、すべてのパートを 1 つの
レスポンスとして返します。これらのリクエスト（ホップ）はそれぞれ個別に課金されます。この場合、`inputTokenCount()` はすべてのホップの
プロンプトトークンの合計であり、`initialPromptTokenCount()` は最初のホップのみのプロンプトトークン数です。
1 回のリクエストで済んだレスポンスでは、両者は同じです。

自動継続をオフにするには、モデルビルダーで `automaticContinuation(false)` を設定するか、リクエストごとに
`GoogleGenAiChatRequestParameters` 経由で設定します：

```java
ChatModel gemini = GoogleGenAiChatModel.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .modelName("gemini-2.5-flash")
    .automaticContinuation(false)
    .build();
```

## GoogleGenAiEmbeddingModel {#googlegenaiembeddingmodel}

`GoogleGenAiEmbeddingModel` を使用すると、`gemini-embedding-2` などのモデルを使用してテキストセグメントの埋め込みを生成できます。

```java
EmbeddingModel embeddingModel = GoogleGenAiEmbeddingModel.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .modelName("gemini-embedding-2")
    .outputDimensionality(768)
    .taskType(GoogleGenAiEmbeddingModel.TaskTypeEnum.RETRIEVAL_DOCUMENT)
    .build();

Response<Embedding> response = embeddingModel.embed("Hello world!");
```

### バッチ処理とリトライ {#batching--retries}

複数のテキストセグメントを埋め込む場合（`embedAll` 経由）、`GoogleGenAiEmbeddingModel` はバッチ処理と API リクエストのリトライを自動的に管理します。

```java
EmbeddingModel embeddingModel = GoogleGenAiEmbeddingModel.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .modelName("gemini-embedding-2")
    .maxSegmentsPerBatch(100) // Default: 100. Sets maximum segments per batch request.
    .maxRetries(3)             // Default: 3. Automatically retries failed requests.
    .build();
```

#### タイトルベースのグループ化戦略 {#title-based-grouping-strategy}
公式 Google Gen AI Java SDK の `embedContent` API は、バッチリクエストごとに単一の共通 `title` のみをサポートします。この制限をクリーンに処理し、ドキュメントレベルの関連付けを保持するために、`GoogleGenAiEmbeddingModel` は**タイトルによるグループ化**バッチ戦略を実装しています。

1. `taskType` が `RETRIEVAL_DOCUMENT` に設定されている場合、モデルはドキュメントタイトル（`.titleMetadataKey(...)` で定義されたキーを使用してセグメントのメタデータから抽出、デフォルトは `"title"`）でテキストセグメントをグループ化します。
2. 同じタイトルを共有するセグメントはバッチ処理され、単一の API 呼び出しで一緒に送信されます。
3. 異なるタイトル（またはタイトルなし）のセグメントは、個別の最適化されたバッチで処理されます。
4. 結果の埋め込みはシームレスに再組み立てされ、元の順序で返されます。

これにより、ドキュメントメタデータコンテキストや個々のセグメントタイトルを失うことなく、API スループットが最大化されます。


## GoogleGenAiImageModel {#googlegenaiimagemodel}

`GoogleGenAiImageModel` を使用すると、テキストプロンプトから画像を生成できます。アスペクト比、画像サイズ、人物生成ポリシーなどのカスタム設定をサポートしています。

```java
ImageModel imageModel = GoogleGenAiImageModel.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .modelName("gemini-3.1-flash-image-preview")
    .aspectRatio("16:9")
    .build();

Response<Image> response = imageModel.generate("A futuristic city at sunset");
```

## GoogleGenAiTextToSpeechModel {#googlegenaitexttospeechmodel}

`GoogleGenAiTextToSpeechModel` は、`gemini-3.8-flash-tts` や `gemini-3.8-flash-lite-tts` などの Gemini テキスト読み上げモデルを使って、テキストを音声に変換します。

```java
TextToSpeechModel model = GoogleGenAiTextToSpeechModel.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .modelName("gemini-3.8-flash-tts")
    .voice("Kore")
    .build();

TextToSpeechResponse response = model.synthesize("Have a wonderful day!");

Files.write(Path.of("speech.wav"), response.audio().binaryData());
```

- `voice`：読み上げに使用するプリビルトの音声（`Kore` や `Puck` など）。`TextToSpeechRequest` に設定された音声が優先されます。音声が設定されていない場合は、API が選択します。
- `languageCode`：読み上げる言語の BCP-47 コード（`de-DE` など）。設定されていない場合、言語はテキストから検出されます。

音声は WAV として返されます。`gemini-3.1-flash-tts-preview` などのプレビューモデルは生の 16 ビット PCM で応答するため、WAV ヘッダーで包んで、どのモデルでも再生可能なファイルが返されるようにしています。

`gemini-3.8-flash-tts` では、"Say cheerfully:" のような指示を含め、テキスト全体が読み上げられます。

### 複数の話者（Multiple speakers） {#multiple-speakers}

会話を音声化するには、`speaker` で各話者に音声を割り当て、各ターンを新しい行で、話者の名前とコロンから始めます：

```java
TextToSpeechModel model = GoogleGenAiTextToSpeechModel.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .modelName("gemini-3.8-flash-tts")
    .speaker("Joe", "Kore")
    .speaker("Jane", "Puck")
    .build();

TextToSpeechResponse response = model.synthesize("""
    Joe: How is the weather in Paris today?
    Jane: Sunny and warm.
    """);
```

話者名で始まらない行は、直前のターンに属するため、テキストは話者から始める必要があります。最初のターンより前のテキストは `IllegalArgumentException` で拒否されます。会話の話者はちょうど 2 人で、`voice` と組み合わせることはできず、`gemini-3.8` のテキスト読み上げモデルが必要です。プレビューモデルはこれを拒否します。話者にプリビルトの音声以上のものが必要な場合、`multiSpeakerVoiceConfig` は SDK の `MultiSpeakerVoiceConfig` を受け取ります。

代わりに `ChatModel` から音声を取得するには、[音声 / オーディオ生成出力](#speech--audio-generation-output)を参照してください。

## GoogleGenAiDecisionModel {#googlegenaidecisionmodel}

`GoogleGenAiDecisionModel` は、`gemini-decision-1` などの Gemini 意思決定モデルを使い、共有のマルチモーダルまたは会話入力に対してはい/いいえ、選択、スケールの質問を評価し、較正された確率を返します。

```java
DecisionModel decisionModel = GoogleGenAiDecisionModel.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .modelName("gemini-decision-1")
    .build();

DecisionResponse response = decisionModel.decide(DecisionRequest.builder()
    .input("Help! My payouts have been failing for 3 days.")
    .question("urgent", YesNoQuestion.from("Does this need attention today?"))
    .build());

double probability = response.yesNo("urgent").probability();
```

詳細は [Google Gen AI 意思決定モデル](/integrations/decision-models/google-genai) を参照してください。

## Batch API {#batch-api}

Google Gen AI 統合は Batch API のサポートを提供し、バックグラウンドで非同期に操作を実行できます。次のバッチモデルがサポートされています。
- `GoogleGenAiBatchChatModel`
- `GoogleGenAiBatchEmbeddingModel`
- `GoogleGenAiBatchImageModel`

インラインまたは Google Cloud にアップロードされたファイルからバッチジョブを作成できます。 

```java
GoogleGenAiBatchChatModel batchChatModel = GoogleGenAiBatchChatModel.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .modelName("gemini-2.5-flash")
    .build();

BatchResponse<ChatResponse> batchResponse = batchChatModel.submit(
    "My Batch Job",
    List.of(
        ChatRequest.builder().messages(UserMessage.from("What is 2+2?")).build(),
        ChatRequest.builder().messages(UserMessage.from("What is the capital of France?")).build()
    )
);

System.out.println("Batch Job ID: " + batchResponse.batchId());
```

その後、`batchChatModel.retrieve(batchResponse.batchId())` を使用してジョブのステータスと結果を取得できます。

## Grounding メタデータ {#grounding-metadata}

Google Search grounding を有効にするか、Vertex AI Search データストアを使用する場合、Google Gen AI チャットモデルはネイティブの `GroundingMetadata` を `ChatResponse` に直接公開します。基盤となる生の `GenerateContentResponse` を介してレスポンスメタデータから取得できます。

```java
ChatModel gemini = GoogleGenAiChatModel.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .modelName("gemini-2.5-flash")
    .enableGoogleSearch(true)
    .build();

ChatResponse response = gemini.chat(ChatRequest.builder()
    .messages(UserMessage.from("Who won the super bowl in 2024?"))
    .build());

GoogleGenAiChatResponseMetadata metadata = 
    (GoogleGenAiChatResponseMetadata) response.metadata();

if (metadata.rawResponse() != null 
        && metadata.rawResponse().candidates() != null 
        && !metadata.rawResponse().candidates().isEmpty()) {
    var groundingMetadata = metadata.rawResponse().candidates().get(0).groundingMetadata();
    if (groundingMetadata != null && groundingMetadata.webSearchQueries() != null) {
        System.out.println("Search Queries: " + groundingMetadata.webSearchQueries());
    }
}
```

## カスタムラベル {#custom-labels}

Google Gen AI リクエストにカスタムのキー値ラベルを適用できます。これは課金、メトリクス、追跡の目的で有用です。カスタムラベルは次でサポートされています。
- `GoogleGenAiChatModel`
- `GoogleGenAiStreamingChatModel`
- `GoogleGenAiBatchChatModel`
- `GoogleGenAiImageModel`
- `GoogleGenAiBatchImageModel`

```java
ChatModel gemini = GoogleGenAiChatModel.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .modelName("gemini-2.5-flash")
    .labels(Map.of("environment", "production", "team", "backend"))
    .build();
```

`GoogleGenAiChatRequestParameters` 経由で、リクエストごとにラベルを上書きすることもできます：

```java
ChatResponse response = gemini.chat(ChatRequest.builder()
    .messages(UserMessage.from("Hello"))
    .parameters(GoogleGenAiChatRequestParameters.builder()
        .labels(Map.of("environment", "staging", "tenant", "acme"))
        .build())
    .build());
```

## File API {#file-api}

Google Gen AI 統合は、Google のサーバー上でファイルをアップロードおよび管理するための `GoogleGenAiFiles` ユーティリティを提供します。これは、標準のリクエスト制限を超える可能性のある大規模なマルチモーダル入力（長いビデオ、オーディオファイル、または広範な PDF など）を渡すのに特に有用です。

```java
GoogleGenAiFiles fileApi = GoogleGenAiFiles.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .build();

String uploadedFileUri = fileApi.uploadFile(
    Paths.get("path/to/my-video.mp4"), 
    "video/mp4", 
    "My Video Demo"
);

// You can now use this URI in your chat requests
ChatModel gemini = GoogleGenAiChatModel.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .modelName("gemini-2.5-flash")
    .build();

ChatResponse response = gemini.chat(ChatRequest.builder()
    .messages(UserMessage.from(
        VideoContent.from(uploadedFileUri, "video/mp4"),
        TextContent.from("What happens in this video?")
    ))
    .build());
```

## マルチモーダル（オーディオ、ビデオ、PDF） {#multimodality-audio-video-pdf}

この統合は LangChain4j のマルチモーダルコンテンツタイプを完全にサポートしています。基盤となる `GoogleGenAiContentMapper` がそれらを適切な Gemini `Part` オブジェクトに自動的に変換します。

```java
ChatModel gemini = GoogleGenAiChatModel.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .modelName("gemini-2.5-flash")
    .build();

ChatResponse response = gemini.chat(ChatRequest.builder()
    .messages(UserMessage.from(
        AudioContent.from("https://example.com/audio.mp3"),
        PdfFileContent.from("https://example.com/document.pdf"),
        TextContent.from("Summarize the document and the audio recording.")
    ))
    .build());
```

## 音声文字起こし（Audio Transcription） {#audio-transcription}

`gemini-3.5-transcribe` など、音声認識向けに構築されたモデルは、音声をテキストに変換します。
音声を `AudioContent` として送信します。テキストの指示は不要です。文字起こし結果は `AiMessage` のテキストとして返されます。

`audioTranscriptionConfig` を使用して、音声の文字起こし方法を制御します：

```java
ChatModel transcriber = GoogleGenAiChatModel.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .modelName("gemini-3.5-transcribe")
    .audioTranscriptionConfig(AudioTranscriptionConfig.builder()
        .mode(AudioTranscriptionConfigMode.Known.VERBATIM)
        .languageCodes("en-US")
        .customVocabulary("LangChain4j", "Gemini")
        .wordTimestamp(true)
        .diarization(true)
        .build())
    .build();

ChatResponse response = transcriber.chat(ChatRequest.builder()
    .messages(UserMessage.from(AudioContent.from("https://example.com/meeting.mp3")))
    .build());

String transcript = response.aiMessage().text();
```

- `mode`：`VERBATIM`（デフォルト）は、フィラーワード、繰り返し、言い直しを含め、すべての単語を保持します。
  `SMART` はそれらを取り除き、テキストを軽く整形します。単語タイムスタンプと話者分離は `SMART` では使用できません。
- `languageCodes`：音声で話されている言語の BCP-47 コード。省略した場合、言語は自動的に検出されます。
- `customVocabulary`：製品名や人名など、モデルが認識すべき単語やフレーズ。
- `wordTimestamp`：各単語の開始オフセットと終了オフセットを返します。
- `diarization`：誰が何を話したかをラベル付けします（話者分離）。

セグメント単位のタイムスタンプ（`Duration` 型の `startOffset` と `endOffset`）、単語タイムスタンプ、話者ラベルは `AiMessage` のテキストには含まれません。生のレスポンスから読み取ってください：

```java
GoogleGenAiChatResponseMetadata metadata = (GoogleGenAiChatResponseMetadata) response.metadata();

for (Part part : metadata.rawResponse().parts()) {
    part.audioTranscription().ifPresent(transcription -> {
        String speaker = transcription.speakerLabel().orElse("");
        Duration segmentStart = transcription.startOffset().orElse(Duration.ZERO);
        Duration segmentEnd = transcription.endOffset().orElse(Duration.ZERO);
        System.out.printf("Segment [%s] (%s - %s): %s%n",
            speaker, segmentStart, segmentEnd, transcription.text().orElse(""));
        for (WordInfo word : transcription.words().orElse(List.of())) {
            System.out.printf("  [%s] %s - %s %s%n",
                speaker, word.startOffset().orElse(""), word.endOffset().orElse(""), word.word().orElse(""));
        }
    });
}
```

`GoogleGenAiStreamingChatModel` も同じ `audioTranscriptionConfig` を受け付けますが、その生のレスポンスには最後にストリーミングされたチャンクしか含まれないため、
タイムスタンプや話者ラベルが必要な場合は `GoogleGenAiChatModel` を使用してください。

## 音声 / オーディオ生成出力（Speech / Audio Generation Output） {#speech--audio-generation-output}

Gemini TTS モデル（`gemini-3.8-flash-tts`、`gemini-3.8-flash-lite-tts`、`gemini-3.1-flash-tts-preview` など）は、テキストから音声オーディオを合成できます。`speechConfig`（単一話者または複数話者の音声、言語コード、`PronunciationDictionaryConfig` によるカスタム発音辞書を含む）を、`responseModalities(List.of("AUDIO"))` とともに設定します：

```java
ChatModel ttsModel = GoogleGenAiChatModel.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .modelName("gemini-3.8-flash-tts")
    .responseModalities(List.of("AUDIO"))
    .speechConfig(SpeechConfig.builder()
        .languageCode("en-US")
        .voiceConfig(VoiceConfig.builder()
            .prebuiltVoiceConfig(PrebuiltVoiceConfig.builder().voiceName("Kore").build())
            .build())
        .build())
    .build();

ChatResponse response = ttsModel.chat(UserMessage.from("Welcome to LangChain4j!"));

List<Audio> audioParts = response.aiMessage().audios();
```

各 `Audio` は、モデルが返した 1 つのオーディオパートをそのまま保持し、その `mimeType()` と `base64Data()` を持ちます。
`gemini-3.8` の TTS モデルは WAV（`audio/wav`）を返します。プレビューの TTS モデルは、再生可能なファイルではなく生の PCM オーディオ
（たとえば `audio/L16;codec=pcm;rate=24000`）を返すため、保存または再生する前に WAV ヘッダーを追加するか、
ヘッダーを追加してくれる [`GoogleGenAiTextToSpeechModel`](#googlegenaitexttospeechmodel) を使用してください。

`GoogleGenAiStreamingChatModel` は、オーディオを複数のチャンクで受信します。最終的な `AiMessage` は、到着した順序ですべてのパートを保持するため、
すべてのパートのバイトを連結して完全なオーディオを取得します。

## 画像生成出力（Image Generation Output） {#image-generation-output}

`gemini-2.5-flash-image` などの一部の Gemini モデルは、チャットレスポンスのテキストとともに生成された画像を返します。
これらは `inlineData` パートとして届き、`GoogleGenAiChatModel` はそれらを `AiMessage` の属性の
`GENERATED_IMAGES_KEY` の下にマッピングします。これは `AiMessage.images()` が読み取る場所です：

```java
ChatModel model = GoogleGenAiChatModel.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .modelName("gemini-2.5-flash-image")
    .build();

ChatResponse response = model.chat(UserMessage.from("A watercolor sketch of a lighthouse at dusk"));

for (Image image : response.aiMessage().images()) {
    System.out.println("Generated image: " + image.mimeType());

    // Save it, display it, or hand it to another model
    Files.write(Paths.get("generated_image.png"), Base64.getDecoder().decode(image.base64Data()));
}
```

`image/*` の blob のみが生成画像になります。`audio/*` の blob は `AiMessage.audios()` で返され（上記参照）、
それ以外のタイプのインラインデータは無視されます。

ストリーミングレスポンスも同様に動作します。`GoogleGenAiStreamingChatModel` は回答を 1 チャンクずつ受信し、
各チャンクがその画像を最終メッセージに追加するため、単独のチャンクで届いた画像も失われません。

`langchain4j-google-ai-gemini` も生成された画像を同じキーの下に保存するため、同じ読み取りコードがどちらの
モジュールでも動作します。

## トークン数推定器 {#token-count-estimator}

公式 SDK のカウントエンドポイントを使用する `GoogleGenAiTokenCountEstimator` を使用して、プロンプトとメッセージ内のトークン数を正確に推定できます。

```java
TokenCountEstimator estimator = GoogleGenAiTokenCountEstimator.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .modelName("gemini-2.5-flash")
    .build();

int tokenCount = estimator.estimateTokenCount("How many tokens is this sentence?");
System.out.println("Tokens: " + tokenCount);
```

## モデルカタログ {#model-catalog}

`GoogleGenAiModelCatalog` を使用して、利用可能な Gemini モデルのリストをプログラムでクエリできます。これは、モデルの機能、コンテキストウィンドウ、サポートされているメソッドを動的に発見するのに役立ちます。

```java
GoogleGenAiModelCatalog catalog = GoogleGenAiModelCatalog.builder()
    .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
    .build();

List<Model> availableModels = catalog.listModels();
availableModels.forEach(model -> {
    System.out.println("Model Name: " + model.name());
    System.out.println("Supported Generation Methods: " + model.supportedGenerationMethods());
});
```
