---
sidebar_position: 27
description: "Spring Boot 3 および 4 で LangChain4j を使用：LLM と埋め込みストア向け Spring Boot starter、@AiService による宣言的 AI Services、オブザーバビリティとテスト。"
---

# Spring Boot 統合 {#spring-boot-integration}

LangChain4j は、以下のための [Spring Boot starters](https://github.com/langchain4j/langchain4j-spring) を提供しています：
- 人気のあるインテグレーション
- 宣言的 [AI サービス](/tutorials/ai-services)


<a id="langchain4j-spring-boot-starter"></a>
## Spring Boot Starters {#spring-boot-starters}

Spring Boot starters は、プロパティを通じて
[言語モデル](/category/language-models)、
[埋め込みモデル](/category/embedding-models)、
[埋め込みストア](/category/embedding-stores)、
およびその他の LangChain4j のコアコンポーネントを作成・設定するのに役立ちます。

[Spring Boot starters](https://github.com/langchain4j/langchain4j-spring) のいずれかを使用するには、
対応する依存関係をインポートします。

Spring Boot starter 依存関係の命名規則は次のとおりです：
- **Spring Boot 4** の場合：`langchain4j-{integration-name}-spring-boot4-starter`
- **Spring Boot 3** の場合：`langchain4j-{integration-name}-spring-boot-starter`

たとえば、OpenAI（`langchain4j-open-ai`）の場合：

**Spring Boot 4：**
```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-open-ai-spring-boot4-starter</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```

**Spring Boot 3：**
```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-open-ai-spring-boot-starter</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```

その後、`application.properties` ファイルで次のようにモデルパラメータを設定できます：
```
langchain4j.open-ai.chat-model.api-key=${OPENAI_API_KEY}
langchain4j.open-ai.chat-model.model-name=gpt-4o
langchain4j.open-ai.chat-model.log-requests=true
langchain4j.open-ai.chat-model.log-responses=true
...
```

この場合、`OpenAiChatModel`（`ChatModel` の実装）のインスタンスが自動的に作成され、
必要な場所で自動配線（autowire）できます：
```java
@RestController
public class ChatController {

    ChatModel chatModel;

    public ChatController(ChatModel chatModel) {
        this.chatModel = chatModel;
    }

    @GetMapping("/chat")
    public String model(@RequestParam(value = "message", defaultValue = "Hello") String message) {
        return chatModel.chat(message);
    }
}
```

`StreamingChatModel` のインスタンスが必要な場合は、
`chat-model` の代わりに `streaming-chat-model` プロパティを使用します：
```
langchain4j.open-ai.streaming-chat-model.api-key=${OPENAI_API_KEY}
...
```


## 宣言的 AI サービスの Spring Boot starter {#spring-boot-starter-for-declarative-ai-services}

LangChain4j は、
[AI サービス](/tutorials/ai-services)、[RAG](/tutorials/rag)、[ツール](/tutorials/tools) などを自動設定する Spring Boot starter を提供しています。

インテグレーション starter のいずれかをすでにインポートしていると仮定して（上記参照）、
`langchain4j-spring-boot4-starter`（Spring Boot 4）または `langchain4j-spring-boot-starter`（Spring Boot 3）をインポートします：

**Spring Boot 4：**
```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-spring-boot4-starter</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```

**Spring Boot 3：**
```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-spring-boot-starter</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```

これで、AI サービスインターフェースを定義し、`@AiService` でアノテーションを付けられます：
```java
@AiService
interface Assistant {

    @SystemMessage("You are a polite assistant")
    String chat(String userMessage);
}
```

これは、AI 機能を備えた標準的な Spring Boot の `@Service` と考えてください。

アプリケーションの起動時に、LangChain4j starter はクラスパスをスキャンし、
`@AiService` でアノテーションされたすべてのインターフェースを見つけます。
見つかった各 AI サービスについて、アプリケーションコンテキストで利用可能なすべての LangChain4j コンポーネントを使って
このインターフェースの実装を作成し、Bean として登録します。
そのため、必要な場所で自動配線できます：
```java
@RestController
class AssistantController {

    @Autowired
    Assistant assistant;

    @GetMapping("/chat")
    public String chat(String message) {
        return assistant.chat(message);
    }
}
```

### 自動コンポーネント配線 {#automatic-component-wiring}
アプリケーションコンテキストに以下のコンポーネントが存在する場合、AI サービスに自動的に配線されます：
- `ChatModel`
- `StreamingChatModel`
- `ChatMemory`
- `ChatMemoryProvider`
- `ContentRetriever`
- `RetrievalAugmentor`
- `ToolProvider`
- `ToolExecutionErrorHandler` と `ToolArgumentsErrorHandler`（[エラー処理](/tutorials/tools#error-handling)を参照）
- `@Component` または `@Service` クラスの、`@Tool` でアノテーションされたすべてのメソッド

`ToolCallPolicy` と `ToolCallApprover` が自動的に配線されることはありません。[ツール呼び出しの承認](#approving-tool-calls)を参照してください。

例：
```java
@Component
public class BookingTools {

    private final BookingService bookingService;

    public BookingTools(BookingService bookingService) {
        this.bookingService = bookingService;
    }

    @Tool
    public Booking getBookingDetails(String bookingNumber, String customerName, String customerSurname) {
        return bookingService.getBookingDetails(bookingNumber, customerName, customerSurname);
    }

    @Tool
    public void cancelBooking(String bookingNumber, String customerName, String customerSurname) {
        bookingService.cancelBooking(bookingNumber, customerName, customerSurname);
    }
}
```

:::note
同じタイプの複数のコンポーネントがアプリケーションコンテキストに存在する場合、アプリケーションは起動に失敗します。
この場合は、明示的配線モード（後述）を使用してください。
:::

### 明示的なコンポーネント配線 {#explicit-component-wiring}

複数の AI サービスがあり、それぞれに異なる LangChain4j コンポーネントを配線したい場合は、
明示的配線モード（`@AiService(wiringMode = EXPLICIT)`）を使用して、使用するコンポーネントを指定できます。

2 つの `ChatModel` が設定されているとします：
```properties
# OpenAI {#openai}
langchain4j.open-ai.chat-model.api-key=${OPENAI_API_KEY}
langchain4j.open-ai.chat-model.model-name=gpt-4o-mini

# Ollama {#ollama}
langchain4j.ollama.chat-model.base-url=http://localhost:11434
langchain4j.ollama.chat-model.model-name=llama3.1
```

```java
@AiService(wiringMode = EXPLICIT, chatModel = "openAiChatModel")
interface OpenAiAssistant {

    @SystemMessage("You are a polite assistant")
    String chat(String userMessage);
}

@AiService(wiringMode = EXPLICIT, chatModel = "ollamaChatModel")
interface OllamaAssistant {

    @SystemMessage("You are a polite assistant")
    String chat(String userMessage);
}
```

:::note
この場合、**すべての**コンポーネントを明示的に指定する必要があります。
:::

#### ツール呼び出しの承認 {#approving-tool-calls}

スターターのバージョン `1.26.0-beta36` 以降、`@AiService` は[ツール承認](/tutorials/tool-approval)の 2 つのコンポーネントを配線できます：

- `ToolCallPolicy` は、どのツール呼び出しが実行前に承認を必要とするかを判断します。
- `ToolCallApprover` は、人に尋ねる前に、たとえば独自のコードやモデルによって、それらの呼び出しについて自動的に判断します。

呼び出しに承認が必要な場合、AI サービスの呼び出しは一時停止します。承認を待つ呼び出しを保持する `Result` を返し、
アプリケーションが後で呼び出しを再開します。そのため、このような AI サービスには次のものが必要です：

- チャットメモリ：複数のユーザーがいるアプリケーションでは、`ChatMemoryProvider` と `@MemoryId` パラメータ
- `Result` を返すメソッド
- `ToolApprovalResponse` を受け取る再開メソッド

いずれかが欠けている場合、アプリケーションは何が欠けているかを示すメッセージとともに起動に失敗します。

これら 2 つのコンポーネントは、明示的配線モードでのみ配線されます。自動配線モードでは、アプリケーションのすべての AI サービスが
それらを受け取ってしまい、一時停止できない AI サービスも含まれます。そのため、自動配線モードで `toolCallPolicy` や
`toolCallApprover` を設定すると起動に失敗します。

承認が必要な呼び出しを持つツールの例：
```java
@Component
class BankingTools {

    @Tool("Transfers money to the given person")
    String transferMoney(String recipient, double amount) {
        return "Transferred " + amount + " EUR to " + recipient;
    }
}

@Configuration
class BankingConfiguration {

    @Bean
    ChatMemoryProvider chatMemoryProvider() {
        return memoryId -> MessageWindowChatMemory.builder()
                .id(memoryId)
                .maxMessages(20)
                .build();
    }

    @Bean
    ToolCallPolicy bankingPolicy() {
        return ToolCallPolicy.requireApprovalFor("transferMoney");
    }
}

@AiService(
        wiringMode = EXPLICIT,
        chatModel = "openAiChatModel",
        chatMemoryProvider = "chatMemoryProvider",
        tools = "bankingTools",
        toolCallPolicy = "bankingPolicy"
)
interface BankingAssistant {

    Result<String> chat(@MemoryId String userId, @UserMessage String message);

    Result<String> resume(@MemoryId String userId, ToolApprovalResponse response);
}
```

各ユーザーは独自のチャットメモリを持つため、あるユーザーの承認待ちの呼び出しが他のユーザーをブロックすることはありません。
AI サービスを呼び出し、呼び出しが承認を待っている場合は再開します：
```java
Result<String> result = bankingAssistant.chat("alice", "Transfer 100 EUR to Bob");

ToolApprovalRequest approvalRequest = result.toolApprovalRequest();
if (approvalRequest != null) {
    // show approvalRequest.pendingToolCalls() to the user, and ask whether they approve
    result = bankingAssistant.resume("alice", approvalRequest.approveAll());
}
```

承認を待つ呼び出しがない場合、`toolApprovalRequest()` は `null` です。再開された呼び出しは、LLM がもう一度ツールを呼び出すと
再び一時停止することがあります。すべての `Result` の `toolApprovalRequest()` を確認してください。呼び出しを拒否するには、
`approvalRequest.rejectAll("The user rejected the transfer")` で再開します。呼び出しは実行されず、LLM はこのテキストを各呼び出しの
結果として受け取ります。この例のチャットメモリはメモリ内にのみ保持されるため、保留中の承認はアプリケーションの再起動時に失われます。
保持するには、[Web アプリケーションにおけるツール承認](/tutorials/tool-approval#tool-approval-in-a-web-application)のように、
永続的な `ChatMemoryStore` を使用してください。

`ToolCallApprover` Bean も同じ方法で、`toolCallApprover = "myApprover"` で配線します。承認者が先に判断するため、
呼び出しが一時停止するのは、承認者がアプリケーションへエスカレートした呼び出しと、ポリシーがアプリケーションに委ねた呼び出しについてだけです
（[アプリケーションのみが判断する](/tutorials/tool-approval#only-the-application-decides)を参照）。

:::caution
ポリシーは、配線先の AI サービスにのみ適用されます。同じツールを持つ別の AI サービスは、このポリシーなしでそれらを実行します。
たとえば、自動配線モードの AI サービスはアプリケーションのすべての `@Tool` メソッドを受け取ります。
すべての AI サービスで呼び出しに常に承認が必要なツールには、`@Tool(requiresApproval = true)` を使用してください。
:::

#### 設定によるコンポーネントの選択 {#choosing-components-via-configuration}

Bean 名をハードコードする代わりに、プロパティプレースホルダーを使用できます。
これにより、AI サービスに配線されるコンポーネントを設定で変更できます（たとえば環境やプロファイルごと）：
```properties
my-app.assistant.chat-model-bean=ollamaChatModel
my-app.assistant.tool-beans=weatherTools,calendarTools
```

```java
@AiService(
        wiringMode = EXPLICIT,
        chatModel = "${my-app.assistant.chat-model-bean:openAiChatModel}",
        tools = "${my-app.assistant.tool-beans}"
)
interface Assistant {

    String chat(String userMessage);
}
```

注意点がいくつかあります：
- プレースホルダーは、LLM モデルの名前（例：`llama3.1`）ではなく、**Bean 名**（例：`ollamaChatModel`）に解決されなければなりません。
モデル名は `ChatModel` Bean 自体で設定します（例：`langchain4j.ollama.chat-model.model-name`）。
- デフォルト値はコロンの後に指定できます：`${my-app.assistant.chat-model-bean:openAiChatModel}`。
- プレースホルダーが解決できず、デフォルト値もない場合、アプリケーションは起動に失敗します。
- プレースホルダーが空の値に解決された場合、その属性は設定されていないものとして扱われます。
- `tools` の場合、プレースホルダーはカンマ区切りの複数の Bean 名に解決できます。

詳細は[こちら](https://github.com/langchain4j/langchain4j-spring/blob/main/langchain4j-spring-boot-starter/src/main/java/dev/langchain4j/service/spring/AiService.java)をご覧ください
（Spring Boot 4 版でも同じ API です）。

### AI サービス登録イベントのリスニング {#listening-for-ai-service-registration-events}

AI サービスを宣言的に開発し終えたら、
`ApplicationListener<AiServiceRegisteredEvent>` インターフェースを実装することで
`AiServiceRegisteredEvent` をリッスンできます。
このイベントは AI サービスが Spring コンテキストに登録されたときに発生し、
登録されたすべての AI サービスとそのツールに関する情報を実行時に取得できます。
次に例を示します：
```java
@Component
class AiServiceRegisteredEventListener implements ApplicationListener<AiServiceRegisteredEvent> {


    @Override
    public void onApplicationEvent(AiServiceRegisteredEvent event) {
        Class<?> aiServiceClass = event.aiServiceClass();
        List<ToolSpecification> toolSpecifications = event.toolSpecifications();
        for (int i = 0; i < toolSpecifications.size(); i++) {
            System.out.printf("[%s]: [Tool-%s]: %s%n", aiServiceClass.getSimpleName(), i + 1, toolSpecifications.get(i));
        }
    }
}
```

## Flux {#flux}

ストリーミング時には、AI サービスの戻り値の型として `Flux<String>` を使用できます：
```java
@AiService
interface Assistant {

    @SystemMessage("You are a polite assistant")
    Flux<String> chat(String userMessage);
}
```
このためには、`langchain4j-reactor` モジュールをインポートしてください。
詳細は[こちら](/tutorials/ai-services#flux)をご覧ください。

このモジュールは、[ノンブロッキングモード](/tutorials/non-blocking)向けの `Mono<T>` と `Flux<AiServiceStreamingEvent>` も提供します。
また、starter は `langchain4j.executor.use-spring-task-executor=true` を指定することで、LangChain4j がオフロードする処理を
Spring 自身のタスクエグゼキューター経由で実行でき、トレーシング、MDC、
セキュリティコンテキストが非同期呼び出しにも引き継がれます。

OpenAI、Mistral AI、Ollama の starter は、Spring の HTTP クライアントを使ってリクエストを送信します。ブロッキング
呼び出しには `RestClient`、ノンブロッキングモードには `WebClient` を使用します。そのため、これらの starter のいずれかでノンブロッキングモードを使用し、
かつそれをサポートするプロバイダーを使用する場合（[プロバイダーのサポート](/tutorials/non-blocking#provider-support)を参照）、クラスパスに `WebClient` が
必要です。`Flux<String>` と `TokenStream` には不要です。

- **Spring Boot 4：** `spring-boot-starter-webclient` を追加します。
- **Spring Boot 3：** `org.springframework:spring-webflux` を追加します。アプリケーションが Web アプリケーションでない場合（
  `spring-boot-starter-web` がない場合）は、`spring.main.web-application-type=none` も設定してください。Spring Boot は、
  クラスパスに `spring-webflux` があるアプリケーションをリアクティブ Web アプリケーションとして扱うためです。

アプリケーションが WebFlux アプリケーションでない限り、この目的で `spring-boot-starter-webflux` を使用するのは避けてください。Web サーバーも
持ち込んでしまいます。`WebClient` がない場合、ノンブロッキング呼び出しは、何を追加すべきかを示す
`AsyncNotSupportedException` で失敗します。
これらのリクエストの設定方法については、[HTTP クライアント](#http-client)を参照してください。

## HTTP クライアント {#http-client}

OpenAI、Mistral AI、Ollama の starter は、Spring Boot が自身のクライアントを設定するのと同じ方法で設定された Spring の HTTP クライアントを使ってリクエストを送信します。
その他の starter は独自の HTTP クライアントを使用するため、このセクションは該当しません。
たとえば `OpenAiChatModel.builder()` で自分で構築したモデルは、この方法では設定されません。
[カスタマイズ可能な HTTP クライアント](/tutorials/customizable-http-client)に示されているように、HTTP
クライアントビルダーを渡してください。

- **ビルダー：** ブロッキングリクエストはアプリケーションの `RestClient.Builder` から、ノンブロッキングリクエストは
  その `WebClient.Builder` から構築されます。そのため、各ビルダーに設定されたフィルター、デフォルトヘッダー、オブザーバビリティが適用され、
  自分のサービス用の認証情報を追加するフィルターは、モデルプロバイダーへのリクエストでも実行されます。2 つのビルダー
  は別々に設定されます。一方のカスタマイズは他方には適用されません。アプリケーションのビルダーが
  `@LoadBalanced`（Spring Cloud）の場合は、通常の `@Primary` ビルダーも宣言するか、以下に示すようにモデルの HTTP クライアント
  ビルダー Bean を宣言してください。ロードバランスされたビルダーは、モデルプロバイダーのホスト名をサービス名として解決してしまいます。
- **HTTP クライアントと設定：** リクエストは、Spring Boot が使用するよう設定されている HTTP クライアントで送信されます。
  そのカスタマイザー（たとえばプロキシ）も含まれ、リダイレクトや SSL バンドルなどの Spring Boot の HTTP クライアント設定も適用されます。
  LangChain4j はタイムアウトを適用するためにリクエストファクトリーとコネクターを自身で構築するため、アプリケーションの
  `ClientHttpRequestFactory` や `ClientHttpConnector` Bean は使用されません。代わりに
  `ClientHttpRequestFactoryBuilderCustomizer` と `ClientHttpConnectorBuilderCustomizer` Bean でカスタマイズしてください。設定
  は次のとおりです：
  - Spring Boot 4：`spring.http.clients.*`（両方の種類のリクエストに適用）
  - Spring Boot 3：ブロッキングリクエストには `spring.http.client.*`、ノンブロッキングリクエストには `spring.http.reactiveclient.*`
    （Spring Boot 自身のクライアントと同じ）。リアクティブ Web アプリケーションでは、Spring Boot 3 は
    `spring.http.client.*` を適用しないため、ブロッキングリクエストはデフォルトを使用します。
- **複数の Bean：** アプリケーションにこれらの型の Bean が複数あり（ビルダー、Spring Boot の HTTP
  クライアントビルダーとその設定）、そのいずれも `@Primary` でない場合、LangChain4j はそのいずれも使用しません。代わりに新しい
  ビルダーまたはデフォルトを使用し、警告をログに記録します。
- **タイムアウト**は常に LangChain4j から取得されます（例：`langchain4j.open-ai.chat-model.timeout`）。
  設定されていない場合、接続タイムアウトは 15 秒、読み取りタイムアウトは 60 秒です。推論モデルや
  初回使用時にロードされるローカルモデルなど、低速なモデルでは引き上げてください。Spring Boot の `connect-timeout` と `read-timeout` は、
  これらのリクエストには影響しません。

したがって、Spring Boot で設定した SSL バンドルはモデルプロバイダーの証明書も信頼する必要があり、その中のクライアント
証明書もモデルプロバイダーに提示されます。別の設定でモデルのリクエストを送信するには、
その HTTP クライアントビルダー Bean を自分で宣言します。その名前は、モデル Bean の名前に `HttpClientBuilder` を付けたものです。
たとえば `openAiChatModelHttpClientBuilder` や `ollamaEmbeddingModelHttpClientBuilder` です。Spring Boot 4 の場合：

```java
import dev.langchain4j.http.client.HttpClientBuilder;
import dev.langchain4j.http.client.spring.restclient.SpringRestClient;
import org.springframework.boot.http.client.HttpClientSettings;
import org.springframework.context.annotation.Bean;
import org.springframework.web.client.RestClient;

@Bean
HttpClientBuilder openAiChatModelHttpClientBuilder() {
    return SpringRestClient.builder()
            .restClientBuilder(RestClient.builder())
            // no SSL bundle, so the JVM's default trust store is used; the same as not setting it.
            // To use another SSL bundle: HttpClientSettings.ofSslBundle(sslBundles.getBundle("..."))
            .httpClientSettings(HttpClientSettings.defaults())
            .createDefaultStreamingRequestExecutor(false); // a chat model does not stream
}
```

Spring Boot 3 では、ブロッキングリクエストとノンブロッキングリクエストの設定は別々に設定します：

```java
import dev.langchain4j.http.client.HttpClientBuilder;
import dev.langchain4j.http.client.spring.restclient.SpringRestClient;
import org.springframework.boot.http.client.ClientHttpRequestFactorySettings;
import org.springframework.boot.http.client.reactive.ClientHttpConnectorSettings;
import org.springframework.context.annotation.Bean;
import org.springframework.web.client.RestClient;

@Bean
HttpClientBuilder openAiChatModelHttpClientBuilder() {
    return SpringRestClient.builder()
            .restClientBuilder(RestClient.builder())
            .clientHttpRequestFactorySettings(ClientHttpRequestFactorySettings.defaults())
            .clientHttpConnectorSettings(ClientHttpConnectorSettings.defaults())
            .createDefaultStreamingRequestExecutor(false);
}
```

このような Bean は、設定だけでなく、starter がそのモデルの HTTP クライアントに対して構成するすべてを置き換えます。
それ以外を維持するには、自分で渡してください：

- アプリケーションの `RestClient.Builder` を `restClientBuilder(...)` で渡します。例では新しいものを渡しており、
  アプリケーションのフィルターやインターセプターがモデルプロバイダーへのリクエストに適用されないようにしています。
- ノンブロッキングリクエスト用に、アプリケーションの `WebClient.Builder` を
  `webClientBuilder(WebClientBuilderHolder.of(webClientBuilder))` で渡します。渡さない場合は、新しい `WebClient.builder()` が使用されます。
- Spring Boot が選択した HTTP クライアントとそのカスタマイザー：`ClientHttpRequestFactoryBuilder` と
  `ClientHttpConnectorBuilder` Bean を `clientHttpRequestFactoryBuilder(...)` と `clientHttpConnectorBuilder(...)` に渡します。
- ストリーミングモデルの場合、ストリームを読み取るスレッドにコンテキスト（たとえばトレーシング、MDC、セキュリティ）を引き継ぐタスクエグゼキューターを
  `streamingRequestExecutor(...)` で渡します。starter はこれを、
  モデル Bean の名前に `TaskExecutor` を付けた名前の Bean として宣言します。たとえば `openAiStreamingChatModelTaskExecutor` です。

LangChain4j に専用の `WebClient.Builder` を与えるには、`WebClientBuilderHolder` Bean を宣言します：

```java
import dev.langchain4j.http.client.spring.restclient.WebClientBuilderHolder;
import org.springframework.context.annotation.Bean;
import org.springframework.web.reactive.function.client.WebClient;

@Bean
WebClientBuilderHolder langchain4jWebClientBuilder() {
    return WebClientBuilderHolder.of(WebClient.builder());
}
```

## オブザーバビリティ {#observability}

`ChatModel` または `StreamingChatModel`
Bean のオブザーバビリティを有効にするには、1 つ以上の `ChatModelListener` Bean を宣言する必要があります：

```java
@Configuration
class MyConfiguration {
    
    @Bean
    ChatModelListener chatModelListener() {
        return new ChatModelListener() {

            private static final Logger log = LoggerFactory.getLogger(ChatModelListener.class);

            @Override
            public void onRequest(ChatModelRequestContext requestContext) {
                log.info("onRequest(): {}", requestContext.chatRequest());
            }

            @Override
            public void onResponse(ChatModelResponseContext responseContext) {
                log.info("onResponse(): {}", responseContext.chatResponse());
            }

            @Override
            public void onError(ChatModelErrorContext errorContext) {
                log.info("onError(): {}", errorContext.error().getMessage());
            }
        };
    }
}
```

アプリケーションコンテキスト内のすべての `ChatModelListener` Bean は、
当社の Spring Boot starter によって作成されたすべての `ChatModel` および `StreamingChatModel` Bean に
自動的に注入されます。

### Micrometer メトリクス {#micrometer-metrics}
プロジェクトに `langchain4j-micrometer-metrics` 依存関係を追加します：

Maven の場合：
```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-micrometer-metrics</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```
Gradle の場合：
```gradle
implementation 'dev.langchain4j:langchain4j-micrometer-metrics:1.25.0-beta35'
```

#### Micrometer（Actuator）の設定 {#micrometer-actuator-configuration}
プロジェクトに必要な Actuator 依存関係も追加してください。
たとえば Spring Boot を使用している場合、`pom.xml` に次の依存関係を追加できます：

Maven の場合：
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```
Gradle の場合：
```gradle
implementation 'org.springframework.boot:spring-boot-starter-actuator'
```

プロパティで `/metrics` Actuator エンドポイントを有効にします。

application.properties：
```properties
management.endpoints.web.exposure.include=metrics
```
application.yaml：
```yaml
management:
  endpoints:
    web:
      exposure:
        include: metrics
```

#### `MicrometerMetricsChatModelListener` Bean の設定 {#configure-micrometermetricschatmodellistener-bean}

Spring Boot アプリケーションでは、リスナーを Bean として定義し、`MeterRegistry` を注入できます：

```java
import dev.langchain4j.micrometer.metrics.listeners.MicrometerMetricsChatModelListener;
import io.micrometer.core.instrument.MeterRegistry;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class MetricsConfig {

    @Bean
    public MicrometerMetricsChatModelListener listener(MeterRegistry meterRegistry) {
        return new MicrometerMetricsChatModelListener(meterRegistry);
    }
}
```

#### メトリクスの表示 {#view-the-metrics}

アプリケーションの `/actuator/metrics` エンドポイントにアクセスすると、メトリクスを表示できます。

たとえば、アプリケーションを `localhost:8080` で実行している場合は、
http://localhost:8080/actuator/metrics にアクセスしてメトリクスを表示できます。

##### トークン使用量メトリクス {#token-usage-metric}

トークン使用量メトリクスは次の場所で表示できます：
```
http://localhost:8080/actuator/metrics/gen_ai.client.token.usage
```

##### トークンタイプによるフィルタリング {#filtering-by-token-type}

`gen_ai.token.type` タグは、トークンが入力用か出力用かを示します：

| トークンタイプ | エンドポイント |
|------------|----------|
| 入力トークン | `/actuator/metrics/gen_ai.client.token.usage?tag=gen_ai.token.type:input` |
| 出力トークン | `/actuator/metrics/gen_ai.client.token.usage?tag=gen_ai.token.type:output` |

> **注意**：`gen_ai.client.token.usage` メトリクスはヒストグラム（DistributionSummary）です。タグなしのエンドポイントでは、すべてのトークンタイプ、モデル、プロバイダーにわたる集計統計（count、total、max）が表示されます。

<a id="micrometer-observation"></a>
### Micrometer Observation API {#micrometer-observation-api}

これは [Micrometer Observation API](https://docs.micrometer.io/micrometer/reference/observation.html) を使用して `ChatModelListener` を実装したもので、次の依存関係を追加することで、メトリクスとトレースを透過的に生成できます：

Maven の場合：
```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-observation</artifactId>
</dependency>
```
Gradle の場合：
```gradle
implementation 'dev.langchain4j:langchain4j-observation'
```

Observation リスナーを次のようにインスタンス化する必要があります……

#### ObservationChatModelListener Bean の設定 {#configure-the-observationchatmodellistener-bean}

```java
@Configuration
public class ObservationConfig {

    @Bean
    public ObservationChatModelListener listener(ObservationRegistry observationRegistry, MeterRegistry meterRegistry) {
        return new ObservationChatModelListener(observationRegistry, meterRegistry);
    }
}
```

この依存関係には、上記で説明したとおり、[SpringBoot Actuator](spring-boot-integration.md#micrometer-actuator-configuration) の設定が必要です。

SpringBoot アプリケーションにおけるその他のオブザーバビリティ要件については、次を参照してください：
[Building Your First Observed Application](https://spring.io/blog/2022/10/12/observability-with-spring-boot-3#building-your-first-observed-application)

`langchain4j-observation` ライブラリの詳細については、[オブザーバビリティのドキュメント](observability.md#micrometer-observation-api)を参照してください。


## テスト {#testing}

- [カスタマーサポートエージェントの統合テストの例](https://github.com/langchain4j/langchain4j-examples/blob/main/customer-support-agent-example/src/test/java/dev/langchain4j/example/CustomerSupportAgentIT.java)

## サポートされているバージョン {#supported-versions}

LangChain4j Spring Boot 統合には Java 17 が必要で、次の両方をサポートしています：
- **Spring Boot 4**（4.0+）— `-spring-boot4-starter` サフィックスの付いた starter を使用します
- **Spring Boot 3**（3.5+）— `-spring-boot-starter` サフィックスの付いた starter を使用します。これは [Spring Boot OSS サポートポリシー](https://spring.io/projects/spring-boot#support)に沿ったものです

両方のファミリーは同時にリリースされ、同じバージョン番号を共有します。プロジェクトの Spring Boot バージョンに合った starter のセットを選択してください。

## 例 {#examples}
- [ChatModel API](/tutorials/chat-and-language-models) を使用した[低レベル Spring Boot の例](https://github.com/langchain4j/langchain4j-examples/blob/main/spring-boot-example/src/main/java/dev/langchain4j/example/lowlevel/ChatModelController.java)
- [AI サービス](/tutorials/ai-services)を使用した[高レベル Spring Boot の例](https://github.com/langchain4j/langchain4j-examples/blob/main/spring-boot-example/src/main/java/dev/langchain4j/example/aiservice/AssistantController.java)
- [Spring Boot を使用したカスタマーサポートエージェントの例](https://github.com/langchain4j/langchain4j-examples/blob/main/customer-support-agent-example/src/main/java/dev/langchain4j/example/CustomerSupportAgentApplication.java)
