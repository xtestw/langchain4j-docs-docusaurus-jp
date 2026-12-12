---
sidebar_position: 4
---

# Google AI Gemini {#google-ai-gemini}

- [Gemini Decisions API ドキュメント](https://aistudio.google.com/docs/decisions-api)

Gemini Decisions API（Gemini Developer API の `POST /v1beta/decisions`）は、テキスト、構造化データ、メディア、または会話の入力について、はい/いいえ、選択式、スケール式の質問に確率付きで回答します。メディアには画像、音声、動画、PDF ファイルを使用できます。`langchain4j-google-ai-gemini` の `GoogleAiGeminiDecisionModel` は、この API 上に [`DecisionModel`](/tutorials/decision-models) API を実装しています。

同じ API は、`langchain4j-google-genai` の `GoogleGenAiDecisionModel` でも利用できます（[Google Gen AI](/integrations/decision-models/google-genai)を参照）。`GoogleAiGeminiDecisionModel` は LangChain4j 独自のカスタマイズ可能な HTTP クライアントを使用し、他の依存関係を必要としません。`GoogleGenAiDecisionModel` は Google 公式の Gen AI SDK を使用し、たとえば独自の SDK `Client` を渡せます。すでに Gemini で使用しているモジュールを選んでください。

:::note
この統合は実験的なものであり、今後のリリースで変更される可能性があります。
:::

## Maven の依存関係 {#maven-dependency}

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-google-ai-gemini</artifactId>
    <version>1.25.0</version>
</dependency>
```

## API キー {#api-key}

API キーは、https://ai.google.dev/gemini-api/docs/api-key から無料で取得できます。

## 使い方 {#usage}

```java
DecisionModel decisionModel = GoogleAiGeminiDecisionModel.builder()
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
response.yesNo("urgent").probability();   // 0.95
```

モデル名は、ビルダーまたは各リクエスト（`GoogleAiGeminiDecisionRequestParameters` または `DecisionRequestParameters`）のいずれかで必ず設定します。未知のモデルは Gemini に拒否され、リクエストは `ModelNotFoundException` で失敗します。

その他の設定には、`baseUrl`（デフォルトは `https://generativelanguage.googleapis.com/v1beta`）、`timeout`、`maxRetries`、`logRequests`、`logResponses`、`logRequestsAndResponses`、`logger`、`httpClientBuilder`、`customHeaders`、`customParameters`（[カスタムパラメータ](#custom-parameters)を参照）、`listeners` があります。

デフォルトの接続タイムアウトは 15 秒、読み取りタイムアウトは 60 秒です。大きな音声ファイルや動画ファイルの判断がタイムアウトする場合は、より長い `timeout(...)` を設定してください。

`decide()` と `decideAsync()` の両方がサポートされています。

## 入力 {#input}

入力には次のものを指定できます。
- テキスト（`input(...)`）
- 名前付きフィールド（`inputFields(...)`）：各フィールドは、名前のラベルと JSON 形式の値を持つテキストブロック（`comment: "..."`）として送信されます。画像などの各コンテンツは、その名前を持つテキストブロック（`photo:`）の直後に送信されます
- `TextContent`、`ImageContent`、`AudioContent`、`VideoContent`、`PdfFileContent` のリスト（`inputContents(...)`）
- 会話（`inputMessages(...)`。[会話](#conversations)を参照）

たとえば、音声メッセージと、その中で言及されている領収書を一緒に送信できます。

```java
DecisionRequest request = DecisionRequest.builder()
        .inputContents(List.of(
                TextContent.from("The customer left this voice message and attached the receipt."),
                AudioContent.from(base64Audio, "audio/mp3"),
                PdfFileContent.from(base64Pdf, "application/pdf")))
        .question("refund", YesNoQuestion.builder()
                .text("Does the customer ask for a refund?")
                .yesWhen("They ask for their money back.")
                .build())
        .build();
```

画像、音声、動画、PDF ファイルは、次の形式で指定できます。
- 上記のような base64 データ（`Audio` ではバイナリデータも可）
- `data:image/png;base64,...` のような base64 `data:` URL
- Gemini 自身が読み取る URL：公開アクセス可能な `https` URL、または [Gemini Files API](/integrations/language-models/google-ai-gemini#gemini-files-api) でアップロードしたファイルの URI。LangChain4j は URL のダウンロードやローカルファイルの読み取りを行わず、URL をそのまま Gemini に送信します

YouTube URL、`gs://` URI、ローカルの `file:` URI は使用できません。そのようなファイルは Files API でアップロードするか、公開または署名付きの `https` URL、あるいは base64 データとして指定してください。ローカルファイルを base64 データとして送信するには、`AudioContent.from(Path.of("call.mp3"), "audio/mp3")` や `PdfFileContent.from(Path.of("receipt.pdf"))` のようにパスからコンテンツを作成します。ファイルはコンテンツの作成時に読み込まれます。

Files API は大きなファイルに便利です。

```java
GeminiFiles files = GeminiFiles.builder()
        .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
        .build();

GeminiFile recording = files.uploadFile(Path.of("call.mp3"), "Customer call");

DecisionRequest request = DecisionRequest.builder()
        .inputContents(List.of(AudioContent.from(Audio.builder()
                .url(recording.uri())
                .mimeType(recording.mimeType())
                .build())))
        .question("angry", YesNoQuestion.from("Is the caller angry?"))
        .build();
```

動画などの大きなファイルは、アップロード後の処理に時間がかかることがあります。使用する前にアクティブになるまで待ってください（[ファイルの状態](/integrations/language-models/google-ai-gemini#file-states)を参照）。

各コンテンツの MIME タイプには、そのコンテンツに設定された値が使われます。設定されていない場合は `data:` URL から取得するか、その他の URL の拡張子から推測されます。MIME タイプのない PDF ファイルは `application/pdf` として送信されます。Files API の URI のように URL に拡張子がない場合は、MIME タイプを設定してください。

`ImageContent` の詳細レベルは解像度として送信され、`LOW`、`MEDIUM`、`HIGH`、`ULTRA_HIGH` は、それぞれ `low`、`medium`、`high`、`ultra_high` になります。詳細レベルなし、または `AUTO` で作成した画像には Gemini のデフォルト解像度が使われます。JSON から読み戻された画像（たとえば永続化されたチャットメモリからの画像）は、保存された詳細レベルを維持します。何も選択されていなかった場合は `LOW` です。そのような画像で Gemini のデフォルト解像度を使用するには、`DetailLevel.AUTO` で作成してください。

Gemini は、質問、選択肢、レベルの数や入力サイズなど、API の制限を検証します。制限を超えたリクエストは、Gemini のメッセージを保持する `InvalidRequestException` で拒否されます。制限については、[Gemini Decisions API ドキュメント](https://aistudio.google.com/docs/decisions-api)を参照してください。

### 会話 {#conversations}

`inputMessages(...)` で設定した会話（`ChatMessage` のリスト）は、[JSON トランスクリプト](/tutorials/decision-models#conversations)として送信され、その後に会話内の画像、音声、動画、PDF ファイルが続きます。トランスクリプトは、各コンテンツをその種類と同じ種類のコンテンツ内での位置により、`[image 1]`、`[audio 1]`、`[pdf 2]` などと参照します。各コンテンツは、そのマーカーを持つテキストブロック（`[audio 1]:`）の直後に送信されます。Gemini Decisions API は会話のターンを受け取らないため、この形式によって誰が何を言ったかを把握します。

テキストもツール実行リクエストもない `AiMessage` はスキップされます。送信するものが何も残らない会話は、API を呼び出す前に `IllegalArgumentException` で拒否されます。`CustomMessage` は `UnsupportedFeatureException` で拒否されます。

## 質問と回答 {#questions-and-answers}

| `DecisionModel` | Gemini | 備考 |
|---|---|---|
| `YesNoQuestion` | `noul` | `yesWhen` と `noWhen` は Gemini の判断基準として送信されます |
| `ChoiceQuestion` | `choice` | 選択肢は説明とともに送信されます |
| `ScaleQuestion` | `score` | レベルはテキストとして送信され、説明がある場合は `label: description` の形式になります |

はい/いいえの質問の `yesWhen` と `noWhen` は、Gemini の判断基準である `true_description` と `false_description` として送信されます。設定されていない基準は送信されません。

はい/いいえの回答には「はい」の確率が含まれます。Gemini は常に 0.01 から 0.99 の間で報告するため、0.99 を超えるしきい値を指定した `isYes(threshold)` が `true` を返すことはありません。選択式とスケール式の回答には、各選択肢またはレベルの確率と信頼度が含まれます。

Gemini は選択式の質問を評価する前に、選択肢を名前順（UTF-8 のバイト順）に並べ替えるため、`option(...)` 呼び出しの順序は関係ありません。

質問名には任意のテキストを使用できます。各質問は `q0` など、その位置から作られたキーで送信され、回答は元の名前で返されます。

## ブロックされた入力 {#blocked-input}

Gemini は、たとえば安全ポリシーに反する場合に入力全体をブロックできます。その場合、どの質問にも回答されません。すべての質問への回答が拒否となり、`response.isRefused(name)` は `true` を返し、`response.yesNo(name)` などで回答を読み取ると `ContentFilteredException` がスローされます（[回答の拒否](/tutorials/decision-models#refusals)を参照）。このようなレスポンスにトークン使用量が含まれるのは、Gemini が報告した場合だけです。

すべてのレスポンスのメタデータは `GoogleAiGeminiDecisionResponseMetadata` です。入力がブロックされた場合、その理由が示されます。

```java
DecisionResponse response = decisionModel.decide(request);

if (response.isRefused("urgent")) {
    GoogleAiGeminiDecisionResponseMetadata metadata = (GoogleAiGeminiDecisionResponseMetadata) response.metadata();
    String reason = metadata.blockReason();   // for example "safety"
    String message = metadata.blockMessage(); // Gemini's explanation, or null if it gave none
}
```

入力がブロックされていない場合、`blockReason()` と `blockMessage()` は `null` を返します。

## カスタムパラメータ {#custom-parameters}

`GoogleAiGeminiDecisionModel` がまだサポートしていないパラメータを送信するには、`customParameters(...)` で設定します。すべてのリクエストの JSON ボディに追加されます。

```java
DecisionModel decisionModel = GoogleAiGeminiDecisionModel.builder()
        .apiKey(System.getenv("GOOGLE_AI_GEMINI_API_KEY"))
        .modelName("gemini-decision-1")
        .customParameters(Map.of("parameter_name", "value"))
        .build();
```

単一のリクエストにカスタムパラメータを設定するには、`GoogleAiGeminiDecisionRequestParameters` を使用します。空でない場合、ビルダーに設定されたカスタムパラメータを置き換えます（マージはされません）。

```java
DecisionRequest request = DecisionRequest.builder()
        .input("Help! My payouts have been failing for 3 days.")
        .question("urgent", YesNoQuestion.from("Does this need attention today?"))
        .parameters(GoogleAiGeminiDecisionRequestParameters.builder()
                .customParameters(Map.of("parameter_name", "another value"))
                .build())
        .build();
```

値はそのまま JSON に書き込まれるため、`Map` は JSON オブジェクトになり、`String` は文字列のままです。`model` または `input` というカスタムパラメータは、LangChain4j が送信する同名の値を置き換えます。モデルの選択には `modelName(...)` を使用してください。`model` カスタムパラメータは `response.modelName()` やリスナーが受け取る内容には反映されません。`questions` というカスタムパラメータは、回答を `DecisionRequest` の質問へ位置に基づいて対応付ける必要があるため、API を呼び出す前に `IllegalArgumentException` で拒否されます。

別の意思決定モデルのパラメータクラスを `GoogleAiGeminiDecisionModel` に渡すと、`IllegalArgumentException` で失敗します。すべての意思決定モデルに共通するパラメータだけを持つ `DecisionRequestParameters.builder()` は、どのモデルでも使用できます。

## トークン使用量 {#token-usage}

`response.tokenUsage()` は `GoogleAiGeminiTokenUsage` で、Gemini が報告した入力、出力、合計のトークン数を持ちます。Gemini は入力トークンだけを数えるため、出力トークン数は 0 です。

## レスポンスのメタデータ {#response-metadata}

すべてのレスポンスのメタデータは `GoogleAiGeminiDecisionResponseMetadata` です。入力がブロックされた理由（[ブロックされた入力](#blocked-input)を参照）に加え、`rawHttpResponse()` で生の HTTP レスポンスを取得できます。たとえば、LangChain4j がまだ公開していないフィールドを読み取れます。Gemini がブロックされた入力を HTTP 400 エラーで拒否した場合は `null` です。

Gemini はレスポンス内でモデルを報告しないため、`response.modelName()` はリクエストのモデル名になります。
