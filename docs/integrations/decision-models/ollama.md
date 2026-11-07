---
sidebar_position: 3
---

# オラマ- [Ollama decision guide](https://docs.ollama.com/capabilities/decision)
- [System One API reference](https://docs.ollama.com/api/systemone)
- [Decision models available on Ollama](https://ollama.com/search?c=decision)
[Ollama](https://ollama.com)Nimble、Tev1、Clef などの意思決定モデルをマシン上でローカルに実行します。
API キーがあり、リクエストごとに費用はかかりません。`OllamaDecisionModel`を実装します[`DecisionModel`](/tutorials/decision-models)Ollama の System One API を基盤とした API (`POST /v1/systemone`)、Ollama v0.35.0 以降で利用可能です。
:::note
この統合は実験的なものであり、将来のリリースでは変更される可能性があります。
:::

## Maven の依存関係
```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-ollama</artifactId>
    <version>1.23.0</version>
</dependency>
```

## 使用法まず意思決定モデルをダウンロードします。
```shell
ollama pull nimble
```

それから：
```java
DecisionModel decisionModel = OllamaDecisionModel.builder()
        .baseUrl("http://localhost:11434")
        .modelName("nimble")
        .build();

DecisionRequest request = DecisionRequest.builder()
        .input("Help! My payouts have been failing for 3 days and nobody answers my emails.")
        .question("team", ChoiceQuestion.builder()
                .text("Which team should handle this ticket?")
                .option("billing", "Payments, payouts, invoices, refunds")
                .option("support", "Problems using the product")
                .option("sales", "Pricing, upgrades, new accounts")
                .build())
        .question("urgent", YesNoQuestion.from("Does this need attention today?"))
        .build();

DecisionResponse response = decisionModel.decide(request);

response.choice("team").value();          // "billing"
response.yesNo("urgent").probability();   // 0.97
```

モデル名は、ビルダーまたは各リクエストで設定する必要があります。ダウンロードされていないモデルは、
Ollama によって拒否され、リクエストは `ModelNotFoundException` で失敗します。
GPU がない場合、または Ollama がモデルをロードしている間、リクエストには数秒かかる可能性があるため、より長い時間を考慮してください。
`timeout(...)`。 Ollama は、リクエストがなければ 5 分後にモデルをアンロードします (サーバー上で別の設定がされていない場合)。
ロードを長く維持するには、`keepAlive(...)` を秒単位で設定するか、負の値を設定してロードを維持します。その他の設定
`httpClientBuilder`、`maxRetries`、`logRequests`、`logResponses`、`logger`、`customHeaders`、`customParameters`です
([Custom parameters](#custom-parameters) を参照) および `listeners`。
`decide()` と `decideAsync()` の両方がサポートされています。
## カスタムパラメータ`OllamaDecisionModel` がまだサポートしていないパラメータを送信するには、`customParameters(...)` で設定します。に追加されます
すべてのリクエストの JSON 本文:
```java
DecisionModel decisionModel = OllamaDecisionModel.builder()
        .baseUrl("http://localhost:11434")
        .modelName("nimble")
        .customParameters(Map.of("parameter_name", "value"))
        .build();
```

単一リクエストのカスタム パラメータを設定するには、`OllamaDecisionRequestParameters` を使用します。空でない場合は、
ビルダーに設定されたカスタム パラメータを置き換えます (マージされません)。
```java
DecisionRequest request = DecisionRequest.builder()
        .input(...)
        .question(...)
        .parameters(OllamaDecisionRequestParameters.builder()
                .customParameters(Map.of("parameter_name", "another value"))
                .build())
        .build();
```

値はそのまま JSON に書き込まれるため、`Map` 値は JSON オブジェクトになり、`String` は文字列のままになります。
LangChain4j が送信するパラメーターと同じ名前のカスタム パラメーター (`model` など) で置き換えられます。選択するには
モデルでは `modelName(...)` を使用します。`model` カスタム パラメーターは `modelName()` またはどのリスナーにも反映されません。
受け取ります。回答は常に `DecisionRequest` の質問に対して読み取られるため、`questions` や
`state`。
別の意思決定モデルのパラメーター クラスを `OllamaDecisionModel` に渡すと、次のエラーが発生して失敗します。
`IllegalArgumentException`。 `DecisionRequestParameters.builder()`、すべてに共通のパラメータのみを持ちます。
意思決定モデルは、あらゆるモデルで機能します。
## 入力入力は次のとおりです。
- テキスト (`input(...)`);
- 名前付きフィールド (`inputFields(...)`)。JSON オブジェクトとして送信されます。
- `TextContent` と `ImageContent` (`inputContents(...)`) のリスト。テキストは空白行で結合されます。
会話 (`inputMessages(...)`) は [transcript](/tutorials/decision-models#conversations) として送信されます。
`{"messages": [...]}`、その画像は他の画像と同様に送信されます。出力ガードレールは、デフォルトで会話の最後の 50 メッセージを送信します。
Ollama を使用して、`maxMessages(...)` と `maxMessageLength(...)` を設定します。たとえば、`maxMessages(4)` と
`maxMessageLength(4000)` は、リクエストを 64 KiB 制限以下に保つのに役立ちます。チャットモデルルーター、クエリルーター
およびツール フィルタリングは、それぞれ最大 2,000 文字のメッセージを最大 10 件送信します。それらのすべてで、システムメッセージが送信されます
完全: 長いシステム メッセージ、または 1 文字あたり数バイトを必要とするスクリプト内のテキストの場合は、これらの値を下げます。
`messageFilter(...)` を使用してメッセージを制限するか除外します。
入力全体は、モデルがロードされるコンテキスト ウィンドウに収まる必要があります (モデルと Ollama によって異なります)。
サーバーの構成): Ollama はそれを切り捨てることはありません。リクエスト本文も最大 64 KiB、または 32 MiB 以下である必要があります。
画像。
## # 画像[Clef](https://ollama.com/library/clef) や [Clef Flash](https://ollama.com/library/clef-flash) などのビジョン付きモデル
(Ollama v0.35.1 以降)、PNG、JPEG、および WebP 画像を判定できます。
```java
DecisionModel decisionModel = OllamaDecisionModel.builder()
        .baseUrl("http://localhost:11434")
        .modelName("clef-flash")
        .build();

DecisionRequest request = DecisionRequest.builder()
        .inputContents(List.of(
                TextContent.from("The customer says the package arrived like this."),
                ImageContent.from(base64Image, "image/jpeg")))
        .question("damaged", YesNoQuestion.from("Is the item visibly damaged?"))
        .build();
```

Ollama は残りの入力とは別に画像を受け取るため、入力内の各画像はその画像に置き換えられます。
画像間の位置: 上記の入力は次のように送信されます。
`The customer says the package arrived like this.`、続いて`[image 1]`。
名前付きフィールドでは、画像が同じ方法で置き換えられるため、その名前がそれを表すものになります。
`Map.of("comment", comment, "photo", ImageContent.from(...))` は次のように送信されます
`{"comment": "...", "photo": "[image 1]"}`。画像には、入力に表示される順序で 1 から順に番号が付けられます。
すべてのフィールドなので、質問でそれらを参照できます。たとえば、「[画像 2] には次と同じ項目が表示されますか?」
【画像1】？」この `[image N]` 規則は、Ollama ではなく LangChain4j から来ています。
画像は、base64 データとして、または `http`、`https`、または `file` の URL で指定できます。この場合、画像はダウンロードまたは読み取られます。
リクエストが送信される前に、アプリケーションによって呼び出しスレッド (`decideAsync()` の場合も同様) 上で実行されます。 `data:` の URL は次のとおりです。
サポートされていません。音声などの他のコンテンツは、通話前に `UnsupportedFeatureException` で拒否されます。
オラマ。
:::caution
ユーザー、ツール、取得したコンテンツなど、信頼できないソース (アプリケーション) からの画像 URL を渡さないでください。
は、任意の `http` URL をダウンロードし、任意のローカル `file` URL を読み取り、コンテンツを Ollama に送信します。ダウンロードして確認してください
画像を自分で作成し、base64 データとして渡します。
:::

## 質問と回答
| `DecisionModel` |オラマ |メモ |
|---|---|---|
| `YesNoQuestion` | `noul` | `yesWhen` と `noWhen` の両方が設定されている場合は、基準として送信されます。代わりに単一の質問が質問に追加されます (例: `Answer yes when: ...`)。
| `ChoiceQuestion` | `choice` |オプションは説明とともに送信されます。
| `ScaleQuestion` | `score` |レベルは、説明がある場合は `label: description` としてテキストとして送信されます。
はい/いいえの回答には、「はい」の確率が含まれます。選択肢とスケールの回答には、各選択肢の確率が含まれるか、
レベルも自信も。
リクエストには最大 64 個の質問を含めることができます。スケール質問には 2 ～ 10 のレベルがあり、選択質問には少なくとも 10 レベルが必要です。
2つのオプション;オプションの最大数はモデルによって異なります (たとえば、Tev1 の場合は 26)。
これらの制限のため、`maxToolsPerDecisionRequest(64)` を
[tool selection](/tutorials/decision-models#selecting-tools) コンポーネント (ツールが 64 個を超える場合)、および
[re-ranking](/tutorials/decision-models#re-ranking-retrieved-content)、`maxSegmentsPerRequest(...)` を下げて、
1 つのリクエストのセグメントがコンテキスト ウィンドウに収まります。
`response.tokenUsage()` は、Ollama によってカウントされた入力トークンと出力トークンを報告します。
モデルが何であれ、`OllamaDecisionModel` は、たとえばリスナーでプロバイダーとして `ModelProvider.OLLAMA` を報告します。
そしてメトリクス。
## `TypeSafeDecisionModel` からの切り替えOllama の意思決定モデルは次のように呼び出すこともできます。[`TypeSafeDecisionModel`](/integrations/decision-models/typesafe)とカスタムのベース URL が含まれますが、Ollama は一部のリクエスト (説明付きのスケール レベルなど) を拒否します。
画像はサポートされていません。に切り替えるには`OllamaDecisionModel`、クラス名をベース URL とモデル名に置き換えます。
そのままでいてください。リスナーとメトリクスがレポートされます`OLLAMA`の代わりに`TYPESAFE`プロバイダーとして。