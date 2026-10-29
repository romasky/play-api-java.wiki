# Configuration

## config.properties

`src/test/resources/config.properties`:

```properties
baseUrl=https://www.play-qa.com

configFilePropertiesPriority=1
systemVariablesPropertiesPriority=2

connectionTimeout=20000
socketTimeout=20000
```

| Key | Default | Used by |
|---|---|---|
| `baseUrl` | `https://www.play-qa.com` | `RestHandler` base URI for every request |
| `configFilePropertiesPriority` | `1` | `PropertyHandler` priority of the file |
| `systemVariablesPropertiesPriority` | `2` | `PropertyHandler` priority of `-D` system properties |
| `connectionTimeout` | `20000` (ms) | `RestHandler` → Apache HttpClient `http.connection.timeout` |
| `socketTimeout` | `20000` (ms) | `RestHandler` → `http.socket.timeout`. When it is exceeded, the request fails with `SocketTimeoutException: Read timed out` |

There is no `runMode` key and no `RunMode` enum any more. Both were removed as dead code.

## PropertyHandler

`core/PropertyHandler.java`. On class load, a static block reads `src/test/resources/config.properties` from the **working directory**, so run Maven from the project root. If the file is missing it throws `RuntimeException("Failed to load config.properties")`.

```java
String baseUrl = PropertyHandler.get("baseUrl");
```

`get(key)` delegates to `resolve(Properties file, String key)`:

- The source with the **higher** priority number wins, and the other one is the fallback. If the priorities are equal, the file wins.
- Missing priority keys default to system = 2, file = 1.
- A key found in neither source throws `IllegalArgumentException("Property '<key>' not found in config.properties or system properties")`.

With the shipped values, a `-D` property overrides the file:

```bash
mvn test -DbaseUrl=https://staging.example.com
```

To make the file always win, set `configFilePropertiesPriority` higher than `systemVariablesPropertiesPriority`.

`RestHandler` reads `baseUrl` and the timeouts **in its constructor**. Each step class creates its own `RestHandler`, so a changed `baseUrl` system property applies to every handler created afterwards. The offline tests use this through `support/LocalBaseUrlServer` (see [[Quality-Gates]]).

## Cucumber settings

`RunnerForTest`'s `@ConfigurationParameter`s are what actually apply:

| Key | Value |
|---|---|
| `cucumber.glue` | `com.testFramework.steps` |
| `cucumber.plugin` | `pretty`, `io.qameta.allure.cucumber7jvm.AllureCucumber7Jvm`, `json:target/cucumber-reports/CucumberTests.json`, `junit:target/cucumber-reports/CucumberTests.xml`, `html:target/cucumber-reports/index.html` |
| `cucumber.filter.tags` | `@Run and not @Ignore and not @Bug and not @NotImplemented` |
| `cucumber.monochrome` | `true` |

`src/test/resources/junit-platform.properties` repeats the same glue, plugin, tag filter and monochrome values. `src/test/resources/cucumber.properties` repeats them and also sets `cucumber.publish.quiet=true` (no "publish your results" banner).

### What you can and cannot override from the command line

| Property | Effect |
|---|---|
| `-Dcucumber.features=classpath:tests/play_qa_api/X.feature` | Works. Runs one feature file. |
| `-Dcucumber.execution.dry-run=true` | Works. Matches every step to glue without executing it. The run reports `Tests run: 152`. |
| `-Dcucumber.filter.tags=...` | **No effect.** The `@ConfigurationParameter` on `RunnerForTest` overrides it. |
| `-DbaseUrl=...`, `-DconnectionTimeout=...`, `-DsocketTimeout=...` | Works, through `PropertyHandler`. |

Do not add `cucumber.features` to `junit-platform.properties`. The Cucumber engine then ignores discovery selectors, so every unit-test and PIT launch would run the live suite.

## Allure

- `allure.results.directory` is `target/allure-results` for `mvn test` (Surefire system property). Under `-Pquality` it is `target/allure-results-unit`, so unit-test runs never mix into the live report.
- `src/test/resources/categories.json` defines three failure categories. It is copied into `target/allure-results` during the `test` phase. A result goes to the **first** category that matches, so the specific one comes first and the catch-all last:

| # | Category | Statuses | Message regex (abridged) |
|---|---|---|---|
| 1 | Network & Connectivity Issues | broken, failed | `Connection…refused`, `SocketTimeout`, `ConnectException`, `UnknownHost`, `Read timed out`, `429`, `RATE_LIMIT_EXCEEDED` |
| 2 | API Defects | failed | `AssertionError`, `expected…but was`, `Expected`, `should`, `mismatch` |
| 3 | Test Infrastructure Errors | broken | anything |

- The report generator and its version are set on the `allure-maven` plugin in `pom.xml`.

## CI override

`.github/workflows/test.yml` passes `-DbaseUrl="${{ vars.BASE_URL || 'https://www.play-qa.com' }}"`. To point CI at another environment, set the repository variable `BASE_URL` under **Settings → Secrets and variables → Actions → Variables**.
