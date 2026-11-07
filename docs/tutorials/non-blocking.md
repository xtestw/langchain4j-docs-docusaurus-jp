---
sidebar_position: 36
---

# ノンブロッキングかつリアクティブ
:::note
非同期およびリアクティブなサポートは実験的なものです。このページの非同期 API とリアクティブ API は次のとおりです。
注釈`@Experimental`;
API と動作は将来のリリースでも変更される可能性があります。同期 API と `TokenStream` API は影響を受けません。
:::

デフォルトでは、AI サービスを呼び出すと、対話全体の呼び出し元スレッド (LLM 呼び出し、ツール) がブロックされます。
実行、チャット メモリ アクセス、ガードレールはすべて、メソッドが返される前に発生します。それはシンプルでうまくいきます
ほとんどのアプリケーションに対応します。
リアクティブスタック (Quarkus/Mutiny、Vert.x、Spring WebFlux) 上に構築している場合、または駆動するために 1 つのスレッドが必要な場合
多くの同時インタラクションがある場合でも、LangChain4j はブロックせずに同じインタラクションを実行できます。を宣言することで選択します。
AI サービス メソッドの **戻り値の型** が異なります。インターフェイスに関するその他の変更はありません。
## 4 つのモード
|戻り値の型 |自然 |
|---|---|
| `String`、POJO、`Result<T>`、… |同期、呼び出しスレッドをブロックします。
| `TokenStream` |コールバック経由のストリーミング |
| `CompletableFuture<T>`、`CompletionStage<T>` | 1 つの応答、ノンブロッキング |
| `Flow.Publisher<AiServiceStreamingEvent>`、`Flow.Publisher<String>` |イベントのストリーム、ノンブロッキング |
```java
interface Assistant {

    // synchronous
    String chat(String message);

    // one response, without blocking the caller
    CompletableFuture<String> chatAsync(String message);

    // the answer, streamed token by token
    Flow.Publisher<String> chatStreaming(String message);

    // everything that happens during the interaction, as events
    Flow.Publisher<AiServiceStreamingEvent> chatEvents(String message);
}
```

## ブロックせずに 1 つの応答を取得する
```java
CompletableFuture<String> future = assistant.chatAsync("Tell me a joke");

future.thenAccept(System.out::println);
```

今後のキャンセル (`future.cancel(true)`) は呼び出し側を解放し、それ以上の LLM ラウンドを停止して、
実行中の HTTP 呼び出しの中止をベストエフォートで試行します。
:::note
将来はモデル独自のスレッドで完了します。HTTP モデルの場合、トランスポートの I/O ワーカーが、
応答。したがって、明示的な実行プログラム (`thenApply`、`thenAccept` など) なしでアタッチされた継続は、次のように実行されます。
このスレッドでは、ブロッキングによってすべての実行中の呼び出しのスループットが低下します。継続をノンブロッキングに保つか、パスします
あなた自身の `Executor`: `future.thenApplyAsync(fn, executor)`。
:::

## 回答をストリーミングする`Flow.Publisher<String>` を返すメソッドは、回答のテキストをチャンクごとにストリーミングします。
```java
Flow.Publisher<String> publisher = assistant.chatStreaming("Tell me a joke");
```

パブリッシャーは**コールド**です。あなたが購読するまで何も起こりません。購読するたびに新しいインタラクションが開始されます。
## 起こったことすべてをストリーミング`Flow.Publisher<AiServiceStreamingEvent>` は、回答テキストだけでなく、インタラクション全体を表示します - 同じです
コールバックベースの `TokenStream` が提供する情報:
|イベント |意味 |
|---|---|
| `PartialResponseEvent` |答えの一部 |
| `PartialThinkingEvent` |モデルの推論の一部 |
| `PartialToolCallEvent`、`CompleteToolCallEvent` |ツール呼び出しがアセンブルされ、完了しました。
| `BeforeToolExecutionEvent`、`AfterToolExecutionEvent` |実行しようとしているツールとその結果 |
| `IntermediateResponseEvent` | 1 つのツール呼び出しラウンドを終了した応答 |
| `RetrievedContentsEvent` | RAG によって取得されたコンテンツ |
| `ToolCompensatedEvent` |インタラクションがキャンセルまたは失敗した後、完成したツールが補正されました。
| `RawEvent` |プロバイダー固有のイベント LangChain4j はマップされません。
| `FinalResponseEvent` |最終的な答え |
```java
assistant.chatEvents("What is the weather in Munich?").subscribe(new Flow.Subscriber<>() {

    @Override
    public void onSubscribe(Flow.Subscription subscription) {
        subscription.request(Long.MAX_VALUE);
    }

    @Override
    public void onNext(AiServiceStreamingEvent event) {
        // the event types are nested in AiServiceStreamingEvent:
        // import dev.langchain4j.service.AiServiceStreamingEvent.PartialResponseEvent;
        if (event instanceof PartialResponseEvent partial) {
            System.out.print(partial.partialResponse().text());
        }
    }

    @Override
    public void onError(Throwable error) { }

    @Override
    public void onComplete() { }
});
```

