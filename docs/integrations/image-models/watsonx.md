---
sidebar_position: 10
---

# ワトソンx.ai- [watsonx.ai API Reference](https://cloud.ibm.com/apidocs/watsonx-ai)
- [watsonx.ai Java SDK](https://github.com/IBM/watsonx-ai-java-sdk)
- [watsonx.ai Java SDK documentation](https://ibm.github.io/watsonx-ai-java-sdk/services/model-gateway/image-generation)
## Maven の依存関係
```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-watsonx</artifactId>
    <version>1.23.0-beta33</version>
</dependency>
```

## モデルゲートウェイイメージ生成は、IBM watsonx.ai **モデル ゲートウェイ**を介してのみ利用できます。これは、OpenAI と互換性のあるイメージ エンドポイントを公開し、そこに登録されているプロバイダーがホストするモデルにリクエストをルーティングします。対応する基礎モデルがないため、`WatsonxGatewayImageModel` がこの統合の唯一のイメージ モデルです。
> **注:** ゲートウェイは使用前に管理者によって設定されている必要があります。渡すすべての `modelName` は、ゲートウェイにすでに登録されている ID である必要があります。
## WatsonxGatewayImageModel`WatsonxGatewayImageModel` は、LangChain4j `ImageModel` インターフェイスを実装します。インスタンスを作成するには、次のように指定します。
- `baseUrl(...)` – IBM Cloud エンドポイント URL (`String`、`URI`、または `CloudRegion` として)
- `apiKey(...)` – IBM Cloud IAM API キー (または `.authenticator(...)` 経由の完全な `Authenticator`)
- `modelName(...)` – ゲートウェイに登録されている、OpenAI スタイルで記述されたイメージ モデル ID
`projectId` または `spaceId` は必要ありません。ゲートウェイは独自にモデルを解決します。
```java
import com.ibm.watsonx.ai.CloudRegion;
import dev.langchain4j.data.image.Image;
import dev.langchain4j.model.image.ImageModel;
import dev.langchain4j.model.watsonx.WatsonxGatewayImageModel;

ImageModel imageModel = WatsonxGatewayImageModel.builder()
    .baseUrl(CloudRegion.FRANKFURT)
    .apiKey("your-api-key")
    .modelName("gpt-image-1")
    .build();

Image image = imageModel.generate("A futuristic city at sunset").content();
```

## # 複数のイメージの生成
```java
Response<List<Image>> response = imageModel.generate("A futuristic city at sunset", 3);

for (Image image : response.content()) {
    System.out.println(image.base64Data());
}
```

リクエストごとに受け入れられる画像の数はモデルによって異なるため、あるモデルで許可されている値が別のモデルでは拒否される可能性があります。
## # 生成された画像の保存画像は、モデルと要求された応答形式に応じて、リンクまたは Base64 データとして返されます。
```java
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.Base64;

Image image = imageModel.generate("A futuristic city at sunset").content();

if (image.base64Data() != null) {
    Files.write(Path.of("image.png"), Base64.getDecoder().decode(image.base64Data()));
} else {
    System.out.println(image.url());
}
```

モデルが生成したイメージの形式を報告する場合、`mimeType()` はそれを伝えます (例: `image/png`)。
## パラメータすべてのパラメーターはビルダーで一度設定でき、すべてのリクエストに適用されます。
|ビルダーメソッド |説明 |
|---|---|
| `background(...)` |生成された画像の背景、`TRANSPARENT`、`OPAQUE`、または `AUTO`。透明度には、それをサポートする出力形式が必要なので、`PNG` または `WEBP` |
| `moderation(...)` |生成された画像がどの程度厳密にフィルタリングされるか、`LOW` または `AUTO` |
| `outputCompression(...)` | 0 ～ 100 の圧縮レベル。`JPEG` および `WEBP` 形式でのみ受け入れられます。
| `outputFormat(...)` |生成されたイメージのファイル形式、`PNG`、`JPEG`、`WEBP`、または `AUTO` |
| `quality(...)` |生成された画像の品質、`AUTO`、`HIGH`、`MEDIUM`、`LOW`、`HD` または `STANDARD` |
| `responseFormat(...)` |画像の返し方、リンクの場合は `URL`、Base64 データの場合は `B64_JSON` |
| `size(...)` |生成されたイメージのサイズ (例: `SIZE_1024X1024`)
| `style(...)` |生成された画像の視覚スタイル、`VIVID` または `NATURAL` |
| `user(...)` |エンドユーザーの識別子。不正行為の監視に使用されます。
それぞれには、`String` を受け取るオーバーロードもあり、列挙型がまだカバーしていない値に役立ちます。
```java
import com.ibm.watsonx.ai.gateway.image.ModelGatewayImageParameters.OutputFormat;
import com.ibm.watsonx.ai.gateway.image.ModelGatewayImageParameters.Quality;
import com.ibm.watsonx.ai.gateway.image.ModelGatewayImageParameters.Size;

ImageModel imageModel = WatsonxGatewayImageModel.builder()
    .baseUrl(CloudRegion.FRANKFURT)
    .apiKey("your-api-key")
    .modelName("gpt-image-1")
    .size(Size.SIZE_1024X1024)
    .quality(Quality.LOW)
    .outputFormat(OutputFormat.PNG)
    .build();
```

## # リクエストごとのパラメータ`ModelGatewayImageParameters` を介してリクエストごとに同じ値を渡すことができます。指定されたパラメータはビルダーに設定されているパラメータを置き換えますが、それらはマージされません。
```java
import com.ibm.watsonx.ai.gateway.image.ModelGatewayImageParameters;

WatsonxGatewayImageModel imageModel = WatsonxGatewayImageModel.builder()
    .baseUrl(CloudRegion.FRANKFURT)
    .apiKey("your-api-key")
    .modelName("gpt-image-1")
    .build();

ModelGatewayImageParameters parameters = ModelGatewayImageParameters.builder()
    .size(Size.SIZE_1024X1024)
    .quality(Quality.HIGH)
    .n(2)
    .build();

Response<List<Image>> response = imageModel.generate("A futuristic city at sunset", parameters);
```

`n` と `partialImages` はここでのみ入手可能で、ビルダーにはありません。画像の数は、`generate(prompt, n)` を介してすでに LangChain4j 画像要求 API の一部であり、エンドポイントが結果をストリーミングしないため、`partialImages` は効果がありません。
## モデル固有の動作ゲートウェイはリクエストをモデルのプロバイダーに転送するため、すべてのパラメーターがすべてのモデルで受け入れられるわけではありません。
|モデル |行動 |
|---|---|
| `gpt-image-1` |常に Base64 データで応答し、`responseFormat` は無視されます。これは、トークンの使用状況を報告する唯一のモデルです。
| `dall-e-3` | `responseFormat` を尊重しており、`image.revisedPrompt()` で読み取れる、改訂されたプロンプトを返す唯一のモデルです。
| `dall-e-2` | `responseFormat` を尊重します。`quality` または `style` はサポートされていません。
パラメータを未設定のままにした場合に適用されるデフォルトは、`url` としての `responseFormat`、`jpeg` としての `outputFormat`、`1024x1024` としての `size`、`auto` としての `quality`、および 1 つの単一画像です。
## トークンの使用法トークンの使用量は、プロンプトのトークンをカウントするモデルによってのみ報告されるため、`response.tokenUsage()` は `null` になる可能性があります。
```java
Response<Image> response = imageModel.generate("A futuristic city at sunset");

if (response.tokenUsage() != null) {
    System.out.println(response.tokenUsage().totalTokenCount());
}
```

## サポートされていない操作エンドポイントはプロンプトからのみ画像を生成するため、`ImageModel` インターフェイスの編集メソッドに対応するものはありません。 `edit(Image, String)` または `edit(Image, Image, String)` を呼び出すと `IllegalArgumentException` がスローされます。
## 認証Watsonx.ai は、`Authenticator` インターフェースを介した認証をサポートしています。
これにより、展開に応じて異なる認証メカニズムを使用できるようになります。
- **IBMCloudAuthenticator** – API キーを使用して **IBM Cloud** で認証します。これは最も単純なアプローチであり、`apiKey(...)` ビルダー メソッドを提供するときに使用されます。
- **CP4DAuthenticator** – **Cloud Pak for Data** 導入で認証します。
- **カスタム認証システム** – `Authenticator` インターフェイスの任意の実装を使用できます。
`WatsonxGatewayImageModel` およびその他のサービス ビルダーは、`.apiKey(...)` を介したショートカット、または `.authenticator(...)` を介した完全な `Authenticator` インスタンスのいずれかを受け入れます。
## # 例
```java
WatsonxGatewayImageModel.builder()
    .baseUrl(CloudRegion.FRANKFURT)
    .apiKey("your-api-key") // Simple IBM Cloud authentication
    .modelName("gpt-image-1")
    .build();

WatsonxGatewayImageModel.builder()
    .baseUrl("https://my-instance-url")
    .authenticator( // For Cloud Pak for Data deployments
        CP4DAuthenticator.builder()
            .baseUrl("https://my-instance-url")
            .username("username")
            .apiKey("api-key")
            .build()
    )
    .modelName("gpt-image-1")
    .build();
```
