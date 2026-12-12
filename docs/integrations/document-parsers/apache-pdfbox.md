---
sidebar_position: 4
---

# Apache PDFBox {#apache-pdfbox}


## Maven依存関係 {#maven-dependency}

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-document-parser-apache-pdfbox</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```


## API {#apis}

- `ApachePdfBoxDocumentParser`


## 使用方法 {#usage}

`ApachePdfBoxDocumentParser` は PDF ファイルからテキストを抽出します：

```java
DocumentParser parser = new ApachePdfBoxDocumentParser();
Document document = parser.parse(inputStream);
```

パーサーを設定するには、ビルダーを使用します：

```java
DocumentParser parser = ApachePdfBoxDocumentParser.builder()
        .includeMetadata(true) // PDF ファイルのメタデータ（作成者など）を Document に追加
        .maxCharacters(20_000_000)
        .maxCharactersPerPage(200_000)
        .build();
```


## 抽出文字数の上限 {#maximum-number-of-extracted-characters}

デフォルトでは、パーサーは 1 つのドキュメントから最大 10,000,000 文字のテキストを抽出し、
1 ページから最大 100,000 文字を読み取ります：

- ドキュメントごとの上限は、PDFBox が単語、行、ページの間に追加する空白や改行を含む、
  返されるテキストの文字数を数えます。PDFBox が 1 ページからこの上限を超える文字を
  読み取った場合も上限超過になります。
- ページごとの上限は、PDFBox がページのテキストを読み取るとき、空白や改行を追加する前の
  文字数を数えます。ページ上に描画されたすべての文字が、同じ位置に複数回描画された場合も数えられます。

ドキュメントまたはページにそれ以上の文字が含まれる場合、`parse` は `Document` を返さずに
`RuntimeException` をスローします。例外メッセージには超過した上限が示されます。

ページごとの上限があるのは、PDFBox がページ全体の処理を終えるまで、
各文字を位置やフォントとともにメモリへ保持するためです。
テキストが密なページでも通常は数千文字程度です。

別の上限を設定するには `maxCharacters` と `maxCharactersPerPage` を使用します。
上限を解除するには `-1` を使用します：

```java
DocumentParser parser = ApachePdfBoxDocumentParser.builder()
        .maxCharacters(-1)
        .maxCharactersPerPage(-1)
        .build();
```

これらの上限が制限するのは抽出されるテキスト量です。PDFBox がドキュメントを読み取るために必要な
すべてのメモリを制限するものではありません。小さく高度に圧縮された PDF ファイルの中には、
これらの上限が適用される前に大量のメモリを必要とするものがあります。
アプリケーションの JVM で発生する `OutOfMemoryError` は、ヒープ上限（`-Xmx`）が設定されていても
アプリケーション全体に影響する可能性があります。そのため、信頼できないソースのドキュメントを解析する場合は、
独自のヒープ上限を持つ別プロセスで解析してください。


## 例 {#examples}

- [ApachePdfBoxDocumentParserTest](https://github.com/langchain4j/langchain4j/blob/main/document-parsers/langchain4j-document-parser-apache-pdfbox/src/test/java/dev/langchain4j/data/document/parser/apache/pdfbox/ApachePdfBoxDocumentParserTest.java)
