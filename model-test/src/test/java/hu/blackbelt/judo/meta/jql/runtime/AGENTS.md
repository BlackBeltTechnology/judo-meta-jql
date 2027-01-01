# AGENTS.md — `model-test/src/test/java/hu/blackbelt/judo/meta/jql/runtime`

Tests for the JQL parser, grammar and model loader, run in the `model-test` module.

| File | Purpose |
| --- | --- |
| `JqlDslExecutionContextTest.java` | JUnit test `testJqlReflectiveCreated` builds `JqlDslModelResourceSupport` through its builder with `URI.createFileURI` of `urn:jql.judo-meta-jql`. The body has no assertion and a `// Build model here` comment. |
| `JqlDslGrammarTest.xtend` | Xtext grammar tests, one `def void` per feature: literals (string, numeric, date, time, timestamp), operators, `ifElse`, `navigation`, `functions`, `functionsLambda`, `typeFunctions`, `enumLiteral`. Each test parses a string and asserts its value or AST shape. |
| `JqlDslModelLoaderTest.java` | JUnit test `loadJqlModel` for loading a JQL model through `JqlDslModel`. |
| `JqlDslParserTest.java` | JUnit tests `testLoadFile`, `testLoadStream`, `testLoadString`, `testParseFile`, `testParseStream`, `testParseString`. `validateResource` asserts no issues; `validateExpression` asserts a `BinaryOperation` root. |
