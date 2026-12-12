---
sidebar_position: 7
---

# Docling {#docling}

[Docling](https://docling.ai) は IBM Research のドキュメント処理エンジンで、PDF、DOCX、PPTX などのさまざまなドキュメント形式からテキストと構造を抽出します。OCR、表の抽出、レイアウト解析などの高度な機能を提供します。

この統合は、REST API を介して実行中の [docling-serve](https://github.com/docling-project/docling-serve) インスタンスと通信し、[公式 Docling Java ライブラリ](https://docling-project.github.io/docling-java/current/)を使用して構築されています。


## Maven 依存関係 {#maven-dependency}

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-document-parser-docling</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```

このモジュールは `docling-serve-api`（インターフェース）に依存しており、`docling-serve-client`（リファレンス HTTP クライアント）をオプションのランタイム依存関係として含んでいます。

**アプリケーション内のほかのライブラリが `DoclingServeApi` 実装を提供しない場合**（Quarkus や Spring Boot の一部の統合は提供します）、リファレンスクライアントも明示的に追加してください。

```xml
<dependency>
    <groupId>ai.docling</groupId>
    <artifactId>docling-serve-client</artifactId>
    <version>0.7.1</version>
</dependency>
```

`langchain4j-document-parser-docling` が導入する `docling-serve-api` と同じバージョンを使用してください（`mvn dependency:tree` で確認できます）。異なるバージョンを混在させると、実行時に `DoclingServeApi.builder()` が失敗する場合があります。

[Quarkus](https://quarkus.io) や [Spring Boot](https://spring.io/projects/spring-boot) などのフレームワークは、独自の Docling 統合を提供しています。これらの特定の実装を組み込む方法については、[Docling Java ドキュメント](https://docling-project.github.io/docling-java/current/docling-serve/serve-client/#when-to-use-this-module)を参照してください。


## 使い方 {#usage}

`docling-serve` インスタンスを起動し（[docling-serve ドキュメント](https://github.com/docling-project/docling-serve)を参照）、`DoclingServeApi` クライアントを構築してパーサーに渡します：

```java
DoclingServeApi api = DoclingServeApi.builder()
        .baseUrl("http://localhost:5001")
        .build();

DoclingDocumentParser parser = DoclingDocumentParser.builder()
        .doclingClient(api)
        .build();

Document document = parser.parse(inputStream);
String text = document.text();
```

ファイル、ディレクトリ、URL、またはクラスパスからドキュメントを読み込み、
`file_name`、`absolute_directory_path`、`url` などの標準的なメタデータを
自動的に設定するには、`langchain4j` モジュールのローダーを
パーサーと併せて使用します：

```java
Document fromFile = FileSystemDocumentLoader.loadDocument(Path.of("/tmp/report.pdf"), parser);
Document fromUrl = UrlDocumentLoader.load("https://example.com/report.pdf", parser);
```

### Docling の操作の選択 {#choosing-the-docling-operation}

Docling が実行する操作（変換、階層的チャンク分割、ハイブリッドチャンク分割）は、
ビルダーに渡される [`DocumentRequest`](https://docling-project.github.io/docling-java/current/docling-serve/serve-api/#requests-convertdocumentrequest)
テンプレートによって制御されます。このテンプレートには、ドキュメントのソース以外のすべてが含まれます。
パーサーは、呼び出しのたびに、解析対象のドキュメントのソースをテンプレートの
新しいコピーに注入し、対応する Docling
エンドポイントにルーティングします。テンプレートが指定されていない場合は、プレーンな `ConvertDocumentRequest` が使用されます。

変換をカスタマイズするには、`ConvertDocumentOptions` を保持する
`ConvertDocumentRequest` を渡します：

```java
ConvertDocumentOptions options = ConvertDocumentOptions.builder()
        // configure options here
        .build();

DoclingDocumentParser parser = DoclingDocumentParser.builder()
        .doclingClient(api)
        .documentRequest(ConvertDocumentRequest.builder()
                .options(options)
                .build())
        .build();
```

> 非推奨の `Builder.options(ConvertDocumentOptions)` ショートカットは引き続き利用可能で、
> 単に `documentRequest(...)` に委譲しますが、Docling の操作も選択できるよう、
> `ConvertDocumentRequest` を渡すことを推奨します。

ドキュメントを変換する代わりにチャンク分割するには、
`HierarchicalChunkDocumentRequest` または `HybridChunkDocumentRequest` を渡します：

```java
DoclingDocumentParser parser = DoclingDocumentParser.builder()
        .doclingClient(api)
        .documentRequest(HybridChunkDocumentRequest.builder().build())
        .build();
```

テンプレートに含まれるドキュメントソースは無視されます。パーサーが
解析対象のドキュメントのソースを注入します。テンプレートは in-body 操作を記述している必要があります。
`BatchConvertDocumentRequest`、または in-body ではない
ターゲット（例：`ZipTarget` や `PresignedUrlTarget`）を持つリクエストの場合、`build()` は
失敗します。

### カスタムテキスト抽出 {#custom-text-extraction}

デフォルトでは、パーサーは変換レスポンスから markdown コンテンツを抽出し、チャンクレスポンスからは
チャンクのテキスト（改行区切り）を連結します。2 つのビルダーメソッドを使って、
テキストの抽出方法をカスタマイズできます。各メソッドは具体的なレスポンス型を受け取るため、キャストは不要です：

- `documentTextExtractor(Function<InBodyConvertDocumentResponse, String>)` — 変換
  リクエストに使用されます。さまざまな形式（markdown、HTML、text、doctags、JSON）の変換済みドキュメント、変換エラー、
  処理時間、ステータス情報にアクセスできます。
- `chunkTextExtractor(Function<ChunkDocumentResponse, String>)` — チャンク
  リクエストに使用されます。チャンクとそのメタデータにアクセスできます。

結果の `Document` 全体を制御したい場合（たとえば、構造化レスポンスから得られる出典情報などの
追加の `Metadata` を付与したい場合）は、代わりに
`Document` を返すバリアントを使用します：

- `documentExtractor(Function<InBodyConvertDocumentResponse, Document>)`
- `chunkExtractor(Function<ChunkDocumentResponse, Document>)`

各レスポンスの種類ごとに、テキスト抽出器**または** `Document` 抽出器の
**どちらか一方**を設定します。ペアの 2 つのバリアントは相互に排他的であり、両方を設定すると
（`documentTextExtractor` + `documentExtractor`、または
`chunkTextExtractor` + `chunkExtractor`）、`build()` が
`IllegalArgumentException` をスローします。

```java
DoclingDocumentParser parser = DoclingDocumentParser.builder()
        .doclingClient(api)
        .documentRequest(ConvertDocumentRequest.builder()
                .options(ConvertDocumentOptions.builder().toFormat(OutputFormat.JSON).build())
                .build())
        .documentExtractor(response -> {
            DoclingDocument doc = response.getDocument().getJsonContent();
            String fullText = buildFullText(doc);
            return Document.from(fullText, buildProvenanceMetadata(doc, fullText));
        })
        .build();
```

パーサーは、抽出器が返す内容に加えて、常に `document_size_bytes` メタデータエントリを追加します。

たとえば、markdown の代わりに HTML コンテンツを抽出するには：

```java
DoclingDocumentParser parser = DoclingDocumentParser.builder()
        .doclingClient(api)
        .documentTextExtractor(response -> response.getDocument().getHtmlContent())
        .build();
```

またはプレーンテキストを抽出するには：

```java
DoclingDocumentParser parser = DoclingDocumentParser.builder()
        .doclingClient(api)
        .documentTextExtractor(response -> response.getDocument().getTextContent())
        .build();
```

チャンクの連結方法をカスタマイズするには：

```java
DoclingDocumentParser parser = DoclingDocumentParser.builder()
        .doclingClient(api)
        .documentRequest(HybridChunkDocumentRequest.builder().build())
        .chunkTextExtractor(response -> response.getChunks().stream()
                .map(Chunk::getText)
                .collect(Collectors.joining("\n\n")))
        .build();
```

### 非同期 / リアクティブな解析 {#asynchronous--reactive-parsing}

`DoclingDocumentParser.parse(InputStream)` は、基盤となる非同期呼び出しをブロックすることで、同期的な
`DocumentParser` の契約を満たします。リアクティブまたはノンブロッキングなパイプラインでは、
`CompletionStage<Document>` を返す `parseAsync(InputStream)` を使用します：

```java
CompletionStage<Document> stage = parser.parseAsync(inputStream);
```

`parseAsync` は、executor 上で入力ストリームを読み取り、Docling を呼び出して `Document` を構築します
（[スレッドの選択](#choosing-the-threads)を参照）。そのため、呼び出しスレッドをブロックせずに戻ります。解析された
`Document`、または任意の失敗（`null`/空のストリーム、リクエスト構築エラー、
Docling 呼び出しからのエラー）は、返される stage を通じて配信されます。例外をスローするのではなく
例外的に完了するため、リアクティブな呼び出し側は
外側の `try/catch` を必要としません。

これは、たとえば Mutiny のようなリアクティブ型にそのまま組み込めます：

```java
Uni.createFrom().completionStage(() -> parser.parseAsync(inputStream));
```

#### スレッドの選択 {#choosing-the-threads}

デフォルトでは、`parseAsync` は LangChain4j がすべてのバックグラウンド処理に使用する executor 上で動作します。
Java 21 以降ではタスクごとに新しい仮想スレッド、Java 17 から 20 では上限なしのスレッドプールを使用します。
アプリケーションやフレームワークは `ExecutorProvider` SPI を使用して、LangChain4j 全体の executor を
置き換えられます。このパーサーだけに特定の executor を使用するには、ビルダーで設定します：

```java
Executor executor = Executors.newFixedThreadPool(4);

DoclingDocumentParser parser = DoclingDocumentParser.builder()
        .doclingClient(api)
        .executor(executor)
        .build();
```

パーサーはこの executor を終了しないため、そのライフサイクルは呼び出し元が管理します。

executor は `parseAsync` にのみ適用されます。`parse` は呼び出しスレッド上で動作するため、
パーサーの executor のスレッドから安全に呼び出せます。

> **スレッドについて。** パーサーの executor はパーサー自身の処理を実行します。
> Docling のネットワーク呼び出しは `DoclingServeApi` 実装が所有するスレッドで実行されます。
> リファレンスクライアント `docling-serve-client` は `CompletableFuture` のデフォルト非同期
> executor（通常は共通 `ForkJoinPool`）でタスクを送信、ポーリングし、結果を取得します。
> 独自の executor（専用プールや仮想スレッドなど）を使用するには、次のようにクライアント構築時に設定します。
> クライアントは executor を終了しないため、呼び出し元がライフサイクルを管理します。
> フレームワーク統合が提供する別の `DoclingServeApi` 実装では、この設定が無視または拒否される場合があります。

```java
Executor executor = Executors.newVirtualThreadPerTaskExecutor();

DoclingServeApi api = DoclingServeApi.builder()
        .baseUrl("http://localhost:5001")
        .asyncExecutor(executor)
        .build();
```

### Docling の呼び出し方法のカスタマイズ {#customizing-how-docling-is-called}

デフォルトでは、パーサーはリクエスト型に合う Docling の非同期変換またはチャンク分割エンドポイントを呼び出します。これらは Docling クライアントのスレッドでタスクを送信、ポーリングし、結果を取得します（上記のスレッドの説明を参照）。タスク/キューの動作やスレッドの選択だけのためにカスタム executor は不要です。次の場合に `DoclingRequestExecutor` を指定します。

- Docling 呼び出しの前後に**リトライやバックオフ**を追加する。
- ポーリング間隔を自分で制御するなど、**完全にカスタムなオーケストレーション**を実装する。

失敗時に変換を 1 回リトライするには：

```java
DoclingDocumentParser parser = DoclingDocumentParser.builder()
        .doclingClient(api)
        .requestExecutor((client, request) -> {
            ConvertDocumentRequest convertRequest = (ConvertDocumentRequest) request;
            return client.convertSourceAsync(convertRequest)
                    .exceptionallyCompose(error -> client.convertSourceAsync(convertRequest));
        })
        .build();
```

カスタム executor が指定されると、パーサーはリクエストの型やターゲットを制限しなくなる
（そのセマンティクスは executor が担う）ため、
`BatchConvertDocumentRequest` や in-body ではないターゲットなどの操作が利用可能になります。

## APIs {#apis}

- `DoclingDocumentParser`
- `DoclingRequestExecutor`


## 例 {#examples}

- [DoclingDocumentParserTest](https://github.com/langchain4j/langchain4j/blob/main/document-parsers/langchain4j-document-parser-docling/src/test/java/dev/langchain4j/data/document/parser/docling/DoclingDocumentParserTest.java)
- [DoclingDocumentParserIT](https://github.com/langchain4j/langchain4j/blob/main/document-parsers/langchain4j-document-parser-docling/src/test/java/dev/langchain4j/data/document/parser/docling/DoclingDocumentParserIT.java)
