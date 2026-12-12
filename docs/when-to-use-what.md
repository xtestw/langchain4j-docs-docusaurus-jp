---
sidebar_position: 3
title: 何をいつ使うか
description: "LangChain4j での構築方法の選び方：AI サービス、エージェント（ワークフローまたはスーパーバイザー）、低レベル ChatModel API、フレームワーク統合、Easy RAG またはカスタム RAG パイプライン。"
---

# 何をいつ使うか {#when-to-use-what}

LangChain4j は、同じものを異なるレベルで構築するいくつかの方法を提供します。
このページはその選択を助けます。要するに：

**Java インターフェースから始めましょう。必要なときにエージェントを使い、制御が必要なときは構成要素へ降りましょう。**

これらのレベルは別々の製品ではありません。互いの上に構築されており、1 つのアプリケーションで混在できます。
エージェントは AI サービスのように構築され、AI サービスは `ChatModel` を呼び出し、どの部分も置き換えたり
カスタマイズしたりできます。

## 概要 {#overview}

| やりたいこと | 使うもの | 開始ページ |
|---|---|---|
| モデルと会話し、データを Java オブジェクトに抽出し、モデルにメソッドを呼び出させる | AI サービス | [AI サービス](/tutorials/ai-services) |
| 自分のドキュメントから質問に答える | AI サービス付きの RAG | [RAG](/tutorials/rag) |
| コードが定義した順序で、それぞれ独自の指示を持つ複数のステップを実行する | エージェント型ワークフロー | [ワークフロー](/tutorials/agents#workflow-patterns) |
| 次にどのエージェントを呼ぶかをモデルに決めさせる | スーパーバイザーエージェント | [スーパーバイザー](/tutorials/agents#pure-agentic-ai) |
| すべてのメッセージとリクエストを自分で制御する | 低レベル `ChatModel` API | [チャットと言語モデル](/tutorials/chat-and-language-models) |
| Quarkus、Spring Boot、Helidon、Micronaut、Jakarta EE で LangChain4j を使う | フレームワーク向け統合 | [フレームワーク](#plain-java-or-a-framework-integration) |

## AI サービス：ここから始める {#ai-services-start-here}

[AI サービス](/tutorials/ai-services) は、LangChain4j が実装してくれる Java インターフェースです。
必要なものを宣言すると、LangChain4j がリクエストをモデルに送り、回答をメソッドの戻り値の型に変換します。

```java
interface Assistant {

    @SystemMessage("You are a friendly support agent of an online shop.")
    String chat(String userMessage);
}

Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(model)
        .tools(new OrderTools())
        .chatMemory(MessageWindowChatMemory.withMaxMessages(10))
        .build();
```

ここでの `OrderTools` は、[はじめる](/get-started#4-give-the-model-a-tool) にあるように、
`@Tool` でアノテートされたメソッドを持つクラスです。
同じインターフェースに、[ツール](/tutorials/tools)、[チャットメモリ](/tutorials/chat-memory)、
[RAG](/tutorials/rag)、[ガードレール](/tutorials/guardrails)、[構造化出力](/tutorials/structured-outputs)
（独自のクラスや record を返すメソッド）を付与できます。
ツール付きの AI サービスはすでに単純なエージェントです。モデルは回答できるまでループでどのツールを呼ぶかを決めます。

ほとんどの機能には AI サービスを使ってください。アシスタント、チャットボット、データ抽出、分類、要約、
およびモデルが少数のツールを必要とするタスクです。エージェントを後で構築する予定がある場合も含め、ここが最良の出発点です。

## エージェント：1 つの AI サービスでは足りないとき {#agents-when-one-ai-service-is-not-enough}

`langchain4j-agentic` モジュールは、複数のエージェントを 1 つのシステムにまとめます。各エージェントは AI サービスのように定義します。
次のような場合に検討してください。

- タスクに複数のステップがあり、各ステップに独自の指示、ツール、またはモデルが必要；
- 多数のツールを持つ 1 つのプロンプトが長くなりすぎる、またはモデルがタスクを混同する；
- 実行に時間がかかる、人の入力を待つ、または再起動後に継続する必要がある。

主なスタイルは 2 つで、入れ子にもできます。

- **ワークフロー**（シーケンス、ループ、並列、条件）は、コードが定義した順序でエージェントを実行します。
  予測可能で、計画したモデル呼び出しだけを使い、テストしやすいです。手順が分かっているときはこちらを優先してください。
- **スーパーバイザー**エージェントは、リクエストが完了するまで次にどのエージェントを呼ぶかをモデルに尋ねます。
  手順を事前に決められないリクエストに向きますが、モデル呼び出しが増え、予測とテストが難しくなります。

概要は [Java における AI エージェント](/tutorials/ai-agents-in-java)、完全なガイドは
[エージェントとエージェント型 AI](/tutorials/agents) を参照してください。

## 低レベル API：完全な制御 {#the-low-level-api-full-control}

AI サービスの下には構成要素があります。[`ChatModel`](/tutorials/chat-and-language-models)、
`SystemMessage` や `UserMessage` などのメッセージ、[`ChatMemory`](/tutorials/chat-memory)、
ツール仕様、埋め込みモデルとストアです。自分で組み合わせます。

```java
ChatRequest request = ChatRequest.builder()
        .messages(
                SystemMessage.from("You are a friendly support agent of an online shop."),
                UserMessage.from("Where is my order 12345?"))
        .temperature(0.2)
        .build();

ChatResponse response = model.chat(request);
String answer = response.aiMessage().text();
```

どのメッセージを送るか、各リクエストのパラメータ、各レスポンスの扱い
（たとえばモデルが要求したツール呼び出しを実行するかどうか）を自分で決めます。
代償はコード量の増加です。AI サービスが代わりにしてくれることを自分で書きます。

この制御が必要なとき、または LangChain4j の上に独自の抽象を構築するときは、低レベル API を使ってください。
レベルを混在させることもできます。AI サービスは独自の `ChatMemory`、`ContentRetriever`、またはツール実行器を使えます。

## プレーン Java かフレームワーク統合か {#plain-java-or-a-framework-integration}

LangChain4j はプレーン Java で動作します。このサイトの例のように、ビルダーでモデルと AI サービスを作成します。
アプリケーションがフレームワークを使う場合、その統合は設定からモデルを作成し、
AI サービスを注入可能にします。

- **Quarkus**：[Quarkus LangChain4j 拡張](/tutorials/quarkus-integration)。
- **Spring Boot**：[Spring Boot starters](/tutorials/spring-boot-integration)。
- **Helidon**：[Helidon 統合](/tutorials/helidon-integration)。
- **Micronaut**：[Micronaut 統合](/tutorials/micronaut-integration)。
- **Jakarta EE**：[CDI 統合](/integrations/frameworks/cdi)。

概念はどこでも同じです（AI サービス、ツール、チャットメモリ、RAG、エージェント）。したがってこのサイトで学ぶ内容は
通用します。すでに使っているフレームワークの統合を使い、フレームワークがなければプレーン Java を使ってください。

## RAG：Easy RAG またはカスタムパイプライン {#rag-easy-rag-or-a-custom-pipeline}

自分のドキュメントから質問に答えるために、LangChain4j は複数のレベルで [RAG](/tutorials/rag)
（検索拡張生成）を提供します。

- **[Easy RAG](/tutorials/rag#easy-rag)**：ドキュメントを指すだけで、解析と分割の方法を選び、
  JVM 内で動く埋め込みモデルを使います。最初の試行やプロトタイプに適しています。
- **[カスタムパイプライン](/tutorials/rag#core-rag-apis)**：ドキュメントの読み込みと分割、埋め込みモデル、
  [埋め込みストア](/integrations/embedding-stores/)（たとえばすでに運用しているデータベース）を自分で選びます。
- **[高度な RAG](/tutorials/rag#advanced-rag)**：回答をさらに良くする必要があるときに、クエリ変換、複数ソース間のルーティング、
  再ランキングを追加します。

Easy RAG から始め、必要になったら部品を 1 つずつ置き換えることができます。

## 次のステップ {#next-steps}

- [はじめる](/get-started)：ツールとチャットメモリ付きの最初の AI サービスを構築する。
- [AI サービス](/tutorials/ai-services)：AI サービスができることすべて。
- [Java における AI エージェント](/tutorials/ai-agents-in-java)：LangChain4j におけるエージェントの概要。
