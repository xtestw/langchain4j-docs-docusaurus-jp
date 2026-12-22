---
sidebar_position: 7
description: "Gemini API で Java から Google Gemini を使う：チャットとストリーミング、ツール、構造化出力、thinking、マルチモーダル入力、ファイル、キャッシュとバッチ。"
---

# Google AI Gemini {#google-ai-gemini}

https://ai.google.dev/gemini-api/docs

## 目次 {#table-of-contents}

- [Maven依存関係](#maven-dependency)
- [APIキー](#api-key)
- [利用可能なモデル](#models-available)
- [GoogleAiGeminiChatModel](#googleaigeminichatmodel)
    - [設定](#configuring)
    - [デフォルトリクエストパラメータ](#default-request-parameters)
- [GoogleAiGeminiStreamingChatModel](#googleaigeministreamingchatmodel)
- [セーフティ設定とセーフティ評価](#safety-settings-and-safety-ratings)
- [ツール](#tools)
- [構造化出力](#structured-outputs)
- [Pythonコード実行](#python-code-execution)
- [マルチモーダル](#multimodality)
- [Thinking](#thinking)
    - [Gemini 3 Pro](#gemini-3-pro)
- [Gemini Files API](#gemini-files-api)
    - [ファイルのアップロード](#uploading-files)
    - [ファイルの管理](#managing-files)
    - [ファイルの状態](#file-states)
- [コンテキストキャッシュ（Context Caching）](#context-caching)
- [バッチ処理](#batch-processing)
    - [GoogleAiBatchChatModel](#googleaibatchchatmodel)
    - [バッチジョブの作成](#creating-batch-jobs)
    - [バッチレスポンスの処理](#handling-batch-responses)
    - [結果のポーリング](#polling-for-results)
    - [バッチジョブの管理](#managing-batch-jobs)
    - [ファイルベースのバッチ処理](#file-based-batch-processing)

## Maven依存関係 {#maven-dependency}

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-google-ai-gemini</artifactId>
    <version>1.25.0</version>
</dependency>
```

## APIキー {#api-key}

無料のAPIキーはこちらで取得できます：https://ai.google.dev/gemini-api/docs/api-key 。

## 利用可能なモデル {#models-available}

ドキュメントで[利用可能なモデル](https://ai.google.dev/gemini-api/docs/models/gemini)の一覧を確認してください。

* `gemini-3-pro-preview`
* `gemini-2.5-pro`
* `gemini-2.5-flash`
* `gemini-2.5-flash-lite`
* `gemini-2.0-flash`
* `gemini-2.0-flash-lite`

## GoogleAiGeminiChatModel {#googleaigeminichatmodel}

通常の`chat(...)`メソッドが利用できます：

```java
ChatModel gemini = GoogleAiGeminiChatModel.builder()
    .apiKey(System.getenv("GEMINI_AI_KEY"))
    .modelName("gemini-2.5-flash")
    ...
    .build();

String response = gemini.chat("Hello Gemini!");
```

また、`ChatResponse chat(ChatRequest req)`メソッドもあります：

```java
ChatModel gemini = GoogleAiGeminiChatModel.builder()
    .apiKey(System.getenv("GEMINI_AI_KEY"))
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
ChatModel gemini = GoogleAiGeminiChatModel.builder()
    .httpClientBuilder(...)
    .defaultRequestParameters(...)
    .apiKey(System.getenv("GEMINI_AI_KEY"))
    .baseUrl(...)
    .modelName("gemini-2.5-flash")
    .maxRetries(...)
    .temperature(1.0)
    .topP(0.95)
    .topK(64)
    .seed(42)
    .frequencyPenalty(...)
    .presencePenalty(...)
    .maxOutputTokens(8192)
    .timeout(Duration.ofSeconds(60))
    .responseFormat(ResponseFormat.JSON) // or .responseFormat(ResponseFormat.builder()...build()) 
    .stopSequences(List.of(...))
    .toolConfig(GeminiFunctionCallingConfig.builder()...build()) // or below
    .toolConfig(GeminiMode.ANY, List.of("fnOne", "fnTwo"))
    .allowCodeExecution(true)
    .includeCodeExecution(true)
    .logRequestsAndResponses(true)
    .safetySettings(List<GeminiSafetySetting> or Map<GeminiHarmCategory, GeminiHarmBlockThreshold>)
    .thinkingConfig(...)
    .returnThinking(true)
    .sendThinking(true)
    .responseLogprobs(...)
    .logprobs(...)
    .enableEnhancedCivicAnswers(...)
    .mediaResolution(GeminiMediaResolutionLevel.MEDIA_RESOLUTION_HIGH)
    .mediaResolutionPerPartEnabled(true)
    .listeners(...)
    .supportedCapabilities(...)
    .build();
```

### デフォルトリクエストパラメータ {#default-request-parameters}

上記の個別ビルダーメソッドの代わりに（またはそれに加えて）、
`ChatRequestParameters`オブジェクトを`defaultRequestParameters(...)`経由で指定できます。これらのパラメータは、
個々の`ChatRequest`のパラメータで上書きされない限り、モデルが発行するすべてのリクエストに適用されます。

共通の`ChatRequestParameters`、またはGemini固有の`GoogleAiGeminiChatRequestParameters`を渡せます。
後者はさらに`aspectRatio`や`imageSize`などのGemini専用オプションを公開します：

```java
GoogleAiGeminiChatRequestParameters parameters = GoogleAiGeminiChatRequestParameters.builder()
    .modelName("gemini-2.5-flash")
    .temperature(1.0)
    .maxOutputTokens(8192)
    .aspectRatio("16:9") // Gemini-specific
    .imageSize("2K")     // Gemini-specific
    .build();

ChatModel gemini = GoogleAiGeminiChatModel.builder()
    .apiKey(System.getenv("GEMINI_AI_KEY"))
    .defaultRequestParameters(parameters)
    .build();
```

同じパラメータが`defaultRequestParameters(...)`と個別のビルダーメソッド
（例：`modelName(String)`）の両方で設定されている場合、個別のビルダーメソッドで設定された値が優先されます：

```java
ChatModel gemini = GoogleAiGeminiChatModel.builder()
    .apiKey(System.getenv("GEMINI_AI_KEY"))
    .defaultRequestParameters(GoogleAiGeminiChatRequestParameters.builder()
        .modelName("gemini-2.5-flash")
        .temperature(1.0)
        .build())
    .temperature(0.0) // overrides temperature from defaultRequestParameters
    .build();
// effective parameters: modelName=gemini-2.5-flash, temperature=0.0
```

## GoogleAiGeminiStreamingChatModel {#googleaigeministreamingchatmodel}
`GoogleAiGeminiStreamingChatModel`は、レスポンスのテキストをトークン単位でストリーミングできます。
レスポンスは`StreamingChatResponseHandler`で処理する必要があります。
```java
StreamingChatModel gemini = GoogleAiGeminiStreamingChatModel.builder()
        .apiKey(System.getenv("GEMINI_AI_KEY"))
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

## セーフティ設定とセーフティ評価（Safety Settings and Safety Ratings） {#safety-settings-and-safety-ratings}

Geminiは、送信したプロンプトと生成したコンテンツの両方を、
`HARM_CATEGORY_HARASSMENT`や`HARM_CATEGORY_DANGEROUS_CONTENT`などの有害カテゴリのセットに照らしてチェックします。

これらのチェックの厳しさは、モデルビルダーの`safetySettings(...)`で制御できます：

```java
ChatModel model = GoogleAiGeminiChatModel.builder()
    .apiKey(System.getenv("GEMINI_AI_KEY"))
    .modelName("gemini-2.5-flash")
    .safetySettings(Map.of(
        GeminiHarmCategory.HARM_CATEGORY_HARASSMENT, GeminiHarmBlockThreshold.BLOCK_ONLY_HIGH,
        GeminiHarmCategory.HARM_CATEGORY_DANGEROUS_CONTENT, GeminiHarmBlockThreshold.BLOCK_LOW_AND_ABOVE))
    .build();
```

Geminiは、これらのチェックの結果をレスポンスで報告します。結果を読み取るには、`ChatResponse.metadata()`を
`GoogleAiGeminiChatResponseMetadata`にキャストします：

```java
ChatResponse chatResponse = model.chat(ChatRequest.builder()
    .messages(UserMessage.from("Hello!"))
    .build());

var metadata = (GoogleAiGeminiChatResponseMetadata) chatResponse.metadata();

// how the generated content was rated
for (GeminiSafetyRating rating : metadata.safetyRatings()) {
    System.out.println(rating.category() + " -> " + rating.probability());
}
```

次の3種類の情報を取得できます：

| メソッド                | 意味                                                                                 |
|-------------------------|------------------------------------------------------------------------------------|
| `safetyRatings()`       | **生成されたコンテンツ**の評価。有害カテゴリごとに1エントリ。なければ空。 |
| `promptSafetyRatings()` | **プロンプト**の評価。なければ空。                                        |
| `blockReason()`         | Geminiがプロンプトを完全に拒否した理由。拒否されなかった場合は`null`。    |

Geminiがプロンプトを拒否した場合、コンテンツはまったく返されません。その場合、`blockReason()`が設定され（例：
`"SAFETY"`、`"PROHIBITED_CONTENT"`、`"BLOCKLIST"`）、`AiMessage`にはテキストが含まれず、`finishReason()`は
`CONTENT_FILTER`になります：

```java
var metadata = (GoogleAiGeminiChatResponseMetadata) chatResponse.metadata();

if (metadata.blockReason() != null) {
    System.out.println("Prompt was rejected: " + metadata.blockReason());
    metadata.promptSafetyRatings().forEach(rating ->
            System.out.println("  " + rating.category() + ": " + rating.probability()));
}
```

`GeminiSafetyRating.category()`と`probability()`は、APIの生の値を保持する単なる`String`であるため、Googleが後から導入する有害
カテゴリも、アプリケーションを壊すことなくそのまま渡されます。

同じデータは、`GoogleAiGeminiStreamingChatModel`（`onCompleteResponse`に渡される
`ChatResponse`上）や`GoogleAiGeminiBatchChatModel`からも取得できます。

## ツール {#tools}

ツール（いわゆる関数呼び出し）がサポートされており、並列呼び出しも含みます。
`chat(ChatRequest)`メソッドを使用して、1つ以上の`ToolSpecification`を設定した`ChatRequest`を渡し、Geminiに関数の呼び出しをリクエストできることを知らせることができます。
または、LangChain4jの`AiServices`を使用して定義することもできます。

`AiServices`を使用した天気ツールの例は次のとおりです：

```java
record WeatherForecast(
    String location,
    String forecast,
    int temperature) {}

class WeatherForecastService {
    @Tool("Get the weather forecast for a location")
    WeatherForecast getForecast(
        @P("Location to get the forecast for") String location) {
        if (location.equals("Paris")) {
            return new WeatherForecast("Paris", "sunny", 20);
        } else if (location.equals("London")) {
            return new WeatherForecast("London", "rainy", 15);
        } else if (location.equals("Tokyo")) {
            return new WeatherForecast("Tokyo", "warm", 32);
        } else {
            return new WeatherForecast("Unknown", "unknown", 0);
        }
    }
}

interface WeatherAssistant {
    String chat(String userMessage);
}

WeatherForecastService weatherForecastService =
    new WeatherForecastService();

ChatModel gemini = GoogleAiGeminiChatModel.builder()
    .apiKey(System.getenv("GEMINI_AI_KEY"))
    .modelName("gemini-2.5-flash")
    .temperature(0.0)
    .build();

WeatherAssistant weatherAssistant =
    AiServices.builder(WeatherAssistant.class)
        .chatModel(gemini)
        .tools(weatherForecastService)
        .build();

String tokyoWeather = weatherAssistant.chat(
        "What is the weather forecast for Tokyo?");

System.out.println("Gemini> " + tokyoWeather);
// Gemini> The weather forecast for Tokyo is warm
//         with a temperature of 32 degrees.
```

### `$ref`、`$defs`、または生のJSON Schemaを使用するツールパラメータ {#tool-parameters-using-ref-defs-or-raw-json-schema}

ツールパラメータは通常、Geminiの`parameters`フィールドで記述されますが、このフィールドが理解できるのは固定のスキーマキーワードのセットだけです。
標準のJSON Schemaはそれ以上のことができます。`$ref`と`$defs`でドキュメントの一部から別の部分を参照でき、
`minimum`や`maximum`のように、`parameters`では表現できないキーワードもあります。

ツールパラメータにそのような内容が含まれている場合、LangChain4jは代わりに`parametersJsonSchema`経由でそれらを送信します。
これはプレーンなJSON Schemaを受け付けるGeminiのフィールドで、スキーマはそのままAPIに届きます。
設定も切り替えも不要です：

```java
JsonObjectSchema priceRange = JsonObjectSchema.builder()
        .addNumberProperty("min")
        .addNumberProperty("max")
        .build();

ToolSpecification searchProducts = ToolSpecification.builder()
        .name("search_products")
        .description("Search the catalog")
        .parameters(JsonObjectSchema.builder()
                .definitions(Map.of("PriceRange", priceRange))
                .addStringProperty("query")
                // a reference to the definition above, resolved by Gemini
                .addProperty("retail_price", JsonReferenceSchema.builder()
                        .reference("PriceRange")
                        .build())
                // a fragment of JSON Schema, sent exactly as written
                .addProperty("max_results", JsonRawSchema.from(
                        "{\"type\":\"integer\",\"minimum\":1,\"maximum\":50}"))
                .required("query")
                .build())
        .build();
```

これは手書きのスキーマに限られません。LangChain4jが自動で構築するツールにも適用されます。パラメータの型が自身を参照する`@Tool`
メソッドや、スキーマで`$ref`を使用するMCPツールなどです。

レスポンススキーマも同様に扱われます。[生のレスポンススキーマ](#raw-response-schema)を参照してください。

:::note
Geminiは`$schema`キーワードを拒否します。スキーマジェネレーターが出力するドキュメントは通常、
`"$schema": "https://json-schema.org/draft/2020-12/schema"`で始まるため、ドキュメントを
`JsonRawSchema`に渡す前にその行を削除してください。そうしないと、リクエストは`400`で失敗します。
:::

## 構造化出力 {#structured-outputs}

構造化出力の詳細は[こちら](/tutorials/structured-outputs)を参照してください。

### 自由形式テキストからの型安全なデータ抽出 {#type-safe-data-extraction-from-free-form-text}
大規模言語モデルは、非構造化テキストから構造化情報を抽出することに優れています。
次の例では、`AiServices`を使用して、天気予報のテキストから型安全な`WeatherForecast`オブジェクトを取得します：
```java
// A type-safe / strongly-typed object 
// representing the weather forecast

record WeatherForecast(
    @Description("minimum temperature")
    Integer minTemperature,
    @Description("maximum temperature")
    Integer maxTemperature,
    @Description("chances of rain")
    boolean rain
) { }

// An interface contract, to interact with Gemini

interface WeatherForecastAssistant {
    WeatherForecast extract(String forecast);
}

// Let's extract the data:

ChatModel gemini = GoogleAiGeminiChatModel.builder()
    .apiKey(System.getenv("GEMINI_AI_KEY"))
    .modelName("gemini-2.5-flash")
    .supportedCapabilities(RESPONSE_FORMAT_JSON_SCHEMA) // this is required to enable structured outputs feature
    .build();

WeatherForecastAssistant forecastAssistant =
    AiServices.builder(WeatherForecastAssistant.class)
        .chatModel(gemini)
        .build();

WeatherForecast forecast = forecastAssistant.extract("""
    Morning: The day dawns bright and clear in Osaka, with crisp
    autumn air and sunny skies. Expect temperatures to hover
    around 18°C (64°F) as you head out for your morning stroll
    through Namba.
    Afternoon: The sun continues to shine as the city buzzes with
    activity. Temperatures climb to a comfortable 22°C (72°F).
    Enjoy a leisurely lunch at one of Osaka's many outdoor cafes,
    or take a boat ride on the Okawa River to soak in the beautiful
    scenery.
    Evening: As the day fades, expect clear skies and a slight chill
    in the air. Temperatures drop to 15°C (59°F). A cozy dinner at a
    traditional Izakaya will be the perfect way to end your day in
    Osaka.
    Overall: A beautiful autumn day in Osaka awaits, perfect for
    exploring the city's vibrant streets, enjoying the local cuisine,
    and soaking in the sights.
    Don't forget: Pack a light jacket for the evening and wear
    comfortable shoes for all the walking you'll be doing.
    """);
```

### レスポンス形式 / レスポンススキーマ {#response-format--response-schema}
`ResponseFormat`は、`GoogleAiGeminiChatModel`の作成時または呼び出し時に指定できます。

特にJson形式の場合、対応するJavaオブジェクトを作成してプログラムでスキーマを定義するか、生のjsonスキーマを提供するかを選択できます。 
<a id="response-json-schema"></a>
#### レスポンススキーマ {#response-schema}
`GoogleAiGeminiChatModel`作成時にレシピのJSONスキーマを定義する例を見てみましょう。
この例では、`JsonObjectSchema`クラスを使用してjsonスキーマを宣言します。
```java
ResponseFormat responseFormat = ResponseFormat.builder()
        .type(ResponseFormatType.JSON)
        .jsonSchema(JsonSchema.builder() // see [1] below
                .rootElement(JsonObjectSchema.builder()
                        .addStringProperty("title")
                        .addIntegerProperty("preparationTimeMinutes")
                        .addProperty("ingredients", JsonArraySchema.builder()
                                .items(new JsonStringSchema())
                                .build())
                        .addProperty("steps", JsonArraySchema.builder()
                                .items(new JsonStringSchema())
                                .build())
                        .build())
                .build())
        .build();

ChatModel gemini = GoogleAiGeminiChatModel.builder()
        .apiKey(System.getenv("GEMINI_AI_KEY"))
        .modelName("gemini-2.5-flash")
        .responseFormat(responseFormat)
        .build();

String recipeResponse = gemini.chat("Suggest a dessert recipe with strawberries");

System.out.println(recipeResponse);
```
注：
- [1] - `JsonSchema`は、`JsonSchemas.jsonSchemaFrom()`ヘルパーメソッドを使用してクラスから自動生成できます。
```java
JsonSchema jsonSchema = JsonSchemas.jsonSchemaFrom(TripItinerary.class).get();
```

`GoogleAiGeminiChatModel`呼び出し時にレシピのJSONスキーマを定義する例を見てみましょう：
```java
ChatModel gemini = GoogleAiGeminiChatModel.builder()
        .apiKey(System.getenv("GEMINI_AI_KEY"))
        .modelName("gemini-2.5-flash")
        .build();

ResponseFormat responseFormat = ...;

ChatRequest chatRequest = ChatRequest.builder()
        .messages(UserMessage.from("Suggest a dessert recipe with strawberries"))
        .responseFormat(responseFormat)
        .build();

ChatResponse chatResponse = gemini.chat(chatRequest);

System.out.println(chatResponse.aiMessage().text());
```

#### 生のレスポンススキーマ {#raw-response-schema}
別の例では、Gemini APIの`responseJsonSchema`を使用して、`JsonRawSchema`クラスで生のJSONスキーマを提供する方法を示します。  
Gemini APIの[サポートされている型](https://ai.google.dev/gemini-api/docs/structured-output?example=recipe#json_schema_support)のみを使用するよう注意してください。
レスポンススキーマ内のどこかに`JsonRawSchema`または`JsonReferenceSchema`が含まれている場合も、同じフィールドが使用されるため、`$ref`と`$defs`はここでも機能します。
```
String rawSchema = """
{
  "type": "object",
  "properties": {
    "name": {
      "type": "string"
    },
    "birthDate": {
      "type": "string",
      "format": "date"
    },
    "preferredContactTime": {
      "type": "string",
      "format": "time"
      },
    "height": {
      "type": "number",
      "minimum": 1.83,
      "maximum": 1.88
    },
    "role": {
      "type": "string",
      "enum": ["developer", "maintainer", "researcher"]
    },
    "isAvailable": { "type": "boolean" },
    "tags": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "minItems": 1,
      "maxItems": 5
    },
    "address": {
      "type": "object",
      "properties": {
        "city": { "type": "string" },
        "streetName": { "type": "string" },
        "streetNumber": { "type": "string" }
      },
      "required": ["city", "streetName", "streetNumber"],
      "additionalProperties": true
    }
  },
  "required": ["name", "birthDate", "height", "role", "tags", "address"]
}
""";

JsonRawSchema jsonRawSchema = JsonRawSchema.builder().schema(rawSchema).build();
JsonSchema jsonSchema = JsonSchema.builder().rootElement(jsonRawSchema).build();
        
ResponseFormat responseFormat = ResponseFormat.builder()
        .type(ResponseFormatType.JSON)
        .jsonSchema(jsonSchema)
        .build();

GoogleAiGeminiChatModel gemini = GoogleAiGeminiChatModel.builder()
        .apiKey(GOOGLE_AI_GEMINI_API_KEY)
        .modelName("gemini-2.5-flash-lite")
        .logRequests(true)
        .logResponses(true)
        .responseFormat(responseFormat)
        .build();
        
UserMessage userMessage = UserMessage.from(
        """
           Tell me about a detective named Sherlock Holmes,
           who was born on November 28 1852 and sees the world over six feet from the ground.
           He is a trouble-seeker, an active volunteer and lives in London at 221B Baker Street.
           He plays the violin and he likes to conduct various physics and chemistry experiments.
           He accepts clients or prefers to be contacted at 09:00am.
           """);

ChatResponse response = gemini.chat(ChatRequest.builder()
        .messages(userMessage)
        .build());
```
### JSONモード {#json-mode}

GeminiにJSONで返信するよう強制できます：

```java
ChatModel gemini = GoogleAiGeminiChatModel.builder()
    .apiKey(System.getenv("GEMINI_AI_KEY"))
    .modelName("gemini-2.5-flash")
    .responseFormat(ResponseFormat.JSON)
    .build();

String roll = gemini.chat("Roll a 6-sided dice");

System.out.println(roll);
// {"roll": "3"}
```

システムプロンプトで、JSON出力がどのようにあるべきかをさらに記述できます。
Geminiは通常、提案されたスキーマに従いますが、保証はされません。
JSONスキーマの確実な適用が必要な場合は、前のセクションで説明したようにレスポンス形式を定義する必要があります。


## Pythonコード実行 {#python-code-execution}

関数呼び出しに加えて、Google AI Geminiではサンドボックス環境でPythonコードを作成して実行できます。
これは、より高度な計算やロジックが必要な状況で特に興味深い機能です。

```java
ChatModel gemini = GoogleAiGeminiChatModel.builder()
    .apiKey(System.getenv("GEMINI_AI_KEY"))
    .modelName("gemini-2.5-flash")
    .allowCodeExecution(true)
    .includeCodeExecutionOutput(true)
    .build();
```

ビルダーメソッドは2つあります：
* `allowCodeExecution(true)`：GeminiにPythonコーディングができることを知らせる
* `includeCodeExecutionOutput(true)`：実際に作成したPythonスクリプトとその実行出力を確認したい場合

```java
ChatResponse mathQuizz = gemini.chat(
    SystemMessage.from("""
        You are an expert mathematician.
        When asked a math problem or logic problem,
        you can solve it by creating a Python program,
        and execute it to return the result.
        """),
    UserMessage.from("""
        Implement the Fibonacci and Ackermann functions.
        What is the result of `fibonacci(22)` - ackermann(3, 4)?
        """)
);
```

GeminiはPythonスクリプトを作成し、サーバー上で実行して結果を返します。
コードと実行出力の確認を求めたため、回答は次のようになります：

~~~
Code executed:
```python
def fibonacci(n):
    if n <= 1:
        return n
    else:
        return fibonacci(n-1) + fibonacci(n-2)

def ackermann(m, n):
    if m == 0:
        return n + 1
    elif n == 0:
        return ackermann(m - 1, 1)
    else:
        return ackermann(m - 1, ackermann(m, n - 1))

print(fibonacci(22) - ackermann(3, 4))
```
Output:
```
17586
```
The result of `fibonacci(22) - ackermann(3, 4)` is **17586**.

I implemented the Fibonacci and Ackermann functions in Python.
Then I called `fibonacci(22) - ackermann(3, 4)` and printed the result.
~~~

コード/出力を要求しなかった場合、次のテキストのみを受け取ります：

```
The result of `fibonacci(22) - ackermann(3, 4)` is **17586**.

I implemented the Fibonacci and Ackermann functions in Python.
Then I called `fibonacci(22) - ackermann(3, 4)` and printed the result.
```

## マルチモーダル {#multimodality}

Geminiはマルチモーダルモデルであり、テキスト以外の異なる_モダリティ_を受け取り、生成できます。

### 入力モダリティ {#input-modalities}

入力として、Geminiは次を受け付けます：
* 画像（`ImageContent`）
* 動画（`VideoContent`）
* 音声ファイル（`AudioContent`）
* PDFファイル（`PdfFileContent`）

次の例は、テキストプロンプトと画像を組み合わせる方法を示します：

```java
// PNG of the cute colorful parrot mascot of the LangChain4j project
String base64Img = b64encoder.encodeToString(readBytes(
  "https://avatars.githubusercontent.com/u/132277850?v=4"));

ChatModel gemini = GoogleAiGeminiChatModel.builder()
    .apiKey(System.getenv("GEMINI_AI_KEY"))
    .modelName("gemini-2.5-flash")
    .build();

ChatResponse response = gemini.chat(
    UserMessage.from(
        ImageContent.from(base64Img, "image/png"),
        TextContent.from("""
            Do you think this logo fits well
            with the project description?
            """)
    )
);
```

### 画像生成出力 {#image-generation-output}

一部のGeminiモデル（例：`gemini-2.5-flash-image`）は、レスポンスの一部として画像を生成できます。画像が生成されると、`AiMessage`の属性に保存され、`GeneratedImageHelper`ユーティリティクラスを使用してアクセスできます。

```java
ChatModel gemini = GoogleAiGeminiChatModel.builder()
    .apiKey("Your API Key")
    .modelName("gemini-2.5-flash-image")
    .build();

ChatResponse response = gemini.chat(UserMessage.from("A high-resolution, studio-lit product photograph of a minimalist ceramic coffee mug in matte black"));

// Extract generated images from the response
AiMessage aiMessage = response.aiMessage();
List<Image> generatedImages = GeneratedImageHelper.getGeneratedImages(aiMessage);

if (GeneratedImageHelper.hasGeneratedImages(aiMessage)) {
    System.out.println("Generated " + generatedImages.size() + " image(s)");
    System.out.println("Text response: " + aiMessage.text());

    for (Image image : generatedImages) {
        String base64Data = image.base64Data();
        String mimeType = image.mimeType();
        
        // You can now save the image, display it, or process it further
        // For example, save to file:
        byte[] imageBytes = Base64.getDecoder().decode(base64Data);
        Files.write(Paths.get("generated_image.png"), imageBytes);
    }
} else {
    System.out.println("Text response: " + aiMessage.text());
}
```

### メディア解像度 {#media-resolution}

モデルに送信するメディア（画像、動画、PDF）の解像度を制御できます。グローバルまたはパートごと（画像ごと）に設定できます。

#### グローバルメディア解像度 {#global-media-resolution}

リクエスト内のすべてのメディアパートのメディア解像度を設定するには、`.mediaResolution()`ビルダーメソッドを使用します：

```java
ChatModel gemini = GoogleAiGeminiChatModel.builder()
    .apiKey(System.getenv("GEMINI_AI_KEY"))
    .modelName("gemini-2.5-flash")
    .mediaResolution(GeminiMediaResolutionLevel.MEDIA_RESOLUTION_LOW) // or MEDIUM, HIGH, ULTRA_HIGH, UNSPECIFIED
    .build();
```

#### パートごとのメディア解像度（Gemini 3） {#per-part-media-resolution-gemini-3}

Gemini 3では、`ImageContent`の`DetailLevel`を使用して、個々の画像の解像度を指定できます。
まずビルダーでこの機能を有効にし、次に`ImageContent`で詳細レベルを設定します：

```java
ChatModel gemini = GoogleAiGeminiChatModel.builder()
    .apiKey(System.getenv("GEMINI_AI_KEY"))
    .modelName("gemini-3-pro-preview")
    .mediaResolutionPerPartEnabled(true)
    .build();

ChatResponse response = gemini.chat(
    UserMessage.from(
        ImageContent.from(url1, ImageContent.DetailLevel.LOW),
        ImageContent.from(url2, ImageContent.DetailLevel.HIGH),
        TextContent.from("Compare these two images")
    )
);
```

サポートされている`DetailLevel`の値とGeminiの解像度レベルへのマッピング：
- `LOW` -> `MEDIA_RESOLUTION_LOW`
- `MEDIUM` -> `MEDIA_RESOLUTION_MEDIUM`
- `HIGH` -> `MEDIA_RESOLUTION_HIGH`
- `ULTRA_HIGH` -> `MEDIA_RESOLUTION_ULTRA_HIGH`（最高のトークン数。コンピュータ使用などの特定のユースケースで必要）
- `AUTO` -> `MEDIA_RESOLUTION_UNSPECIFIED`

## Thinking {#thinking}

`GoogleAiGeminiChatModel`と`GoogleAiGeminiStreamingChatModel`の両方が
[thinking](https://ai.google.dev/gemini-api/docs/thinking)をサポートします。

次のパラメータも思考の動作を制御します。
- `GeminiThinkingConfig.includeThoughts` と `thinkingBudget`：思考を有効にします。詳しくは[こちら](https://ai.google.dev/gemini-api/docs/thinking)を参照してください。
- `returnThinking`：`AiMessage.thinking()` に思考テキストを返すか、ストリーミングモデルの `StreamingChatResponseHandler.onPartialThinking()` と `TokenStream.onPartialThinking()` を呼ぶかを制御します。デフォルトでは未設定です。
- `sendThinking`：以前の思考テキストを後続リクエストでモデルに返すかを制御します。デフォルトは無効です。

どちらの設定も[思考署名](https://ai.google.dev/gemini-api/docs/thought-signatures)の受け渡しには不要です。 Gemini は暗号化された[思考署名](https://ai.google.dev/gemini-api/docs/thought-signatures)を応答に含め、ツール呼び出しを伴う会話の継続などでは後続リクエストで受け取る必要があります。設定は不要です。応答の一部に署名がある場合、すべての部分が順番どおり `AiMessage` の `content_parts` 属性（`AiMessage.attributes()` を参照）に保持され、同じ順序で送り返されます。各署名は元の部分に残ります。属性は Gemini API のフィールド名を使うマップのリストです。テキスト、ツール呼び出しと引数、コード実行結果、生成メディアを含む応答全体を保持するため、保存メッセージが大きくなります。

この仕組みには `AiMessage` を返されたまま、例えば `ChatMemory` に保持してください。`ChatMessageSerializer` でメッセージを直列化するチャットメモリストアは属性を保持します。`content_parts_fingerprint` 属性はテキストと思考のハッシュを保持し、後で変更を検出します。テキスト、思考、ツール呼び出しを変更すると変更後の内容が送信され、一部の署名が失われる場合があります。両モジュールは二つの属性を同じ形式で保存するため、どちらも Gemini Developer API を呼ぶ場合はモジュールを切り替えて会話を続けられます。 旧版の LangChain4j が作成したメッセージには `content_parts` 属性がありません。その場合は従来どおり `sendThinking` が `true` のときだけ署名を返します。

:::note
`returnThinking` が未設定（`null`）で `thinkingConfig` が設定されている場合、思考テキストは `AiMessage.text()` の応答の先頭に付き、`StreamingChatResponseHandler.onPartialThinking()` の代わりに `StreamingChatResponseHandler.onPartialResponse()` が呼ばれます。思考テキストは回答の一部となり、`sendThinking` が `false` でも後続リクエストに含まれます。`AiMessage.text()` から分離するには `returnThinking` を `true` または `false` に設定します。
:::

thinkingを設定する例は次のとおりです：
```java
GeminiThinkingConfig thinkingConfig = GeminiThinkingConfig.builder()
        .includeThoughts(true)
        .thinkingBudget(250)
        .build();

ChatModel model = GoogleAiGeminiChatModel.builder()
        .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
        .modelName("gemini-2.5-flash")
        .thinkingConfig(thinkingConfig)
        .returnThinking(true)
        .sendThinking(true)
        .build();
```

### Gemini 3 Pro {#gemini-3-pro}

Gemini 3 Proでは、thinking設定に_thinking level_が導入され、`"low"`または`"high"`（デフォルトはhigh）のいずれかです。
thinking設定内でレベルを設定できます：
```java
GoogleAiGeminiChatModel modelHigh = GoogleAiGeminiChatModel.builder()
        .modelName("gemini-3.1-pro-preview")
        .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
        .thinkingConfig(GeminiThinkingConfig.builder()
                .thinkingLevel(LOW) // or HIGH
                .build())
        .build();
```

文字列`"high"` / `"low"`、または`GeminiThinkingConfig.GeminiThinkingLevel.HIGH`
/ `GeminiThinkingConfig.GeminiThinkingLevel.LOW`列挙値を渡せます。

Gemini 3 モデルは後続リクエストで[思考署名](https://ai.google.dev/gemini-api/docs/thought-signatures)を受け取る必要があります。上記のとおり追加設定は不要です。

## Gemini Files API {#gemini-files-api}

Gemini Files APIを使用すると、Geminiモデルで使用するメディアファイルをアップロードおよび管理できます。合計リクエストサイズが20 MBを超える場合に特に便利で、ファイルを個別にアップロードしてコンテンツ生成リクエストで参照できます。

### 主な機能 {#key-features}

- **マルチモーダルサポート**：画像、音声、動画、ドキュメントをアップロード
- **ストレージ**：ファイルは48時間保存されます
- **容量**：プロジェクトあたり最大20 GBのファイル、個別ファイルは最大2 GB
- **無料**：Files APIは無料で利用できます

### ファイルのアップロード {#uploading-files}

ファイルは 2 つの方法でアップロードできます：

**ファイルパスから：**

```java
GeminiFiles filesApi = GeminiFiles.builder()
    .apiKey(System.getenv("GEMINI_AI_KEY"))
    .build();

// Upload from a file path
Path filePath = Paths.get("path/to/your/file.pdf");
GeminiFile uploadedFile = filesApi.uploadFile(filePath, "My Document");

System.out.println("File uploaded: " + uploadedFile.name());
System.out.println("File URI: " + uploadedFile.uri());
```

**バイト配列から：**

```java
byte[] fileBytes = Files.readAllBytes(Paths.get("path/to/file.jpg"));
GeminiFile uploadedFile = filesApi.uploadFile(
    fileBytes,
    "image/jpeg",
    "My Image"
);
```

### ファイルの管理 {#managing-files}

**アップロード済みの全ファイルを一覧表示：**

```java
List<GeminiFile> files = filesApi.listFiles();
for (GeminiFile file : files) {
    System.out.println("File: " + file.displayName() + " (" + file.name() + ")");
}
```

**ファイルメタデータを取得：**

```java
GeminiFile file = filesApi.getMetadata("files/abc123");
System.out.println("File size: " + file.sizeBytes() + " bytes");
System.out.println("MIME type: " + file.mimeType());
System.out.println("Created: " + file.createTime());
System.out.println("Expires: " + file.expirationTime());
```

**ファイルを削除：**

```java
filesApi.deleteFile("files/abc123");
System.out.println("File deleted successfully");
```

### ファイルの状態 {#file-states}

ファイルはライフサイクル中に異なる状態になり得ます：

```java
GeminiFile file = filesApi.getMetadata("files/abc123");

if (file.isActive()) {
    System.out.println("File is ready to use");
} else if (file.isProcessing()) {
    System.out.println("File is still being processed");
} else if (file.isFailed()) {
    System.out.println("File processing failed");
}
```

## コンテキストキャッシュ（Context Caching） {#context-caching}

[コンテキストキャッシュ API](https://ai.google.dev/gemini-api/docs/generate-content/caching)は、大きく頻繁に再利用されるコンテキスト（システム指示、長いドキュメント）を Google のサーバーに一度だけ保存し、以降のリクエストでは再送せずに名前で参照できるようにすることで、入力トークンのコストとレイテンシを削減します。

`GeminiCaches`はキャッシュのライフサイクル（作成 / 取得 / 一覧 / 削除）を管理します。メッセージはチャットモデルと同じメッセージマッピングを使ってキャッシュされるため、LangChain4jの`ChatMessage`の領域にとどまることができます：

```java
GeminiCaches caches = GeminiCaches.builder()
    .apiKey(System.getenv("GEMINI_AI_KEY"))
    .build();

// Cache a large, reusable context (a system instruction plus a long document)
GeminiCachedContent cache = caches.createCache(
    "gemini-2.5-flash",
    List.of(
        SystemMessage.from("You are a precise assistant answering questions about the attached document."),
        UserMessage.from(longDocumentText)),
    Duration.ofHours(1));

// Reuse it across many requests via cachedContentName
ChatModel gemini = GoogleAiGeminiChatModel.builder()
    .apiKey(System.getenv("GEMINI_AI_KEY"))
    .modelName("gemini-2.5-flash")
    .cachedContentName(cache.name())
    .build();

String answer = gemini.chat("Summarize the cached document in 3 bullet points.");

// Manage the cache lifecycle
caches.getCache(cache.name());
caches.listCaches();
caches.deleteCache(cache.name());
```

`createCache`には有効期限の指定方法が3つあります。有効期限の引数なしの場合は API のデフォルト（現在は 1 時間）が使用され、`Duration`を渡すと相対的な存続時間が設定され、`Instant`を渡すと絶対的な有効期限が設定されます。

> 注：明示的なコンテキストキャッシュには有料プランが必要です。無料プランでは利用できません。

## バッチ処理 {#batch-processing}

### GoogleAiBatchChatModel {#googleaibatchchatmodel}

`GoogleAiBatchChatModel`は、大量のチャットリクエストを非同期かつ割引価格（[標準価格の50%](https://ai.google.dev/gemini-api/docs/batch-api)）で処理するためのインターフェースを提供します。緊急性のない大規模なタスクに最適で、ターンアラウンドの SLO は 24 時間です。

### バッチジョブの作成 {#creating-batch-jobs}

**インラインバッチ作成：**

```java
GoogleAiGeminiBatchChatModel batchModel = GoogleAiGeminiBatchChatModel.builder()
    .apiKey(System.getenv("GEMINI_AI_KEY"))
    .modelName("gemini-2.5-flash")
    .build();

// Create batch requests
List<ChatRequest> requests = List.of(
    ChatRequest.builder()
        .messages(UserMessage.from("What is the capital of France?"))
        .build(),
    ChatRequest.builder()
        .messages(UserMessage.from("What is the capital of Germany?"))
        .build(),
    ChatRequest.builder()
        .messages(UserMessage.from("What is the capital of Italy?"))
        .build()
);

// Submit the batch (generic API, no Gemini-specific options)
BatchResponse<ChatResponse> response = batchModel.submit(new BatchRequest<>(requests));

// Or, to set a Gemini-specific display name and priority, use GeminiBatchRequest:
BatchResponse<ChatResponse> response = batchModel.submit(GeminiBatchRequest.from(
    requests,
    "Geography Questions Batch", // display name
    0L                           // priority (optional, defaults to 0)
));
```

**ファイルベースのバッチ作成：**

より大きなバッチの場合、またはリクエスト形式をより細かく制御する必要がある場合、アップロード済みファイルからバッチを作成できます：

```java
// First, upload a file with batch requests
GeminiFiles filesApi = GeminiFiles.builder()
    .apiKey(System.getenv("GEMINI_AI_KEY"))
    .build();

GeminiFile uploadedFile = filesApi.uploadFile(
    Paths.get("batch_chat_requests.jsonl"),
    "Batch Chat Requests"
);

// Wait for file to be active
while (uploadedFile.isProcessing()) {
    Thread.sleep(1000);
    uploadedFile = filesApi.getMetadata(uploadedFile.name());
}

// Create batch from file
BatchResponse<ChatResponse> response = batchModel.submit("My Batch Job", uploadedFile);
```

### バッチレスポンスの処理 {#handling-batch-responses}

`BatchResponse`は現在の`state()`とともに、リクエストごとの`results()`と
`responses()` / `errors()`の便利なビューを公開します。`state()`で分岐します（`state().isTerminal()`を使用して
バッチがまだ進行中かどうかを判断）：

```java
BatchResponse<ChatResponse> response = batchModel.submit(new BatchRequest<>(requests));

if (!response.state().isTerminal()) {
    System.out.println("Batch is " + response.state());
    System.out.println("Batch ID: " + response.batchId());
} else if (response.state() == BatchState.SUCCEEDED) {
    System.out.println("Batch completed successfully!");

    // Process successful responses
    for (ChatResponse chatResponse : response.responses()) {
        System.out.println(chatResponse.aiMessage().text());
    }

    // Check for individual request errors within the batch
    if (!response.errors().isEmpty()) {
        System.out.println("Some requests failed:");
        for (BatchError error : response.errors()) {
            System.err.println("Error code: " + error.code() + ", message: " + error.message());
        }
    }
} else {
    System.err.println("Batch " + response.state() + ": " + response.errors());
}
```

**注：** `state() == SUCCEEDED`のバッチはバッチジョブが完了したことを示しますが、バッチ内の個別
リクエストが失敗している可能性があります。`errors()`リストには個別リクエストの
失敗（例：タイムアウト、レート制限）が含まれ、`responses()`には成功したレスポンスが含まれます。
どちらも便利なビューであり、決して`null`ではありません（報告するものがない場合は空）ので、
`!responses().isEmpty()` / `!errors().isEmpty()`を確認して部分的な失敗を適切に処理してください。

### 結果とリクエストの対応付け {#correlating-results-with-requests}

`responses()`と`errors()`はフラットなビューであり、どの入力がどの結果を生み出したかの追跡を失います。
すべての結果を元のリクエストに対応付ける必要がある場合は、代わりに`results()`を使用します。これは
送信されたリクエストと**同じ順序で**、リクエストごとに 1 つの`BatchItemResult`を返すため、
i番目の結果はi番目のリクエストに対応します。各結果は`BatchItemResult.Success`
（`response()`を持つ）または`BatchItemResult.Failure`（`error()`を持つ）のいずれかです：

```java
BatchResponse<ChatResponse> result = batchModel.submit(new BatchRequest<>(requests));
// ... poll until terminal ...

List<BatchItemResult<ChatResponse>> results = result.results();
for (int i = 0; i < results.size(); i++) {
    BatchItemResult<ChatResponse> item = results.get(i);
    if (item.isSuccess()) {
        System.out.println("Request #" + i + " -> " + item.response().aiMessage().text());
    } else {
        BatchError error = item.error();
        System.err.println("Request #" + i + " failed: " + error.code() + " - " + error.message());
    }
}
```

### 結果のポーリング {#polling-for-results}

バッチ処理は非同期であるため、結果をポーリングする必要があります（結果の処理には最大24時間かかる場合があります）：

```java
BatchResponse<ChatResponse> result = batchModel.submit(new BatchRequest<>(requests));
String batchId = result.batchId();

// Poll until the batch reaches a terminal state
while (!result.state().isTerminal()) {
    Thread.sleep(5000); // Wait 5 seconds between polls
    result = batchModel.retrieve(batchId);
}

// Process final result
if (result.state() == BatchState.SUCCEEDED) {
    System.out.println("Successful responses: " + result.responses().size());
    for (ChatResponse chatResponse : result.responses()) {
        System.out.println(chatResponse.aiMessage().text());
    }

    // Handle any individual request failures
    if (!result.errors().isEmpty()) {
        System.out.println("Failed requests: " + result.errors().size());
        for (BatchError error : result.errors()) {
            System.err.println("Error: " + error.code() + " - " + error.message());
        }
    }
} else {
    System.err.println("Batch did not succeed: " + result.state());
}
```

### バッチジョブの管理 {#managing-batch-jobs}

**バッチジョブをキャンセル：**

```java
String batchId = // ... obtained from submit(...)

try {
    batchModel.cancel(batchId);
    System.out.println("Batch cancelled successfully");
} catch (HttpException e) {
    System.err.println("Failed to cancel batch: " + e.getMessage());
}
```

**バッチジョブを削除：**

```java
batchModel.deleteBatchJob(batchId);
System.out.println("Batch deleted successfully");
```

**バッチジョブを一覧表示：**

```java
// List first page of batch jobs
BatchPage<ChatResponse> page = batchModel.list(new BatchPagination(10, null));

for (BatchResponse<ChatResponse> batch : page.batches()) {
    System.out.println("Batch: " + batch);
}

// Get next page if available
if (page.nextPageToken() != null) {
    BatchPage<ChatResponse> nextPage = batchModel.list(new BatchPagination(10, page.nextPageToken()));
}
```

### ファイルベースのバッチ処理 {#file-based-batch-processing}

高度なユースケースでは、バッチリクエストをJSONLファイルに書き込んでアップロードできます：

```java
// Create a JSONL file with batch requests
Path batchFile = Files.createTempFile("batch", ".jsonl");

try (JsonLinesWriter writer = new StreamingJsonLinesWriter(batchFile)) {
    List<BatchFileRequest<ChatRequest>> fileRequests = List.of(
        new BatchFileRequest<>("request-1", ChatRequest.builder()
            .messages(UserMessage.from("Question 1"))
            .build()),
        new BatchFileRequest<>("request-2", ChatRequest.builder()
            .messages(UserMessage.from("Question 2"))
            .build())
    );
    
    batchModel.writeBatchToFile(writer, fileRequests);
}

// Upload the file
GeminiFiles filesApi = GeminiFiles.builder()
    .apiKey(System.getenv("GEMINI_AI_KEY"))
    .build();

GeminiFile uploadedFile = filesApi.uploadFile(batchFile, "Batch Chat Requests");

// Create batch from file
BatchResponse<ChatResponse> response = batchModel.submit("File-Based Chat Batch", uploadedFile);
```

### バッチジョブの状態 {#batch-job-states}

`BatchState`列挙型は、バッチジョブの可能な状態を表します：

- `PENDING`：バッチはキューに入り、処理待ち
- `RUNNING`：バッチは現在処理中
- `SUCCEEDED`：バッチは正常に完了（終端）
- `FAILED`：バッチ処理が失敗（終端）
- `CANCELLED`：バッチがユーザーによりキャンセルされた（終端）
- `EXPIRED`：完了前にバッチが期限切れ（終端）
- `UNSPECIFIED`：状態が不明または未提供

`BatchResponse.state()`の`BatchState.isTerminal()`を使用して、ポーリングを停止できるタイミングを判断します。

### バッチ優先度の設定 {#setting-batch-priority}

優先度の高いバッチは、優先度の低いバッチより先に処理されます。`GeminiBatchRequest`で優先度を設定します：

```java
// High priority batch
BatchResponse<ChatResponse> highPriority = batchModel.submit(GeminiBatchRequest.from(
    urgentRequests, "Urgent Batch", 100L));

// Low priority batch
BatchResponse<ChatResponse> lowPriority = batchModel.submit(GeminiBatchRequest.from(
    backgroundRequests, "Background Batch", -50L));
```

### 設定 {#configuration}

`GoogleAiGeminiBatchChatModel`は、`GoogleAiGeminiChatModel`と同じ設定オプションをサポートします：

```java
GoogleAiGeminiBatchChatModel batchModel = GoogleAiGeminiBatchChatModel.builder()
    .apiKey(System.getenv("GEMINI_AI_KEY"))
    .modelName("gemini-2.5-flash")
    .temperature(0.7)
    .topP(0.95)
    .topK(40)
    .maxOutputTokens(2048)
    .maxRetries(3)
    .timeout(Duration.ofMinutes(5))
    .logRequestsAndResponses(true)
    .build();
```

### 重要な制約 {#important-constraints}

- **モデルの一貫性**：バッチ内のすべてのリクエストは同じモデルを使用する必要があります
- **サイズ制限**：インラインAPIは合計リクエストサイズ20MB以下をサポートします
- **コスト**：バッチ処理はリアルタイムリクエストと比較して50%のコスト削減を提供します
- **ターンアラウンド**：24時間のSLOですが、多くの場合より早く完了します
- **ユースケース**：データ前処理や評価などの大規模で非緊急のタスクに最適


### 例：完全なワークフロー {#example-complete-workflow}

```java
GoogleAiGeminiBatchChatModel batchModel = GoogleAiGeminiBatchChatModel.builder()
    .apiKey(System.getenv("GEMINI_AI_KEY"))
    .modelName("gemini-2.5-flash")
    .build();

// Prepare batch requests
List<ChatRequest> requests = new ArrayList<>();
for (int i = 0; i < 50; i++) {
    requests.add(ChatRequest.builder()
        .messages(UserMessage.from("Generate a creative story idea #" + i))
        .build());
}

// Submit batch
BatchResponse<ChatResponse> result = batchModel.submit(GeminiBatchRequest.from(
    requests, "Story Ideas Batch", 0L));
String batchId = result.batchId();

// Poll for completion
int attempts = 0;
int maxAttempts = 720; // 1 hour with 5-second intervals
while (!result.state().isTerminal()) {
    if (attempts++ >= maxAttempts) {
        throw new RuntimeException("Batch processing timeout");
    }
    Thread.sleep(5000);
    result = batchModel.retrieve(batchId);
    System.out.println("Status: " + result.state());
}

// Process results
if (result.state() == BatchState.SUCCEEDED) {
    System.out.println("Generated " + result.responses().size() + " stories");
    for (int i = 0; i < result.responses().size(); i++) {
        ChatResponse chatResponse = result.responses().get(i);
        System.out.println("Story #" + i + ": " + chatResponse.aiMessage().text());
    }

    // Report any failures
    if (!result.errors().isEmpty()) {
        System.err.println(result.errors().size() + " requests failed:");
        for (BatchError error : result.errors()) {
            System.err.println("  - Code " + error.code() + ": " + error.message());
        }
    }
} else {
    System.err.println("Batch did not succeed: " + result.state());
}
```

## 詳細情報 {#learn-more}

Google AI Geminiモデルについてさらに知りたい場合は、その
[ドキュメント](https://ai.google.dev/gemini-api/docs/models/gemini)をご覧ください。
