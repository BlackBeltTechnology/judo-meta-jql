# AGENTS.md — `model/src/main/java/hu/blackbelt/judo/meta/jql/formatting2`

Xtext formatter for JQL.

| File | Purpose |
| --- | --- |
| `JqlDslFormatter.xtend` | `AbstractFormatter2` with dispatch `format` for `TernaryOperation` and `BinaryOperation` only. Both just call `format` on their operands and add no whitespace or line-break rules (TODO). |
