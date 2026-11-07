---
sidebar_position: 40
---

# モデルルーティング
:::note
モデルのルーティングは実験的なものであり、将来のリリースでは変更される可能性があります。
:::

リクエストが異なれば、異なるモデルが必要です。挨拶や短い事実に関する質問には、小さくて早い質問で答えることができます。
安価なモデルですが、コードを書いたり詳細な分析を行うには大規模なモデルが必要です。モデル ルーティングでは、各リクエストは次のようになります。
アプリケーションの残りの部分を変更せずに、それに適合するモデルに送信されます。
`RoutingChatModel` は、各リクエストを複数のチャット モデル (ルート) の 1 つに送信する `ChatModel` です。
`ChatModelRouter`。 `ChatModel` なので、AI サービス、エージェント、チャット モデルが使用されるあらゆる場所で使用できます。
ラグなど
```java
ChatModel chatModel = RoutingChatModel.builder()
        .route("simple", "Greetings, small talk and short factual questions", smallModel)
        .route("complex", "Writing or debugging code, multi-step reasoning, detailed analysis", largeModel)
        .router(new DecisionModelChatModelRouter(decisionModel))
        .defaultRoute("complex")
        .build();

Assistant assistant = AiServices.create(Assistant.class, chatModel);
```

たとえば、`smallModel` と `largeModel` は任意の `ChatModel` であり、`decisionModel` は任意の `DecisionModel` です。
`TypeSafeDecisionModel` ([Decision Models](/tutorials/decision-models) を参照)。モデルを必要としないルーターが表示されます
以下。
ストリーミングの場合は、`RoutingStreamingChatModel` を `StreamingChatModel` とともに使用します。それは同じように機能します。
## ルーター`ChatModelRouter` は、いずれかのルートに対して `ChatModelRoutingResult`: `ChatModelRoutingResult.route(name)` を返します。
デフォルト ルートの場合は `ChatModelRoutingResult.defaultRoute()` です。
デフォルト ルートは必須です。そのため、リクエストを送信するモデルが常に存在します。たとえば、ルーターが
モデルの呼び出しが不確かであるか、失敗します。
## # 意思決定モデルルーター`DecisionModelChatModelRouter` は [decision model](/tutorials/decision-models) を使用してルートを選択します。
この説明がリクエストに最も適しています。システム メッセージと会話の最後の 10 メッセージを送信します。
ツール呼び出しとツール結果 (`maxMessages`) に加えて、古い場合は最後のユーザー メッセージも含まれるため、短い
「はい、どうぞ」などのフォローは理解できます。 2,000 文字を超えるメッセージは途中で短縮されます
(`maxMessageLength`);システム メッセージは常に完全に送信され、`messageFilter(...)` では、大きなツールの結果などのメッセージは省略されます。内容その他
画像などのテキストよりもマーカー (`[attached image]` など) で表現されるため、
説明には画像を選択できると記載されています。
通常、意思決定モデルはチャット モデルよりもはるかに高速かつ安価であるため、ルーティングによる遅延とコストの追加はほとんどありません。
チャットモデル通話との比較。各ルートをよく説明します。説明のないルートは名前で説明されます。
リクエストにユーザーメッセージが含まれていない場合、およびユーザーメッセージの可能性が高い場合にデフォルトルートを選択します。
選択されたルートは `minProbability` より下にあります。これは、意思決定モデルが不明なリクエストを送信するのに役立ちます。
より大きなモデルへ。 `minProbability` には、確率を報告する意思決定モデルが必要です。それ以外の場合は電話
失敗します。意思決定モデルが失敗すると、デフォルト ルートが使用され、警告がログに記録されます。セット
代わりに、`fallbackStrategy(FAIL)` を使用してリクエストを失敗します。
```java
ChatModelRouter router = DecisionModelChatModelRouter.builder()
        .decisionModel(decisionModel)
        .minProbability(0.7)
        .build();
```

