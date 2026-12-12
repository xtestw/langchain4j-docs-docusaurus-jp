---
sidebar_position: 6.5
title: Java における AI エージェント
description: "LangChain4j で Java の AI エージェントを構築：ツール付きエージェント、ワークフロー、スーパーバイザーエージェント、その他のエージェント型パターン、A2A と MCP。永続化、ヒューマンインザループ、本番向けオブザーバビリティに対応。"
---

# Java における AI エージェント {#ai-agents-in-java}

このページは、LangChain4j で Java の AI エージェントを構築する概要です。エージェントとは何か、
構築方法、本番での動かし方、何にどの依存関係を追加するか、を説明します。
すべてのオプションとさらに多くの例がある完全なガイドは
[エージェントとエージェント型 AI](/tutorials/agents) を参照してください。

## AI エージェントとは？ {#what-is-an-ai-agent}

AI エージェントは、大規模言語モデル（LLM）を使い、複数のステップで目標に向かって進むプログラムです。
各ステップでモデルは次に何をするかを決めます。ツール（自分のコードのメソッド、またはリモートサービス）を呼ぶ、
別のエージェントに尋ねる、または最終回答を出す、のいずれかです。

エージェント型システムは通常、次の 2 つのスタイルを組み合わせます：

- **ワークフロー**：ステップの順序をコードが決めます（例：下書きを書き、レビューし、翻訳する）。
  各ステップはモデルを使えます。ワークフローは予測しやすく、テストしやすいです。
- **自律エージェント**：モデルがループの中で次のステップを決め、タスクが終わるまで続けます。
  柔軟ですが予測しにくく、通常はモデル呼び出しが増えます。

LangChain4j は両方をサポートし、混ぜることもできます。ワークフローに自律エージェントを含めたり、
自律エージェントがワークフローを呼んだりできます。

## LangChain4j でエージェントを構築する方法 {#ways-to-build-an-agent-with-langchain4j}

### ツール付き AI Service {#an-ai-service-with-tools}

[ツール](/tutorials/tools)付きの [AI Service](/tutorials/ai-services) は、すでに単純なエージェントです。
Java インターフェースとして記述し、Java メソッドをツールとして渡します：

```java
interface SupportAgent {

    @SystemMessage("You are a support agent of an online shop. Use the tools to look up and cancel orders.")
    String chat(String userMessage);
}

class OrderTools {

    @Tool("Returns the delivery status of an order")
    String getOrderStatus(String orderId) {
        return "Order " + orderId + ": shipped, arrives tomorrow";
    }

    @Tool("Cancels an order that has not been shipped yet")
    String cancelOrder(String orderId) {
        return "Order " + orderId + " cannot be cancelled: it has already been shipped";
    }
}

SupportAgent agent = AiServices.builder(SupportAgent.class)
        .chatModel(model)
        .tools(new OrderTools())
        .chatMemory(MessageWindowChatMemory.withMaxMessages(20))
        .build();

String answer = agent.chat("Please cancel order 12345 if it has not been shipped yet.");
```

LangChain4j がループを実行します。メッセージをモデルに送り、モデルが求めたツールを実行し、
結果をモデルに戻し、最終回答が出るまで繰り返します。
ツールは [MCP](/tutorials/mcp)（Model Context Protocol）サーバーから来ることもあります。
多くの場合これで十分です。ここから始めてください。

### ワークフロー {#workflows}

