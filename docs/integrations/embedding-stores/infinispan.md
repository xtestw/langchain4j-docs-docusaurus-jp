---
sidebar_position: 13
---

# Infinispan {#infinispan}

Infinispan はオープンソース（Apache 2）のインメモリ Key-Value データベース兼キャッシュで、
プレーンテキストから構造化オブジェクトまで、ほぼあらゆる種類のデータを保持できます。
高性能、スケーラビリティ、低レイテンシーのデータアクセスを目的として設計されています。
組み込みモードとクライアントサーバーモードの両方をサポートし、
アプリケーションはローカルキャッシュまたはリモートサーバーデータベースとして使用できます。

Infinispan は Java で構築され、永続化、トランザクション、クエリ（全文検索とベクトル検索を含む）、
クラスタリング、Protobuf ベースのデータインデックスなどを提供します。
単純なキャッシュから、マイクロサービスや AI アプリケーションでの複雑なリアルタイムデータ処理まで利用できます。

詳細：
https://infinispan.org/

Infinispan Server 15.2 以降では、メタデータフィルタリングがサポートされています。

## Maven Dependency {#maven-dependency}

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-infinispan</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```


## APIs {#apis}

- `InfinispanEmbeddingStore`
- `InfinispanChatMemoryStore`
- `InfinispanContentRetriever`

`InfinispanEmbeddingStore` と `InfinispanChatMemoryStore` は、それぞれのインターフェースの
ノンブロッキングメソッドを実装しています。`InfinispanEmbeddingStore` の `searchAsync` と、
`InfinispanChatMemoryStore` の `getMessagesAsync`、`updateMessagesAsync`、`deleteMessagesAsync` です。
Infinispan Hot Rod クライアントの非同期 API を使用するため、スレッドをブロックせずに、
非同期・リアクティブな AI Services や RAG で利用できます。返される Future は Hot Rod クライアントの
I/O スレッドで完了するため、後続のチェーン処理ではブロッキング処理を実行しないでください。
[ノンブロッキングとリアクティブ](/tutorials/non-blocking)も参照してください。

### InfinispanChatMemoryStore {#infinispanchatmemorystore}

Infinispan キャッシュをバックエンドに持つ `ChatMemoryStore` です。メッセージは
`ChatMessageSerializer` を使用して JSON にシリアライズされ、マルチモーダルコンテンツ
（画像、音声、動画、PDF）、ツール呼び出し、プロバイダー固有の属性を含むすべてのメッセージ型をサポートします。

```java
// Using a ConfigurationBuilder
InfinispanChatMemoryStore store = InfinispanChatMemoryStore.builder()
    .infinispanConfigBuilder(builder)
    .build();
```

事前設定済みの `RemoteCacheManager` を使用する場合（Quarkus など）：

```java
InfinispanChatMemoryStore store = InfinispanChatMemoryStore.builder()
    .remoteCacheManager(remoteCacheManager)
    .build();
```

### InfinispanContentRetriever {#infinispancontentretriever}

Infinispan の全文検索（Hibernate Search / Lucene を利用した Ickle クエリ）を使って関連コンテンツを
取得する `ContentRetriever` です。クエリに埋め込みモデルは不要です。ベクトル類似検索の代わりに、
またはそれと組み合わせて、キーワードベースの検索を利用したい RAG パイプラインに便利です。

この Retriever は既存の `InfinispanEmbeddingStore` から構築され、リモートキャッシュと設定を再利用します。
ストアのテキストフィールドで全文インデックスが有効になっている必要があります。

複数語のクエリは個別の語に分割され、OR 論理で照合されてスコア順に並びます。
たとえば「What is Infinispan?」は、「what」、「is」、「infinispan」のいずれかを含むドキュメントにマッチします。

```java
// 1. Build the store with full-text annotation enabled
InfinispanEmbeddingStore store = InfinispanEmbeddingStore.builder()
    .cacheName("my-cache")
    .dimension(384)
    .textFieldAnnotation(InfinispanStoreConfiguration.TEXT_FIELD_ANNOTATION_FULLTEXT)
    .infinispanConfigBuilder(builder)
    .build();

// 2. Build the retriever from the store
InfinispanContentRetriever retriever = InfinispanContentRetriever.builder()
    .embeddingStore(store)
    .maxResults(5)
    .build();

