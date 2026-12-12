---
sidebar_position: 9
---

# Jina {#jina}

https://jina.ai/


## Maven依存関係 {#maven-dependency}

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-jina</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```

## API {#apis}

- `JinaEmbeddingModel`

## 機能 {#capabilities}

- **マルチモーダル**（`jina-clip-v2`、`jina-embeddings-v4` — モデル名から自動検出）：テキストと画像を埋め込みます。
  Jina は入力項目ごとに1つのモダリティのみを埋め込みます（テキストと画像が交互に含まれる入力を統合**しません**）。
  `EmbeddingRequest` の各入力には、単一の `TextContent` または単一の `ImageContent`（URL または base64）を渡してください。
- **入力タイプ**（`jina-embeddings-v3`、`jina-embeddings-v4`、`jina-embeddings-v5` — モデル名から自動検出）：
  検索クエリを、照合対象のドキュメントとは異なる方法で埋め込むことで、通常は検索品質が向上します。
  `EmbeddingRequest` で呼び出しごとに `EmbeddingInputType.QUERY` または `DOCUMENT` を設定するか、
  `EmbeddingStoreContentRetriever.embeddingInputType(...)` を使用して設定します。
  この機能を提供しないモデル（例：`jina-clip-v2`）は、パラメータを黙って無視するのではなく拒否します。
- **リスナー**：`JinaEmbeddingModel.builder().listeners(...)` で設定します。

リクエスト/レスポンス API とマルチモーダルの使い方については、[埋め込みモデル](/tutorials/rag#embedding-model)を参照してください。

## 例 {#examples}

- [JinaEmbeddingModelIT](https://github.com/langchain4j/langchain4j/blob/main/langchain4j-jina/src/test/java/dev/langchain4j/model/jina/JinaEmbeddingModelIT.java)
