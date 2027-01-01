# AGENTS.md — `ide/ide-common/src/main/java/hu/blackbelt/judo/meta/jql/ide`

Generic (non-UI) IDE wiring for the JQL DSL. Generated Xtext base classes come from `xtext-gen`.

| File | Purpose |
| --- | --- |
| `JqlDslIdeModule.xtend` | Empty `AbstractJqlDslIdeModule` subclass. Adds no bindings. |
| `JqlDslIdeSetup.xtend` | Extends `JqlDslStandaloneSetup`; `createInjector()` mixes `JqlDslRuntimeModule` with `JqlDslIdeModule` via `Modules2.mixin`. |
