---
sidebar_position: 7
description: "Java のツール呼び出し（関数呼び出し）：@Tool で LLM に Java メソッドを呼び出させ、AI Services でツールを使い、ツール呼び出しの実行を制御します。"
title: "Java におけるツールと関数呼び出し"
sidebar_label: "ツール（関数呼び出し）"
---

# ツール（関数呼び出し） {#tools-function-calling}

テキスト生成に加えて、一部のLLMは操作をトリガーすることもできます。

:::note
ツールをサポートするすべてのLLMは[こちら](/integrations/language-models)で確認できます（「Tools」列を参照）。
:::

:::note
すべてのLLMがツールを同等にサポートしているわけではありません。
ツールを理解、選択、正しく使用する能力は、特定のモデルとその能力に大きく依存します。
一部のモデルはツールをまったくサポートしない場合があり、他のモデルは慎重なプロンプトエンジニアリングや
追加のシステム指示が必要な場合があります。
:::

「ツール」または「関数呼び出し」と呼ばれる概念があります。
これは、LLMが必要に応じて1つ以上の利用可能なツール（通常は開発者によって定義されます）を呼び出すことを可能にします。
ツールは、ウェブ検索、外部APIの呼び出し、特定のコードスニペットの実行など、何でも構いません。
LLMは実際にはツールを自分で呼び出すことはできません。代わりに、応答の中で
特定のツールを呼び出す意図を表現します（プレーンテキストで返信する代わりに）。
開発者である私たちは、その後、提供された引数でそのツールを実行し、
ツールの実行結果をLLMに返す必要があります。

例えば、LLM自体は数学が得意ではないことが知られています。
ユースケースで数学計算が時折必要になる場合、LLMに「数学ツール」を提供するとよいでしょう。
LLMに送信するリクエストで1つ以上のツールを宣言することで、
LLMは適切と判断した場合にそれらの1つを呼び出すことを決定できます。
数学の問題と一連の数学ツールが与えられた場合、LLMは正しく回答するために、
提供された数学ツールの1つを先に呼び出すべきだと判断するかもしれません。

実際にどのように機能するかを見てみましょう（ツールありの場合となしの場合）。

ツールなしのメッセージ交換の例：
```
Request:
- messages:
    - UserMessage:
        - text: What is the square root of 475695037565?

Response:
- AiMessage:
    - text: The square root of 475695037565 is approximately 689710.
```
近いですが、正しくありません。

以下のツールを使用したメッセージ交換の例：
```java
@Tool("Sums 2 given numbers")
double sum(double a, double b) {
    return a + b;
}

@Tool("Returns a square root of a given number")
double squareRoot(double x) {
    return Math.sqrt(x);
}
```

```
Request 1:
- messages:
    - UserMessage:
        - text: What is the square root of 475695037565?
- tools:
    - sum(double a, double b): Sums 2 given numbers
    - squareRoot(double x): Returns a square root of a given number

Response 1:
- AiMessage:
    - toolExecutionRequests:
        - squareRoot(475695037565)


... here we are executing the squareRoot method with the "475695037565" argument and getting "689706.486532" as a result ...


Request 2:
- messages:
    - UserMessage:
        - text: What is the square root of 475695037565?
    - AiMessage:
        - toolExecutionRequests:
            - squareRoot(475695037565)
    - ToolExecutionResultMessage:
        - text: 689706.486532

Response 2:
- AiMessage:
    - text: The square root of 475695037565 is 689706.486532.
```

ご覧のとおり、LLMがツールにアクセスできる場合、適切なタイミングでそのうちの1つを呼び出すことを決定できます。

これは非常に強力な機能です。
この簡単な例では、LLMに基本的な数学ツールを提供しましたが、
例えば `googleSearch` や `sendEmail` ツールを提供し、
「私の友人がAI分野の最新ニュースを知りたがっています。簡単な要約をfriend@email.comに送信してください」のようなクエリを与えた場合を想像してみてください。
LLMは `googleSearch` ツールを使用して最新ニュースを検索し、
その後 `sendEmail` ツールを使用して要約を送信することができます。

:::note
LLMが正しいパラメータで正しいツールを呼び出す可能性を高めるために、
明確で曖昧さのないものを提供する必要があります：
- ツール名
- ツールが何をするか、いつ使用すべきかの説明
- 各ツールパラメータの説明

経験則：人間がツールの目的と使用方法を理解できるなら、
LLMもおそらく理解できるでしょう。
:::

