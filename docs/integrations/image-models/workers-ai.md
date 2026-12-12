---
sidebar_position: 5
---

# Cloudflare Workers AI {#cloudflare-workers-ai}

https://developers.cloudflare.com/workers-ai/


```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-workers-ai</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```

## API {#apis}

- `WorkersAiImageModel`

`WorkersAiImageModel` は base64 データで指定された画像を編集します。URL で指定された画像は
サポートされていません。ローカル画像を編集するには、ファイルの内容から画像を作成します：

```java
Image image = Image.builder()
        .base64Data(Base64.getEncoder().encodeToString(Files.readAllBytes(Path.of("/home/me/cat.png"))))
        .mimeType("image/png")
        .build();
```

画像とマスクはファイルのバイト列として Workers AI へ送信されるため、
Workers AI が形式とサイズをチェックします。


## 例 {#examples}

- [WorkersAiImageModelIT](https://github.com/langchain4j/langchain4j/blob/main/langchain4j-workers-ai/src/test/java/dev/langchain4j/model/workersai/WorkersAiImageModelIT.java)
