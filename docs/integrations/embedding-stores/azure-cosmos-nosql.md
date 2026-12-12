---
sidebar_position: 5
---

# Azure CosmosDB NoSQL {#azure-cosmosdb-nosql}

https://azure.microsoft.com/en-us/products/cosmos-db/


## Maven依存関係 {#maven-dependency}

LangChain4j では、通常の Java アプリケーションまたは Spring Boot アプリケーションで Azure CosmosDB NoSQL を使用できます。

### 通常の Java {#plain-java}

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-azure-cosmos-nosql</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```

### Spring Boot {#spring-boot}

**Spring Boot 3：**

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-azure-cosmos-nosql-spring-boot-starter</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```

**Spring Boot 4** の場合は、代わりに `langchain4j-azure-cosmos-nosql-spring-boot4-starter` を使用してください。
以下の設定プロパティは同じものを使用します。

次に、`application.properties` または `application.yml` で埋め込みストアを設定します。

```properties
langchain4j.azure.cosmos-nosql.endpoint=${AZURE_COSMOS_ENDPOINT}
langchain4j.azure.cosmos-nosql.key=${AZURE_COSMOS_KEY}
langchain4j.azure.cosmos-nosql.database-name=my-database
langchain4j.azure.cosmos-nosql.container-name=my-container
langchain4j.azure.cosmos-nosql.dimensions=1536
```

`dimensions` は、使用する埋め込みモデルに合わせて設定してください。スターターが次元数を推論できる
`EmbeddingModel` Bean が利用可能な場合に限り、省略できます。

`AzureCosmosDbNoSqlEmbeddingStore` Bean は自動的に作成され、次のようにインジェクションできます。

```java
@Autowired
AzureCosmosDbNoSqlEmbeddingStore embeddingStore;
```

## API {#apis}

- `AzureCosmosDbNoSqlEmbeddingStore`


## 例 {#examples}

- [AzureCosmosDbNoSqlEmbeddingStoreIT](https://github.com/langchain4j/langchain4j/blob/main/langchain4j-azure-cosmos-nosql/src/test/java/dev/langchain4j/store/embedding/azure/cosmos/nosql/AzureCosmosDbNoSqlEmbeddingStoreIT.java)
