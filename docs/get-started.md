---
sidebar_position: 5
stableVersion: 1.23.0
betaVersion: 1.23.0-beta33
---

# 使い始める

:::note
Quarkusをご使用の場合は、[Quarkus統合](/tutorials/quarkus-integration/)をご参照ください。

Spring Bootをご使用の場合は、[Spring Boot統合](/tutorials/spring-boot-integration)をご参照ください。

Helidonをご使用の場合は、[Helidon統合](/tutorials/helidon-integration)をご参照ください。
:::

LangChain4jは、多くの[LLMプロバイダー](/integrations/language-models/)や
[埋め込み/ベクトルストア](/integrations/embedding-stores)などとの統合を提供しています。
各統合には独自のMaven依存関係があります。

サポートされる最小のJDKバージョンは17です。

例として、OpenAIの依存関係をインポートしてみましょう：

- Mavenの場合、`pom.xml`に：
```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-open-ai</artifactId>
    <version>1.23.0</version>
</dependency>
```

高レベルの[AIサービス](/tutorials/ai-services) APIを使用する場合は、
次の依存関係も追加する必要があります：

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j</artifactId>
    <version>1.23.0</version>
</dependency>
```

- Gradleの場合、`build.gradle`に：
```groovy
implementation 'dev.langchain4j:langchain4j-open-ai:1.23.0'
implementation 'dev.langchain4j:langchain4j:1.23.0'
```

<details>
<summary>部品表 (BOM)</summary>

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>dev.langchain4j</groupId>
            <artifactId>langchain4j-bom</artifactId>
            <version>1.23.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

:::note
`langchain4j-bom`には、すべてのLangChain4jモジュールの最新バージョンが常に含まれていることにご注意ください。
:::

:::note
`langchain4j-bom`のバージョンは`1.23.0`ですが、
多くのモジュールのバージョンは依然として`1.23.0-beta33`であるため、
これらのモジュールでは将来的に破壊的変更が行われる可能性があります。
:::
</details>

<details>
<summary>SNAPSHOT依存関係（最新機能）</summary>

正式リリース前に最新機能を試したい場合は、
最新の`SNAPSHOT`依存関係を使用できます：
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
        <version>1.23.0-SNAPSHOT</version>
    </dependency>
</dependencies>
```
</details>

次に、OpenAIのAPIキーをインポートします。
APIキーは、公開されてしまうリスクを減らすため、環境変数に保存することをお勧めします。
```java
String apiKey = System.getenv("OPENAI_API_KEY");
```

キーを設定したら、`OpenAiChatModel`のインスタンスを作成しましょう：
```java
OpenAiChatModel model = OpenAiChatModel.builder()
    .apiKey(apiKey)
    .modelName("gpt-4o-mini")
    .build();
```
さあ、チャットを始めましょう！
```java
String answer = model.chat("Say 'Hello World'");
System.out.println(answer); // Hello World
```
