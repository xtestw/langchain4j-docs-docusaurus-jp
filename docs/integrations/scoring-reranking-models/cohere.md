---
sidebar_position: 2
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


## Cohere モデル {#cohere-models}

- `CohereScoringModel`


## オブザーバビリティ {#observability}

`CohereScoringModel.builder().listeners(...)` で[リスナー](/tutorials/observability#scoringmodel-listener)を追加すると、
リクエスト、レスポンス、エラーを監視できます。

## 例 {#examples}
- [Cohere を使用したリランキング付き高度な RAG](https://github.com/langchain4j/langchain4j-examples/blob/main/rag-examples/src/main/java/_3_advanced/_03_Advanced_RAG_with_ReRanking_Example.java)
