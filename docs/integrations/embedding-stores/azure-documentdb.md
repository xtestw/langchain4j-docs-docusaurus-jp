---
sidebar_position: 5.5
---

# Azure DocumentDBhttps://learn.microsoft.com/en-us/azure/documentdb/
Azure DocumentDB は、以前はとして知られていたサービスの新しい名前です。
* *MongoDB 仮想コア用の Azure CosmosDB**。この統合により従来のものが置き換えられます。
[Azure CosmosDB Mongo vCore](./azure-cosmos-mongo-vcore.md)モジュール;既存の
そのモジュールのユーザーは移行を計画する必要があります。
## Maven の依存関係Azure DocumentDB は、プレーン Java アプリケーションまたは Spring Boot アプリケーションで LangChain4j とともに使用できます。
```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-azure-documentdb</artifactId>
    <version>${latest version here}</version>
</dependency>
```

## 構成既存のインデックスを使用する場合も含め、ベクトル インデックス `kind` が必要です。
`AzureDocumentDbEmbeddingStore.VectorIndexType.VECTOR_IVF` または
`AzureDocumentDbEmbeddingStore.VectorIndexType.VECTOR_HNSW`;文字列
`"vector-ivf"` および `"vector-hnsw"` もサポートされています。
`createIndex(true)` が設定されている場合、`dimensions(...)` は必須であり、一致する必要があります
埋め込みモデルの出力次元。デフォルトの寸法はありません。
HNSW には、M30 以降の Azure DocumentDB クラスター層が必要です。
ストアはコサイン類似度を使用してインデックスを作成し、検索スコアを変換します。
コサイン類似性を仮定します。既存のインデックスを使用する場合は、
`"similarity": "COS"` で作成されました。それ以外の場合は関連性スコアと `minScore`
フィルタリングが間違っています。
## クライアントのライフサイクル`AzureDocumentDbEmbeddingStore` は `AutoCloseable` を実装します。で構成されている場合
`connectionString(...)` は、`MongoClient` を作成して所有します。このときは店を閉める
これは、たとえば try-with-resources では必要なくなりました。
```java
try (AzureDocumentDbEmbeddingStore embeddingStore = AzureDocumentDbEmbeddingStore.builder()
        .connectionString(System.getenv("AZURE_DOCUMENTDB_CONNECTION_STRING"))
        .databaseName("my-database")
        .collectionName("my-collection")
        .createIndex(true)
        .kind(AzureDocumentDbEmbeddingStore.VectorIndexType.VECTOR_HNSW)
        .dimensions(1536)
        .build()) {
    // Add and search embeddings using embeddingStore.
}
```

代わりにクライアントに `mongoClient(...)` を指定すると、そのクライアントはそのまま残ります。
発信者が所有する。ストアを閉めても閉店するわけではありません。自分でクライアントを閉じる
すべてのストアが共有した後は、その必要はなくなりました。提供されたクライアントは、
接続文字列よりも優先されます。
ストアがクライアントを作成した後に初期化が失敗した場合、そのクライアントは閉じられます
自動的に。 `close()` を繰り返し呼び出しても効果はありません。
接続文字列から作成されたクライアントは、MongoDB ドライバーのデフォルトを使用します。
読み取りタイムアウトは含まれません。操作が待機できる時間を制限するには、タイムアウトを追加します
接続文字列のオプション。たとえば、
`...&socketTimeoutMS=30000&serverSelectionTimeoutMS=10000`。
## スプリングブーツSpring Boot バージョンに一致するスターターを選択してください。
* *スプリング ブート 3:**
```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-azure-documentdb-spring-boot-starter</artifactId>
    <version>${latest version here}</version>
</dependency>
```

* *スプリング ブート 4:**
```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-azure-documentdb-spring-boot4-starter</artifactId>
    <version>${latest version here}</version>
</dependency>
```

どちらのスターターも同じ構成プロパティを使用します。
```properties
langchain4j.azure.documentdb.connection-string=${AZURE_DOCUMENTDB_CONNECTION_STRING}
langchain4j.azure.documentdb.database-name=my-database
langchain4j.azure.documentdb.collection-name=my-collection
langchain4j.azure.documentdb.kind=vector-hnsw
langchain4j.azure.documentdb.create-index=true
langchain4j.azure.documentdb.dimensions=1536
```

