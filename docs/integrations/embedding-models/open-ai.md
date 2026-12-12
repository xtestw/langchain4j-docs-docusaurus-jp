---
sidebar_position: 15
---

# OpenAI {#openai}

:::note

これは、Quarkus（Quarkus RESTクライアントを使用）とSpring（SpringのRestClientを使用）で最もよく機能するOpenAI REST APIのカスタムJava実装を使用する`OpenAI`統合のドキュメントです。

LangChain4jは埋め込みモデルを使用するためにOpenAIとの3つの異なる統合を提供しており、これは#1です：

- [OpenAI](/integrations/language-models/open-ai)はOpenAI REST APIのカスタムJava実装を使用し、Quarkus（Quarkus RESTクライアントを使用）とSpring（SpringのRestClientを使用）で最もよく機能します。
- [OpenAI 公式 SDK](/integrations/language-models/open-ai-official)は公式OpenAI Java SDKを使用します。
- [Azure OpenAI](/integrations/language-models/azure-open-ai)はMicrosoftのAzure SDKを使用し、高度なAzure認証メカニズムを含むMicrosoft Javaスタックを使用している場合に最適です。

:::

- https://platform.openai.com/docs/guides/embeddings
- https://platform.openai.com/docs/api-reference/embeddings

## Maven依存関係 {#maven-dependency}

### 通常のJava {#plain-java}
```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-open-ai</artifactId>
    <version>1.25.0</version>
</dependency>
```

### Spring Boot {#spring-boot}
```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-open-ai-spring-boot4-starter</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```

:::note
このスターターには **Spring Boot 4** が必要です。**Spring Boot 3** では、代わりに `langchain4j-open-ai-spring-boot-starter` を使用してください。
詳細は[Spring Boot 統合](/tutorials/spring-boot-integration#supported-versions)を参照してください。
:::

## `OpenAiEmbeddingModel`の作成 {#creating-openaiembeddingmodel}

### 通常のJava {#plain-java}
```java
EmbeddingModel model = OpenAiEmbeddingModel.builder()
        .apiKey(System.getenv("OPENAI_API_KEY"))
        .modelName("text-embedding-3-small")
        .build();
```

### Spring Boot {#spring-boot}
`application.properties`に追加します：
```properties
# Mandatory properties: {#mandatory-properties}
langchain4j.open-ai.embedding-model.api-key=${OPENAI_API_KEY}
langchain4j.open-ai.embedding-model.model-name=text-embedding-3-small

# Optional properties: {#optional-properties}
langchain4j.open-ai.embedding-model.base-url=...
langchain4j.open-ai.embedding-model.custom-headers=...
langchain4j.open-ai.embedding-model.dimensions=...
langchain4j.open-ai.embedding-model.log-requests=...
langchain4j.open-ai.embedding-model.log-responses=...
langchain4j.open-ai.embedding-model.max-retries=...
langchain4j.open-ai.embedding-model.organization-id=...
langchain4j.open-ai.embedding-model.project-id=...
langchain4j.open-ai.embedding-model.timeout=...
langchain4j.open-ai.embedding-model.user=...
```

## カスタム埋め込みリクエストパラメータの設定 {#setting-custom-embedding-request-parameters}

`OpenAiEmbeddingModel`を使用する場合、HTTPリクエストのJSONボディ内で
埋め込みリクエストにカスタムパラメータを設定できます。これは、
プロバイダー固有の埋め込みパラメータを必要とするOpenAI互換プロバイダーで便利です：
```java
EmbeddingModel model = OpenAiEmbeddingModel.builder()
        .baseUrl("https://integrate.api.nvidia.com/v1")
        .apiKey(System.getenv("NVIDIA_API_KEY"))
        .modelName("nvidia/nv-embedqa-e5-v5")
        .customParameters(Map.of("input_type", "passage"))
        .build();
```

## 機能 {#capabilities}

- **呼び出しごとのパラメータ**（`EmbeddingRequest`経由）：`dimensions` — `text-embedding-3`モデルで出力の次元数を削減します。
  OpenAI固有の`user`、`encoding_format`、および任意のパススルーパラメータは、
  `OpenAiEmbeddingRequestParameters`を通じて利用できます（たとえばNVIDIAの`input_type`に使用されます）。
- テキストのみ（画像入力は不可）。
- **リスナー**：`OpenAiEmbeddingModel.builder().listeners(...)`で設定します。

リクエスト/レスポンスAPIについては、[埋め込みモデル](/tutorials/rag#embedding-model)を参照してください。

## 例 {#examples}

- [OpenAiEmbeddingModelExamples](https://github.com/langchain4j/langchain4j-examples/blob/main/open-ai-examples/src/main/java/OpenAiEmbeddingModelExamples.java)
