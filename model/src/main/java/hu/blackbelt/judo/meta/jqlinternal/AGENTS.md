# AGENTS.md — `model/src/main/java/hu/blackbelt/judo/meta/jqlinternal`

Build-time code generation for the JQL DSL: MWE2 workflow and Xtext project layout.

| File | Purpose |
| --- | --- |
| `GenerateJqlDsl.mwe2` | MWE2 workflow. Sets `rootPath = ".."` and `javaGenPath = "model/src/main/xtext-gen"`. Grammar name `hu.blackbelt.judo.meta.jql.JqlDsl`. In `JqlXtextProjectConfig` enables only the Eclipse plugin `hu.blackbelt.judo.meta.jql.ide.ui`, root `ide/ui`; the `StandardProjectConfig` block enables `runtime`. |
| `JqlXtextProjectConfig.java` | `StandardProjectConfig` subclass. Puts the generic IDE under `ide/ide-common` and the Eclipse plugin under `ide/ui`, both in `xtext-gen`. Other names fall back to super. |
