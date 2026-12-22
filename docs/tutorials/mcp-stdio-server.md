---
sidebar_position: 17
---

# Java MCP サーバーの構築 {#building-a-java-mcp-server}

LangChain4j は MCP サーバーに接続するための MCP **クライアント**（`langchain4j-mcp`）を提供します。
Java ベースの MCP **サーバー**を作る場合は、コミュニティモジュール `langchain4j-community-mcp-server` を使用します。**stdio サーバー**（MCP クライアントが起動するローカルの子プロセス）または **Streamable HTTP サーバー**（ネットワーク経由で利用できる独立サービス）として動作します。

このガイドでは、既存の `@Tool` アノテーション付きメソッドを stdio 経由で MCP（JSON-RPC）として公開する最小構成を示します。
サーバーをネットワーク経由でアクセス可能なスタンドアロンサービスとして実行する場合は、[Streamable HTTP サーバー](#streamable-http-servers)を参照してください。

## 依存関係の追加 {#add-dependency}

BOM を追加します（推奨）：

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
        <dependency>
            <groupId>dev.langchain4j</groupId>
            <artifactId>langchain4j-community-bom</artifactId>
            <version>1.25.0-beta35</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

次にコミュニティ MCP サーバー依存関係を追加します：

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-community-mcp-server</artifactId>
</dependency>
```

## ツールの実装 {#implement-tools}

`@Tool` を使って機能を公開します：

```java
import dev.langchain4j.agent.tool.P;
import dev.langchain4j.agent.tool.Tool;

class Calculator {

    @Tool
    long add(@P("a") long a, @P("b") long b) {
        return a + b;
    }
}
```

MCP ツールのパラメータ名は Java メソッドのパラメータ名から取得されます。
プロジェクトを [`-parameters`](https://docs.oracle.com/en/java/javase/17/docs/specs/man/javac.html#option-parameters)
javac オプション付きでコンパイルしてください。そうしないと、MCP クライアントには `arg0`、`arg1` のような汎用的な名前が表示されます：

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <configuration>
                <parameters>true</parameters>
            </configuration>
        </plugin>
    </plugins>
</build>
```

## stdio サーバーの起動 {#start-the-stdio-server}

```java
import dev.langchain4j.community.mcp.server.McpServer;
import dev.langchain4j.community.mcp.server.transport.StdioMcpServerTransport;
import dev.langchain4j.mcp.protocol.McpImplementation;
import java.util.List;

public class McpServerMain {

    public static void main(String[] args) throws Exception {
        McpImplementation serverInfo = new McpImplementation();
        serverInfo.setName("my-java-mcp-server");
        serverInfo.setVersion("1.0.0");

        McpServer server = new McpServer(List.of(new Calculator()), serverInfo);
        new StdioMcpServerTransport(System.in, System.out, server);

        // Keep the process alive while stdio is open
        Thread.currentThread().join();
    }
}
```

:::caution
`StdioMcpServerTransport` は JSON-RPC プロトコルを `System.out` に書き込みます。
ログは `System.err` に出力するよう設定してください（そうしないとプロトコルストリームが壊れ、クライアントが切断します）。
:::

## 実行可能な JAR としてパッケージ化 {#package-as-a-runnable-jar}

MCP クライアント（Claude Desktop など）は通常、ローカルサーバープロセスの起動を期待します。
サーバーを実行可能（fat）JAR としてパッケージ化するのが一般的ですが、実行可能なプロセスであれば何でも構いません。

## MCP クライアントの設定 {#configure-an-mcp-client}

### .mcp.json {#mcpjson}

多くの MCP クライアントは、サーバー定義を `.mcp.json` ファイルから読み込みます：

```json
{
  "mcpServers": {
    "my-java-tool": {
      "type": "stdio",
      "command": "java",
      "args": ["-jar", "/absolute/path/to/my-java-mcp-server.jar"]
    }
  }
}
```

### Claude Desktop {#claude-desktop}

`claude_desktop_config.json` にサーバーエントリを追加します：

```json
{
  "mcpServers": {
    "my-java-tool": {
      "command": "java",
      "args": ["-jar", "/absolute/path/to/my-java-mcp-server.jar"]
    }
  }
}
```

絶対パスを使用してください。Windows ではバックスラッシュをエスケープします。

## Streamable HTTP サーバー {#streamable-http-servers}

stdio トランスポートは、1 プロセスにつき 1 つのローカルクライアントのみに対応します。
MCP サーバーをスタンドアロンサービスとして実行し、複数の（ローカルまたはリモートの）クライアントで共有したい場合は、
[Streamable HTTP](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports#streamable-http) トランスポートを使用してください。
バージョン `1.24.0-beta34` 以降、`langchain4j-community-mcp-server` は**ステートレス**形式でこれを提供します。各 `POST` 要求は一つの JSON-RPC メッセージを運び、一つの `application/json` 応答を受け取ります。

### HTTP サーバーの起動 {#start-an-http-server}

`JdkHttpMcpServerTransport` は JDK 組み込みの HTTP サーバー（`com.sun.net.httpserver`）で `McpServer` を公開します。追加の依存関係は不要です。

```java
import dev.langchain4j.community.mcp.server.McpServer;
import dev.langchain4j.community.mcp.server.transport.JdkHttpMcpServerTransport;
import java.util.List;

public class McpHttpServerMain {

    public static void main(String[] args) throws Exception {
        McpServer server = new McpServer(List.of(new Calculator()));

        try (JdkHttpMcpServerTransport transport = JdkHttpMcpServerTransport.builder()
                .server(server)
                .port(8080)
                .build()) {
            System.out.println("MCP server listening on " + transport.endpoint()); // http://127.0.0.1:8080/mcp
            transport.awaitClose();
        }
    }
}
```

stdio と異なり `System.out` を自由に使えるため、特別なログ設定は不要です。

ビルダーは次のオプションを受け取ります。

| オプション | デフォルト | 説明 |
|---|---|---|
| `server` | 必須 | 公開する `McpServer` |
| `host` | `127.0.0.1` | バインド先。リモート接続には `0.0.0.0` を使用 |
| `port` | `8080` | 待受ポート。`0` で空きポートを選択し `transport.port()` で取得 |
| `path` | `/mcp` | MCP エンドポイントのパス |
| `allowedOrigins` | なし | ブラウザーからの要求を許可するオリジン（下記参照） |
| `authenticator` | なし | 未認証要求を `401 Unauthorized` で拒否（下記参照） |
| `maxThreads` | `64` | 同時処理要求数の上限 |
| `virtualThreads` | `false` | 要求ごとに仮想スレッドを使用（Java 21+）。`maxThreads` は無視 |
| `maxRequestBodySize` | 4 MiB | 超過した要求は `413 Content Too Large` で拒否 |

:::caution
MCP 仕様がローカルサーバーに推奨する `127.0.0.1` にデフォルトでバインドします。DNS リバインディング攻撃を防ぐため、`Origin` ヘッダー付きの要求（ブラウザーからの要求）は、オリジンが `allowedOrigins` にない場合 `403 Forbidden` で拒否されます。
`authenticator` を設定しない限り、接続可能なクライアントはすべてツールの一覧取得と呼び出しができます。トランスポートは TLS を提供しません。ネットワークに公開する前に TLS を終端するリバースプロキシまたは API ゲートウェイの後ろに配置し、認証情報が平文で送られないようにしてください。
:::

### 認証 {#authentication}

バージョン `1.25.0-beta35` 以降、要求を認証できます。`McpHttpAuthenticator.bearerToken(...)` は `Authorization: Bearer <token>` を持つ要求を受け入れ、それ以外には `McpServer` に到達する前に `401 Unauthorized` と `WWW-Authenticate: Bearer` を返します。

```java
import dev.langchain4j.community.mcp.server.transport.McpHttpAuthenticator;

JdkHttpMcpServerTransport transport = JdkHttpMcpServerTransport.builder()
        .server(server)
        .authenticator(McpHttpAuthenticator.bearerToken(System.getenv("MCP_TOKEN")))
        .build();
```

トークンはハードコードせず、環境変数やシークレット管理サービスから読み込みます。比較は一定時間で行われます。ストア照会や JWT 検証など独自の検証には述語 `McpHttpAuthenticator.bearerToken(token -> jwtVerifier.isValid(token))` を渡します。他の認証情報には、大文字小文字を区別しないヘッダー検索を受け取る `McpHttpAuthenticator` を実装します（例 `headers -> apiKeyStore.isValid(headers.apply("X-API-Key"))`）。複数スレッドから同時に呼ばれるためスレッドセーフにしてください。拒否には `false` を返します。例外の場合 `JdkHttpMcpServerTransport` は `500 Internal Server Error` を返します。

クライアントにはトークンの設定が必要です（[MCP クライアントの接続](#connect-mcp-clients)参照）。MCP 認可仕様の OAuth フローではなく、認可サーバーの検出は行いません。

### 既存 HTTP サーバーへの組み込み {#mount-on-an-existing-http-server}

アプリが既に HTTP サーバー（サーブレットコンテナや Spring Boot など）を実行している場合、二つ目を起動せず `McpHttpHandler` を組み込めます。特定の HTTP サーバーには依存しません。Spring MVC コントローラーの例を示します。

```java
import dev.langchain4j.community.mcp.server.McpServer;
import dev.langchain4j.community.mcp.server.transport.McpHttpHandler;
import jakarta.servlet.http.HttpServletRequest;
import java.util.List;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
class McpController {

    private final McpHttpHandler handler = new McpHttpHandler(new McpServer(List.of(new Calculator())));

    @RequestMapping("/mcp")
    ResponseEntity<String> mcp(HttpServletRequest request, @RequestBody(required = false) String body) {
        McpHttpHandler.Response response = handler.handle(request.getMethod(), request::getHeader, body);
        return ResponseEntity.status(response.statusCode())
                .headers(headers -> response.headers().forEach(headers::set))
                .body(response.body());
    }
}
```

`new McpHttpHandler(server, allowedOrigins)` で特定オリジンからのブラウザー要求を許可し、`new McpHttpHandler(server, allowedOrigins, authenticator)` で要求を[認証](#authentication)します。

### 制限 {#limitations}

ステートレスなトランスポートはセッションを作成せず、SSE ストリームも開きません。仕様に従い `GET` と `DELETE` には `405 Method Not Allowed` を返し、サーバーから通知、サンプリング、入力要求などを自発的に送れません。ツールには十分で、ほとんどの用途をカバーします。

ステートフルな実装が必要な場合、次の Java ライブラリも Streamable HTTP を提供します（アルファベット順）。

| ライブラリ                                                                 | 説明                                                                       |
|-------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| [Helidon MCP](https://github.com/helidon-io/helidon-mcp)                | Helidon アプリ向けの MCP サーバーサポート                                       |
| [MCP Java SDK](https://github.com/modelcontextprotocol/java-sdk)        | フレームワークに依存しない Model Context Protocol 公式 Java SDK |
| [Micronaut MCP](https://github.com/micronaut-projects/micronaut-mcp)    | Micronaut アプリ向けの MCP サーバーサポート                                     |
| [Quarkus MCP Server](https://github.com/quarkiverse/quarkus-mcp-server) | Quarkus アプリ向けの MCP サーバーサポート                                       |
| [Tachyon](https://github.com/tachyonmcp/tachyon)                        | Java および Kotlin 向けの MCP サーバーライブラリ                                            |

これらは独立したプロジェクトで、LangChain4j チームは保守していません。設定、セキュリティ（認証、TLS）、デプロイは各ドキュメントを参照してください。

### MCP クライアントの接続 {#connect-mcp-clients}

サーバーの起動後、MCP クライアントにエンドポイント URL を指定します。`.mcp.json` の例を示します。

```json
{
  "mcpServers": {
    "my-java-tool": {
      "type": "http",
      "url": "http://localhost:8080/mcp"
    }
  }
}
```

サーバーに[認証器](#authentication)がある場合、クライアントからトークンを送るよう設定します。次の `.mcp.json` では `MCP_TOKEN` 環境変数を使います。

```json
{
  "mcpServers": {
    "my-java-tool": {
      "type": "http",
      "url": "https://mcp.example.com/mcp",
      "headers": {
        "Authorization": "Bearer ${MCP_TOKEN}"
      }
    }
  }
}
```

または LangChain4j [MCP クライアント](./mcp.md)を使います。

```java
McpTransport transport = StreamableHttpMcpTransport.builder()
        .url("https://mcp.example.com/mcp")
        .customHeaders(Map.of("Authorization", "Bearer " + System.getenv("MCP_TOKEN")))
        .build();
```

Claude Desktop はローカルプロセスのみ起動するため、`mcp-remote` で Streamable HTTP サーバーに接続します。

```json
{
  "mcpServers": {
    "my-java-tool": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "http://localhost:8080/mcp"]
    }
  }
}
```

[認証器](#authentication)を使う場合は `--header` でヘッダーを渡します。引数の空白を避けるため、`mcp-remote` の推奨どおり `env` から値を取得します。

```json
{
  "mcpServers": {
    "my-java-tool": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.example.com/mcp", "--header", "Authorization:${AUTH_HEADER}"],
      "env": {
        "AUTH_HEADER": "Bearer <token>"
      }
    }
  }
}
```
