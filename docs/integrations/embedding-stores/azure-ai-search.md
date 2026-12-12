---
sidebar_position: 3
---

# Azure AI Search {#azure-ai-search}

https://azure.microsoft.com/en-us/products/ai-services/ai-search/


## Maven依存関係 {#maven-dependency}

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-azure-ai-search</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```

## API {#apis}

- `AzureAiSearchEmbeddingStore` - ベクトル検索をサポート
- `AzureAiSearchContentRetriever` - ベクトル検索、全文検索、ハイブリッド検索、およびリランキングをサポート


## 数値に対するメタデータフィルター {#metadata-filters-on-numbers}

`AzureAiSearchEmbeddingStore` と `AzureAiSearchContentRetriever` が作成するデフォルトの
インデックスでは、すべてのメタデータ値はテキストとして保存され、フィルターもテキスト比較として
Azure AI Search に送信されます。そのため、フィルターがメタデータ値と数値を比較する場合
（数値を指定した `isEqualTo`、`isNotEqualTo`、`isGreaterThan`、`isGreaterThanOrEqualTo`、
`isLessThan`、`isLessThanOrEqualTo`、`isIn`、`isNotIn`）、Azure AI Search の結果は
`Filter.test(...)` と同じ数値セマンティクスでアプリケーション内でもう一度チェックされます。
`and`、`or`、`not` を含むフィルター全体がチェックされます。フィルターを満たさないドキュメントは
検索から返されず、その ID は `removeAll(Filter)` にも使用されません：

```java
import static dev.langchain4j.store.embedding.filter.MetadataFilterBuilder.metadataKey;

ContentRetriever retriever = AzureAiSearchContentRetriever.builder()
        .endpoint(endpoint)
        .tokenCredential(tokenCredential)
        .dimensions(1536)
        .embeddingModel(embeddingModel)
        .queryType(AzureAiSearchQueryType.VECTOR)
        .filter(metadataKey("price").isGreaterThan(10))
        .maxResults(5)
        .build();
```

このフィルターでは、テキストとしては `"9"` が `"10"` より大きくても、`price` が `9` の
ドキュメントは返されません。

次の点に注意してください：

- このチェックはドキュメントを削除することしかできません。フィルターを満たすドキュメントでも、
  Azure AI Search がテキストとして比較したために返さなかったものは取得できません。
  たとえば、テキストとしては `"10"` が `"2"` より小さいため、`isGreaterThan(2)` は値が
  `10` のドキュメントを見逃す場合があります。値の桁数が異なる場合や、負数・小数の場合に起こり得ます。
- Azure AI Search が最良の結果を選んだ後でドキュメントが削除されるため、
  検索結果が `maxResults` より少なくなる場合があります。
- 保存値が数値でない場合、`Filter.test(...)` と同様にキーがないものとして扱われます。
  `isEqualTo`、`isGreaterThan`、`isIn` などの数値比較は満たさず、
  `isNotEqualTo` と `isNotIn` は満たします。
- 数値、`String`、`UUID` 以外の値（`Boolean` や日付など）との比較は再チェックできません。
  この場合、フィルターの残りの部分からドキュメントが条件を満たさないと判断できる場合にのみ削除されます。
- ストアがデフォルトのフィルターマッパーとデフォルトインデックスのレイアウトを持つインデックスを
  使用する場合にチェックされます。名前だけで参照する既存インデックスも含まれます。
  独自の `SearchIndex`、または独自の `AzureAiSearchFilterMapper`
  （`DefaultAzureAiSearchFilterMapper` のサブクラスを含む）を設定した場合はチェックされません。
  その場合、Azure AI Search の結果がそのまま使用されます。

## 独自インデックス（bring-your-own index）からのメタデータ {#metadata-from-a-bring-your-own-index}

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

## 例 {#examples}

- [AzureAiSearchEmbeddingStoreIT](https://github.com/langchain4j/langchain4j/blob/main/langchain4j-azure-ai-search/src/test/java/dev/langchain4j/store/embedding/azure/search/AzureAiSearchEmbeddingStoreIT.java)
- [AzureAiSearchContentRetrieverIT](https://github.com/langchain4j/langchain4j/blob/main/langchain4j-azure-ai-search/src/test/java/dev/langchain4j/rag/content/retriever/azure/search/AzureAiSearchContentRetrieverIT.java)
