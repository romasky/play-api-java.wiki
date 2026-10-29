# Architecture

## Layers

```
.feature files                 src/test/resources/tests/play_qa_api/*.feature
   │  Gherkin steps matched by Cucumber (glue: com.testFramework.steps)
   ▼
Step classes                   AccountsSteps · CommonSteps · HealthSteps · MailSteps · OptionsSteps
   │  each holds  ctx  = new BaseSteps()     (context helpers, no Cucumber annotations)
   │  and         rest = new RestHandler()   (CommonSteps has no RestHandler)
   ▼
BaseSteps ──► ScenarioContext  static maps: global + local per scenario name
UserFixtures / Generator       random, valid request bodies and values
models/** DTOs                 typed request/response objects (Lombok + Jackson)
ApiPaths                       every endpoint path
   ▼
RestHandler (core)             one method per HTTP verb, @Step + response attachment
   │  baseUrl and timeouts from PropertyHandler
   ▼
play-qa.com API
```

There is no separate mail client. Mail flows go through `MailSteps` → `RestHandler` like every other domain.

## Package layout

```
src/test/java/com/testFramework/
├── RunnerForTest.java              JUnit Platform @Suite: Cucumber engine, glue, plugins, tag filter
├── core/
│   ├── RestHandler.java            HTTP wrapper                       → [[Core-RestHandler]]
│   ├── PropertyHandler.java        config.properties + -D resolution  → [[Configuration]]
│   ├── Generator.java              random data                        → [[Core-Generator]]
│   └── *Test.java                  offline unit tests
├── play_qa_api/
│   ├── ApiPaths.java               endpoint paths                     → [[API-Endpoints]]
│   ├── UserFixtures.java           random valid user bodies           → [[Models]]
│   ├── models/**                   DTOs                               → [[Models]]
│   └── *Test.java
├── steps/play_qa_api/
│   ├── BaseSteps.java              context helpers                    → [[ScenarioContext]]
│   ├── ScenarioContext.java        static variable store
│   ├── AccountsSteps.java          login, users, auth, errors, rate-limit hooks
│   ├── CommonSteps.java            data generation, generic asserts, the per-scenario @Before
│   ├── HealthSteps.java / MailSteps.java / OptionsSteps.java
│   ├── GoldenFile.java             golden-file helper for pin tests
│   ├── StepCatalogPinTest.java / RequestPinTest.java               → [[Quality-Gates]]
│   └── *StepsTest.java, BaseStepsTest.java   offline step unit tests
└── support/                        test-only helpers: Fake, StepContext, AllureFixture, LocalBaseUrlServer
```

`src/main/java` holds only a README. PIT skips a project whose main source root is missing, so the directory must exist.

## Execution flow (`mvn test`)

1. Surefire runs only `**/RunnerForTest.java` (the default build has `includes`). It starts the JVM with the AspectJ weaver as `-javaagent`, and Allure results go to `target/allure-results`.
2. `RunnerForTest` is a JUnit Platform `@Suite` with `@IncludeEngines("cucumber")` and `@SelectClasspathResource("tests")`. Its `@ConfigurationParameter`s set the glue (`com.testFramework.steps`), the plugins (pretty, Allure, JSON/JUnit/HTML into `target/cucumber-reports/`), monochrome output and the tag filter `@Run and not @Ignore and not @Bug and not @NotImplemented`.
3. For each scenario:
   - `CommonSteps.before` (`@Before`, no tag) stores the scenario name in `ScenarioContext.scenarioName` and renames the hook in Allure to "Setup: init scenario context".
   - The tagged rate-limit hooks in `AccountsSteps` run when they match (see below).
   - Each step resolves its arguments from the context, builds a DTO, calls `RestHandler`, and saves the raw `Response` under the name given in the step. Later steps convert, assert or extract fields from it.
4. The AspectJ agent weaves `RestHandler`'s `@Step` methods, so every request shows up as a step such as `POST /api/v1/users/create`, with the response body attached.
5. During the `test` phase the `maven-resources-plugin` copies `categories.json` into `target/allure-results`. `mvn allure:report` then builds the HTML into `target/site/allure-maven-plugin`.

## Design decisions

### Composition, not inheritance
Cucumber 7 does not allow step classes to extend a class that defines steps or hooks. `BaseSteps` therefore has no Cucumber annotations, and every step class holds `private final BaseSteps ctx = new BaseSteps()`. The single untagged `@Before` lives in `CommonSteps`.

### Strict Object Pattern
Request bodies are Lombok `@Builder` DTOs with `@JsonInclude(NON_NULL)`, and responses are converted into `@JsonIgnoreProperties(ignoreUnknown = true)` DTOs. A partial body is the same DTO with fewer fields set: PATCH reuses `CreateUserReq`. Random valid bodies come from `UserFixtures`, so a step only overrides the field its scenario is about. See [[Models]].

### Raw response first, DTO second
Request steps save the raw `io.restassured.response.Response`. A separate `Convert ... and save as` step deserializes it through `BaseSteps.convertAndSave`. Status-code and header assertions therefore work on any response, including error responses that do not fit the success DTO.

### Rate-limit pacing via tagged `@Before` hooks
The server rate-limits user creation and login. Two hooks in `AccountsSteps` match Allure label tags on the `Feature:` line and call `BaseSteps.pause(scope, millis)`. `pause` renames the hook in the report ("Rate limit pause: Login (13s)") and sleeps:

| Hook | Tag expression | Pause | Reason (code comment) |
|---|---|---|---|
| `paceCreateUserScenarios` | `@allure.label.suite:User_Management` | 2 s | Nginx create_user zone: 30 r/min, burst 10 |
| `paceLoginScenarios` | `@allure.label.subSuite:Login` | 13 s | Go LoginRateLimiter: 5 r/min |

The `User_Management` suite covers Create/Get/List/Update/Patch/Delete user, User Exists, Options and Token Security. Only `LoginTests.feature` has the `Login` sub-suite. Logout is in the `Authentication` suite and is not paced.

These two hooks are the only methods excluded from PIT. Killing their mutants would mean 15 s of sleep per run, and `pause` itself is unit-tested. See [[Quality-Gates]].

### Fail loudly at boundaries
- `RestHandler` throws `IllegalArgumentException` for an odd-length header array instead of silently dropping the last name.
- Pagination goes through `get(path, Map<String,String> query, String... headers)`. A `Map` cannot be mistaken for header varargs, which is how pagination once ended up being sent as headers.
- `BaseSteps.required(key, Type)` fails with a context message when a variable is missing, and throws `ClassCastException` when the stored value has a different type.