`database-name`、`collection-name`、`kind` は必須です。 `dimensions` を次のように設定します。
埋め込みモデルと一致します。 `create-index=true`と`dimensions`を省略した場合、
スターターは `EmbeddingModel` Bean からそれを推測します。推論には、
明確な Bean、または `@Primary` とマークされた Bean。それ以外の場合、構成は失敗します。
明示的なディメンションが優先されるため、モデル Bean を埋め込む必要はありません。
`create-index=false` (デフォルト) の場合、寸法はオプションです。
デフォルトのインデックス名は `defaultIndexAzureCosmos` のままです。カスタムインデックス名は
`langchain4j.azure.documentdb.index-name`で設定してください。他のデフォルトは以下と一致します
プレーン Java ビルダー: `application-name=LangChain4j`、`num-lists=1`、`m=16`、
`ef-construction=64`、`ef-search=40`。
スターターは `AzureDocumentDbEmbeddingStore` Bean を作成し、次の場合にそれを閉じます。
アプリケーション コンテキストがシャットダウンされます。 `connection-string` が設定されている場合、ストア
`MongoClient` Bean が存在する場合でも、独自のクライアントを作成して所有します。それ以外の場合は、
ストアは `MongoClient` Bean を使用し、決して閉じません。豆の所有者、
通常は Spring がそのライフサイクルを処理します。複数のクライアント Bean には
`@Primary` とマークされた候補など、明確な候補。作成されたデフォルトのクライアント
Spring Boot の MongoDB 自動構成は使用されないため、
独自の `MongoClient` Bean を定義しない限り、`connection-string`。
Spring Boot 3 では、クラスパス上の MongoDB ドライバーも Spring Boot の
独自の MongoDB 自動構成。`localhost:27017` のデフォルト クライアントを作成します。
ストアはそのクライアントを決して使用しません。アプリケーションが MongoDB を使用しない場合は、
それを除外します:
```properties
spring.autoconfigure.exclude=org.springframework.boot.autoconfigure.mongo.MongoAutoConfiguration
```

`langchain4j.azure.documentdb.enabled=false` を設定して自動構成を無効にします。
独自の `AzureDocumentDbEmbeddingStore` Bean の定義も優先されます。
## # 手動 Bean 構成スターターを使用せずにストアを構成するには、プレーンな Java 依存関係を使用し、
これを Spring 構成クラスに明示的に登録します。
```java
@Bean(destroyMethod = "close")
AzureDocumentDbEmbeddingStore embeddingStore() {
    return AzureDocumentDbEmbeddingStore.builder()
            .connectionString(System.getenv("AZURE_DOCUMENTDB_CONNECTION_STRING"))
            .databaseName("my-database")
            .collectionName("my-collection")
            .createIndex(true)
            .kind(AzureDocumentDbEmbeddingStore.VectorIndexType.VECTOR_HNSW)
            .dimensions(1536)
            .build();
}
```

Spring は、アプリケーションが終了すると、このストアとその内部で作成されたクライアントを閉じます。
コンテキストがシャットダウンします。
## API- `AzureDocumentDbEmbeddingStore`

## Azure CosmosDB Mongo vCore からの移行以前に `langchain4j-azure-cosmos-mongo-vcore` モジュールを使用していた場合は、
移行は次の内容で構成されます。
1. アーティファクト ID の置き換え
   `langchain4j-azure-cosmos-mongo-vcore` と `langchain4j-azure-documentdb`。
2. `AzureCosmosDbMongoVCoreEmbeddingStore` への参照を次のように置き換えます。
   `AzureDocumentDbEmbeddingStore` とへのインポートの更新
   `dev.langchain4j.store.embedding.azure.documentdb`パッケージ。
3. ベクトルインデックスの種類を設定し、インデックス作成時に明示的に設定する
   埋め込みモデルに一致する寸法。
4. 上で説明したように、クライアントのライフサイクルを管理します。
Spring Boot アプリケーションの場合は、一致する置換スターターを使用します。
| Spring Boot バージョン |レガシーアーティファクト |置換アーティファクト |
|---------------------|-----------------|----------------------|
| 3 | `langchain4j-azure-cosmos-mongo-vcore-spring-boot-starter` | `langchain4j-azure-documentdb-spring-boot-starter` |
| 4 | `langchain4j-azure-cosmos-mongo-vcore-spring-boot4-starter` | `langchain4j-azure-documentdb-spring-boot4-starter` |
プロパティの接頭辞の名前を `langchain4j.azure.cosmos-mongo-vcore` から に変更します。
`langchain4j.azure.documentdb`、接続、データベース、コレクションを保存します。
カスタムインデックス設定。 `kind` を明示的に構成します: 従来のスターターがデフォルト設定されました
`vector-ivf` なので、設定しない場合は `langchain4j.azure.documentdb.kind=vector-ivf` を設定してください
既存のインデックスを引き続き使用するように構成しました。インデックスを作成するときに設定します。
`dimensions` または `EmbeddingModel` Bean を指定します。従来のデフォルトの 1536 いいえ
それ以上が適用されます。
新しいスターターを追加する場合は、レガシースターターを取り外してください。それ以外の場合は、両方とも
ストア Bean を埋め込みます。
以前に DocumentDB ストア Bean を手動で登録した場合は、その Bean を削除します
スターターに構成させるか、独自の構成を使用し続けるためにそのままにしておきます。
接続文字列、データベース、コレクション、保存されたドキュメントの形状、およびデフォルト
インデックス名 (`defaultIndexAzureCosmos`) は変更されません。既存のデータとインデックス
書き直す必要はありません。