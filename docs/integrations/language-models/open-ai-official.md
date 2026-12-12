---
sidebar_position: 16
---

# OpenAI公式SDK {#openai-official-sdk}

:::note

これは `OpenAI Official SDK` 統合のドキュメントで、[公式 OpenAI Java SDK](https://github.com/openai/openai-java) を使用します。

LangChain4jはチャットモデル用に3つの異なるOpenAI統合を提供しており、これはその#2です：

- [OpenAI](/integrations/language-models/open-ai)はOpenAI REST APIのカスタムJava実装を使用し、Quarkus（Quarkus RESTクライアントを使用）およびSpring（SpringのRestClientを使用）で最もよく動作します。
- [OpenAI Official SDK](/integrations/language-models/open-ai-official)は公式のOpenAI Java SDKを使用します。
- [Azure OpenAI](/integrations/language-models/azure-open-ai)はMicrosoftのAzure SDKを使用し、高度なAzure認証メカニズムを含むMicrosoft Javaスタックを使用している場合に最もよく動作します。

:::

## この統合のユースケース {#use-cases-for-this-integration}

この統合は[OpenAI Java SDK GitHubリポジトリ](https://github.com/openai/openai-java)を使用し、次から提供されるすべてのOpenAIモデルで動作します：

- OpenAI
- Microsoft Foundry
- GitHub Models

DeepSeekなど、OpenAI APIをサポートするモデルでも動作します。

## OpenAIドキュメント {#openai-documentation}

- [OpenAI Java SDK GitHub Repository](https://github.com/openai/openai-java)
- [OpenAI API Documentation](https://platform.openai.com/docs/introduction)
- [OpenAI API Reference](https://platform.openai.com/docs/api-reference)

## Maven依存関係 {#maven-dependency}

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-open-ai-official</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```

## モデルの設定 {#configuring-the-models}

:::note
この設定、および次の使用方法のセクションは、非ストリーミングモード（「ブロッキング」または「同期」モードとも呼ばれます）向けです。
ストリーミングモードは2セクション後で詳しく説明します。モデルとのリアルタイムチャットが可能ですが、使用はより複雑です。
:::

OpenAIモデルを使用するには、通常エンドポイントURL、APIキー、モデル名が必要です。これはモデルのホスト場所によって異なり、この統合は
自動構成により設定を容易にしようとします：

### 汎用設定 {#generic-configuration}

```java
import com.openai.models.ChatModel;
import dev.langchain4j.model.chat.ChatModel;
import dev.langchain4j.model.openaiofficial.OpenAiOfficialChatModel;

import static com.openai.models.ChatModel.GPT_5_MINI;

// ....

ChatModel model = OpenAiOfficialChatModel.builder()
        .baseUrl(System.getenv("OPENAI_BASE_URL"))
        .apiKey(System.getenv("OPENAI_API_KEY"))
        .modelName(GPT_5_MINI)
        .build();
```

### OpenAI設定 {#openai-configuration}

OpenAIの`baseUrl`（`https://api.openai.com/v1`）がデフォルトのため、省略できます：

```java
ChatModel model = OpenAiOfficialChatModel.builder()
        .apiKey(System.getenv("OPENAI_API_KEY"))
        .modelName(GPT_5_MINI)
        .build();
```

### Azure OpenAI設定 {#azure-openai-configuration}

#### 汎用設定 {#generic-configuration}

Azure OpenAIでは`baseUrl`の設定が必須で、URLが`openai.azure.com`で終わる場合はAzure OpenAIが自動検出されます：

```java
ChatModel model = OpenAiOfficialChatModel.builder()
        .baseUrl(System.getenv("AZURE_OPENAI_ENDPOINT"))
        .apiKey(System.getenv("AZURE_OPENAI_KEY"))
        .modelName(GPT_5_MINI)
        .build();
```

Azure OpenAIの使用を強制したい場合は、`isAzure()`メソッドも使用できます：

```java
ChatModel model = OpenAiOfficialChatModel.builder()
        .baseUrl(System.getenv("AZURE_OPENAI_ENDPOINT"))
        .apiKey(System.getenv("AZURE_OPENAI_KEY"))
        .isAzure(true)
        .modelName(GPT_5_MINI)
        .build();
```

#### パスワードレス認証 {#passwordless-authentication}

「パスワードレス」認証を使用してAzure OpenAIに認証できます。APIキーを管理しないため、より安全です。

そのためには、まずAzure OpenAIインスタンスがマネージドIDをサポートするよう構成し、次にこのアプリケーションにアクセス権を付与します。例：

```bash
# Enable system managed identity on the Azure OpenAI instance {#enable-system-managed-identity-on-the-azure-openai-instance}
az cognitiveservices account identity assign \
    --name <your-openai-instance-name> \
    --resource-group <your-resource-group>

# Get your logged-in identity {#get-your-logged-in-identity}
az ad signed-in-user show \
    --query id -o tsv
    
# Give access to the Azure OpenAI instance {#give-access-to-the-azure-openai-instance}
az role assignment create \
    --role "Cognitive Services OpenAI User" \
    --assignee <your-logged-identity-from-the-previous-command> \
    --scope "/subscriptions/<your-subscription-id>/resourceGroups/<your-resource-group>"
```

次に、Maven の `pom.xml` に `azure-identity` 依存関係を追加する必要があります：

```xml
<dependency>
    <groupId>com.azure</groupId>
    <artifactId>azure-identity</artifactId>
</dependency>
```

APIキーが構成されていない場合、LangChain4jは自動的にAzure OpenAIのパスワードレス認証を使用します。

### GitHub Models設定 {#github-models-configuration}

GitHub Modelsでは、デフォルトの`baseUrl`（`https://models.inference.ai.azure.com`）を使用できます：

```java
ChatModel model = OpenAiOfficialChatModel.builder()
        .baseUrl("https://models.inference.ai.azure.com")
        .apiKey(System.getenv("GITHUB_TOKEN"))
        .modelName(GPT_5_MINI)
        .build();
```

または、`isGitHubModels()`メソッドを使用してGitHub Modelsの使用を強制でき、`baseUrl`が自動設定されます：

```java
ChatModel model = OpenAiOfficialChatModel.builder()
        .apiKey(System.getenv("GITHUB_TOKEN"))
        .modelName(GPT_5_MINI)
        .isGitHubModels(true)
        .build();
```

GitHub Modelsは通常、GitHub ActionsまたはGitHub Codespaces使用時に自動入力される`GITHUB_TOKEN`環境変数で構成されるため、自動検出されます：

```java
ChatModel model = OpenAiOfficialChatModel.builder()
        .modelName(GPT_5_MINI)
        .isGitHubModels(true)
        .build();
```

この最後の構成は使いやすく、`GITHUB_TOKEN`環境変数がコードやGitHubログに露出しないため、より安全です。

## モデルの使用 {#using-the-models}

前のセクションでは、`ChatModel` インターフェースを実装する `OpenAiOfficialChatModel` オブジェクトを作成しました。

[AI Service](https://docs.langchain4j.dev/tutorials/spring-boot-integration#spring-boot-starters)で使用するか、Javaアプリケーションで直接使用できます。

この例では、Spring Beanとしてオートワイヤリングされています：

```java
@RestController
class ChatModelController {

    ChatModel chatModel;

    ChatModelController(ChatModel chatModel) {
        this.chatModel = chatModel;
    }

    @GetMapping("/model")
    public String model(@RequestParam(value = "message", defaultValue = "Hello") String message) {
        return chatModel.chat(message);
    }
}
```

## 構造化出力 {#structured-outputs}
[構造化出力](https://openai.com/index/introducing-structured-outputs-in-the-api/)機能は
[ツール](/tutorials/tools)と[レスポンスフォーマット](/tutorials/ai-services#json-mode)の両方でサポートされています。

構造化出力の詳細は[こちら](/tutorials/structured-outputs)をご覧ください。

### 構造化出力 for Tools {#structured-outputs-for-tools}
ツールの構造化出力機能を有効にするには、モデル構築時に`.strictTools(true)`を設定します：

```java
OpenAiOfficialChatModel.builder()
        // ...
        .strictTools(true)
        .build();
```

これにより、現在のOpenAIの制限により、すべてのツールパラメータが必須（JSONスキーマでは`required`）になり、
JSON スキーマ内の各 `object` に `additionalProperties=false` が設定されます。

### 構造化出力 for Response Format {#structured-outputs-for-response-format}
AIサービス使用時にレスポンスフォーマット用の構造化出力機能を有効にするには、
モデル構築時に`supportedCapabilities(Set.of(RESPONSE_FORMAT_JSON_SCHEMA))`と`.strictJsonSchema(true)`を設定します：

```java
import static dev.langchain4j.model.chat.Capability.RESPONSE_FORMAT_JSON_SCHEMA;

// ...

OpenAiChatModel.builder()
        // ...
        .supportedCapabilities(Set.of(RESPONSE_FORMAT_JSON_SCHEMA))
        .strictJsonSchema(true)
        .build();
```

この場合、AIサービスは指定されたPOJOからJSONスキーマを自動生成し、LLMに渡します。

## モデルの設定 for streaming {#configuring-the-models-for-streaming}

:::note
上記の 2 つのセクションでは、非ストリーミングモード（「ブロッキング」または「同期」モードとも呼ばれます）でのモデルの設定方法を詳しく説明しました。
このセクションはストリーミングモード用であり、モデルとのリアルタイムチャットを可能にしますが、使用はより複雑です。
:::

これは非ストリーミングモードと似ていますが、`OpenAiOfficialChatModel` の代わりに `OpenAiOfficialStreamingChatModel` クラスを使用する必要があります：

```java
StreamingChatModel model = OpenAiOfficialStreamingChatModel.builder()
        .baseUrl(System.getenv("OPENAI_BASE_URL"))
        .apiKey(System.getenv("OPENAI_API_KEY"))
        .modelName(GPT_5_MINI)
        .build();
```

非ストリーミング設定セクションで詳述されているように、特定の`isAzure()`および`isGitHubModels()`メソッドを使用して、Azure OpenAIまたはGitHub Modelsの使用を強制することもできます。

## プロンプトキャッシュ（Prompt Caching） {#prompt-caching}

OpenAI は、長く繰り返されるプロンプトのプレフィックスをキャッシュし、キャッシュの読み取りを入力料金のごく一部で課金します。
以下の制御は、Chat Completions API のモデルと Responses API のモデルの両方で機能します。

プロンプトキャッシュの詳細は[こちら](https://developers.openai.com/api/docs/guides/prompt-caching)を参照してください。

### `promptCacheKey` と `promptCacheOptions` {#promptcachekey-and-promptcacheoptions}

`promptCacheKey` は任意の文字列で、ルーティングを誘導し、関連するリクエストがキャッシュエントリを保持するマシンに到達する可能性を高めます。リクエストを特定のマシンに固定するものではなく、キャッシュヒットを保証するものでもありません。

`gpt-5.6` 以降は、*ブレークポイント*でキャッシュされたプレフィックスを完全一致で照合し、より短いマークされていないプレフィックスにはフォールバックしません。`promptCacheOptions` は、ブレークポイントの発生元を制御します：

- `implicit` - OpenAI が、最新の対象メッセージの末尾にブレークポイントを置きます。
- `explicit` - 設定したブレークポイントのみが使用されます。ブレークポイントがない場合、何もキャッシュされません。

Responses API のモデルでは、どちらもモデルビルダーで利用できます：

```java
OpenAiOfficialResponsesChatModel model = OpenAiOfficialResponsesChatModel.builder()
        .apiKey(System.getenv("OPENAI_API_KEY"))
        .modelName("gpt-5.6")
        .promptCacheKey("satisfaction_judge_v1")
        .promptCacheOptions(OpenAiOfficialPromptCacheOptions.builder()
                .mode(OpenAiOfficialPromptCacheOptions.MODE_EXPLICIT)
                .ttl(OpenAiOfficialPromptCacheOptions.TTL_30M)
                .build())
        .build();
```

Chat Completions API のモデルでは、`OpenAiOfficialChatRequestParameters` を通じて、モデルのデフォルトとして、またはリクエストごとに設定します：

```java
OpenAiOfficialChatModel model = OpenAiOfficialChatModel.builder()
        .apiKey(System.getenv("OPENAI_API_KEY"))
        .modelName("gpt-5.6")
        .defaultRequestParameters(OpenAiOfficialChatRequestParameters.builder()
                .promptCacheKey("satisfaction_judge_v1")
                .promptCacheOptions(OpenAiOfficialPromptCacheOptions.explicit())
                .build())
        .build();
```

`OpenAiOfficialPromptCacheOptions.implicit()` と `OpenAiOfficialPromptCacheOptions.explicit()` は、モードのみを設定するオプションの省略形です。

`promptCacheOptions.ttl` は `promptCacheRetention`（`gpt-5.6` より古いモデルに適用）より優先されます。
OpenAI は、両方を含むリクエストを拒否します。

### `promptCacheBreakpoint` {#promptcachebreakpoint}

`SystemMessage`、`UserMessage`、`ToolExecutionResultMessage` はそれぞれ、プロンプトキャッシュのブレークポイントとしてマークできます。プロンプトキャッシュはプレフィックスベースであるため、ブレークポイントはマークされたメッセージの**最後のコンテンツブロック**に適用され、そのメッセージまでのすべてがキャッシュされるプレフィックスになります。

`OpenAiOfficialPromptCacheBreakpoint.mark()` は、元のメッセージには手を加えず、マークされたコピーを返します：

```java
SystemMessage systemMessage = OpenAiOfficialPromptCacheBreakpoint.mark(SystemMessage.from(SHARED_INSTRUCTIONS));

UserMessage userMessage = OpenAiOfficialPromptCacheBreakpoint.mark(UserMessage.from(LONG_DOCUMENT));

ToolExecutionResultMessage toolResult = OpenAiOfficialPromptCacheBreakpoint.mark(someToolExecutionResultMessage);
```

マークは実際にはメッセージの属性にすぎないため、手動で行うこともできます。たとえば、すでにメッセージを構築している場合などです：

```java
SystemMessage systemMessage = SystemMessage.builder()
        .text(SHARED_INSTRUCTIONS)
        .attributes(Map.of(OpenAiOfficialPromptCacheBreakpoint.ATTRIBUTE_KEY,
                           OpenAiOfficialPromptCacheBreakpoint.MODE_EXPLICIT))
        .build();
```

メッセージをマークすると、LangChain4j はそのメッセージの内容をコンテンツブロックのリストとして送信します。プレーンな文字列形式ではブレークポイントを持てないためです。

`AiMessage` はブレークポイントを持てません。アシスタントの出力ブロックは、OpenAI がブレークポイントを受け付けるブロックタイプに含まれないためです。`AiMessage` をマークしたり、`explicit` 以外のモードを使用したりすると、HTTP 400 を発生させる代わりに、即座に失敗します。

各リクエストは最大 4 回のキャッシュ書き込みをサポートし、そのうち 1 回は `implicit` モードで消費されます。

### キャッシュのトークン数の読み取り {#reading-cache-token-counts}

`OpenAiOfficialTokenUsage.InputTokensDetails` は、プロンプトキャッシュから読み取られた入力トークン数と書き込まれた入力トークン数を報告します：

```java
OpenAiOfficialTokenUsage tokenUsage = (OpenAiOfficialTokenUsage) chatResponse.tokenUsage();

tokenUsage.inputTokensDetails().cachedTokens();      // tokens read from the cache
tokenUsage.inputTokensDetails().cacheWriteTokens();  // tokens written to the cache
```

モデルプロバイダーが報告しなかった場合、`cacheWriteTokens()` は `null` を返します。これは、報告されたゼロとは区別されます。

## OpenAI Responses API {#openai-responses-api}

:::note
この機能は実験的であり、将来のリリースで変更される可能性があります。
:::

OpenAIの[Responses API](https://platform.openai.com/docs/api-reference/responses)（`/v1/responses`）は、Chat Completions APIの代替です。

### `OpenAiOfficialResponsesChatModel`の作成 {#creating-openaiofficialresponseschatmodel}

```java
ChatModel model = OpenAiOfficialResponsesChatModel.builder()
        .apiKey(System.getenv("OPENAI_API_KEY"))
        .modelName("gpt-5.4")
        .build();
```

### `OpenAiOfficialResponsesStreamingChatModel`の作成 {#creating-openaiofficialresponsesstreamingchatmodel}

```java
StreamingChatModel model = OpenAiOfficialResponsesStreamingChatModel.builder()
        .apiKey(System.getenv("OPENAI_API_KEY"))
        .modelName(GPT_5_MINI)
        .build();
```

`OpenAiOfficialResponsesChatRequestParameters`を使用してデフォルトのリクエストパラメータを構成することもできます：
```java
StreamingChatModel model = OpenAiOfficialResponsesStreamingChatModel.builder()
        .apiKey(System.getenv("OPENAI_API_KEY"))
        .defaultRequestParameters(OpenAiOfficialResponsesChatRequestParameters.builder()
                .modelName("gpt-4o-mini")
                .previousResponseId("resp_abc123")
                .reasoningEffort("medium")
                .store(true)
                .build())
        .build();
```

### `OpenAiOfficialResponsesChatRequestParameters` {#openaiofficialresponseschatrequestparameters}

`OpenAiOfficialResponsesChatRequestParameters`は`DefaultChatRequestParameters`を拡張し、Responses API固有のフィールドを追加します：
`previousResponseId`、`maxToolCalls`、`parallelToolCalls`、`topLogprobs`、`truncation`、`include`、
`serviceTier`、`safetyIdentifier`、`promptCacheKey`、`promptCacheRetention`、`promptCacheOptions`、
`reasoningEffort`、`reasoningSummary`、`textVerbosity`、`streamIncludeObfuscation`、`store`、`strictTools`、
`strictJsonSchema`。

これらのパラメータは、モデル作成時に（ビルダー上の`defaultRequestParameters`経由で）デフォルトとして構成するか、
`ChatRequest`経由でリクエストごとに渡すことができます（リクエストごとのパラメータがデフォルトを上書きします）：
```java
ChatRequest chatRequest = ChatRequest.builder()
        .messages(UserMessage.from("Hello"))
        .parameters(OpenAiOfficialResponsesChatRequestParameters.builder()
                .modelName("gpt-4o-mini")
                .previousResponseId("resp_abc123")
                .store(true)
                .build())
        .build();
```

### 思考 / 推論 {#thinking--reasoning}
OpenAIの推論モデル（例：`gpt-5.4`、`gpt-5-mini`）は、
[推論サマリー](https://developers.openai.com/api/docs/guides/reasoning#reasoning-summaries)
をサポートします。

推論サマリーを有効にするには、ビルダーで `reasoningSummary` を `Reasoning.Summary.AUTO` に設定します
（または `OpenAiOfficialResponsesChatRequestParameters` 経由で）。
`reasoningEffort`でモデルが推論にかける労力も制御できます。

```java
ChatModel model = OpenAiOfficialResponsesChatModel.builder()
        .apiKey(System.getenv("OPENAI_API_KEY"))
        .modelName("gpt-5-mini")
        .reasoningEffort(ReasoningEffort.LOW)
        .reasoningSummary(Reasoning.Summary.AUTO)
        .build();

ChatResponse response = model.chat("What is the capital of Germany?");
response.aiMessage().text();     // "The capital of Germany is Berlin."
response.aiMessage().thinking(); // reasoning summary text
```

`OpenAiOfficialResponsesStreamingChatModel` に `reasoningSummary` が設定されている場合、推論サマリーのトークンがストリーミングされるのに合わせて
`StreamingChatResponseHandler.onPartialThinking()`コールバックが呼び出されます：

```java
StreamingChatModel model = OpenAiOfficialResponsesStreamingChatModel.builder()
        .apiKey(System.getenv("OPENAI_API_KEY"))
        .modelName("gpt-5-mini")
        .reasoningEffort(ReasoningEffort.LOW)
        .reasoningSummary(Reasoning.Summary.AUTO)
        .build();
```

`AiMessage.thinking()`内の推論サマリーは情報提供用であり、後続リクエストで送り返す必要はありません
——OpenAIはターン間でそれを破棄します。モデルの推論状態をターン間で実際に保持するには
（例：ツール呼び出しの間）、以下で説明する暗号化推論を使用してください。

#### 暗号化推論（コンテキスト内で推論を保持） {#encrypted-reasoning-keeping-reasoning-in-context}

`store`が`false`（デフォルト）の場合、または組織がゼロデータ保持の場合、
モデルの推論コンテキストはターン間で失われます。
[暗号化された推論コンテンツ](https://developers.openai.com/api/docs/guides/reasoning#keeping-reasoning-items-in-context)
を `include` パラメータでリクエストします：

```java
ChatModel model = OpenAiOfficialResponsesChatModel.builder()
        .apiKey(System.getenv("OPENAI_API_KEY"))
        .modelName("gpt-5-mini")
        .reasoningEffort(ReasoningEffort.MEDIUM)
        .include(List.of("reasoning.encrypted_content"))
        .build();
```

`include`に`"reasoning.encrypted_content"`が含まれる場合、レスポンスの推論アイテムは
不透明な暗号化blobを含みます。これは自動的に
`AiMessage.attributes()`のキー`"encrypted_reasoning"`の下に格納されます。

後続リクエストでその`AiMessage`を返すと（例：ツール呼び出し後）、
暗号化推論が自動的にリクエストに含まれ、
モデルが推論コンテキストを再開できるようになります：

```java
// Turn 1: model calls a tool
ChatResponse response1 = model.chat(ChatRequest.builder()
        .messages(userMessage)
        .parameters(ChatRequestParameters.builder()
                .toolSpecifications(weatherTool)
                .build())
        .build());

AiMessage aiMessage1 = response1.aiMessage();
// aiMessage1.attribute("encrypted_reasoning", String.class) is not null

// Turn 2: send tool result back — encrypted reasoning is sent automatically
ChatResponse response2 = model.chat(ChatRequest.builder()
        .messages(
                userMessage,
                aiMessage1, // contains encrypted reasoning in attributes
                ToolExecutionResultMessage.from(aiMessage1.toolExecutionRequests().get(0), "sunny"))
        .parameters(ChatRequestParameters.builder()
                .toolSpecifications(weatherTool)
                .build())
        .build());
```

これは`OpenAiOfficialResponsesStreamingChatModel`でも同様に動作します。

### `OpenAiOfficialResponsesChatResponseMetadata` {#openaiofficialresponseschatresponsemetadata}

Responses APIのレスポンスメタデータは、標準の`ChatResponseMetadata`を超える追加フィールドを提供します：

```java
OpenAiOfficialResponsesChatResponseMetadata metadata =
        (OpenAiOfficialResponsesChatResponseMetadata) chatResponse.metadata();

metadata.id();               // Response ID (can be used as previousResponseId)
metadata.modelName();        // Model name used for the request
metadata.finishReason();     // Finish reason (STOP, LENGTH, TOOL_EXECUTION, CONTENT_FILTER, OTHER)
metadata.tokenUsage();       // Returns OpenAiOfficialTokenUsage with detailed token counts
metadata.createdAt();        // Timestamp when the response was created
metadata.completedAt();      // Timestamp when the response was completed
metadata.serviceTier();      // Service tier used for the request
```

## バッチ処理（Batch Processing） {#batch-processing}

`OpenAiOfficialBatchChatModel` は、コアの `BatchChatModel` インターフェースを実装し、[OpenAI Batch API](https://platform.openai.com/docs/guides/batch) を通じて多数のチャットリクエストを非同期に処理します。料金は標準のトークン単価の 50% です。

リクエストは JSONL ファイルに書き込まれ、`batch` 目的で Files API 経由でアップロードされ、`/v1/chat/completions` エンドポイントに対して実行されます。バッチ内のすべてのリクエストは、同じモデルに解決される必要があります。結果は送信順序を保つため、i 番目の結果は、成功か失敗かにかかわらず、i 番目のリクエストに対応します。

```java
OpenAiOfficialBatchChatModel batchModel = OpenAiOfficialBatchChatModel.builder()
        .apiKey(System.getenv("OPENAI_API_KEY"))
        .modelName("gpt-4o-mini")
        .build();

BatchResponse<ChatResponse> submitted = batchModel.submit(new BatchRequest<>(List.of(
        ChatRequest.builder().messages(UserMessage.from("What is the capital of France?")).build(),
        ChatRequest.builder().messages(UserMessage.from("What is the capital of Germany?")).build())));

String batchId = submitted.batchId();

// Poll until the batch reaches a terminal state (SUCCEEDED, FAILED, CANCELLED, EXPIRED).
BatchResponse<ChatResponse> batch = batchModel.retrieve(batchId);
while (!batch.state().isTerminal()) {
    Thread.sleep(Duration.ofSeconds(30).toMillis());
    batch = batchModel.retrieve(batchId);
}

for (BatchItemResult<ChatResponse> result : batch.results()) {
    if (result.isSuccess()) {
        System.out.println(result.response().aiMessage().text());
    } else {
        System.out.println("Failed: " + result.error().message());
    }
}
```

実行中のバッチはキャンセルでき、既存のバッチはページネーション付きで一覧表示できます：
```java
batchModel.cancel(batchId);

BatchPage<ChatResponse> page = batchModel.list(new BatchPagination(20, null));
```

Azure OpenAI もサポートされており、その場合、モデルはバッチのデプロイ名で識別されます。Files API と Batch API を実装している OpenAI 互換エンドポイントも同様にサポートされます。

バッチ固有のオプションは、ビルダーで設定できます：
```java
OpenAiOfficialBatchChatModel batchModel = OpenAiOfficialBatchChatModel.builder()
        .apiKey(System.getenv("OPENAI_API_KEY"))
        .modelName("gpt-4o-mini")
        .completionWindow("24h")                          // defaults to 24h
        .batchMetadata(Map.of("owner", "nightly-job"))    // attached to the batch itself
        .inputFileExpiresAfter(Duration.ofDays(14))
        .outputExpiresAfter(Duration.ofDays(7))
        .build();
```
