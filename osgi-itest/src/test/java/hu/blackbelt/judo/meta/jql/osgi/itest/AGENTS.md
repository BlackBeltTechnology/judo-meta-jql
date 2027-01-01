# AGENTS.md — `osgi-itest/src/test/java/hu/blackbelt/judo/meta/jql/osgi/itest`

Pax Exam OSGi integration tests for the JQL bundle, run in Karaf.

| File | Purpose |
| --- | --- |
| `JqlModelLoadITest.java` | Pax Exam test. `config()` installs the `jql.osgi` bundle. `testBundleActive` checks that it is `ACTIVE`. |
| `KarafFeatureProvider.java` | Pax Exam helper for Karaf 4.3.3: `karafConfig`, `configureVmOptions`, `getOsgiService`, `getFreePort`, `sleepOrTimeout`. `getFreePort` releases the port before it is used, so the port can be taken again. |
