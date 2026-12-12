---
sidebar_position: 22
---

# Redis {#redis}

https://redis.io/


## Maven依存関係 {#maven-dependency}

LangChain4jでRedisを使用するには、プレーンJavaまたはSpring Bootアプリケーションで使用できます。

### プレーンJava {#plain-java}

:::note
`1.0.0-beta1`以降、`langchain4j-redis`は`langchain4j-community`に移行し、
`langchain4j-community-redis`に名前が変更されました。
:::

`1.0.0-beta1`より前：

```xml

<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-redis</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```

`1.0.0-beta1`以降：

```xml

<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-community-redis</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```

### Spring Boot {#spring-boot}

:::note
`1.0.0-beta1`以降、`langchain4j-redis-spring-boot-starter`は`langchain4j-community`に移行し、
`langchain4j-community-redis-spring-boot-starter`に名前が変更されました。
:::

`1.0.0-beta1`より前：

```xml

<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-redis-spring-boot-starter</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```

`1.0.0-beta1`以降：

```xml

<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-community-redis-spring-boot-starter</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```

または、BOMを使用して依存関係を一貫して管理することもできます：

```xml

<dependencyManagement>
    <dependencies>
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


## API {#apis}

- `RedisEmbeddingStore`


## 例 {#examples}

- [RedisEmbeddingStoreExample](https://github.com/langchain4j/langchain4j-examples/blob/main/redis-example/src/main/java/RedisEmbeddingStoreExample.java)
