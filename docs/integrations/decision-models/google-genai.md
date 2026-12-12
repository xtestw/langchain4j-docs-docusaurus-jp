---
sidebar_position: 5
---

# Google Gen AI {#google-gen-ai}

- [Gemini Decisions API ドキュメント](https://aistudio.google.com/docs/decisions-api)
- [Google Gen AI Java SDK](https://github.com/googleapis/java-genai)

Gemini Decisions API（`POST /v1beta/decisions`）は、共有のテキスト、構造化データ、メディア、または会話入力に対して、はい/いいえ、選択、スケールの質問を 1 回の呼び出しで評価し、較正された確率を返します。`langchain4j-google-genai` の `GoogleGenAiDecisionModel` は、公式の Google Gen AI Java SDK（`com.google.genai:google-genai`）を使って [`DecisionModel`](/tutorials/decision-models) API を実装しています。Gemini Decisions API は Gemini Developer API でのみ利用可能で、Vertex AI では利用できません。

同じ API は、`langchain4j-google-ai-gemini` の `GoogleAiGeminiDecisionModel` としても利用できます（[Google AI Gemini](/integrations/decision-models/google-ai-gemini) を参照）。`GoogleGenAiDecisionModel` は Google 公式の Gen AI SDK を使用し、たとえば独自の SDK `Client` を渡せます。`GoogleAiGeminiDecisionModel` は LangChain4j 独自のカスタマイズ可能な HTTP クライアントを使用し、他の依存関係を必要としません。すでに Gemini で使用しているモジュールを選んでください。

:::note
この統合は実験的なものであり、今後のリリースで変更される可能性があります。
:::

## Maven の依存関係 {#maven-dependency}

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-google-genai</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```

API キーは https://ai.google.dev/gemini-api/docs/api-key から無料で取得できます。

## 使い方 {#usage}

```java
DecisionModel decisionModel = GoogleGenAiDecisionModel.builder()
        .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
        .modelName("gemini-decision-1")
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
response.yesNo("urgent").probability();   // 0.93
```

モデル名は必須です。ビルダーで設定するか、各リクエストで（`GoogleGenAiDecisionRequestParameters` または `DecisionRequestParameters` を使って）設定します。未知のモデルは `ModelNotFoundException` で失敗します。

事前設定済みの `com.google.genai.Client` を `.client(client)` で渡すこともできます（SDK と LangChain4j のリトライが重ならないよう、クライアントに `HttpRetryOptions.builder().attempts(1).httpStatusCodes(List.of())` を設定するか、モデルビルダーで `.maxRetries(0)` を設定してください）。また、`timeout`、`maxRetries`、`customHeaders`、`customParameters`（[カスタムパラメータ](#custom-parameters)を参照）、`apiEndpoint`、`apiVersion`、`logRequests`、`logResponses`、`logRequestsAndResponses`、`listeners` をカスタマイズできます。デフォルトでは、各呼び出しは 20 分に制限され（`timeout(...)`）、各リトライはフルタイムアウトを受け取ります。
`decide()` と `decideAsync()` の両方がサポートされています。

## 入力 {#input}

入力には次を使えます。
- テキスト（`input(...)`）
- 名前付きフィールド（`inputFields(...)`）：各フィールドは、名前と JSON 値でラベル付けされたテキストブロックとして送信され（`comment: "..."`）、メディアコンテンツはその名前を持つテキストブロックの直後に続きます（`photo:`）
- マルチモーダルコンテンツのリスト（`inputContents(...)`）。`TextContent`、`ImageContent`、`AudioContent`、`VideoContent`、`PdfFileContent` をサポート
- 会話（`inputMessages(...)`。[会話](#conversations)を参照）

```java
DecisionRequest request = DecisionRequest.builder()
        .inputContents(List.of(
                TextContent.from("The customer says the package arrived like this."),
                ImageContent.from(base64Image, "image/jpeg", ImageContent.DetailLevel.LOW)))
        .question("damaged", YesNoQuestion.from("Is the item visibly damaged?"))
        .build();
```

画像、音声、動画、PDF ファイルは次の形式で渡せます。
- base64 データ（`Audio` ではバイナリデータも可）
- base64 の `data:` URL（例：`data:image/png;base64,...`）
- Gemini 自身が読み取る URL：公開アクセス可能な `https` URL、または `GoogleGenAiFiles` でアップロードしたファイルの URI。LangChain4j は URL をダウンロードしたりローカルファイルを読んだりしません。URL はそのまま Gemini に送られます。

YouTube URL、`gs://` URI、ローカルの `file:` URI は受け付けられません。そのようなファイルは `GoogleGenAiFiles` でアップロードするか、公開または署名付きの `https` URL、あるいは base64 データとして渡してください。ローカルファイルを base64 データとして送るには、パスからコンテンツを作成します。例：`AudioContent.from(Path.of("call.mp3"), "audio/mp3")` や `PdfFileContent.from(Path.of("receipt.pdf"))`。ファイルはコンテンツ作成時に読み込まれます。

動画のような大きなファイルは、アップロード後に処理が完了するまで時間がかかることがあります。使用前にアクティブになるまで待ってください。状態は `GoogleGenAiFiles.getMetadata(...)` が返すメタデータに含まれます（[File API](/integrations/language-models/google-genai#file-api) を参照）。

MIME タイプはコンテンツから取得され、未設定の場合は URL のファイル拡張子から推測されます（`PdfFile` のデフォルトは `application/pdf`）。Files API の URI のように拡張子がない URL では、MIME タイプを明示的に設定してください。

`ImageContent` の詳細レベルは解像度（`low`、`medium`、`high`、`ultra_high`）として送信されます。詳細レベルなし、または `DetailLevel.AUTO` で作成した画像は、Gemini のデフォルト解像度を使います。JSON からデシリアライズされた `ImageContent`（たとえば永続化されたチャットメモリ由来）は、保存されていた詳細レベルを保持します（元々指定がなければ `LOW`）。Gemini のデフォルト解像度を使うには `DetailLevel.AUTO` で作成してください。

Gemini は API の制限（質問数、オプション数、レベル数、入力サイズなど）を検査し、超過したリクエストを Gemini の検証メッセージ付きの `InvalidRequestException` で拒否します。

### 会話 {#conversations}

会話（`inputMessages(...)` で設定した `ChatMessage` のリスト）は、[JSON トランスクリプト](/tutorials/decision-models#conversations)として送信され、その後に会話内の画像、音声、動画、PDF ファイルが続きます。トランスクリプトは各メディアを種類と、同種アイテム内の 1 始まりの位置で参照します（例：`[image 1]`、`[audio 1]`、`[video 1]`、`[pdf 1]`）。各アイテムは、そのマーカーを持つテキストブロックの直後に送られます（`[audio 1]:`）。

テキストもツール実行リクエストもない `AiMessage` はスキップされ、送信できるものが残っていない会話は API 呼び出し前に `IllegalArgumentException` で拒否されます。`CustomMessage` は `UnsupportedFeatureException` で拒否されます。

## 質問と回答 {#questions-and-answers}

| `DecisionModel` | Gemini Decisions API | 備考 |
|---|---|---|
| `YesNoQuestion` | `noul` | `yesWhen` と `noWhen` は Gemini の criteria として送信されます |
| `ChoiceQuestion` | `choice` | オプション名と説明は `criteria` に対応します |
| `ScaleQuestion` | `score` | レベルは `label`、説明がある場合は `label: description` として送信されます |

はい/いいえ質問の `yesWhen` と `noWhen` は、Gemini の criteria（`true_description` と `false_description`）として送信されます。未設定の criterion は送られません。

はい/いいえの回答には「はい」の確率が含まれます（Gemini は `noul` を `0.01`〜`0.99` で報告するため、しきい値が `0.99` を超える `isYes(threshold)` は決して `true` を返しません）。選択とスケールの回答には、各オプションまたはレベルの較正済み確率と `confidence()` が含まれます。

Gemini は選択質問のオプションを評価前に名前で並べ替えます（UTF-8 バイト順）。そのため `option(...)` の呼び出し順は結果に影響しません。

質問名は任意のテキストにできます。各質問は位置キー（`q0`、`q1`、...）で送信され、回答は元の名前に戻して対応付けられます。

## ブロックされた入力 {#blocked-input}

入力が安全性またはコンテンツポリシーに違反する場合、Gemini は入力全体をブロックできます。その場合、どの質問にも回答されません。すべての質問の回答は `RefusalAnswer` になり、`response.isRefused(name)` は `true` を返し、回答の読み取り（例：`response.yesNo(name)`）は `ContentFilteredException` をスローします（[拒否](/tutorials/decision-models#refusals)を参照）。

すべてのレスポンスのメタデータは `GoogleGenAiDecisionResponseMetadata` です。入力がブロックされた場合、ブロック理由とメッセージを公開します。

```java
DecisionResponse response = decisionModel.decide(request);

if (response.isRefused("urgent")) {
    GoogleGenAiDecisionResponseMetadata metadata = (GoogleGenAiDecisionResponseMetadata) response.metadata();
    String reason = metadata.blockReason();   // for example "safety"
    String message = metadata.blockMessage(); // Gemini's explanation, or null if it gave none
}
```

入力がブロックされていない場合、`blockReason()` と `blockMessage()` は `null` を返します。

## カスタムパラメータ {#custom-parameters}

`GoogleGenAiDecisionModel` がまだサポートしていないパラメータを送るには、`customParameters(...)` で設定します。すべてのリクエストの JSON ボディに追加されます。

```java
DecisionModel decisionModel = GoogleGenAiDecisionModel.builder()
        .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
        .modelName("gemini-decision-1")
        .customParameters(Map.of("parameter_name", "value"))
        .build();
```

単一リクエスト向けにカスタムパラメータを設定するには、`GoogleGenAiDecisionRequestParameters` を使います。空でなければ、ビルダー上のカスタムパラメータを置き換えます（マージしません）。

```java
DecisionRequest request = DecisionRequest.builder()
        .input("Help! My payouts have been failing for 3 days.")
        .question("urgent", YesNoQuestion.from("Does this need attention today?"))
        .parameters(GoogleGenAiDecisionRequestParameters.builder()
                .customParameters(Map.of("parameter_name", "another value"))
                .build())
        .build();
```

値はそのまま JSON に書き込まれます。そのため `Map` 値は JSON オブジェクトになり、`String` は文字列のままです。`model`、`input`、`questions` は `GoogleGenAiDecisionModel` が設定するため、カスタムパラメータにはできません。そのようなリクエストは送信前に `IllegalArgumentException` で失敗します。

## トークン使用量 {#token-usage}

`response.tokenUsage()` は、Gemini が報告する入力・出力・合計トークン数を持つ `GoogleGenAiTokenUsage` です。Gemini は入力トークンのみを数えるため、出力トークン数は 0 です。Gemini がブロックされた入力をエラーで拒否した場合（[ブロックされた入力](#blocked-input)を参照）、レスポンスにトークン使用量はありません。

```java
GoogleGenAiTokenUsage tokenUsage = (GoogleGenAiTokenUsage) response.tokenUsage();
Integer inputTokens = tokenUsage.inputTokenCount();
```

## レスポンスメタデータ {#response-metadata}

すべてのレスポンスのメタデータは `GoogleGenAiDecisionResponseMetadata` です。ブロックされた入力の理由（[ブロックされた入力](#blocked-input)を参照）に加え、`rawResponse()` で Google Gen AI SDK の生の `CreateDecisionResponse` を取得できます。たとえば LangChain4j がまだ公開していないフィールドを読む場合に使えます。Gemini がブロックされた入力を HTTP 400 エラーで拒否した場合は `null` です。

Gemini はレスポンスにモデルを報告しないため、`response.modelName()` はリクエストのモデル名です。
