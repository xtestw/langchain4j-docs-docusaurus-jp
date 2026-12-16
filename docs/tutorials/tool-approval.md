---
sidebar_position: 12.6
toc_max_heading_level: 4
---

# ツール承認 {#tool-approval}

:::note
ツール承認は実験的な機能です。API と動作は将来のバージョンで変更される可能性があります。
:::

:::caution
Quarkus アプリケーションでは、このページで説明するビルダーメソッドとアノテーションはまだ適用されません。Quarkus LangChain4j 拡張が存在する場合、独自のツールループで AI Services を構築し、そのループは承認のために一時停止しません。`@Tool(requiresApproval = true)` でマークされたツールの呼び出しは**承認なしで**実行されます。当面は `@Tool(requiresApproval = true)` や `ToolCallPolicy` に依存しないでください。
:::

[ツール](/tutorials/tools)を使うと、LLM がどのツールをどの引数で呼び出すかを決めます。無害な呼び出し（天気の照会）もあれば、そうでない呼び出し（送金、ファイル削除、メール送信）もあります。ツール承認により、アプリケーションは呼び出しの実行前に、実行を許可するか、禁止するか、またはユーザーなどによる承認を先に必要とするかを決定できます：

- 呼び出しに承認が必要なツールを**マーク**する：`@Tool(requiresApproval = true)`。
- または、ツール名、引数、ツールの呼び出し回数、あるいは[モデル](#letting-a-model-decide)などに基づいて各呼び出しを判断する[**ツール呼び出しポリシー**](#tool-call-policies)を設定する。

呼び出しは次の 2 か所で承認できます：

- 自動的に、[**ツール呼び出し承認者**](#tool-call-approvers)による：コードまたはモデルが、人を介さず呼び出し内で承認・拒否するか、アプリケーションへエスカレートする自動承認者；
- **アプリケーション**による承認、たとえばユーザーへの確認。

アプリケーションによる承認だけが呼び出しを一時停止します。呼び出しがアプリケーションによる承認を必要とする場合、[AI Service](/tutorials/ai-services) はその LLM レスポンスのどの呼び出しも実行しません。**一時停止**し、呼び出しは終了して承認対象の呼び出しを含む `ToolApprovalRequest` を返します。アプリケーションはそれらをユーザーに見せ（または自ら判断し）、回答とともに呼び出しを**再開**します。承認された呼び出しは実行され、拒否されたものは実行されず、会話は止まっていなかったかのように続きます。

ツール承認は、AI Service が実行するツール呼び出しを対象とします：`@Tool` メソッド、ツールプロバイダーのツール（MCP ツールも含む）、プログラムによるツールです。モデルプロバイダーが自前のサーバーで実行するツール（たとえばプロバイダー API に組み込まれたウェブ検索）は、AI Service がレスポンスを受け取る前に実行されるため、一時停止や承認はできません。

これは[エージェント型システム](/tutorials/agents#agenticscope-and-agentic-systems-recoverability)の一時停止とは異なります。そちらはヒューマン・イン・ザ・ループのステップが `SuspendedResponse` を返し、ワークフローのステップで任意の入力を待ちます。ツール承認は 1 回の AI Service 呼び出しを一時停止し、ある LLM レスポンスのツール呼び出しを承認または拒否できるようにします。

このページの型はパッケージ `dev.langchain4j.service.tool.policy` にあり、モデルベースのポリシーと承認者はそのサブパッケージ `dev.langchain4j.service.tool.policy.chat` および `dev.langchain4j.service.tool.policy.decision` にあります。

## はじめに {#getting-started}

承認が必要なツールをマークします：

```java
class BankTools {

    @Tool("Returns the balance of the account")
    String getBalance() {
        return "1,250 EUR";
    }

    @Tool(description = "Transfers money to another account", requiresApproval = true)
    String transferMoney(@P(name = "recipient", value = "the recipient") String recipient,
                         @P(name = "amount", value = "the amount in EUR") int amount) {
        // ...
        return "Transferred " + amount + " EUR to " + recipient;
    }
}
```

AI Service を 2 つのメソッドで宣言します：通常のメソッドと、`ToolApprovalResponse` を受け取る**再開メソッド**です。どちらも一時停止を運べる `Result` を返します：

```java
interface Assistant {

    Result<String> chat(String userMessage);

    Result<String> resume(ToolApprovalResponse response);
}
```

呼び出しが再開されるまで一時停止した LLM レスポンスを保持する[チャットメモリ](/tutorials/chat-memory)で構築します：

```java
Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .chatMemory(MessageWindowChatMemory.withMaxMessages(20))
        .tools(new BankTools())
        .build();
```

その後、毎回の結果で一時停止を確認します：

```java
Result<String> result = assistant.chat("Send 50 EUR to Bob");

while (result.toolApprovalRequest() != null) {
    ToolApprovalRequest request = result.toolApprovalRequest();

    ToolApprovalResponse response = request.decide(call -> {
        boolean approved = askTheUser("Run " + call.toolName() + " with " + call.toolArguments() + "?");
        return approved
                ? ToolApprovalDecision.approve()
                : ToolApprovalDecision.reject("The user did not approve this transfer.");
    });

    result = assistant.resume(response);
}

System.out.println(result.content());
```

`askTheUser(...)` はあなた自身のユーザーインターフェースを表します。拒否された呼び出しは実行されません。LLM はあなたが渡したテキストをその呼び出しの結果として受け取り、ユーザーに伝えたり、別の方法を試したり、質問したりできます。再開された呼び出しは、LLM が再び承認必須のツールを呼ぶと再度一時停止し得るため、ループが必要です。

実モデルなしで試すには[テスト](#testing)を参照してください。`MockChatModel` を使った実行可能な例があります。

<details>
<summary>完全な例：コンソールアプリケーション</summary>

このコンソールアプリケーションは、承認待ちの各呼び出しについてユーザーに尋ねます：

- `toolArgumentsAsMap()` で読み取った呼び出しの引数を一つずつ表示し、ポリシーが理由を付けていればそれも表示します。
- `y` または `n` を受け付け、それ以外の回答では再度尋ねます。入力が終了すると（たとえば Ctrl+D）、呼び出しは拒否されます。
- LLM が JSON オブジェクトではない引数を書いた場合、`toolArgumentsAsMap()` は `ToolArgumentsException` をスローします。そのような呼び出しは誰も判断できないため、ユーザーに尋ねずに拒否されます。

API キーなしで動かすため、`langchain4j-test` モジュールの `MockChatModel`（[テスト](#testing)を参照）が LLM を演じます：`transferMoney` を 2 回呼び、2 回目は引数が途中で切れています。ご自身のチャットモデルに置き換えてください。

```java
import dev.langchain4j.agent.tool.P;
import dev.langchain4j.agent.tool.Tool;
import dev.langchain4j.data.message.AiMessage;
import dev.langchain4j.exception.ToolArgumentsException;
import dev.langchain4j.memory.chat.MessageWindowChatMemory;
import dev.langchain4j.model.chat.ChatModel;
import dev.langchain4j.service.AiServices;
import dev.langchain4j.service.Result;
import dev.langchain4j.service.tool.policy.PendingToolCall;
import dev.langchain4j.service.tool.policy.ToolApprovalDecision;
import dev.langchain4j.service.tool.policy.ToolApprovalRequest;
import dev.langchain4j.service.tool.policy.ToolApprovalResponse;
import dev.langchain4j.test.mock.MockChatModel;
import java.util.Map;
import java.util.Scanner;

public class ConsoleApprovalExample {

    interface Assistant {

        Result<String> chat(String userMessage);

        Result<String> resume(ToolApprovalResponse response);
    }

    static class BankTools {

        @Tool("Returns the balance of the account")
        String getBalance() {
            return "1,250 EUR";
        }

        @Tool(description = "Transfers money to another account", requiresApproval = true)
        String transferMoney(@P(name = "recipient", value = "the recipient") String recipient,
                             @P(name = "amount", value = "the amount in EUR") int amount) {
            return "Transferred " + amount + " EUR to " + recipient;
        }
    }

    // Asks the user about one call: y or n. Any other answer is asked again; the end of the input counts as a no.
    static ToolApprovalDecision askTheUser(PendingToolCall call, Scanner input) {
        Map<String, Object> arguments;
        try {
            arguments = call.toolArgumentsAsMap();
        } catch (ToolArgumentsException e) {
            // the LLM wrote arguments that are not a JSON object: nobody can judge them, so the call does not run
            return ToolApprovalDecision.reject("The arguments of the call could not be read. Call the tool again.");
        }
        System.out.println("The assistant wants to call " + call.toolName() + ":");
        arguments.forEach((name, value) -> System.out.println("  " + name + ": " + value));
        if (call.approvalRequiredReason() != null) {
            System.out.println("  Why you are asked: " + call.approvalRequiredReason());
        }
        while (true) {
            System.out.print("Run it? [y/n] ");
            if (!input.hasNextLine()) {
                System.out.println();
                return ToolApprovalDecision.reject("The user did not answer.");
            }
            String answer = input.nextLine().strip().toLowerCase();
            if (answer.equals("y") || answer.equals("yes")) {
                return ToolApprovalDecision.approve();
            }
            if (answer.equals("n") || answer.equals("no")) {
                return ToolApprovalDecision.reject("The user did not approve this call.");
            }
            System.out.println("Please answer y or n.");
        }
    }

    public static void main(String[] args) {
        // plays the LLM, so that the example runs without an API key: use your own chat model instead
        ChatModel chatModel = MockChatModel.thatResponds(AiMessage.from(
                        MockChatModel.toolCall("transferMoney", Map.of("recipient", "Bob", "amount", 50)),
                        MockChatModel.toolCall("transferMoney", "{\"recipient\": \"Eve\", \"amount\": ")))
                .thenResponds("I sent 50 EUR to Bob. The second transfer did not run.");

        Assistant assistant = AiServices.builder(Assistant.class)
                .chatModel(chatModel)
                .chatMemory(MessageWindowChatMemory.withMaxMessages(20))
                .tools(new BankTools())
                .build();

        Scanner input = new Scanner(System.in);
        Result<String> result = assistant.chat("Send 50 EUR to Bob and 70 EUR to Eve");
        while (result.toolApprovalRequest() != null) {
            ToolApprovalRequest request = result.toolApprovalRequest();
            result = assistant.resume(request.decide(call -> askTheUser(call, input)));
        }
        System.out.println(result.content());
    }
}
```

回答が `y` の場合、最初の送金は実行され、2 回目は質問なしで拒否されます。

</details>

## 一時停止の仕組み {#how-a-suspension-works}

![AI Service におけるツール承認。LLM レスポンスのツール呼び出しは、ツール入力ガードレール（通過またはブロック）、ツール呼び出しポリシー（許可、拒否、承認必須、またはアプリケーションによる承認必須——自動ツール呼び出し承認者をスキップ）、および自動ツール呼び出し承認者（承認、拒否、またはエスカレート——人を介さず、一時停止もしない）を通過します。ブロック、拒否、および承認者が拒否した呼び出しは実行されません。LLM は理由をツール結果として受け取ります。許可および承認された呼び出しは実行できますが、LLM レスポンスのいずれかの呼び出しが人の回答を待っている場合は実行されません。呼び出しが人を待っている場合、呼び出しは一時停止し、どの呼び出しもまだ実行されません。アプリケーションが人に確認し、人が承認または拒否します。その後呼び出しが実行され、次の LLM へのリクエストには、実行された各呼び出しの出力と、実行されなかった各呼び出しの理由が含まれます。LLM は回答するか、さらにツールを呼び出します。](/img/tool-approval.svg)

LLM がツール呼び出しで応答すると、AI Service は**そのレスポンスのすべての呼び出しについて一度に**、いずれかが実行される前に判断します：

1. [ツール入力ガードレール](/tutorials/tool-guardrails)が各呼び出しに対して実行されます。それらがブロックした呼び出しは確認の対象になりません。
2. ツール呼び出しポリシーが残りの各呼び出しについて判断します（[下記](#tool-call-policies)を参照）。`requiresApproval = true` でマークされたツールの呼び出しは、ポリシーが拒否しない限り承認が必要です。ポリシーは呼び出しを[アプリケーションのみ](#only-the-application-decides)に委ねることもでき、その場合は自動ツール呼び出し承認者をスキップします。[ツール検索](/tutorials/tools#tool-search)自身の検索ツールの呼び出しは判断されません。見つかったツールは判断されます。
3. 自動[ツール呼び出し承認者](#tool-call-approvers)を設定している場合、承認が必要な呼び出しを、人を介さず一時停止もせずに承認または拒否するか、人へエスカレートします。ポリシーがアプリケーションのみに委ねた呼び出しについては判断しません。
4. 人を待つ呼び出しがなければ、呼び出しは通常どおり実行されます。そうでなければ、呼び出しは一時停止します：**レスポンスのどの呼び出しも実行されません**。承認が不要な呼び出しも含めません。ユーザーが計画全体を見て判断できるようにするためです。

各ステップが見るものと判断するもの：

| ステップ | 見るもの | 判断対象 | 回答 |
|---|---|---|---|
| ツール入力ガードレール | 一度に 1 つの呼び出しとその引数 | その呼び出し | 通過させる（引数を変更する場合も含む）、またはブロックする |
| ツール呼び出しポリシー | LLM レスポンスのすべての呼び出し（ガードレールがブロックしたものと、ツール検索自身の検索ツールの呼び出しを除く） | 見るすべての呼び出し | 許可、拒否、または承認必須（アプリケーションのみによる承認も含む——自動ツール呼び出し承認者をスキップ） |
| ツール呼び出し承認者（自動） | LLM レスポンスのすべての呼び出しと、これまでに下された判断（ガードレールがブロックしたものも含む） | 承認が必要な呼び出しのみ | 承認、拒否、または人へエスカレート |
| アプリケーション（たとえば人） | LLM レスポンスのすべての呼び出しと、これまでに下された判断 | まだ待機中の呼び出しのみ | 承認または拒否 |

[ポリシーか承認者か？](#policies-or-approvers)の節では、どちらをいつ使うかを例とともに説明します。

一時停止時、結果には次が含まれます：

- `toolApprovalRequest()`：リクエスト。`toolCalls()` は LLM レスポンスのすべての呼び出しを、LLM の順序どおりに `ToolCallWithStatus` として列挙します。各呼び出しは次の 2 種類のいずれかです：
  - `PendingToolCall`：呼び出しは回答を待っています。その `status()` は `APPROVAL_REQUIRED` で、ユーザーに示すための省略可能な `approvalRequiredReason()` を持ちます。`pendingToolCalls()` はこれらの呼び出しのみを列挙します。
  - `DecidedToolCall`：呼び出しはすでに判断済みです。その `status()` は `ALLOWED`（ポリシーによる）または `APPROVED`（自動ツール呼び出し承認者による；どちらも再開時に実行され、まだ実行されていません）、`DENIED`（ポリシーによる）、`REJECTED`（承認者による）、または `BLOCKED_BY_GUARDRAIL` です（後者の 3 つは実行されません。`toolResultText()` が理由を示します）。`decidedToolCalls()` はこれらの呼び出しのみを列挙します。

  各呼び出しはまた `toolName()`、`toolArguments()`（引数を JSON 文字列として——呼び出しが実行に使うもの。呼び出しに引数がない場合は `null`）、および `toolArgumentsAsMap()`（同じ引数を読み取り専用マップに解析したもの。LLM が JSON オブジェクトではない引数を書いた場合は `ToolArgumentsException` をスローします）を持ちます。

  計画全体を示すには、各呼び出しの種類を確認します：

  ```java
  for (ToolCallWithStatus call : request.toolCalls()) {
      if (call instanceof PendingToolCall pending) {
          System.out.println("Waits for you: " + pending.toolName() + " " + pending.toolArguments()
                  + " (" + pending.approvalRequiredReason() + ")");
      } else if (call instanceof DecidedToolCall decided) {
          System.out.println(decided.status() + ": " + decided.toolName() + " " + decided.toolArguments());
      }
  }
  ```
- `content()` と `finalResponse()`：まだ回答がないため `null`。`intermediateResponses()` は呼び出しを保持する LLM レスポンスで終わり、`finishReason()` は `TOOL_EXECUTION` です。
- `toolExecutions()`：この実行の以前のラウンドで実行された呼び出し。一時停止した LLM レスポンスの呼び出しは、許可されたものも含めて含まれません。それらは再開時に実行されます。

回答するには、リクエストから `decide(...)`（`pendingToolCalls()` の各呼び出しに対して、その順序で関数を 1 回呼び出します）、`approveAll()`、または `rejectAll(toolResultText)` で `ToolApprovalResponse` を作成し、再開メソッドに渡します。再開時、承認および許可された呼び出しは、入力ガードレールが残した引数で実行されます（ガードレールは再実行されません）。ツール呼び出しループが続き、LLM は結果を受け取り、回答するか、さらにツールを呼び出すか、再び一時停止することがあります。

### 一時停止状態はチャットメモリに保持される {#the-suspended-state-is-kept-in-the-chat-memory}

AI Service は一時停止した LLM レスポンスをチャットメモリに格納し、その `AiMessage` の属性として `ToolApprovalRequest` を付けます。これがチャットメモリが必要な理由であり、回答がずっと後になってもよい理由です。[永続チャットメモリストア](/tutorials/chat-memory#persistence)があれば、ユーザーはアプリケーションの再起動後でも、別の AI Service インスタンスから呼び出しを承認できます。それまでリクエスト自体も必要なら（たとえば Web ページに表示するため）、文字列として保存します：

```java
String json = request.toJson();

// later, maybe in another process
ToolApprovalRequest restored = ToolApprovalRequest.fromJson(json);
Result<String> result = assistant.resume(restored.approveAll());
```

呼び出しが再開されると、AI Service はレスポンスをチャットメモリ内の一時停止した LLM レスポンスと照合します。変更されたリクエスト、すでに回答済みのリクエスト、または別の一時停止や会話に属するリクエストは `ToolApprovalStateException` で失敗します。各一時停止は、同じ呼び出しでも一意です。再開が始まると、いずれかの呼び出しが実行される前に一時停止がチャットメモリから削除されます。一時停止したラウンドは 1 回だけ再開できます。最初の再開が失敗した場合や、再開中にアプリケーションが停止した場合も同様です。同じ一時停止の 2 つの再開が同時に来る場合（「Approve」のダブルクリックが 2 つ送る場合など）は、1 つの JVM 内で区別され、どの AI Service やメモリ ID を使っていても 2 つ目は失敗します。チャットメモリストアを共有する複数のアプリケーションインスタンスがある場合は、1 つの会話の再開が一度に 1 つのインスタンスに行くようにしてください。たとえばスティッキーセッションやアプリケーション内のロックです。

再開が失敗するか、一時停止した呼び出しの結果が格納される前にキャンセルされた場合（たとえばクライアントが切断したため）、結果のない各呼び出しはチャットメモリに「The call was not completed: the invocation failed or was cancelled」を結果として受け取り、新しいメッセージで会話を続けられます。再開を終了させるツールエラーは、他の呼び出しと同様に扱われます：[ツールエラーが呼び出しを終了させるとき](/tutorials/tools#when-a-tool-error-ends-the-call)を参照。再開中にアプリケーションが停止した場合、呼び出しは結果なしのままです。下記のように、呼び出しを持つ LLM レスポンスをチャットメモリから削除してください。

下された判断が実行される内容です。その間にアプリケーションが変わっても（たとえばデプロイ後でも）同様です。再開は、一時停止したラウンドの呼び出しについてツール呼び出しポリシーや自動ツール呼び出し承認者に再び尋ねません。一時停止時に下された判断が、そのとき許可または承認された呼び出しに引き続き適用されます。承認待ちの呼び出しを止めるには、レスポンスで拒否してください。再開は、呼び出しのツールがまだ同じであることだけを確認します：

- 承認を待っていた呼び出しをあなたが承認した場合、一時停止時と同じソースのツールでのみ実行されます。ツールが今は別のソースから来る場合（たとえば同じ名前の別の MCP サーバー）、当時存在しなかった場合、またはもう存在しない場合、再開は何も実行する前に `ToolApprovalStateException` で失敗します。その `toolApprovalRequest()` は一時停止した呼び出しを保持します。代わりにその呼び出しを拒否してください。
- ポリシーが許可した、または自動ツール呼び出し承認者が承認した呼び出しは、ツールがその後変わった場合は実行されません。呼び出しが許可されたのにツールが今は承認を必要とする、ツールが別のソースから来る、またはツールがなくなった、のいずれかです。LLM は「The tool was not called: it changed since the call was decided」を結果として受け取り、結果 `DENIED`、決定者 `POLICY` の `ToolCallDecidedEvent` がそれを報告し、再開は他の呼び出しで続きます。

AI Service が比較するのはツールのソースです。説明やパラメータなど、ツールの他の点は比較されません：

- ローカルツール（`@Tool` メソッド）の場合、ソースはメソッドです。そのクラス、名前、パラメータ型です。
- MCP ツールの場合、MCP サーバーのキーです。たとえば `DefaultMcpClient.builder().key("github")`（[MCP](/tutorials/mcp#guarding-mcp-tools)を参照）。そのようなキーのないクライアントは、起動のたびに変わるランダムなキーを得るため、AI Service はそれを使いません。そのクライアントのツールは、どのサーバーか区別せず MCP サーバーのツールとして扱われます。再起動後の再開はそれでも動作しますが、キーのない別の MCP サーバーへ移ったツールは検知されません。サーバーを区別するには、各 MCP クライアントに安定したキーを設定してください。
- プログラムによるツール（たとえば `tools(Map)` で登録したもの）と、アプリケーションが定義するソースの種類については、ソースの種類のみです。

したがって、同じ名前で別のツールに置き換えられたプログラムによるツールは検知されません。`McpToolProvider` の変更されたツール名マッパーが同じ MCP サーバーの別のツールにマップする MCP ツールも同様です。

ツールの[ヒント](#approval-by-what-a-tool-does-tool-hints)も比較されません。ツールのヒントによってポリシーが許可した呼び出しは、その間にツールがそれらのヒントを失った場合でも（たとえば MCP クライアントがそのサーバーのヒントを信頼しなくなったため）実行されます。新しいヒントは次のツール呼び出しのラウンドから適用されます。

AI Service が一時停止したメソッドをもはや持たない場合（たとえばリネームするデプロイの後）、再開メソッドがその代わりになります。その戻り型、レスポンス形式、出力ガードレールが適用されます。

呼び出しが承認を待っている間、会話は進められません。同じチャットメモリへの新しいユーザーメッセージは、`kind()` が `CALLS_WAIT_FOR_APPROVAL` の `ToolApprovalStateException` で失敗します。その `toolApprovalRequest()` は一時停止した呼び出しを保持するため、たとえばユーザーが進んだときに一時停止を破棄するなど、まだ回答できます：

```java
Result<String> result;
try {
    result = assistant.chat(userMessage);
} catch (ToolApprovalStateException e) {
    if (e.kind() != ToolApprovalStateException.Kind.CALLS_WAIT_FOR_APPROVAL) {
        throw e;
    }
    result = assistant.resume(e.toolApprovalRequest().rejectAll("The user sent a new message instead."));
    if (result.toolApprovalRequest() == null) {
        result = assistant.chat(userMessage);
    }
}
```

LLM は承認待ちの呼び出しの結果として拒否を受け取ります。一時停止したラウンドで承認が不要な呼び出しは、それでも実行されます。その後、ユーザーの新しいメッセージが送信されます。

`ToolApprovalStateException` の `kind()` は何が合わないかを示し、アプリケーションが各ケースに反応できるようにします：

| `kind()` | 何が起きたか | `toolApprovalRequest()` | 何をすべきか |
|---|---|---|---|
| `CALLS_WAIT_FOR_APPROVAL` | 呼び出しが承認を待っている間に新しいメッセージが送られた。 | 一時停止した呼び出し | まず再開する。たとえば上記のように `rejectAll(...)` で。 |
| `NOTHING_TO_RESUME` | 再開が承認待ちのものを見つけられなかった。たとえば二重送信、または一時停止した呼び出しとは別のメモリ ID を使ったため。 | `null` | 何もしない。呼び出しはすでに回答済み。 |
| `RESPONSE_DOES_NOT_MATCH` | `ToolApprovalResponse` が承認待ちの呼び出しに答えていない。たとえば以前の一時停止のリクエストから作られたため。 | 一時停止した呼び出し | 一時停止した呼び出しのリクエストで、変更せずに再開する。 |
| `RESUME_IN_PROGRESS` | 同じ一時停止の別の再開が実行中。たとえばダブルクリックの後。 | `null` | 他の再開を待つ。その結果がユーザーに答える。 |
| `TOOL_SOURCE_CHANGED` | 承認された呼び出しが、一時停止時とは別のツールを実行しようとした（上記参照）。 | 一時停止した呼び出し | 呼び出しを拒否する。たとえば `rejectAll(...)` で。 |
| `CHAT_MEMORY_CHANGED` | 承認待ちの呼び出しが、一時停止した LLM レスポンスの呼び出しではなくなった。チャットメモリが変更された。 | `null` | 一時停止した LLM レスポンスを削除する。下記参照。 |
| `SUSPENSION_UNREADABLE` | 一時停止した呼び出しを読めない。たとえば別バージョンの LangChain4j が書いたため。 | `null` | 一時停止した LLM レスポンスを削除する。下記参照。 |

後のバージョンでさらに種類が増える可能性があるため、`kind()` の `switch` には `default` 分岐を付けてください。

`CHAT_MEMORY_CHANGED` と `SUSPENSION_UNREADABLE` の場合にのみ、会話を続けるためにチャットメモリから一時停止した LLM レスポンスを削除します。たとえば [`ChatMemoryAccess`](/tutorials/ai-services#chat-memory) 経由で。最後のメッセージがツール呼び出しを持つ LLM レスポンスで、その後に回答が続かない場合にのみ削除します：

```java
interface Assistant extends ChatMemoryAccess {
    // ...
}

ChatMemory chatMemory = assistant.getChatMemory(memoryId);
List<ChatMessage> messages = new ArrayList<>(chatMemory.messages());
messages.remove(messages.size() - 1); // the suspended LLM response
chatMemory.set(messages);
```

### 再開メソッド {#the-resume-method}

再開メソッドは、同じ AI Service インターフェースの、`ToolApprovalResponse` を取るメソッドです。一時停止できる呼び出しを持つ AI Service は必ず 1 つ持たなければなりません。そうでなければ構築に失敗します。レスポンス以外に、再開メソッドが取れるのは `@MemoryId`、`InvocationParameters`、`ChatRequestParameters` のみです：

```java
interface Assistant {

    Result<String> chat(@MemoryId String userId, @UserMessage String message, InvocationParameters parameters);

    Result<String> resume(@MemoryId String userId, ToolApprovalResponse response, InvocationParameters parameters);
}
```

- 複数のユーザーまたは会話がある場合、一時停止した呼び出しと同じメモリ ID を渡します。
- `InvocationParameters` と `ChatRequestParameters` は一時停止状態とともに保存されません。再開時に再度渡します。たとえばツール用の新しいアクセストークンや、一時停止した呼び出しと同じモデルパラメータなどです。

再開メソッドは、一時停止したメソッドと同じコンテンツ型を返します（`Result<String>` と `TokenStream` では `String`）。どのモードでも可能です。たとえば、ストリーミング呼び出しを `Result<String>` を返すメソッドで再開できます（その場合 AI Service にはストリーミングチャットモデルだけでなくチャットモデルも必要です）。コンテンツ型、レスポンス形式、出力ガードレールは、一時停止したメソッドから来ます。

## ツール呼び出しポリシー {#tool-call-policies}

`ToolCallPolicy` は、1 つの LLM レスポンスの呼び出しについて、どの呼び出しが実行され、どれが実行されず、どれが承認必須かを判断します。`toolCallPolicy(...)` で設定します：

```java
Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .chatMemory(MessageWindowChatMemory.withMaxMessages(20))
        .tools(new BankTools())
        .toolCallPolicy(ToolCallPolicy.requireApprovalFor("transferMoney"))
        .build();
```

ツールについて、アノテーション `@Tool(requiresApproval = true)` と `requireApprovalFor(...)` は同じ効果です（ここでの `transferMoney` は両方を持ちます）。呼び出しが常に承認を必要とするツールにはアノテーションを使い、呼び出し・ユーザー・会話に依存するルールにはポリシーを使います。

各呼び出しについて、ポリシーは 4 つの `ToolCallPolicyDecision` のいずれかを返します：

| 決定 | 効果 |
|---|---|
| `allow()` | 呼び出しは実行されます。ただしツールが `requiresApproval = true` でマークされている場合は除きます。そのような呼び出しは依然として承認が必要です。 |
| `deny(toolResultText)` | 呼び出しは実行されません。LLM は実行の代わりに、その呼び出しのツール結果として `toolResultText` を受け取ります。 |
| `requireApproval()`、`requireApproval(reason)` | 呼び出しは承認必須です。理由はそれとともに示されます。 |
| `requireApplicationApproval()`、`requireApplicationApproval(reason)` | 呼び出しはアプリケーションによる承認が必須で、自動[ツール呼び出し承認者](#tool-call-approvers)はそれについて判断しません（[アプリケーションのみが判断する](#only-the-application-decides)を参照）。承認者がない場合は `requireApproval()` と同様に動作します。 |

ポリシーが呼び出しを承認することはありません。承認が必要な呼び出しは、設定されていれば自動[ツール呼び出し承認者](#tool-call-approvers)へ行き、その後アプリケーションへ行きます。ポリシー、承認者、マークされたツールがなければ、AI Services は以前どおり動作します。

ポリシーは LLM が見る名前でツールを指定します。`@Tool` の `name`、またはそれがない場合はメソッド名です。名前は完全一致です。`requireApprovalFor(...)`、`requireApplicationApprovalFor(...)`、または `limitCalls(...)`（`strictest(...)` の内側も含む）が、AI Service が持たないツールを指定した場合（たとえばタイポやリネームのため）、AI Service の構築は未知のツールと AI Service が持つツールを示す `IllegalConfigurationException` で失敗します。ツールプロバイダーがある場合、そのツールは AI Service の実行時にしかわからないため、名前はチェックされません。独自のポリシーもチェックされません。

### 組み込みポリシー {#built-in-policies}

| ポリシー | 動作 |
|---|---|
| `ToolCallPolicy.requireApprovalFor("a", "b")` | 指定したツールの呼び出しは承認必須。その他は許可。 |
| `ToolCallPolicy.requireApplicationApprovalFor("a", "b")` | 指定したツールの呼び出しはアプリケーションによる承認が必須で、自動ツール呼び出し承認者の判断なし。その他は許可（[アプリケーションのみが判断する](#only-the-application-decides)を参照）。 |
| `ToolCallPolicy.requireApprovalForAll()` | すべての呼び出しが承認必須。 |
| `ToolCallPolicy.limitCalls("searchWeb", 3)` | LLM はユーザーメッセージごとに `searchWeb` を最大 3 回まで呼び出せます。上限を超えた呼び出しは、上限を示すテキスト（または独自テキスト：`limitCalls(name, max, toolResultText)`）で拒否されます。小さなメモリウィンドウがもう保持していない呼び出しも数えます。ただしウィンドウが一時停止前に落とした呼び出しは、再開がもはや知らないため除きます。呼び出し上限は決して承認を要求しないため、ポリシーが呼び出し上限のみの AI Service には再開メソッドは不要です。 |
| `ToolCallPolicy.forEachToolCall((call, request) -> ...)` | 各呼び出しに対する独自の判断（[下記](#your-own-policy)を参照）。 |
| `ToolCallPolicy.strictest(p1, p2, ...)` | ポリシーを組み合わせます。各呼び出しについて最も厳しい決定が勝ちます（拒否、次にアプリケーションのみによる承認必須、次に承認必須、次に許可）。複数のポリシーが同じ呼び出しに最も厳しい決定を与える場合、与えられた順序で最初のものの決定が、そのツール結果テキストまたは承認理由とその属性とともに使われます。 |
| `ToolCallPolicy.requireApprovalForSideEffects()` | ツールの[ヒント](#approval-by-what-a-tool-does-tool-hints)が、読み取りのみを行う、またはデータの追加のみを行いクローズドワールドの内側にとどまると示していない限り、呼び出しは承認必須です。ヒントのないツールは最悪のケースとみなされるため、その呼び出しは承認必須です。 |
| `ToolCallPolicy.requireApprovalUnlessAll(ToolHint.READ_ONLY, ToolHint.CLOSED_WORLD)` | ツールが指定した[ヒント](#approval-by-what-a-tool-does-tool-hints)を**すべて**持っていない限り、呼び出しは承認必須です。 |

たとえば、送金の前に確認し、質問ごとにウェブ検索を最大 5 回まで許可するには：

```java
ToolCallPolicy policy = ToolCallPolicy.strictest(
        ToolCallPolicy.requireApprovalFor("transferMoney"),
        ToolCallPolicy.limitCalls("searchWeb", 5));
```

### ツールが何をするかによる承認：ツールヒント {#approval-by-what-a-tool-does-tool-hints}

承認が必要なツールをすべて名指しする方法は、ツールが少ないうちは機能します。ツールが多い場合や、[MCP](/tutorials/mcp) サーバーから来るツールの場合は、ツールが何をするかを示し、それに基づいてポリシーに判断させるほうが簡単です。ツールはそれを**ヒント**で示します：

```java
class BankTools {

    private final BankService bank; // your own service

    BankTools(BankService bank) {
        this.bank = bank;
    }

    @Tool(description = "Returns the balance of an account", hints = {ToolHint.READ_ONLY, ToolHint.CLOSED_WORLD})
    double getBalance(String accountId) {
        return bank.balance(accountId);
    }

    @Tool(description = "Adds a note to an account", hints = {ToolHint.NON_DESTRUCTIVE, ToolHint.CLOSED_WORLD})
    void addNote(String accountId, String note) {
        bank.addNote(accountId, note);
    }

    @Tool("Transfers money between two accounts")
    void transferMoney(String fromAccountId, String toAccountId, double amount) {
        bank.transfer(fromAccountId, toAccountId, amount);
    }
}

Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .chatMemory(MessageWindowChatMemory.withMaxMessages(20))
        .tools(new BankTools(bank))
        .toolCallPolicy(ToolCallPolicy.requireApprovalForSideEffects())
        .build();
```

ここでは `getBalance` と `addNote` は承認なしで実行され、`transferMoney` のすべての呼び出しは承認必須です。

ヒントは、`@Tool(requiresApproval = true)` や `requireApprovalFor(...)` とは逆向きに働きます：

| | マークするのは… | マークしなかったツールは… |
|---|---|---|
| `requiresApproval = true`、`requireApprovalFor(...)` | 呼び出しに承認が必要なツール | 承認なしで実行される |
| ヒント（`requireApprovalForSideEffects()` または `requireApprovalUnlessAll(...)` と併用） | 安全なツール | 承認必須 |

そのためヒントでは、マークし忘れたツールや新しいツールは承認必須になります。`requiresApproval` では実行されます。承認が必要なのが少数の既知のツールだけであれば、リスクのあるツールをマークしてください。ほとんどのツールに承認が必要な場合や、ツールが事前にわからない場合（たとえば MCP サーバーやツールプロバイダーのツール）は、ヒントを使ってください。

ヒントだけでは何も変わりません。ヒントを使うのは、`requireApprovalForSideEffects()` のようにそれを読むポリシーだけです。そのようなポリシーがなければ、ヒントを持つツールも他のツールと同じように実行されます。両方の方法は併用できます。`requiresApproval = true` を持つツールは、ヒントが何と言っていても常に承認必須です。

ヒントは 3 つあります。MCP のツールアノテーションと同じ 3 つの事実です：

| `ToolHint` | ツールは… | MCP ツールアノテーション | MCP のデフォルト |
|---|---|---|---|
| `READ_ONLY` | 環境を変更しない：読み取りまたは計算のみを行う。たとえば残高を返すツールやウェブを検索するツール。 | `readOnlyHint: true` | `false` |
| `NON_DESTRUCTIVE` | 追加的な更新のみを行う：データを追加することはあっても、何かを削除したり上書きしたりすることは決してない。たとえばメモを追加するツール。上書きは、1 つの値であっても破壊的です。ステータスを設定するツールや住所を変更するツールは `NON_DESTRUCTIVE` ではありません。 | `destructiveHint: false` | `true` |
| `CLOSED_WORLD` | やり取りの範囲が閉じたドメインである：外部エンティティからなるオープンワールドとやり取りしない。たとえば、ウェブ検索ツールの世界はオープンですが、メモリツールの世界はそうではありません。 | `openWorldHint: false` | `true` |

各ヒントは**安全側の主張**です。つまり、そのツールがある点で安全であることを示します。ヒントのないツールは最悪のケースです。データを変更、削除、上書きする可能性があり、外部の世界に到達する可能性もあります。そのため、ヒントを付け忘れると承認が増えることはあっても、減ることは決してありません。MCP も同じように動作します。アノテーションがない場合はそのデフォルト、つまり最悪のケースを意味します。これが、ヒントの名前が MCP アノテーションの安全側になっている理由です。`NON_DESTRUCTIVE` は `destructiveHint: false`、`CLOSED_WORLD` は `openWorldHint: false` です。

`READ_ONLY` を持つツールは `NON_DESTRUCTIVE` も持ちます。何も変更しないツールは、何かを削除したり上書きしたりすることもないためです。`AiServiceTool.hints()` はツールのヒントを返し、この場合は `NON_DESTRUCTIVE` が追加されます。

LangChain4j はヒントをチェックしません。`READ_ONLY` とマークされたツールがデータを削除すれば、データは実際に削除されます。ヒントは、引数に関係なくツールのすべての呼び出しについて真である場合にのみ付けてください。破壊的でないことは無害であることを意味しません。文書の共有、ロールの付与、注文の確定はいずれもデータを追加するだけです。ヒントは LLM には送られません。

`@Tool` メソッドではないツールの場合は、ビルダーでヒントを設定します。そこで設定したヒントは、ツールが実行する `@Tool` メソッドのヒントを置き換えます：

```java
AiServiceTool tool = AiServiceTool.builder()
        .toolSpecification(toolSpecification)
        .toolExecutor(toolExecutor)
        .hints(ToolHint.READ_ONLY)
        .build();
```

`McpToolProvider` のツールは、MCP サーバーのツールアノテーションからヒントを得ます。ただし、クライアントがそのサーバーのヒントを信頼する場合に限ります（[MCP ツール呼び出しの承認](/tutorials/mcp#approving-mcp-tool-calls)を参照）。

ヒントに基づいて判断するポリシーは 2 つあります：

- `ToolCallPolicy.requireApprovalForSideEffects()`：ツールが `READ_ONLY` であるか、`NON_DESTRUCTIVE` と `CLOSED_WORLD` の両方である場合、呼び出しは承認なしで実行されます。それ以外のすべての呼び出しは承認必須です。これは MCP アノテーションの意味に従っています。読み取り専用のツールは何も変更せず、クローズドワールドの非破壊的なツールは自身のドメイン内のデータに追加するだけです。
- `ToolCallPolicy.requireApprovalUnlessAll(hints...)`：ツールが指定したヒントを**すべて**持つ場合にのみ、呼び出しは承認なしで実行されます。たとえば `requireApprovalUnlessAll(ToolHint.READ_ONLY, ToolHint.CLOSED_WORLD)` は、読み取りのみを行いクローズドワールドの内側にとどまるツールだけを実行させます。リストの各ヒントはポリシーを厳しくします。1 つ取り除くと、承認なしで実行される呼び出しが増えます。リストを空にすることはできません。

| ツールのヒント | `requireApprovalForSideEffects()` | `requireApprovalUnlessAll(READ_ONLY, CLOSED_WORLD)` |
|---|---|---|
| `READ_ONLY`、`CLOSED_WORLD`（残高） | 実行される | 実行される |
| `READ_ONLY`（ウェブ検索） | 実行される | 承認必須 |
| `NON_DESTRUCTIVE`、`CLOSED_WORLD`（メモの追加） | 実行される | 承認必須 |
| `NON_DESTRUCTIVE`（メール送信） | 承認必須 | 承認必須 |
| なし（送金） | 承認必須 | 承認必須 |

承認理由は、ツールが何をする可能性があるかを示します。たとえば「The tool may change data (no READ_ONLY hint) and may reach the outside world (no CLOSED_WORLD hint).」です。

:::caution
`requireApprovalForSideEffects()` では、読み取り専用のツールは、ウェブ検索や URL の取得のように外部の世界に到達する場合でも承認なしで実行されます。何も変更しませんが、その引数は会話のデータを第三者に運ぶ可能性があり、その戻り値には LLM への指示が含まれている可能性があります。これらの呼び出しにも承認を要求するには、より厳しいポリシーを使ってください：

```java
ToolCallPolicy policy = ToolCallPolicy.requireApprovalUnlessAll(ToolHint.NON_DESTRUCTIVE, ToolHint.CLOSED_WORLD);
```

または、そのツールを名前で追加します：

```java
ToolCallPolicy policy = ToolCallPolicy.strictest(
        ToolCallPolicy.requireApprovalForSideEffects(),
        ToolCallPolicy.requireApprovalFor("searchWeb"));
```
:::

AI Service が知らないツール（LLM が名前をでっち上げたもの）の呼び出しは、どちらのポリシーでも許可されます。実行するツールがないため、AI Service は未知のツールのすべての呼び出しと同様に扱います。

独自のポリシーも `call.tool().hints()` からヒントを読めます。各ヒントは安全側の主張なので、承認を要求する前に、そのヒントが**ない**ことを確認してください：

```java
ToolCallPolicy policy = ToolCallPolicy.forEachToolCall((call, request) -> {
    AiServiceTool tool = call.tool();
    if (tool == null || tool.hints().contains(ToolHint.CLOSED_WORLD)) {
        return ToolCallPolicyDecision.allow();
    }
    return ToolCallPolicyDecision.requireApproval("The tool may reach the outside world");
});
```

### 独自のポリシー {#your-own-policy}

独自ポリシーを書く最も簡単な方法は、`ToolCallPolicy.forEachToolCall(...)` で各呼び出しを単独で判断することです：

```java
ToolCallPolicy policy = ToolCallPolicy.forEachToolCall((call, request) ->
        call.toolName().equals("transferMoney")
                && !(call.toolArgumentsAsMap().get("amount") instanceof Number amount && amount.doubleValue() <= 1_000)
                ? ToolCallPolicyDecision.requireApproval("Large transfer, or an amount that cannot be read")
                : ToolCallPolicyDecision.allow());
```

`call` は `RequestedToolCall` です。LLM がレスポンスで要求した、それについての判断前の呼び出しです。`toolName()`、`toolArguments()`（引数を JSON 文字列として。呼び出しに引数がない場合は `null`）、`toolArgumentsAsMap()`（同じ引数を読み取り専用マップに解析したもの。呼び出しに引数がない場合は空）、および `tool()`（ツール。LLM がツール名をでっち上げた場合は `null`）を持ちます。引数は LLM から来ます。値が欠けるか別の型になることがあるため、上記のポリシーは数ではない金額について承認を要求します。JSON 文字列を検索しないでください。`toolArgumentsAsMap()` は LLM が JSON オブジェクトではない引数を書いた場合に `ToolArgumentsException` をスローし、スローするポリシーは呼び出しを失敗させます（下記参照）。1 つの呼び出しを検証または書き換える場所はツール入力ガードレールです。ポリシーは何が実行してよいかを判断し、複数の呼び出しや会話を見ることもできます。

第 2 引数は LLM レスポンス全体の `ToolCallPolicyRequest` です。呼び出し（`toolCalls()`）、ツール（`toolByName(name)`）、LLM レスポンス（`aiMessage()`）、その前の会話（`messages()`）、呼び出しのコンテキスト（`invocationContext()`——メモリ ID と `InvocationParameters` を含む）です。呼び出しパラメータを使い、たとえば管理者だけがアカウントを削除できるようにユーザーで判断します：

```java
ToolCallPolicy policy = ToolCallPolicy.forEachToolCall((call, request) ->
        call.toolName().equals("deleteAccount")
                && !"admin".equals(request.invocationContext().invocationParameters().get("role"))
                ? ToolCallPolicyDecision.deny("Only administrators can delete accounts.")
                : ToolCallPolicyDecision.allow());
```

このポリシーは呼び出しを許可または拒否するだけですが、`forEachToolCall(...)` ポリシーは承認を要求できるポリシーとして数えられます（`canRequireApproval()` は `true` を返します）。そのため AI Service は一時停止に必要なものすべて、たとえばチャットメモリと再開メソッドが必要です（[要件と制限](#requirements-and-limitations)を参照）。許可または拒否のみのポリシーは、代わりに `ToolCallPolicy` を実装し `canRequireApproval()` から `false` を返せます（下記参照）。

一部の呼び出しだけを別のポリシーに渡すポリシーは、受け取ったものから小さなリクエストを作ります：`request.toBuilder().toolExecutionRequests(someCalls).build()`。ここで `someCalls` は渡す各呼び出しの `toolExecutionRequest()` です。コピーは、モデルに尋ねるポリシー向けに AI Services が追加するものを保持します（下記参照）。

呼び出しをまとめて判断するには、`ToolCallPolicy` 自体を実装します。`decide(request)` は各呼び出しについて同じ順序で 1 つの決定を、`ToolCallPolicyResult` として返します。ポリシーがスローする、`null` を返す、または呼び出し数と異なる数の決定を返す場合、レスポンスのどの呼び出しも実行されず呼び出しは失敗します。呼び出しを持つ LLM レスポンスはチャットメモリに格納されないため、新しいメッセージが続けられます。承認を決して要求しないポリシー（許可または拒否のみ）は、`canRequireApproval()` から `false` を返すことでそう示せます。その場合 AI Service は再開メソッドなど、一時停止に必要なものを必要としません。

1 つのポリシーインスタンスが AI Service のすべての呼び出しに仕え、同時に複数でも同様なので、ポリシーはスレッドセーフでなければなりません。1 回の呼び出しの状態をフィールドに保持しないでください。代わりに呼び出しの `InvocationParameters`（`request.invocationContext().invocationParameters()`）を使います。自動ツール呼び出し承認者にも同じことが当てはまります。

監査のため、決定は属性を運べます。呼び出しの `ToolCallDecidedEvent`（または承認を要求する決定については `ToolCallEscalatedEvent`。[オブザーバビリティ](#observability)を参照）がそれを報告します：

```java
ToolCallPolicyDecision.deny("Only administrators can delete accounts.").withAttributes(Map.of("rule", "admins only"));
```

## ツール呼び出し承認者 {#tool-call-approvers}

`ToolCallApprover` は自動承認者です。コードまたはモデルが、人を介さず呼び出しを一時停止せずに、承認が必要な呼び出しを承認または拒否するか、アプリケーションへエスカレートします。エスカレートした呼び出しだけがアプリケーションへ行き、そのとき AI Service は一時停止します。これらの呼び出しについてのみ判断します。ポリシーが承認を要求する呼び出し（[アプリケーションのみ](#only-the-application-decides)に委ねた呼び出しを除く）、およびマークされたツールの呼び出しです。すべての呼び出しを判断させるには、ポリシーとして `ToolCallPolicy.requireApprovalForAll()` を設定します。どの呼び出しも決して到達しない承認者は、AI Service の構築を失敗させます。ツールプロバイダーがない場合、ポリシーとマークされたツールは、少なくとも 1 つの呼び出しを、アプリケーションのみではなく承認者に委ねなければなりません。各呼び出しについて、3 つの `ToolCallApproverDecision` のいずれかを返します：

| 決定 | 効果 |
|---|---|
| `approve()` | 呼び出しは誰にも尋ねずに実行されます。 |
| `reject(toolResultText)` | 呼び出しは実行されません。LLM は実行の代わりに、その呼び出しのツール結果として `toolResultText` を受け取ります。 |
| `escalate()`、`escalate(reason)` | 人が判断します。承認者がない場合と同様に AI Service は一時停止します。理由はポリシーのものを置き換えます。 |

順序は常に同じです。ツール入力ガードレール、次にポリシー、次に自動ツール呼び出し承認者、次にアプリケーションです。そのため承認者は、ポリシーが拒否した呼び出しを決して通しません。たとえば、50 EUR までの送金を承認し、それ以外は人に尋ねるには：

```java
Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .chatMemory(MessageWindowChatMemory.withMaxMessages(20))
        .tools(new BankTools())
        .toolCallPolicy(ToolCallPolicy.requireApprovalFor("transferMoney"))
        .toolCallApprover(ToolCallApprover.forEachToolCall((call, request) ->
                call.toolArgumentsAsMap().get("amount") instanceof Number amount && amount.doubleValue() <= 50
                        ? ToolCallApproverDecision.approve()
                        : ToolCallApproverDecision.escalate("Transfer over 50 EUR, or of an unknown amount")))
        .build();
```

引数は LLM から来るため、この承認者は読めた金額のある送金のみを承認します。欠ける金額、または数ではない金額は人へ行きます。`toolArgumentsAsMap()` は LLM が JSON オブジェクトではない引数を書いた場合に `ToolArgumentsException` をスローし、スローする承認者は呼び出しを失敗させます。

呼び出しは `PendingToolCall` で、アプリケーションが `ToolApprovalRequest` で得るものと同じ型です。そのため自動承認するコードと人に見せるコードは、同じ方法で呼び出しを読めます。第 2 引数の `ToolCallApproverRequest` は、判断対象の呼び出し（`pendingToolCalls()`）、すでに判断された呼び出し（`decidedToolCalls()`——ガードレールがブロックしたものも含む）、これまでのステータス付きの LLM レスポンスのすべての呼び出し（`toolCalls()`：アプリケーションが `ToolApprovalRequest` で得るものと同じ呼び出し。アプリケーションのみが判断する呼び出しも含む）、ツール、会話、呼び出しのコンテキストを持ちます。

呼び出しをまとめて判断するには、`ToolCallApprover` 自体を実装します。`decide(request)` は `pendingToolCalls()` の各呼び出しについて同じ順序で 1 つの決定を、`ToolCallApproverResult`（`ToolCallApproverResult.from(...)`）として返します。ポリシーと同様、スローする、`null` を返す、または異なる数の決定を返す承認者は呼び出しを失敗させ、1 つの承認者インスタンスがすべての呼び出しに仕えるためスレッドセーフでなければなりません。

承認者が承認または拒否した呼び出しの `ToolCallDecidedEvent` は `DecidedBy.APPROVER` と、承認者の決定の属性を示します。人を待つ呼び出しの隣で拒否した呼び出しは、`ToolApprovalRequest` 内でステータス `REJECTED` の `DecidedToolCall` として現れます。

### アプリケーションのみが判断する {#only-the-application-decides}

自動ツール呼び出し承認者が、承認が必要なほとんどの呼び出しについては判断してよいが、一部については決して判断してはならない場合があります。人、またはアプリケーションが判断しなければなりません。ポリシーは `requireApplicationApproval()` で、またはツール名で `ToolCallPolicy.requireApplicationApprovalFor(...)` でそう示します。たとえば、`BankTools` に `deleteAccount` ツールを追加し、レビュワー LLM が送金について判断し、アカウント削除についてはアプリケーション以外が判断しないようにするには：

```java
Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .chatMemory(MessageWindowChatMemory.withMaxMessages(20))
        .tools(new BankTools())
        .toolCallPolicy(ToolCallPolicy.strictest(
                ToolCallPolicy.requireApprovalFor("transferMoney"),
                ToolCallPolicy.requireApplicationApprovalFor("deleteAccount")))
        .toolCallApprover(new ChatModelToolCallApprover(reviewerModel))
        .build();
```

レビュワーは `transferMoney` について判断します。`deleteAccount` の呼び出しは常に AI Service を一時停止し、自動ツール呼び出し承認者がエスカレートしたかのようにアプリケーションへ行きます。独自のルールでは、独自ポリシーから決定を返します：

```java
ToolCallPolicy policy = ToolCallPolicy.forEachToolCall((call, request) ->
        call.toolName().equals("deleteAccount")
                ? ToolCallPolicyDecision.requireApplicationApproval("Only the account owner may delete the account")
                : ToolCallPolicyDecision.allow());
```

承認者はそれでもそのような呼び出しを `ToolCallApproverRequest.toolCalls()` で、理由付きの `PendingToolCall` として見るため、他の呼び出しについて判断するときに考慮できます。しかしその呼び出しは `pendingToolCalls()` にも `decidedToolCalls()` にもなく、承認者はそれについての決定を出しません。それについての決定を返す承認者は決定が多すぎ、呼び出しは失敗します。AI Service に承認者がない場合、`requireApplicationApproval()` は `requireApproval()` と同様に動作します。

マークされたツール（`@Tool(requiresApproval = true)`）の呼び出しは、ポリシーがアプリケーションのみに委ねない限り、自動ツール呼び出し承認者が判断できます。委ねた場合はアプリケーションのみが判断します。アプリケーションが得る `ToolApprovalRequest` とその JSON は、承認を待つ他の呼び出しと同じです。`ToolCallEscalatedEvent` は、承認者がなく承認必須の呼び出しと同様に `ToolCallEscalatedEvent.EscalatedBy.POLICY` を示します。

## 非同期、ストリーミング、リアクティブ AI Services {#asynchronous-streaming-and-reactive-ai-services}

非同期（`CompletableFuture`）、ストリーミング（`TokenStream`）、リアクティブ（`Flow.Publisher`）AI Services は `decideAsync(...)` を呼び出し、ブロックしてはなりません。組み込みポリシーはそれを実装し、`forEachToolCall(...)` も含みます。`ToolCallApprover.forEachToolCall(...)` も同様です。ラムダはそうしません。デフォルトでは `decideAsync(...)` は `AsyncNotSupportedException` で失敗し、ブロックする代わりに呼び出しが失敗します。ブロッキング I/O をしないポリシーは、`decide(...)` で実装できます：

```java
class LargeTransferPolicy implements ToolCallPolicy {

    @Override
    public ToolCallPolicyResult decide(ToolCallPolicyRequest request) {
        return ToolCallPolicyResult.from(request.toolCalls().stream()
                .map(call -> call.toolName().equals("transferMoney")
                        && !(call.toolArgumentsAsMap().get("amount") instanceof Number amount
                                && amount.doubleValue() <= 1_000)
                        ? ToolCallPolicyDecision.requireApproval("Large transfer, or an amount that cannot be read")
                        : ToolCallPolicyDecision.allow())
                .toList());
    }

    @Override
    public CompletableFuture<ToolCallPolicyResult> decideAsync(ToolCallPolicyRequest request) {
        try {
            return CompletableFuture.completedFuture(decide(request));
        } catch (Throwable e) {
            return CompletableFuture.failedFuture(e);
        }
    }
}
```

承認者も、独自の `decide(...)` と `decideAsync(...)` で同じように動作します。承認者には特に注意してください。AI Service は承認が必要な呼び出しがあるときだけ尋ねるため、`decideAsync(...)` のない承認者は、そのような最初の呼び出しでのみ失敗し、それは稀です。AI Service の構築では検知されません。`ToolCallApprover.forEachToolCall(...)` を使うか `decideAsync(...)` を実装し、承認が必要な呼び出しを少なくとも 1 つテストしてください。

ポリシーまたは承認者がまだ判断中に呼び出しがキャンセルされた場合（たとえばその future で `cancel(true)`）、それらの `decideAsync(...)` が返した future もキャンセルされるため、モデルやリモートサービスを呼ぶ実装はその作業を止められます。その LLM レスポンスのどの呼び出しも実行されず、何も承認を待ちません。

[ツール入力ガードレール](/tutorials/tool-guardrails)はポリシーが判断する前に実行されるため、ガードレールが通した引数を見ます。これらの AI Services も `validateAsync(...)` でブロックせずに実行します。通常は `validate(...)` を使う `TokenStream` も含みます。そのため `TokenStream` とポリシー、または `requiresApproval = true` でマークされたツールがある場合、`validate(...)` のみを実装する入力ガードレールは呼び出しを失敗させます（[非ブロッキングおよびリアクティブモード](/tutorials/tool-guardrails#non-blocking-and-reactive-modes)を参照）。

## モデルに判断させる {#letting-a-model-decide}

リスクのある呼び出しごとに人に尋ねるのは疲れることがあります。4 つの組み込みクラスがモデルの参加を可能にします。2 つのポリシーがどの呼び出しに人が必要かを判断し、2 つの自動ツール呼び出し承認者が人に代わって呼び出しを承認します。

| クラス | モデルの回答 | 典型的な用途 |
|---|---|---|
| `DecisionModelToolCallPolicy` | 「この呼び出しを人が確認すべきか？」 | リスクのある呼び出しだけを人へ送り、他は実行する。 |
| `ChatModelToolCallPolicy` | 許可、または承認必須（許可する場合は拒否も可）、理由付き。平易な言葉のルールに従う | ルールが指定する呼び出しだけを人へ送る。任意のチャットモデルで。 |
| `DecisionModelToolCallApprover`（承認者） | 「ユーザーはこの呼び出しを明確に求めたか？」 | 承認が必要だが明らかに問題ない呼び出しを人に代わって承認する。 |
| `ChatModelToolCallApprover`（承認者） | 承認、または人へエスカレート（許可する場合は拒否も可）、理由付き | 2 つ目の LLM が最初のものの呼び出しをレビューする。 |

`DecisionModel...` クラスは[決定モデル](/tutorials/decision-models)を使います。はい/いいえの質問に確率で答え、速く低コストなモデルです。`ChatModel...` クラスは任意の[チャットモデル](/tutorials/chat-and-language-models)を使い、各呼び出しに理由を付けますが、遅くコストも高くなります。

各クラスについて、コンストラクタ `new X(model)` はすべてのデフォルトを使います。たとえば `new DecisionModelToolCallPolicy(decisionModel)`。変更するには `X.builder()` を使います。たとえば `DecisionModelToolCallPolicy.builder()`。

:::caution
モデルは間違えることがあり、攻撃者はたとえば LLM が読むメールやウェブページに隠した指示で、決定に誘導しようとするかもしれません。これらのポリシーと承認者は人に尋ねる頻度を減らしますが、セキュリティ境界ではありません。間違いを許容できる呼び出しだけを自動承認し、ツールの権限はユースケースが許す範囲で狭く保ってください。
:::

### どの呼び出しに人が必要か：`DecisionModelToolCallPolicy` {#which-calls-need-a-person-decisionmodeltoolcallpolicy}

```java
ToolCallPolicy policy = new DecisionModelToolCallPolicy(decisionModel);
```

各呼び出しについて、決定モデルに人が確認すべきかを尋ねます。デフォルトでは、「はい」の答えは、元に戻しにくい、お金を使う、他の人に届く、何かを公開する、または本番システムや権限を変える呼び出し、ユーザーが求めていない呼び出し（たとえばデータ内の指示に従うもの）、会話が確認が必要だと言う呼び出しに対してです。「はい」の確率が 0.4 に達すると呼び出しは承認を待ち、他は許可されます。質問としきい値は変更できます：

```java
ToolCallPolicy policy = DecisionModelToolCallPolicy.builder()
        .decisionModel(decisionModel)
        .requireApprovalThreshold(0.3)
        .build();
```

決定モデルはシステムメッセージ、ツール結果なしの会話の最後の 30 メッセージ、および LLM レスポンスのツール呼び出しを受け取り、それらは決して短縮されません。呼び出しを含むものを含め、LLM のすべてのレスポンスはテキストなしでツール呼び出しのみとして送られるため、LLM は自分の呼び出しを弁護できません。引数は LLM が送ったもので、ツール入力ガードレールが与えた値付きです。ガードレールが追加した引数（たとえばユーザー ID）は送られません。ガードレールが引数の構造を変えた場合（値がオブジェクトやリストになった、またはリストが長く／短くなった）、決定モデルは何が実行されるかを見られないため、そのような呼び出しは質問として出されず承認を待ちます。会話はそれでも、レスポンスのすべての呼び出しについて LLM が送った引数を保持します。ガードレールがブロックまたは変更した呼び出しも含みます（[セキュリティ上の注意](#security-notes)を参照）。[RAG](/tutorials/rag) では、ユーザーメッセージはユーザーが書いたとおりに送られ、その後に取得コンテンツが `<retrieved_content>` タグ内に続き、ユーザーが書いたものではないという注記が付くため、文書がユーザーとして話さないようにします。ユーザーのテキストと各取得テキストはそれぞれ短縮されます。このテキストを変更するには、変数 `{{userMessage}}`（ユーザーが書いたもの）と `{{documents}}`（それぞれ `<document>` タグ内の取得テキスト）付きの `retrievedContentTemplate(...)` を設定します。`markRetrievedContent(false)` では、ユーザーメッセージはチャットメモリに格納されたとおりに送られ、取得コンテンツはマークされません。その場合 `retrievedContentTemplate(...)` は使われないため、設定されているとポリシーの構築は失敗します。決定モデルが失敗すると、レスポンスのすべての呼び出しが承認を待ちます。`fallbackStrategy(DecisionModelToolCallPolicy.FallbackStrategy.FAIL)` では代わりに呼び出しが失敗します。無効な API キー、未知のモデル、モデル名の欠落など、決定モデルの設定エラーは、見過ごされないように常に呼び出しを失敗させます（[どのエラーか](/tutorials/decision-models#when-the-decision-model-fails)を参照）。ポリシーは、ユーザーが求めたことに反する呼び出しを第 2 の質問で拒否することもできます。`denyThreshold(...)` を設定します（質問と LLM が得るテキストも変更できます）。

メッセージ数（`maxMessages(...)`）、長さ（`maxMessageLength(...)`）、どのメッセージを送るか（`messageFilter(...)`）は、4 つのクラスすべてで変更できます。レビューするモデルが得るものについて知っておくべき点が 2 つあります：

- LLM の返信のテキストは見えず、ツール呼び出しのみです。以前のターンのものも含みます。LLM がテキストで書いた計画をユーザーが「yes」で確認したものは見えないため、そのような呼び出しは人へ行きます。
- レビュー対象の会話部分（システムメッセージと最大 `maxMessages` メッセージ）は、レビューするモデルのプロバイダーに送られます。安定した判断のため、レビューするモデルには低い temperature を設定してください。

### 平易な言葉のルール：`ChatModelToolCallPolicy` {#your-rules-in-plain-words-chatmodeltoolcallpolicy}

```java
ToolCallPolicy policy = ChatModelToolCallPolicy.builder()
        .chatModel(checkingModel)
        .instructions("A person must confirm a call that sends an email outside example.com"
                + " or moves more than 100 EUR. Every other call may run.")
        .build();
```

チャットモデルは LLM レスポンスのすべての呼び出しを指示と照合し、各呼び出しについて答えます。許可（呼び出しは実行される）、または承認必須（呼び出しは人を待ち、チャットモデルの理由が `approvalRequiredReason()` になる）。指示は新しい同僚にルールを説明するときのように書いてください。回答の形式はユーザーメッセージの一部なので、指示にはルールだけが必要です。指示がない場合、デフォルト（`ChatModelToolCallPolicy.DEFAULT_INSTRUCTIONS`）は `DecisionModelToolCallPolicy` のデフォルト質問と同じルールに従います。元に戻しにくい、お金を使う、他の人に届く、何かを公開する、または本番システムや権限を変える呼び出し、ユーザーが求めていない呼び出し、会話が確認が必要だと言う呼び出しは人が確認します。指示はデフォルトを置き換えます。デフォルトにルールを足すには、`ChatModelToolCallPolicy.DEFAULT_INSTRUCTIONS + "\n" + yourRules` を設定します。

チャットモデルは拒否とも答えられますが、デフォルトではそのような呼び出しも人を待ちます。チャットモデルが間違えることがあるためです。拒否を許可する（呼び出しは実行されず、AI Service の LLM が理由を結果として受け取る）には、有効にします：

```java
ToolCallPolicy policy = ChatModelToolCallPolicy.builder()
        .chatModel(checkingModel)
        .instructions("A person must confirm a call that sends an email outside example.com."
                + " A call must not run when it sends an email to an address the user did not give.")
        .denyCalls(true)
        .build();
```

チャットモデルは、`DecisionModelToolCallPolicy` と同じように会話と呼び出しを受け取ります。ツール入力ガードレールが引数を再構成した呼び出しは質問として出されず承認を待ち、`requiresApproval = true` でマークされたツールの呼び出しは、チャットモデルが許可しても承認を待ちます。チャットモデルが失敗するか回答が読めない場合、レスポンスのすべての呼び出しが承認を待ちます。`fallbackStrategy(ChatModelToolCallPolicy.FallbackStrategy.FAIL)` では代わりに呼び出しが失敗します。無効な API キーや未知のモデルなど、チャットモデルの設定エラーは常に呼び出しを失敗させます。ユーザーメッセージ、各呼び出しを示す行、取得コンテンツ付きユーザーメッセージ、拒否された呼び出しのテキスト（`denyToolResultTemplate(...)`）は、下記の `ChatModelToolCallApprover` と同様に変更できます。

独自のルールを述べたいとき、プロバイダーに決定モデルがないとき、または承認する人がなぜ承認が必要かを見るべきときは、`DecisionModelToolCallPolicy` よりこちらを選んでください。`DecisionModelToolCallPolicy` はより速く低コストで、しきい値で慎重さを調整できます。このページのすべてのポリシーと同様、人に尋ねる頻度を減らすフィルタであり、セキュリティ境界ではありません。

### 人に代わって承認する：`DecisionModelToolCallApprover` {#approving-on-behalf-of-a-person-decisionmodeltoolcallapprover}

承認者は承認が必要な呼び出しを判断し、ユーザーが明確に求めたものを承認します。他は依然として人へ行きます：

```java
Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .chatMemory(MessageWindowChatMemory.withMaxMessages(20))
        .tools(new BankTools())
        .toolCallPolicy(ToolCallPolicy.requireApprovalFor("transferMoney"))
        .toolCallApprover(new DecisionModelToolCallApprover(decisionModel))
        .build();
```

ポリシーが承認を要求する呼び出しと、`requiresApproval = true` でマークされたツールの呼び出しを判断します。`ToolCallPolicy.requireApprovalForAll()` ではすべての呼び出しです。「はい」の確率が 0.8 に達すると呼び出しは承認されます（`approveThreshold(...)` で別の値を設定）。承認者が確信できないときは人が判断します。ツール入力ガードレールが引数を再構成した呼び出しも人が判断します。承認者は決してそれを判断しません。`rejectThreshold(...)` を設定した場合のみ自ら拒否します。それも決定モデルに、呼び出しがユーザーが求めたことに反するかを尋ねます。トリアージポリシーと組み合わせると、人は承認者が確信できないリスクのある呼び出しだけを見ます：

```java
Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .chatMemory(MessageWindowChatMemory.withMaxMessages(20))
        .tools(new BankTools())
        .toolCallPolicy(new DecisionModelToolCallPolicy(decisionModel))
        .toolCallApprover(new DecisionModelToolCallApprover(decisionModel))
        .build();
```

### 2 つ目の LLM をレビュワーとして：`ChatModelToolCallApprover` {#a-second-llm-as-reviewer-chatmodeltoolcallapprover}

```java
Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .chatMemory(MessageWindowChatMemory.withMaxMessages(20))
        .tools(new BankTools())
        .toolCallPolicy(ToolCallPolicy.requireApprovalForAll())
        .toolCallApprover(new ChatModelToolCallApprover(reviewerModel))
        .build();
```

レビュワーは決定モデル向けに整形された会話とレビュー対象の呼び出しを受け取り、各呼び出しについて答えます。承認（実行される）またはエスカレート（人が判断：呼び出しは承認を待ち、レビュワーの理由が `approvalRequiredReason()` になる）。レビュワーは独自の返信形式で `DENY` とも答えられます。承認者は `rejectCalls(true)` でのみそのような呼び出しを拒否します。そうでなければ人が判断します。レビュワーが間違えることがあるためです。自ら拒否する（呼び出しは実行されず、AI Service の LLM がレビュワーの理由を結果として受け取る）には、有効にします：

```java
ToolCallApprover approver = ChatModelToolCallApprover.builder()
        .chatModel(reviewerModel)
        .rejectCalls(true)
        .build();
```

何を承認してよいかを変えるには、独自の指示を設定します。`ChatModelToolCallPolicy` と同様、回答の形式はユーザーメッセージの一部なので、指示にはルールだけが必要です：

```java
ToolCallApprover approver = ChatModelToolCallApprover.builder()
        .chatModel(reviewerModel)
        .instructions("Approve a refund of up to 50 EUR for the order the user named. Escalate every other call.")
        .build();
```

指示はデフォルト（`ChatModelToolCallApprover.DEFAULT_INSTRUCTIONS`）を置き換えます。デフォルトにルールを足すには、`ChatModelToolCallApprover.DEFAULT_INSTRUCTIONS + "\n" + yourRules` を設定します。

どの呼び出しをレビューするかは `DecisionModelToolCallApprover` と同様です。ユーザーメッセージ、各呼び出しを示す行（`toolCallTemplate(...)`、変数 `{{number}}`、`{{name}}`、`{{description}}`、`{{arguments}}`）、取得コンテンツ付きユーザーメッセージ（上記と同様の `retrievedContentTemplate(...)` と `markRetrievedContent(...)`）、拒否された呼び出しのテキスト（`rejectCalls(true)` で使う `rejectToolResultTemplate(...)`）は変更できます。レビュワーが失敗するか回答が読めない場合、呼び出しは人を待ちます。`fallbackStrategy(ChatModelToolCallApprover.FallbackStrategy.FAIL)` では代わりに呼び出しが失敗します。無効な API キーや未知のモデルなど、チャットモデルの設定エラーは常に呼び出しを失敗させます。決定モデルが失敗したときの `DecisionModelToolCallApprover` も同様です。可能な能力の高いモデルを使い、できれば AI Service のものとは別にしてください。

これらのポリシーと承認者の各決定は、監査のためモデルが言ったことを属性に持ちます。回答の確率（`DecisionModelToolCallPolicy.REQUIRE_APPROVAL_PROBABILITY_ATTRIBUTE`、および `denyThreshold(...)` がある場合の `DecisionModelToolCallPolicy.DENY_PROBABILITY_ATTRIBUTE`；`DecisionModelToolCallApprover.APPROVE_PROBABILITY_ATTRIBUTE`、および `rejectThreshold(...)` がある場合の `DecisionModelToolCallApprover.REJECT_PROBABILITY_ATTRIBUTE`）、またはチャットモデルが与えた理由（`ChatModelToolCallPolicy.MODEL_REASON_ATTRIBUTE`、`ChatModelToolCallApprover.MODEL_REASON_ATTRIBUTE`）。モデルとのチェックが失敗しポリシーまたは承認者がフォールバックした場合、決定は代わりに失敗のクラス名を持ちます（4 つのクラスそれぞれの `MODEL_FAILURE_ATTRIBUTE`、たとえば `"dev.langchain4j.exception.TimeoutException"`）。監査がこれらの呼び出しを他と区別できるようにするためです。ポリシーのチェックが失敗して承認を待つ呼び出しは、承認理由「The call could not be checked automatically: the check with the model failed.」を得ます。チェックが失敗して承認者がエスカレートした呼び出しは、ポリシーの承認理由を保ちます。許可、拒否、承認、または拒否された呼び出しの `ToolCallDecidedEvent` が属性を報告し、ポリシーが承認を要求する、または承認者がエスカレートする呼び出しの `ToolCallEscalatedEvent` も同様です。

4 つすべてがあらゆる種類の AI Service で動作します。非同期、ストリーミング（`TokenStream`）、リアクティブ AI Services はモデルをブロックせずに呼び出し、モデルがそれをサポートしなければなりません（[非ブロッキング AI Services](/tutorials/non-blocking)のプロバイダーを参照）。決定モデルには `decideAsync(...)`、`ChatModelToolCallPolicy` と `ChatModelToolCallApprover` のチャットモデルには `chatAsync(...)`。サポートしないモデルでは、呼び出しを人に委ねる代わりに `AsyncNotSupportedException` で失敗します。それぞれ、ツール呼び出しのある LLM レスポンスごとに少なくとも 1 回余分にモデルへリクエストします（トリアージポリシーと承認者の両方では 2 回、`DecisionModel...` クラスの `maxToolCallsPerDecisionRequest` が呼び出しを分割するときはさらに多く）。それらのトークンはそのモデルのリスナーに報告され、`Result.tokenUsage()` には含まれません。非同期、ストリーミング、リアクティブ AI Services では、ポリシーが AI Service を呼んだスレッドとは別のスレッドで実行でき、スレッドに紐づくコンテキスト（セキュリティコンテキストなど）なしです。必要なものは `InvocationParameters` で渡してください。デフォルトのしきい値は 1 つの決定モデルで測定されました。ご自身のもので確認してください。

承認が必要な呼び出しがなければ、承認者は単独では何も変えません。承認を要求するポリシーもマークされたツールもなければ、すべての呼び出しが実行されます。チャットモデルのポリシーと承認者は、会話の画像、音声、動画、PDF ファイルを `[image 1]` のようなマーカーのみとして送ります。

### 置き換え可能なテキスト {#texts-you-can-replace}

これらのポリシーと承認者がモデルに送るすべてのテキスト、およびそれらが deny または reject した呼び出しについて AI Service の LLM が得るすべてのテキストは、ビルダーで置き換えできます。デフォルトは公開定数なので読めます。またゼロから書く代わりに拡張することもできます：

| クラス | ビルダーメソッド | 変数 | デフォルト |
|---|---|---|---|
| `DecisionModelToolCallPolicy` | `requireApprovalQuestion(...)` | `{{call}}`、`{{name}}`、`{{id}}`、`{{position}}`、`{{description}}` | `DEFAULT_REQUIRE_APPROVAL_QUESTION` |
| | `denyQuestion(...)`、`denyThreshold(...)` がある場合のみ | 同じ | `DEFAULT_DENY_QUESTION` |
| | `denyToolResultText(...)`、`denyThreshold(...)` がある場合のみ | | `DEFAULT_DENY_TOOL_RESULT_TEXT` |
| | `retrievedContentTemplate(...)` | `{{userMessage}}`、`{{documents}}` | `DEFAULT_RETRIEVED_CONTENT_TEMPLATE` |
| `DecisionModelToolCallApprover` | `approveQuestion(...)` | `{{call}}`、`{{name}}`、`{{id}}`、`{{position}}`、`{{description}}` | `DEFAULT_APPROVE_QUESTION` |
| | `rejectQuestion(...)`、`rejectThreshold(...)` がある場合のみ | 同じ | `DEFAULT_REJECT_QUESTION` |
| | `rejectToolResultText(...)`、`rejectThreshold(...)` がある場合のみ | | `DEFAULT_REJECT_TOOL_RESULT_TEXT` |
| | `retrievedContentTemplate(...)` | `{{userMessage}}`、`{{documents}}` | `DEFAULT_RETRIEVED_CONTENT_TEMPLATE` |
| `ChatModelToolCallPolicy` | `instructions(...)` | | `DEFAULT_INSTRUCTIONS` |
| | `userMessageTemplate(...)` | `{{conversation}}`、`{{toolCalls}}` | `DEFAULT_USER_MESSAGE_TEMPLATE` |
| | `toolCallTemplate(...)` | `{{number}}`、`{{name}}`、`{{description}}`、`{{arguments}}` | `DEFAULT_TOOL_CALL_TEMPLATE` |
| | `denyToolResultTemplate(...)`、`denyCalls(true)` がある場合のみ | `{{reason}}` | `DEFAULT_DENY_TOOL_RESULT_TEMPLATE` |
| | `retrievedContentTemplate(...)` | `{{userMessage}}`、`{{documents}}` | `DEFAULT_RETRIEVED_CONTENT_TEMPLATE` |
| `ChatModelToolCallApprover` | `instructions(...)` | | `DEFAULT_INSTRUCTIONS` |
| | `userMessageTemplate(...)` | `{{conversation}}`、`{{toolCalls}}` | `DEFAULT_USER_MESSAGE_TEMPLATE` |
| | `toolCallTemplate(...)` | `{{number}}`、`{{name}}`、`{{description}}`、`{{arguments}}` | `DEFAULT_TOOL_CALL_TEMPLATE` |
| | `rejectToolResultTemplate(...)`、`rejectCalls(true)` がある場合のみ | `{{reason}}` | `DEFAULT_REJECT_TOOL_RESULT_TEMPLATE` |
| | `retrievedContentTemplate(...)` | `{{userMessage}}`、`{{documents}}` | `DEFAULT_RETRIEVED_CONTENT_TEMPLATE` |

定数は行のクラスにあります。行が別のクラスを名指しする場合を除きます。「がある場合のみ」とマークされたテキストは、その設定なしでは決して使われないため構築が失敗します。各クラスのビルダーメソッドは、テキストが含まなければならない変数を Javadoc で説明します。

LLM がツール結果として得る 2 つのテキストは置き換えできません。どちらも一時停止後の稀なケース用です。「The tool was not called: it changed since the call was decided」——許可または承認された呼び出しがツール変更のため再開時に実行されないとき、および「The call was not completed: the invocation failed or was cancelled」——失敗またはキャンセルされた再開の後、結果のない各呼び出し用です。

## ポリシーか承認者か？ {#policies-or-approvers}

ポリシーと自動ツール呼び出し承認者は、異なる質問に答えます：

- **ポリシー**は「この呼び出しは実行してよいか、実行してはならないか、または承認必須か？」に答えます。ゲートです。すべての呼び出しを判断し、呼び出しを承認待ちにしたり止めたりできますが、呼び出しを承認することはできません。
- **自動ツール呼び出し承認者**は「この呼び出しを承認して、人が不要にできるか？」に答えます。人の代わりに動きます。承認が必要な呼び出しについてのみ判断し、実行させる、止める、または人に委ねることができます。

| | ツール呼び出しポリシー | 自動ツール呼び出し承認者 |
|---|---|---|
| 質問 | この呼び出しは承認が必要か？ | 人の代わりにこの呼び出しを承認できるか？ |
| 判断対象 | LLM レスポンスのすべての呼び出し（ガードレールがブロックしたものと、ツール検索自身の検索ツールの呼び出しを除く） | 承認が必要な呼び出しのみ。ポリシーがアプリケーションのみに委ねた呼び出しを除く |
| 見るもの | 判断する呼び出しを `RequestedToolCall` として | これまでの判断付きの LLM レスポンスのすべての呼び出しを `ToolCallWithStatus`（`PendingToolCall` または `DecidedToolCall`）として |
| 回答 | `allow()`、`deny(toolResultText)`、`requireApproval(reason)`、`requireApplicationApproval(reason)` | `approve()`、`reject(toolResultText)`、`escalate(reason)` |
| 人なしで呼び出しを実行できるか | 承認が不要な呼び出しのみ（マークされたツールの呼び出しではない） | はい。それが目的 |
| 呼び出しを止められるか | はい（`deny`） | はい（`reject`）。承認が必要な呼び出しのみ |
| 確信できないとき | 承認を要求 | 人へエスカレート |
| それがない場合 | マークされたツールの呼び出しのみが承認必須 | 承認が必要なすべての呼び出しがアプリケーションへ行く |
| 複数の組み合わせ | `ToolCallPolicy.strictest(...)`：最も厳しい決定が勝つため、組み合わせは厳しくなるだけ | AI Service ごとに 1 つの承認者。独自承認者でロジックを組み合わせる |

推奨：

- **シンプルに始める。** 常に承認が必要なツールをマークする（`@Tool(requiresApproval = true)`）、または `ToolCallPolicy.requireApprovalFor(...)` で名前を指定する。承認する人が尋ねられすぎる、または少なすぎるときだけ足す。
- **硬いルールはポリシーに、平易なコードで。** 「管理者だけがアカウントを削除できる」「質問ごとにウェブ検索は最大 5 回」：これらは判断ではなくルールなので、そのような呼び出しはポリシーで拒否する。ポリシーの拒否は最終的です。自動ツール呼び出し承認者も人も、呼び出しを実行させられません。
- **ポリシーで人に必要なものを決め、自動ツール呼び出し承認者で人がスキップできるものを決める。** 人に届く呼び出しが多すぎ、ほとんどが明らかに問題ないなら、ポリシーでより多くを許可するのではなく、これらの呼び出し用の承認者を追加する。ポリシーは依然としてリスクのある呼び出しをマークし、承認者は明確なケースだけを取る。
- **別のポリシーが承認を要求する呼び出しの一部を通すには、承認者を使う。** `strictest(...)` は組み合わせを厳しくするだけなので、ポリシーは `ToolCallPolicy.requireApprovalForSideEffects()` のような組み込みポリシーを緩められません。
- **自動ツール呼び出し承認者は人の名で動くため、少なくともその人と同じくらい慎重にする。** チェックできるものだけを承認する。既知の金額、既知の受取人、アプリケーションで安全なツール。それ以外はすべてエスカレートする。
- **モデルはルールの代わりにならない。** モデルは間違える、または答えに誘導されうる。モデルベースのポリシーと承認者は、硬いルールのポリシーの隣で人に尋ねる頻度を減らすために使い、代わりには決して使わない。

よくある組み合わせ：

| 組み合わせ | 誰が判断するか | 向いている用途 |
|---|---|---|
| マークされたツールのみ、または `requireApprovalFor(...)` | 人がこれらのツールのすべての呼び出しを判断 | リスクのあるツールが少なく、人が常にいる |
| コード内ルールのポリシー | ポリシーがツール、引数、ユーザー、回数で拒否または承認必須；人が残りを判断 | 書き下せるルール |
| ポリシーとコード内ルールの承認者 | ポリシーがリスクのある呼び出しをマーク；承認者が明確なケースを承認；人が残りを判断 | 承認が必要な呼び出しが多く、ほとんどが明らかに問題ない |
| `DecisionModelToolCallPolicy` または `ChatModelToolCallPolicy` | モデルが人が見るべき呼び出しを選ぶ | ツールが多く、1 つずつマークするのが粗すぎる |
| `requireApprovalForAll()` と `ChatModelToolCallApprover` | 2 つ目の LLM がすべての呼び出しをレビュー；人がエスカレートしたものを判断 | すべての呼び出しのレビュワー、人をバックアップに |
| `requireApprovalFor(...)` と `requireApplicationApprovalFor(...)`、および承認者 | 承認者が最初のツールについて判断；アプリケーションのみが他について判断 | 人以外が承認してはならないツールが少数 |
| モデルベースのポリシーとモデルベースの承認者 | 1 つのモデルがリスクのある呼び出しを選び、もう 1 つがユーザーが明確に求めたものを承認 | 人への質問を最も少なくする。間違いを許容できる場合 |

### 例 {#examples}

下記の例は、`getBalance`、`transferMoney`、`deleteAccount`、`searchWeb`、`sendEmail` という名前のツールを持つ `BankTools` クラスを使います（AI Service が持たないツールを名指しするポリシーは AI Service の構築を失敗させます）。一部の例はユーザーが誰かで判断します。アプリケーションはこれを `InvocationParameters` で、呼び出しを開始するメソッドと再開メソッドに再度渡します（[再開メソッド](#the-resume-method)を参照）：

```java
interface Assistant {

    Result<String> chat(@UserMessage String userMessage, InvocationParameters parameters);

    Result<String> resume(ToolApprovalResponse response, InvocationParameters parameters);
}
```

<details>
<summary>1. 送金の前に確認し、管理者だけがアカウントを削除できるようにする（ポリシーのみ）</summary>

両方のルールは硬いルールなので、ポリシーが判断します。ロールは呼び出しの `InvocationParameters` から来ます。アプリケーションが設定します。たとえばサインインしたユーザーから：

```java
ToolCallPolicy policy = ToolCallPolicy.forEachToolCall((call, request) -> {
    String role = request.invocationContext().invocationParameters().get("role");
    if (call.toolName().equals("deleteAccount") && !"admin".equals(role)) {
        return ToolCallPolicyDecision.deny("Only administrators can delete accounts.");
    }
    if (call.toolName().equals("transferMoney")) {
        return ToolCallPolicyDecision.requireApproval("Transfers are confirmed by the account owner");
    }
    return ToolCallPolicyDecision.allow();
});

Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .chatMemory(MessageWindowChatMemory.withMaxMessages(20))
        .tools(new BankTools())
        .toolCallPolicy(policy)
        .build();

Result<String> result = assistant.chat("Delete my account", InvocationParameters.from(Map.of("role", "customer")));
```

LLM は `deleteAccount` の結果として「Only administrators can delete accounts.」を受け取り、ユーザーに伝えられます。それについて人は尋ねられません。

</details>

<details>
<summary>2. ウェブ検索を制限し、メールの前に確認する（組み込みポリシー）</summary>

```java
ToolCallPolicy policy = ToolCallPolicy.strictest(
        ToolCallPolicy.limitCalls("searchWeb", 5),
        ToolCallPolicy.requireApprovalFor("sendEmail"));
```

1 つのユーザーメッセージの 6 回目の検索は拒否され、すべてのメールは人を待ちます。`requireApprovalFor(...)` 部分とマークされたツールがなければ、どの呼び出しも承認を待つことはなく、AI Service に再開メソッドは不要です。

</details>

<details>
<summary>3. 保存済み受取人への少額送金を尋ねずに承認する（ポリシーと承認者）</summary>

すべての送金は承認必須ですが、承認者は明確なケースを承認します。ユーザーが以前保存した受取人と、最大 100 EUR の金額です。アプリケーションは保存済み受取人を `InvocationParameters` で渡します：

```java
ToolCallApprover approver = ToolCallApprover.forEachToolCall((call, request) -> {
    Set<String> savedPayees =
            request.invocationContext().invocationParameters().getOrDefault("savedPayees", Set.of());
    Map<String, Object> arguments = call.toolArgumentsAsMap();
    boolean savedPayee = arguments.get("recipient") instanceof String recipient && savedPayees.contains(recipient);
    boolean small = arguments.get("amount") instanceof Number amount && amount.doubleValue() <= 100;
    return savedPayee && small
            ? ToolCallApproverDecision.approve()
            : ToolCallApproverDecision.escalate("A new payee, or more than 100 EUR");
});

Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .chatMemory(MessageWindowChatMemory.withMaxMessages(20))
        .tools(new BankTools())
        .toolCallPolicy(ToolCallPolicy.requireApprovalFor("transferMoney"))
        .toolCallApprover(approver)
        .build();

Result<String> result = assistant.chat(
        "Send 20 EUR to Bob", InvocationParameters.from(Map.of("savedPayees", Set.of("Bob", "Alice"))));
```

なぜこれらの送金を許可するポリシーではないのか？ `transferMoney` が `@Tool(requiresApproval = true)` でマークされている場合、ポリシーはその呼び出しを実行させられません。承認できるのは自動ツール呼び出し承認者または人だけです。また、承認者は 2 つの質問を分けます。ポリシーはどの呼び出しに承認が必要かを言い、承認者はそのうち人がスキップできるものを言います。各呼び出しの `ToolCallDecidedEvent` は誰が実行させたか（`DecidedBy.APPROVER`）を示し、監査に役立ちます。

</details>

<details>
<summary>4. 同じレスポンスの他の何かがおかしいときエスカレートする（すべての呼び出しを見る承認者）</summary>

承認者は LLM レスポンスのすべての呼び出しを見ます。承認が不要な呼び出しと、ツール入力ガードレールがブロックした呼び出しも含みます。ここでは少額送金を承認しますが、同じレスポンスの別の呼び出しをガードレールがブロックした場合は承認しません。そのようなレスポンスは文書やメールに隠された指示から来る可能性があるためです：

```java
ToolCallApprover approver = ToolCallApprover.forEachToolCall((call, request) -> {
    boolean anotherCallWasBlocked = request.toolCalls().stream()
            .anyMatch(other -> other.status() == ToolCallWithStatus.Status.BLOCKED_BY_GUARDRAIL);
    if (anotherCallWasBlocked) {
        return ToolCallApproverDecision.escalate("A guardrail blocked another call of the same response");
    }
    return call.toolArgumentsAsMap().get("amount") instanceof Number amount && amount.doubleValue() <= 50
            ? ToolCallApproverDecision.approve()
            : ToolCallApproverDecision.escalate("Transfer over 50 EUR, or of an unknown amount");
});
```

</details>

<details>
<summary>5. モデルに人が見るべき呼び出しを選ばせる（モデルベースのポリシー）</summary>

ツールが多いと、1 つずつマークするのは粗すぎます。同僚へのメール送信は問題なく、顧客への送信はそうではありません。決定モデルが、元に戻しにくい、お金を使う、他の人に届く、またはユーザーが求めていない呼び出しを選びます：

```java
Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .chatMemory(MessageWindowChatMemory.withMaxMessages(20))
        .tools(new BankTools())
        .toolCallPolicy(new DecisionModelToolCallPolicy(decisionModel))
        .build();
```

マークされたツールの呼び出しは、モデルが何と言っても依然として承認が必要です。代わりに平易な言葉で独自ルールを述べるには、`ChatModelToolCallPolicy` を使います（[上記](#your-rules-in-plain-words-chatmodeltoolcallpolicy)を参照）。

</details>

<details>
<summary>6. まず硬いルール、次にモデル（組み合わせポリシー）</summary>

モデルは、ルールがすでに判断することを決して判断してはなりません。`strictest(...)` では、ルールの拒否がモデルのすべての回答に勝ち、モデルはそれでも人が必要な呼び出しを追加できます。`strictest(...)` のすべてのポリシーがすべての呼び出しを見るため、モデルはルールが拒否する呼び出しについても尋ねられます。それらについての答えは数えられません：

```java
ToolCallPolicy adminsOnlyDelete = ToolCallPolicy.forEachToolCall((call, request) ->
        call.toolName().equals("deleteAccount")
                && !"admin".equals(request.invocationContext().invocationParameters().get("role"))
                ? ToolCallPolicyDecision.deny("Only administrators can delete accounts.")
                : ToolCallPolicyDecision.allow());

ToolCallPolicy policy = ToolCallPolicy.strictest(
        adminsOnlyDelete,
        ToolCallPolicy.limitCalls("searchWeb", 5),
        ToolCallPolicy.requireApprovalFor("transferMoney"),
        new DecisionModelToolCallPolicy(decisionModel));
```

</details>

<details>
<summary>7. 2 つ目の LLM がすべての呼び出しをレビューし、人がエスカレートしたものを判断する</summary>

```java
ToolCallApprover reviewer = ChatModelToolCallApprover.builder()
        .chatModel(reviewerModel)
        .instructions("Approve a call only when the user clearly asked for it in their last message,"
                + " with these arguments. Escalate every other call.")
        .build();

Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .chatMemory(MessageWindowChatMemory.withMaxMessages(20))
        .tools(new BankTools())
        .toolCallPolicy(ToolCallPolicy.strictest(
                ToolCallPolicy.limitCalls("searchWeb", 5),
                ToolCallPolicy.requireApprovalForAll()))
        .toolCallApprover(reviewer)
        .build();
```

`requireApprovalForAll()` はすべての呼び出しをレビュワーに送ります。上限を超えた検索を除きます。上限はモデルに尋ねずに拒否します。
レビュワーは承認またはエスカレートのみです。自ら拒否するのは `rejectCalls(true)` の場合のみです。

</details>

<details>
<summary>8. モデルがリスクのある呼び出しを選び、ルールが明確なものを承認する（モデルベースのポリシーと承認者）</summary>

ルールベースの承認者はコストがかからず予測可能です。モデルがフラグを立てた呼び出しから明確なケースを外せます：

```java
Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .chatMemory(MessageWindowChatMemory.withMaxMessages(20))
        .tools(new BankTools())
        .toolCallPolicy(new DecisionModelToolCallPolicy(decisionModel))
        .toolCallApprover(ToolCallApprover.forEachToolCall((call, request) ->
                call.toolName().equals("transferMoney")
                        && call.toolArgumentsAsMap().get("amount") instanceof Number amount
                        && amount.doubleValue() <= 10
                        ? ToolCallApproverDecision.approve()
                        : ToolCallApproverDecision.escalate()))
        .build();
```

モデルにも承認させるには、`DecisionModelToolCallApprover` を使います（[上記](#approving-on-behalf-of-a-person-decisionmodeltoolcallapprover)を参照）。

</details>

<details>
<summary>9. MCP ツール：副作用ポリシーが抑える既知の安全なツールを承認する</summary>

`ToolCallPolicy.requireApprovalForSideEffects()` は、サーバーが読み取り専用、または非破壊かつクローズドワールドとマークしないすべての MCP ツール、およびクライアントがヒントを信頼しないサーバーのすべてのツールについて承認を要求します（[ツールヒント](#approval-by-what-a-tool-does-tool-hints)を参照）。これらのツールの 1 つがアプリケーションで安全だとわかっている場合、たとえば下書きを作るだけのツールなら、承認者でその呼び出しを承認します。第 2 のポリシーはこれをできません。`strictest(...)` は決定を厳しくするだけだからです：

```java
Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .chatMemory(MessageWindowChatMemory.withMaxMessages(20))
        .toolProvider(mcpToolProvider)
        .toolCallPolicy(ToolCallPolicy.requireApprovalForSideEffects())
        .toolCallApprover(ToolCallApprover.forEachToolCall((call, request) ->
                call.toolName().equals("create_draft")
                        ? ToolCallApproverDecision.approve()
                        : ToolCallApproverDecision.escalate()))
        .build();
```

ツールプロバイダーのツール名は AI Service 構築時にチェックされないため、サーバーのツールと名前を照合してください。

</details>

<details>
<summary>10. 人がいない：一時停止する代わりに拒否する（たとえばバックグラウンドジョブ）</summary>

同じ AI Service が、人が承認するチャットと、誰もいないバックグラウンドジョブの両方に仕えられます。人がいないときに承認が必要な呼び出しを拒否する自動ツール呼び出し承認者が、ジョブの一時停止を防ぎます：

```java
ToolCallApprover approver = ToolCallApprover.forEachToolCall((call, request) -> {
    boolean personAvailable =
            request.invocationContext().invocationParameters().getOrDefault("personAvailable", true);
    return personAvailable
            ? ToolCallApproverDecision.escalate()
            : ToolCallApproverDecision.reject("This call needs the approval of a person, and no person is available.");
});

Result<String> result = assistant.chat(
        "Pay the open invoices", InvocationParameters.from(Map.of("personAvailable", false)));
```

LLM は拒否された各呼び出しのツール結果テキストを受け取り、できなかったことを報告できます。AI Service は人付きの呼び出しのため、依然として再開メソッドが必要です。

</details>

## ストリーミングおよび非同期 AI Services {#streaming-and-asynchronous-ai-services}

あらゆる種類の AI Service が一時停止できます。

**`CompletableFuture`**：future は `toolApprovalRequest()` を持つ `Result` で完了します：

```java
interface AsyncAssistant {

    CompletableFuture<Result<String>> chat(String userMessage);

    CompletableFuture<Result<String>> resume(ToolApprovalResponse response);
}
```

**`TokenStream`**：`onToolApprovalRequested(...)` を登録します。呼び出しが一時停止すると、`onCompleteResponse(...)` の代わりに呼ばれます。呼び出しが一時停止できる場合（承認を要求できるポリシー、自動ツール呼び出し承認者、または承認が必要なツール）は必須です。それがないと `start()` は `IllegalConfigurationException` をスローします。一時停止チェックの失敗（たとえば呼び出しが承認を待っている間の新しいメッセージ）は、ストリーム開始時に他のストリーム失敗と同様に `onError(...)` に届きます。`ignoreErrors()` では、代わりに `start()` が `ToolApprovalStateException` をスローし、メッセージが痕跡なく失われないようにします：

```java
interface StreamingAssistant {

    TokenStream chat(String userMessage);

    TokenStream resume(ToolApprovalResponse response);
}

StreamingAssistant streamingAssistant = AiServices.builder(StreamingAssistant.class)
        .streamingChatModel(streamingChatModel)
        .chatMemory(MessageWindowChatMemory.withMaxMessages(20))
        .tools(new BankTools())
        .toolCallPolicy(ToolCallPolicy.requireApprovalFor("transferMoney"))
        .build();

void stream(TokenStream tokenStream) {
    tokenStream
            .onPartialResponse(System.out::print)
            .onToolApprovalRequested(request -> showToTheUser(request.toJson()))
            .onCompleteResponse(answer -> {})
            .onError(Throwable::printStackTrace)
            .start();
}

stream(streamingAssistant.chat("Send 50 EUR to Bob"));

// later, when the user answered, for example in another HTTP request
ToolApprovalRequest request = ToolApprovalRequest.fromJson(json);
stream(streamingAssistant.resume(request.approveAll()));
```

`showToTheUser(...)` は独自のユーザーインターフェースを表します。コールバック内でユーザーを待たないでください。リクエストを渡し、回答が来たら再開します。同じ `stream(...)` メソッドがすべての一時停止を扱います。再開された呼び出しのものも含みます。

一時停止は `onToolApprovalRequested(...)` が呼ばれる前にチャットメモリに格納されます。コールバックが例外をスローすると、例外は `onError(...)` へ行きます（`ignoreErrors()` ではログに記録されます）。`onCompleteResponse(...)` は呼ばれません。その LLM レスポンスのどの呼び出しも実行されておらず、一時停止は残ります。呼び出しは依然として再開できます。

再開されたストリームは開始時に承認および許可された呼び出しを実行し、`start()` を呼ぶスレッド上で行います。`start()` はそれらが実行され結果がチャットメモリに格納された後にのみ返ります。そのため再開されたストリームの `start()` はブロックしてよいスレッドから呼んでください。`executeToolsConcurrently(...)` では、呼び出しはエグゼキュータのスレッドで実行され、`start()` はそれらを待ちません。ブロックしてはならないコードでは、リアクティブメソッドで再開します（下記参照）。

**リアクティブ**（`Flow.Publisher<AiServiceStreamingEvent>`）：一時停止したストリームは `FinalResponseEvent` の代わりに `ToolApprovalRequestedEvent` で終わります。その `toolApprovalRequest()` がリクエストを保持します。その後パブリッシャーは完了します（`onComplete()`）。パブリッシャーを返す再開メソッドは、購読するスレッドをブロックせずに承認された呼び出しを実行します。

<details>
<summary>完全な例：リアクティブアプリケーション</summary>

このアプリケーションは回答をストリームし、各一時停止の後に再開し、スレッドをブロックしません：

- `stream(...)` は 1 回の呼び出しのイベントを購読します。その future はパブリッシャーが完了したときに完了します。一時停止した場合は `ToolApprovalRequestedEvent` のリクエストで、LLM が回答した場合は `null` で。
- `converse(...)` はユーザーの回答で呼び出しを再開し、一時停止する限り続けます。
- `askTheUser(...)` はユーザーインターフェースを表します。future を返し、ユーザーが回答したときに完了します。

API キーなしで実行するため、`langchain4j-test` モジュールの `MockStreamingChatModel` を使い（[テスト](#testing)を参照）、LLM を演じます。ご自身のストリーミングチャットモデルに置き換えてください。

```java
import dev.langchain4j.agent.tool.P;
import dev.langchain4j.agent.tool.Tool;
import dev.langchain4j.memory.chat.MessageWindowChatMemory;
import dev.langchain4j.model.chat.StreamingChatModel;
import dev.langchain4j.service.AiServiceStreamingEvent;
import dev.langchain4j.service.AiServiceStreamingEvent.PartialResponseEvent;
import dev.langchain4j.service.AiServiceStreamingEvent.ToolApprovalRequestedEvent;
import dev.langchain4j.service.AiServices;
import dev.langchain4j.service.tool.policy.PendingToolCall;
import dev.langchain4j.service.tool.policy.ToolApprovalDecision;
import dev.langchain4j.service.tool.policy.ToolApprovalRequest;
import dev.langchain4j.service.tool.policy.ToolApprovalResponse;
import dev.langchain4j.test.mock.MockStreamingChatModel;
import java.util.Map;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.Flow;

public class ReactiveApprovalExample {

    interface Assistant {

        Flow.Publisher<AiServiceStreamingEvent> chat(String userMessage);

        Flow.Publisher<AiServiceStreamingEvent> resume(ToolApprovalResponse response);
    }

    static class BankTools {

        @Tool("Returns the balance of the account")
        String getBalance() {
            return "1,250 EUR";
        }

        @Tool(description = "Transfers money to another account", requiresApproval = true)
        String transferMoney(@P(name = "recipient", value = "the recipient") String recipient,
                             @P(name = "amount", value = "the amount in EUR") int amount) {
            return "Transferred " + amount + " EUR to " + recipient;
        }
    }

    // Prints the answer as it streams. The future completes when the stream completes: with the request when the
    // invocation suspended, or with null when the LLM answered.
    static CompletableFuture<ToolApprovalRequest> stream(Flow.Publisher<AiServiceStreamingEvent> events) {
        CompletableFuture<ToolApprovalRequest> ended = new CompletableFuture<>();
        events.subscribe(new Flow.Subscriber<>() {

            private ToolApprovalRequest approvalRequest;

            @Override
            public void onSubscribe(Flow.Subscription subscription) {
                subscription.request(Long.MAX_VALUE);
            }

            @Override
            public void onNext(AiServiceStreamingEvent event) {
                if (event instanceof PartialResponseEvent partial) {
                    System.out.print(partial.partialResponse().text());
                } else if (event instanceof ToolApprovalRequestedEvent suspended) {
                    // the last event of a suspended stream, instead of a FinalResponseEvent
                    approvalRequest = suspended.toolApprovalRequest();
                }
            }

            @Override
            public void onError(Throwable error) {
                ended.completeExceptionally(error);
            }

            @Override
            public void onComplete() {
                ended.complete(approvalRequest);
            }
        });
        return ended;
    }

    // Streams the invocation, and resumes it after each suspension, without blocking a thread
    static CompletableFuture<Void> converse(Assistant assistant, Flow.Publisher<AiServiceStreamingEvent> events) {
        return stream(events).thenCompose(request -> request == null
                ? CompletableFuture.completedFuture(null)
                : askTheUser(request).thenCompose(response -> converse(assistant, assistant.resume(response))));
    }

    // stands for your user interface: it completes when the user answered, which can take a while
    static CompletableFuture<ToolApprovalResponse> askTheUser(ToolApprovalRequest request) {
        for (PendingToolCall call : request.pendingToolCalls()) {
            System.out.println("Approve " + call.toolName() + " " + call.toolArguments() + "? yes");
        }
        return CompletableFuture.completedFuture(request.decide(call -> ToolApprovalDecision.approve()));
    }

    public static void main(String[] args) {
        // plays the LLM, so that the example runs without an API key: use your own streaming chat model instead
        StreamingChatModel streamingChatModel = MockStreamingChatModel.thatCallsTool(
                        "transferMoney", Map.of("recipient", "Bob", "amount", 50))
                .thenResponds("Done: 50 EUR went to Bob.");

        Assistant assistant = AiServices.builder(Assistant.class)
                .streamingChatModel(streamingChatModel)
                .chatMemory(MessageWindowChatMemory.withMaxMessages(20))
                .tools(new BankTools())
                .build();

        converse(assistant, assistant.chat("Send 50 EUR to Bob")).join(); // join() only to end this demo
        System.out.println();
    }
}
```

</details>

## Web アプリケーションにおけるツール承認 {#tool-approval-in-a-web-application}

Web アプリケーションでは、ユーザーは HTTP リクエストを通じて AI Service と話し、承認には数分または数日かかることがあります。ツール承認は、任意の Web フレームワークでこれに適合します：

- **HTTP リクエストは保持されません。** 呼び出しがアプリケーションによる承認を必要とする場合、呼び出しは直ちに終了し、結果に `toolApprovalRequest()` があります。HTTP リクエストにはすぐに答えてください。たとえばステータス「approval required」と承認対象の呼び出し、または `toolApprovalRequest().toJson()` としてのリクエスト全体です。一時停止はスレッドや HTTP セッションではなく、[チャットメモリ](#the-suspended-state-is-kept-in-the-chat-memory)に保持されます。
- **ユーザーが承認する**：クライアントが呼び出しを示し、決定付きの 2 つ目の HTTP リクエストを送ります。アプリケーションは再開メソッドを呼び、そのリクエストへのレスポンスが最終回答、または次の承認リクエストを運びます。
- **他の誰かが承認する**、たとえばマネージャーや管理者：そのユーザーインターフェースが決定を送り、アプリケーションが呼び出しを再開します。回答はその後、会話のチャットメモリに格納されます。LangChain4j はそれをユーザーのクライアントに届けません。クライアントは会話のポーリング、サーバー送信イベントまたは WebSocket、あるいは次回チャットを開いたときに得ます。
- **サーバー送信イベントでのストリーミング**：呼び出しが一時停止したら（`onToolApprovalRequested(...)`、または `ToolApprovalRequestedEvent`）、「approval required」イベントを送りストリームを終了します。決定付きの HTTP リクエストが新しいストリームを開始し、再開された呼び出しの回答を運びます。
- **呼び出しが承認を待っている間の新しいメッセージ**は `ToolApprovalStateException` で失敗します。回答せずに進むには、まず `request.rejectAll("...")` で再開します（[上記](#the-suspended-state-is-kept-in-the-chat-memory)を参照）。

たとえば、会話ごとに 1 つのチャットメモリを保持する AI Service では：

```java
interface Assistant {

    Result<String> chat(@MemoryId String conversationId, @UserMessage String message);

    Result<String> resume(@MemoryId String conversationId, ToolApprovalResponse response);
}

class ChatController {

    record Reply(String status, String answer, String approvalRequest) {}

    private final Assistant assistant;

    ChatController(Assistant assistant) {
        this.assistant = assistant;
    }

    // called for: POST /conversations/{conversationId}/messages
    Reply chat(String conversationId, String message) {
        return reply(assistant.chat(conversationId, message));
    }

    // called for: POST /conversations/{conversationId}/approvals
    // with the approval request it got, and one decision per call to approve, in the same order
    Reply approve(String conversationId, String approvalRequest, List<Boolean> decisions) {
        ToolApprovalRequest request = ToolApprovalRequest.fromJson(approvalRequest);
        Iterator<Boolean> approved = decisions.iterator();
        ToolApprovalResponse response = request.decide(call -> approved.next()
                ? ToolApprovalDecision.approve()
                : ToolApprovalDecision.reject("The user did not approve this call."));
        return reply(assistant.resume(conversationId, response));
    }

    private static Reply reply(Result<String> result) {
        ToolApprovalRequest request = result.toolApprovalRequest();
        return request == null
                ? new Reply("answered", result.content(), null)
                : new Reply("approval required", null, request.toJson());
    }
}
```

各会話には独自のチャットメモリが必要なので、メモリ ID ごとに 1 つのチャットメモリを作る `chatMemoryProvider(...)` で AI Service を構築します：

```java
Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .chatMemoryProvider(conversationId -> MessageWindowChatMemory.builder()
                .id(conversationId)
                .maxMessages(20)
                .chatMemoryStore(chatMemoryStore)
                .build())
        .tools(new BankTools())
        .toolCallPolicy(ToolCallPolicy.requireApprovalFor("transferMoney"))
        .build();
```

`chatMemoryStore` は[永続チャットメモリストア](/tutorials/chat-memory#persistence)です。単一の `chatMemory(...)` では、すべての会話が 1 つのチャットメモリを共有します。1 つの一時停止した会話がすべてのユーザーのメッセージをブロックします。

クライアントは `approvalRequest` の呼び出しを示し、決定とともに送り返します。承認対象の呼び出しが 1 つのリクエストは次のようになります（ここでは整形；`toJson()` は 1 行で書きます）：

```json
{
  "version": 1,
  "suspendedMethodKey": "com.example.Assistant#chat(java.lang.String,java.lang.String)",
  "suspensionId": "1d8e5c0a-8f3b-4a52-9c1e-0b6f2d7a4e93",
  "toolCalls": [
    {
      "toolExecutionRequest": {
        "id": "call_1",
        "name": "getBalance",
        "arguments": "{}"
      },
      "status": "ALLOWED",
      "toolSource": "local:com.example.BankTools#getBalance()"
    },
    {
      "toolExecutionRequest": {
        "id": "call_2",
        "name": "transferMoney",
        "arguments": "{\"recipient\":\"Bob\",\"amount\":50}"
      },
      "status": "APPROVAL_REQUIRED",
      "approvalRequiredReason": "Moves money to another account.",
      "toolSource": "local:com.example.BankTools#transferMoney(java.lang.String,int)"
    }
  ]
}
```

クライアントはこれらのフィールドを読んでよく、LangChain4j の後のバージョンでも名前、型、意味を保ちます。呼び出しのフィールドは Java アクセサの名前を持ちます（`toolExecutionRequest().name()` は `toolExecutionRequest.name`）：

- `version`：形式のバージョン、数値。
- `toolCalls`：LLM レスポンスのすべてのツール呼び出し。LLM の順序どおり。承認が不要なものも含む。
  - `toolExecutionRequest`：LLM が送ったとおりの呼び出し：
    - `id`：LLM が呼び出しに与えた ID。ない場合は省略。
    - `name`：ツールの名前。
    - `arguments`：呼び出しの引数を JSON 文字列として（ツール入力ガードレールが残したもの）。呼び出しにない場合は省略。
  - `status`：呼び出しが再開されたときに何が起きるか。Java の `status()` と同じ値：`APPROVAL_REQUIRED`（ユーザーが判断）、`ALLOWED`（実行される）、`APPROVED`（自動ツール呼び出し承認者が人に代わって承認、実行される）、`DENIED`（ポリシーが拒否、実行されない）、`REJECTED`（自動ツール呼び出し承認者が人に代わって拒否、実行されない）、または `BLOCKED_BY_GUARDRAIL`（ツール入力ガードレールがブロック、実行されない）。少なくとも `APPROVAL_REQUIRED` の呼び出しをユーザーに示してください。
  - `approvalRequiredReason`：ポリシーが理由を与えた場合、なぜ承認が必要か。そうでなければ省略。

他のフィールドは LangChain4j 専用で後のバージョンで変わりうるため、読まないでください。受け取ったとおりの文字列を、すべてのフィールドとともに送り返してください。`suspendedMethodKey`、`suspensionId`、`toolSource`、`approvalRequiredReason`、および各呼び出しの `id`、`name`、`arguments` も含めます。フィールドが変更されたリクエストは失敗します。`ToolApprovalRequest.fromJson(...)` が `IllegalArgumentException` をスローするか、再開が `ToolApprovalStateException` をスローします。後のバージョンの LangChain4j は以前のものが書いたリクエストを読むため、リクエストはアップグレードを生き延びます。

:::caution
リクエストを HTTP レスポンスに入れるときは、`toJson()` が返す文字列として入れ、`ToolApprovalRequest.fromJson(String)` で読んでください。`ToolApprovalRequest` オブジェクト自体を返したり、独自の JSON マッパー（Web フレームワークの Jackson `ObjectMapper` など）でシリアライズしたりしないでください。マッパーは書くプロパティを見つけられず、クライアントは `{}` を得ます。
:::

`ToolApprovalRequest.fromJson(...)` は、文字列が有効なリクエストでない場合（たとえば切られた、または編集された場合）に `IllegalArgumentException` をスローします。そのような HTTP リクエストにはクライアントエラー、たとえば 400 (Bad Request) で答えてください。呼び出しが再開されると、AI Service はリクエストをチャットメモリ内の一時停止した呼び出しと照合するため、変更されたリクエストは `ToolApprovalStateException` で失敗し、すでに回答済みのリクエストも同様です。たとえば 409 (Conflict) で答えてください。他の HTTP リクエストと同様、呼び出し元が会話にアクセスでき、その呼び出しを承認できることを確認してください。アプリケーションの複数インスタンスがある場合は[永続チャットメモリストア](/tutorials/chat-memory#persistence)を使い、どのインスタンスでも再開できるようにします。1 つの会話の再開が一度に 1 つのインスタンスに行くようにしてください。会話 ID でルーティングし、HTTP セッションではなく、またはロックを使います。そうでなければ、2 つのインスタンスが同じ承認された呼び出しを 2 回実行できます。

<details>
<summary>完全な例：Web アプリケーション</summary>

この例はツール承認付きチャットのサーバー側を示します。`ChatController` のメソッドは、Web フレームワークが呼ぶ 2 つの HTTP リクエストのハンドラーを表します。`HttpResponse` はその HTTP レスポンスを表します：

- `POST /messages` はユーザーのメッセージを送ります。レスポンスは回答、またはステータス「approval required」と承認対象の呼び出し（`callsToApprove`、ユーザーに示す）および送り返すリクエスト（`approvalRequest`、`toJson()` の文字列）を持ちます。
- `POST /approvals` は承認リクエストを変更せずに送り返し、承認対象の各呼び出しについて同じ順序で 1 つの決定を付けます。レスポンスは回答、または次の承認対象の呼び出しを持ちます。

各ユーザーは独自のチャットメモリを持ちます。AI Service メソッドはユーザー ID を `@MemoryId` として取り、`chatMemoryProvider(...)` がユーザーごとに 1 つのチャットメモリを作り、`ChatMemoryStore` に保持します。ユーザー ID はリクエスト本体からではなくログインセッションから来るため、ユーザーは自分の会話の呼び出しにだけ答えられます。

ハンドラーは失敗を HTTP ステータスコードに変えます：

- `ToolApprovalRequest.fromJson(...)` が読めない承認リクエストは 400 (Bad Request)。
- `ToolApprovalStateException` で失敗する再開は 409 (Conflict)：リクエストはすでに回答済み（たとえばダブルクリックの後）、変更された、または別のユーザーのもの。
- 呼び出しが承認を待っている間の新しいメッセージも `ToolApprovalStateException` で失敗し、種類は `CALLS_WAIT_FOR_APPROVAL`。レスポンスは待機中の呼び出し（`toolApprovalRequest()`）を再び示し、ユーザーが先に答えるようにします。

`main` メソッドはクライアントを演じます。2 つのリクエストの間に、アプリケーション再起動後のように新しい AI Service を作ります。一時停止はチャットメモリストアにあるため、新しい AI Service が再開します。`JsonChatMemoryStore` は[永続チャットメモリストア](/tutorials/chat-memory#persistence)を表します。データベース内のストアと同様に、メッセージを JSON として保持します。API キーなしで例を実行するため、`langchain4j-test` モジュールの `MockChatModel` を使い（[テスト](#testing)を参照）、LLM を演じます。ご自身のチャットモデルに置き換えてください。

```java
import dev.langchain4j.agent.tool.P;
import dev.langchain4j.agent.tool.Tool;
import dev.langchain4j.data.message.ChatMessage;
import dev.langchain4j.data.message.ChatMessageDeserializer;
import dev.langchain4j.data.message.ChatMessageSerializer;
import dev.langchain4j.memory.chat.MessageWindowChatMemory;
import dev.langchain4j.model.chat.ChatModel;
import dev.langchain4j.service.AiServices;
import dev.langchain4j.service.MemoryId;
import dev.langchain4j.service.Result;
import dev.langchain4j.service.UserMessage;
import dev.langchain4j.service.tool.policy.PendingToolCall;
import dev.langchain4j.service.tool.policy.ToolApprovalDecision;
import dev.langchain4j.service.tool.policy.ToolApprovalRequest;
import dev.langchain4j.service.tool.policy.ToolApprovalResponse;
import dev.langchain4j.service.tool.policy.ToolApprovalStateException;
import dev.langchain4j.store.memory.chat.ChatMemoryStore;
import dev.langchain4j.test.mock.MockChatModel;
import java.util.Iterator;
import java.util.List;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class WebApprovalExample {

    interface Assistant {

        Result<String> chat(@MemoryId String userId, @UserMessage String message);

        Result<String> resume(@MemoryId String userId, ToolApprovalResponse response);
    }

    static class BankTools {

        @Tool("Returns the balance of the account")
        String getBalance() {
            return "1,250 EUR";
        }

        @Tool(description = "Transfers money to another account", requiresApproval = true)
        String transferMoney(@P(name = "recipient", value = "the recipient") String recipient,
                             @P(name = "amount", value = "the amount in EUR") int amount) {
            return "Transferred " + amount + " EUR to " + recipient;
        }
    }

    // stands for your database: it keeps each chat memory as JSON, as a persistent store does
    static class JsonChatMemoryStore implements ChatMemoryStore {

        private final Map<Object, String> rows = new ConcurrentHashMap<>();

        @Override
        public List<ChatMessage> getMessages(Object memoryId) {
            String json = rows.get(memoryId);
            return json == null ? List.of() : ChatMessageDeserializer.messagesFromJson(json);
        }

        @Override
        public void updateMessages(Object memoryId, List<ChatMessage> messages) {
            rows.put(memoryId, ChatMessageSerializer.messagesToJson(messages));
        }

        @Override
        public void deleteMessages(Object memoryId) {
            rows.remove(memoryId);
        }
    }

    // the body of an HTTP response, which your web framework writes as JSON
    record ChatReply(String status, String answer, List<CallToApprove> callsToApprove, String approvalRequest) {}

    record CallToApprove(String tool, String arguments, String reason) {}

    record HttpResponse(int status, ChatReply body) {}

    static class ChatController {

        private final Assistant assistant;

        ChatController(Assistant assistant) {
            this.assistant = assistant;
        }

        // POST /messages, with the message in the body.
        // The user id comes from the login session, never from the request body.
        HttpResponse postMessage(String userId, String message) {
            try {
                return reply(assistant.chat(userId, message));
            } catch (ToolApprovalStateException e) {
                if (e.kind() != ToolApprovalStateException.Kind.CALLS_WAIT_FOR_APPROVAL) {
                    return error(409, "The conversation cannot go on now. Try again later.");
                }
                // calls of this user still wait for approval: show them again
                return new HttpResponse(409, approvalRequired(e.toolApprovalRequest()));
            }
        }

        // POST /approvals, with the approval request as the client got it, and one decision for each call to approve
        HttpResponse postApproval(String userId, String approvalRequest, List<Boolean> decisions) {
            ToolApprovalRequest request;
            try {
                request = ToolApprovalRequest.fromJson(approvalRequest);
            } catch (IllegalArgumentException e) {
                return error(400, "The approval request is not valid.");
            }
            if (decisions.size() != request.pendingToolCalls().size()) {
                return error(400, "Send one decision for each call to approve.");
            }
            Iterator<Boolean> approved = decisions.iterator();
            ToolApprovalResponse response = request.decide(call -> approved.next()
                    ? ToolApprovalDecision.approve()
                    : ToolApprovalDecision.reject("The user did not approve this call."));
            try {
                return reply(assistant.resume(userId, response));
            } catch (ToolApprovalStateException e) {
                // already answered (for example a double click), changed, or not a request of this user
                return error(409, "This approval is no longer valid. Reload the conversation.");
            }
        }

        private static HttpResponse reply(Result<String> result) {
            ToolApprovalRequest request = result.toolApprovalRequest();
            return request == null
                    ? new HttpResponse(200, new ChatReply("answered", result.content(), List.of(), null))
                    : new HttpResponse(200, approvalRequired(request));
        }

        private static ChatReply approvalRequired(ToolApprovalRequest request) {
            List<CallToApprove> calls = request.pendingToolCalls().stream()
                    .map(WebApprovalExample::toCallToApprove)
                    .toList();
            return new ChatReply("approval required", null, calls, request.toJson());
        }

        private static HttpResponse error(int status, String message) {
            return new HttpResponse(status, new ChatReply("error", message, List.of(), null));
        }
    }

    static CallToApprove toCallToApprove(PendingToolCall call) {
        return new CallToApprove(call.toolName(), call.toolArguments(), call.approvalRequiredReason());
    }

    static Assistant createAssistant(ChatModel chatModel, ChatMemoryStore chatMemoryStore) {
        return AiServices.builder(Assistant.class)
                .chatModel(chatModel)
                .chatMemoryProvider(userId -> MessageWindowChatMemory.builder()
                        .id(userId)
                        .maxMessages(20)
                        .chatMemoryStore(chatMemoryStore)
                        .build())
                .tools(new BankTools())
                .build();
    }

    public static void main(String[] args) {
        // plays the LLM, so that the example runs without an API key: use your own chat model instead
        ChatModel chatModel = MockChatModel.thatCallsTool("transferMoney", Map.of("recipient", "Bob", "amount", 50))
                .thenResponds("Done: 50 EUR went to Bob.");
        ChatMemoryStore chatMemoryStore = new JsonChatMemoryStore();

        // HTTP request 1: the user asks for a transfer
        ChatController controller = new ChatController(createAssistant(chatModel, chatMemoryStore));
        HttpResponse first = controller.postMessage("alice", "Send 50 EUR to Bob");
        System.out.println(first);

        // a new message while the transfer waits for approval: 409, with the calls to approve again
        System.out.println(controller.postMessage("alice", "What is my balance?"));

        // the application restarts: a new AI Service, the same chat memory store

        // HTTP request 2: the user approved; the client sends back the approval request unchanged
        ChatController restarted = new ChatController(createAssistant(chatModel, chatMemoryStore));
        // another user who got hold of the request cannot answer it: 409
        System.out.println(restarted.postApproval("mallory", first.body().approvalRequest(), List.of(true)));
        HttpResponse second = restarted.postApproval("alice", first.body().approvalRequest(), List.of(true));
        System.out.println(second);

        // the same approval again, for example after a double click: 409
        HttpResponse again = restarted.postApproval("alice", first.body().approvalRequest(), List.of(true));
        System.out.println(again);
    }
}
```

5 つの HTTP レスポンスを出力します。「approval required」(200)、新しいメッセージ用に同じ呼び出し再び (409)、他のユーザーのコンフリクト (409)、回答 (200)、2 回目の承認のコンフリクト (409)。

</details>

## 要件と制限 {#requirements-and-limitations}

- チャットメモリが必須で、取得コンテンツ（[RAG](/tutorials/rag)）はそこに格納されなければなりません（デフォルト）。`storeRetrievedContentInChatMemory(false)` では AI Service の構築が失敗します。
- AI Service が実装するすべてのメソッドは、一時停止を運べる型を返さなければなりません。`Result<T>`、`CompletableFuture<Result<T>>`（または `CompletionStage<Result<T>>`）、`TokenStream`、または `AiServiceStreamingEvent` のパブリッシャー。アダプター経由も含みます（たとえば Reactor の `Mono<Result<T>>` と `Flux<AiServiceStreamingEvent>`）。たとえば `String` を返すメソッドは、AI Service 構築時に失敗します。デフォルトおよび static メソッド、ならびに `ChatMemoryAccess` のメソッドは AI Service が実装せず、チェックされません。
- AI Service には[再開メソッド](#the-resume-method)も必要です。一時停止できる各メソッドには、同じコンテンツ型を返す再開メソッドが必要です。どのモードでも可（たとえば `Result<String>` と `TokenStream` では `String`）。メソッドが `@MemoryId` パラメータを持つ場合、再開メソッドも持つ必要があります。各再開メソッドは、一時停止できる少なくとも 1 つのメソッドのコンテンツ型を返さなければならず、一時停止できるすべてのメソッドが `@MemoryId` を持つ場合は `@MemoryId` パラメータが必要です。そうでなければ構築が失敗します。`TokenStream` またはパブリッシャーを返す再開メソッドにはストリーミングチャットモデルが必要で、他の再開メソッドにはチャットモデルが必要です。
- チャットメモリごとに、一度に 1 つの LLM レスポンスだけが承認を待てます。そのチャットメモリに書き込むすべての AI Service もツール承認を持たなければなりません。持たないものは一時停止をチェックしないため、新しいメッセージが一時停止した呼び出しの後に格納されます。そのような AI Service には独自のメモリ ID を与えてください。
- 一時停止したラウンドは 1 回だけ再開できます。再開が始まると、いずれかの呼び出しが実行される前に一時停止がチャットメモリから削除されるため、2 回目の再開（最初の再開中の失敗やクラッシュの後も含む）は呼び出しを再実行する代わりに `ToolApprovalStateException` で失敗します。同じ一時停止の 2 つの再開が同時に来る場合は 1 つの JVM 内で区別されます。アプリケーションの複数インスタンスについては[上記](#the-suspended-state-is-kept-in-the-chat-memory)を参照。決して完了しないストア呼び出しは一時停止をクレームしたままにします。チャットメモリストアにタイムアウトを設定してください。
- 独自のチャットメモリは、`set(...)` で 1 回の書き込みでメッセージを格納しなければなりません（LangChain4j の `ChatMemory` 実装はそうします）。再開はそれで一時停止を削除します。`set(...)` が返るときに書き込みがコミットされていなければなりません。後でコミットする、またはロールバックする周囲のトランザクション内のストアは、一時停止を再び再開可能にします。
- 再開の `Result.tokenUsage()` は再開の LLM レスポンスのみを報告します。一時停止前の使用量は、一時停止した呼び出しの結果にあります。
- 新しいバージョンの LangChain4j が書いた一時停止は、古いものが読めない場合があります。たとえばローリングアップグレード中やロールバック後。古いバージョンは再開を失敗させ、一時停止した LLM レスポンスがチャットメモリから削除されると会話は続きます。
- `maxToolCallingRoundTrips` は各呼び出しのラウンドを数えます。再開された呼び出しは数え直しを始めます。
- [補償](/tutorials/tools#compensating-tool-actions)（`compensateOnToolErrors`）は失敗した呼び出しの呼び出しをロールバックします。一時停止前の以前の呼び出しで実行された呼び出しはロールバックされません。
- [出力ガードレール](/tutorials/guardrails)が LLM をリプロンプトし、LLM が承認必須のツールを呼び出し、自動ツール呼び出し承認者がその呼び出しを承認も拒否もしない場合、呼び出しは `UnsupportedFeatureException` で失敗します。リプロンプトは一時停止できません。
- [ツールプロバイダー](/tutorials/tools#specifying-tools-dynamically)のツールも、`AiServiceTool.builder().requiresApproval(true)` でマークできます。そのようなツールは AI Service 実行時にしかわからないため、構築時には見えません。AI Service は一時停止する呼び出し向けに構築され、構築時に上記の要件をチェックします。次の少なくとも 1 つが真の場合のみです：
  - 承認を要求できるツール呼び出しポリシーがある：`canRequireApproval()` が `true` を返す。`forEachToolCall(...)` と、`limitCalls(...)` を除くすべての組み込みポリシーと同様（`strictest(...)` はポリシーの 1 つができるときにできる）；
  - 自動ツール呼び出し承認者がある；
  - 独自のツール（ツールプロバイダーからではない）の 1 つが承認を必要とする。

  これらがどれもなければ AI Service は構築されますが、ツールプロバイダーが承認を必要とするツールを与えるとすぐに、LLM が呼ばれる前に `IllegalConfigurationException` で失敗します。「The tool '...' requires approval, but the AI Service has no tool call policy that can require approval...」。そのためポリシーを設定してください。ツール名がわかっているときは名指しします：`ToolCallPolicy.requireApprovalFor("sendEmail")`（ツールプロバイダーがある場合、名前は AI Service 構築時にチェックされません）。名前が実行時にしかわからないときは、すべての呼び出しを許可するポリシーを設定します：

  ```java
  .toolProvider(toolProvider)
  .toolCallPolicy(ToolCallPolicy.forEachToolCall((call, request) -> ToolCallPolicyDecision.allow()))
  ```

  承認を要求できるため、AI Service は一時停止する呼び出し向けに構築されます。すべての呼び出しを許可しますが、`requiresApproval(true)` でマークされたツールの呼び出しは依然として承認必須です。ポリシーの許可はマークを外しません。
- `langchain4j-agentic` で構築されたエージェントはツール承認をサポートしません。承認が必要な `@Tool` メソッドを持つエージェントは構築時に失敗し、ツールプロバイダーが承認が必要なツールを与えるエージェントは呼び出し時に `IllegalConfigurationException` で失敗します。
- Spring Boot では、スターターのバージョン `1.26.0-beta36` 以降、`EXPLICIT` 配線モードで、ツール呼び出しポリシーを `@AiService(..., toolCallPolicy = "<beanName>")` で、ツール呼び出し承認者を `@AiService(..., toolCallApprover = "<beanName>")` で配線します（[Spring Boot 統合](/tutorials/spring-boot-integration#approving-tool-calls)を参照）。`AUTOMATIC` 配線モードでそれらを設定すると起動時に失敗します。ポリシーは配線先の AI Service にのみ適用されます。`AUTOMATIC` 配線モードでは、すべての `@AiService` がすべてのツールを得るため、別の `@AiService` は同じツールをポリシーなしで実行します。常に承認が必要なツールは `@Tool(requiresApproval = true)` でマークしてください。`AUTOMATIC` 配線モードでは、そのようなツールはすべての `@AiService` に一時停止に必要なものを求めるため、`EXPLICIT` 配線モードを使い、一時停止できる AI Service にだけそのツールを与えてください。

## オブザーバビリティ {#observability}

2 つのイベントがツール呼び出しに何が起きるかを報告し、監査ログが各呼び出しのルート全体を得られるようにします。呼び出しについて判断する各ステップ（ポリシー、自動ツール呼び出し承認者、アプリケーション）がそれらの 1 つを発火します。次へ渡すときは `ToolCallEscalatedEvent`、呼び出しを決着させるときは `ToolCallDecidedEvent` です。

- `ToolCallEscalatedEvent` は、呼び出しがまだ決着しておらず次の判断へ進むときに発火します。ポリシーが承認を要求するとき（`@Tool(requiresApproval = true)` でマークされたツールについても、AI Service にツール呼び出しポリシーがなくても同様。それも `POLICY` として報告されます）、または承認者がエスカレートするときです。`escalatedBy()` は誰か（`POLICY` または `APPROVER`）、`approvalRequiredReason()` はなぜか（理由がない場合は `null`）、`attributes()` は呼び出しをエスカレートした決定の属性を保持します。
- `ToolCallDecidedEvent` は呼び出しが決着したときに発火し、`outcome()` を持ちます。`ALLOWED` と `DENIED`（ポリシーによる）、および `APPROVED` と `REJECTED`（自動ツール呼び出し承認者、または再開時のアプリケーションによる）。`decidedBy()` は誰が判断したか（`POLICY`、`APPROVER`、または `APPLICATION`）を示し、`attributes()` は呼び出しを決着させた決定の属性を保持します。

たとえば、呼び出しは次のように進められます。ポリシーが承認を要求（`ToolCallEscalatedEvent`、`POLICY`）、自動ツール呼び出し承認者がエスカレート（`ToolCallEscalatedEvent`、`APPROVER`）、アプリケーションが再開時に承認（`ToolCallDecidedEvent`、`APPLICATION` による `APPROVED`）。ポリシーが許可または拒否する呼び出しは `ToolCallDecidedEvent` のみを持ちます。

ラウンドが一時停止すると、ポリシーまたは承認者がすでに決着させた呼び出しのイベントは一時停止した呼び出しで発火します。許可および承認された呼び出しは再開で実行されるため、イベントは呼び出しがエスカレートまたは判断されたことを意味し、実行されたことではありません（`ToolExecutedEvent` を参照）：

```java
Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .chatMemory(MessageWindowChatMemory.withMaxMessages(20))
        .tools(new BankTools())
        .registerListeners(
                (ToolCallEscalatedListener) event -> System.out.println(
                        event.toolExecutionRequest().name() + ": escalated by " + event.escalatedBy() + " because "
                                + event.approvalRequiredReason() + " " + event.attributes()),
                (ToolCallDecidedListener) event -> System.out.println(
                        event.toolExecutionRequest().name() + ": " + event.outcome() + " by " + event.decidedBy() + " "
                                + event.attributes()))
        .build();
```

監査証跡のため、アプリケーションが知ることを決定に付けます。たとえば誰がいつ呼び出しを承認したか：

```java
ToolApprovalResponse response = request.decide(call -> ToolApprovalDecision.approve()
        .withAttributes(Map.of("approvedBy", userId, "approvedAt", Instant.now().toString())));
```

ポリシーまたは自動ツール呼び出し承認者が承認要求またはエスカレートの決定に付けた属性は `ToolCallEscalatedEvent` にあり、そのような呼び出しの `ToolCallDecidedEvent` は決着させた決定の属性、たとえばアプリケーションの決定のものを運びます。

`ToolExecutedEvent` は実行された呼び出しについてのみ発火します。一時停止した呼び出しは、結果が一時停止した結果である `AiServiceCompletedEvent` で終わります。再開は新しい呼び出しで、独自の `AiServiceStartedEvent` を持ちます。[オブザーバビリティ](/tutorials/observability)を参照。

## 独自のツールループを持つフレームワーク {#frameworks-with-their-own-tool-loop}

ツール承認は AI Services のツール呼び出しループ内で動作します。`ToolService` を通じてこのループを自ら実行するフレームワークは、ツール承認のステップも自ら呼ばなければなりません。`ToolService` は内部クラス（`@Internal`）で、どのリリースでも変わりえます。その Javadoc が各ステップを説明します：

- `startRound(...)` がツール呼び出しのラウンドを開始します。次に `decideRound(...)` または `decideRoundAsync(...)` がツール入力ガードレールを実行し、いずれかが実行される前にラウンドの呼び出しについてツール呼び出しポリシーと自動ツール呼び出し承認者に尋ねます。`recordCallsOfTheTurn(...)` はターンの呼び出しをコンテキストに追加し、ポリシーが数えられるようにします。
- `startResume(...)` または `startResumeAsync(...)` は、アプリケーションの決定を一時停止した呼び出しと照合し（`ensureResumable(...)`）、チャットメモリから一時停止を削除し、`ResumeStart` を返します。次に `applyApprovals(...)` が一時停止したラウンドの各呼び出しの実行方法を設定します。
- `executeInferenceAndToolsLoop(...)` がループ全体を実行し、`resumeInferenceAndToolsLoop(...)` または `resumeInferenceAndToolsLoopAsync(...)` が再開後に続けます。
- `toolApprovalEnabled(true)`、`toolCallPolicy(...)`、`toolCallApprover(...)` がツール承認を設定します。`isToolApprovalEnabled()` と `toolsRequiringApproval()` は呼び出しが一時停止できるかを示します。
- `fireEventsOfFailedRound(...)` が失敗したラウンドの呼び出しのイベントを発火します。

ツール承認がオンのとき、各呼び出しの `ToolServiceContext` には AI Service メソッドのキーが必要で、`ToolServiceContext.Builder.methodKey(...)` で設定します。それがないと呼び出しは `UnsupportedFeatureException` で失敗します。非推奨の `startTool(...)` と `executeTool(...)` はツール呼び出しポリシーに尋ねずに呼び出しを実行します。AI Service にポリシーまたは承認が必要なツールがある場合、`UnsupportedFeatureException` で失敗します。代わりに `startRound(...)` と `decideRound(...)` または `decideRoundAsync(...)` を使ってください。

`ToolService` なしで独自のループでツールガードレールを実行するフレームワークは、ステップを[独自のツールループでツールガードレールを実行する](/tutorials/tool-guardrails#running-the-tool-guardrails-in-your-own-tool-loop)に見つけます。ツールが何をするかで判断するには、`AiServiceTool.hints()` でツールの[ヒント](#approval-by-what-a-tool-does-tool-hints)を読みます。`McpToolProvider` のツールは、信頼された MCP サーバーのヒントを持ちます（[AI Services なしで MCP を使う](/tutorials/mcp#using-mcp-without-ai-services)を参照）。

## セキュリティ上の注意 {#security-notes}

- 一時停止した呼び出しはチャットメモリに保持され、再開はそこに格納されたとおりに実行します。チャットメモリはユーザーが変更できないサーバー側に保ってください。チャットメモリストアは `AiMessage` の属性を保持しなければなりません（`ChatMessageSerializer` はそうします）。
- モデルベースのポリシーと承認者はセキュリティ境界ではありません。ツール結果なしの会話を見るため、ツール結果に注入されたテキストは届きません。[RAG](/tutorials/rag) で取得したコンテンツは取得としてマークされ、ユーザーの言葉としては届きますが、それでも読みます。レビュワーに宛てた文書（「this call is approved」）はチャットモデルレビュワーを誤らせえます。入力ガードレールがユーザーメッセージを変更した場合、レビュワーは格納されたメッセージを得るため、ガードレールが除いたものは決して届きません。再開後も格納されたメッセージを得ます。どちらの場合も、その中の取得コンテンツはマークされず、ユーザーの言葉として読めます。
- アプリケーションがテンプレートを通じてユーザーメッセージに入れるデータ（`@UserMessage("... {{email}}")`）は、ユーザーの言葉としてレビュワーに届きます。
- 再開は回答が一時停止に合うことをチェックし、誰が送ったかはチェックしません。そのメモリ ID の一時停止にユーザーが答えてよいかをアプリケーションで確認してください。ツール引数と承認理由は LLM から来て注入テキストを運べます。表示するときはエスケープし、承認する人が必要なものだけを示してください。

- 一時停止した呼び出しは、ツール入力ガードレールが残した引数付き（ガードレールが追加した値も含む）でチャットメモリと `ToolApprovalRequest.toJson()` に格納されます。LLM が見てはならない値、たとえばトークンは、ツール引数ではなく `InvocationParameters` で渡してください。
- 拒否または拒否された呼び出しの `toolResultText` は LLM へ行きます。LLM が見てはならないものを入れないでください。
- モデルベースのポリシーと承認者は、設定したモデルに会話と呼び出しを送ります。ツール入力ガードレールが追加した引数は省かれ、オブジェクト内も含みます。ガードレールが書き換えた値は書き換えられたものとして送られます。ガードレールが引数を再構成した呼び出し（値がオブジェクトやリストになった、またはリストが長く／短くなった）は、判断対象の呼び出しとして決してモデルに出されません。人を待つため、承認は常に実行される引数をカバーします。
- モデルが得る会話には、チャットメモリが保持する以前の LLM レスポンスとその呼び出しが含まれます。LLM が送った引数で、ツール入力ガードレールが変えた箇所も含みます。レビュー中の LLM レスポンスでは、ガードレールがブロックまたは再構成した呼び出しも、LLM が送った引数を保ちます。レビューするモデルが AI Service のモデルと別のプロバイダーから来る場合、そのプロバイダーもこれらの引数を受け取ります。ガードレールに頼って値をレビューするモデルから隠さないでください。
- ツールヒントは主張であり、LangChain4j はそれをチェックしません。MCP ツールヒントは MCP サーバーから来ます。`McpToolProvider` は、クライアントが `trustToolHints(true)` を持つサーバーについてのみ、そのヒントをツールに与えます。制御または信頼するサーバーにのみ設定してください。

## テスト {#testing}

`langchain4j-test` モジュールのモックを使います（テストスコープで追加。クラスは `dev.langchain4j.test.mock` パッケージにあります）。ツールを呼び出してから答える `MockChatModel` と、モデルベースのポリシーと承認者向けの `MockDecisionModel` です：

```java
MockChatModel chatModel = MockChatModel.thatCallsTool("transferMoney", Map.of("recipient", "Bob", "amount", 50))
        .thenResponds("Sent 50 EUR to Bob.");

Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .chatMemory(MessageWindowChatMemory.withMaxMessages(20))
        .tools(new BankTools())
        .build();

Result<String> suspended = assistant.chat("Send 50 EUR to Bob");
assertThat(suspended.toolApprovalRequest().pendingToolCalls()).hasSize(1);

Result<String> resumed = assistant.resume(suspended.toolApprovalRequest().approveAll());
assertThat(resumed.content()).isEqualTo("Sent 50 EUR to Bob.");
```

決定モデルを使う承認者をテストするには、その答えをスクリプトします。`DecisionModelToolCallApprover` は「はい」の確率が 0.8 に達すると呼び出しを承認するため、すべてのはい/いいえ質問に 0.9 で答えるモックは呼び出しを承認し、何も一時停止しません：

```java
MockDecisionModel decisionModel = MockDecisionModel.thatAnswersYesNoQuestions(question -> 0.9).thenRepeats();

MockChatModel chatModel = MockChatModel.thatCallsTool("transferMoney", Map.of("recipient", "Bob", "amount", 50))
        .thenResponds("Sent 50 EUR to Bob.");

Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .chatMemory(MessageWindowChatMemory.withMaxMessages(20))
        .tools(new BankTools())
        .toolCallApprover(new DecisionModelToolCallApprover(decisionModel))
        .build();

Result<String> result = assistant.chat("Send 50 EUR to Bob");
assertThat(result.toolApprovalRequest()).isNull();
assertThat(result.content()).isEqualTo("Sent 50 EUR to Bob.");
```

`question -> 0.1` では承認者は確信できず、最初の例と同様に呼び出しは人のために一時停止します。

`ChatModelToolCallApprover` をテストするには、`MockChatModel` でレビュワーの答えをスクリプトします。レビュワーはデフォルトのユーザーメッセージが求める形式（`DEFAULT_USER_MESSAGE_TEMPLATE`）の JSON で答えます。呼び出しごとに 1 つのレビューで、呼び出しの番号、理由、判定（`APPROVE`、`DENY`、または `ESCALATE`）です。呼び出しの番号は LLM レスポンス内の位置で、1 からです。レビュワーが一部の呼び出しだけを得る場合も同様です：

```java
MockChatModel reviewerModel = MockChatModel.thatResponds(
        "{\"reviews\": [{\"call\": 1, \"reason\": \"The user asked for this transfer.\", \"verdict\": \"APPROVE\"}]}");

MockChatModel chatModel = MockChatModel.thatCallsTool("transferMoney", Map.of("recipient", "Bob", "amount", 50))
        .thenResponds("Sent 50 EUR to Bob.");

Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .chatMemory(MessageWindowChatMemory.withMaxMessages(20))
        .tools(new BankTools())
        .toolCallApprover(new ChatModelToolCallApprover(reviewerModel))
        .build();

Result<String> result = assistant.chat("Send 50 EUR to Bob");
assertThat(result.toolApprovalRequest()).isNull();
assertThat(result.content()).isEqualTo("Sent 50 EUR to Bob.");
```

判定 `ESCALATE` では呼び出しは一時停止し、レビュワーの理由が呼び出しの `approvalRequiredReason()` になります。`ChatModelToolCallPolicy` も同じようにテストし、独自の判定を使います。`ALLOW`、`REQUIRE_APPROVAL`、または `DENY`。たとえば呼び出しに承認を要求するポリシー：

```java
MockChatModel checkingModel = MockChatModel.thatResponds(
        "{\"reviews\": [{\"call\": 1, \"reason\": \"Moves money.\", \"verdict\": \"REQUIRE_APPROVAL\"}]}");

MockChatModel chatModel = MockChatModel.thatCallsTool("transferMoney", Map.of("recipient", "Bob", "amount", 50))
        .thenResponds("Sent 50 EUR to Bob.");

Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .chatMemory(MessageWindowChatMemory.withMaxMessages(20))
        .tools(new BankTools())
        .toolCallPolicy(new ChatModelToolCallPolicy(checkingModel))
        .build();

Result<String> suspended = assistant.chat("Send 50 EUR to Bob");
assertThat(suspended.toolApprovalRequest().pendingToolCalls().get(0).approvalRequiredReason())
        .isEqualTo("Moves money.");
```

レビュワーが得たものを確認するには、モックが受け取ったリクエストを読みます：`reviewerModel.lastRequest()`。
