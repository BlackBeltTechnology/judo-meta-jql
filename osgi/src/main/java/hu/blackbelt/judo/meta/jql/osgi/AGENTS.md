# AGENTS.md — `osgi/src/main/java/hu/blackbelt/judo/meta/jql/osgi`

OSGi extender for JQL models. Loads models from bundles that declare a `JqlDsl-Models` header.

| File | Purpose |
| --- | --- |
| `JqlDslModelBundleTracker.java` | Registers `JqlDslModel` services from bundle headers `JqlDsl-Models` (params `NAME`, `file`). Errors during load are logged; only `IOException` and `JqlDslValidationException` are caught. A missing `file` param is passed to `getEntry`; if that yields null, `.openStream()` throws an NPE that is not caught here. |
