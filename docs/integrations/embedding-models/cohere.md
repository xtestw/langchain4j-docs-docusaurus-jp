---
sidebar_position: 4
---

# Cohere {#cohere}

## Maven依存関係 {#maven-dependency}

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-cohere</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```

## API {#apis}

- `CohereEmbeddingModel`

## 機能 {#capabilities}

- **マルチモーダル**（`embed-v4.0`）：テキストと画像を共有のベクトル空間に埋め込みます。テキストと画像が交互に含まれる入力は、1つの埋め込みに統合されます。
  画像入力は、`EmbeddingRequest` で `ImageContent`（URL または base64）として指定します。
- **呼び出しごとのパラメータ**：`input_type` — クエリとドキュメントで埋め込み方法を切り替えます
  （`EmbeddingInputType.QUERY` / `DOCUMENT`。それぞれ Cohere の `search_query` / `search_document` にマッピングされます）。
- **リスナー**：`CohereEmbeddingModel.builder().listeners(...)` で設定します。

リクエスト/レスポンス API とマルチモーダルの使い方については、[埋め込みモデル](/tutorials/rag#embedding-model)を参照してください。

## 例 {#examples}

- [CohereEmbeddingModelIT](https://github.com/langchain4j/langchain4j/blob/main/langchain4j-cohere/src/test/java/dev/langchain4j/model/cohere/CohereEmbeddingModelIT.java)
