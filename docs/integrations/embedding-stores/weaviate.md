---
sidebar_position: 27
---

# Weaviate {#weaviate}

https://weaviate.io/

## Maven依存関係 {#maven-dependency}

```xml

<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-weaviate</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```

## API {#apis}

- `WeaviateEmbeddingStore`

## 使い方 {#usage}

|         パラメータ         | 説明                                                                                                                      | 必須/任意                      |
|:-------------------:|-------------------------------------------------------------------------------------------------------------------------|----------------------------|
|      `apiKey`       | Weaviate の API キー。ローカルデプロイでは不要です。                                                                                       | 任意                         |
|      `scheme`       | クラスター URL のスキーム（例："https"）。Weaviate クラスターの Details で確認できます。                                                            | 必須                         |
|       `host`        | クラスター URL のホスト（例："langchain4j-4jw7ufd9.weaviate.network"）。Weaviate クラスターの Details で確認できます。                               | 必須                         |
|       `port`        | ポート（例：8080）。                                                                                                            | 任意                         |
|    `objectClass`    | 保存するオブジェクトクラス（例："MyGreatClass"）。大文字で始まる必要があります。                                                                        | 任意（デフォルト：`Default`）        |
|     `avoidDups`     | `true`（デフォルト）の場合、`WeaviateEmbeddingStore` は指定されたテキストセグメントに基づいてハッシュ化された ID を生成し、DB 内の重複エントリを回避します。false の場合は、ランダムな ID が生成されます。 | 任意（デフォルト：`true`）           |
| `consistencyLevel`  | 一貫性レベル：`ONE`、`QUORUM`（デフォルト）、または `ALL`。詳細は[こちら](https://weaviate.io/developers/weaviate/concepts/replication-architecture/consistency#tunable-write-consistency)を参照してください。 | 任意（デフォルト：`QUORUM`）         |
| `useGrpcForInserts` | バッチ挿入のみ HTTP の代わりに GRPC を使用します。検索には引き続き HTTP の設定が必要です。                                                                 | 任意                         |
|    `securedGrpc`    | GRPC 接続が保護（セキュア）されているかどうか。                                                                                             | 任意                         |
|     `grpcPort`      | ポート（例：50051）。                                                                                                           | 任意                         |
|   `textFieldName`   | `TextSegment` のテキストを格納するフィールドの名前。                                                                                       | 任意（デフォルト：`text`）           |
| `metadataFieldName` | `Metadata` エントリを格納するフィールドの名前。空文字列（`""`）に設定すると、`Metadata` エントリはルートオブジェクトに格納されます。ルートオブジェクトを使用する場合は、`metadataKeys` の使用を推奨します。 | 任意（デフォルト：`_metadata`）      |
|   `metadataKeys`    | 永続化するメタデータキー。                                                                                                           | 任意                         |

## メタデータによるフィルタリング {#filtering-by-metadata}

`WeaviateEmbeddingStore` は、メタデータによる検索結果のフィルタリングをサポートしていません。
`EmbeddingSearchRequest` にフィルタを渡すと `UnsupportedFeatureException` がスローされます。
`removeAll(Filter)` によるフィルタでの埋め込み削除はサポートされています。

## Weaviate 1.39 以降 {#weaviate-139-and-newer}

バージョン 1.39 以降、Weaviate はコレクションを自動作成する際、オブジェクトの埋め込みを
*名前付きベクトル*（`default` という名前）に格納します。それ以前のバージョンの Weaviate では、
代わりに名前のない単一のベクトルを使用していました。

`langchain4j-weaviate` の `1.19.0-beta29` 以前は、名前のない単一のベクトルのみを読み取ります。
このバージョンを Weaviate 1.39 以降で作成されたコレクションで使用すると、
すべての検索結果で `EmbeddingMatch.embedding()` が空になります。スコア、ID、
`TextSegment` とその `Metadata` は正しく返されるため、この問題はアプリケーションが
マッチの埋め込みを使用する場合にのみ関係します。

この問題は `1.20.0-beta30` で修正されており、両方のレイアウトを読み取ります。
以前のバージョンで保存された埋め込みも返されるため、変更は不要です。

`1.19.0-beta29` 以前では、`WeaviateEmbeddingStore` を使用する前に、
コレクションを自分で作成し、名前付きベクトルなしで設定してください。

```java
WeaviateClient client = new WeaviateClient(new Config("https", "my-cluster.weaviate.network"));

client.schema().classCreator()
        .withClass(WeaviateClass.builder()
                .className("MyGreatClass")
                .vectorizer("none")
                .build())
        .run();
```

通常の HTTP リクエストでも同じことができます。

```shell
curl -X POST https://my-cluster.weaviate.network/v1/schema \
  -H 'Content-Type: application/json' \
  -d '{"class": "MyGreatClass", "vectorizer": "none"}'
```

Weaviate 1.38 以前で作成されたコレクションは影響を受けません。

## 例 {#examples}

- [WeaviateEmbeddingStoreExample](https://github.com/langchain4j/langchain4j-examples/blob/main/weaviate-example/src/main/java/WeaviateEmbeddingStoreExample.java)