新しいイベント タイプは時間の経過とともに追加される可能性があるため、認識されないイベント タイプは適切に処理してください。網羅的なタイプを記述しないでください。
デフォルトのブランチなしで切り替えます。
:::note
`onNext` ではブロックしないでください。イベントは、それを生成したスレッド (モデルのトランスポート I/O ワーカー) で配信されます。
トークンレベルのイベントの場合は、ツール実行イベントの場合はツール呼び出しを完了したスレッドです。重い負荷をオフロードする
イベントごとに独自の `Executor` に合わせて作業します。イベントは境界付きバッファーを介して中継されるため、遠く離れたサブスクライバーは
無制限にバッファリングするのではなく、十分に遅れて `IllegalStateException` で終了します。サイズのデフォルトは 16384 イベントです。
`AiServices.builder(...).streamingBufferSize(int)` で設定可能。
:::

## サードパーティのリアクティブ型AI Service メソッドは JDK タイプ (`CompletableFuture` および `Flow.Publisher`) を返すため、API は次のような制約を受けません。
特定のリアクティブ プログラミング ライブラリ。
リアクター タイプは、`langchain4j-reactor` モジュールを通じてサポートされます (単一応答モードの場合は `Mono<T>`)。
リアクティブ型の場合は `Flux<AiServiceStreamingEvent>` です。依存関係を追加するだけで十分です。アダプターの登録
`ServiceLoader`経由で自分自身。
```java
interface Assistant {

    Mono<String> answer(String userMessage);

    Flux<AiServiceStreamingEvent> events(String userMessage);
}
```

:::note
Mutiny の `Uni`/`Multi` はまだサポートされていません。継ぎ目はそこにあります - `CompletableFutureAdapter` と
`PublisherAdapter` SPI は `ServiceLoader` 経由で検出されますが、それらに対応するアダプターは同梱されていないため、そのような宣言をします
戻り値の型は現在失敗しています。 `CompletableFuture` または `Flow.Publisher` を使用し、通話サイトで適応させます。
:::

