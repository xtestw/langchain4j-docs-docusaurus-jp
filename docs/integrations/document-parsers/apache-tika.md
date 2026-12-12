---
sidebar_position: 2
---

# Apache Tika {#apache-tika}


## Maven依存関係 {#maven-dependency}

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-document-parser-apache-tika</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```


## API {#apis}

- `ApacheTikaDocumentParser`


## 使用方法 {#usage}

`ApacheTikaDocumentParser` はドキュメントの形式（PDF、DOC、DOCX、PPT、PPTX、XLS、XLSX、および
[その他多数](https://tika.apache.org/3.0.0/formats.html)）を検出し、テキストを抽出します：

```java
DocumentParser parser = new ApacheTikaDocumentParser();
Document document = parser.parse(inputStream);
```

パーサーを設定するには、ビルダーを使用します：

```java
DocumentParser parser = ApacheTikaDocumentParser.builder()
        .includeMetadata(true) // Tika が抽出したメタデータ（コンテンツタイプなど）を Document に追加
        .maxCharacters(20_000_000)
        .build();
```

ビルダーは Tika コンポーネントの Supplier（`parserSupplier`、`contentHandlerSupplier`、
`metadataSupplier`、`parseContextSupplier`）も受け取ります。これらはドキュメントを解析するたびに一度呼び出されます。


## 抽出文字数の上限 {#maximum-number-of-extracted-characters}

デフォルトでは、パーサーは 1 つのドキュメントから最大 10,000,000 文字のテキストを抽出します。
この文字数には、各段落の後などに Tika がテキストへ追加する改行やその他の空白も含まれます。
ドキュメントにそれ以上のテキストが含まれる場合、`parse` は `Document` を返さずに
`RuntimeException` をスローします。例外メッセージには上限が示され、原因は Tika の
`WriteLimitReachedException` です。

別の上限を設定するには `maxCharacters` を使用します。すべてのテキストを抽出するには `-1` を使用します：

```java
DocumentParser parser = ApacheTikaDocumentParser.builder()
        .maxCharacters(-1)
        .build();
```

この上限はデフォルトのコンテンツハンドラーに適用されます。`contentHandlerSupplier` で独自の
コンテンツハンドラーを指定した場合、収集するテキスト量はそのハンドラーが決定し
（例：`new BodyContentHandler(limit)`）、`maxCharacters` を同時に設定することはできません。

`ApacheTikaDocumentParser` は、パーサーが指定されていない場合に
`FileSystemDocumentLoader` と Easy RAG が使用するパーサーでもあります。
ディレクトリの読み込み時には、上限を超えるテキストを持つドキュメントはスキップされ、
ログに警告が記録されます。上限を変更するには、たとえば上限なしのパーサーを自分で渡します：

```java
List<Document> documents = FileSystemDocumentLoader.loadDocuments(
        "/home/langchain4j/documentation",
        ApacheTikaDocumentParser.builder().maxCharacters(-1).build());
```


## 信頼できないソースのドキュメント {#documents-from-untrusted-sources}

この上限が制限するのは抽出されるテキスト量です。Tika がドキュメントを読み取るために必要な
すべてのメモリを制限するものではありません。小さく高度に圧縮されたドキュメントの中には、
上限が適用される前に大量のメモリを必要とするものがあります。
アプリケーションの JVM で発生する `OutOfMemoryError` は、ヒープ上限（`-Xmx`）が設定されていても
アプリケーション全体に影響する可能性があります。独自のヒープ上限を持つ別プロセスだけが影響を隔離できます。

そのため、信頼できないソースのドキュメントを解析する場合は、独自のヒープ上限を持つ別プロセスで解析してください。
Tika 3.x では Tika の `ForkParser` を使用でき、`parserSupplier(...)` でビルダーに渡します。
別プロセスは抽出したテキストをアプリケーションへ返すため、アプリケーションのヒープと比べて
小さいヒープ上限を設定してください。`ForkParser` は新しい Java プロセスを起動するので、
Java ランタイムが必要で、ネイティブイメージにコンパイルされたアプリケーションでは動作しません。

Tika が JVM 内でドキュメントを解析するか、そこでパーサーを作成すると
（たとえば `new AutoDetectParser()`。その後そのパーサーを `ForkParser` に渡す場合も同様）、
その JVM 全体で ZIP ベースのドキュメント（DOCX、PPTX、XLSX）に対する Apache POI の圧縮率チェックが
無効になります。また、そのようなドキュメント内のファイル数上限も JVM 全体で 1,000 から
10,000 に引き上げられます。同じ JVM 内の `ApachePoiDocumentParser` にも影響します。


## 例 {#examples}

- [ApacheTikaDocumentParserTest](https://github.com/langchain4j/langchain4j/blob/main/document-parsers/langchain4j-document-parser-apache-tika/src/test/java/dev/langchain4j/data/document/parser/apache/tika/ApacheTikaDocumentParserTest.java)
