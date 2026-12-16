---
title: 意思決定モデル連携の比較
hide_title: false
sidebar_position: 0
---

|プロバイダー |モジュール |質問 (はい/いいえ、選択肢、スケール) |非同期 (`decideAsync`) |入力 |確率と信頼度 | [回答の拒否](/tutorials/decision-models#refusals) | [オブザーバビリティ](/tutorials/observability) | [カスタマイズ可能な HTTP クライアント](/tutorials/customizable-http-client) |ローカル展開 | [Spring Boot](/tutorials/spring-boot-integration) |
|---------------------------------------------------------------------|--------------------------------|-----------------------------------|-----------------------|---------------------------|------------------------------|-------------------------------------------------|-------------------------------------------|-----------------------------------------------------------------|------------------------------------------------------------------------------------|---------------------------------------------------|
| [Google AI Gemini](/integrations/decision-models/google-ai-gemini) | `langchain4j-google-ai-gemini` | ✅/✅/✅ | ✅ |テキスト、構造化、画像、音声、動画、PDF、会話 | ✅ | ✅ | ✅ | ✅ | ❌ | 🆘 |
| [Google Gen AI](/integrations/decision-models/google-genai) | `langchain4j-google-genai` | ✅/✅/✅ | ✅ |テキスト、構造化、画像、音声、動画、PDF、会話 | ✅ | ✅ | ✅ | | ❌ | 🆘 |
| [Ollama](/integrations/decision-models/ollama) | `langchain4j-ollama` | ✅/✅/✅ | ✅ |テキスト、構造化、画像、会話 | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ |
| [OpenAI](/integrations/decision-models/open-ai) | `langchain4j-open-ai` | ✅/✅/✅ | ✅ |テキスト、構造化、画像、会話 | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| [OpenAI Official](/integrations/decision-models/open-ai) | `langchain4j-open-ai-official` | ✅/✅/✅ | ✅ |テキスト、構造化、画像、会話 | ✅ | ✅ | ✅ | | ❌ | ✅ |
| [TypeSafe](/integrations/decision-models/typesafe) | `langchain4j-typesafe` | ✅/✅/✅ | ✅ |テキスト、構造化、画像、会話 | ✅ | ❌ | ✅ | ✅ | ✅（System One API を実装する任意のサーバー。[こちら](/integrations/decision-models/typesafe#other-servers)を参照）| ✅ |

凡例：
- ✅は「サポートされている」を意味します
- 🆘 は「まだサポートされていません。実装にご協力ください」を意味します。
- ❌ は「プロバイダーによってサポートされていない」ことを意味します
- マークなしは「該当なし」を意味します（Google Gen AI と OpenAI Official は公式 SDK の HTTP クライアントを使用し、それぞれ `client(...)` / `openAIClient(...)` で設定できます）

注:
- 「構造化」入力は名前付きフィールド（`inputFields(...)`）です。Google AI Gemini、Google Gen AI、OpenAI はテキストとして、TypeSafe と Ollama は JSON オブジェクトとして送信します。
- 「会話」入力は、ツール呼び出しとその結果を含む `ChatMessage` (`inputMessages(...)`) のリストです。
  JSON トランスクリプトとして送信されます（[会話](/tutorials/decision-models#conversations)を参照）。
- Ollama の画像には、Clef などのビジョンを持つモデルが必要です。
- [すべての質問に対する指示](/tutorials/decision-models#instructions-for-all-questions)（`instructions(...)`）：OpenAI と OpenAI Official は、入力の前に `developer` メッセージとして送信します。Google AI Gemini、Google Gen AI、Ollama、TypeSafe の API には専用の場所がないため、各質問のテキストの前に追加されます。
- Google AI Gemini と Google Gen AI は、入力全体を拒否するか、何も拒否しないかのいずれかです。入力がブロックされると、すべての質問が拒否されます。
- すべての実装でトークン使用量が報告されます。OpenAI はキャッシュされた入力トークンも報告します。