List<Content> results = retriever.retrieve(new Query("search terms"));
```

返される各 `Content` のメタデータには、全文検索スコア（`ContentMetadata.SCORE`）と
保存エントリの ID（`ContentMetadata.EMBEDDING_ID`）が含まれます。
`retrieveAsync` によるノンブロッキング検索もサポートします。

デフォルトのテキストフィールドアノテーションで保存されたデータがすでにキャッシュにある場合、
ストアを全文検索へ切り替えるだけでは不十分です。既存のインデックスは自動的に変更されず、
Retriever は `ISPN028521: Full-text queries cannot be applied to property 'text'` で失敗します。
インデックススキーマを更新し、キャッシュを一度再インデックスしてください：

```java
store.remoteCache().getRemoteCacheManager().administration().updateIndexSchema("my-cache");
store.remoteCache().getRemoteCacheManager().administration().reindexCache("my-cache");
```

#### カスタムテキストフィールドアノテーション {#custom-text-field-annotation}

デフォルトでは、`InfinispanEmbeddingStore` はテキストフィールドに `@Basic(projectable=true)` を使用します
（ベクトル検索に全文解析は不要です）。全文検索を有効にするには、
`textFieldAnnotation(InfinispanStoreConfiguration.TEXT_FIELD_ANNOTATION_FULLTEXT)` を設定します。
これは、テキストをトークン化して小文字へ正規化する `standard` アナライザーを使用します。

別のアナライザーを使用するには、ストアのビルダーへカスタムアノテーションを渡します。
たとえば `stemmer` アナライザーは、単語の別形態（「run」で「running」を検索）にもマッチし、
「what」や「is」などの一般的な英単語を無視します：

```java
InfinispanEmbeddingStore store = InfinispanEmbeddingStore.builder()
    .cacheName("my-cache")
    .dimension(384)
    .textFieldAnnotation("@Text(projectable=true, analyzer=\"stemmer\")")
    .infinispanConfigBuilder(builder)
    .build();
```

利用可能なアナライザーとアノテーションオプションの完全な一覧は、
[Infinispan インデックスドキュメント](https://infinispan.org/docs/stable/titles/query/query.html)を参照してください。

## Spring Boot {#spring-boot}

LangChain4j には Infinispan 用の Spring Boot starter が 2 つあります。
Infinispan サーバーへ接続する `InfinispanEmbeddingStore` Bean を作成します。
これらの starter は `1.25.0-beta35` から利用できます。

Spring Boot 3 の場合：

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-infinispan-spring-boot-starter</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```

Spring Boot 4 の場合：

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-infinispan-spring-boot4-starter</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```

### Infinispan クライアントのバージョン {#infinispan-client-version}

埋め込みストアには Infinispan クライアント 16 以降が必要です。Spring Boot 3.5 と 4.0 が管理するのは
Infinispan 15.2 のため、新しいバージョンを自分で設定する必要があります。設定しない場合、
アプリケーションは起動時に失敗し、変更すべき内容を示すメッセージが表示されます。
Spring Boot 4.1 は Infinispan 16.1 を管理するため、変更は不要です。

Maven と `spring-boot-starter-parent` を使用する場合は、`infinispan.version` プロパティを設定します：

```xml
<properties>
    <infinispan.version>16.3.1</infinispan.version>