LLMは、いつツールを呼び出すか、どのように呼び出すかを検出するために特別に微調整されています。
一部のモデルは一度に複数のツールを呼び出すこともできます。例えば
[OpenAI](https://platform.openai.com/docs/guides/function-calling/parallel-function-calling) などです。

:::note
すべてのモデルがツールをサポートしているわけではないことに注意してください。

ツールをサポートするモデルを確認するには、[この](https://docs.langchain4j.dev/integrations/language-models/)ページの「Tools」列を参照してください。
:::

:::note
ツール/関数呼び出しは [JSON モード](/tutorials/ai-services#json-mode) とは異なることに注意してください。
:::

# 2つの抽象化レベル {#2-levels-of-abstraction}

LangChain4j はツールを使用するための2つの抽象化レベルを提供します：
- 低レベル：`ChatModel` と `ToolSpecification` API を使用
- 高レベル：[AI Services](/tutorials/ai-services) と `@Tool` アノテーションが付いた Java メソッドを使用

## 低レベルツール API {#low-level-tool-api}

低レベルでは、`ChatModel` の `chat(ChatRequest)` メソッドを使用できます。
`StreamingChatModel` にも同様のメソッドがあります。

`ChatRequest` を作成する際に、1つ以上の `ToolSpecification` を指定できます。

`ToolSpecification` はツールに関するすべての情報を含むオブジェクトです：
- ツールの `name`
- ツールの `description`
- ツールの `parameters` とその説明
- ツールの `metadata`。
デフォルトでは LLM プロバイダーに送信されず、`ChatModel` を作成する際にどのメタデータキーを送信するかを明示的に指定する必要があります。
現在、ツールメタデータは `langchain4j-anthropic` モジュールのみでサポートされています。
ツールが [McpToolProvider](/tutorials/mcp#mcp-tool-provider) によって提供される場合、
`metadata` には MCP 固有のエントリを含めることができます。

ツールに関する詳細情報を提供することをお勧めします：
明確な名前、包括的な説明、各パラメータの説明など。

### ツール仕様の作成 {#creating-tool-specification}

`ToolSpecification` を作成するには2つの方法があります：

1. 手動で作成
```java
ToolSpecification toolSpecification = ToolSpecification.builder()
    .name("getWeather")
    .description("Returns the weather forecast for a given city")
    .parameters(JsonObjectSchema.builder()
        .addStringProperty("city", "The city for which the weather forecast should be returned")
        .addEnumProperty("temperatureUnit", List.of("CELSIUS", "FAHRENHEIT"))
        .required("city") // the required properties should be specified explicitly
        .build())
    .build();
```

`JsonObjectSchema` の詳細については、[こちら](/tutorials/structured-outputs#jsonobjectschema) を参照してください。

2. ヘルパーメソッドを使用する：
- `ToolSpecifications.toolSpecificationsFrom(Class)`
- `ToolSpecifications.toolSpecificationsFrom(Object)`
- `ToolSpecifications.toolSpecificationFrom(Method)`

```java
class WeatherTools { 
  
    @Tool("Returns the weather forecast for a given city")
    String getWeather(
            @P("The city for which the weather forecast should be returned") String city,
            TemperatureUnit temperatureUnit
    ) {
        ...
    }
}

List<ToolSpecification> toolSpecifications = ToolSpecifications.toolSpecificationsFrom(WeatherTools.class);
```

### JSON シリアライゼーション {#json-serialization}

`ToolSpecification` は、`toJson()` メソッドと `fromJson()` メソッドを使用して JSON にシリアライズし、元に戻すことができます。
これは、例えばツール仕様をデータベースに保存したり、ネットワーク経由で転送したりする場合に便利です。

```java
String json = toolSpecification.toJson();

ToolSpecification deserialized = ToolSpecification.fromJson(json);
```

デフォルトでは、専用のJackson `ObjectMapper`がJSON変換に使用されます。
`ToolSpecificationJsonCodecFactory`を実装し、
`META-INF/services/dev.langchain4j.spi.agent.tool.ToolSpecificationJsonCodecFactory`に登録することで、
SPIを介して独自の`ToolSpecificationJsonCodec`実装を提供できます。

### `ChatModel` の使用 {#using-chatmodel}

`List<ToolSpecification>`を取得したら、モデルを呼び出すことができます：
```java
ChatRequest request = ChatRequest.builder()
    .messages(UserMessage.from("What will the weather be like in London tomorrow?"))
    .toolSpecifications(toolSpecifications)
    .build();
ChatResponse response = model.chat(request);
AiMessage aiMessage = response.aiMessage();
```

LLM がツール呼び出しを決定した場合、返される `AiMessage` には
`toolExecutionRequests` フィールドにデータが含まれます。
このとき、`AiMessage.hasToolExecutionRequests()` は `true` を返します。
LLM によっては、1 つまたは複数の `ToolExecutionRequest` オブジェクトが含まれることがあります
（一部の LLM は複数のツールの並列呼び出しをサポートしています）。

各 `ToolExecutionRequest` には以下が含まれる必要があります：
- ツール呼び出しの `id`。一部の LLM プロバイダー（例：Google、Ollama）ではこの ID が省略される場合があることに注意してください。
- 呼び出すツールの `name`（例：`getWeather`）
- `arguments`（例：`{ "city": "London", "temperatureUnit": "CELSIUS" }`）

`ToolExecutionRequest` の情報を使用して、ツールを手動で実行する必要があります。

ツールの実行結果を LLM に送り返すには、
`ToolExecutionResultMessage`（各 `ToolExecutionRequest` につき 1 つ）を作成し、
それを以前のすべてのメッセージと一緒に送信する必要があります：
```java

String result = "It is expected to rain in London tomorrow.";
ToolExecutionResultMessage toolExecutionResultMessage = ToolExecutionResultMessage.from(toolExecutionRequest, result);
ChatRequest request2 = ChatRequest.builder()
        .messages(List.of(userMessage, aiMessage, toolExecutionResultMessage))
        .toolSpecifications(toolSpecifications)
        .build();
ChatResponse response2 = model.chat(request2);
```

#### マルチモーダルツール結果 {#multimodal-tool-results}

`ToolExecutionResultMessage` は、画像などの非テキストコンテンツも保持できます。
`text()` を使用するだけでなく、`contents()` を備えたビルダーも使用できます：
```java
ToolExecutionResultMessage toolExecutionResultMessage = ToolExecutionResultMessage.builder()
        .id(toolExecutionRequest.id())
        .toolName(toolExecutionRequest.name())
        .contents(
                TextContent.from("Here is the photo"),
                ImageContent.from(Image.builder()
                        .base64Data(base64Data)
                        .mimeType("image/png")
                        .build())
        )
        .build();
```

:::note
すべてのLLMプロバイダーがマルチモーダルツール結果をサポートしているわけではありません。
プロバイダーのサポート状況の詳細については、[画像とマルチモーダルコンテンツの返却](/tutorials/tools#returning-images-and-multimodal-content)を参照してください。
:::

### `StreamingChatModel` の使用 {#using-streamingchatmodel}

`List<ToolSpecification>` を取得したら、モデルを呼び出すことができます：
```java
ChatRequest request = ChatRequest.builder()
    .messages(UserMessage.from("What will the weather be like in London tomorrow?"))
    .toolSpecifications(toolSpecifications)
    .build();

model.chat(request, new StreamingChatResponseHandler() {

    @Override
    public void onPartialResponse(String partialResponse) {
        System.out.println("onPartialResponse: " + partialResponse);
    }

    @Override
    public void onPartialToolCall(PartialToolCall partialToolCall) {
        System.out.println("onPartialToolCall: " + partialToolCall);
    }

    @Override
    public void onCompleteToolCall(CompleteToolCall completeToolCall) {
        System.out.println("onCompleteToolCall: " + completeToolCall);
    }

    @Override
    public void onCompleteResponse(ChatResponse completeResponse) {
        System.out.println("onCompleteResponse: " + completeResponse);
    }

    @Override
    public void onError(Throwable error) {
        error.printStackTrace();
    }
});
```

LLM がツール呼び出しを決定した場合、`onPartialToolCall(PartialToolCall)` コールバックは、
通常、最終的に `onCompleteToolCall(CompleteToolCall)` が呼び出される前に複数回呼び出されます。
後者は、そのツール呼び出しのストリーミング出力が完了したことを示します。

:::note
すべての LLM プロバイダーが部分的なツール呼び出しをストリーミングするわけではないことに注意してください。
一部のプロバイダー（例：Bedrock、Google、Mistral、Ollama）は完全なツール呼び出しのみを返します。
これらの場合、`onPartialToolCall` コールバックは呼び出されず、`onCompleteToolCall` のみが呼び出されます。
:::

単一のツール呼び出しのストリーミング出力は次のようになります：
```
onPartialToolCall(index = 0, id = "call_abc", name = "get_weather", partialArguments = "{\"")
onPartialToolCall(index = 0, id = "call_abc", name = "get_weather", partialArguments = "city")
onPartialToolCall(index = 0, id = "call_abc", name = "get_weather", partialArguments = ""\":\"")
onPartialToolCall(index = 0, id = "call_abc", name = "get_weather", partialArguments = "London")
onPartialToolCall(index = 0, id = "call_abc", name = "get_weather", partialArguments = "\"}")
onCompleteToolCall(index = 0, id = "call_abc", name = "get_weather", arguments = "{\"city\":\"London\"}")
```

LLMが複数のツール呼び出しを開始した場合、`index`は増加し、異なる`PartialToolCall`同士や、最終的な`CompleteToolCall`との対応付けが可能になります。

完全なレスポンスのストリーミングが終了し、`onCompleteResponse(ChatResponse)`が呼び出されると、
`ChatResponse`内の`AiMessage`には、ストリーミング中に発生したすべてのツール呼び出しが含まれます。

## 高レベルツールAPI {#high-level-tool-api}

高レベルの抽象化では、任意のJavaメソッドに`@Tool`アノテーションを付与し、
[AIサービス](/tutorials/ai-services#tools-function-calling)を作成する際に指定できます。

AIサービスは、そのようなメソッドを自動的に`ToolSpecification`に変換し、
LLMとの各やり取りのリクエストに含めます。
LLMがツールを呼び出すことを決定した場合、AIサービスは自動的に対応するメソッドを実行し、
メソッドの戻り値（存在する場合）はLLMに送り返されます。
実装の詳細は`DefaultToolExecutor`にあります。

ツールの例をいくつか示します。
```java
@Tool("Searches Google for relevant URLs, given the query")
public List<String> searchGoogle(@P("search query") String query) {
    return googleSearchService.search(query);
}

@Tool("Returns the content of a web page, given the URL")
public String getWebPageContent(@P("URL of the page") String url) {
    Document jsoupDocument = Jsoup.connect(url).get();
    return jsoupDocument.body().text();
}
```

### ツールメソッドの制限 {#tool-method-limitations}

`@Tool` で注釈されたメソッドは:
- 静的メソッドまたは非静的メソッドのいずれかを使用できます
- 任意の可視性（public、private など）を持つことができます

### ツールメソッドのパラメータ {#tool-method-parameters}

`@Tool` で注釈されたメソッドは、さまざまな型の任意の数のパラメータを受け入れることができます:
- プリミティブ型: `int`、`double` など
- オブジェクト型: `String`、`Integer`、`Double` など
- カスタム POJO（ネストされた POJO を含むことができます）
- `enum`
- ポリモーフィック型（sealed インターフェース/クラス、または Jackson の `@JsonSubTypes` / `@JsonTypeInfo` で注釈された型）— [ポリモーフィックツールパラメータ](#polymorphic-tool-parameters) を参照してください
- 上記の型のいずれかである `List<T>` / `Set<T>`
- `Map<K,V>`（`@P` を使用してパラメータの説明に `K` と `V` の型を手動で指定する必要があります）

パラメータのないメソッドもサポートされています。

#### パラメータ名 {#parameter-name}

デフォルトでは、`@P` の `name` 属性が指定されていない場合、パラメータ名はリフレクションによって取得されます。
ただし、`-parameters` javac オプションがない場合、リフレクションは `arg0`、`arg1` などの汎用的な名前を返します。
パラメータの意味が失われ、LLM を混乱させる可能性があります。

`@P` で `name` を設定することは、次の 2 つの場合に役立ちます:

1. **`-parameters` javac オプションがない場合** — LLM が参照するであろう汎用的な `arg0` / `arg1` という名前を避けるためです。
   Quarkus や Spring などのフレームワークはデフォルトで `-parameters` を有効にするため、
   実際のメソッドパラメータ名が保持され、これらのフレームワークを使用する場合は通常 `name` を設定する必要がないことに注意してください。
2. **LLM 用のカスタム名** — ソースコード内のパラメータ名とは異なるパラメータ名を LLM に表示したい場合
   （たとえば、特定の API 契約に一致させるため、またはより説明的な名前を提供するため）。

**例:**
```java
@Tool
void getTemperature(
        @P("Temperature value") double value,
        @P("Unit of temperature") Optional<String> unit) {
    ...
}
```

#### 必須とオプション {#required-and-optional}

デフォルトでは、すべてのツールメソッドのパラメータは**_必須_**と見なされます。
これは、パラメータが LLM に送信される JSON スキーマの `required` 配列にリストされ、
値の生成が指示されることを意味します。
パラメータに `@P(required = false)` アノテーションを付けることで、オプションにすることができます：
```java
@Tool
String getTemperature(String location, @P(required = false) Unit unit) {
    ...
}
```

または、パラメータを `Optional<T>` として宣言することもできます：
```java
@Tool
String getTemperature(String location, Optional<Unit> unit) {
    ...
}
```

複雑なパラメータのフィールドとサブフィールドも、デフォルトでは**_必須_**と見なされます。
フィールドに `@JsonProperty(required = false)` アノテーションを付けることで、任意指定にできます：
```java
record User(String name, @JsonProperty(required = false) String email) {}

@Tool
void add(User user) {
    ...
}
```

:::note
[结构化输出](/tutorials/structured-outputs)と併用する場合、
すべてのフィールドとサブフィールドはデフォルトで**_オプション_**として扱われることに注意してください。
:::

:::caution Required は推奨事項です：LLM がパラメータを省略する可能性があります
`required` フラグは LLM に送信される JSON スキーマを制御します（必須パラメータは
スキーマの `required` 配列にリストされます）。LLM がこれに従うことが期待されますが、実際には
スキーマを無視してパラメータを省略する可能性があります。

LangChain4j 1.x では、これは**プリミティブ型**パラメータ（`int`、`long`、`boolean` など）に対してのみ検出されます——
欠落したプリミティブ型は `ToolArgumentsErrorHandler` をトリガーします（下記の[エラーハンドリング](#handling-tool-arguments-errors)を参照）。
**欠落したオブジェクトパラメータは検証されません**：スキーマがパラメータを必須とマークしていても、
`@Tool` アノテーション付きメソッドには `null` が渡されます。

LangChain4j 2.0 ではこの非対称性を解消し、すべての必須パラメータを
一貫して検証することを計画しています。この計画の変更がユースケースに影響する場合は、
[issue を提出](https://github.com/langchain4j/langchain4j/issues)してください。実装前にフィードバックを反映します。

`null` の代わりに実際のフォールバック値を使用したい場合（またはプリミティブ型パラメータのエラーの代わりに）、
[`@P(defaultValue = ...)`](#default-parameter-values) を使用してください。
:::

#### デフォルトパラメータ値 {#default-parameter-values}

`@P(defaultValue = "...")` は、LLM がパラメータを省略した場合に LangChain4j が置き換える値を宣言します。

これはパラメータをオプションにし、ツールメソッドに合理的なフォールバック値を提供する最も簡単な方法です。

```java
enum SortBy { RELEVANCE, DATE, RATING }

@Tool
List<Article> searchArticles(
    String query,
    @P(defaultValue = "10") int limit,
    @P(defaultValue = "[\"en\"]") List<String> languages,
    @P(defaultValue = "RELEVANCE") SortBy sortBy
) {
    // When the LLM omits them:
    //   'limit'     -> 10
    //   'languages' -> ["en"]
    //   'sortBy'    -> SortBy.RELEVANCE
}
```

**`defaultValue` を設定すると、JSON スキーマ上ではオプション扱いになります** — `@P(required)` の指定に関係なく、そのパラメータはスキーマの `required` 配列には*含まれません*。LLM にはこのパラメータを省略してもよいと伝えられ、省略された場合、LangChain4j はメソッド呼び出し前にデフォルト値を代入します。

**サポートされる型：**

| 型                         | 形式                   | 例                                  |
|------------------------------|--------------------------|------------------------------------------|
| `String`                     | そのまま使用            | `defaultValue = "USD"`                   |
| プリミティブ型 / ラッパー型  | 型固有の変換 | `"10"`、`"3.14"`、`"true"`               |
| `enum`                       | 列挙定数名       | `defaultValue = "EUR"`                   |
| `UUID`                       | `UUID.fromString`        | `"550e8400-e29b-41d4-a716-446655440000"` |
| `BigDecimal`、`BigInteger`   | 数値リテラル          | `"1.5"`、`"100"`                         |
| `List<T>` / `Set<T>` / 配列 | JSON 配列               | `"[\"a\",\"b\"]"`, `"[1,2,3]"`           |
| `Map<K,V>`                   | JSON オブジェクト               | `"{\"a\":1,\"b\":2}"`                    |
| POJO（ネストを含む）     | JSON オブジェクト              | `"{\"name\":\"Klaus\",\"age\":42}"`      |

デフォルト値の文字列は AI Service の登録時に解析されます。パラメータ型に変換できない場合、AI Service の構築は問題のあるパラメータを指摘して即座に `IllegalConfigurationException` で失敗します。つまり、タイプミスは最初の LLM 呼び出し時ではなく、起動時に検出されます。

**デフォルト値は「欠落」に対してのみ適用され、「不正な値」には適用されません。** LLM が提供したパラメータの型変換に失敗した場合（例：`int` に対して `"banana"` が渡された場合）、変換エラーは通常どおり伝播します。デフォルト値がフォールバックとして使用されることは*ありません*。

**デフォルト値は呼び出しのたびに再解析されるため、** 可変なデフォルトの `List` / `Map` / POJO を変更するツールが後続の呼び出しに影響を与えることはありません。









```java
@Tool
void process(@P(defaultValue = "[\"a\",\"b\"]") List<String> tags) {
    tags.add("processed"); // safe — next invocation still receives ["a","b"]
}
```

**制限**（登録時に `IllegalConfigurationException` で拒否されます）：

- `defaultValue` は `Optional<T>` と組み合わせられません — `Optional` はすでに
  「欠落」をエンコードしています。どちらか一方のメカニズムを選択してください。
- `defaultValue` は LangChain4j が注入するパラメータ（`@ToolMemoryId`、
  `InvocationContext` など）には設定できません — これらは LLM から提供されるものではないためです。

#### ポリモーフィックなツールパラメータ {#polymorphic-tool-parameters}

ツールパラメータはポリモーフィック型にできます — つまり、具体的なサブタイプが
呼び出し時に LLM によって決定される基本型です。sealed インターフェースと sealed クラスは
アノテーションなしで機能します。通常の抽象クラスとインターフェースは、Jackson の
`@JsonSubTypes` を使用してサブタイプを宣言する必要があります。
LLM に送信されるスキーマには、許可されたサブタイプの `anyOf` が含まれ、それぞれに
判別子プロパティ（デフォルトは `"type"`）があり、LLM が生成する具体的な
型を伝えられるようになっています。LangChain4j はツールメソッドを呼び出す前に、LLM のパラメータを正しいサブタイプに逆シリアル化します。

これは、パラメータとしてのポリモーフィック型、ポリモーフィック型の `List<T>` / `Set<T>`、
および別の POJO パラメータ内にネストされたポリモーフィック型に対して機能します。

**sealed インターフェースとクラス — アノテーション不要：**


```java
sealed interface Animal permits Dog, Cat {}

record Dog(String name, String breed) implements Animal {}

record Cat(String name, boolean indoor) implements Animal {}

class AnimalRegistry {

    @Tool("Registers a single animal")
    void registerAnimal(Animal animal) { /* dispatched to Dog or Cat */ }

    @Tool("Registers a batch of animals")
    void registerAnimals(List<Animal> animals) { /* mixed Dog / Cat */ }

    @Tool("Registers an owner with their pet")
    void registerOwner(Owner owner) { /* Owner.pet is dispatched */ }
}

record Owner(String name, Animal pet) {}
```

**Jackson `@JsonSubTypes` / `@JsonTypeInfo`** もサポートされており、オンライン上の
名前を Java クラス名から切り離すことができます：

```java
@JsonTypeInfo(use = JsonTypeInfo.Id.NAME, property = "kind")
@JsonSubTypes({
    @JsonSubTypes.Type(value = Square.class, name = "square"),
    @JsonSubTypes.Type(value = Circle.class, name = "circle")
})
interface Shape {}

class ShapeRegistry {

    @Tool("Registers a shape")
    void registerShape(Shape shape) { /* dispatched to Square or Circle */ }
}
```

サポートされている`@JsonTypeInfo`オプションのセット、判別子名の解決順序、
`defaultImpl`の動作、`visible`フラグ、およびフィールド衝突の検出については、
構造化出力の[ポリモーフィック型](/tutorials/structured-outputs#polymorphic-types)で
詳しく説明されています。これらはツールパラメータにも同様に適用されます。

#### 再帰的パラメータ {#recursive-parameters}

再帰的パラメータ（例：`Set<Person> children`フィールドを持つ`Person`クラス）は、
現在OpenAIでのみサポートされています。

### ツールメソッドの戻り値の型 {#tool-method-return-types}
`@Tool`でアノテーションされたメソッドは、`void`を含む任意の型を返すことができます。
メソッドの戻り値の型が`void`の場合、メソッドが正常に戻れば「Success」という文字列がLLMに送信されます。

メソッドの戻り値の型が`String`の場合、戻り値は変換なしでそのままLLMに送信されます。

その他の戻り値の型の場合、戻り値はLLMに送信される前にJSON文字列に変換されます。

#### 画像およびマルチモーダルコンテンツの返却 {#returning-images-and-multimodal-content}

ツールは画像やその他のテキスト以外のコンテンツも返すことができます。ツールが以下の型のいずれかを返す場合、
結果はJSONテキストにシリアライズされる代わりに、マルチモーダルコンテンツ（例：画像）としてLLMに送信されます：

- `Image` — 単一の画像として送信
- `ImageContent` — 単一の画像コンテンツとして送信
- `Content` — 単一のコンテンツ要素として送信（例：`TextContent`、`ImageContent`）
- `List<Content>` — 複数のコンテンツ要素として送信
- `Content[]` — 複数のコンテンツ要素として送信

例えば、写真を撮って画像を返すツールは次のようになります：
```java
@Tool("Takes a photo and returns it")
Image takePhoto() {
    byte[] imageBytes = camera.capture();
    return Image.builder()
            .base64Data(Base64.getEncoder().encodeToString(imageBytes))
            .mimeType("image/png")
            .build();
}
```

またはテキストと画像を返すツール：
```java
@Tool("Takes a photo and returns it with a description")
List<Content> takePhoto() {
    Image image = camera.capture();
    return List.of(
            TextContent.from("Photo taken at " + LocalDateTime.now()),
            ImageContent.from(image)
    );
}
```

:::note
すべての LLM プロバイダーがマルチモーダルなツール結果をサポートしているわけではありません。

現在、ツール結果内の画像をサポートしているプロバイダーには、Anthropic、Amazon Bedrock、Google AI Gemini が含まれます。
ツールが非テキストコンテンツを返す場合、他のプロバイダーは `UnsupportedFeatureException` をスローします。
:::

### AI サービスを他の AI サービスのツールとして使用する {#ai-services-as-tools-for-other-ai-services}

AI サービスは、他の AI サービスのツールとしても使用できます。これは、多くのエージェントのユースケースで役立ちます。ある AI サービスが、特定のタスクを実行するために、より専門的な別の AI サービスの支援を要求できるからです。例えば、以下の AI サービスを定義した場合を考えてみましょう。
```java
    interface RouterAgent {

        @dev.langchain4j.service.UserMessage("""
            Analyze the following user request and categorize it as 'legal', 'medical' or 'technical',
            then forward the request as it is to the corresponding expert provided as a tool.
            Finally return the answer that you received from the expert without any modification.

            The user request is: '{{it}}'.
            """)
        String askToExpert(String request);
    }

    interface MedicalExpert {

        @dev.langchain4j.service.UserMessage("""
            You are a medical expert.
            Analyze the following user request under a medical point of view and provide the best possible answer.
            The user request is {{it}}.
            """)
        @Tool("A medical expert")
        String medicalRequest(String request);
    }

    interface LegalExpert {

        @dev.langchain4j.service.UserMessage("""
            You are a legal expert.
            Analyze the following user request under a legal point of view and provide the best possible answer.
            The user request is {{it}}.
            """)
        @Tool("A legal expert")
        String legalRequest(String request);
    }

    interface TechnicalExpert {

        @dev.langchain4j.service.UserMessage("""
            You are a technical expert.
            Analyze the following user request under a technical point of view and provide the best possible answer.
            The user request is {{it}}.
            """)
        @Tool("A technical expert")
        String technicalRequest(String request);
    }
```

`RouterAgent` は、ユーザーのリクエストをそのうちの1つにルーティングするために、他の3つの特定分野の専門家AIサービスをツールとして使用するように設定できます。

```java
MedicalExpert medicalExpert = AiServices.builder(MedicalExpert.class)
        .chatModel(model)
        .build();
LegalExpert legalExpert = AiServices.builder(LegalExpert.class)
        .chatModel(model)
        .build();
TechnicalExpert technicalExpert = AiServices.builder(TechnicalExpert.class)
        .chatModel(model)
        .build();

RouterAgent routerAgent = AiServices.builder(RouterAgent.class)
        .chatModel(model)
        .tools(medicalExpert, legalExpert, technicalExpert)
        .build();

routerAgent.askToExpert("I broke my leg what should I do");
```

:::note
AI サービスを他の AI サービスのツールとして使用することは、複雑なエージェントシステムを構築するための強力な機能です。ただし、この方法には注意すべき関連する欠点もいくつかあります：
- この実装では、LLM がユーザーのリクエストをツール呼び出しとしてそのままコピー＆ペーストする必要があり、これはエラーが発生しやすい操作となる可能性があります。
- 別の LLM をツールとして呼び出す LLM は、（他のツール呼び出しと同様に）その応答を再処理する必要があり、時間と消費されるトークンの点で無駄な計算となる可能性があります。
- ツールとして機能するエージェントは完全に分離された AI サービスであり、それを呼び出すエージェントのチャットメモリにアクセスできないため、チャットメモリを使用してより情報に基づいた回答を提供することはできません。
:::


### `@Tool` {#tool}

`@Tool` アノテーションが付けられ、AI サービスの構築時に*明示的に*指定された Java メソッドは、すべて LLM によって実行できます：
```java
interface MathGenius {
    
    String ask(String question);
}

class Calculator {
    
    @Tool
    double add(int a, int b) {
        return a + b;
    }

    @Tool
    double squareRoot(double x) {
        return Math.sqrt(x);
    }
}

MathGenius mathGenius = AiServices.builder(MathGenius.class)
    .chatModel(model)
    .tools(new Calculator())
    .build();

String answer = mathGenius.ask("What is the square root of 475695037565?");

System.out.println(answer); // The square root of 475695037565 is 689706.486532.
```

`ask` メソッドを呼び出すと、前述の章で説明したように、LLM との間で 2 回のやり取りが発生します。
これらのやり取りの間に、`squareRoot` メソッドが自動的に呼び出されます。

`@Tool` アノテーションには、次のフィールドがあります：
- `name`：ツール名。指定しない場合、メソッド名がツール名として使用されます。
- `description`：ツールの説明。
- `value`：`description` のエイリアスで、`@Tool("...")` という短縮形に便利です。
  どちらか一方だけを使用してください。両方を設定すると、AI Service の作成時に `IllegalArgumentException` が発生します。
- `returnBehavior`：詳細は[こちら](/tutorials/tools#returning-immediately-the-result-of-a-tool-execution-request)を参照してください。
- `requiresApproval`：`true` の場合、ツールの各呼び出しは実行前に、たとえばユーザーによる承認が必要です。
  [ツール承認](/tutorials/tool-approval)を参照してください。`AiServices` で構築した AI Service では強制されますが、
  Quarkus 拡張はまだ対応しておらず、このようなツールも承認なしで実行します。
- `hints`：ツールが何をするかについての安全側の主張。`ToolHint.READ_ONLY`（ツールは読み取りのみを行う）、
  `ToolHint.NON_DESTRUCTIVE`（データの追加のみを行う）、`ToolHint.CLOSED_WORLD`（外部の世界に到達しない）などがあります。
  `ToolCallPolicy.requireApprovalForSideEffects()` のような[ツール呼び出しポリシー](/tutorials/tool-approval#approval-by-what-a-tool-does-tool-hints)が、
  どの呼び出しを承認なしで実行するかを判断するためにこれを使います。ヒントのないツールは最悪のケースとして扱われます。
  これは `requiresApproval` とは逆向きです。`requiresApproval` は承認が必要なツールをマークし、ヒントは安全なツールをマークします。
  そのようなポリシーがなければ、ヒントは何も変えません。ヒントは LLM には送られません。
- `metadata`：LLM プロバイダー固有のツールメタデータエントリを含む有効な JSON 文字列。

デフォルトでは LLM プロバイダーに送信されず、`ChatModel` を作成する際に、どのメタデータキーを送信するかを明示的に指定する必要があります。
現在、ツールメタデータは `langchain4j-anthropic` モジュールのみでサポートされています。

ツールによっては、説明がなくても LLM が十分に理解できる場合もありますが
（例：`add(a, b)` は明らかです）、
通常は、明確で意味のある名前と説明を提供するのが最善です。

そうすることで、LLM は特定のツールを呼び出すかどうか、またどのように呼び出すかを決定するための情報をより多く得られます。

### 継承とツールの発見 {#inheritance-and-tool-discovery}

AI Service にツールオブジェクトを渡すと、LangChain4j はオブジェクトのクラス、そのすべてのスーパークラス（`Object` は除く）、および実装されたインターフェースの `default` メソッドと `static` メソッドから `@Tool` メソッドを発見します。
```java
class BaseMathTools {

    @Tool("Calculates the sum of two numbers")
    int sum(int a, int b) {
        return a + b;
    }
}

class AdvancedMathTools extends BaseMathTools {

    @Tool("Calculates the product of two numbers")
    int multiply(int a, int b) {
        return a * b;
    }
}

Assistant assistant = AiServices.builder(Assistant.class)
    .chatModel(model)
    .tools(new AdvancedMathTools()) // both "sum" and "multiply" are available
    .build();
```

子クラスは親クラスの `@Tool` メソッドをオーバーライドできます。この場合、子クラスのバージョン（その `@Tool` アノテーションを含む）のみが使用されます：

```java
class ParentTools {

    @Tool("Returns the greeting")
    String greet(String name) {
        return "Hello, " + name;
    }
}

class ChildTools extends ParentTools {

    @Override
    @Tool(name = "greet_formal", description = "Returns a formal greeting")
    String greet(String name) {
        return "Good day, " + name;
    }
}
```

ここで、LLM は `greet_formal` という名前で、「正式な挨拶を返す」と説明された単一のツールを参照します。

メソッドが、アノテーションを繰り返さずに `@Tool` アノテーション付きのメソッドをオーバーライドまたは実装している場合も、そのメソッドはツールになります。
ツールをインターフェースで宣言し、別の場所で実装する場合に便利です：

```java
interface WeatherTools {

    @Tool("Returns the weather in the given city")
    String weather(String city);
}

class OpenMeteoWeatherTools implements WeatherTools {

    @Override
    public String weather(String city) {
        return ...;
    }
}

Assistant assistant = AiServices.builder(Assistant.class)
    .chatModel(model)
    .tools(new OpenMeteoWeatherTools()) // "weather" is available, described as declared in the interface
    .build();
```

LLM には、オーバーライドされたメソッドの `@Tool` アノテーションが見えます。ただし、オーバーライドするメソッドが独自のアノテーションを宣言している場合は、そちらが使われます。

これは、ツールオブジェクトがプロキシでラップされている場合にもツールが機能する仕組みでもあります。
たとえば、`@Aspect`、`@Transactional`、`@Async` が適用された Spring bean などです。
このようなプロキシはツールメソッドをオーバーライドする生成されたサブクラスであり、Java はメソッドのアノテーションを
オーバーライドするメソッドにコピーしないため、アノテーションはプロキシされるクラスから検索されます。
ツールはプロキシ経由で呼び出されるため、インターセプターやアスペクトも引き続き実行されます。

サブクラスが親メソッドと同じ名前だが異なるパラメータを持つメソッドを宣言する場合（オーバーライドではなくオーバーロード）、両方のメソッドが検出されます。ツール名は一意である必要があり、デフォルトではメソッド名になるため、少なくとも一方に明示的な名前を付ける必要があります。

```java
class ParentTools {

    @Tool(name = "process_text", description = "Processes a text input")
    String process(String input) {
        return input.toUpperCase();
    }
}

class ChildTools extends ParentTools {

    @Tool(name = "process_number", description = "Processes a numeric input")
    int process(int input) {
        return input * 2;
    }
}
```

両方のメソッドが同じツール名に解決される場合、AIサービスの作成時に`IllegalArgumentException`がスローされます。

### `@P` {#p}

メソッドのパラメータには、任意で`@P`を付与できます。

`@P`アノテーションには、以下の任意フィールドがあります：

- `name`：LLMから見えるパラメータ名。指定しない場合、実際のメソッドパラメータ名が使用されます。
- `description`：パラメータの説明（`value`のエイリアス）。デフォルトは空です。
- `value`：パラメータの説明（`description`のエイリアス）。デフォルトは空です。
- `required`：パラメータが必須かどうか。デフォルトは`true`です。

#### パラメータ名 {#parameter-name}

`name`属性は、LLMが参照するパラメータ名を上書きします。
`name`を設定すると便利なケースは2つあります：

1. **`-parameters` javacオプションがない場合。**
   `-parameters` javacオプションがないと、Javaリフレクションは`arg0`、`arg1`などの汎用的な名前を返します。
   パラメータの意味が失われ、LLMを混乱させる可能性があります。
   `name`を設定することで、意味のある名前を復元できます。
   QuarkusやSpringなどのフレームワークはデフォルトで`-parameters`を有効にするため、
   実際のメソッドパラメータ名が保持され、これらのフレームワークを使用する場合は通常`name`を設定する必要はありません。

2. **LLM用のカスタム名。**
   開発者がソースコードで使用しているパラメータ名とは異なる名前をLLMに表示したい場合
   （たとえば、特定のAPI契約に合わせる場合や、より説明的な名前を提供する場合）。

#### パラメータの説明 {#parameter-description}

`description`と`value`は相互に置き換え可能です。どちらもLLMが参照するパラメータの説明を設定します。
説明のみが必要な場合は、短縮形の`value`形式を使用します：
```java
@Tool
void getWeather(@P("The city name") String city) { ... }
```

名前と説明の両方が必要な場合は、名前付き属性を使用します。
```java
@Tool
void getWeather(@P(name = "city", description = "The city name") String city) { ... }
```

### `@Description` {#description}

クラスとフィールドの説明は、`@Description` アノテーションを使用して指定できます：
```java
@Description("Query to execute")
class Query {

  @Description("Fields to select")
  private List<String> select;

  @Description("Conditions to filter on")
  private List<Condition> where;
}

@Tool
Result executeQuery(Query query) {
  ...
}
```

:::note
`enum` 値に付与された `@Description` は **_効果がなく_**、生成される JSON スキーマには **_含まれない_** ことに注意してください：
```java
enum Priority {

    @Description("Critical issues such as payment gateway failures or security breaches.") // this is ignored
    CRITICAL,
    
    @Description("High-priority issues like major feature malfunctions or widespread outages.") // this is ignored
    HIGH,
    
    @Description("Low-priority issues such as minor bugs or cosmetic problems.") // this is ignored
    LOW
}
```
:::

### `InvocationParameters` {#invocationparameters}
AI Service を呼び出す際にツールへ追加データを渡したい場合は、
`InvocationParameters` を使用できます：
```java

interface Assistant {
    String chat(@UserMessage String userMessage, InvocationParameters parameters);
}

class Tools {
    @Tool
    String getWeather(String city, InvocationParameters parameters) {
        String userId = parameters.get("userId");
        UserPreferences preferences = getUserPreferences(userId);
        return weatherService.getWeather(city, preferences.temperatureUnits());
    }
}

InvocationParameters parameters = InvocationParameters.from(Map.of("userId", "12345"));
String response = assistant.chat("What is the weather in London?", parameters);
```

この場合、LLM はこれらのパラメータを認識しません。
それらは LangChain4j とユーザーコードにのみ表示されます。

`InvocationParameters` は、他の AI Service コンポーネントでもアクセスできます。例：
- [`ToolProvider`](/tutorials/tools#specifying-tools-dynamically)：`ToolProviderRequest` 内
- [`ToolArgumentsErrorHandler`](/tutorials/tools#handling-tool-arguments-errors)
および [`ToolExecutionErrorHandler`](https://docs.langchain4j.dev/tutorials/tools#handling-tool-execution-errors)：
`ToolErrorContext` 内
- [RAG コンポーネント](/tutorials/rag/)：`Query` -> `Metadata` 内

パラメータは、可変でスレッドセーフな `Map` に格納されます。

データは、AI Service の単一呼び出し中に、`InvocationParameters` を介して
AI Service コンポーネント間で受け渡しできます（例：あるツールから別のツールへ、または RAG コンポーネントからツールへ）。

### `InvocationContext` {#invocationcontext}

`InvocationParameters` と同様に、`@Tool` アノテーションが付いたメソッドは
`InvocationContext` パラメータを受け入れて、AI Service 呼び出しに関する情報に
アクセスできます。


```java
class Tools {
    @Tool
    String getWeather(String city, InvocationContext context) {
        UUID invocationId = context.invocationId();
        String aiServiceInterfaceName = context.interfaceName();
        ...
    }
}
```

この場合、LLM はこれらのパラメータを認識しません。
それらは LangChain4j とユーザーコードにのみ表示されます。

ツールが別の AI Service を呼び出す場合、その内側の呼び出しの `InvocationContext` は、
`parentInvocationId()` から呼び出し元の呼び出しの `invocationId` を返します。
[ネストされた呼び出しのリンク](/tutorials/observability#linking-nested-invocations)を参照してください。

### `@ToolMemoryId` {#toolmemoryid}

AI Service メソッドに `@MemoryId` アノテーションが付いたパラメータがある場合、
`@Tool` メソッドのパラメータにも `@ToolMemoryId` アノテーションを付けることができます：
```java
interface Assistant{
    String chat(@UserMessage String userMessage, @MemoryId memoryId);
}

class Tools {
    @Tool
    String addCalendarEvent(CalendarEvent event, @ToolMemoryId memoryId) {
        ...
    }
}

String answer = assistant.chat("Tomorrow I will have a meeting with Klaus at 14:00", "12345");
```

AI Service メソッドに提供された値は、自動的に `@Tool` メソッドへ渡されます。
複数のユーザーがいる場合や、ユーザーごとに複数のチャット/メモリがある場合に、
`@Tool` メソッド内でそれらを区別したい場合に、この機能は役立ちます。

### ツールの並行実行 {#executing-tools-concurrently}

デフォルトでは、LLM が一度に**_複数の_**ツールを呼び出す場合（並列ツール呼び出しとも呼ばれます）、
AI Service はそれらを順次実行します。ツールを並行して実行したい場合は、
AI Service の構築時に `executeToolsConcurrently()` または `executeToolsConcurrently(Executor)` を呼び出します。
これらのオプションのいずれかを有効にすると、ツールは並行して実行され（1つの例外があります——下記参照）、
デフォルトまたは指定された `Executor` が使用されます。

#### `ChatModel` を使用する場合： {#when-using-chatmodel}

- LLM が複数のツールを呼び出すと、それらは `Executor` を使用して別々のスレッドで並行実行されます。
- LLM が単一のツールを呼び出す場合、それは同じ（呼び出し元）スレッドで実行され、
リソースの無駄を避けるために `Executor` は**_使用されません_**。

#### `StreamingChatModel` を使用する場合： {#when-using-streamingchatmodel}

- LLM が複数のツールを呼び出すと、それらは `Executor` を使用して別々のスレッドで並行実行されます。
各ツールは、他のツールや応答ストリーミングの完了を待たずに実行されます。次のツール呼び出しについて `StreamingChatResponseHandler.onCompleteToolCall(CompleteToolCall)` が呼ばれた時点で前の呼び出しを実行し、最後の呼び出しは応答が完了してから実行します。最後の呼び出しは、それまで出力トークン上限で切れる可能性があるためです（[出力トークン上限による応答の切断](#responses-cut-off-by-the-output-token-limit)を参照）。
- LLM が単一のツールを呼び出す場合、それは `Executor` を使用して別々のスレッドで実行されます。
この時点では LLM がいくつのツールを呼び出すかまだ不明なため、
同じスレッド内で実行することはできません。

`Executor` がツール呼び出しを拒否した場合（キューが満杯またはシャットダウン済みなどの理由で
`RejectedExecutionException` をスローした場合）、その呼び出しは失敗したツール呼び出しとして扱われます。
同じ応答内の他のツール呼び出しは、拒否された呼び出しより後に LLM が要求したものも含めて実行されます。
AI Service はすべての完了を待ち、拒否されたものを含む各呼び出しについて `ToolExecutedEvent`
（[可観測性](/tutorials/observability)を参照）を発行してから、`RejectedExecutionException` で失敗します。
拒否された呼び出しより前に要求されたツールが、呼び出しを終了させるエラーで失敗していた場合は、
代わりにそのエラーで失敗します。[補償ツールアクション](#compensating-tool-actions)が有効なら、
拒否後に実行されたものも含め、成功したツール呼び出しは AI Service が失敗する前にロールバックされます。

### 実行済みツールへのアクセス {#accessing-executed-tools}
AI Service の呼び出し中に実行されたツールにアクセスしたい場合は、
戻り値の型を `Result` クラスでラップするだけで簡単に実現できます。
```java
interface Assistant {

    Result<String> chat(String userMessage);
}

Result<String> result = assistant.chat("Cancel my booking 123-456");

String answer = result.content();
List<ToolExecution> toolExecutions = result.toolExecutions();

ToolExecution toolExecution = toolExecutions.get(0);
ToolExecutionRequest request = toolExecution.request();
String result = toolExecution.result(); // tool execution result as text
List<Content> resultContents = toolExecution.resultContents(); // tool execution result as content list (may include images)
Object resultObject = toolExecution.resultObject(); // actual value returned by the tool
Map<String, Object> attributes = toolExecution.attributes(); // attributes of the tool execution result, see below
```

ストリーミングモードでは、`onToolExecuted` コールバックを指定することで実現できます。
```java
interface Assistant {

    TokenStream chat(String message);
}

TokenStream tokenStream = assistant.chat("Cancel my booking");

tokenStream
    .onToolExecuted((ToolExecution toolExecution) -> System.out.println(toolExecution))
    .onPartialResponse(...)
    .onCompleteResponse(...)
    .onError(...)
    .start();
```

### ツール結果の属性 {#tool-result-attributes}

ツールの実行結果は属性を持つことができます。属性は LLM に送信され**ない** `Map<String, Object>` です。
属性は、アプリケーションだけが必要とするデータ、たとえばツールが作成したレコードの ID や、
UI がレンダリングすべきウィジェットなどに役立ちます。

属性は、カスタムの `ToolExecutor` で設定できます：
```java
ToolExecutor toolExecutor = (toolExecutionRequest, context) -> ToolExecutionResult.builder()
        .resultText("Sunny, 22 degrees") // sent to the LLM
        .attributes(Map.of("widget", weatherWidget)) // not sent to the LLM
        .build();
```
[MCP](/tutorials/mcp) ツールの場合、属性はツール呼び出し応答の `_meta` フィールドに由来します。
これらについては、ツールプロバイダーを
[`returnToolResultAttributes(true)`](/tutorials/mcp#mcp-tool-result-metadata) で構成する必要があります。

属性は `ToolExecution` から読み取れます（上記の[実行済みツールへのアクセス](#accessing-executed-tools)を参照）。
また、`ToolExecutionResultMessage.attributes()` にも伝播されるため、
メッセージとともに [`ChatMemory`](/tutorials/chat-memory) に保存されます。

[ツール出力ガードレール](/tutorials/tool-guardrails#tool-output-guardrails)がツール結果を書き換えた場合、
属性は保持されますが、元の結果に属する生の `ToolExecution.resultObject()` は破棄されます。
このとき `ToolExecution.isResultReplaced()` は `true` を返すため、破棄されたオブジェクトと、
ツールがもともと `null` を返した場合を区別できます。

:::note
メッセージを永続化する `ChatMemoryStore` を使用する場合、メッセージは JSON にシリアライズされます。
すべての属性値が JSON にシリアライズでき、デシリアライズ後も有用であることを確認してください：
- シリアライズできない値（たとえば `InputStream`）は、ストア操作全体を失敗させます。
- 値はプレーンな JSON 型としてデシリアライズされるため、属性として保存されたカスタムオブジェクトは
`Map` として戻ってきて、元の型にキャストできなくなります。

属性はすべてのメッセージについても保存されるため、会話が永続化される場合は、そこに大きな値を入れないようにしてください。
:::

### ツールをガードする {#guarding-tools}

[ツールガードレール](/tutorials/tool-guardrails)は、ツール実行前に呼び出しの引数を検証または書き換え
（`ToolInputGuardrail`）、LLM が見る前に結果を検証または書き換えます（`ToolOutputGuardrail`）。
ツール結果を通じた[間接プロンプトインジェクション](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
から保護し、`@Tool` メソッド、プログラムツール、`ToolProvider` ツール、
[MCP](/tutorials/mcp#guarding-mcp-tools) ツールに同様に適用されます：

```java
class WebTools {

    @Tool(name = "fetch_page", description = "Fetches a web page")
    @ToolOutputGuardrails(InjectionOutputGuardrail.class)
    String fetchPage(@P(name = "url", description = "The URL of the page") String url) {
        return "<html>...</html>"; // fetch the page here
    }
}
```

### ツール呼び出しを承認する {#approving-tool-calls}

[ツール承認](/tutorials/tool-approval)により、アプリケーションはツール呼び出しの実行前に、
実行を許可するか、禁止するか、またはユーザーなどによる承認を先に必要とするかを決定できます。
ツールを `@Tool(requiresApproval = true)` でマークするか、`ToolCallPolicy` を設定します。
承認が必要な呼び出しは、AI Service に自動ツール呼び出し承認者（`ToolCallApprover`）があれば、
まず自動で承認または拒否できます。アプリケーションに残された呼び出しについては、
AI Service が一時停止して承認対象を返し、アプリケーションが回答とともに再開します。

### プログラムによるツールの指定 {#specifying-tools-programmatically}

AI Services を使用する際、ツールをプログラム的に指定することもできます。
この方法は、ツールをデータベースや設定ファイルなどの外部ソースから読み込むことができるため、非常に柔軟性が高くなります。

ツール名、説明、パラメータ名と説明は、
すべて `ToolSpecification` を通じて設定できます。

```java
ToolSpecification toolSpecification = ToolSpecification.builder()
        .name("get_booking_details")
        .description("Returns booking details")
        .parameters(JsonObjectSchema.builder()
                .properties(Map.of(
                        "bookingNumber", JsonStringSchema.builder()
                                .description("Booking number in B-12345 format")
                                .build()
                ))
                .build())
        .build();
```

各 `ToolSpecification` には、LLM が生成したツール実行リクエストを処理するための `ToolExecutor` 実装を提供する必要があります。

```java
ToolExecutor toolExecutor = (toolExecutionRequest, memoryId) -> {
    Map<String, Object> arguments = fromJson(toolExecutionRequest.arguments());
    String bookingNumber = arguments.get("bookingNumber").toString();
    Booking booking = getBooking(bookingNumber);
    return booking.toString();
};
```

LangChain4j は `DefaultToolExecutor` も提供しており、Java オブジェクト上のメソッドを自動的に呼び出し、パラメータのマッピングを処理できます。

```java
class BookingTools {
    String getBookingDetails(String bookingNumber) {
        Booking booking = loadBookingFromDatabase(bookingNumber);
        return booking.toString();
    }
}

BookingTools tools = new BookingTools();
Method method = BookingTools.class.getMethod("getBookingDetails", String.class);
ToolExecutor toolExecutor = new DefaultToolExecutor(tools, method);
```

`ToolSpecification`と`ToolExecutor`のペアが1つ以上できたら、
各ペアを`AiServiceTool`でラップし、そのリストをAIサービスに渡します：
```java
AiServiceTool tool = AiServiceTool.builder()
        .toolSpecification(toolSpecification)
        .toolExecutor(toolExecutor)
        .build();

List<AiServiceTool> aiServiceTools = List.of(tool);

Assistant assistant = AiServices.builder(Assistant.class)
    .chatModel(chatModel)
    .tools(aiServiceTools)
    .build();
```

上記のように、渡す前にリストを `List<AiServiceTool>` として宣言してください。呼び出しの中に直接
`.tools(List.of(tool))` と書くとコンパイルできません。`tools(...)` は `@Tool` メソッドを持つ
オブジェクトのコレクションも受け付けるため、呼び出しが曖昧になるからです。

プログラムツールを保護するには、`AiServiceTool` ビルダーで
[ツールガードレール](/tutorials/tool-guardrails#aiservicetool)を設定します：

```java
AiServiceTool tool = AiServiceTool.builder()
        .toolSpecification(toolSpecification)
        .toolExecutor(toolExecutor)
        .toolOutputGuardrails(new InjectionOutputGuardrail())
        .build();
```

プログラムツールの各呼び出しを実行前に承認する必要がある場合は、
`AiServiceTool` ビルダーで `requiresApproval(true)` を設定します。
これは `@Tool(requiresApproval = true)` と同じです（[ツール承認](/tutorials/tool-approval)を参照）：

```java
AiServiceTool tool = AiServiceTool.builder()
        .toolSpecification(toolSpecification)
        .toolExecutor(toolExecutor)
        .requiresApproval(true)
        .build();
```

プログラムツールの[ヒント](/tutorials/tool-approval#approval-by-what-a-tool-does-tool-hints)は、
`@Tool(hints = ...)` と同じく、ビルダーの `hints(...)` で設定します。たとえば `hints(ToolHint.READ_ONLY)` です。

ソースが未設定の場合、プログラムツールの
[`ToolSource`](/tutorials/tool-guardrails#telling-the-tools-apart-toolsource)は executor に依存します。
`DefaultToolExecutor` を使うツールは、クラスのツールメソッド
（executor の `originalMethod()`）を含む `ToolSource.local(...)` を取得します。
それ以外はすべて `ToolSource.programmatic()` となるため、グローバルガードレールでは
`toolName()` で区別します。ローカルメソッドや MCP サーバーを呼ぶプログラムツールには、
`AiServiceTool` ビルダーの `toolSource(...)` で対応するソース
（`ToolSource.local(...)` または `ToolSource.mcp(...)`）を設定できます。
アプリケーション独自のソース種別（例：
`record A2aToolSource(String agentUrl) implements ToolSource {}`）も同様に設定できます
（[ツールを区別する](/tutorials/tool-guardrails#telling-the-tools-apart-toolsource)を参照）。

#### プログラムツールの即時リターンを設定する {#configuring-immediate-return-for-programmatic-tools}

ツールに
[即時リターン動作](/tutorials/tools#returning-immediately-the-result-of-a-tool-execution-request)
を指定する必要がある場合は、`AiServiceTool` ビルダーでその `ReturnBehavior` を設定します。

```java
AiServiceTool bookingTool = AiServiceTool.builder()
        .toolSpecification(bookingToolSpec)
        .toolExecutor(bookingExecutor)
        .returnBehavior(IMMEDIATE)
        .build();

AiServiceTool closeTool = AiServiceTool.builder()
        .toolSpecification(closeToolSpec)
        .toolExecutor(closeExecutor)
        .returnBehavior(IMMEDIATE_IF_LAST)
        .build();

AiServiceTool weatherTool = AiServiceTool.builder()
        .toolSpecification(weatherToolSpec)
        .toolExecutor(weatherExecutor)
        // ReturnBehavior.TO_LLM by default
        .build();

List<AiServiceTool> aiServiceTools = List.of(bookingTool, closeTool, weatherTool);

Assistant assistant = AiServices.builder(Assistant.class)
    .chatModel(chatModel)
    .tools(aiServiceTools)
    .build();
```

### 動的にツールを指定する {#specifying-tools-dynamically}

AI サービスを使用する際、呼び出しごとにツールを動的に指定することもできます。
`ToolProvider` を設定すると、AI サービスを呼び出すたびにそれが呼び出され、
現在 LLM に送信するリクエストに含めるべきツールが提供されます。
`ToolProvider` は `ToolProviderRequest`
（`UserMessage`、チャットメモリ ID、[`InvocationParameters`](/tutorials/tools#invocationparameters) を含む）を受け取り、
現在の AI サービス呼び出しのツールを含む `ToolProviderResult` を返します。

以下は、ユーザーメッセージに「booking」という単語が含まれる場合にのみ `get_booking_details` ツールを追加する例です。
```java
ToolProvider toolProvider = (toolProviderRequest) -> {
    if (toolProviderRequest.userMessage().singleText().contains("booking")) {
        ToolSpecification toolSpecification = ToolSpecification.builder()
            .name("get_booking_details")
            .description("Returns booking details")
            .parameters(JsonObjectSchema.builder()
                .addStringProperty("bookingNumber")
                .build())
            .build();
        return ToolProviderResult.builder()
            .add(toolSpecification, toolExecutor)
            .build();
    } else {
        return null;
    }
};

Assistant assistant = AiServices.builder(Assistant.class)
    .chatModel(model)
    .toolProvider(toolProvider)
    .build();
```

同一AIサービス呼び出し内で、静的に指定されたツール（`@Tool`アノテーションが付与されたメソッドとプログラム的に設定されたツールの両方）と、動的に指定されたツールを混在させることが可能です。
この場合、すべての静的ツールと動的ツールがマージされます。

#### 動的ツールの呼び出しを承認する {#approving-calls-of-dynamic-tools}

動的ツールの各呼び出しを承認待ちにするには（[ツール承認](/tutorials/tool-approval)を参照）、
`requiresApproval(true)` を付けた `AiServiceTool` でラップし、`ToolProviderResult` に追加します：

```java
ToolProvider toolProvider = (toolProviderRequest) -> {
    AiServiceTool sendEmailTool = AiServiceTool.builder()
            .toolSpecification(sendEmailSpec)
            .toolExecutor(sendEmailExecutor)
            .requiresApproval(true)
            .build();
    return ToolProviderResult.builder()
            .add(sendEmailTool)
            .build();
};

Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(model)
        .chatMemory(MessageWindowChatMemory.withMaxMessages(20))
        .toolProvider(toolProvider)
        .toolCallPolicy(ToolCallPolicy.forEachToolCall((call, request) -> ToolCallPolicyDecision.allow()))
        .build();
```

AI Service には、チャットメモリや `Assistant` インターフェースの再開メソッドなど、
ツール承認に必要なものがすべて必要です
（[要件と制限](/tutorials/tool-approval#requirements-and-limitations)を参照）。
ツールプロバイダーのツールは実行時まで判明しないため、AI Service は構築時に承認を要求し得るもの
（承認を要求できるポリシー、自動承認者、または承認必須の自前ツール）がある場合にのみ、
ツール承認向けに構築されます。それ以外では、プロバイダーが承認必須ツールを返した時点で
`IllegalConfigurationException` により失敗します。上記ポリシーはすべての呼び出しを許可するため、
マークされたツールだけが承認待ちになります。名前が分かる場合は
`ToolCallPolicy.requireApprovalFor("sendEmail")` と指定することもできます。

#### 動的ツールの即時返却の設定 {#configuring-immediate-return-for-dynamic-tools}

`ToolProviderResult`を構築する際、`ToolProviderResult.builder()`を使用してツールを
[即時返却](/tutorials/tools#returning-immediately-the-result-of-a-tool-execution-request)
としてマークできます。`add(ToolSpecification, ToolExecutor, ReturnBehavior)`オーバーロードは、
`TO_LLM`、`IMMEDIATE`、`IMMEDIATE_IF_LAST`のいずれかを受け入れます：


```java
ToolProvider toolProvider = (toolProviderRequest) -> {
    return ToolProviderResult.builder()
        .add(bookingToolSpec, bookingExecutor, ReturnBehavior.IMMEDIATE)
        .add(closeToolSpec, closeExecutor, ReturnBehavior.IMMEDIATE_IF_LAST)
        .add(weatherToolSpec, weatherExecutor) // ReturnBehavior.TO_LLM by default
        .build();
};
```

### ツール検索 {#tool-search}

多数のツールを扱う場合、
すべてのツールを毎回のリクエストで送信すると、トークン使用量が大幅に増加し、モデルのパフォーマンスが低下する可能性があります。
この問題に対処するため、LangChain4j はツール検索メカニズムを提供しています。

これにより、ツールを事前に公開するのではなく、LLM 自身が動的にツールを発見できるようになります。

核となるアイデアはシンプルです：
- 最初に、LLM には 1 つ以上の特別なツール検索ツールが公開されます
- LLM はこれらのツールを呼び出して、関連するツールを検索できます
- 関連するツールが見つかると、それらは後続の LLM へのリクエストに含まれます

これにより、スケーラブルでトークン効率が高く、モデル駆動型のツール発見が可能になります。

#### ツール検索の仕組み {#how-tool-search-works}

ツール検索フローは通常、次のようになります：

1. 初期リクエスト：
   - LLM にはツール検索ツールのみが表示されます（完全なツールセットは表示されません）
2. ツール検索
   - LLM がツール検索ツールを呼び出し、必要なツールの種類を説明します
   - ツール検索ストラテジーが、利用可能なツールに対してリクエストを照合します
4. ツールの公開
   - 一致したツールが次の LLM へのリクエストに追加されます
5. ツールの実行
   - LLM は見つかったツールを通常どおり呼び出すことができます

以前に見つかったツールは、複数のツール検索呼び出しにわたって蓄積されます。
LLM がツール検索ツールを呼び出すたびに、
新しく一致したツールが、LLM に表示される既存のツールセットに追加されます（置き換えではなくマージされます）。
つまり、LLM に表示されるツールのリストは時間の経過とともに増加する可能性があります。
見つかったツールは、対応する `ToolExecutionResultMessage` が
`ChatMemory` から削除されるまで、そして少なくとも AI サービス呼び出しの終了までは、LLM に表示されたままになります。

`ChatMemory` が設定されていない場合、見つかったツールは
AI サービス呼び出しの終了時までのみ LLM に表示されたままになります。

#### ToolSearchStrategy {#toolsearchstrategy}

ツール検索は `ToolSearchStrategy` インターフェースを介して実装されます：
```java
@Experimental
public interface ToolSearchStrategy {

    List<ToolSpecification> getToolSearchTools(InvocationContext invocationContext);

    ToolSearchResult search(ToolSearchRequest toolSearchRequest);
}
```

`ToolSearchStrategy` は以下を担当します：
- ツール検索ツールを LLM に公開する
- LLM が生成したツール検索リクエストを実行する
- 一致したツール名を返し、その後解析されて公開される

LangChain4j は現在、すぐに使える実装を3つ提供しています：
- `SimpleToolSearchStrategy` – キーワードベースのマッチング
- `VectorToolSearchStrategy` – 埋め込みを使用したセマンティック検索
- `DecisionModelToolSearchStrategy` – [決定モデル](/tutorials/decision-models#selecting-tools)が、どのツールが検索に一致するかを判断します

詳細はこれらのクラスの Javadoc を参照してください。

カスタム戦略を実装することもできます。

#### AI Services でのツール検索の設定 {#configuring-tool-search-in-ai-services}

ツール検索は AI Service レベルで設定されます：

```java
Assistant assistant = AiServices.builder(Assistant.class)
    .chatModel(chatModel)
    .chatMemory(chatMemory)
    .tools(tools) // tool search works for static tools
    .toolProvider(mcpToolProvider) // tool search works for tools provided dynamically (e.g., MCP)
    .toolSearchStrategy(new SimpleToolSearchStrategy())
    .build();
```

設定が完了すると：
- LLM はすべてのツールを事前に閲覧できなくなります
- ツールの発見は、明示的でモデル駆動型のステップになります
- 特に大規模なツールセットの場合、トークン使用量が削減されます

#### ツール検索を使用するタイミング {#when-to-use-tool-search}

ツール検索は、以下の状況で特に役立ちます：
- 多数のツール（数十個または数百個）がある場合
- ツールがドメイン固有または使用頻度が低い場合
- ツールの利用可能性がコンテキスト、ユーザー、または権限に依存する場合
- LLM に長いリストから推測させるのではなく、必要なツールを推論させたい場合

ツールが少数しかない場合、またはすべてのツールが常に関連する場合は、
通常のアプローチの方が簡単な場合があります。

#### 常時表示のツール {#always-visible-tools}

ツール検索を有効にすると、ツールは通常、ツール検索呼び出しで発見されるまで LLM から隠されます。
ただし、特定のツールを LLM に常に表示したい場合があります。

典型的なユースケース：
- 常にアクセス可能であるべきコアツール
- 検索オーバーヘッドが不要な頻繁に使用されるツール
- ユーティリティツール

LangChain4j は、`ALWAYS_VISIBLE` ツール検索動作を通じてこれをサポートします。

##### 仕組み {#how-it-works}

ツールが `ALWAYS_VISIBLE` とマークされると：
- 最初のリクエストで LLM に公開されます
- ツール検索による発見は不要です
- AI サービス呼び出し全体を通じて表示されたままになります
- 検索可能なツール候補には含まれません

他のすべてのツールは、通常のツール検索フローに従い続けます。

##### `@Tool` アノテーションの使用 {#using-tool-annotation}

`@Tool` アノテーションを使用して、ツールを常時表示としてマークできます：
```java
@Tool(searchBehavior = ALWAYS_VISIBLE)
String getWeather(String city) {
    return weatherService.getWeather(city);
}
```

##### `McpToolProvider` の使用 {#using-mcptoolprovider}

MCP ツール（`McpToolProvider` 経由）を使用する場合、`alwaysVisibleToolNames` で常に表示されるツールを設定できます：

```java
McpToolProvider.builder()
    .mcpClients(mcpClient)
    .alwaysVisibleToolNames("getWeather")
    .build();
```

##### `ToolSpecification` の使用 {#using-toolspecification}

ツールをプログラムで設定する場合、`metadata` を使用してそれらを常に表示するようにマークできます：
```java
ToolSpecification toolSpecification = ToolSpecification.builder()
    .name("getWeather")
    .parameters(JsonObjectSchema.builder()
        .addStringProperty("city")
        .required("city")
        .build())
    .metadata(Map.of(ToolSpecification.METADATA_SEARCH_BEHAVIOR, SearchBehavior.ALWAYS_VISIBLE))
    .build();
```

#### 注意点と制限事項 {#notes-and-limitations}

:::note
ツール検索は、LLMがいつどのようにツールを検索すべきかを理解する能力に依存しています。
この機能の効果は、選択したモデルに大きく依存します。
:::

:::note

ツール検索は現在実験的な機能として位置付けられており、将来のリリースで変更される可能性があります。
:::

:::note
[ツールガードレール](/tutorials/tool-guardrails#which-tools-are-guarded)は他のツールと同様に、
ツール検索ツールの呼び出しと結果を検査します。ただし、見つかったツールの仕様は検査せず、
それらは LLM に見えるツールへ追加されます。
:::

### ツール実行リクエストの結果を即座に返す {#returning-immediately-the-result-of-a-tool-execution-request}

デフォルトでは、ツール実行リクエストの結果はLLMに送り返され、LLMはその結果を使用してさらに再処理を行います。しかし、状況によっては、そのツール実行リクエストによって生成された結果が、すでにAIサービスの呼び出しの期待される結果を表している場合があります。このような場合、ツールがその結果を即座に直接返すように構成し、LLMによる無駄でリソースを消費する再処理をスキップすることが可能です。これは、次の例のように`@Tool`アノテーションの`returnBehavior`フィールドを構成することで実現できます：






```java
class CalculatorWithImmediateReturn {
    
    @Tool(returnBehavior = ReturnBehavior.IMMEDIATE)
    double add(int a, int b) {
        return a + b;
    }
}
```

このように、以下に示す `Assistant` サービスは、

```java
interface Assistant {
    Result<String> chat(String userMessage);
}
```

上記の `CalculatorWithImmediateReturn` ツールを使用するように設定する

```java
Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(model)
        .tools(new CalculatorWithImmediateReturn())
        .build();
```

ツール呼び出しから直接応答を返します。例えば、以下の方法でアシスタントにプロンプトを送ります。

```java
Result<String> result = assistant.chat("How much is 37 plus 87?");
```

`Result` が生成され、その `Result.content() == null` となり、
実際の応答 `124` は `result.toolExecutions()` から取得する必要があります。

即時返却がない場合、LLM は `add` ツール実行要求の結果を再処理する必要があり、
`The result of adding 37 and 87 is 124.` のような応答を返すことになります。

`ChatMemory` を設定した AI Service では、戻り値の型にかかわらず、ツール実行要求と結果が通常のツールと同様にメモリへ保存されます。LLM を再度呼ばないため、最後の `AiMessage` は保存されません。同じメモリを使う後続の呼び出しでは保存した結果が LLM に渡され、トークン数に計上されます。したがって即時返却は機密データを LLM から隠す手段にはなりません。

即時返却では LLM が検査対象の最終回答を生成していないため、出力ガードレール
（`@OutputGuardrails`）は実行されません。[ツールガードレール](/tutorials/tool-guardrails)は実行されます。
ガード後の結果が `Result` に入り、ツール入力または出力ガードレールが拒否した呼び出しは即時返却されず、
失敗メッセージが LLM に渡されます。

:::note
モデルのデフォルトリクエストパラメータ、または AI Service メソッドの `ChatRequestParameters` で
`ToolChoice.REQUIRED` を設定すると、そのツール選択は AI Service 呼び出しのすべてのリクエストに適用され、
ツール呼び出しの後に続くリクエストにも適用されます。すると LLM は各ツール呼び出しの後に再びツールを
呼ぶことを強制され、`maxToolCallingRoundTrips` を超えて呼び出しが失敗するまで続きます。
そのような AI Service には、追加リクエストなしで呼び出しを終える即時返却ツールか、
リクエストにツール結果がある時点でツール選択を `AUTO` にする
[`chatRequestTransformer`](/tutorials/ai-services#programmatic-chatrequest-rewriting)
が必要です。
:::

#### 非 `Result` の AI Service メソッド戻り値型 {#non-result-ai-service-method-return-types}

AI Service メソッドのシグネチャが `Result` 型を返さない場合、即時ツール呼び出しが存在する際に、
チャットメソッド呼び出しは成功する場合も失敗する場合もあり、その規則は以下の通りです：

* AI Service メソッドの戻り値型が void の場合、リクエストは成功します。
* 非即時ツール呼び出しがある場合（最後の `IMMEDIATE_IF_LAST` ツールの前に `TO_LLM` ツールがある場合）、リクエストは `IllegalConfigurationException` で失敗します。
* すべてのツール実行結果が null（または void）であり、戻り値型がプリミティブ型でない場合、リクエストは成功し、戻り値は `null` になります。
* 非 null のツール実行結果がちょうど 1 つあり、その結果が戻り値型に解決可能な場合、リクエストは成功し、そのツール結果を返します。
* 非 null のツール実行結果が複数ある場合、リクエストは `IllegalConfigurationException` で失敗します。
* ツール実行結果が 1 つあり、それが戻り値型に解決できない場合、リクエストは `IllegalConfigurationException` で失敗します。

これらの規則は、ループを終了させた LLM 応答のツール呼び出し、つまり
[即時返却ルール](#immediate-return-rule-with-multiple-tool-calls-in-a-single-response)
が適用された応答についてのものです。結果が LLM に送られた、それより前の LLM 応答のツール呼び出しは
数えません。LLM は通常のツールで何かを調べてから、メソッドが返す値を持つ即時ツールを呼べます。
`Result` はすべての LLM 応答のツール実行を列挙します。

これらの規則でリクエストが失敗するかどうかは、その応答で LLM が呼んだツールに依存し、
それらが実行されて初めて分かります。ツールが失敗すると即時返却ではなく LLM が結果を処理します。
その時点でツールは実行済みで、結果は `ChatMemory` にあるため、会話は続けられます。
LLM が `IMMEDIATE_IF_LAST` のツールを通常のツールと一緒に呼べる場合や、値を返す即時ツールを
複数呼べる場合は、こうした制限のない `Result` を戻り値型にしてください。

ここでいうツール実行結果は `@Tool` メソッドが返した Java オブジェクト
（`ToolExecution.resultObject()`）であり、LLM が見るテキストではありません。
プログラム式 `ToolExecutor` や MCP ツールには通常そのようなオブジェクトがなく、結果は `null` とみなされます。
[ツール出力ガードレール](/tutorials/tool-guardrails#tool-output-guardrails)が結果を書き換えると、
オブジェクトは破棄されます。その場合 `String` メソッドは書き換え後の結果テキストを受け取り、
その他の戻り値型は `IllegalConfigurationException` で失敗します。
このような結果のテキストまたはコンテンツを取得するには `Result` を返してください。

#### 単一応答内の複数ツール呼び出しにおける即時返却ルール {#immediate-return-rule-with-multiple-tool-calls-in-a-single-response}

LLM が単一の応答で複数のツール呼び出しを返す場合、
ループは以下の**2 つ**の条件が両方とも満たされた場合にのみ即時返却されます（結果を LLM に送り返さない）：

1. **ツールエラーがないこと。** いずれかのツール呼び出しでエラーが発生すると、LLM が次のラウンドでエラーに反応できるよう、強制的に再処理されます。
2. 応答内のツールが**すべて** `IMMEDIATE` である（`TO_LLM` ツールが混在していない）**か**、最後のツールが `IMMEDIATE_IF_LAST` である（次のセクションを参照）こと。

例（ツールは LLM が単一の応答で返した順にリストされています。
`(err)` は実行中にエラーが発生したツールを示します）：

| 応答内のツール呼び出し                     | 結果            | 理由                                                          |
|------------------------------------------------|--------------------|--------------------------------------------------------------|
| `[IMMEDIATE]`                                  | 即時返却 | 唯一のツールが `IMMEDIATE` である                                     |
| `[IMMEDIATE, IMMEDIATE]`                       | 即時返却 | すべてのツールが `IMMEDIATE`/`IMMEDIATE_IF_LAST` である                |
| `[IMMEDIATE, TO_LLM]`                          | 再処理          | `TO_LLM` によりすべての即時ルールが無効になる                 |
| `[IMMEDIATE_IF_LAST]`                          | 即時返却 | 最後のツールが `IMMEDIATE_IF_LAST` である                             |
| `[TO_LLM, IMMEDIATE_IF_LAST]`                  | 即時返却 | 最後のツールが `IMMEDIATE_IF_LAST` である                             |
| `[IMMEDIATE_IF_LAST, TO_LLM]`                  | 再処理          | 最後ではない、かつ `TO_LLM` によりすべての即時ルールが無効になる   |
| `[IMMEDIATE, IMMEDIATE_IF_LAST]`               | 即時返却 | 最後のツールが `IMMEDIATE_IF_LAST` である                             |
| `[IMMEDIATE_IF_LAST, IMMEDIATE]`               | 即時返却 | すべてのツールが `IMMEDIATE`/`IMMEDIATE_IF_LAST` である                |
| `[TO_LLM, IMMEDIATE_IF_LAST, IMMEDIATE]`       | 再処理          | 最後ではない、かつ `TO_LLM` によりすべての即時ルールが無効になる   |
| `[IMMEDIATE_IF_LAST(err)]`                     | 再処理          | いずれかのエラーにより即時返却が無効になる                          |
| `[TO_LLM(err), IMMEDIATE_IF_LAST]`             | 再処理          | いずれかのエラーにより即時返却が無効になる                          |

即時返却と再処理の完全なマトリックスは `ReturnBehavior` の Javadoc を参照してください。

#### 操作シーケンスを明示的に終了するツールのための `IMMEDIATE_IF_LAST` {#immediate_if_last-for-tools-that-explicitly-close-an-action-sequence}

`ReturnBehavior.IMMEDIATE_IF_LAST` は、LLM が多段階操作の終了を明示的に示すために使用するツールに適しています。例えば、LLM が一連のクリックやナビゲーションなどの後に追加する
`endExecutionAndGetFinalResult` ツールなどです。

`IMMEDIATE_IF_LAST` がない場合、LLM は通常、実行を終了するために 2 ラウンド必要です：
1 ラウンド目は作業ツール（`TO_LLM`）と終了ツールを混在させ、
2 ラウンド目は LLM がすべての結果を確認した後に終了ツールを単独で呼び出します。ループが即時返却されるのはこの 2 ラウンド目のみです。

`IMMEDIATE_IF_LAST` を使用すると、LLM がそのツールを応答の最後に配置する限り、
ループは即時返却されます——呼び出しごとに LLM のラウンドトリップを 1 回丸ごと節約できます。
```java
class ScreenAutomation {

    @Tool
    String leftMouseClick(int x, int y) { /* ... */ }

    @Tool
    String typeText(String text) { /* ... */ }

    @Tool(returnBehavior = ReturnBehavior.IMMEDIATE_IF_LAST)
    String endExecutionAndGetFinalResult(String summary) { return summary; }
}
```

LLM の応答 `[leftMouseClick, typeText, endExecutionAndGetFinalResult]` の場合、
ループは3つのツールすべてを実行した直後に戻ります。
LLM が終了ツールを最後以外の位置に置いた場合
（例: `[endExecutionAndGetFinalResult, leftMouseClick]`）、
ループは継続し、すべての結果を LLM に送り返します。

`IMMEDIATE_IF_LAST` は、`IMMEDIATE` のすべての即時ルールも継承します:
`IMMEDIATE` および/または `IMMEDIATE_IF_LAST` ツールのみで構成される応答は、
どれが最後にあるかに関係なく即座に戻ります（エラーなしルールの制約は依然として適用されます）。

`IMMEDIATE` と同様に、`IMMEDIATE_IF_LAST` は戻り値の型が `Result<T>` の AI サービスのみで使用できます。

### エラー処理 {#error-handling}

:::note
以下のデフォルトは、同期モードと `TokenStream` モードに適用されます。非同期モードとリアクティブモードは、
すでにデフォルトが変更される予定の動作をしています。ツールの*実行*エラーは、例外が LLM に伝えてよい内容を示していない限り
呼び出しを失敗させ、ツールの*引数解析*エラーは呼び出しを失敗させる代わりに LLM に送信されます。
明示的に設定したハンドラーは、すべてのモードで使用されます。
[ノンブロッキングとリアクティブ](/tutorials/non-blocking#tool-errors)を参照してください。
:::

#### 既製のハンドラー {#ready-made-handlers}

両方のハンドラーインターフェースには、最も一般的なケース向けの既製の実装が付属しているため、
それらのケースでは自分でハンドラーを書く必要はありません：

| ハンドラー | ツールが失敗したときに起こること |
|---------|--------------------------------|
| `ToolArgumentsErrorHandler.sendExceptionMessageToLlm()` | エラーのメッセージが LLM に送信され、LLM が引数を修正して再試行できます。AI Service の呼び出しは継続します。⚠️ 下記の警告を参照してください。 |
| `ToolArgumentsErrorHandler.failInvocation()` | エラーが再スローされ、AI Service の呼び出しは失敗します。エラーの内容は LLM に送信されません（ツール呼び出しには `ChatMemory` 内で汎用結果が付きます。[ツールエラーが呼び出しを終了する場合](#when-a-tool-error-ends-the-call)を参照）。 |
| `ToolExecutionErrorHandler.sendExceptionMessageToLlm()` | ツールがスローした例外のメッセージ（例外が `ToolErrorVisibleToLlm` を実装している場合は `messageForLlm()` のテキスト）が LLM に送信され、LLM が対応できます。AI Service の呼び出しは継続します。⚠️ 下記の警告を参照してください。 |
| `ToolExecutionErrorHandler.failInvocationUnlessVisibleToLlm()` | `ToolErrorVisibleToLlm` を実装する例外のみが、それらが提供するテキストを使って LLM に表示されます。それ以外のすべての例外は AI Service の呼び出しを失敗させます。[例外ごとに LLM に見せる内容を決める](#deciding-per-exception-what-the-llm-sees)を参照してください。 |
| `ToolExecutionErrorHandler.sendGenericMessageToLlmUnlessVisibleToLlm(String)` | `ToolErrorVisibleToLlm` を実装する例外は、それらが提供するテキストを使って LLM に表示されます。それ以外のすべての例外では、指定された汎用メッセージが LLM に送信され、例外は WARN レベルでログに記録されます。AI Service の呼び出しは継続します。 |
| `ToolExecutionErrorHandler.failInvocation()` | 例外が再スローされ、AI Service の呼び出しは失敗します。例外の内容は LLM に送信されません（ツール呼び出しには `ChatMemory` 内で汎用結果が付きます。[ツールエラーが呼び出しを終了する場合](#when-a-tool-error-ends-the-call)を参照）。 |

```java
Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .tools(tools)
        .toolArgumentsErrorHandler(ToolArgumentsErrorHandler.sendExceptionMessageToLlm())
        .toolExecutionErrorHandler(ToolExecutionErrorHandler.failInvocation())
        .build();
```

それ以外のこと（LLM に見せる前にエラーをサニタイズする、エラーの種類に基づいて判断するなど）については、
以下のセクションで説明するように、ハンドラーを自分で書いてください。

:::warning 例外メッセージを LLM に送信すると機密データが漏洩する可能性があります
例外のメッセージは通常、LLM ではなく開発者向けに書かれています。そこには、ファイルパス、SQL、エラー文字列に埋め込まれた認証情報、
ダウンストリームサービスの応答、個人データなどの、内部のアプリケーションの詳細が含まれている可能性があります。
LLM に送信されたものはすべて LLM プロバイダーに届き、チャットメモリに保存され、
ユーザーが読む回答、ログ、可観測性パイプラインに現れる可能性があります。

すべてのツールの例外メッセージがその点を考慮して書かれていることがわかっている場合にのみ、`sendExceptionMessageToLlm()` を使用してください。
そうでない場合は、障害の汎用的な説明またはサニタイズされた説明を LLM に送信し、
詳細はログに残してください。
:::

:::note
AI Service にツールが設定されているのにエラーハンドラーが明示的に設定されていない場合、
LangChain4j は JVM ごとに 1 回警告をログに記録します。ハンドラーを明示的に設定する（このページのいずれかのオプションを使う）と、
その警告は消え、デフォルトの変更予定の影響を受けなくなります。
警告は、`dev.langchain4j.service.ToolErrorHandlingNotice` ロガーのログレベルを `OFF` に設定することでも
無効にできます。
:::

##### Quarkus でのハンドラーの設定 {#configuring-the-handlers-in-quarkus}

このページの例では `AiServices.builder(...)` を使用しています。Quarkus では、AI Service は
`@RegisterAiService` で宣言され、ハンドラーはインターフェースの静的メソッドで設定します：

```java
@RegisterAiService
public interface Assistant {

    String chat(String userMessage);

    @HandleToolExecutionError
    static ToolErrorHandlerResult onToolError(Throwable error, ToolErrorContext context) {
        return ToolExecutionErrorHandler.failInvocationUnlessVisibleToLlm().handle(error, context);
    }
}
```

アプリケーション全体には、`ToolExecutionErrorHandler` を実装するクラスを宣言し、
`@DefaultToolExecutionErrorHandler` でアノテーションを付けます（修飾子はプロデューサーメソッドではなく型に付けます）。

Quarkus は AI Service を自身で構築するため、上記の警告はそこではログに記録されません。
また、Quarkus は独自のデフォルトのツール実行エラーハンドラーを使用しており、これは例外のメッセージを
LLM に送信し、`ToolErrorVisibleToLlm` を参照しません。そのインターフェースを尊重させるには、上記のように
`failInvocationUnlessVisibleToLlm()` または `sendExceptionMessageToLlm()` を明示的に設定してください。

##### Spring Boot でのハンドラーの設定 {#configuring-the-handlers-in-spring-boot}

Spring Boot スターターでは、AI Service は `@AiService` で宣言し、ハンドラーは bean として宣言します：

```java
@Configuration
class ToolErrorHandlingConfig {

    @Bean
    ToolExecutionErrorHandler toolExecutionErrorHandler() {
        return ToolExecutionErrorHandler.failInvocationUnlessVisibleToLlm();
    }

    @Bean
    ToolArgumentsErrorHandler toolArgumentsErrorHandler() {
        return ToolArgumentsErrorHandler.sendExceptionMessageToLlm();
    }
}
```

デフォルト（自動）のワイヤリングモードでは、これらの bean はすべての `@AiService` で使用されます。
明示的なワイヤリングモードでは、各 AI Service が使用する bean を名前で指定します：

```java
@AiService(
        wiringMode = EXPLICIT,
        chatModel = "openAiChatModel",
        tools = "bookingTools",
        toolExecutionErrorHandler = "toolExecutionErrorHandler",
        toolArgumentsErrorHandler = "toolArgumentsErrorHandler")
interface Assistant {

    String chat(String userMessage);
}
```

ワイヤリングモードの詳細については、[Spring Boot 統合](/tutorials/spring-boot-integration#explicit-component-wiring)を参照してください。


#### ツール名エラーの処理 {#handling-tool-name-errors}

LLM がツール呼び出しで幻覚を起こす、
つまり存在しない名前のツールを使用するよう要求することがあります。
この場合、LangChain4j はデフォルトで問題を報告する例外をスローしますが、
この状況で使用する戦略を AI サービスに提供することで、
別の動作を設定できます。

この戦略は `Function<ToolExecutionRequest, ToolExecutionResultMessage>` の実装であり、利用できないツールの呼び出しを求める `ToolExecutionRequest` に対する結果として、どの `ToolExecutionResultMessage` を生成するかを定義します。たとえば、以前に要求されたツールが存在しないことを LLM に伝え、別のツール呼び出しを再試行するよう促すことが期待される応答を返す戦略を AI サービスに設定できます。次の例を参照してください：

```java
AssistantHallucinatedTool assistant = AiServices.builder(AssistantHallucinatedTool.class)
        .chatModel(chatModel)
        .tools(new HelloWorld())
        .hallucinatedToolNameStrategy(toolExecutionRequest -> ToolExecutionResultMessage.from(
                toolExecutionRequest, "Error: there is no tool called " + toolExecutionRequest.name()))
        .build();
```

#### ツール引数エラーの処理 {#handling-tool-arguments-errors}

デフォルトでは、ツール引数に問題がある場合（例：LLM が無効な JSON を生成した、必須パラメータを省略したなど）、AI サービスはツールを実行できず、例外で失敗します。

:::caution 推奨：引数エラーを LLM にフィードバックする
現在のデフォルト（例外をスローする）は、通常望ましい動作ではありません。
引数エラーは通常 LLM に起因するものであり、LLM は明確なエラーメッセージを与えれば、一般的に自己修正が可能です。
エラーテキストを返す `ToolArgumentsErrorHandler` を設定し、LLM が修正された引数で再試行できるようにしてください。

この動作を、今後のリリースでデフォルトに変更することを計画しています。この変更予定がお客様のユースケースに影響を与える場合は、[issue を開いて](https://github.com/langchain4j/langchain4j/issues)、変更が確定する前にフィードバックをお聞かせください。
:::

この動作は、AI サービスに `ToolArgumentsErrorHandler` を設定することでカスタマイズできます：

```java
Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .tools(tools)
        .toolArgumentsErrorHandler((error, errorContext) -> ...)
        .build();
```

現在、`ToolArgumentsErrorHandler` 内にはエラーを処理する 2 つの方法があります：

- LLM に送り返すテキストメッセージ（例：エラーの説明）を返し、
  それに適切に対応させる（例：エラーを修正して再試行する）。
- 例外をスローする：これにより AI サービスのフローが停止します。

**推奨（LLM に再試行させる）：**

```java
Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .tools(tools)
        .toolArgumentsErrorHandler(ToolArgumentsErrorHandler.sendExceptionMessageToLlm())
        .build();
```

**厳格（引数エラーがあれば常にフローを停止する）：**

```java
Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .tools(tools)
        .toolArgumentsErrorHandler(ToolArgumentsErrorHandler.failInvocation())
        .build();
```

AI Service を独自の型の例外で失敗させたい場合は、ハンドラー内でその例外をスローします：

```java
Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .tools(tools)
        .toolArgumentsErrorHandler((error, errorContext) -> { throw MyCustomException(error); })
        .build();

try {
    assistant.chat(...);
} catch (MyCustomException e) {
    // handle e
}
```

##### 生の例外へのアクセス {#accessing-raw-exception}

ツールが別の例外をラップする例外（例：`SecurityException` をラップする `ToolGuardrailException`）をスローした場合、
LangChain4j は `getCause()` を介して内部の原因を抽出し、それを `error` 引数として渡します。
`errorContext.rawError()` を使用すると、最初にスローされた外側の例外にアクセスできます。
これは、（原因ではなく）ラッパーの型によってエラーの処理方法が決まる場合に便利です。

```java
Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .tools(tools)
        .toolArgumentsErrorHandler((error, errorContext) -> {
            if (errorContext.rawError() instanceof MyCriticalException) {
                throw (MyCriticalException) errorContext.rawError();
            }
            return ToolErrorHandlerResult.text(error.getMessage());
        })
        .build();
```

#### ツール実行エラーの処理 {#handling-tool-execution-errors}

デフォルトでは、`@Tool` アノテーションが付与されたメソッドが `Exception` をスローした場合、
その `Exception` のメッセージ（`e.getMessage()`）がツール実行の結果として LLM に送信されます。
これにより、LLM は必要に応じて自身の誤りを修正し、再試行することができます。

:::warning 推奨事項: 本番環境では生の例外メッセージを LLM に送信しないでください
現在のデフォルトでは、生の例外メッセージが LLM に送信されます。本番環境では、これにより内部アプリケーションデータが漏洩する可能性があります：スタックトレース、ファイルパス、エラー文字列に埋め込まれた認証情報、ダウンストリーム API の応答、エラーメッセージに含まれる PII などです。
LLM に取り込まれると、このコンテンツは応答、チャット履歴、可観測性パイプライン、および LLM プロバイダーのログに流れ込む可能性があります。

汎用メッセージまたは精査・サニタイズされた障害の説明を返す `ToolExecutionErrorHandler` を設定し、根本的な詳細については独自のログと可観測性イベントに依存してください。
ハンドラーを設定すると、LangChain4j はツールの失敗をログに記録しなくなることに注意してください。そのログは、デフォルトの動作について警告するためだけに存在します。

今後のリリースで、デフォルトを
[`failInvocationUnlessVisibleToLlm()`](#deciding-per-exception-what-the-llm-sees) に変更する予定です。AI Service の呼び出しは失敗します。
ただし、例外自体が LLM に伝えてよい内容を示している場合は除きます。この変更がお客様のユースケースに影響を与える場合は、
変更が適用される前にフィードバックをお聞かせいただくため、[issue を開いて](https://github.com/langchain4j/langchain4j/issues)ください。
:::

AI サービスで `ToolExecutionErrorHandler` を設定することで、この動作をカスタマイズできます。

**推奨（各例外に判断させる。[後述](#deciding-per-exception-what-the-llm-sees)を参照）：**

```java
Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .tools(tools)
        .toolExecutionErrorHandler(ToolExecutionErrorHandler.failInvocationUnlessVisibleToLlm())
        .build();
```

**厳格（呼び出しを停止し、LLM には例外を一切見せない）：**

```java
Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .tools(tools)
        .toolExecutionErrorHandler(ToolExecutionErrorHandler.failInvocation())
        .build();
```

**例外メッセージを公開せずに、LLM に失敗へ対応させる：**

```java
Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .tools(tools)
        .toolExecutionErrorHandler((error, errorContext) -> ToolErrorHandlerResult.text("Tool execution failed."))
        .build();
```

**現在のデフォルト（例外のメッセージを LLM に送信する）- ⚠️ 機密データの公開については上記の警告を参照してください：**

```java
Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .tools(tools)
        .toolExecutionErrorHandler(ToolExecutionErrorHandler.sendExceptionMessageToLlm())
        .build();
```

`ToolArgumentsErrorHandler` と同様に、`ToolExecutionErrorHandler` でエラーを処理する方法は 2 つあります。
テキストメッセージを返すか、例外をスローするかです。エラーの処理方法を決定する際に、原因のアンラップ前に `errorContext.rawError()` を使用して生のエラーを検査できます。

##### 例外ごとに LLM に見せる内容を決める {#deciding-per-exception-what-the-llm-sees}

すべての例外を LLM に送信するのは危険ですが、すべての例外で失敗させると、LLM が回避できたはずの
失敗から回復する能力が失われます。通常は、その中間が望ましいでしょう。
LLM は、自分が作り出した ID の注文が存在しないことは知るべきですが、
データベースの名前が `ORDERS_V2` であり、クエリを拒否したことまでは知るべきではありません。

これを表現するには、例外に `ToolErrorVisibleToLlm` を実装させ、
`messageForLlm()` に LLM に伝えるべき内容を正確に書きます：

```java
public class OrderNotFoundException extends RuntimeException implements ToolErrorVisibleToLlm {

    private final String orderId;

    public OrderNotFoundException(String orderId) {
        super("Order " + orderId + " not found");
        this.orderId = orderId;
    }

    @Override
    public String messageForLlm() {
        return "There is no order with ID " + orderId + ". Ask the user to check the order number.";
    }
}
```

例外クラスを宣言したくない場合は、代わりに既製のものをスローします。
元のエラーが必要な場合は、自分でログに記録してください。元のエラーは原因として保持されますが、LLM には送信されません。

```java
@Tool("Returns the status of an order")
String orderStatus(String orderId) {
    try {
        return orderService.status(orderId);
    } catch (SQLException e) {
        // the LLM is told only what it needs to know; the cause is not sent to it
        log.warn("Could not read the order database", e);
        throw ToolErrorVisibleToLlm.from("The order database is temporarily unavailable.", e);
    }
}
```

次に、それを尊重するハンドラーを設定します：

```java
Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .tools(tools)
        .toolExecutionErrorHandler(ToolExecutionErrorHandler.failInvocationUnlessVisibleToLlm())
        .build();
```

これで、`OrderNotFoundException` は「There is no order with ID ...」として LLM に届きます。一方、
`NullPointerException` やデータベース接続の失敗は AI Service の呼び出しを失敗させるため、
LLM がユーザーに静かに謝罪するのではなく、問題に気づくことができます。

[スキル](/tutorials/skills)、ツール検索、[MCP](/tutorials/mcp) ツールなど、LangChain4j が提供するツールは、LLM が対処できるエラー（たとえば、
引数の欠落や不明なスキル名）を `LlmVisibleToolExecutionException` で報告します。これは
`ToolErrorVisibleToLlm` を実装しているため、このハンドラーでも LLM には引き続きそれらが見えます。

変更できない例外（通常はライブラリがスローするもの）については、ハンドラーを自分で書き、
そこで LLM に何を伝えるかを決めます：

```java
.toolExecutionErrorHandler((error, errorContext) -> {
    if (error instanceof EntityNotFoundException) {
        return ToolErrorHandlerResult.text("That record does not exist.");
    }
    throw new RuntimeException(error);
})
```

:::warning
ライブラリの例外のメッセージを、そのまま LLM に渡さないでください。それは開発者向けに書かれており、
自分の例外のメッセージとまったく同様に、内部の詳細が含まれている可能性があります。
:::

:::note
`failInvocationUnlessVisibleToLlm()` は、今後のリリースでデフォルトにすることを計画している動作です。
今日それを明示的に設定しておけば、その変更がアプリケーションに影響することはありません。
:::

#### ツールエラーが呼び出しを終了する場合 {#when-a-tool-error-ends-the-call}

エラーハンドラーがツールエラーを再スローすると、AI Service の呼び出しは終了します。
`failInvocation()` のほか、同期および `TokenStream` モードでの引数エラーのデフォルト、
`CompletableFuture` および `Flow.Publisher` モードでの実行エラーのデフォルト
（例外が `ToolErrorVisibleToLlm` を実装する場合を除く）も該当します
（[ツールエラー](/tutorials/non-blocking#tool-errors)を参照）。
LLM が存在しないツールを呼び、`hallucinatedToolNameStrategy(...)` の戦略がスローする場合
（デフォルト。 [ツール名エラーの処理](#handling-tool-name-errors)を参照）、
`.executeToolsConcurrently(executor)` の executor が呼び出しを拒否する場合、
ツールガードレールが `fatal(..)` で失敗させる場合
（[致命的な失敗](/tutorials/tool-guardrails#fatal-failures)）も終了します。

これらの場合、LLM が要求したツール呼び出しは通常の結果を得られません。
多くの LLM プロバイダーは結果のないツール呼び出しを含む会話を拒否するため、
エラーがコードへ届く前に、LangChain4j はその LLM 応答の全ツール呼び出しについて
`ChatMemory` に結果を保存します：
- 実行済みツールは、ハンドラーが LLM へ送ることを選んだエラーメッセージを含め結果を保持します
  （[補償](#compensating-tool-actions)が有効ならロールバックを示すメッセージの場合もあります）。
- [ツール呼び出しポリシーまたは承認者](/tutorials/tool-approval)が拒否した呼び出しは、その結果を保持します。
- 失敗したツール、またはガードレールが `fatal(..)` で停止したツールは、
  _"Tool 'chargeCard' failed, so the request was stopped"_ のようなメッセージを受け取ります。
  エラー自体は含まれないため、例外の内容は LLM へ届きません。
- 存在しないツールへの呼び出しは
  _"Tool 'multiply' does not exist, so the request was stopped"_ のようなメッセージを受け取ります。
- 先行ツールの失敗により実行されなかったツールは、
  _"Tool 'sendReceipt' was not executed because tool 'chargeCard' failed"_
  （または _"... because tool 'multiply' does not exist"_）のようなメッセージを受け取ります。

これにより、同じ会話の次の呼び出しでは有効な履歴が送られます。
ツール出力ガードレールが `fatal(..)` で停止した場合など、「失敗」したツールがその前に実行済みのこともあるため、
LLM はこのメッセージだけではツールに効果があったか判断できません。
LLM 応答が `ChatMemory` に保存される前に呼び出しが終了した場合
（たとえば[ツール呼び出しポリシー](/tutorials/tool-approval)が判断中に失敗した場合）、
応答も結果も保存されません。結果の保存が失敗すると、`ChatMemory` のエラーはツールエラーの
suppressed exception に追加され、一部または全部の呼び出しに結果がないままとなり、
次回の会話を LLM プロバイダーが拒否する可能性があります。

#### 出力トークン上限による応答の切断 {#responses-cut-off-by-the-output-token-limit}

LLM がツール呼び出しを要求している間に出力トークン上限で応答が切れると（終了理由 `LENGTH`）、
引数が欠けたり不完全になったり、意図した呼び出し自体が欠けたりすることがあります。
AI Service はその応答のツール呼び出しを実行せず、`ResponseTruncatedException` で失敗します。
ツール呼び出しはチャットメモリに追加されません。例外は切断された応答を保持し、`chatResponse()` で取得できます。
これを避けるには、チャットモデルの出力トークン上限（たとえば `maxOutputTokens`）を増やしてください。

リアクティブモード、および `executeToolsConcurrently()` を使う `TokenStream` モードでは、終了理由が分かる前、
応答のストリーミング中にツールが開始します。AI Service は次の呼び出しが完了するか応答が完了するまで最新の呼び出しを保留し、
切断された呼び出しを実行しないようにします。ただし、切断前に完了した呼び出しはすでに実行されている場合があります。
その場合、例外メッセージにその旨が示され、AI Service はツールの終了を待ってから失敗します。
[ツールエラー時の補償](#compensating-tool-actions)が有効なら、成功し補償アクションを宣言した呼び出しも
`RESPONSE_TRUNCATED` を理由として取り消します。以前のツール呼び出しラウンドのツールはそのままです。
これらのツールの一つが失敗した場合、ロールバックは他のツールエラーと同様に行われます。

### 補償ツールアクション {#compensating-tool-actions}

AIサービスがタスクを達成するために複数のツールを使用する場合、1つのツールの失敗によりシステムが不整合な状態になる可能性があります — 一部のツールはすでに正常に実行された一方で、他のツールは実行されていない状態です。例えば、銀行振込では、LLMが受取人の口座に先に入金し、その後、送金元の口座から残高不足で引き落としに失敗すると、受取人に余分なお金が残ることになります。

これを処理するには、**ツールエラー時の補償**を有効にできます。有効にすると、
ツール呼び出しが失敗した場合、または AI Service の呼び出しがキャンセルされた場合、
その AI Service 呼び出しで成功し補償アクションを宣言しているすべてのツール呼び出しが、
逆順で自動的に取り消されます。
出力トークン上限で切断された応答のために実行されたツールも取り消されます（[出力トークン上限による応答の切断](#responses-cut-off-by-the-output-token-limit)を参照）。

#### `@CompensateFor`による補償アクションの宣言 {#declaring-compensating-actions-with-compensatefor}

メソッドに`@CompensateFor`アノテーションを使用して、`@Tool`の補償アクションとして宣言します。`value`は、LLMに公開されるツール名と一致する必要があります — `@Tool(name = ...)`属性が設定されている場合はその値、それ以外の場合は`@Tool`メソッド名（デフォルトでツール名として使用）です。
補償メソッドは、ツールと同じパラメータ型を持つか、単一の`ToolExecution`パラメータを受け入れる必要があります。

**オプション1：同じパラメータ型** — 補償メソッドは、元のツールに渡されたものと同じ引数を受け取ります：













```java
class BankAccountService {

    @Tool("credits money to a bank account")
    void credit(String name, double amount) {
        accounts.merge(name, amount, Double::sum);
    }

    @CompensateFor("credit")
    void uncredit(String name, double amount) {
        accounts.merge(name, -amount, Double::sum);
    }

    @Tool("withdraws money from a bank account")
    void withdraw(String name, double amount) {
        if (accounts.getOrDefault(name, 0.0) < amount) {
            throw new RuntimeException("Insufficient funds");
        }
        accounts.merge(name, -amount, Double::sum);
    }

    @CompensateFor("withdraw")
    void unwithdraw(String name, double amount) {
        accounts.merge(name, amount, Double::sum);
    }
}
```

**オプション 2：`ToolExecution` パラメータ** — 補償メソッドは完全な
`ToolExecution` を受け取り、元のパラメータとツールの
**戻り値**にアクセスできます。元の実行で生成された情報（例：トランザクション ID）が取り消し操作に必要な場合に役立ちます：


```java
class BankAccountService {

    @Tool("credits money to a bank account")
    String credit(String name, double amount) {
        accounts.merge(name, amount, Double::sum);
        return createTransactionRecord(name, amount); // e.g. "TX-42"
    }

    @CompensateFor("credit")
    void uncredit(ToolExecution toolExecution) {
        String transactionId = toolExecution.result(); // "TX-42"
        reverseTransaction(transactionId);
    }
}
```

補償メソッドは通常 `void` を返します。非同期アクションの結果として、
`CompletableFuture`、`CompletionStage`、または AI Services がアダプター経由で `@Tool` メソッド向けに
サポートする他の非同期型（たとえば `langchain4j-reactor` モジュールの Reactor `Mono`）も返せます。
ロールバックはその結果の完了を待って次の補償アクションを実行し、
エラーで完了した結果は補償アクションの失敗として扱います（下記の注記を参照）。

補償アクションはツールを実行する executor 上では動作しません。
AI Service メソッドが `CompletableFuture` または `Flow.Publisher` を返す場合、
LLM 応答を配信するスレッド、呼び出しをキャンセルするスレッド、
最後のツール呼び出しを完了するスレッドなど、ロールバックを開始するスレッドで動作します。
したがって、データベース呼び出しなどでブロックする補償アクションは独自の executor で処理し、
`CompletableFuture` を返すべきです。通常値または `TokenStream` を返す場合、
AI Service は各補償アクションを待ちます。
LangChain4j は、executor 上で動くツールのために `ExecutorProvider.captureContext()` が取得した
コンテキストを付けて補償アクションを実行しません
（[executor の制御とコンテキスト伝播](/tutorials/non-blocking#controlling-the-executor-and-propagating-context)を参照）。
補償アクションがそのコンテキストを持つのは、実行スレッドがすでに持っている場合だけです。

#### プログラムで定義したツールの補償アクション {#compensating-actions-of-programmatically-defined-tools}

`@CompensateFor` は `@Tool` アノテーション付きメソッドに適用されます。
`ToolSpecification` と `ToolExecutor` で設定したツールは `AiServiceTool` から補償アクションを取得します。
ツール実行を取り消す `ToolCompensatingAction` を設定し、`tools(List<AiServiceTool>)` で登録します：

```java
class CreditToolExecutor implements ToolExecutor {

    @Override
    public String execute(ToolExecutionRequest request, Object memoryId) {
        return credit(request.arguments()); // application method returning a transaction id, e.g. "TX-42"
    }
}

AiServiceTool creditTool = AiServiceTool.builder()
        .toolSpecification(creditToolSpecification)
        .toolExecutor(new CreditToolExecutor())
        .compensatingAction(ToolCompensatingAction.from(toolExecution -> {
            String transactionId = toolExecution.result(); // "TX-42"
            reverseTransaction(transactionId); // application method
        }))
        .build();

// a List<AiServiceTool> variable: tools(List.of(creditTool)) does not compile, as it matches two tools(...) methods
List<AiServiceTool> tools = List.of(creditTool);

Bank bank = AiServices.builder(Bank.class)
        .chatModel(chatModel)
        .tools(tools)
        .compensateOnToolErrors(true)
        .build();
```

アクションには取り消す `ToolExecution` が渡され、元のリクエスト、結果、および AI Service 呼び出しの
`InvocationContext`（`toolExecution.invocationContext()`）へアクセスできます。

`ToolCompensatingAction.from(...)` はロールバックスレッドでコードを実行し、
`void` の `@CompensateFor` メソッドと同様にコードが戻るまでブロックします。
例外をスローすると補償は失敗します。戻った時点で完了とみなすため、
コードが非同期作業を開始するだけではいけません。非ブロッキングモード
（`CompletableFuture`、`Flow.Publisher`）でブロッキング I/O を行う場合は、
`ToolCompensatingAction` を直接実装して `CompletableFuture` を返してください。
ロールバックは future の完了を待って次へ進みます。失敗した future、例外、`null` future はすべて失敗です：

```java
.compensatingAction(toolExecution -> bankClient.reverseTransactionAsync(toolExecution.result())) // a CompletableFuture<Void>
```

ロールバックにはタイムアウトがありません。リモート呼び出しなどで停止し得る場合は、
`CompletableFuture.orTimeout(...)` などで独自のタイムアウトを設けてください。
異なる AI Service 呼び出しの補償アクションは同時に動き得るため、スレッドセーフでなければなりません。

ツールに `@CompensateFor` メソッドと `AiServiceTool` の補償アクションの両方がある場合、
`@CompensateFor` メソッドが使われます。

`tools(Map<ToolSpecification, ToolExecutor>)` で登録したツールには補償アクションがなく、取り消されません。
`ToolProvider` は補償アクション付き `AiServiceTool` を `ToolProviderResult` で返せます。
MCP ツールにも適用できます（[MCP](/tutorials/mcp)を参照）。たとえば次の provider は
`McpToolProvider` のツールを取得し、チケット作成ツールに補償アクションを設定します：

```java
McpToolProvider mcpToolProvider = McpToolProvider.builder()
        .mcpClients(mcpClient)
        .build();

ToolProvider toolProvider = request -> {
    ToolProviderResult.Builder result = ToolProviderResult.builder();
    for (AiServiceTool tool : mcpToolProvider.provideTools(request).aiServiceTools()) {
        if (tool.name().equals("create_ticket")) {
            tool = tool.toBuilder()
                    .compensatingAction(ToolCompensatingAction.from(toolExecution -> {
                        String ticketId = toolExecution.result(); // the result of "create_ticket"
                        deleteTicket(ticketId); // application method
                    }))
                    .build();
        }
        result.add(tool);
    }
    return result.build();
};

Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .toolProvider(toolProvider)
        .compensateOnToolErrors(true)
        .build();
```

このセクションの残りは、これらの補償アクションにも `@CompensateFor` メソッドと同様に適用されます。

#### 補償の有効化 {#enabling-compensation}

AI Service を構築する際に `.compensateOnToolErrors(true)` を呼び出します：

```java
Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(model)
        .tools(new BankAccountService())
        .compensateOnToolErrors(true)
        .build();
```

この設定で LLM が `credit("Dmytro", 100)` の後に失敗する
`withdraw("Mario", 100)` を呼ぶと、フレームワークは `uncredit("Dmytro", 100)` を呼んで取り消します。
`withdraw` のエラーが LLM に送信される場合（通常値または `TokenStream` を返すメソッドのデフォルト）、
AI Service は例外をスローせず、各ツールへ説明的な結果を返します。
ロールバック済みツールには _"Tool 'credit' was executed successfully but
was rolled back because tool 'withdraw' failed"_ のようなメッセージが届き、
失敗したツールには通常のエラーが届きます。これにより `ChatMemory` の一貫性を保ち、
LLM が再試行、ユーザー通知、別の方法を選べます。

エラーを LLM に送るか呼び出しを終了するかはエラーハンドラーが決め
（[エラー処理](#error-handling)）、デフォルトは戻り値型で異なります：
- 通常値と `TokenStream` では、ツールがスローしたエラーは LLM に送られ、引数エラーは呼び出しを終了します。
- `CompletableFuture` と `Flow.Publisher` では、引数エラーは LLM に送られ、
  実行エラーは呼び出しを終了します。ただし `ToolErrorVisibleToLlm` の例外は除きます
  （[ツールエラー](/tutorials/non-blocking#tool-errors)）。

ツールエラーが呼び出しを終了する場合、補償アクションを持つ成功済み呼び出しをすべて取り消してから、
AI Service はそのエラーで失敗します。その前に当該 LLM 応答の全ツール結果を `ChatMemory` に保存します
（[ツールエラーが呼び出しを終了する場合](#when-a-tool-error-ends-the-call)）。
存在しないツールの呼び出し、executor による拒否、ツールガードレールの `fatal(..)` でも同様です
（[補償とツールガードレール](#compensation-and-tool-guardrails)）。

:::tip
LLM に不正な引数を修正させるには、
`.toolArgumentsErrorHandler(ToolArgumentsErrorHandler.sendExceptionMessageToLlm())` を設定します。
LLM に送られる内容については[エラー処理](#error-handling)の警告を参照してください。
:::

呼び出しのキャンセル時にもロールバックします。返された `CompletableFuture`、
`Flow.Publisher` の購読、または `TokenStream` やそのコールバックの `StreamingHandle` を
`cancel()` した場合です（例：`onPartialResponseWithContext`）
（[ストリーミングのキャンセル](/tutorials/ai-services#streaming-cancellation)）。
最終回答のストリーミング中に停止ボタンを押した場合も、実行済みツールは取り消されます。
実行中のツールは完了を許され、その後すべての補償可能な成功呼び出しが取り消されるため、
キャンセルが戻った後もロールバックが続くことがあります。
まだ executor のスレッド待ちなどで開始していない呼び出しは実行されず、
`beforeToolExecution`、`afterToolExecution` は呼ばれず、取り消すものがないため
`ToolExecutedEvent` も `ToolCompensatedEvent` も発火しません。
この規則は `CompletableFuture`、`Flow.Publisher`、`TokenStream` で同じです。
`TokenStream` のツール呼び出しを順次実行する（`executeToolsConcurrently(..)` なし）場合、
キャンセル時に実行中の呼び出しの後に来る呼び出しも開始しません。
`TokenStream` では、実行中のツールや処理中の応答がなければ `cancel()` のスレッドでロールバックし、
補償完了後に `cancel()` が戻ります。ツール実行中なら最後のツールを完了したスレッド、
応答処理中なら結果を `ChatMemory` に保存後、その処理スレッドで実行します。
呼び出しの終了は一度だけです。`TokenStream` の完全な最終回答の処理中
（たとえば出力ガードレールの実行中）にキャンセルすると、呼び出しはキャンセルとして終わります。
回答は配信されず、ツール呼び出しは他のキャンセルと同様に取り消されます。
いったん回答が `onCompleteResponse` に配信されると呼び出しは完了しており、キャンセルしても何も起きません。
失敗は WARN で記録されます。ロールバックを確認するには
`ToolCompensatedEvent` を監視します（[可観測性](/tutorials/observability)）。
失敗時は `compensationError()` がエラーを、成功時は `null` を返します：

```java
Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(model)
        .tools(new BankAccountService())
        .compensateOnToolErrors(true)
        .registerListener((ToolCompensatedEventListener) event -> {
            if (event.compensationError() != null) {
                // the tool call event.request() could not be undone: its effects may still be in place
            }
        })
        .build();
```

`.compensateOnToolErrors(true)` がなければ、`@CompensateFor` や `AiServiceTool` の補償アクションがあっても
何も取り消されず、エラーは通常どおり処理され、キャンセルは呼び出しを止めるだけです。
ただし `langchain4j-agentic` の
[エージェント間補償](/tutorials/agents#cross-agent-compensation)が取り消す場合はあります。

`beforeToolExecution` または `afterToolExecution` がスローすると、すべてのモードでツールの例外と同様に失敗します。
`afterToolExecution` の場合はツールが実行済みなので、その `ToolExecutedEvent` はエラーとなり、
他の補償可能なツールとともにロールバックされます。

#### 補償とツールガードレール {#compensation-and-tool-guardrails}

[ツールガードレール](/tutorials/tool-guardrails)はツールエラーと同じ規則に従います。
**LLM がエラー結果を見ることは、原因を問わず失敗したステップを意味します**。

- **入力**ガードレールの拒否（`failure(..)`）は失敗です。ツール自体は実行されないため取り消されませんが、
  他の補償可能なツールは取り消されます。
- **出力**ガードレールが成功結果をエラーに変えた場合（`failure(..)` または `isError == true` の書き換え）も失敗です。
  ツールは実行済みなので、元の結果を使って他の補償可能なツールとともに取り消されます。
- `successWith(String)` など `isError == false` の書き換えは、結果をサニタイズするだけでロールバックしません。
- **致命的**拒否（`fatal(..)`）は呼び出しを終了するツールエラーと同様に、
  まず補償可能なツールを取り消し、その後ガードレール例外で失敗します。

失敗は現在のツールラウンドだけでなく**呼び出し全体**の補償可能なツールを取り消し、
[エージェント間補償](/tutorials/agents#cross-agent-compensation)では他のエージェントが先に実行したものも対象です。
拒否されたツールについて LLM はガードレールメッセージをそのまま受け取り、
他は通常のロールバック文を受け取ります。イベントには `CompensationReason` の
`TOOL_INPUT_GUARDRAIL_FAILED` と `TOOL_OUTPUT_GUARDRAIL_FAILED` が入ります。
読み取り専用ツールの結果をサニタイズするだけなら、ロールバックしない `successWith(..)` を使います。
全ケースの表は[ツールガードレール](/tutorials/tool-guardrails#compensation)にあります。

#### 検証 {#validation}

`.compensateOnToolErrors(true)` を有効にすると、各 `@CompensateFor` が検証されます：
- 参照されるツールは（名前によって）同じオブジェクト上に存在する必要があります。
- 補償メソッドはツールと完全に同じパラメータ型を持つか、
  単一の `ToolExecution` パラメータを受け入れる必要があります。

いずれかのチェックが失敗すると、`IllegalConfigurationException` が即座にスローされるため、
設定ミスは実行時ではなく起動時に捕捉されます。
`.compensateOnToolErrors(true)` が有効でない場合、`@CompensateFor` アノテーションは
静かに無視され、検証は実行されません。

#### 注意事項と制限 {#notes-and-limitations}

:::note
ロールバックを開始するのはツールエラーまたはキャンセルだけです。
ツール成功後に LLM 呼び出しの失敗や `maxToolCallingRoundTrips` 超過など別の理由で失敗しても、
何も取り消されません。
:::

:::note
補償はベストエフォートです。補償アクションが失敗（例外、または非同期結果のエラー完了）すると
WARN で記録され、残りの補償は続行します。`ChatMemory` の結果はロールバック失敗と影響が残る可能性を示し、
LLM がユーザーへ取り消し済みと伝えないようにします。ツールエラーが呼び出しを終了した場合、
補償例外はそのツールエラーの suppressed exception にも追加されます。
`ToolCompensatedEvent.compensationError()` からも取得できます。
:::

:::note

`@CompensateFor` メソッドは LLM に公開されません。これらは内部の補償
インフラストラクチャであり、ツール仕様には表示されません。
:::

:::note
補償操作は、ツール実行が `.executeToolsConcurrently()` によって並行実行されるように
設定されている場合でも、常に逆順で順次実行されます。
:::

:::note
`@CompensateFor` メソッドは、`@Tool` メソッドの検出方法と同様に、
スーパークラスから継承できます。
:::

:::note

`@CompensateFor` は `@Tool` アノテーション付きメソッドにのみ適用されます。
プログラムまたは動的に定義したツール（`ToolSpecification` で登録したものなど）は、
その `AiServiceTool` に補償アクションがあれば補償できます
（[プログラムで定義したツールの補償アクション](#compensating-actions-of-programmatically-defined-tools)を参照）。
`AiServiceTool` として提供される MCP ツールにも適用されます。
:::

:::note
補償ツール操作は現在実験的としてマークされており、将来のバージョンで進化する可能性があります。
:::

## モデルコンテキストプロトコル（MCP） {#model-context-protocol-mcp}

[MCP サーバーからツールをインポート](https://modelcontextprotocol.io/docs/concepts/tools)することもできます。
詳細については、[こちら](/tutorials/mcp/#creating-an-mcp-tool-provider)を参照してください。

:::note
非同期およびリアクティブの AI Service モードでは、ツールの動作が異なります。ツールは常に `Executor` 上で実行されるため、
**デフォルトで並行実行されます**（直列化するには、単一スレッドの `Executor` を `executeToolsConcurrently(Executor)` に渡します）。
ツールの**実行**エラーは呼び出しを失敗させますが、ツールの**引数解析**エラーは LLM に送り返されます。
また、手書きの `ToolExecutor` は `executeAsync(...)` を実装する必要があります。実装しない場合、スレッドをブロックするのではなく、明示的に失敗します。
[ノンブロッキングとリアクティブ](/tutorials/non-blocking)を参照してください。
:::

## 関連チュートリアル {#related-tutorials}

- [Tools の素晴らしいガイド](https://www.youtube.com/watch?v=cjI_6Siry-s)
  著者：[Tales from the jar side (Ken Kousen)](https://www.youtube.com/@talesfromthejarside)

## 例 {#examples}

- [ツールを使用した例](https://github.com/langchain4j/langchain4j-examples/blob/main/other-examples/src/main/java/ServiceWithToolsExample.java)
- [動的ツールを使用した例](https://github.com/langchain4j/langchain4j-examples/blob/main/other-examples/src/main/java/ServiceWithDynamicToolsExample.java)
