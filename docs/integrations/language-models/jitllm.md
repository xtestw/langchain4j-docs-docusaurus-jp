---
sidebar_position: 23
---

# jitLLM[jitLLM](https://github.com/beehive-lab/jitllm) は、JVM 内で GGUF 形式で LLM を実行します。
[TornadoVM](https://github.com/beehive-lab/TornadoVM) を介して GPU 上で実行されます。
モデルのカーネルを CUDA、OpenCL、または Metal 用に、または CPU 上で JIT コンパイルします。
別の推論サーバーは必要ありません。
## プロジェクトのセットアップ
```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-jitllm</artifactId>
    <version>1.23.0-beta33</version>
</dependency>
```

```groovy
implementation 'dev.langchain4j:langchain4j-jitllm:1.23.0-beta33'
```

## 要件※JDK21以降。 JDK 21 については、[Running on JDK 21](#running-on-jdk-21) を参照してください。
※GGUF形式（FP16、Q8_0、Q4_0）のモデル。サポートされているファミリーには、Llama 3、Mistral、Qwen 2.5、Qwen 3、
  Phi-3、IBM Granite 3.3 / 4.0、Gemma 4、DeepSeek-R1-Distill。
  テスト済みモデルは[Hugging Face](https://huggingface.co/beehive-lab/collections)に集められています。
* JVM オプション `--add-modules jdk.incubator.vector`。
* GPU で実行するには: JDK ラインの [TornadoVM SDK](https://www.tornadovm.org/downloads) (`jdk21` または `jdk22plus`)
  GPU のバックエンドの場合、たとえば SDKMAN とともにインストールされます。 (`sdk install tornadovm`)。
  JVM は、TornadoVM の `tornado` ランチャーと `-Duse.tornadovm=true` を使用して起動する必要があります。
* プレーン JVM (TornadoVM ランチャーなし) の CPU で実行するには: `io.github.beehive-lab:tornado-api:7.0.1-jdk22plus`
  (JDK 21 では `7.0.1-jdk21`) `runtime` 依存関係として。 TornadoVM を介して実行する場合は省略します (TornadoVM ではすでに提供されています)。
JVM モードのみがサポートされています。 GraalVM ネイティブ イメージはそうではありません。
## # JDK 21 で実行jitLLM は、`langchain4j-jitllm` が依存する `jdk22plus` と `jdk21` の 2 つのビルドで公開されています。
JDK 21 では、最初の文字列を 2 番目の文字列に置き換え、`--enable-preview` で JVM を起動します。
`jdk21` ビルドは、JDK 21 のプレビュー機能である外部関数とメモリ API を使用するためです。
```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-jitllm</artifactId>
    <version>1.23.0-beta33</version>
    <exclusions>
        <exclusion>
            <groupId>io.github.beehive-lab</groupId>
            <artifactId>jitllm</artifactId>
        </exclusion>
    </exclusions>
</dependency>

<dependency>
    <groupId>io.github.beehive-lab</groupId>
    <artifactId>jitllm</artifactId>
    <version>1.0.2-jdk21</version>
</dependency>
```

## チャット
```java
try (JitLLMChatModel model = JitLLMChatModel.builder()
        .modelPath(Path.of("Qwen3-0.6B-Q8_0.gguf"))
        .build()) {

    String answer = model.chat("What is the capital of Germany?");
}
```

モデルは構築時にロードされ、`close()` が呼び出されるまで GPU メモリを含むメモリを保持します。
一度構築して再利用します。
## ストリーミング
```java
try (JitLLMStreamingChatModel model = JitLLMStreamingChatModel.builder()
        .modelPath(Path.of("Qwen3-0.6B-Q8_0.gguf"))
        .build()) {

    model.chat("Tell me a story", new StreamingChatResponseHandler() {

        @Override
        public void onPartialResponse(String partialResponse) {
            System.out.print(partialResponse);
        }

        @Override
        public void onCompleteResponse(ChatResponse completeResponse) {
            System.out.println();
        }

        @Override
        public void onError(Throwable error) {
            error.printStackTrace();
        }
    });
}
```

応答が完了すると、`chat(...)` が返されます。モデルは呼び出しスレッドで実行され、ハンドラーが呼び出されます。
そのスレッドで。ブロックを回避するには、別のスレッド (仮想スレッドなど) から呼び出します。
ストリーミングは、`StreamingHandle` を通じて停止できます。
`onPartialResponse(PartialResponse, PartialResponseContext)`。
## GPU で実行する
```bash
tornado --jvm="-Duse.tornadovm=true --add-modules jdk.incubator.vector -Dtornado.device.memory=8GB" \
  -cp "target/my-app.jar:target/dependency/*" com.example.Main
```

`target/dependency` には `mvn dependency:copy-dependencies` を入力できます。
この方法で JVM を起動すると、TornadoVM SDK が提供するバックエンドを使用してモデルが GPU 上で実行されます。
`onGPU(false)` は CPU を強制し、JVM が TornadoVM 経由で起動されなかった場合、`onGPU(true)` はビルド時に失敗します。
## 構成
|ビルダーメソッド |デフォルト |説明 |
|----------------------------|------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| `modelPath` |必須 | GGUF ファイルへのパス。                                                                                              |
| `contextLength` | 4096 |応答を含む会話全体のトークンの最大数。そのためのメモリはロード時に予約されます。 |
| `onGPU` | `-Duse.tornadovm=true` で開始した場合は `true` | GPU または CPU 上で実行します。                                                                                         |
| `temperature` | 0.1 |サンプリング温度。                                                                                               |
| `topP` | 0.95 |核のサンプリング確率。                                                                                       |
| `maxTokens` | 512 |思考を含む、応答ごとに生成されるトークンの最大数。                                           |
| `stopSequences` |                                                      |応答を終了するシーケンス。それらは思考ではなく答えに適用されます。                                     |
| `seed` |リクエストごとにランダム |再現可能な応答のためのサンプリングのシード。                                                                   |
| `think` |モデルのデフォルト |推論モデルが答える前に考えるかどうか。 `false` では、直接応答します。                                |
| `returnThinking` | `false` | `AiMessage.thinking()` の推論モデルの思考を返し、`onPartialThinking` にストリーミングします。             |
| `defaultRequestParameters` |                                                      |デフォルト `ChatRequestParameters`;上記の値が優先されます。                                                  |
| `listeners` |                                                      | [Listeners](/tutorials/observability) はリクエスト、レスポンス、エラーについて通知しました。                                |
`temperature`、`topP`、`maxOutputTokens`、`stopSequences` は、`ChatRequestParameters` のリクエストごとに設定することもできます。
1 つのモデル インスタンスは複数のスレッドで使用できますが、一度に生成される応答は 1 つです。
同時リクエストは互いに待機します。
## 機能※配信中止あり。
* ツール、同期およびストリーミング。1 つの応答に複数のツール呼び出しが含まれます。
  ツールを使用すると、ストリーミングされた応答が完了するとすぐに配信されます。
* 推論モデルの考え方 (`<think>` と `</think>` の間のテキスト): `think` でオンまたはオフを切り替えることができます。
  `returnThinking(true)` が設定されている場合に返されます。
* `ChatResponse` でのトークンの使用と終了理由。
* サポートされていません: JSON 応答形式、`ToolChoice.REQUIRED`、画像、および `modelName`、`topK`、
  `frequencyPenalty` および `presencePenalty` パラメーター。
## GPULlama3.java からの移行jitLLM は [GPULlama3.java](/integrations/language-models/gpullama3-java) および `langchain4j-jitllm` の後継です
非推奨の `langchain4j-gpu-llama3` モジュールを置き換えます。
* `GPULlama3ChatModel` を `JitLLMChatModel` に、`GPULlama3StreamingChatModel` を `JitLLMStreamingChatModel` に置き換えます。
* `maxTokens` は生成されるトークンのみを制限するようになりました。コンテキスト ウィンドウは `contextLength` で設定されます。
* `freeTornadoVMGPUResources()` の代わりに `close()` を使用してメモリを解放します。次の場合、自動クリーンアップは行われません。
  モデルはガベージ コレクションされています。
* 思考は `returnThinking(true)` のみが返され、`<think>` タグは付けられません。
※`printLastMetrics()`は`ChatResponse.tokenUsage()`に置き換えられます。
* `onGPU` が設定されていない場合、JVM が `-Duse.tornadovm=true` で起動された場合にのみモデルは GPU 上で実行されます。