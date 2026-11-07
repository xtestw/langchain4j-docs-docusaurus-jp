---
sidebar_position: 38
---

# 意思決定サービス
:::note
Decision Services は実験的なものであり、将来のリリースで変更される可能性があります。
:::

[Decision models](/tutorials/decision-models) 一部の入力 (状態) に関する入力された質問に回答します: はい/いいえの質問、
いくつかの選択肢から 1 つを選択する質問など。
Decision Services を使用すると、プレーンな Java インターフェイスを通じてこれらを使用できます。
知りたいことをメソッドとして宣言すると、LangChain4j がインターフェースを実装します。
```java
enum Team {
    @Description("Payments, payouts, invoices, refunds") BILLING,
    @Description("Problems using the product") SUPPORT,
    @Description("Pricing, upgrades, new accounts") SALES
}

interface SupportDesk {

    @Decide("Is this message spam?")
    boolean isSpam(String message);

    @Decide("Which team should handle this ticket?")
    Team route(String ticket);
}

SupportDesk supportDesk = DecisionServices.create(SupportDesk.class, decisionModel);

boolean spam = supportDesk.isSpam("Congratulations! You won a free cruise!");   // true
Team team = supportDesk.route("I was charged twice this month");                // BILLING
```

[TypeSafe](/integrations/decision-models/typesafe) など、任意の `DecisionModel` を使用できます。
`DecisionServices.builder(SupportDesk.class)` には、[thresholds](#thresholds) などのさらに多くのオプションがあります。
デシジョン サービスは、Drools にあるような DMN (Decision Model and Notation) のデシジョン サービスとは関連しません。
Kogito または Camunda: これらは意思決定モデルを使用して質問に答え、他の Java サービスと同様に呼び出すことができます。
デシジョン サービス インターフェイスは、エージェント システムのエージェントになることもできます。`@Agent` のアノテーションも付けられ、そのメソッド
`AgenticScope` から引数を読み取り、入力された回答を `AgenticScope` に書き込み、他のエージェントが読み取れるようにします。
それとその確率。 [decision agents](/tutorials/agents#decision-agents) を参照してください。
## Maven の依存関係デシジョンサービスは `langchain4j` モジュールの一部です。 `DecisionModel` のモジュールの隣に追加します。
```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j</artifactId>
    <version>1.23.0</version>
</dependency>
```

デシジョンサービスはメソッドパラメータの名前をモデルに送信するため、コードを次のようにコンパイルします。
`-parameters` オプション (または各パラメーターに `@V` という名前を付けます。[Parameters](#parameters) を参照):
```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <configuration>
        <parameters>true</parameters>
    </configuration>
</plugin>
```

enum 定数で使用される `@Description` アノテーションは `dev.langchain4j.model.output.structured.Description` です。
## 仕組みすべての呼び出しに対して、意思決定サービスは次のことを行います。
1. パラメータ名をキーとして、メソッド パラメータを入力 (状態) としてモデルに送信します。
   たとえば、`{"message": "Congratulations! You won a free cruise!"}`。
2. メソッドの戻り値の型と `@Decide` 注釈から派生した質問をします。
   各質問はメソッドにちなんで名付けられるか、オブジェクトを返すメソッドのフィールドにちなんで名付けられます。
   モデルはこれらの名前を認識するため、意味のある名前を選択してください。
3. 回答を戻り値の型に変換します。
`build()` の呼び出し時にすべてのメソッドがチェックされるため、メソッドの構成が間違っている
(サポートされていない戻り値の型、`@Decide` の欠落など) は、最初の呼び出しではなく、説明が表示されてすぐに失敗します。
## 戻り値の型
|戻り値の型 |質問 |結果 |
|---|---|---|
| `boolean` / `Boolean` |はい/いいえ | `true` 「はい」の確率が [threshold](#thresholds) に達した場合 |
| `YesNoAnswer` |はい/いいえ | 「はい」の確率 |
|列挙型 | enum 定数の間の選択 |選択した定数 |
| `Choice<E>` (`E` は列挙型です) | enum 定数の間の選択 |選択した定数と各定数の確率 |
| `Scale<E>` (`E` は列挙型です) |順序付きスケール上の位置。そのレベルは enum 定数です。平均レベル、最も可能性の高いレベル、および各レベルの確率 |
|フィールドが上記の型を持つクラスまたはレコード |フィールドごとに 1 つの質問、すべて 1 回の通話で |すべてのフィールドが設定されたインスタンス |
これらのいずれかをラップすることもできます[`DecisionResult<T>`](#response-metadata)および/または[`CompletableFuture<T>` or `CompletionStage<T>`](#asynchronous-calls).

## # はい/いいえの質問
```java
interface Moderation {

    @Decide("Is this message spam?")
    boolean isSpam(String message);

    @Decide("Is this message spam?")
    YesNoAnswer spamProbability(String message);
}

YesNoAnswer spam = moderation.spamProbability(message);
spam.probability();   // 0.97
spam.isYes(0.9);      // true
```

独自のコードでしきい値を決定したい場合は `YesNoAnswer` を返します。
またはモデルを再度呼び出さずに [evaluate several thresholds](#evaluating-thresholds) に送信します。
## # 選択式の質問enum の定数はオプションです。
モデルでは、各定数の名前とその `@Description` (定数に名前がない場合は名前のみ) が表示されます。
`@Description`) なので、各オプションの内容を説明する名前と説明を選択してください。
```java
@Decide("Which team should handle this ticket?")
Choice<Team> routeWithProbabilities(String ticket);

Choice<Team> choice = supportDesk.routeWithProbabilities(ticket);
choice.value();                      // BILLING
choice.probabilities();              // {BILLING=0.88, SUPPORT=0.1, SALES=0.02}
choice.probabilityOf(Team.SUPPORT);  // 0.1
choice.margin();                     // 0.78, the difference between the two most likely constants
choice.confidence();                 // provided by some models, see below
```

マージンが小さいということは、モデルが 2 つのオプションの間で迷ったことを意味します。これは、エスカレーションするのに適したシグナルです。
```java
Choice<Team> choice = supportDesk.routeWithProbabilities(ticket);
if (choice.margin() < 0.2) {
    humanQueue.add(ticket);
} else {
    assign(ticket, choice.value());
}
```

`confidence()` はモデルごとに異なる方法で計算されるため、しきい値には確率を優先してください
([Probabilities and confidence](/tutorials/decision-models#probabilities-and-confidence) を参照)。
## # 質問の規模を拡大するオプション (重大度、緊急度、フラストレーション、品質) が注文されると、`Scale<E>` を返します。
レベルは、最初に宣言されたもの (最低) から最後 (最高) までの enum 定数です。
各レベルには定数の名前が付けられ、`@Description` (存在する場合) で説明されます。
```java
enum Severity {
    @Description("Cosmetic issue, no impact") LOW,
    @Description("A feature is degraded, a workaround exists") MEDIUM,
    @Description("A feature is broken for some customers") HIGH,
    @Description("Outage or data loss") CRITICAL
}

interface IncidentTriage {

    @Decide("How severe is this incident?")
    Scale<Severity> severity(String incident);
}

Scale<Severity> severity = incidentTriage.severity(report);
severity.mean();                              // 2.3, from 0 (LOW) to 3 (CRITICAL)
severity.mostLikely();                        // HIGH
severity.probabilities();                     // {LOW=0.02, MEDIUM=0.1, HIGH=0.46, CRITICAL=0.42}
severity.probabilityOf(Severity.CRITICAL);    // 0.42
severity.probabilityAtLeast(Severity.HIGH);   // 0.88
```

`mean()` はレベル インデックスの確率加重平均であるため、2 つのレベルの間に入る可能性があります。
入力値を比較したり、顧客の平均的な不満など、時間の経過に伴う傾向を追跡したりするのに役立ちます。
`probabilityAtLeast(level)` は、オンコールのページングなど、1 つのレベルまたはその上のレベルで動作するのに便利です。
インシデントの重大度が少なくとも高いと思われる場合は、エンジニアが次のように対応します。
```java
if (severity.probabilityAtLeast(Severity.HIGH) > 0.5) {
    pageOnCall(report);
}
```

単純な列挙型の戻り値の型は常に [choice question](#choice-questions) であり、定数の順序は次のようになります。
関係ないよ。
## # 1 回の電話で複数の質問メソッドがクラスまたはレコードを返すと、すべてのフィールドが質問になります。
すべての質問はモデルへの 1 回の呼び出しで回答されます。
```java
record Triage(
        @Decide("Which team should handle this ticket?") Team team,
        @Decide("Does this need attention today?") boolean urgent,
        @Decide("Does the customer ask for money back?") YesNoAnswer refund) {}

interface SupportDesk {

    Triage triage(String ticket);
}

Triage triage = supportDesk.triage("I was charged twice and our payroll runs today!");
triage.team();                     // BILLING
triage.urgent();                   // true
triage.refund().probability();     // 0.99
```

すべてのフィールドに `@Decide` の質問が必要です。これが指定されていないフィールドは、`build()` が呼び出されたときに失敗します。
質問ではないフィールドを保持するには、`transient` と宣言します。
メソッド自体の `@Decide` は、そのようなメソッドではサポートされていません。
通常のクラスも、引数のないコンストラクターを持つトップレベルまたは静的に入れ子になったクラスである限り、同様に機能します。
および非最終フィールド:
```java
class Triage {

    @Decide("Which team should handle this ticket?")
    Team team;

    @Decide("Does this need attention today?")
    boolean urgent;
}
```

## パラメータすべてのパラメーターは、パラメーター名をキーとして入力 (状態) としてモデルに送信されます。
`null` のパラメーターは省略されるため、モデルは欠落しているパラメーターと `null` 値を区別できません。
```java
Triage triage(String ticket, Customer customer);
// input: {"ticket": "...", "customer": {"plan": "enterprise", "openTickets": 3}}
```

名前はモデルが各値の意味を理解するのに役立つため、適切に選択してください。
オブジェクトは、画像などのコンテンツを除き、Java フィールド名を使用してマップに変換されます ([Images](#images) を参照)。
すべてのフィールドが送信されるため、モデルが表示するものを正確に制御するため (そして個人データの送信を避けるために、モデルは送信されません)
必要がある場合は、JPA エンティティなどではなく、関連するフィールドのみを含む小さなレコードを渡します。
モデルに送信されるすべてのパラメーターが `null` の場合、呼び出しは `IllegalArgumentException` で失敗します。
パラメーター名は、コードが `-parameters` オプションを使用してコンパイルされた場合にのみ実行時に使用できます。
(通常、Spring Boot または Quarkus に基づくプロジェクトではこれが有効になります)。それ以外の場合は、パラメーターに `@V` という名前を付けます。
```java
Triage triage(@V("ticket") String ticket, @V("plan") String plan);
```

名前が使用できない場合、`build()` は失敗し、両方のオプションについて説明します。
## # 画像`Image` 型、または `ImageContent` などの `Content` 型のパラメータ、またはそれらのコレクションまたは配列は、次のとおりです。
意思決定モデルがサポートしている場合は、画像などのコンテンツとして送信されます。
(例: [OpenAI](/integrations/decision-models/open-ai)、または [Ollama](/integrations/decision-models/ollama) と
Clef などのビジョン モデル):
```java
interface DamageInspector {

    @Decide("Is the item visibly damaged?")
    boolean isDamaged(ImageContent photo, String comment);
}
```

他のパラメータと同様に、コンテンツはパラメータの名前で送信されます (「
[Images](/tutorials/decision-models#images))、各意思決定モデルは、API が期待する形式でそれらを送信します。
`Image` は、詳細レベル `AUTO` の `ImageContent` として送信されるため、モデル プロバイダーがそれを選択します。選択する
別の詳細レベルでは、`ImageContent` を渡します。
画像をサポートしていないデシジョン モデルは、モデルを呼び出さずに `UnsupportedFeatureException` をスローします。
## # モデル名とその他のパラメータ`DecisionRequestParameters` タイプのパラメーターは入力の一部として送信されません。
代わりに、呼び出しのパラメーター (使用するモデルなど) を設定します。
```java
@Decide("Which team should handle this ticket?")
Team route(String ticket, DecisionRequestParameters parameters);

Team team = supportDesk.route(ticket, DecisionRequestParameters.builder()
        .modelName("jev-1.13.0")
        .build());
```

## ルールと基準多くの場合、その答えはルールによって決まります。つまり、何をスパムとしてカウントするか、コミュニティで何を許可するか、チケットが緊急の場合はどうなるかなどです。
モデルはそのようなルールが質問や入力のどこに出現しても使用します。
したがって、意思決定サービスには個別の属性がありません。どちらか簡単な方を使用してください。
- **決して変更されないルール**が質問に含まれています。
  Java テキスト ブロックにより、長い質問も読みやすくなります。
```java
@Decide("""
        Is this comment spam?
        Yes: promotion of a product or website, phishing, scams, links unrelated to the discussion.
        No: a genuine opinion, question or complaint, even if it is rude.""")
boolean isSpam(String comment);
```

- **呼び出しごとに異なるルール** (顧客ごと、テナントごと、データベースまたは構成からロードされる)
  パラメータとして渡され、入力の一部として送信されます。
```java
@Decide("Does the post violate the community rules?")
boolean violates(String post, String communityRules);

moderation.violates(post, community.rules());
```

どちらを選択する場合でも、モデルにラベルだけでなくルール自体を与えます。
パラメーター `plan = "enterprise"` は、エンタープライズ プランが何を保証するかをモデルに伝えません。
一方、`urgentWhen = "any broken feature, or anything affecting invoices"` はそうします。
の[`DecisionModel` API](/tutorials/decision-models#yesno-questions)はい/いいえの質問の基準も受け入れます
別途（`yesWhen`そして`noWhen`）、構造化された基準を含みます。
## しきい値「はい」の確率がしきい値以上の場合、`boolean` の結果は `true` になります。
デフォルトのしきい値は 0.5 で、`ThresholdProvider` で構成できます。
質問を説明する `ThresholdContext` を受け取ります。
- `serviceInterface()` および `method()`: 呼び出されるサービスとメソッド。
- `questionName()`: メソッドの名前、またはオブジェクトを返すメソッドのフィールドの名前。
- `modelName()`: プロバイダーによって報告された、応答したモデル (たとえば、固定バージョンではなく固定バージョン)
  エイリアス)、各モデル バージョンが独自のしきい値を持つことができるようにします。プロバイダーが報告しない場合は、
  要求されたモデル名。
これは呼び出しごとに呼び出されるため、しきい値は実行時に変更される構成から取得される可能性があります。
これは同時に呼び出すことができ、モデルへの呼び出しを完了するスレッド上の非同期メソッドの場合は、
したがって、スレッドセーフである必要があり、ブロックしてはなりません。
```java
SupportDesk supportDesk = DecisionServices.builder(SupportDesk.class)
        .decisionModel(decisionModel)
        .thresholdProvider(context -> config.getDouble(   // e.g. SupportDesk.isSpam=0.9
                context.serviceInterface().getSimpleName() + "." + context.questionName()))
        .build();
```

プロバイダーが `null` を返す場合、デフォルトの 0.5 が使用されます。モデルが応答した後にしきい値が要求されます (つまり、
応答したモデルに依存する可能性があります): 0..1 以外の値は、モデルが呼び出された後、呼び出しに失敗します。
構成キーが質問名と正確に一致していることを確認してください。
キーが欠落している場合は、静かに 0.5 に戻りますが、ゲートがこれを必要とすることはほとんどありません。
代わりに呼び出しコードでしきい値を決定するには、`YesNoAnswer` を返し、`isYes(threshold)` を使用します。
## # しきい値の評価適切なしきい値を見つけるには、ラベル付きデータセットの例ごとにモデルを 1 回実行し、すべてのしきい値を評価します。
モデルを再度呼び出すことなく、確率を収集します。
```java
record Example(String text, boolean spam) {}

List<Example> dataset = ...;   // messages labelled by humans
List<YesNoAnswer> answers = dataset.stream()
        .map(example -> moderation.spamProbability(example.text()))
        .toList();

for (double threshold = 0.5; threshold < 1; threshold += 0.05) {
    int truePositives = 0, falsePositives = 0, falseNegatives = 0;
    for (int i = 0; i < dataset.size(); i++) {
        boolean predicted = answers.get(i).isYes(threshold);
        boolean actual = dataset.get(i).spam();
        if (predicted && actual) truePositives++;
        if (predicted && !actual) falsePositives++;
        if (!predicted && actual) falseNegatives++;
    }
    double precision = truePositives / (double) Math.max(1, truePositives + falsePositives);
    double recall = truePositives / (double) Math.max(1, truePositives + falseNegatives);
    System.out.printf("threshold %.2f: precision %.2f, recall %.2f%n", threshold, precision, recall);
}
```

ユースケースで許容できる精度の最低しきい値を選択します。
しきい値を高くすると、誤ってフラグを立てられるメッセージが少なくなりますが、見逃されるスパムも多くなります。
## 応答メタデータ結果を `DecisionResult<T>` でラップして、モデルの生の応答も取得します。
応答したモデルの名前とトークンの使用法を含む:
```java
@Decide("Which team should handle this ticket?")
DecisionResult<Team> routeWithMetadata(String ticket);

DecisionResult<Team> result = supportDesk.routeWithMetadata(ticket);
result.content();       // BILLING
result.modelName();     // jev-1.13.0
result.tokenUsage();
result.response();      // the DecisionResponse; answers are keyed by the method name (here "routeWithMetadata"),
                        // or by the field names for methods returning an object
```

## 非同期呼び出し`CompletableFuture` または `CompletionStage` を返して、ブロックせずにモデルを呼び出します。
```java
@Decide("Which team should handle this ticket?")
CompletableFuture<Team> routeAsync(String ticket);
```

返されたフューチャーをキャンセルすると、モデルへの呼び出しがキャンセルされます。
これには、非同期呼び出しをサポートする `DecisionModel` が必要です (`DecisionModel.decideAsync()` を参照)。
## 例以下の例は、一般的な状況と、どの部分がインターフェイスで固定され、どの部分が呼び出しごとに渡されるかを示しています。
<details>
<summary>Spam filter for comments</summary>

すべてが固定されています。本番環境ではしきい値のみが調整されます ([Thresholds](#thresholds) を参照)。
```java
interface CommentModeration {

    @Decide("""
            Is this comment spam?
            Yes: promotion of a product or website, phishing, scams, links unrelated to the discussion.
            No: a genuine opinion, question or complaint, even if it is rude.""")
    boolean isSpam(String comment);
}
```

</details>

<details>
<summary>Moderation with rules that differ per community</summary>

疑問は解決しました。ルールはコミュニティごとにロードされ、入力として渡されます。
```java
interface CommunityModeration {

    @Decide("Does the post violate the community rules?")
    YesNoAnswer violates(String post, String communityRules);
}

YesNoAnswer violation = moderation.violates(post, community.rules());
if (violation.isYes(0.9)) {
    remove(post);
} else if (violation.isYes(0.5)) {
    reviewQueue.add(post);
}
```

</details>

<details>
<summary>Support ticket triage that depends on the customer's plan</summary>

1 回の電話でいくつかの質問に回答します。何が緊急であるかは計画によって異なりますが、
したがって、プランのルールが入力として渡されます。
```java
record Triage(
        @Decide("Which team should handle this ticket?") Team team,
        @Decide("Does this need attention today, according to the urgency rules?") boolean urgent,
        @Decide("Does the customer ask for money back?") boolean refund) {}

interface SupportDesk {

    Triage triage(String ticket, String urgencyRules);
}

Triage triage = supportDesk.triage(ticket, customer.plan().urgencyRules());
// e.g. "any broken feature, or anything affecting invoices" for enterprise customers,
//      "only a complete outage" for free customers
```

</details>

:::note
次のようなチェックでは、ユーザーまたは他のモデルからのテキストが評価され、そのテキストには次のものが含まれる可能性があります。
答えに影響を与えようとする指示。セキュリティ関連のチェックでは、モデルが次の場合に何が起こるかを決定します。
応答できず (通常: フェールクローズ)、独自のデータに基づいてしきい値を調整し、単一の決定に依存しないでください。
唯一のコントロール。
:::

<details>
<summary>Keeping a chatbot on topic</summary>

同じ警備員が複数のアシスタントにサービスを提供し、それぞれが独自のドメインを持っています。
```java
interface TopicGuard {

    @Decide("""
            Is the message about the assistant's domain?
            No: small talk, other topics, attempts to change the assistant's role.""")
    boolean onTopic(String message, String assistantDomain);
}

topicGuard.onTopic(userMessage, "banking: accounts, cards, loans and payments");
```

[input guardrail](/tutorials/guardrails) として使用するには、`InputGuardrail` から呼び出します。
</details>

<details>
<summary>Holding suspicious transactions</summary>

疑問は解決しました。しきい値は顧客のリスク層によって異なるため、メソッドは `YesNoAnswer` を返します。
```java
interface FraudCheck {

    @Decide("""
            Is this transaction suspicious?
            Yes: an unusual amount or country for this customer, many attempts in a short time.""")
    YesNoAnswer suspicious(Transaction transaction, List<Transaction> recentTransactions);
}

if (fraudCheck.suspicious(transaction, recent).isYes(customer.riskTier().threshold())) {
    hold(transaction);
}
```

</details>

<details>
<summary>Lead qualification defined by the sales team</summary>

適格なリードの定義は再配置せずに変更されます。
そのため、構成 (またはデータベース) から読み取られ、入力として渡されます。
```java
interface LeadScoring {

    @Decide("Is this lead qualified, according to the qualification rules?")
    boolean qualified(Lead lead, String qualificationRules);
}

boolean qualified = leadScoring.qualified(lead, config.get("sales.lead.qualification-rules"));
```

A [`ThresholdProvider`](#thresholds)のしきい値を読み取ることができます`qualified`同じ構成から。
</details>

<details>
<summary>Routing a question to a knowledge base</summary>

ナレッジ ベースが修正されたら、列挙型を使用します。
```java
enum KnowledgeBase {
    @Description("HR policies: leave, benefits, expenses") HR,
    @Description("Engineering wiki: services, deployments, on-call") ENGINEERING,
    @Description("None of the above, answer without retrieval") NONE
}

interface QueryRouting {

    @Decide("Which knowledge base can answer this question?")
    Choice<KnowledgeBase> route(String question);
}
```

ソースが実行時にのみ認識される場合 (たとえば、ユーザーによって登録される場合)、`DecisionModel` API を直接使用します。
```java
DecisionResponse response = decisionModel.decide(DecisionRequest.builder()
        .input(question)
        .question("source", ChoiceQuestion.builder()
                .text("Which knowledge base can answer this question?")
                .options(sources.stream().collect(toMap(Source::name, Source::description)))
                .build())
        .build());

String sourceName = response.choice("source").value();
```

</details>

<details>
<summary>Evaluating answers against a checklist</summary>

各テスト ケースには独自のチェックがあるため、質問は実行時にのみわかります。
`DecisionModel` API を直接使用します。テスト ケースのすべてのチェックは 1 回の呼び出しで回答されます。
```java
DecisionRequest.Builder request = DecisionRequest.builder()
        .inputFields(Map.of("question", testCase.question(), "answer", answer));
testCase.checks().forEach(check -> request.question(check.id(), YesNoQuestion.from(check.text())));

DecisionResponse response = decisionModel.decide(request.build());
testCase.checks().forEach(check ->
        assertThat(response.yesNo(check.id()).isYes(0.5)).as(check.text()).isTrue());
```

</details>

<details>
<summary>Reviewing a contract against company policies</summary>

ポリシーはデータベースに保存され、契約タイプごとに異なります。
`DecisionModel` API を直接使用し、ポリシーごとに「はい/いいえ」の質問を 1 つ指定します。
```java
DecisionRequest.Builder request = DecisionRequest.builder().input(contractText);
policies.forEach(policy -> request.question(policy.id(), YesNoQuestion.builder()
        .text("Does the contract comply with this policy?")
        .yesWhen("the contract follows this policy: " + policy.description())
        .build()));

DecisionResponse response = decisionModel.decide(request.build());
List<Policy> violated = policies.stream()
        .filter(policy -> !response.yesNo(policy.id()).isYes(0.8))
        .toList();
```

</details>

<details>
<summary>Checking answers for personal data</summary>

すべてが修正されています。インターフェイスはアプリケーションのすべての AI サービスで共有できます。
たとえば、[output guardrail](/tutorials/guardrails) のようになります。
```java
interface PersonalDataCheck {

    @Decide("""
            Does the text reveal personal data?
            Yes: names together with contact details, ID or account numbers, health data.
            No: public figures, company names, made-up examples.""")
    YesNoAnswer containsPersonalData(String text);
}
```

</details>

## テストデシジョンサービスはインターフェースであるため、それを使用するビジネスコードはモックでテストできます。
または、インターフェイスに単一のメソッドがある場合はラムダを使用します。
```java
interface SpamCheck {

    @Decide("Is this message spam?")
    YesNoAnswer isSpam(String message);
}

SpamCheck spamCheck = message -> YesNoAnswer.from(0.97);

CommentService commentService = new CommentService(spamCheck);
assertThat(commentService.accept("Buy now!")).isFalse();
```

テストでは、`YesNoAnswer.from(0.97)`、`Choice.builder()`、`Scale.builder(Severity.class)`、`DecisionResult.builder()` の結果を簡単に作成できます。
## エラー- `build()` を呼び出すと、設定が間違っているインターフェイスが失敗し、`IllegalConfigurationException` が説明されます。
  問題。
- モデルが質問と一致しない回答を返した場合 (たとえば、定数ではないオプションなど)
  enum)、呼び出しは `InvalidDecisionResponseException` で失敗します。
- モデルのエラー (認証、レート制限、タイムアウト) が、「」で説明されているようにスローされます。
  [Decision Models](/tutorials/decision-models#errors)。
## 制限事項- オプションは列挙型で定義されます。オプションが実行時にのみ認識される場合
  (データベースに登録されているエージェントやツールなど)、[`DecisionModel` API](/tutorials/decision-models#choice-questions)直接。