# AGENTS.md — `model/src/main/java/hu/blackbelt/judo/meta/jql/runtime`

Runtime API for parsing JQL text into `JqlExpression` trees, and terminal value converters for the grammar.

| File | Purpose |
| --- | --- |
| `JqlParseException.java` | Unchecked `RuntimeException` carrying EMF `Diagnostic` list via `getErrors()`. Thrown by `JqlParser.parseString` on parse errors. |
| `JqlParser.java` | `parseFile`, `parseStream`, `parseString` return a copied `JqlExpression` or null when there is no content. `loadJqlFrom*` wrap IO errors in `IllegalStateException`. `parseString(null)` throws NPE: `loadJqlFromString` returns null and `parseString` calls `resource.getErrors()`. |
| `JqlTerminalConverters.java` | Extends `DefaultTerminalConverters`. Provides converters for ID, feature, function, qualified name, date, timestamp, time and measure-name terminals. The ID converter strips a leading `\` and returns null for null input. |
