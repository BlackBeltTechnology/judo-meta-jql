# AGENTS.md — `model/src/main/java/hu/blackbelt/judo/meta/jql`

Xtext grammar and generated-language bootstrap for the JQL DSL (`hu.blackbelt.judo.meta.jql.JqlDsl`). Generated Java goes to `xtext-gen`, not here. The JCL grammar extends this one.

| File | Purpose |
| --- | --- |
| `JqlDsl.xtext` | JQL grammar, hidden `SL_COMMENT`, `ML_COMMENT`, `WS`. Expression precedence from `SwitchExpression` down to `PrimaryExpression`; also `FunctionCall`, `NavigationExpression`, `Literal` rules and `QualifiedName`. |
| `JqlDslRuntimeModule.xtend` | Guice runtime module. Overrides `bindIValueConverterService()` to bind `JqlTerminalConverters`. |
| `JqlDslStandaloneSetup.xtend` | Standalone setup. Static `doSetup()` creates the injector and registers EMF types. |
