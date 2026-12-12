---
sidebar_position: 19
---

# Voyage AI {#voyage-ai}

## Maven依存関係 {#maven-dependency}

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-voyage-ai</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```

## API {#apis}

- `VoyageAiEmbeddingModel`

## 機能 {#capabilities}

- **マルチモーダル**（`voyage-multimodal-3`、`voyage-multimodal-3.5` — モデル名から自動検出）：
  テキストと画像を共有のベクトル空間に埋め込みます。テキストと画像が交互に含まれる入力は、1つの埋め込みに統合されます。
  画像入力は、`EmbeddingRequest` で `ImageContent`（URL または base64）として指定します。
- **呼び出しごとのパラメータ**：`input_type`（`EmbeddingInputType.QUERY` / `DOCUMENT`）、および Voyage AI 独自の
  `truncation` と `encoding_format`（`VoyageAiEmbeddingRequestParameters` 経由）。ビルダーで設定した値は
  すべての呼び出しのデフォルトとなり、リクエストで設定した値はその呼び出しに限りデフォルトを上書きします。`truncation(false)`
  を指定すると、モデルのコンテキストを超える入力は短縮されず、呼び出しが失敗します。`encoding_format`
  （`"base64"`）はより小さなレスポンスを要求するだけで、返される埋め込みは同じです。また、テキストモデルのみが
  対応しているため、マルチモーダルモデルでは拒否されます。
- **リスナー**：`VoyageAiEmbeddingModel.builder().listeners(...)` で設定します。

リクエスト/レスポンス API とマルチモーダルの使い方については、[埋め込みモデル](/tutorials/rag#embedding-model)を参照してください。

## 例 {#examples}

- [VoyageAiEmbeddingModelIT](https://github.com/langchain4j/langchain4j/blob/main/langchain4j-voyage-ai/src/test/java/dev/langchain4j/model/voyageai/VoyageAiEmbeddingModelIT.java)
- [VoyageAiEmbeddingModelExample](https://github.com/langchain4j/langchain4j-examples/blob/main/voyage-ai-examples/src/main/java/VoyageAiEmbeddingModelExample.java)
