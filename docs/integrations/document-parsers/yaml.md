---
sidebar_position: 4
---

# YAML {#yaml}


## Maven 依存関係 {#maven-dependency}

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-document-parser-yaml</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```

## API {#apis}

- `YamlDocumentParser`


## 文書のテキスト {#text-of-the-document}

`YamlDocumentParser` は YAML 文書を読み、Java のマップやリストの `toString()` と同じ形式でテキストを返します。例えば次の YAML 文書は

```yaml
name: John
roles: [admin, user]
```

テキスト `{name=John, roles=[admin, user]}` になります。

YAML ではアンカー（`&name`）とエイリアス（`*name`）で文書の一部から別の部分を参照できます。テキストには各エイリアスの位置で参照内容が再び含まれます。

エイリアス経由で自分自身を含むリストやマップは、Java の `toString()` と同様に `(this Collection)` または `(this Map)` と書かれます。`&a [x, *a]` は `[x, (this Collection)]` になります。`&a [[x, *a]]` のように他の内容を介して自身を含む場合、有限のテキストにできないため `parse` は `RuntimeException` を投げます。

## 文字数の上限 {#maximum-number-of-characters}

エイリアスは内容を繰り返すため、小さな YAML でも長いテキストを生成できます。デフォルトの上限は 10,000,000 文字です。超えると `parse` は `Document` を返さず `RuntimeException` を投げ、例外に上限を示します。

`maxCharacters` で別の上限を設定できます。制限なしにするには `-1` を指定します。

```java
DocumentParser parser = YamlDocumentParser.builder()
        .maxCharacters(-1)
        .build();
```

`-1` は信頼できるソースの文書にのみ使用してください。

`FileSystemDocumentLoader` はディレクトリ読み込み時にこの例外を捕捉し、テキストが長すぎる文書をスキップして警告を記録します。

## 例 {#examples}

- [YamlDocumentParserTest](https://github.com/langchain4j/langchain4j/blob/main/document-parsers/langchain4j-document-parser-yaml/src/test/java/dev/langchain4j/data/document/parser/yaml/YamlDocumentParserTest.java)
