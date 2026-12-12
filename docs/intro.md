---
sidebar_position: 1
title: はじめに
description: LangChain4jは、大規模言語モデル（LLM）を利用したアプリケーションやエージェントを構築するためのオープンソースJavaライブラリです。その機能と構成を紹介します。
---

# はじめに {#introduction}

LangChain4jは、大規模言語モデル（LLM）を利用したアプリケーションやエージェントを構築するための
オープンソースJavaライブラリです。モデルへの単発の質問から、ツール、独自のドキュメント、
ほかのエージェントを利用するエージェントまで、JavaアプリケーションへのAI機能の追加を支援します。

LangChain4jが提供するものは次のとおりです。

1. **多くのプロバイダーに対応する1つのAPI。**
   LLMプロバイダー（OpenAI、Anthropic、Google Geminiなど）や埋め込み（ベクトル）ストア
   （pgvectorを使用するPostgreSQLやMilvusなど）には、それぞれ独自のAPIがあります。
   LangChain4jはこれらすべてに1つのAPIを提供するため、コードを書き直さずにプロバイダーを試したり切り替えたりできます。
   [20以上のLLMプロバイダー](/integrations/language-models/)と
   [40以上の埋め込みストア](/integrations/embedding-stores/)に対応しています。
2. **一般的なパターンのための構成要素。**
   プロンプトテンプレート、チャットメモリ、ツール、構造化出力、検索拡張生成（RAG）、
   ガードレール、エージェントは、それぞれJavaインターフェースとすぐに使える実装として提供されます。
   数行のコードから始めて、必要に応じて各部分をカスタマイズできます。
3. **Javaのために作られたライブラリ。**
   インターフェース、アノテーション、POJOとレコード、依存性注入、流れるようなビルダーを使用できます。
   LangChain4jはプレーンJavaで動作し、[Quarkus](/tutorials/quarkus-integration)、
   [Spring Boot](/tutorials/spring-boot-integration)、[Helidon](/tutorials/helidon-integration)、
   [Micronaut](/tutorials/micronaut-integration)、[Jakarta EE](/integrations/frameworks/cdi)と統合できます。