いくつかの無関係なトピックに関するリクエストを対象としたルートには、いくつかの説明を含めることができます。
```java
ChatModel chatModel = RoutingChatModel.builder()
        .route("simple", "Greetings, small talk and short factual questions", smallModel)
        .route("complex", List.of("Writing or debugging code", "Legal contract analysis", "Tax planning"), largeModel)
        .router(new DecisionModelChatModelRouter(decisionModel))
        .defaultRoute("simple")
        .build();
```

次に、意思決定モデルは各説明を個別のオプションとして考慮し、ルートの確率は次のようになります。
その記述の確率の合計。すべてのトピックをリストした 1 つの説明と比較して、これにより、
特に小規模な意思決定モデルの場合、意思決定に自信がつきます。意思決定モデルが不確かな場合、拡散する
すべてのオプションに対する確率なので、説明が多いルートほど多くの確率が得られます: 説明の数を維持します
そのルートが不透明なケースに勝つ必要がない限り、ルートのバランスが取れています。
## # カスタムルータールーターは次のような単純なルールにすることもできます。
```java
ChatModel chatModel = RoutingChatModel.builder()
        .route("simple", smallModel)
        .route("complex", largeModel)
        .router(request -> ChatModelRoutingResult.route(
                request.chatRequest().messages().size() > 20 ? "complex" : "simple"))
        .defaultRoute("simple")
        .build();
```

ルータは `ChatRequest`、通話のオプション、および通話を処理できるルート (`ChatModelRoute`:
名前と説明)。
ルーターは、`validate(...)` を実装することで、ルーティング チャット モデルの作成時にルートを確認することもできます。
## # 非同期呼び出し`chat(...)` と `StreamingChatResponseHandler` によるストリーミングは、呼び出し側スレッドで `route(...)` を呼び出し、ブロックされます。
ルートが選択されている間: `DecisionModelChatModelRouter` で、決定モデルが応答するまで。電話しないでください
イベント ループ スレッドから (たとえば、Vert.x または Quarkus リアクティブ エンドポイント内)。
ノンブロッキング方式 `chatAsync(...)` および `Publisher` (`StreamingChatModel.chat(ChatRequest)`) へのストリーミング
代わりに `routeAsync(...)` を呼び出して、ルーティングがブロックされないようにします。 `routeAsync(...)` はデフォルトでは実装されていません。
したがって、ラムダとして記述されたルーターは、これらの呼び出しを `AsyncNotSupportedException` で失敗させます。
このようなルータをノンブロッキング コールで使用するには、`routeAsync(...)` を実装します。
```java
ChatModelRouter router = new ChatModelRouter() {

    @Override
    public ChatModelRoutingResult route(ChatModelRoutingRequest request) {
        return ChatModelRoutingResult.route(
                request.chatRequest().messages().size() > 20 ? "complex" : "simple");
    }

    @Override
    public CompletableFuture<ChatModelRoutingResult> routeAsync(ChatModelRoutingRequest request) {
        return CompletableFuture.completedFuture(route(request)); // route(...) does not block
    }
};
```

たとえば、データベースでユーザーを検索するルーターなどをブロックするルーターは、代わりに、
`CompletableFuture.supplyAsync(() -> route(request), executor)` で選択したエグゼキュータ、またはそれ以上の場合は、
ノンブロッキングクライアント。 `DecisionModelChatModelRouter` は `routeAsync(...)` を `DecisionModel.decideAsync(...)` とともに実装します。
## リクエストのルーティング方法- 選択されたモデルは、リクエストが直接呼び出されたかのように処理します。そのデフォルトのパラメータとリスナーが適用されます。
- リクエストは異なるプロバイダーのモデルに送信される可能性があるため、共通のリクエスト パラメーターのみを設定します
  (`ChatRequestParameters`)、プロバイダー固有のものではありません。
- 選択したルートの名前が通話のリスナー属性に追加されます。
  (`RoutingChatModel.ROUTE_ATTRIBUTE` の下)、選択したモデルのリスナーが報告できるように、保存されます。
  返された `AiMessage` の属性。
- ツール呼び出しループのラウンドは同じモデルに留まります。ツールの結果で終了するリクエストはルートに送られます。
  ルーターに問い合わせることなく、ツールを要求した `AiMessage` に保存されます。これは永続的な場合にも機能します
  チャット メモリ。メッセージの属性が保持される限り (デフォルトのシリアル化では保持されます)。
