---
sidebar_position: 5
---

# Voyage AI

## Maven依存関係

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-voyage-ai</artifactId>
    <version>1.23.0-beta33</version>
</dependency>
```


## Voyage AI モデル

- `VoyageAiScoringModel`


## オブザーバビリティ

`VoyageAiScoringModel.builder().listeners(...)` で[リスナー](/tutorials/observability#scoringmodel-listener)を追加すると、
リクエスト、レスポンス、エラーを監視できます。

## 例
- [リランキング付き高度な RAG](https://github.com/langchain4j/langchain4j-examples/blob/main/rag-examples/src/main/java/_3_advanced/_03_Advanced_RAG_with_ReRanking_Example.java)
- [VoyageAiScoringModelExample](https://github.com/langchain4j/langchain4j-examples/blob/main/voyage-ai-examples/src/main/java/VoyageAiScoringModelExample.java)
