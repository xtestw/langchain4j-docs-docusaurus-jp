---
sidebar_position: 3
---

# Azure AI Search

https://azure.microsoft.com/en-us/products/ai-services/ai-search/


## Maven依存関係

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-azure-ai-search</artifactId>
    <version>1.23.0-beta33</version>
</dependency>
```

## API

- `AzureAiSearchEmbeddingStore` - ベクトル検索をサポート
- `AzureAiSearchContentRetriever` - ベクトル検索、全文検索、ハイブリッド検索、およびリランキングをサポート


## 独自インデックス（bring-your-own index）からのメタデータ

デフォルトでは、`AzureAiSearchContentRetriever` と `AzureAiSearchEmbeddingStore` は、自身が書き込む
ネストされた `metadata` フィールドからセグメントのメタデータを読み取ります。フィールドがドキュメントのルートに
保存されている既存のインデックス（`createOrUpdateIndex(false)`）を指定する場合は、
いずれかのビルダーで `metadataFieldNames` を使用して、メタデータとして公開するトップレベルのフィールドを列挙してください。

```java
ContentRetriever retriever = AzureAiSearchContentRetriever.builder()
        .endpoint(endpoint)
        .tokenCredential(tokenCredential)
        .indexName(indexName)
        .createOrUpdateIndex(false)
        .queryType(AzureAiSearchQueryType.FULL_TEXT)
        .metadataFieldNames(List.of("sourcepage", "weburl", "topic", "role"))
        .maxResults(4)
        .build();
```

列挙された各フィールドは、その値が `Metadata` でサポートされている型
（`String`、`Integer`、`Long`、`Float`、`Double`、または `UUID`）である場合に、セグメントの `Metadata` にコピーされます。
存在しない、`null` である、または他の型のフィールド（例：埋め込みベクトル）はスキップされます。フィールドの値が返されるには、
Azure のインデックスでそのフィールドが取得可能（retrievable）としてマークされている必要があります。また、フィールド名が
ネストされた `metadata` 内のキーと一致する場合は、トップレベルの値が優先されます。

このオプションはメタデータの抽出のみを設定します。インデックスのコアとなる ID、
コンテンツ、ベクトル、およびセマンティック検索フィールドに関する既存の要件は変わりません。

## 例

- [AzureAiSearchEmbeddingStoreIT](https://github.com/langchain4j/langchain4j/blob/main/langchain4j-azure-ai-search/src/test/java/dev/langchain4j/store/embedding/azure/search/AzureAiSearchEmbeddingStoreIT.java)
- [AzureAiSearchContentRetrieverIT](https://github.com/langchain4j/langchain4j/blob/main/langchain4j-azure-ai-search/src/test/java/dev/langchain4j/rag/content/retriever/azure/search/AzureAiSearchContentRetrieverIT.java)