`Flux<String>` は、同じモジュール内の古い `TokenStream` ベースのアダプターによって提供されます。「`Flux<String>`」を参照してください。
[AI Services](/tutorials/ai-services#flux)。これはこの機能よりも前から存在しており、非ブロッキング パスの一部ではありません。
ここで説明されており、すべてのプロバイダーで動作します。
## ノンブロッキングである必要があるものノンブロッキングはすべての層で保持する必要があります。どこででもブロッキング ステップが行われると、通話全体が再びブロッキングされます。各層
には、既存のブロッキング メソッドと並行して非同期の対応物があります。
|レイヤー |ブロッキング |非ブロッキング対応物 |
|---|---|---|
|チャットモデル | `chat(ChatRequest)` | `chatAsync(ChatRequest)` および `chat(ChatRequest)` は、`StreamingChatModel` で `Publisher` を返します。
|埋め込みモデル | `embed(...)` | `embedAsync(...)` |
|スコアリングモデル | `scoreAll(...)` | `scoreAsync(...)` |
|チャットメモリ | `add`、`messages`、`set` | `addAsync`、`messagesAsync`、`setAsync` |
|チャットメモリストア | `getMessages`、`updateMessages`、`deleteMessages` | `getMessagesAsync`、`updateMessagesAsync`、`deleteMessagesAsync` |
|ガードレール | `validate(...)` | `validateAsync(...)` |
|ツール | `ToolExecutor.execute(...)` | `ToolExecutor.executeAsync(...)` |
|ラグ | `RetrievalAugmentor.augment(...)`、レトリーバー、ルーター、アグリゲーター、クエリ トランスフォーマー | `augmentAsync(...)`、`retrieveAsync(...)`、`routeAsync(...)`、`aggregateAsync(...)`、`transformAsync(...)` |
|埋め込みストア | `search(...)` | `searchAsync(...)` |
|ウェブ検索 | `search(...)` | `searchAsync(...)` |
| MCP | `McpClient.executeTool(...)` | `executeToolAsync(...)` |
|ガードレールの実行 | `ChatExecutor.execute(...)` | `ChatExecutor.executeAsync(...)` |
| HTTPクライアント | `execute(...)` | `executeAsync(...)`、`stream(...)` |
対応するコンポーネントを実装していないコンポーネントは、静かにブロックするのではなく **大声で失敗します**。
future または Publisher は、コンポーネント名とメソッドが欠落している `AsyncNotSupportedException` で失敗します。
`AsyncNotSupportedException` は `UnsupportedFeatureException` であるため、1 つの catch 句で両方のフレーバーをカバーできます。
「サポートされていません」となり、再試行されることはありません。
## 回避できないブロックコードツールは一般的なケースです。データベースまたはブロッキング HTTP API を呼び出すツールをノンブロッキングにすることはできません。そんな
ツールはオフロードされるため、モデル自体のスレッドがブロックされることはありません。
:::note
Java 21 以降では、オフロード エグゼキュータが仮想スレッドを作成するため、ブロッキング ツールが *仮想* スレッドをパークします。
キャリアを占有するのではなく、キャリアからアンマウントされます。 LangChain4j は Java 17 をターゲットにしており、Java 17 ～ 20 でも同じです
executor は **プラットフォーム スレッドの無制限のプール**であり、負荷がかかるとまったく異なるリソース プロファイルになります。を供給してください
それが重要な場合は、独自の境界 `Executor` (以下を参照) を使用してください。
:::

これは `@Tool` アノテーション付きメソッドに適用されます。 `executeAsync` をオーバーライドしない手書きの `ToolExecutor`
オプトインしていない他のコンポーネントと同様に、代わりに `AsyncNotSupportedException` で大声で失敗します。
ツールは、デフォルトでは非同期モードとリアクティブ モードで **同時に**実行されます。一度に 1 つずつ実行するには、
シングルスレッドエグゼキュータ:
```java
AiServices.builder(Assistant.class)
        .chatModel(model)
        .tools(new MyTools())
        .executeToolsConcurrently(Executors.newSingleThreadExecutor())
        .build();
```

RAG の場合、`retrieveAsync` を実装していない取得者は、サイレントにブロックするのではなく、デフォルトで失敗します。選択する
代わりに `DefaultRetrievalAugmentor` の `offloadBlocking(true)` を使用してオフロードするか、
`EmbeddingStoreContentRetriever`。
## 同期モードとは異なるデフォルト非同期モードとリアクティブ モードは、単に別のスレッドで同じ対話を行うだけではありません。いくつかのデフォルトは次のとおりです。
意図的に違う。既存のメソッドを移行する場合は、これらを確認する必要があります。
| |同期 / `TokenStream` | `CompletableFuture` / `Flow.Publisher` |
|---|---|---|
|複数のツール呼び出し | **順次** | **同時に実行** |
|ツール **実行** エラー | LLM に返送される |例外が `ToolErrorVisibleToLlm` を実装しない限り、**呼び出しは失敗します**。
|ツール **引数解析** エラー | **呼び出しは失敗します** | LLM に返送される |
| `@Moderate` |サポートされています | AI サービスの作成時に拒否されました |
## # ツールエラー2 つのツール エラーのデフォルトは意図的に逆になっています。 *実行*失敗を LLM に送信すると、バグが隠蔽されます。
あなたからのツールを提供し、モデルにそれを中心とした答えを考案するよう促すため、非同期モードは呼び出しに失敗します。
代わりに、例外自体が LLM に通知される内容を通知しない限り、
(参照[`ToolErrorVisibleToLlm`](/tutorials/tools#deciding-per-exception-what-the-llm-sees)）。一方、不正な *argument* 文字列はモデルが生成したものであり、通常は修正できます。
と言われた場合、呼び出しは失敗せずに送り返されます。
どちらも引き続き構成可能であり、明示的に構成されたハンドラーがすべてのモードで使用されます。
```java
AiServices.builder(Assistant.class)
        .chatModel(model)
        .tools(new MyTools())
        .toolExecutionErrorHandler(myExecutionErrorHandler)
        .toolArgumentsErrorHandler(myArgumentsErrorHandler)
        .build();
```

これらのハンドラーで何ができるかについては、[Error Handling](/tutorials/tools#error-handling) を参照してください。
## # ツールの同時実行性これらのモードではツールは常に `Executor` で実行されるため、1 つの LLM 応答内の複数のツール呼び出しが同時に実行されます。
時間。ツールを同時に実行するのが安全でない場合は、シングルスレッド エグゼキュータを渡します。
`executeToolsConcurrently(Executors.newSingleThreadExecutor())`。
## # イベントの順序付けリアクティブ パスでは、ツールは `CompleteToolCallEvent` が発行されるとすぐに開始されるため、残りのパスとオーバーラップします。
ラウンド。したがって、ラウンドの `BeforeToolExecutionEvent` / `AfterToolExecutionEvent` は、**前**に到着する可能性があります。
ラウンドの`IntermediateResponseEvent`。 `IntermediateResponseEvent` をバリアとしてではなく、ラウンドごとのマーカーとして扱います
ラウンドのすべてのツール イベントが先行すること。コールバックベースの `TokenStream` は常に中間を報告します。
まず応答。
## エグゼキューターの制御とコンテキストの伝播LangChain4j が実行されるすべての場所で、呼び出し元のスレッドから処理が行われます - 同時ツール呼び出し、オフロードされた取得、再試行バックオフ
— 1 つのプラグ可能なシーム `ExecutorProvider` SPI からエグゼキュータを取得します。
```java
public interface ExecutorProvider {

    Executor executor();

    default CapturedContext captureContext() {
        return CapturedContext.NONE;
    }
}
```

`ServiceLoader` 経由で登録するか、テストや非 DI アプリケーションの場合はプログラムで登録します。
```java
ExecutorProvider.set(() -> myExecutor);
```

これがない場合、LangChain4j は Java 21 以降で仮想スレッドごとのタスク エグゼキュータを使用します。
Java 17-20 のプラットフォーム スレッド プール。
:::note
単一の呼び出しは複数のスレッドをまたぐため、アンビエント `ThreadLocal` 状態 - MDC ロギング コンテキスト、トレース スパン、
セキュリティ コンテキスト - 完全同期モードのように自動的に伝播されません**。それを実現するには
作業に従って、`captureContext()` を実装します。 LangChain4j は呼び出しごとに 1 回、呼び出し元のスレッド上でこれを呼び出します。
AI サービス メソッドを使用し、呼び出しによって実行プログラムにオフロードされるすべてのタスク (ツール、ブロック RAG ステージ、
モデレーション）を取得したコンテキストを使用して。 `ExecutorProvider.set(() -> myExecutor)` で登録されたラムダでは次のことはできません
したがって、代わりに、たとえば Micrometer コンテキスト伝播を使用してクラスを登録します。
```java
import dev.langchain4j.spi.CapturedContext;
import dev.langchain4j.spi.ExecutorProvider;
import io.micrometer.context.ContextSnapshotFactory;
import java.util.concurrent.Executor;

public class ContextPropagatingExecutorProvider implements ExecutorProvider {

    private static final ContextSnapshotFactory CONTEXT_SNAPSHOT_FACTORY = ContextSnapshotFactory.builder().build();

    @Override
    public Executor executor() {
        return null; // keeps the built-in default
    }

    @Override
    public CapturedContext captureContext() {
        return CONTEXT_SNAPSHOT_FACTORY.captureAll()::wrap;
    }
}
```

```java
ExecutorProvider.set(new ContextPropagatingExecutorProvider());
```

OpenTelemetry では、`captureContext()` は `return Context.current()::wrap;` です。マイクロプロファイルコンテキストあり
伝播:
```java
private static final ThreadContext THREAD_CONTEXT = ThreadContext.builder().build();

@Override
public CapturedContext captureContext() {
    Executor callerContext = THREAD_CONTEXT.currentContextExecutor();
    return task -> () -> callerContext.execute(task);
}
```

`captureContext()` は呼び出されるたびに呼び出されるため、安価でなければなりません。返される `CapturedContext` はラップされる可能性があります
複数のタスクが同時に実行され、ラップされた各タスクはスレッドの以前のコンテキストを復元する必要があります。
完了時に実行されます: タスクはプールされたスレッドで実行されるため、残されたコンテキストが無関係なタスクに漏洩します。
上記の例は次のルールに従っています。
注意すべき点:
- コンテキスト伝播エグゼキュータ単独 (`ManagedExecutor`、`TaskDecorator` でラップされたエグゼキュータ、
  `Context.taskWrapping(executor)`, …) だけでは十分ではありません。タスクを *送信* するスレッドのコンテキストをキャプチャします。
  オフロードされた作業のほとんどは、モデルが応答した後に、応答を提供したスレッドから送信されます。それ
  `captureContext()` と組み合わせることができます: タスクはキャプチャされたコンテキストで実行されます。
- LangChain4j がオフロードしない作業 (ガードレール、チャット メモリ、リスナー、ストリーミング コールバック) が実行されます
  現在のスレッドであり、キャプチャされたコンテキストを取得しないスレッド。
- AI サービス呼び出しの外部でオフロードされた作業は、バックオフの再試行、モデル化されたスレッドのどちらも取得できません。
  統合は自動的に開始され (ストリーミング応答を読み取るためなど)、並列エージェントと非同期エージェントが
  `langchain4j-agentic`の。コンテキストが必要な場合は、`captureContext()` とコンテキスト伝播エグゼキューターを組み合わせます。
  そこに。
- `Flow.Publisher`、`Mono`、または `Flux` を返すメソッドの場合、コンテキストはメソッドの呼び出し時に取得されます。
  結果がサブスクライブされたとき。
- キャプチャされたコンテキストは呼び出しの間保持されるため、オフロードされた作業はリクエスト後にコンテキストを使用して実行される可能性があります。
  開始した呼び出しが完了しました (たとえば、それ以降のセッションのセキュリティ コンテキストを使用して)
  終了しました）。
- `ExecutorProvider` のみがコンテキストをキャプチャします。 AI サービスに渡されるエグゼキュータ上で実行されるツール (
  `executeToolsConcurrently(executor)`) は、キャプチャしたコンテキストを使用して引き続き実行されます。
- `AiServices` で作成された AI サービスに適用されます。独自の AI サービス実装を構築するフレームワーク
  コンテキストをどのように伝播するかを自ら決定します。
`InvocationContext` は影響を受けません。これは、スレッドローカルを介してではなく、パラメータとして明示的に渡されます。それ
`parentInvocationId()` はキャプチャされたコンテキストによっても伝送されません。を参照してください。
[Linking nested invocations](/tutorials/observability#linking-nested-invocations)。
:::

## モデルリスナーはブロックしてはなりません`ChatModelListener` および `EmbeddingModelListener` コールバックはモデル自体のスレッドで同期的に呼び出され、
オフロードされることはありません。非同期およびリアクティブ API では、トランスポートの I/O ワーカーを意味します。というリスナーが
ブロッキング I/O を実行すると、ワーカーが停止し、実行中の呼び出しごとにスループットが低下します。そのような作業をオフロードします。
コールバック内から独自のエグゼキューターに送信します。 [Observability](/tutorials/observability) を参照してください。
## プロバイダーのサポート
:::warning
* *ノンブロッキング モードは、それを実装したプロバイダーでのみ機能します。**
他のプロバイダーに対する `CompletableFuture` または `Flow.Publisher` 戻り値の型はコンパイルされ、次の時点で失敗します。
コンポーネントと欠落しているメソッドを指定する `AsyncNotSupportedException` を含むランタイム。サイレントなんてないよ
ブロッキング呼び出しへのフォールバック — それがポイントですが、使用できる戻り値の型は、
プロバイダー。
:::

サポートはプロバイダーごとにオプトインされており、段階的に展開されます。今日：
|プロバイダー | (`chatAsync`) | `Flow.Publisher` (リアクティブ `chat`) |
|---|---|---|
| OpenAI — チャット補完 | ✅ | ✅ |
| OpenAI — レスポンス | ✅ | ✅ |
|人類 | ✅ | ✅ |
|岩盤 | ✅ | ✅ |
|他のプロバイダーごと | ❌ | ❌ |
チャット モデルを超えて: OpenAI は非同期埋め込み (`embedAsync`)、Cohere 非同期スコアリングを実装します。
(`scoreAsync`) および Tavily 非同期 Web 検索 (`searchAsync`)。
オプトインしていないプロバイダーは、同期 API および `TokenStream` API には影響を受けず、動作し続けます。
まさに前と同じように。
## # 同じことが通話内の他のすべてに当てはまりますこのモードをサポートするチャット モデルは必要ですが、十分ではありません。
インタラクションも同様に呼び出しに失敗します。実際には、それは次のことを意味します。
|コンポーネント |実装する必要があるもの |バンドルされた実装 |
|---|---|---|
|チャットメモリ |`addAsync` / `messagesAsync` / `setAsync` | `MessageWindowChatMemory`そして`InMemoryChatMemoryStore`すでにそうしています |
|ガードレール |`validateAsync`| none — たとえ I/O を行わない場合でも、作成したガードレールはそれをオーバーライドする必要があります。
|コンテンツ取得装置、クエリルーター、アグリゲーター |`retrieveAsync`, `routeAsync`, `aggregateAsync`|代わりにオフロードを選択してください`offloadBlocking(true)`|
|埋め込みストア |`searchAsync`|上記のように、レトリバーを介して`offloadBlocking(true)`|
|カスタム`ToolExecutor` | `executeAsync` | `@Tool`-アノテーション付きメソッドはオフロードされます。
|チャットモデルルータ([`RoutingChatModel`](/tutorials/model-routing)) | `routeAsync` | `DecisionModelChatModelRouter`意思決定モデルがサポートしている場合は実行します。`decideAsync` |

遮断作業を行わないガードレールは、次の 1 行で契約を満たします。
```java
@Override
public CompletableFuture<InputGuardrailResult> validateAsync(InputGuardrailRequest request) {
    return CompletableFuture.completedFuture(validate(request));
}
```

## # スプリングブーツ`Flux<String>` は、❌ 行のプロバイダーを含む **すべて** プロバイダーと連携し続けます。
このページで説明されている非ブロッキング パスによるものではなく、`langchain4j-reactor` 内の `TokenStream` ベースのアダプターです。
`Mono<T>` と `Flux<AiServiceStreamingEvent>` は `langchain4j-reactor` モジュールから来ており、同じものを保持します。
JDK タイプとしてのプロバイダー制約 — 上記の [Third-party reactive types](#third-party-reactive-types) を参照してください。
OpenAI スターターでは、ノンブロッキング モードが Spring の `WebClient` で送信されるため、クラスパス上にそれが必要になります。
(Spring Boot 4 では `spring-boot-starter-webclient`、Spring Boot 3 では `spring-webflux`)。参照
[Spring Boot Integration](/tutorials/spring-boot-integration) 追加する依存関係とカスタマイズ
適用します。
アンビエント コンテキストを非同期呼び出しに従うようにするには、LangChain4j をアプリケーション自体にオフロードさせます。
デフォルトのものではなく実行プログラム:
```properties
langchain4j.executor.use-spring-task-executor=true
```

次に、LangChain4j は、アプリケーションのタスク実行プログラムでオフロードされた作業を実行します。そのプールは以下に続きます。
`spring.task.execution.*`。この設定はプロセス全体に適用され、1 つのアプリケーションに限定されないため、デフォルトではオフになっています。
コンテキスト。
Spring Boot スターターのバージョン 1.23.0-beta33 以降では、呼び出し元のコンテキストもキャプチャされます (「
[above](#controlling-the-executor-and-propagating-context))、トレース スパン、MDC、セキュリティ コンテキストが続きます。
LangChain4j がオフロードする作業:
- アプリケーションが `TaskDecorator` Bean (`ContextPropagatingTaskDecorator` など) を定義している場合、
  アプリケーション自身のタスク実行プログラムと同様に、何がキャプチャされるか (Spring Boot 3 では、1 つだけ存在する場合のみ)。
- それ以外の場合、クラスパス上にある場合は Micrometer コンテキスト伝播が使用されます。