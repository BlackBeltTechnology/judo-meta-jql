# AGENTS.md — `ide/ui/src/main/java/hu/blackbelt/judo/meta/jql/ui/labeling`

Label and icon providers for the JQL editor. Custom label code is commented out.

| File | Purpose |
| --- | --- |
| `JqlDslDescriptionLabelProvider.xtend` | Extends `DefaultDescriptionLabelProvider` with only commented-out `text` and `image` overrides. Defaults apply. |
| `JqlDslLabelProvider.xtend` | `@Inject` constructor takes `AdapterFactoryLabelProvider` and passes it to `DefaultEObjectLabelProvider`. Commented-out `text` and `image` examples refer to a `Greeting` type that the JQL grammar does not define. |
