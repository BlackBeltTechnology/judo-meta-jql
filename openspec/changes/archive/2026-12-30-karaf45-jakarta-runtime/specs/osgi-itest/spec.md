## MODIFIED Requirements

### Requirement: JQL OSGi bundle SHALL reach ACTIVE state in Karaf
`JqlModelLoadITest.testBundleActive()` SHALL verify that the `hu.blackbelt.judo.meta.jql.osgi` bundle is in `Bundle.ACTIVE` state after installation in an Apache Karaf 4.5.1 container.

#### Scenario: Bundle activation
- **GIVEN** an Apache Karaf 4.5.1 container with the JQL features installed
- **WHEN** the container starts
- **THEN** `findBundleByName(bundleContext, "hu.blackbelt.judo.meta.jql.osgi")` returns a bundle in ACTIVE state
