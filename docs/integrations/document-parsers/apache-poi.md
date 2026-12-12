---
sidebar_position: 3
---

# Apache POI {#apache-poi}


## Maven依存関係 {#maven-dependency}

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-document-parser-apache-poi</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```


## API {#apis}

- `ApachePoiDocumentParser`


## 高度に圧縮されたファイル {#highly-compressed-files}

Apache POI は、圧縮率をチェックして高度に圧縮された ZIP ベースのドキュメント
（DOCX、PPTX、XLSX）を拒否します。Apache Tika が同じ JVM 内でドキュメントを解析するか、
そこでパーサーを作成すると（たとえば `new AutoDetectParser()`。その後そのパーサーを
Tika の `ForkParser` に渡す場合も同様）、JVM 全体でこのチェックが無効になります。
また、そのようなドキュメント内のファイル数上限も JVM 全体で 1,000 から 10,000 に引き上げられます。
同じアプリケーションで `langchain4j-document-parser-apache-tika` や Easy RAG を使用する場合など、
`ApachePoiDocumentParser` にも影響します。

このチェックがない場合、小さく高度に圧縮されたドキュメントの中には大量のメモリを
必要とするものがあります。アプリケーションの JVM で発生する `OutOfMemoryError` は、
ヒープ上限（`-Xmx`）が設定されていてもアプリケーション全体に影響する可能性があります。
そのため、信頼できないソースのドキュメントを解析する場合は、
独自のヒープ上限を持つ別プロセスで解析してください。


## 例 {#examples}

- [ApachePoiDocumentParserTest](https://github.com/langchain4j/langchain4j/blob/main/document-parsers/langchain4j-document-parser-apache-poi/src/test/java/dev/langchain4j/data/document/parser/apache/poi/ApachePoiDocumentParserTest.java)