タスクに複数のステップがあり、それぞれに独自の指示がある場合、`langchain4j-agentic` モジュールで
各ステップをエージェントとして定義し、[ワークフロー](/tutorials/agents#workflow-patterns)にまとめられます：

- **シーケンス**：エージェントを順に実行します。
- **ループ**：条件が成り立つまでエージェントを繰り返します（例：レビュアーが満足するまで）。
- **並列**：独立したエージェントを同時に実行するか、リストの各項目に対して 1 つのエージェントを実行します。
- **条件付き**：条件が成り立つときだけエージェントを実行します（例：リクエストを適切な専門家に振り分ける）。

ワークフローは入れ子にできます。ワークフローのステップを別のワークフローにできます。
下記のようにビルダーで定義するか、アノテーション（[宣言的 API](/tutorials/agents#declarative-api)）で定義できます。

### スーパーバイザーエージェント {#a-supervisor-agent}

[スーパーバイザーエージェント](/tutorials/agents#pure-agentic-ai)は、リクエストと一連のエージェントを受け取ります。
次にどのエージェントを呼ぶかをモデルに尋ね、呼び出し、リクエストが終わるまで繰り返します。
手順を事前に決められないときに使います。

### その他のエージェント型パターン {#more-agentic-patterns}

`langchain4j-agentic-patterns` モジュールは、エージェントを協調させる追加の方法を提供します：
ゴール指向計画（GOAP）、ピアツーピア、黒板、投票、討論、信念-欲求-意図（BDI）、
ディシジョンルーター、信頼度カスケード、ディシジョンスケジューラ。
[カスタムエージェント型パターン](/tutorials/agents#custom-agentic-patterns)を参照してください。
組み込みワークフローを含むすべてのパターンは同じ `Planner` インターフェースに対して書かれており、
実装して独自パターンを作れます。

### リモートエージェントとツール：A2A と MCP {#remote-agents-and-tools-a2a-and-mcp}

- `langchain4j-agentic-a2a` モジュールは、[A2A（Agent2Agent）プロトコル](/tutorials/agents#a2a-integration)
  経由で他サービス上のエージェントを呼び、ローカルエージェントのように使います。
- `langchain4j-agentic-mcp` モジュールは、MCP サーバーの単一ツールを
  [ワークフローのエージェント](/tutorials/agents#mcp-based-tool-agents)にします。

## 小さな例 {#a-small-example}

ここには 2 つのエージェントがあります。1 つは短い物語を書き、もう 1 つは読者向けに書き直します。
エージェントは AI Service と同様のインターフェースで、`@Agent` アノテーションが説明と
`outputKey`（次のエージェント向けに結果を格納する変数名）を与えます。

```java
public interface CreativeWriter {

    @UserMessage("Write a story of at most 3 sentences about {{topic}}. Return only the story.")
    @Agent(description = "Writes a short story about a topic", outputKey = "story")
    String writeStory(@V("topic") String topic);
}

public interface AudienceEditor {

    @UserMessage("Rewrite this story for {{audience}}. Return only the story. The story: {{story}}")
    @Agent(description = "Rewrites a story for an audience", outputKey = "story")
    String editStory(@V("story") String story, @V("audience") String audience);
}

public interface StoryCreator {

    @Agent
    String createStory(@V("topic") String topic, @V("audience") String audience);
}
```

シーケンスワークフローはそれらを順に実行します。
`audience` 引数と最初のエージェントが書いた `story` は、実行の共有状態である
`AgenticScope` を通じて 2 番目のエージェントに届きます：

```java
CreativeWriter writer = AgenticServices.agentBuilder(CreativeWriter.class)
        .chatModel(model)
        .build();

AudienceEditor editor = AgenticServices.agentBuilder(AudienceEditor.class)
        .chatModel(model)
        .build();

StoryCreator storyCreator = AgenticServices.sequenceBuilder(StoryCreator.class)
        .subAgents(writer, editor)
        .outputKey("story")
        .build();

String story = storyCreator.createStory("a dragon who is afraid of fire", "children");
```

モデルにどのエージェントを呼ぶか決めさせるには、同じエージェントをスーパーバイザーに渡します：

```java
SupervisorAgent supervisor = AgenticServices.supervisorBuilder()
        .chatModel(model)
        .subAgents(writer, editor)
        .build();

String result = supervisor.invoke("Write a story about a dragon who is afraid of fire, for children");
```

## 本番でエージェントを動かす {#running-agents-in-production}

LangChain4j のエージェント向けツール群は本番向けに作られています。本番のエージェントは長く動き、
人を待ち、途中で失敗し、観測される必要があります。それを扱うのが次の部分です：

- **永続状態。** デフォルトでは実行の状態はメモリにあります。`AgenticScopeStore` インターフェースを実装すれば、
  フレームワークなしで自前のデータベースやファイルシステムに保てます。
  [永続化](/tutorials/agents#agenticscope-registry-and-persistence)を参照してください。
- **チェックポイントと復旧。** ストアを設定すると、ID（`@MemoryId` 引数）を持つ実行の状態が
  各ステップの後に、ワークフロー上の位置とともに保存されます。クラッシュや再起動の後は、
  最初からではなく止まったところから続行します。
  [復旧可能性](/tutorials/agents#agenticscope-and-agentic-systems-recoverability)を参照してください。
- **ヒューマンインザループ。** ステップは人に入力や承認を求められます。
  数秒で来る答えなら実行は待ちます。数時間や数日かかる場合は実行が中断され、
  状態が保存され、スレッドが解放され、後で答えとともに再開します。
  [ヒューマンインザループ](/tutorials/agents#human-in-the-loop)を参照してください。
- **エラー処理と補償。** エラーハンドラは失敗したエージェントを再試行したり、結果を置き換えたりできます。
  実行が途中で失敗した場合、すでに何かを変えたツール呼び出しを逆順で取り消せます。
  [エラー処理](/tutorials/agents#error-handling)と
  [エージェント間補償](/tutorials/agents#cross-agent-compensation)を参照してください。
- **オブザーバビリティ。** エージェントリスナーは、エージェントの呼び出し、結果、エラー、中断をすべて見ます。
  組み込みの `AgentMonitor` は実行の呼び出しを記録し、`HtmlReportGenerator` は HTML レポートにします。
  エージェント内のモデル呼び出しは、モデルリスナーと
  [Micrometer メトリクス](/tutorials/observability)でも観測できます。
  [オブザーバビリティ](/tutorials/agents#observability)を参照してください。
- **ガードレール。** 各エージェントは AI Service と同様に、
  [ガードレール](/tutorials/guardrails)で入出力を検査できます。
- **並行性とストリーミング。** 独立したエージェントは並列または非同期で実行でき、エージェントは
  回答をトークン単位でストリーミングできます。[非同期エージェント](/tutorials/agents#asynchronous-agents)と
  [ストリーミングエージェント](/tutorials/agents#streaming-agents)を参照してください。
- **型付き入出力。** エージェントとワークフローは型付き状態キーを持つ型付き Java インターフェースにできるため、
  キーの打ち間違いや型の誤りはコンパイル時に分かります。
  [強い型の入出力](/tutorials/agents#strongly-typed-inputs-and-outputs)を参照してください。
- **テスト。** エージェントは任意の `ChatModel` を取るため、`langchain4j-test` のモックモデルで
  実モデルを呼ばずにテストできます。[テスト](/tutorials/testing)を参照してください。

## どの依存関係を追加するか {#which-dependency-to-add}

| 必要なもの | Artifact |
|---|---|
| ツール付き AI Service（単一エージェント） | `langchain4j` とモデルプロバイダーの統合 |
| ワークフロー、スーパーバイザーエージェント、ヒューマンインザループ、永続化、独自パターン | `langchain4j-agentic` |
| GOAP、ピアツーピア、黒板、投票、討論、BDI、ディシジョンルーター、信頼度カスケード、ディシジョンスケジューラ | `langchain4j-agentic-patterns` |
| A2A 経由で他サービス上のエージェントを呼ぶ | `langchain4j-agentic-a2a` |
| MCP サーバーのツールをワークフローのエージェントにする | `langchain4j-agentic-mcp` |
| AI Service またはエージェント向けの MCP サーバーのツール | `langchain4j-mcp` |

各 artifact は依存先も引き込みます。`langchain4j-agentic-patterns`、`langchain4j-agentic-a2a`、
`langchain4j-agentic-mcp` は `langchain4j-agentic` を引き、それは `langchain4j` を引きます。
ディシジョンルーター、信頼度カスケード、ディシジョンスケジューラのパターンには
[ディシジョンモデル](/tutorials/decision-models)統合も必要です。

たとえば、ワークフローと追加パターンを OpenAI モデルと使う場合：

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-agentic-patterns</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-open-ai</artifactId>
    <version>1.25.0</version>
</dependency>
```

エージェント関連モジュールは `-beta` バージョンです。API は将来のリリースでまだ変わる可能性があります。
モジュール版を揃えるには、[はじめに](/get-started)にあるように `langchain4j-bom` を使ってください。

## 次のステップ {#next-steps}

- [エージェントとエージェント型 AI](/tutorials/agents)：完全ガイド。
- [何をいつ使うか](/when-to-use-what)：AI Services、エージェント、低レベル API。
- [ツール](/tutorials/tools)と [MCP](/tutorials/mcp)：エージェントに行動手段を与える。
- [例](https://github.com/langchain4j/langchain4j-examples)：完成したアプリケーション。