- `supportedCapabilities()` は、少なくとも 1 つのルートでサポートされる機能を返します。を必要とするリクエスト
  機能 (JSON スキーマ応答形式など) は、それを宣言するルートにのみルーティングされます。
  ルーターはそれらのルートのみを認識し、デフォルト ルートで宣言されていない場合は、最初に宣言されたルートが使用されます。
  機能を宣言しているルートがない場合、すべてのルートが候補のままとなり、選択されたモデルはその機能を受け入れるか拒否します。
  リクエスト自体は、直接呼び出された場合と同様です。
- ルーターが不明なルートを返した場合、要求は `IllegalStateException` で失敗します。
- 選択したモデルは、ルーティングを完了したスレッド、つまり呼び出しスレッド、またはノンブロッキングで呼び出されます。
  `routeAsync(...)` を完了したスレッド (たとえば、意思決定モデルの応答のスレッド) を呼び出します。
- ルーティング チャット モデルがネストされている場合、`AiMessage` に格納される名前は、外側のルーティング チャット モデルの名前になります。
  ツール呼び出しループでは、内部ルーティング チャット モデルが独自のルートを見つけられないため、ルーターに再度問い合わせます。
  別のモデルを選択できます。内部ルートが外部ルートと同じ名前を持つ場合、内部ルーティング チャット モデル
  はその名前のルートを使用します。ネストされたルーティング チャット モデルのルートに個別の名前を付けます。
## 注意すべきこと- すべてのルートが会話を共有します。新しいユーザー メッセージの後、別のルートがメッセージを受信できます。
  別のルートが作成されました。異なるプロバイダーのルートは、相互にメッセージを読み取ることができる必要があります。これは失敗する可能性があります
  プロバイダー固有のコンテンツ、たとえば、別の形式の署名やツール呼び出し ID を使用して返された思考
  プロバイダーは受け入れません。同じプロバイダーのモデル間でルーティングを行うことで、これを回避できます。
- `DecisionModelChatModelRouter` では、画像やその他の添付ファイルの内容ではなく、メッセージのテキストが表示されます。
  それらが添付されていることだけがわかります。
- RAG を使用した AI サービスでは、`DecisionModelChatModelRouter` は、取得したコンテンツが追加されたユーザー メッセージを表示します。
  チャット モデルと同様に、取得されたドキュメントが決定に関与し、長いコンテンツは決定を超える可能性があります。
  デシジョン モデルの入力制限。この場合、デフォルト ルートが使用され、警告がログに記録されます。
- プロンプト キャッシュはモデルごとに行われます。ルート間で切り替わる会話では、
  以前のモデルでは、長い会話ではルーティングの節約を上回る可能性があります。
- ルーティング チャット モデルには独自のデフォルトのリクエスト パラメーターがなく、`provider()` は `OTHER` を返します。
  チャット モデルからデフォルトのリクエスト パラメーターを読み取ります (たとえば、`toolChoice` を調整するため) が空であることを確認します。
  ルートのパラメーターではなく、パラメーターです。選択したモデルのデフォルトのパラメータは、引き続き各リクエストに適用されます。
- ルーティング チャット モデルとそのルートがすべて同じタイプの Bean である場合、AI サービスが
  ルーティング チャット モデル、たとえば Spring Boot で
  `@AiService(wiringMode = EXPLICIT, chatModel = "routingChatModel")`。
- リスナーはルーティング チャット モデルではなくルート モデルで構成されます。選択したモデルのリスナーです。
  各呼び出しを観察すると、ルート名がその属性 (`RoutingChatModel.ROUTE_ATTRIBUTE`) で利用可能になります。
  `StreamingChatModel.chat(ChatRequest)` によって返される `Publisher` の場合を除き、オプションは取られません。
  ルート名は応答の属性にのみ含まれます。
- ルーティングは、リクエストが送信される前にモデルを選択します。失敗したリクエストを別のモデルで再試行することはありません。