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


## 抽出文字数の上限 {#maximum-number-of-extracted-characters}

デフォルトでは、パーサーは文書から最大 10,000,000 文字のテキストを抽出します。Apache POI が追加する改行や空白も数に含まれます。上限を超えると `parse` は `Document` を返さず `RuntimeException` を投げ、例外メッセージに上限が示されます。
文書の一部は一度だけ保存され、テキストには何度も現れるため、小さな文書でも大量のテキストを生成できます。パーサーは Apache POI がそのテキストを作る前に上限を確認します。
- 表計算（XLS、XLSX）では、複数のセルが同じテキストや数値書式を参照できるため、整形済みの数値を含むセルのテキストを先に合計します。
- DOCX では Apache POI が文書を読む前に、脚注と文末脚注から参照元の各段落にコピーされるテキストを合計します。その後 POI と同様に節ごとのヘッダーとフッター、参照段落ごとのコメントを繰り返してテキストを作り、上限を超えた時点で停止します。
- プレゼンテーション（PPT、PPTX）では POI と同様に各スライドにヘッダーとフッターを追加しながらテキストを作り、上限で停止します。
- DOC では POI が参照のたびに埋め込みオブジェクトを抽出するため、他の文書や表計算などのテキストを参照ごとに加算します。2 回目以降の参照では少なくともオブジェクトのバイト数を数えます。パーサーは各オブジェクトを同じ上限で一度だけ読みます。

アプリが Apache POI のイベントベースの抽出器で XLS を読む設定（`ExtractorFactory.setAllThreadsPreferEventExtractors(true)` または `ExtractorFactory.setThreadPrefersEventExtractors(true)`）の場合、テキスト生成前に上限を確認できません。上限を無効にしなければ XLS の `parse` は `IllegalStateException` を投げます。

別の上限には `maxCharacters` を使います。全テキストの抽出には `-1` を指定します。

```java
DocumentParser parser = ApachePoiDocumentParser.builder()
        .maxCharacters(-1)
        .build();
```

## 非圧縮時の増加量の上限 {#maximum-uncompressed-growth}

DOCX、PPTX、XLSX は ZIP アーカイブです。主に XML からなる各部分は圧縮され、Apache POI は文書を読むためメモリに展開します。パーサーは先に各部分の非圧縮サイズから圧縮サイズを引き、増加量を合計します。画像や動画などは既に圧縮されているため、ほとんど増えません。

増加量の合計はデフォルトで最大 50,000,000 バイトです。超えると `parse` は `Document` を返さず `RuntimeException` を投げ、例外に上限が示されます。暗号化された DOCX など OLE2 内に保存されたファイルにも適用します。圧縮されていない DOC、PPT、XLS は対象外です。

別の上限は `maxUncompressedGrowth` で設定します。例を示します。

```java
DocumentParser parser = ApachePoiDocumentParser.builder()
        .maxUncompressedGrowth(200_000_000)
        .build();
```

`maxUncompressedGrowth(-1)` でチェックを無効にします。

`-1` はこのパーサーのチェックだけを無効にします。以下の Apache POI 自体のチェックは引き続き適用されます。

`FileSystemDocumentLoader` はディレクトリ読み込み時にこれらの例外を捕捉し、チェックに失敗した文書をスキップして警告を記録します。

## 信頼できないソースの文書 {#documents-from-untrusted-sources}

これらの上限は抽出テキストと圧縮部分の増加量を制限します。POI が文書を読むために使うメモリ全体は制限しません。POI はテキスト抽出前に展開した XML をオブジェクトとして保持し、XML の約 5 倍のメモリを使う場合があります。非圧縮の部分は増えず、ファイルサイズだけで制限されます。ヒープ上限（`-Xmx`）があっても、アプリの JVM での `OutOfMemoryError` はアプリ全体に影響し得ます。信頼できない文書は受け入れるファイルサイズを制限し、独自のヒープ上限を持つ別プロセスで解析してください。

Apache POI は圧縮率を検査し、DOCX、PPTX、XLSX の高度に圧縮された部分を拒否します。Apache Tika が同じ JVM で文書を解析するかパーサーを作成すると（`new AutoDetectParser()` など。後で Tika の `ForkParser` に渡す場合も同様）、JVM 全体でこのチェックを無効にします。内部ファイル数の上限も JVM 全体で 1,000 から 10,000 に増やします。同じアプリで `langchain4j-document-parser-apache-tika` や Easy RAG を使う場合など、`ApachePoiDocumentParser` にも影響します。

## 例 {#examples}

- [ApachePoiDocumentParserTest](https://github.com/langchain4j/langchain4j/blob/main/document-parsers/langchain4j-document-parser-apache-poi/src/test/java/dev/langchain4j/data/document/parser/apache/poi/ApachePoiDocumentParserTest.java)
