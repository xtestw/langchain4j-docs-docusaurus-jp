---
sidebar_position: 17
---

# Java MCP サーバーの構築 {#building-a-java-mcp-server}

LangChain4j は MCP サーバーに接続するための MCP **クライアント**（`langchain4j-mcp`）を提供します。
Java ベースの MCP **stdio サーバー**（MCP クライアントが起動するローカルサブプロセス）を構築したい場合は、
コミュニティモジュール `langchain4j-community-mcp-server` を使用してください。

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
`langchain4j-community-mcp-server` はこれを提供していませんが、次の Java ライブラリが提供しています（アルファベット順）：

| ライブラリ                                                              | 説明                                                                              |
|-------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| [Helidon MCP](https://github.com/helidon-io/helidon-mcp)                | Helidon アプリケーション向けの MCP サーバーサポート                               |
| [MCP Java SDK](https://github.com/modelcontextprotocol/java-sdk)        | Model Context Protocol の公式 Java SDK。特定のフレームワークに依存しません        |
| [Micronaut MCP](https://github.com/micronaut-projects/micronaut-mcp)    | Micronaut アプリケーション向けの MCP サーバーサポート                             |
| [Quarkus MCP Server](https://github.com/quarkiverse/quarkus-mcp-server) | Quarkus アプリケーション向けの MCP サーバーサポート                               |
| [Tachyon](https://github.com/tachyonmcp/tachyon)                        | Java および Kotlin 向けの MCP サーバーライブラリ                                  |

これらは独立したプロジェクトであり、LangChain4j チームによってメンテナンスされているものではありません。
セットアップ、セキュリティ（認証、TLS）、デプロイについては、それぞれのドキュメントを参照してください。

サーバーが起動したら、MCP クライアントをそのエンドポイント URL に向けます。たとえば `.mcp.json` では次のようにします：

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

Claude Desktop はローカルプロセスのみを起動するため、
[`mcp-remote`](https://www.npmjs.com/package/mcp-remote) を使って Streamable HTTP サーバーに接続します：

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
