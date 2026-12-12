---
sidebar_position: 34
description: "Java で LLM アプリケーションをテスト：モックモデルによる単体テスト、AI サービスが何をしたかの確認、モデルによる回答判定、実モデルでのテスト。"
title: "Java で LLM アプリケーションをテストする"
sidebar_label: "テスト"
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# テスト {#testing}

大規模言語モデル（LLM）を利用するアプリケーションは、通常のコードよりもテストが困難です。

- モデルは同じ質問に毎回異なる回答を返す可能性があります。
- モデルの呼び出しには時間とコストがかかります。
- 回答が正しいかどうかは、完全に同じテキストかではなく、意味によって決まることがよくあります。

このページでは、`langchain4j-test` モジュール、JUnit、AssertJ を使って、このようなアプリケーションをテストする方法を説明します。

- [モデルを使わないユニットテスト](#unit-tests-without-a-model)：テストの指示どおりに回答するモックでモデルを置き換えます。高速かつ無料で、毎回同じ結果が得られます。
- [AIサービスが行ったことの確認](#checking-what-an-ai-service-did)：実行したツールとその引数、取得したソース、モデルを呼び出した回数、処理の終了方法を確認します。
- [モデルによる回答の評価](#judging-answers-with-a-model)：「予約が見つからないと伝えている」など、厳密には確認できないことをモデルに評価させます。
- [実モデルを使ったテスト](#tests-with-a-real-model)：高速なテストとの使い分けと、1 回の実行から分かることを説明します。

まず、実行されたツールの確認など、回答を評価するモデルを必要としないチェックから始めてください。低コストで正確です。それらでは確認できないことにだけ評判モデルを使用します。

:::info テストか評価か？
テストと評価は異なる問いに答えます。

- **テスト**はコードが正しく動作するかを確認します。開発中およびビルドのたびに、主にモックと自分で作成した少数のケースを使い、合否を判定します。ほとんどのテストは高速かつ低コストで、プロジェクトの初日から役立ちます。このページではテストを扱います。
- **評価**はアプリケーションの回答がどの程度優れているかを測定します。実モデルを使い、多くの場合は実際の利用から得た多数の現実的な入力に対して実行し、スコアを経時的に比較します。[評価](/tutorials/evaluation)を参照してください。
:::

:::note
`langchain4j-test` は実験的機能です。今後のリリースで API が変更される可能性があります。
:::

## セットアップ {#setup}

`langchain4j-test` をテスト依存関係に追加します。バージョンは `langchain4j-bom` から取得します。

<Tabs>
  <TabItem value="maven" label="Maven" default>
    ```xml
    <dependencyManagement>
      <dependencies>
        <dependency>
          <groupId>dev.langchain4j</groupId>
          <artifactId>langchain4j-bom</artifactId>
          <version>1.25.0</version>
          <type>pom</type>
          <scope>import</scope>
        </dependency>
      </dependencies>
    </dependencyManagement>

    <dependencies>
      <dependency>
        <groupId>dev.langchain4j</groupId>
        <artifactId>langchain4j-test</artifactId>
        <scope>test</scope>
      </dependency>
    </dependencies>
    ```
  </TabItem>
  <TabItem value="gradleGroovy" label="Gradle (Groovy)">
    ```groovy
    testImplementation platform('dev.langchain4j:langchain4j-bom:1.25.0')
    testImplementation 'dev.langchain4j:langchain4j-test'
    ```
  </TabItem>
  <TabItem value="gradleKotlin" label="Gradle (Kotlin)">
    ```kotlin
    testImplementation(platform("dev.langchain4j:langchain4j-bom:1.25.0"))
    testImplementation("dev.langchain4j:langchain4j-test")
    ```
  </TabItem>
</Tabs>

BOM を使用しない場合、`langchain4j-test` のバージョンはベータ版であることに注意してください。LangChain4j `1.25.0` には `1.25.0-beta35` が対応します。
例では、JUnit と [AIサービス](/tutorials/ai-services)を提供する `langchain4j` モジュールも使用します。

このページのすべてのアサーション（AssertJ のものを含む）は、次の 1 つの static import で利用できます。

```java
import static dev.langchain4j.test.LangChain4jAssertions.assertThat;
```

例では、[ツール](/tutorials/tools)を使って予約をキャンセルできるレンタカー会社の次の AIサービスをテストします。

```java
interface Assistant {

    @SystemMessage("You are a customer support agent of a car rental company.")
    String chat(String userMessage);
}

class BookingTools {

    private final Set<String> bookings;
    private final Set<String> cancelledBookings = new HashSet<>();

    BookingTools(String... bookingNumbers) {
        this.bookings = Set.of(bookingNumbers);
    }

    @Tool("Cancels the booking with the given booking number")
    String cancelBooking(String bookingNumber) {
        if (!bookings.contains(bookingNumber)) {
            throw ToolErrorVisibleToLlm.from("Booking " + bookingNumber + " not found");
        }
        cancelledBookings.add(bookingNumber);
        return "Booking " + bookingNumber + " is cancelled";
    }

    boolean isCancelled(String bookingNumber) {
        return cancelledBookings.contains(bookingNumber);
    }
}
```

## モデルを使わないユニットテスト {#unit-tests-without-a-model}

`MockChatModel` はテスト用の `ChatModel` です。ネットワークを必要とせず、テストの指示どおりに回答します。リクエストごとに 1 ステップとして、回答を順番に設定します。

```java
import static dev.langchain4j.test.LangChain4jAssertions.assertThat;

import dev.langchain4j.service.AiServices;
import dev.langchain4j.test.mock.MockChatModel;
import java.util.Map;
import org.junit.jupiter.api.Test;

class AssistantTest {

    @Test
    void should_cancel_the_booking() {
        MockChatModel model = MockChatModel.thatCallsTool("cancelBooking", Map.of("bookingNumber", "MS-777"))
                .thenResponds("Your booking MS-777 is cancelled.");
        BookingTools bookingTools = new BookingTools("MS-777");

        Assistant assistant = AiServices.builder(Assistant.class)
                .chatModel(model)
                .tools(bookingTools)
                .build();

        String answer = assistant.chat("Please cancel my booking MS-777");

        assertThat(bookingTools.isCancelled("MS-777")).isTrue();
        assertThat(answer).isEqualTo("Your booking MS-777 is cancelled.");
    }
}
```

次の処理が行われます。

1. AIサービスがユーザーメッセージをモデルに送信します。
2. モックが `cancelBooking` ツールの呼び出しを返します。
3. AIサービスがツールを実行し、2 番目のリクエストで結果をモデルに送信します。
4. モックがテキストを返し、AIサービスがそのテキストを返します。

ツール呼び出しと回答はテストで設定したものなので、テストは独自のコードがそれらをどう処理したかを確認します。ここでは、ツールが実際に予約をキャンセルしたかを確認しています。このようなテストは、AIサービスの設定方法、モデルに送信する内容、回答の処理方法など、モデルを取り巻くコードを確認します。実モデルが正しいツールを呼び出すか、適切に回答するかは確認しません。それらを確認するには、実モデルで [AIサービスが行ったことの確認](#checking-what-an-ai-service-did)を実行し、[評判モデル](#judging-answers-with-a-model)を使用します。

AIサービスは、ツール呼び出しの引数を同名のツールメソッド引数に渡します。ここでは `bookingNumber` です。これらの名前が認識されるのは、コードを `javac` の `-parameters` オプション付きでコンパイルした場合（Maven では `<maven.compiler.parameters>true</maven.compiler.parameters>`）、または `@P(name = "bookingNumber")` で設定した場合だけです（[パラメーター名](/tutorials/tools#parameter-name)を参照）。それ以外の場合、ツールは引数を受け取れません。この問題は、上記の `isCancelled(...)` のようにツールの効果を確認することで初めて検出できます。

スクリプトのルールは次のとおりです。

- 各 `that...` メソッドは最初のステップを持つモックを作成し（複数のメッセージを受け取るメソッドは、メッセージごとに 1 ステップ作成します）、各 `then...` メソッドはステップを追加します。
- 各ステップは 1 つのリクエストだけに回答します。最後のステップより後にリクエストが来ると、そのリクエストを表示する `IllegalStateException` が発生するため、コードが想定より多くモデルを呼び出したことを検出できます。
- 最後のステップですべての後続リクエストに回答するには、スクリプトの末尾で `thenRepeats()` を呼び出します。ツールを呼び出すステップは繰り返せません。

  ```java
  MockChatModel model = MockChatModel.thatResponds("Hello!").thenRepeats();
  ```

- モデルの失敗をコードがどう処理するか（たとえばリトライやフォールバックのロジック）をテストするには、モデルプロバイダーがスローする種類の例外でステップを失敗させます。

  ```java
  MockChatModel flaky = MockChatModel.thatFails(new InternalServerException("Service unavailable"))
          .thenResponds("Hello!");
  ```

- ステップは `thatResponds(Function<ChatRequest, AiMessage>)` を使い、リクエストから回答を計算できます。その後に `thenRepeats()` を呼ぶと、並列に到着するリクエストなど、すべてのリクエストにこの方法で回答します。
- オブジェクトを返す AIサービスメソッドの場合、`MockChatModel.thatResponds("{\"bookingNumber\": \"MS-777\"}")` のように、その JSON をモックの回答にします。デフォルトではモックが機能を報告しないため、AIサービスはユーザーメッセージにフォーマット指示を追加します。代わりに JSON Schema レスポンス形式をテストするには、`withSupportedCapabilities(Capability.RESPONSE_FORMAT_JSON_SCHEMA)` を追加します。

モックは実行されたステップと受信したリクエストを記憶するため、テストごとに新しいモックを作成してください。

### モデルが受信した内容 {#what-the-model-received}

コードがモデルに送信した内容を確認するには、モックが記録したリクエストを使用します。`requests()` はすべて、`request()` は唯一のリクエスト、`lastRequest()` は最後のリクエストを返します。

```java
assertThat(model.requests().get(0))
        .hasSystemMessageContaining("customer support agent")
        .hasLastUserMessageContaining("MS-777")
        .hasToolSpecification("cancelBooking");
```

### ストリーミング {#streaming}

`MockStreamingChatModel` は `StreamingChatModel` に対して同じ機能を提供します。各ステップは回答を複数の部分に分けてストリーミングできます。

```java
interface StreamingAssistant {

    @SystemMessage("You are a customer support agent of a car rental company.")
    TokenStream chat(String userMessage);
}
```

```java
@Test
void should_stream_the_answer() throws Exception {
    MockStreamingChatModel model = MockStreamingChatModel.thatStreams("Your booking ", "MS-777 ", "is cancelled.");

    StreamingAssistant assistant = AiServices.builder(StreamingAssistant.class)
            .streamingChatModel(model)
            .build();

    List<String> tokens = new CopyOnWriteArrayList<>();
    CompletableFuture<ChatResponse> response = new CompletableFuture<>();
    assistant.chat("Please cancel my booking MS-777")
            .onPartialResponse(tokens::add)
            .onCompleteResponse(response::complete)
            .onError(response::completeExceptionally)
            .start();

    assertThat(response.get(10, SECONDS).aiMessage().text()).isEqualTo("Your booking MS-777 is cancelled.");
    assertThat(tokens).containsExactly("Your booking ", "MS-777 ", "is cancelled.");
}
```

途中で切断されるストリームをコードがどう処理するかテストするには、最初の部分を送信した後でストリームを失敗させます。

```java
MockStreamingChatModel model = MockStreamingChatModel.thatStreams("Your booking ")
        .andFails(new RuntimeException("Connection reset"));
```

[ストリーミングおよび非同期メソッド](#streaming-and-asynchronous-methods)では、ストリーミング AIサービスをテストする、より短い方法を説明します。

### その他のモデル {#other-models}

次の各モデルに対応するモックがあります。すべて同じルールに従います。`that...` と `then...` のステップ、`thenRepeats()`、`thatFails(...)`、記録された `requests()` を利用できます。

| モック | 置き換えるモデル | 例 |
|---|---|---|
| `MockChatModel` | `ChatModel` | `MockChatModel.thatResponds("Hello!")` |
| `MockStreamingChatModel` | `StreamingChatModel` | `MockStreamingChatModel.thatStreams("Hel", "lo!")` |
| `MockEmbeddingModel` | `EmbeddingModel` | `MockEmbeddingModel.thatEmbeds(0.1f, 0.2f, 0.3f).thenRepeats()` |
| `MockScoringModel` | `ScoringModel` | `MockScoringModel.thatScores(0.9).thenRepeats()` |
| `MockModerationModel` | `ModerationModel` | `MockModerationModel.thatDoesNotFlag().thenRepeats()` |
| `MockDecisionModel` | `DecisionModel` | `MockDecisionModel.thatAnswersYesNoQuestions(question -> 0.9).thenRepeats()` |

すべてのオプションについては、モックの [Javadoc](https://docs.langchain4j.dev/apidocs/dev/langchain4j/test/mock/package-summary.html)を参照してください。

## AIサービスが行ったことの確認 {#checking-what-an-ai-service-did}

回答は AIサービスが行うことの一部にすぎません。ツールを実行し、コンテンツを取得し、モデルを複数回呼び出すこともあります。`AiServiceCapture` はコードの実行中にこれらすべてをキャプチャします。

```java
import static dev.langchain4j.test.service.AiServiceCapture.capture;
```

```java
@Test
void should_cancel_the_booking() {
    MockChatModel model = MockChatModel.thatCallsTool("cancelBooking", Map.of("bookingNumber", "MS-777"))
            .thenResponds("Your booking MS-777 is cancelled.");

    Assistant assistant = AiServices.builder(Assistant.class)
            .chatModel(model)
            .tools(new BookingTools("MS-777"))
            .build();

    AiServiceCapture capture = capture(() -> assistant.chat("Please cancel my booking MS-777"));

    assertThat(capture)
            .hasToolExecutedWith("cancelBooking", Map.of("bookingNumber", "MS-777"))
            .hasNoFailedToolExecutions()
            .hasOwnChatModelCallCount(2)
            .toolExecutions()
            .extracting(ToolExecution::result)
            .containsExactly("Booking MS-777 is cancelled");
}
```

`capture(...)` は、戻り値に関係なく、`AiServices` で作成した AIサービスのすべてのメソッドで使用できます。`capture.output()` は AIサービスが生成したもの、`capture.outputText()` はそのテキストです。これらのショートカットと `assertThat(capture)` を使用するには、ラムダ内の AIサービス呼び出しが 1 回だけでなければなりません。複数ある場合は、`capture.invocation(Assistant.class)` または `capture.invocations()` で 1 つを選択します。

`hasToolExecutedWith(...)` はツールメソッドが受け取った引数ではなく、モデルが送信した引数を確認します（上記の `-parameters` に関する説明を参照）。ツールが実際に受け取った内容は、上記のようにツールの結果または効果で確認します。

これらのチェックはモデルの回答表現に依存しないため、実モデルでも実行できます。たとえば、モデルが正しいツールを呼び出すか確認できます。実モデルは `MS-777` と `ms-777` のように、引数を複数の方法で記述することがあります。このような引数は独自の要件で確認します。

```java
assertThat(capture).hasToolExecutedWith("cancelBooking", arguments ->
        assertThat((String) arguments.get("bookingNumber")).isEqualToIgnoringCase("MS-777"));
```

よく使用するアサーションは次のとおりです。

| アサーション | 確認する内容 |
|---|---|
| `hasToolExecuted(name)` | ツールが少なくとも 1 回正常に実行された |
| `hasToolExecutedWith(name, arguments)` | ツールが正常に実行され、モデルが送信した引数に指定した引数が含まれる |
| `hasToolExecutedWith(name, requirements)` | 同上。ただし、引数が指定した要件を満たす |
| `hasToolExecutedTimes(name, times)` | ツールが指定回数だけ正常に実行された |
| `hasToolsExecutedInOrder(names...)` | ツールがこの順序で正常に実行された（間に他のツールがあってもよい）。モデルが 1 つのレスポンスで要求したツールの場合、モデルが列挙した順序 |
| `hasToolsExecutedExactlyInAnyOrder(names...)` | これらのツールだけが順不同で正常に実行され、他のツールは実行されなかった |
| `hasNoMoreToolExecutions()` | すべてのツール実行が上記のいずれかのアサーションで確認済み |
| `hasNoToolExecutions()` | ツールが実行されなかった |
| `hasToolExecutionFailed(name)` / `hasNoFailedToolExecutions()` | ツール実行が失敗した / 失敗しなかった |
| `hasRetrievedSourceContaining(text)` / `hasNoRetrievedSources()` | 取得したソースにテキストが含まれる / 取得で何も見つからなかった |
| `hasOwnChatModelCallCount(count)` / `hasOwnChatModelCallCountAtMost(max)` | AIサービスが自身のチャットモデルを指定回数 / 指定回数以下だけ呼び出した |
| `hasFinishReason(reason)` | 最終レスポンスが、たとえば `FinishReason.STOP` などの指定した理由で終了した |
| `hasSucceeded()` / `hasFailedWith(type)` / `hasFailedWithMessageContaining(text)` | 呼び出しが成功した / 指定した型のエラーで失敗した / 指定したテキストを含むエラーメッセージで失敗した |

実行済みツールに関するアサーションは、正常な実行だけをカウントします。すべての試行が成功しなければならない場合は `hasNoFailedToolExecutions()` を追加してください。AIサービスがツールなどから別の AIサービスを呼び出す場合は、最初に、その呼び出しをアサーションに含めるかを `assertThat(capture).includingNested()` または `topLevelOnly()` で選択します。すべてのアサーションについては [Javadoc](https://docs.langchain4j.dev/apidocs/dev/langchain4j/test/service/AiServiceInvocationAssert.html)を参照してください。

リクエストもキャプチャされます。たとえば `capture.lastRequest()` を使用できます。

```java
assertThat(capture.lastRequest()).hasLastUserMessageContaining("MS-777");
```

### 取得したコンテンツ {#retrieved-content}

[検索拡張生成（RAG）](/tutorials/rag)を使用する AIサービスでは、取得された内容と、それがモデルに届いたことを確認します。

```java
@Test
void should_send_the_rental_terms_to_the_model() {
    ContentRetriever rentalTerms =
            query -> List.of(Content.from("Cancellations are free up to 24 hours before pick-up."));

    Assistant assistant = AiServices.builder(Assistant.class)
            .chatModel(MockChatModel.thatResponds("Yes, up to 24 hours before pick-up."))
            .contentRetriever(rentalTerms)
            .build();

    AiServiceCapture capture = capture(() -> assistant.chat("Can I cancel for free?"));

    assertThat(capture).hasRetrievedSourceContaining("24 hours");
    assertThat(capture.lastRequest()).hasLastUserMessageContaining("Cancellations are free");
}
```

独自のテストでは、アプリケーションのコンテンツリトリーバーを使用し、実際に取得した内容をテストで確認してください。

### 失敗 {#failures}

ツールが例外をスローしたときの動作は、AIサービスのツール実行エラーハンドラーによって決まります（[エラー処理](/tutorials/tools#error-handling)を参照）。たとえば `ToolExecutionErrorHandler.failInvocationUnlessVisibleToLlm()` で明示的に設定してください。不明な予約に対して `cancelBooking` がスローする例外のように、`ToolErrorVisibleToLlm` を実装する例外はモデルに送信され、その後モデルが回答できるため、呼び出しは成功します。それ以外の例外では呼び出しが失敗します。ハンドラーを設定しない場合、同期メソッドと `TokenStream` メソッドはすべての例外メッセージをモデルに送信するため、アプリケーションの内部情報が公開される可能性があります（[ツール実行エラーの処理](/tutorials/tools#handling-tool-execution-errors)を参照）。

失敗したツール実行を確認します。

```java
@Test
void should_not_cancel_an_unknown_booking() {
    MockChatModel model = MockChatModel.thatCallsTool("cancelBooking", Map.of("bookingNumber", "MS-999"))
            .thenResponds("I could not find booking MS-999.");

    Assistant assistant = AiServices.builder(Assistant.class)
            .chatModel(model)
            .tools(new BookingTools("MS-777"))
            .toolExecutionErrorHandler(ToolExecutionErrorHandler.failInvocationUnlessVisibleToLlm())
            .build();

    AiServiceCapture capture = capture(() -> assistant.chat("Please cancel my booking MS-999"));

    assertThat(capture).hasSucceeded().hasToolExecutionFailed("cancelBooking");
}
```

AIサービス自体が失敗すると、`capture(...)` はそのエラーをスローします。テストで想定する失敗を確認するには、`captureExpectingFailure(...)`（これも `AiServiceCapture` の static import）を使用します。

```java
@Test
void should_fail_when_the_model_is_unavailable() {
    Assistant assistant = AiServices.create(
            Assistant.class, MockChatModel.thatFails(new InternalServerException("Service unavailable")));

    AiServiceCapture capture = captureExpectingFailure(() -> assistant.chat("Please cancel my booking MS-777"));

    assertThat(capture).hasFailedWith(InternalServerException.class);
}
```

コードがリトライなどで失敗から回復した場合でも、`capture(...)` はエラーをスローします。リトライとフォールバックのロジックは、`capture(...)` を使わずに、その結果をテストしてください。

### ストリーミングおよび非同期メソッド {#streaming-and-asynchronous-methods}

ストリーミングおよび非同期メソッドの場合も、`capture(...)` は AIサービスが完了してから戻ります。ラムダ内で `TokenStream` を開始します。

```java
@Test
void should_stream_the_answer() {
    StreamingAssistant assistant = AiServices.builder(StreamingAssistant.class)
            .streamingChatModel(MockStreamingChatModel.thatStreams("Your booking ", "MS-777 ", "is cancelled."))
            .build();

    AiServiceCapture capture = capture(
            () -> assistant.chat("Please cancel my booking MS-777").ignoreErrors().start());

    assertThat(capture.outputText()).isEqualTo("Your booking MS-777 is cancelled.");
}
```

`ignoreErrors()` は、`TokenStream` に `onError` ハンドラーがないことを伝えるだけです。ストリームが失敗した場合、`capture(...)` は引き続きエラーをスローします。

ラムダが返す `CompletableFuture` の完了は待機されます。ラムダが Mutiny の `Multi` または `Uni`、Reactor の `Flux` または `Mono` を返す場合、`capture(...)` が購読して最後まで読み取ります。自分では購読せず、そのまま返し、要素は `capture.lambdaOutputItems()` で取得してください。

`capture(...)` は、ラムダを実行するスレッドで呼び出された AIサービスと、そのサービスがツールなどから続けて呼び出す AIサービスをキャプチャします。実行中のサーバーへの HTTP リクエストや `@Async` メソッドなど、別のスレッドで呼び出された AIサービスはキャプチャしません。そのため、並列実行されるテストが互いの AIサービスを認識することはありません。`capture(...)` は AIサービスが完了するまでブロックするため、イベントループスレッドではなく、必ずテストスレッドで呼び出してください。詳細は [Javadoc](https://docs.langchain4j.dev/apidocs/dev/langchain4j/test/service/AiServiceCapture.html)を参照してください。

## Quarkus と Spring Boot での使用 {#in-quarkus-and-spring-boot}

- Quarkus アプリケーションでは、[Quarkus LangChain4j のテストガイド](https://docs.quarkiverse.io/quarkus-langchain4j/dev/testing.html)を参照してください。
- Spring Boot アプリケーションでは、Spring Boot Integration ページの[テスト](/tutorials/spring-boot-integration#testing)を参照してください。

## モデルによる回答の評価 {#judging-answers-with-a-model}

厳密に確認できないこともあります。実モデルは、ある実行では「I could not find booking MS-999」、次の実行では「There is no booking with the number MS-999」と書く可能性があります。評判モデルは、自然言語で記述した基準をテキストが満たすか確認するモデルです。このアプローチは一般に LLM-as-a-judge と呼ばれます。高性能なモデルから作成します。

```java
ChatModel judgeModel = OpenAiChatModel.builder()
        .apiKey(System.getenv("OPENAI_API_KEY"))
        .modelName("gpt-6.1-terra")
        .strictJsonSchema(true)
        .build();

Judge judge = Judge.from(judgeModel);
```

1 つの評判モデルを複数のテストで共有できます。実モデルで動作する AIサービスのテストで使用してください。ここでは上記の `new BookingTools("MS-777")` を使用するため、予約 MS-999 は存在しません。

```java
@Test
void should_say_that_the_booking_does_not_exist() {
    String answer = assistant.chat("Please cancel my booking MS-999");

    judge.assertThat(answer)
            .given("Please cancel my booking MS-999")
            .satisfies("says that booking MS-999 cannot be found", "does not say that a booking was cancelled");
}
```

`given(...)` は、そのテキストが何に回答しているかを評判モデルに伝えます。少なくとも 1 つの基準が満たされないとアサーションが失敗し、メッセージには満たされなかった各基準に対する評判モデルの理由が表示されます。

```
Expected the text to satisfy 2 criteria, but 2 did not:

Criterion: says that booking MS-999 cannot be found
Verdict: NOT_SATISFIED: The response says that booking MS-999 is cancelled, not that it cannot be found.

Criterion: does not say that a booking was cancelled
Verdict: NOT_SATISFIED: The response says that booking MS-999 is cancelled.

Text:
Your booking MS-999 is cancelled.

User message:
Please cancel my booking MS-999
```

評判モデルが確信できない場合（`NOT_SURE`）も、満たされていないものとして扱われます。

### チャットモデルまたは意思決定モデルを評判モデルにする {#chat-model-or-decision-model-as-the-judge}

- `ChatModel` から作成した評判モデルは、上記のように各判定の理由を説明します。モデルは JSON Schema レスポンス形式をサポートしている必要があります。1 つのアサーションのすべての基準は 1 回のリクエストで評価されます。`Judge.from(judgeModel).withOneRequestPerCriterion()` を使用すると、基準ごとに独立したリクエストを使うため、基準同士が影響しませんが、コストは高くなります。
- [`DecisionModel`](/tutorials/decision-models) から作成した評判モデルは、各基準を満たす確率を回答します。確率が 0.5 以上なら基準に合格します。`Judge.from(decisionModel).withThreshold(0.7)` で変更できます。モデルごとに確率の較正方法が異なるため、自分でラベル付けした回答を使ってしきい値を選択してください（[確率と信頼度](/tutorials/decision-models#probabilities-and-confidence)を参照）。この評判モデルは理由を示さず、会話と独立したソースを同時に受け取ることもできません。その場合はソースを会話に含めてください。

```java
Judge judge = Judge.from(decisionModel);

judge.assertThat(answer).satisfies("says that booking MS-999 cannot be found");
```

### 適切な基準の記述 {#writing-good-criteria}

曖昧な基準では判定が一貫しません。

- 実際の回答から基準を見つけます。通常とは異なる質問も含む現実的な質問で AIサービスを実行し、回答を読み、見つかった誤りの種類ごとに基準を記述します。
- 問題になり得ることごとに 1 つの基準を記述します。
- 「質問に回答している」ではなく「返品期間が 14 日だと述べている」のように、意図を正確に記述します。
- 期待する回答が分かっている場合、回答に含める必要がある事実ごとに基準を作成します。
- 基準の意味に異論があり得る場合は、満たす場合と満たさない場合を明記します。

```java
judge.assertThat(answer)
        .given("Please cancel my booking MS-999")
        .satisfies(JudgeCriterion.from("offers a next step")
                .satisfiedWhen("it suggests what the customer can do now, for example check the booking number")
                .notSatisfiedWhen("it only says that the booking cannot be found"));
```

### 根拠と会話 {#grounding-and-conversations}

RAG の回答が取得したソースに書かれていることだけを述べ、事実を捏造（ハルシネーション）していないことを確認するには、ソースを評判モデルに渡します。

```java
AiServiceCapture capture = capture(() -> assistant.chat("Can I cancel for free?"));

judge.assertThat(capture.outputText())
        .given("Can I cancel for free?")
        .basedOnContents(capture.invocation().sources())
        .satisfies("contains only claims that are stated in the sources");
```

「is supported by the sources」よりもこの表現を推奨します。テキストにソースにない主張が追加されていても、評判モデルは前者を合格にすることがよくあります。

ツール呼び出しとその結果を含む会話のコンテキストで回答を評価するには、AIサービスがモデルに送信した最後のリクエストのメッセージを評判モデルに渡します。

```java
AiServiceCapture capture = capture(() -> assistant.chat("Please cancel my booking MS-777"));

judge.assertThat(capture.outputText())
        .given(capture.lastRequest().messages())
        .satisfies("confirms the cancellation only if the cancelBooking tool reported success");
```

これらのメッセージ内の画像やその他のメディアも評判モデルに送信されるため、そのモデルが対応している必要があります。

評判モデルが受け取る指示を変更するには、チャット評判モデルでは `withSystemMessage(...)` で独自のシステムメッセージを渡し、意思決定評判モデルでは `withQuestion(...)` で各基準に対する独自の質問を渡します。複数の評判モデルによる投票など、別の方法で評価するには `Judge` を実装してください。`judge.assertThat(...)` はすべての実装で機能します。

### 評判モデルの選択 {#choosing-the-judge-model}

評判モデルは誤ることがあり、判定も実行ごとに変わる可能性があります。

- 高性能なモデルを使用します。
- アプリケーションが使うモデルとは異なるファミリーのモデルを推奨します。
- 結果を比較可能に保つため、プロバイダーが新しいモデルに切り替えられるエイリアスではなく、特定のモデルバージョンを固定します。プロバイダーは数か月後にバージョンを廃止するため、非推奨情報を確認し、古いバージョンが停止する前に新しいバージョンへ移行してください。
- 現在の多くのモデルは、デフォルトの temperature だけを受け入れる推論モデルです。そのようなモデルには設定しないでください。設定可能なモデルでは temperature を 0 にすると判定の変動を減らせますが、完全にはなくなりません。
- チャットモデルでは、プロバイダーが対応している場合、上記の例のように strict JSON Schema を有効にします。

アサーションのたびに評判モデルが呼び出されるため、他のモデル呼び出しと同様に時間とコストがかかります。コストを追跡するには、チャット評判モデルに [`ChatModelListener`](/tutorials/observability#chat-model-observability) を追加するか、意思決定評判モデルに `DecisionModelListener` を追加します。

## 実モデルを使ったテスト {#tests-with-a-real-model}

- **まず評判モデルを必要としないチェックを実行します。** モックを使うユニットテストはビルドのたびに実行します。実モデルと評判モデルを使うテストは、たとえば統合テストとして実行頻度を下げます。Maven Failsafe プラグインで実行する `*IT` クラスにします（プラグインをビルドに追加してください。デフォルトのテスト実行では `*IT` クラスは実行されません）。
- **API キーがない場合はスキップします。** これにより、キーのないビルドも成功します。たとえばテストクラスに `@EnabledIfEnvironmentVariable(named = "OPENAI_API_KEY", matches = ".+")` を付けます。
- **1 回の実行で結論を出すことはできません。** 実モデルを使うテストは、コードが同じでも、モデルが毎回異なる回答を返すため、今日は成功し明日は失敗することがあります。繰り返し実行と多数の入力で回答が良くなる頻度を測定するのが[評価](/tutorials/evaluation#repeated-runs)です。
- **絶対に起きてはならないことを頻度に頼らないでください。** たとえば、別の顧客の予約をキャンセルすることです。毎回、評判モデルを使わずに `cancelBooking` が実行されていないことを確認するか、さらに望ましくはコードで防止してください。
- **アプリケーションと評判モデルの両方のモデルバージョンを固定します。** プロバイダーがモデル名を新しいモデルに切り替えたことで、テストが突然失敗し始めるのを防ぎます。

## ガードレールのテスト {#testing-guardrails}

`langchain4j-test` には[ガードレール](/tutorials/guardrails)用のアサーションもあります。[入力ガードレールのユニットテスト](/tutorials/guardrails#unit-testing-input-guardrails)と[出力ガードレールのユニットテスト](/tutorials/guardrails#unit-testing-output-guardrails)を参照してください。
[ツールガードレール](/tutorials/tool-guardrails)用の同様のアサーションはありません。[ツールガードレールのユニットテスト](/tutorials/tool-guardrails#unit-testing-tool-guardrails)に示すように、結果を通常のアサーションでテストしてください。
