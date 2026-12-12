---
sidebar_position: 4
---

# Azure CosmosDB Mongo vCore {#azure-cosmosdb-mongo-vcore}

https://azure.microsoft.com/en-us/products/cosmos-db/

:::warning 非推奨 — Azure DocumentDB に名称変更
Azure CosmosDB for MongoDB vCore は、Microsoft によって
**Azure DocumentDB** にリブランディングされました（https://learn.microsoft.com/en-us/azure/documentdb/ を参照）。

このモジュールは非推奨であり、
[Azure DocumentDB](./azure-documentdb.md) 統合の使用が推奨されます。
従来のモジュールとその Spring Boot スターターは、後方互換性のために引き続き利用可能です。
新規プロジェクトでは DocumentDB 統合を使用してください。既存のプロジェクトは
[移行ガイド](./azure-documentdb.md#migrating-from-azure-cosmosdb-mongo-vcore)に従って移行できます。
:::

## Maven依存関係 {#maven-dependency}

LangChain4j では、通常の Java アプリケーションまたは Spring Boot アプリケーションで Azure CosmosDB Mongo vCore を使用できます。

### 通常の Java {#plain-java}

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-azure-cosmos-mongo-vcore</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```

### Spring Boot {#spring-boot}

**Spring Boot 3：**

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-azure-cosmos-mongo-vcore-spring-boot-starter</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```

**Spring Boot 4** の場合は、代わりに `langchain4j-azure-cosmos-mongo-vcore-spring-boot4-starter` を使用してください。
以下の設定プロパティは同じものを使用します。

次に、`application.properties` または `application.yml` で埋め込みストアを設定します。

```properties
langchain4j.azure.cosmos-mongo-vcore.connection-string=${AZURE_COSMOS_CONNECTION_STRING}
langchain4j.azure.cosmos-mongo-vcore.database-name=my-database
langchain4j.azure.cosmos-mongo-vcore.collection-name=my-collection
langchain4j.azure.cosmos-mongo-vcore.index-name=my-index
langchain4j.azure.cosmos-mongo-vcore.create-index=true
langchain4j.azure.cosmos-mongo-vcore.dimensions=1536
langchain4j.azure.cosmos-mongo-vcore.kind=vector-hnsw
langchain4j.azure.cosmos-mongo-vcore.m=16
langchain4j.azure.cosmos-mongo-vcore.ef-construction=64
langchain4j.azure.cosmos-mongo-vcore.ef-search=40
```

`AzureCosmosDbMongoVCoreEmbeddingStore` Bean は自動的に作成され、次のようにインジェクションできます。

```java
@Autowired
AzureCosmosDbMongoVCoreEmbeddingStore embeddingStore;
```

## API {#apis}

- `AzureCosmosDbMongoVCoreEmbeddingStore`


## 例 {#examples}

- [AzureCosmosDBMongoVCoreEmbeddingStoreIT](https://github.com/langchain4j/langchain4j/blob/main/langchain4j-azure-cosmos-mongo-vcore/src/test/java/dev/langchain4j/store/embedding/azure/cosmos/mongo/vcore/AzureCosmosDBMongoVCoreEmbeddingStoreIT.java)
