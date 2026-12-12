---
sidebar_position: 2
---

# OpenAI 画像モデル {#openai-image-models}

:::note

これは`OpenAI`統合のドキュメントで、OpenAI REST APIのカスタムJava実装を使用しています。これはQuarkus（Quarkus RESTクライアントを使用）とSpring（SpringのRestClientを使用）で最もよく機能します。


LangChain4jは画像生成のためにOpenAIとの3つの異なる統合を提供しており、これは#1です：

- [OpenAI](/integrations/language-models/open-ai)はOpenAI REST APIのカスタムJava実装を使用し、Quarkus（Quarkus RESTクライアントを使用）とSpring（SpringのRestClientを使用）で最もよく機能します。

- [OpenAI 公式 SDK](/integrations/language-models/open-ai-official)は公式OpenAI Java SDKを使用します。
- [Azure OpenAI](/integrations/language-models/azure-open-ai)はMicrosoftのAzure SDKを使用し、高度なAzure認証メカニズムを含むMicrosoft Javaスタックを使用している場合に最適です。

:::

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


:::note

OpenAIは、DALL·E 2およびDALL·E 3モデルを非推奨とし、新しいGPT画像モデル
（`gpt-image-1`、`gpt-image-1-mini`、`gpt-image-1.5`、`gpt-image-2`、`chatgpt-image-latest`）に移行しました。
DALL·E固有のパラメータ`style`と`response-format`はAPIでサポートされなくなり、
削除されました。代わりに、新しいパラメータ`background`、`output-format`、`output-compression`、`moderation`
が利用できます。

:::

## `OpenAiImageModel`の作成 {#creating-openaiimagemodel}

### 通常のJava {#plain-java}
```java
ImageModel model = OpenAiImageModel.builder()
        .apiKey(System.getenv("OPENAI_API_KEY"))
        .modelName("gpt-image-1")
        .build();
```

### Spring Boot {#spring-boot}
`application.properties`に追加します：
```properties
# Mandatory properties: {#mandatory-properties}
langchain4j.open-ai.image-model.api-key=${OPENAI_API_KEY}
langchain4j.open-ai.image-model.model-name=gpt-image-1

# Optional properties: {#optional-properties}
langchain4j.open-ai.image-model.background=...
langchain4j.open-ai.image-model.base-url=...
langchain4j.open-ai.image-model.custom-headers=...
langchain4j.open-ai.image-model.log-requests=...
langchain4j.open-ai.image-model.log-responses=...
langchain4j.open-ai.image-model.max-retries=...
langchain4j.open-ai.image-model.moderation=...
langchain4j.open-ai.image-model.organization-id=...
langchain4j.open-ai.image-model.output-compression=...
langchain4j.open-ai.image-model.output-format=...
langchain4j.open-ai.image-model.project-id=...
langchain4j.open-ai.image-model.quality=...
langchain4j.open-ai.image-model.size=...
langchain4j.open-ai.image-model.timeout=...
langchain4j.open-ai.image-model.user=...
```

## トークン使用量 {#token-usage}

GPT画像モデルは、リクエストで使用されたトークン数を報告します。`OpenAiImageModel`はこれを
`OpenAiImageTokenUsage`として返し、入力トークンと出力トークンを画像トークンとテキスト
トークンにも分割します（OpenAIはそれぞれ異なる料金を設定しています）：

```java
Response<Image> response = model.generate("A watercolor painting of a lighthouse");

OpenAiImageTokenUsage tokenUsage = (OpenAiImageTokenUsage) response.tokenUsage();
tokenUsage.inputTokenCount();                    // all input tokens
tokenUsage.inputTokensDetails().textTokens();    // input tokens from the prompt
tokenUsage.inputTokensDetails().imageTokens();   // input tokens from input images (edits)
tokenUsage.outputTokenCount();                   // all output tokens
```

OpenAIが詳細を報告しない場合、詳細は`null`になります。DALL·Eモデルは使用量をまったく報告しないため、
それらでは`response.tokenUsage()`は`null`になります。

## 例 {#examples}

- [OpenAiImageModelExamples](https://github.com/langchain4j/langchain4j-examples/blob/main/open-ai-examples/src/main/java/OpenAiImageModelExamples.java)