4. **豊富なサンプル。**
   [サンプルリポジトリ](https://github.com/langchain4j/langchain4j-examples)では、プレーンJavaや上記のフレームワークを使って
   さまざまな種類のアプリケーションを構築する方法を紹介しています。Quarkusについては、
   [Quarkus LangChain4jのサンプル](https://github.com/quarkiverse/quarkus-langchain4j/tree/main/samples)もご覧ください。

最初のコードを書くには、[はじめる](/get-started)へ進んでください。

:::note LangChain（Python）の移植版ではありません
名前は似ていますが、**LangChain4jは[LangChain](https://github.com/langchain-ai/langchain)（Python）のJava移植版ではありません。Javaへ移植されたのではなく、Javaのために構築されています**。
型安全性、POJO、アノテーション、インターフェース、依存性注入、流れるようなAPIといった
Javaの慣習を中心に、ゼロから設計されています。
API、内部実装、リリースサイクルは、PythonのLangChainプロジェクトから独立しています。
:::

## 2つの抽象化レベル {#two-levels-of-abstraction}

LangChain4jは2つの抽象化レベルを提供します。
- **低レベル。** [ChatModel](/tutorials/chat-and-language-models)、`UserMessage`、`AiMessage`、
  `EmbeddingStore`、`Embedding`などの構成要素を直接操作します。
  組み合わせ方を完全に制御できますが、より多くのグルーコードを書く必要があります。
- **高レベル。** [AIサービス](/tutorials/ai-services)や[エージェント](/tutorials/agents)などのAPIを使用します。
  必要なものをJavaインターフェースなどで宣言すると、LangChain4jが背後の処理を行います。
  動作の各部分は引き続き調整できます。

![LangChain4jの2つのレベル：基本機能とRAGの低レベル構成要素の上にあるAIサービスとエージェント](/img/langchain4j-components.svg)

どのレベルを使うべきか迷っていますか？[何をいつ使うか](/when-to-use-what)を参照してください。

## 機能 {#features}

モデルとストア：
- [20以上のLLMプロバイダー](/integrations/language-models)との統合
- [40以上の埋め込み（ベクトル）ストア](/integrations/embedding-stores)との統合
- JVM内で動作するモデルを含む[25以上の埋め込みモデル](/category/embedding-models)との統合
- [15以上のチャットメモリストア](/category/chat-memory-stores)との統合
- [10以上の画像生成モデル](/category/image-models)との統合
- [5以上のスコアリング（リランキング）モデル](/category/scoring-reranking-models)との統合
- モデレーションモデル（OpenAI、Mistral AI、watsonxなど）との統合
- マルチモーダル入力：モデルと統合に応じて、テキスト、画像、音声、動画、PDFに対応
  （[比較表](/integrations/language-models/)を参照）

アプリケーションの構築：
- [AIサービス](/tutorials/ai-services)：Javaインターフェースを宣言するとLangChain4jが実装する高レベルAPI
- [ツール（関数呼び出し）](/tutorials/tools)
- [Model Context Protocol（MCP）](/tutorials/mcp)：MCPサーバーのツールを使用、または[独自のサーバーを構築](/tutorials/mcp-stdio-server)
- [構造化出力](/tutorials/structured-outputs)：Javaオブジェクトとして回答を取得
- [チャットメモリ](/tutorials/chat-memory)：メッセージウィンドウとトークンウィンドウをメモリ内または永続化して使用
- プロンプトテンプレート
- [レスポンスのストリーミング](/tutorials/response-streaming)と[ノンブロッキング・リアクティブ呼び出し](/tutorials/non-blocking)
- 入出力の[ガードレール](/tutorials/guardrails)と、ツールの呼び出し・結果に対する[ツールガードレール](/tutorials/tool-guardrails)
- [ツール承認](/tutorials/tool-approval)：危険なツール呼び出しを実行前に人またはモデルが承認
- [スキル](/tutorials/skills)：必要なときにモデルが読み込む再利用可能な指示
- テキストの[分類](/tutorials/classification)
- [モデルルーティング](/tutorials/model-routing)：各リクエストを最適なモデルへ送信
- [意思決定サービス](/tutorials/decision-services)と[意思決定モデル](/tutorials/decision-models)：はい／いいえ、複数候補からの選択など、型付けされた質問
- モデルが生成したコードの[コード実行](/category/code-execution-engines)
- トークン化とトークン数の推定
- コルーチンをサポートする[Kotlin拡張](/tutorials/kotlin)

エージェント：
- [Java における AI エージェント](/tutorials/ai-agents-in-java)：エージェントの構築方法の概要と、本番運用に役立つ要素
- [エージェントとエージェンティックAI](/tutorials/agents)：ワークフロー（シーケンス、ループ、並列、条件分岐）、
  スーパーバイザーエージェント、さらに多くのエージェンティックパターン、ヒューマンインザループのステップ、
  エージェント間（A2A）通信、一時停止・永続化・再開が可能な実行

[RAG（検索拡張生成）](/tutorials/rag)：
- 取り込み：
  - 多くのソース（ファイルシステム、URL、GitHub、Azure Blob Storage、Amazon S3など）から、多様な形式のドキュメント（TXT、PDF、DOC、PPT、XLSなど）を読み込み
  - 複数の分割アルゴリズムを使用してドキュメントを小さなセグメントに分割
  - ドキュメントとセグメントの後処理
  - 埋め込みモデルを使用してセグメントを埋め込み
  - 埋め込み（ベクトル）ストアに埋め込みを保存
- 検索（シンプルおよび高度）：
  - クエリの変換（拡張、圧縮）
  - クエリのルーティング
  - ベクトルストアや任意のカスタムソースからの検索
  - リランキング
  - 逆順位融合
  - RAGフローの各ステップのカスタマイズ

本番環境での実行：
- [可観測性](/tutorials/observability)：モデル呼び出し、ツール、RAG、AIサービスのイベント用リスナーとMicrometerメトリクス
- リクエストとレスポンスの[ロギング](/tutorials/logging)
- モックモデルとモデルベースのチェックを使用する[テスト](/tutorials/testing)、
  および回答品質の[評価](/tutorials/evaluation)
- [カスタムHTTPクライアント](/tutorials/customizable-http-client)

## ライブラリ構成 {#library-structure}

LangChain4jはモジュール式に設計されています。
- `langchain4j-core`モジュールは、`ChatModel`や`EmbeddingStore`などのコア抽象化とそのAPIを定義します。
- メインの`langchain4j`モジュールには、[AIサービス](/tutorials/ai-services)などの高レベル機能に加えて、
  ドキュメントローダーや[チャットメモリ](/tutorials/chat-memory)の実装といった便利なツールが含まれます。
- 多数の`langchain4j-{integration}`モジュールは、それぞれ1つのLLMプロバイダー、埋め込みストア、
  またはその他のサービスを統合します。統合モジュールは単独でも使用できます。
  高レベル機能を使う場合は、メインの`langchain4j`モジュールも追加してください。
- `langchain4j-bom`（部品表）は、Spring Bootスターターを含むこれらのモジュールのバージョンを揃えます。
  コミュニティ統合には専用の`langchain4j-community-bom`があります。[はじめる](/get-started)をご覧ください。

## リポジトリ {#repositories}

- [メインリポジトリ](https://github.com/langchain4j/langchain4j)
- [コミュニティ統合](https://github.com/langchain4j/langchain4j-community)
- [Quarkus拡張](https://github.com/quarkiverse/quarkus-langchain4j)
- [Spring Boot統合](https://github.com/langchain4j/langchain4j-spring)
- [Micronaut統合](https://github.com/micronaut-projects/micronaut-langchain4j)
- [Jakarta EE（CDI）統合](https://github.com/langchain4j/langchain4j-cdi)
- [サンプル](https://github.com/langchain4j/langchain4j-examples)
- [Awesome LangChain4j](https://github.com/langchain4j/awesome-langchain4j)：コミュニティのプロジェクト、記事、サンプル

## ユースケース {#use-cases}

構築できるものの例をいくつか紹介します。

- **データを理解し、アクションを実行できるアシスタント。** たとえば、ドキュメントに基づいて質問に回答し、
  独自のサービスを介して注文の確認、変更、キャンセルを行うカスタマーサポートアシスタント。
- **複数ステップのタスクを処理するエージェント。** ツールやほかのエージェントを使ってタスクを計画・実行し、
  必要に応じて人に承認を求めるエージェント。
- **構造化データの抽出。** 非構造化テキスト、ドキュメント、画像
  （請求書、履歴書、サポートチケット、カスタマーレビュー）をJavaオブジェクトに変換。
- **分類とルーティング。** サポートチケットの分類、コンテンツのモデレーション、
  リクエストを処理するワークフローの決定。
- **テキストの生成と変換。** 顧客ごとにカスタマイズしたメールの作成、要約、校正、書き換え、翻訳。

## コミュニティ統合 {#community-integrations}

一部の統合は[コミュニティリポジトリ](https://github.com/langchain4j/langchain4j-community)で保守されています。
メインリポジトリの統合と同じAPIで動作します。
アーティファクト名とパッケージ名には`community`が含まれます
（例：`langchain4j-community-xinference`）。
コミュニティリポジトリに分けることで、より多くの統合をメインリポジトリとは別に保守しやすくなっています。
