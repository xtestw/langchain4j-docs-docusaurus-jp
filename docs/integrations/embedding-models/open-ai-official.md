---
sidebar_position: 16
---

# OpenAI 公式 SDK {#openai-official-sdk}

:::note

これは[公式OpenAI Java SDK](https://github.com/openai/openai-java)を使用する`OpenAI 公式 SDK`統合のドキュメントです。

LangChain4jは埋め込みモデルを使用するためにOpenAIとの4つの異なる統合を提供しており、これは#2です：

- [OpenAI](/integrations/language-models/open-ai)はOpenAI REST APIのカスタムJava実装を使用し、Quarkus（Quarkus RESTクライアントを使用）とSpring（SpringのRestClientを使用）で最もよく機能します。
- [OpenAI 公式 SDK](/integrations/language-models/open-ai-official)は公式OpenAI Java SDKを使用します。
- [Azure OpenAI](/integrations/language-models/azure-open-ai)はMicrosoftのAzure SDKを使用し、高度なAzure認証メカニズムを含むMicrosoft Javaスタックを使用している場合に最適です。

:::

## この統合のユースケース {#use-cases-for-this-integration}

この統合は[OpenAI Java SDK GitHubリポジトリ](https://github.com/openai/openai-java)を使用し、以下から提供されるすべてのOpenAIモデルで動作します：

- OpenAI
- Azure OpenAI
- GitHub Models

また、OpenAI APIをサポートするモデルでも動作します。

## OpenAIドキュメント {#openai-documentation}

- [OpenAI Java SDK GitHubリポジトリ](https://github.com/openai/openai-java)
- [OpenAI APIドキュメント](https://platform.openai.com/docs/introduction)
- [OpenAI APIリファレンス](https://platform.openai.com/docs/api-reference)

## Maven依存関係 {#maven-dependency}

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-open-ai-official</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```

## モデルの設定 {#configuring-the-models}

OpenAIモデルを使用するには、通常、エンドポイントURL、APIキー、モデル名が必要です。これはモデルがホストされている場所によって異なりますが、この統合では自動設定によって簡単にしています：

### 一般的な設定 {#generic-configuration}

```java
import com.openai.models.embeddings.EmbeddingModel;
import dev.langchain4j.model.embedding.EmbeddingModel;
import dev.langchain4j.model.openaiofficial.OpenAiOfficialEmbeddingModel;

import static com.openai.models.embeddings.EmbeddingModel.TEXT_EMBEDDING_3_SMALL;

// ....

EmbeddingModel model = OpenAiOfficialEmbeddingModel.builder()
        .baseUrl(System.getenv("AZURE_OPENAI_ENDPOINT"))
        .apiKey(System.getenv("AZURE_OPENAI_KEY"))
        .modelName(TEXT_EMBEDDING_3_SMALL)
        .build();
```

### Azure OpenAIとGitHub Modelsの特定の設定 {#specific-configurations-for-azure-openai-and-github-models}

[OpenAI公式チャットモデル](/integrations/language-models/open-ai-official)の設定と同様に、`isAzure()`と`isGitHubModels()`メソッドを使用して、Azure OpenAIとGitHub Modelsで`OpenAiOfficialEmbeddingModel`を設定できます。

#### Azure OpenAI {#azure-openai}

```java
EmbeddingModel model = OpenAiOfficialEmbeddingModel.builder()
        .baseUrl(System.getenv("AZURE_OPENAI_ENDPOINT"))
        .apiKey(System.getenv("AZURE_OPENAI_KEY"))
        .modelName(TEXT_EMBEDDING_3_SMALL)
        .isAzure(true) // Not necessary if the base URL ends with `openai.azure.com`
        .build();
```

[OpenAI公式チャットモデル](/integrations/language-models/open-ai-official)のドキュメントで説明されているように、「パスワードレス」認証も使用できます。

#### GitHub Models {#github-models}

```java
EmbeddingModel model = OpenAiOfficialEmbeddingModel.builder()
        .modelName(TEXT_EMBEDDING_3_SMALL)
        .isGitHubModels(true)
        .build();
```

## モデルの使用 {#using-the-models}

モデルが設定されたら、埋め込みを作成するために使用できます：

```java
Response<Embedding> response = model.embed("Please embed this sentence.");
```