</properties>
```

Gradle と `io.spring.dependency-management` プラグインを使用する場合も同じプロパティを設定します：

```groovy
ext['infinispan.version'] = '16.3.1'
```

独自の `<dependencyManagement>` セクションで `spring-boot-dependencies` をインポートする場合は、
その前に 16.x の `org.infinispan:infinispan-bom` をインポートしてください。

### 設定 {#configuration}

埋め込みの次元数と、サーバーが `localhost:11222` にない場合は接続先を設定します：

```properties
langchain4j.infinispan.host=infinispan.example.com
langchain4j.infinispan.username=my-user
langchain4j.infinispan.password=my-password
langchain4j.infinispan.embedding-store.cache-name=documents
langchain4j.infinispan.embedding-store.dimension=384
```

次元数を設定しない場合、starter は `EmbeddingModel` Bean から取得します。

接続プロパティ：

| プロパティ | 説明 | デフォルト |
|---|---|---|
| `langchain4j.infinispan.host` | Infinispan サーバーのホスト | `localhost` |
| `langchain4j.infinispan.port` | Hot Rod ポート | `11222` |
| `langchain4j.infinispan.username` | ユーザー名。パスワードと一緒に設定するか、認証なしで接続する場合は両方を未設定にします | |
| `langchain4j.infinispan.password` | パスワード。ユーザー名と一緒に設定します | |

埋め込みストアのプロパティ：

| プロパティ | 説明 | デフォルト |
|---|---|---|
| `langchain4j.infinispan.embedding-store.enabled` | `false` に設定すると自動設定を無効化 | `true` |
| `langchain4j.infinispan.embedding-store.cache-name` | 埋め込みを保持するキャッシュ名 | `langchain4j-cache` |
| `langchain4j.infinispan.embedding-store.dimension` | 埋め込みの次元数 | `EmbeddingModel` Bean から取得 |
| `langchain4j.infinispan.embedding-store.distance` | ベクトルクエリが検索する最近傍の数（k） | `3` |
| `langchain4j.infinispan.embedding-store.similarity` | インデックスのベクトル類似度：`L2`、`INNER_PRODUCT`、`MAX_INNER_PRODUCT`、`COSINE` | `COSINE` |
| `langchain4j.infinispan.embedding-store.cache-config` | キャッシュ作成時に使用する完全なキャッシュ設定 | 埋め込みをインデックスする分散キャッシュ |
| `langchain4j.infinispan.embedding-store.create-cache` | キャッシュが存在しない場合に作成するか。ユーザーに作成権限がない場合は `false` | `true` |
| `langchain4j.infinispan.embedding-store.register-schema` | サーバーに Protobuf スキーマを登録するか。ユーザーに登録権限がない場合は `false` | `true` |
| `langchain4j.infinispan.embedding-store.text-field-annotation` | テキストフィールドの Protobuf アノテーション。`InfinispanContentRetriever` と使用するには `@Text(projectable=true, analyzer="standard")` に設定 | `@Basic(projectable=true)` |
| `langchain4j.infinispan.embedding-store.package-name` | Protobuf スキーマのパッケージ | `dev.langchain4j` |
| `langchain4j.infinispan.embedding-store.file-name` | Protobuf スキーマのファイル名 | `<package>.dimension.<dimension>.proto` |
| `langchain4j.infinispan.embedding-store.langchain-item-name` | エントリの Protobuf メッセージ名 | `LangChainItem<dimension>` |
| `langchain4j.infinispan.embedding-store.metadata-item-name` | メタデータの Protobuf メッセージ名 | `LangChainMetadata<dimension>` |

デフォルトのスキーマ名は次元数だけで決まります。複数のアプリケーションが同じ Infinispan サーバーと
同じ次元数を異なる設定で使用する場合は、それぞれに独自の `package-name` を設定してください。
設定しないと、互いのスキーマを上書きします。

### 独自のクライアント設定 {#your-own-client-configuration}

starter は `ConfigurationBuilder` Bean から Hot Rod クライアントを構築します。
TLS、複数サーバー、その他のクライアント設定を使用するには、この Bean を自分で定義します。
その場合、上記の接続プロパティは無視されます：

```java
@Configuration
class InfinispanConfig {

    @Bean
    ConfigurationBuilder infinispanConfigurationBuilder() {
        ConfigurationBuilder builder = new ConfigurationBuilder();
        builder.addServers("infinispan-1.example.com:11222;infinispan-2.example.com:11222");
        builder.security()
                .authentication()
                .username("my-user")
                .password("my-password");
        builder.security()
                .ssl()
                .enable()
                .trustStoreFileName("/path/to/truststore.p12")
                .trustStorePassword("truststore-password".toCharArray());
        return builder;
    }
}
```

埋め込みストアは独自のキャッシュ設定と Protobuf marshaller をこのビルダーへ追加するため、
同じビルダーを他の Infinispan クライアントに使用しないでください。

ストアを完全に自分で設定するには、独自の `InfinispanEmbeddingStore` Bean を定義します。
その場合、starter は Bean を作成しません。


## Examples {#examples}

- [InfinispanEmbeddingStoreExample](https://github.com/langchain4j/langchain4j-examples/blob/main/infinispan-example/src/main/java/InfinispanEmbeddingStoreExample.java)
