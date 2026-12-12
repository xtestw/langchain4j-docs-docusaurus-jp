---
sidebar_position: 5
stableVersion: 1.25.0
betaVersion: 1.25.0-beta35
communityVersion: 1.25.0-beta35
description: JavaプロジェクトにLangChain4jを追加し、モデルと会話して、ツールとチャットメモリを備えた最初のAIサービスを構築します。
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# はじめる {#get-started}

このガイドでは、空のJavaプロジェクトから始めて、会話を記憶し、独自のJavaコードを呼び出すAIサービスを構築します。

:::tip フレームワークを使用していますか？
Quarkus、Spring Boot、Helidon、Micronautには、それぞれ専用の統合があります。
[Quarkus](/tutorials/quarkus-integration)、[Spring Boot](/tutorials/spring-boot-integration)、
[Helidon](/tutorials/helidon-integration)、[Micronaut](/tutorials/micronaut-integration)をご覧ください。
このページで扱う概念（AIサービス、ツール、チャットメモリ）は、どの環境でも共通です。
異なるのはセットアップ方法です。フレームワーク統合は依存関係を導入し、設定からモデルを作成して
AIサービスを接続するため、これらの部分については各フレームワークのガイドに従ってください。
:::

## 前提条件 {#prerequisites}

- Java 17以降。
- [OpenAI APIキー](https://platform.openai.com/api-keys)。
  ローカルマシンで動作するモデルを使用したい場合は、後述の[ローカルモデルを使用する](#use-a-local-model)をご覧ください。

## 1. 依存関係を追加する {#1-add-the-dependencies}

LangChain4jは、多数の[LLMプロバイダー](/integrations/language-models/)、
[埋め込み（ベクトル）ストア](/integrations/embedding-stores)などとの統合を提供しています。
統合ごとに固有の依存関係があります。このガイドではOpenAI（`langchain4j-open-ai`）を使用します。
`langchain4j`依存関係は、高レベルの[AIサービス](/tutorials/ai-services) APIを追加します。

<Tabs>
<TabItem value="maven" label="Maven" default>

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-open-ai</artifactId>
    <version>1.25.0</version>
</dependency>
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j</artifactId>
    <version>1.25.0</version>
</dependency>
```

</TabItem>
<TabItem value="gradle" label="Gradle">

```groovy
implementation 'dev.langchain4j:langchain4j-open-ai:1.25.0'
implementation 'dev.langchain4j:langchain4j:1.25.0'
```

</TabItem>
</Tabs>

<details>
<summary>部品表（BOM）</summary>

複数のLangChain4jモジュールを使用する場合は、BOMをインポートし、個々のモジュールのバージョンを省略します。
Mavenの場合：

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>dev.langchain4j</groupId>
            <artifactId>langchain4j-bom</artifactId>
            <version>1.25.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>dev.langchain4j</groupId>
        <artifactId>langchain4j-open-ai</artifactId>
    </dependency>
</dependencies>
```

Gradleの場合：

```groovy
implementation platform('dev.langchain4j:langchain4j-bom:1.25.0')
implementation 'dev.langchain4j:langchain4j-open-ai'
```

コミュニティ統合（アーティファクト名が`langchain4j-community-*`のもの）には、専用の`langchain4j-community-bom`があります。

:::note
`langchain4j-bom`には、常にすべてのLangChain4jモジュールの最新バージョンが含まれます。
:::

:::note
`langchain4j-bom`のバージョンは`1.25.0`ですが、
多くのモジュールはまだ`1.25.0-beta35`であるため、
今後これらのモジュールに破壊的変更が加わる可能性があります。
[安定性とバージョニング](/stability-and-versioning)を参照してください。
:::
</details>

<details>
<summary>SNAPSHOT依存関係（最新機能）</summary>

正式リリース前に最新機能を試したい場合は、
最新の`SNAPSHOT`依存関係を使用できます。
```xml
<repositories>
  <repository>
    <name>Central Portal Snapshots</name>
    <id>central-portal-snapshots</id>
    <url>https://central.sonatype.com/repository/maven-snapshots/</url>
    <releases>
      <enabled>false</enabled>
    </releases>
    <snapshots>
      <enabled>true</enabled>
    </snapshots>
  </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>dev.langchain4j</groupId>
        <artifactId>langchain4j</artifactId>
        <version>1.26.0-SNAPSHOT</version>
    </dependency>
</dependencies>
```
</details>

## 2. モデルと会話する {#2-chat-with-a-model}

誤って公開されないように、OpenAI APIキーはコード内ではなく環境変数に保存します。
```java
String apiKey = System.getenv("OPENAI_API_KEY");
```

`ChatModel`を作成します。ここでは`OpenAiChatModel`を使用します。
```java
ChatModel model = OpenAiChatModel.builder()
        .apiKey(apiKey)
        .modelName("gpt-6-luna")
        .reasoningEffort("none")
        .build();
```

`reasoningEffort("none")`はモデルの推論を無効にし、回答を高速かつ低コストにします。
ステップ4のツールにはこの設定が必要です。このモデルでは、`OpenAiChatModel`が使用するOpenAI API
（Chat Completions）は、推論を無効にした場合にのみツールを受け付けます。

それでは、会話を始めましょう。
```java
String answer = model.chat("Say 'Hello World'");
System.out.println(answer); // Hello World
```

`ChatModel`は低レベルAPIであり、各メッセージを自分で制御します。
多くのアプリケーションでは、代わりに高レベルAPIであるAIサービスを使用します。

## 3. AIサービスを作成する {#3-create-an-ai-service}

必要なものをJavaインターフェースとして記述すると、LangChain4jが実装します。
```java
interface Assistant {

    @SystemMessage("You are a friendly support agent of an online shop.")
    String chat(String userMessage);
}

Assistant assistant = AiServices.create(Assistant.class, model);

String answer = assistant.chat("Hello! How can you help me?");
```

`chat`を呼び出すと、LangChain4jはシステムメッセージとユーザーのメッセージをモデルに送信し、回答を返します。
`AiServices.create(...)`はショートカットです。以降のステップでは、ツールやチャットメモリなどを追加できる
`AiServices.builder(...)`を使用します。
AIサービスのメソッドは複数のパラメーターを受け取ったり、プロンプトテンプレートを使用したり、
`String`の代わりに独自のクラスやレコードを返したりすることもできます。
詳しくは[AIサービス](/tutorials/ai-services)と[構造化出力](/tutorials/structured-outputs)をご覧ください。

## 4. モデルにツールを与える {#4-give-the-model-a-tool}

ツールを使うと、モデルからJavaコードを呼び出せます。メソッドに`@Tool`を付けて役割を説明し、
ステップ3のものに代えて、このツールを組み込んだ`assistant`を構築します。
```java
class OrderTools {

    @Tool("Returns the delivery status of an order")
    String getOrderStatus(String orderId) {
        return "Order " + orderId + ": shipped, arrives tomorrow";
    }
}

Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(model)
        .tools(new OrderTools())
        .build();

String answer = assistant.chat("Where is my order 12345?");
// Your order 12345 has shipped and is expected to arrive tomorrow.
```

モデルは、ツールが必要なタイミングを自ら判断します。LangChain4jは、モデルが選んだ注文IDを使って
`getOrderStatus`を実行し、その結果をモデルに送り返して、モデルの最終回答を返します。

ユーザーはモデルが渡す引数に影響を与えられるため、ユーザー入力と同様に扱ってください。
実際のアプリケーションでは、たとえば注文が現在のユーザーのものか確認します。
モデルが実際のパラメーター名（`arg0`ではなく`orderId`）を認識できるよう、
`-parameters`オプションを付けてコードをコンパイルしてください。
詳しくは[パラメーター名](/tutorials/tools#parameter-name)をご覧ください。
そのほかの情報は[ツール](/tutorials/tools)、MCPサーバーのツールを使用する方法は[MCP](/tutorials/mcp)をご覧ください。

## 5. 会話を記憶する {#5-remember-the-conversation}

デフォルトでは、各呼び出しは独立しており、モデルは以前のメッセージを見ることができません。
会話を保持するためにチャットメモリを追加し、前のステップの`assistant`を置き換えます。
```java
Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(model)
        .tools(new OrderTools())
        .chatMemory(MessageWindowChatMemory.withMaxMessages(10))
        .build();

assistant.chat("Where is my order 12345?");
String answer = assistant.chat("And when will it arrive?");
// It is expected to arrive tomorrow.
```

`MessageWindowChatMemory`は、システムメッセージ、ツール呼び出し、ツール結果を含めて最大10件のメッセージを保持し、
新しいメッセージを受け取るたびにモデルへ送信します。

この`assistant`には、すべての呼び出し元が共有する会話が**1つ**だけあります。複数ユーザーのアプリケーションでは、
`@MemoryId`と`chatMemoryProvider`を使用してユーザーごとに独自のメモリを割り当ててください
（[AIサービスのチャットメモリ](/tutorials/ai-services#chat-memory)を参照）。そうしないと、ユーザー同士のメッセージが見えてしまいます。
会話をデータベースに保存する方法については、[チャットメモリ](/tutorials/chat-memory)をご覧ください。

<details>
<summary>完全なコード</summary>

すべてのステップを1つのファイルにまとめた、すぐに実行できるコードです。

```java
import dev.langchain4j.agent.tool.Tool;
import dev.langchain4j.memory.chat.MessageWindowChatMemory;
import dev.langchain4j.model.chat.ChatModel;
import dev.langchain4j.model.openai.OpenAiChatModel;
import dev.langchain4j.service.AiServices;
import dev.langchain4j.service.SystemMessage;

public class GetStarted {

    interface Assistant {

        @SystemMessage("You are a friendly support agent of an online shop.")
        String chat(String userMessage);
    }

    static class OrderTools {

        @Tool("Returns the delivery status of an order")
        String getOrderStatus(String orderId) {
            return "Order " + orderId + ": shipped, arrives tomorrow";
        }
    }

    public static void main(String[] args) {
        ChatModel model = OpenAiChatModel.builder()
                .apiKey(System.getenv("OPENAI_API_KEY"))
                .modelName("gpt-6-luna")
                .reasoningEffort("none")
                .build();

        Assistant assistant = AiServices.builder(Assistant.class)
                .chatModel(model)
                .tools(new OrderTools())
                .chatMemory(MessageWindowChatMemory.withMaxMessages(10))
                .build();

        System.out.println(assistant.chat("Where is my order 12345?"));
        System.out.println(assistant.chat("And when will it arrive?"));
    }
}
```

</details>

## ローカルモデルを使用する {#use-a-local-model}

ローカルマシンでモデルを実行するには、[Ollama](https://ollama.com/)をインストールし、
モデルをダウンロード（例：`ollama pull llama3.2`）して、Ollamaの依存関係を追加します。

<Tabs>
<TabItem value="maven" label="Maven" default>

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-ollama</artifactId>
    <version>1.25.0</version>
</dependency>
```

</TabItem>
<TabItem value="gradle" label="Gradle">

```groovy
implementation 'dev.langchain4j:langchain4j-ollama:1.25.0'
```

</TabItem>
</Tabs>

次に、`OpenAiChatModel`の代わりに`OllamaChatModel`を作成します。
```java
ChatModel model = OllamaChatModel.builder()
        .baseUrl("http://localhost:11434")
        .modelName("llama3.2")
        .build();
```

残りのコードは同じです。このようにして、[サポート対象のLLMプロバイダー](/integrations/language-models/)を切り替えます。
モデルとその統合は、使用する機能に対応している必要があります。たとえばツールには、
ツール呼び出しに対応したモデルが必要です（比較表の「Tools」列を参照）。

## 次のステップ {#next-steps}

- [AIサービス](/tutorials/ai-services)：AIサービスでできることのすべて。
- [RAG（検索拡張生成）](/tutorials/rag)：独自のドキュメントに基づいて質問に回答します。
- [エージェント](/tutorials/agents)：複数のAIサービスとツールをワークフローやエージェントに組み合わせます。
- [ガードレール](/tutorials/guardrails)と[ツールガードレール](/tutorials/tool-guardrails)：モデルへの入出力、およびツールの呼び出しと結果を検査します。
- [可観測性](/tutorials/observability)と[テスト](/tutorials/testing)：本番環境に備えます。
- [Quarkus](/tutorials/quarkus-integration)、[Spring Boot](/tutorials/spring-boot-integration)、
  [Helidon](/tutorials/helidon-integration)、[Micronaut](/tutorials/micronaut-integration)：各フレームワークでLangChain4jを使用します。
- [サンプル](https://github.com/langchain4j/langchain4j-examples)：プレーンJavaおよびフレームワークを使った完全なアプリケーション。
  [Quarkus LangChain4jのサンプル](https://github.com/quarkiverse/quarkus-langchain4j/tree/main/samples)もご覧ください。
