---
sidebar_position: 2
---

# GraalVM Polyglot/Truffle {#graalvm-polyglottruffle}

:::danger
⚠️ セキュリティ警告：高リスクなコード実行

このモジュールは GraalVM を介して任意の Python/JavaScript コードを実行可能にするため、本質的に危険です。

❗ 本番環境では使用しないでください！
:::

## Maven依存関係 {#maven-dependency}

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-code-execution-engine-graalvm-polyglot</artifactId>
    <version>1.25.0-beta35</version>
</dependency>
```

## API {#apis}

- `GraalVmJavaScriptExecutionEngine`
- `GraalVmJavaScriptExecutionTool`
- `GraalVmPythonExecutionEngine`
- `GraalVmPythonExecutionTool`


## 戻り値 {#return-value}

`execute(String code)` は、コードが stdout と stderr に出力した内容と、コードが評価された値の両方を含む
単一の文字列を返します。

値の評価のみを行うコードは、その値を返します。

```java
engine.execute("40 + 2");
// 42
```

出力のみを行うコードは、出力された内容の先頭に `Output:` を付けて返します。

```java
engine.execute("print('hello')");
// Output:
// hello
```

両方を行うコードは、出力内容に続けて値を返します。

```java
engine.execute("print('hello')\n42");
// Output:
// hello
// Result:
// 42
```

出力も値の評価も行わないコードは、空文字列を返します。

```java
engine.execute("x = 1");
// (empty string)
```

コードが失敗した場合は `PolyglotException` がスローされ、
失敗する前にコードが出力した内容は失われます。


## 例 {#examples}

- [GraalVmJavaScriptExecutionEngineTest](https://github.com/langchain4j/langchain4j/blob/main/code-execution-engines/langchain4j-code-execution-engine-graalvm-polyglot/src/test/java/dev/langchain4j/code/graalvm/GraalVmJavaScriptExecutionEngineTest.java)
- [GraalVmJavaScriptExecutionToolIT](https://github.com/langchain4j/langchain4j/blob/main/code-execution-engines/langchain4j-code-execution-engine-graalvm-polyglot/src/test/java/dev/langchain4j/agent/tool/graalvm/GraalVmJavaScriptExecutionToolIT.java)
- [GraalVmPythonExecutionEngineTest](https://github.com/langchain4j/langchain4j/blob/main/code-execution-engines/langchain4j-code-execution-engine-graalvm-polyglot/src/test/java/dev/langchain4j/code/graalvm/GraalVmPythonExecutionEngineTest.java)
- [GraalVmPythonExecutionToolIT](https://github.com/langchain4j/langchain4j/blob/main/code-execution-engines/langchain4j-code-execution-engine-graalvm-polyglot/src/test/java/dev/langchain4j/agent/tool/graalvm/GraalVmPythonExecutionToolIT.java)
