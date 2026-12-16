---
sidebar_position: 1
---

# タイプセーフ- [TypeSafe Documentation](https://docs.typesafe.ai) {#typesafe}
- [System One API Reference](https://docs.typesafe.ai/api)
[TypeSafe](https://typesafe.ai)は、System One API を通じて Jev などの意思決定モデルを提供します。`TypeSafeDecisionModel`を実装します[`DecisionModel`](/tutorials/decision-models)その上に API があります。
同じ API は他のサーバーでも実装されています。たとえば、
[OpenRouter](https://openrouter.ai/docs/guides/community/jev) および推論サーバーなど
[SGLang](https://docs.sglang.io/docs/supported-models/decision_models)はオープンモデルを走らせています。
`TypeSafeDecisionModel` は、ベース URL を設定することで、いずれの URL でも使用できます ([below](#other-servers) を参照)。
:::note
この統合は実験的なものであり、将来のリリースでは変更される可能性があります。
:::

## Maven の依存関係 {#maven-dependency}
```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-typesafe</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```

## 使用法 {#usage}
```java
DecisionModel decisionModel = TypeSafeDecisionModel.builder()
        .apiKey(System.getenv("TYPESAFE_API_KEY"))
        .modelName("jev-1.13.0")
        .build();

DecisionRequest request = DecisionRequest.builder()
        .input("Help! My payouts have been failing for 3 days.")
        .question("team", ChoiceQuestion.builder()
                .text("Which team should handle this ticket?")
                .option("billing", "Payments, payouts, invoices, refunds")
                .option("support", "Problems using the product")
                .build())
        .question("urgent", YesNoQuestion.from("Does this need attention today?"))
        .build();

DecisionResponse response = decisionModel.decide(request);

ChoiceAnswer team = response.choice("team");
YesNoAnswer urgent = response.yesNo("urgent");
```

すべての質問タイプと回答の使用方法については、[Decision Models](/tutorials/decision-models) チュートリアルを参照してください。
## 構成 {#configuration}
```java
TypeSafeDecisionModel decisionModel = TypeSafeDecisionModel.builder()
        .apiKey(...)              // required for api.typesafe.ai, optional for other servers
        .modelName(...)           // required here or on each request (otherwise decide() fails), e.g. "jev-1.13.0"
        .baseUrl(...)             // defaults to "https://api.typesafe.ai"
        .apiPath(...)             // path of the System One endpoint, relative to baseUrl; defaults to "v1/systemone"
        .timeout(...)             // defaults to the HTTP client builder's timeouts, otherwise 15s connect / 60s read
        .maxRetries(...)          // retries after the first attempt; defaults to 2
        .customHeaders(...)       // additional HTTP headers, as a Map or a Supplier<Map>
        .customParameters(...)    // additional parameters in the JSON body, see "Custom parameters" below
        .listeners(...)           // DecisionModelListeners, see Observability in the Decision Models tutorial
        .logRequests(...)         // defaults to false
        .logResponses(...)        // defaults to false
        .logger(...)              // an alternate SLF4J logger for requests and responses
        .httpClientBuilder(...)   // see below
        .build();
```

利用可能なモデルは [TypeSafe documentation](https://docs.typesafe.ai/models) にリストされています。
`jev-latest` などのエイリアスはいつでも新しいバージョンに移行できます。運用環境では、修正バージョンを使用してください。
HTTP クライアントは `httpClientBuilder(...)` を使用してカスタマイズできます。[Customizable HTTP Client](/tutorials/customizable-http-client) を参照してください。
`decide()` と `decideAsync()` の両方がサポートされています。
このモデルは、`YesNoQuestion`、`ChoiceQuestion`、`ScaleQuestion` の質問タイプをサポートしています。
TypeSafe のドキュメントでは、はい/いいえの質問は「noul」質問と呼ばれ、スケール質問は「スコア」と呼ばれます。
質問であり、その入力は「状態」と呼ばれます。説明付きのスケール レベル (`level(label, description)`) は次のとおりです。
`label` および `description` を持つオブジェクトとして送信されます。
テキストの内容はテキストとして送信され、画像は[画像](#images)で説明するとおりに送信されます。会話
（`inputMessages(...)`）は[トランスクリプト](/tutorials/decision-models#conversations)として `{"messages": [...]}` の形式で送信されます。
その中の画像は `UnsupportedFeatureException` をスローします。
選択式とスケールの回答の信頼度はサーバーによって計算されます。

### 画像 {#images}

Jev 1.13 以降は画像を判断できます。これは API の[実験的機能](https://docs.typesafe.ai/go/images)です。
TypeSafe によれば、まだ本番環境での使用には適しておらず、その形式や制限はリリース間で変更される可能性があります。
画像は、コンテンツのリスト（`inputContents(...)`）の一部として、または名前付きフィールド（`inputFields(...)`）の値として渡せます。
後者の場合、質問から名前で画像を参照できます。

```java
DecisionRequest request = DecisionRequest.builder()
        .inputFields(Map.of(
                "comment", "Arrived like this",
                "photo", ImageContent.from(base64Image, "image/jpeg")))
        .question("damaged", YesNoQuestion.from("Is the item in `photo` damaged?"))
        .build();
```

各画像はアセットとして送信され、入力内ではランダムな参照に置き換えられます。サーバーはその参照を画像に置き換えます。
リクエストに画像が含まれる場合、この機能を有効にするために `TypeSafe-Danger-Zone-Images: true` ヘッダーが送信されます。
サポートされるのは base64 データとして渡された PNG および JPEG 画像のみです。その他の形式や URL で渡された画像は、
API を呼び出さずに `UnsupportedFeatureException` をスローします。その他の制限はサーバーがチェックします。
[TypeSafe のドキュメント](https://docs.typesafe.ai/go/images)を参照してください。たとえば、各辺は 280 ～ 1568 ピクセルでなければならず、
画像は最大 16 MiB、リクエストボディは最大 32 MiB です。
すべてのモデルと同様に、意思決定モデルはテキストよりも画像について回答する際の信頼性が低いため、質問はシンプルにしてください。

回答はリクエストに対して検証されます: 不足している回答、間違ったタイプの回答、選択されていないオプション
提供される、0 から 1 の範囲外の確率、またはレベル外のスケール平均がスローされる
`InvalidDecisionResponseException`。確率が報告されていないスケール回答のレベルの確率は 0 になります。
入力と質問は、構成したサーバーに送信されます。ホスト型サービスを使用する場合は、そのデータを確認してください
処理および保存期間については、[Data protection](/tutorials/decision-models#data-protection) を参照してください。

## レスポンスのメタデータ {#response-metadata}

レスポンスのメタデータは `TypeSafeDecisionResponseMetadata` です。モデル名とトークン使用量に加えて、
サーバーがリクエストに割り当てた ID（`x-typesafe-request-id` レスポンスヘッダー）と、生の HTTP レスポンスが含まれます。
この ID は、TypeSafe のサポートに問い合わせる際にリクエストを特定するためのものです。

```java
DecisionResponse response = decisionModel.decide(request);

TypeSafeDecisionResponseMetadata metadata = (TypeSafeDecisionResponseMetadata) response.metadata();
metadata.requestId();       // "req_01a15becf30a7f96b09e3a688369632e"
metadata.rawHttpResponse(); // the status code, headers and body
```

サーバーがこのヘッダーを送信しない場合（たとえば System One API を実装する別のサーバー）、`requestId()` は `null` です。
リクエスト ID は成功したリクエストでのみ利用できます。リクエストが失敗すると、
`TypeSafeDecisionModel` は ID を含まない例外をスローします。

## カスタムパラメータ`TypeSafeDecisionModel` がまだサポートしていないパラメータを送信するには、`customParameters(...)` で設定します。それは {#custom-parameters}
すべてのリクエストの JSON 本文に追加されます。
```java
DecisionModel decisionModel = TypeSafeDecisionModel.builder()
        .apiKey(System.getenv("TYPESAFE_API_KEY"))
        .modelName("jev-latest")
        .customParameters(Map.of("parameter_name", "value"))
        .build();
```

単一リクエストのカスタム パラメータを設定するには、`TypeSafeDecisionRequestParameters` を使用します。空でない場合は、
ビルダーに設定されたカスタム パラメータを置き換えます (マージされません)。
```java
DecisionRequest request = DecisionRequest.builder()
        .input(...)
        .question(...)
        .parameters(TypeSafeDecisionRequestParameters.builder()
                .customParameters(Map.of("parameter_name", "another value"))
                .build())
        .build();
```

値はそのまま JSON に書き込まれるため、`Map` 値は JSON オブジェクトになり、`String` は文字列のままになります。
LangChain4j が送信するパラメーターと同じ名前のカスタム パラメーター (`model` など) で置き換えられます。選択するには
モデルでは `modelName(...)` を使用します。`model` カスタム パラメーターは `modelName()` またはどのリスナーにも反映されません。
受け取ります。回答は常に `DecisionRequest` の質問に対して読み取られるため、`questions` や
`state` を置き換えないでください。入力内の画像は `state` が参照する `assets` として送信されるため、画像を含み、かつカスタムの
`state` または `assets` を持つリクエストは `IllegalArgumentException` で失敗します。リクエストに画像がなくてもカスタムの `assets` がある場合は、
`TypeSafe-Danger-Zone-Images: true` ヘッダーが送信されます。
別の意思決定モデルのパラメーター クラスを `TypeSafeDecisionModel` に渡すと、次のエラーが発生して失敗します。
`IllegalArgumentException`。 `DecisionRequestParameters.builder()`、すべてに共通のパラメータのみを持ちます。
意思決定モデルは、あらゆるモデルで機能します。
## 他のサーバーSystem One API を実装するサーバーは、ベース URL を設定することで使用できます。リクエストはベース URL に送信されます {#other-servers}
API パスが続きます。デフォルトは `v1/systemone` です。サーバーが別のパスで API を公開する場合は、次のように設定します。
`apiPath(...)`。たとえば、OpenRouter の場合は次のようになります。
```java
DecisionModel decisionModel = TypeSafeDecisionModel.builder()
        .baseUrl("https://openrouter.ai/api")
        .apiKey(System.getenv("OPENROUTER_API_KEY"))
        .modelName("typesafe/jev-1.13")
        .build();
```

のために[Ollama](https://docs.ollama.com/capabilities/decision)もこの API を実装しているので、使用します[`OllamaDecisionModel`](/integrations/decision-models/ollama)代わりに、画像をサポートし、Ollama を
プロバイダー。
ローカルサーバーとセルフホストサーバーは通常、API キーを必要としません。 GPU がないと、リクエストに数秒かかる可能性があるため、次のことを考慮してください。
長い`timeout(...)`。
`TypeSafeDecisionModel` は TypeSafe API と OpenRouter でテストされています。
サーバーごとに適用される制限 (オプションの最大数など) が異なる場合があります。
信頼度の計算方法と回答の質: 小規模モデルと汎用言語モデル
意思決定モデルとして提供されるモデルは、通常、専用の意思決定モデルよりも精度が低く、決定力も低くなります。
使用するサーバーのドキュメントを確認し、独自のデータに基づいて答えを評価してください。
ベース URL が何であれ、モデルは、リスナーやメトリックなどでプロバイダーとして `ModelProvider.TYPESAFE` を報告します。

## Spring Boot {#spring-boot}

スターターを追加します。

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-typesafe-spring-boot4-starter</artifactId>
    <version>1.26.0-beta36</version>
</dependency>
```

Spring Boot 3 では、代わりに `langchain4j-typesafe-spring-boot-starter` を使用してください
（[Spring Boot 統合](/tutorials/spring-boot-integration#supported-versions)を参照）。
スターターはバージョン `1.26.0-beta36` 以降で利用できます。

`application.properties` に API キー、ベース URL、またはモデル名が設定されると、`TypeSafeDecisionModel` Bean が作成されます。

```properties
# Mandatory properties:
langchain4j.typesafe.decision-model.api-key=${TYPESAFE_API_KEY}
langchain4j.typesafe.decision-model.model-name=jev-1.13.0

# Optional properties:
langchain4j.typesafe.decision-model.base-url=...
langchain4j.typesafe.decision-model.api-path=...
langchain4j.typesafe.decision-model.timeout=...
langchain4j.typesafe.decision-model.max-retries=...
langchain4j.typesafe.decision-model.log-requests=...
langchain4j.typesafe.decision-model.log-responses=...
langchain4j.typesafe.decision-model.custom-headers...=...
langchain4j.typesafe.decision-model.custom-parameters...=...
```

API キーが必要なのは `https://api.typesafe.ai` の場合のみです。別のサーバーを使用するには、そのベース URL と、必要に応じて
API パスを設定してください（[他のサーバー](#other-servers)を参照）。

プロパティで設定したカスタムパラメータ（[カスタムパラメータ](#custom-parameters)を参照）は、常に JSON 文字列として送信されます。
キー内のドットはネストされた JSON オブジェクトを作成します。`custom-parameters.parameter_name.key=value` は
`"parameter_name": {"key": "value"}` として送信されます。数値やブール値を送信するには、`decision-model` プロパティを設定せず、
意思決定モデルの Bean を自分で作成して、そのビルダーで `customParameters(...)` を設定してください。

`DecisionModelListener` Bean は意思決定モデルに自動的に登録されます。

スターターは、ブロッキング呼び出しを Spring の `RestClient` で、`decideAsync(...)` などのノンブロッキング呼び出しを
Spring の `WebClient` で送信します。`WebClient` にはクラスパス上の `spring-webflux` が必要です。
[Spring Boot 統合](/tutorials/spring-boot-integration#http-client)を参照してください。これがない場合、`decideAsync(...)` は
`AsyncNotSupportedException` で失敗します。
