---
sidebar_position: 34.5
---

# 評価 {#evaluation}

評価は、アプリケーションの回答がどの程度優れているかを測定します。つまり、実際の利用から得たものが理想的である多数の現実的な入力に対して、回答が正しく、適切なソースに基づき、役に立つ頻度を測ります。新しいモデルバージョン、新しいプロンプト、検索用の新しいコンテンツなど、回答に影響する可能性のある何かが変わったときに評価を行い、結果を経時的に比較します。

## テストか評価か？ {#testing-or-evaluation}

テストと評価は異なる問いに答えます。[テスト](/tutorials/testing)はコードが正しく動作するかを確認します。評価は回答がどの程度優れているかを測定します。

| | テスト | 評価 |
|---|---|---|
| 問い | コードは正しく動作するか？ | 回答はどの程度優れているか？ |
| 実施時期 | 開発中およびビルドのたび | 回答に影響するものが変わったとき、および実際の利用データに対して |
| モデル | 主にモック、一部の統合テストでは実モデル | アプリケーションの実モデル |
| データ | 自分で作成する少数のケース | 多数の現実的な入力（多くは実際の利用から取得） |
| 結果 | 確認する各動作の合否 | 多数の現実的な入力に対するスコアと合格率を経時的に比較 |
| コスト | ほとんどが高速で低コスト | より低速で、モデル呼び出しごとにコストが発生 |

まずはテストから始めてください。テストはプロジェクトの初日から役立ちます。アプリケーションが本番環境や実ユーザーに近づくにつれて、評価の重要性が増します。

## 繰り返し実行 {#repeated-runs}

同じ入力でも、ある実行では良い回答が得られ、次の実行では悪い回答になることがあります。そのため、各入力を複数回評価し、良い回答が得られる頻度を確認します。

- **必要な合格率には余裕を持たせます。** 何も変わっていなくても、合格数は実行ごとに変動します。平均して 10 回中 9 回正しく回答するアプリケーションでも、約 4 回に 1 回は 10 回中の良い回答が 9 回未満になり、約 14 回に 1 回は 8 回未満になります。通常観測される回数より少ない合格数を要件にするか、実行回数を増やしてください。
- **小さな差は通常、偶然によるものです。** 実行回数が少ない場合、2 つの合格率の小さな差から分かることはほとんどありません。新しいモデルバージョン、プロンプト、検索設定が良くなったか悪くなったかを判断する前に、実行回数を増やしてください。
- **各実行を独立させます。** [チャットメモリ](/tutorials/chat-memory)を使用する AIサービスは、たとえば新しいメモリ ID を使い、実行ごとに新しい会話を開始する必要があります。
- **まず評判モデルを確認します。** モデルで回答を評価する場合は、悪い回答も含め、自分でラベル付けしたいくつかの回答に対して実行し、自分の判断と一致するか確認してください。

## ツール {#tools}

Quarkus アプリケーションでは、Quarkus LangChain4j 独自の評価サポートを利用できます。各入力を複数回実行し、信頼区間付きの合格率を報告します。[AI 搭載アプリケーションのテスト](https://docs.quarkiverse.io/quarkus-langchain4j/dev/testing.html)を参照してください。

`langchain4j-test` モジュールの[評判モデル](/tutorials/testing#judging-answers-with-a-model)は、自然言語で記述された基準に照らして回答を確認します。
[`Judge.evaluate(...)`](https://docs.langchain4j.dev/apidocs/dev/langchain4j/test/judge/Judge.html)は失敗させる代わりに判定を値（`JudgeResponse.verdicts()`）として返すため、回答のスコアリングにも使用できます。この方法で回答を評価すると、回答ごとに評判モデルへのリクエストが少なくとも 1 回追加され、評判モデルの回答を解釈できない場合は `evaluate(...)` が `JudgeException` をスローします。

## 推奨読書 {#recommended-reading}

- [AI プロダクトには評価が必要](https://hamel.dev/blog/posts/evals/)
- [ビジネス成果を生み出す LLM-as-a-Judge の作成](https://hamel.dev/blog/posts/llm-judge/)
- [RAG パイプライン評価の実践ガイド（パート 1：検索）](https://medium.com/relari/a-practical-guide-to-rag-pipeline-evaluation-part-1-27a472b09893)
- [RAG パイプライン評価の実践ガイド（パート 2：生成）](https://medium.com/relari/a-practical-guide-to-rag-evaluation-part-2-generation-c79b1bde0f5d)
- [LLM 評価にゴールデンデータセットはどれほど重要か？](https://medium.com/relari/how-important-is-a-golden-dataset-for-llm-pipeline-evaluation-4ef6deb14dc5)
- [ケーススタディ：RAG パイプラインの参照なし評価と参照ベース評価](https://medium.com/relari/case-study-reference-free-vs-reference-based-evaluation-of-rag-pipeline-9a49ef49866c)
- [複雑な GenAI アプリを評価する方法：粒度の高いアプローチ](https://medium.com/relari/how-to-evaluate-complex-genai-apps-a-granular-approach-0ab929d5b3e2)
- [LLM アプリケーションをテストするための合成データ生成](https://medium.com/relari/generate-synthetic-data-to-test-llm-applications-4bffeb51b80e)
