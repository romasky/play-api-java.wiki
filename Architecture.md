# Architecture

## Layer Diagram

```
┌─────────────────────────────────────────────────────┐
│                  .feature files                     │
│         src/test/resources/tests/play_qa_api/       │
└────────────────────┬────────────────────────────────┘
                     │ Gherkin steps matched by Cucumber
┌────────────────────▼────────────────────────────────┐
│              Step Definition Classes                │
│  AccountsSteps / MailSteps / HealthSteps /          │
│  CommonSteps / OptionsSteps                         │
└──────────┬──────────────────────────────────────────┘
           │ composition (ctx = new BaseSteps())
┌──────────▼──────────────────────────────────────────┐
│                   BaseSteps                         │
│         save() / get() / str() / assertStatusCode() │
└──────────┬──────────────────────────────────────────┘
           │
┌──────────▼──────────────────────────────────────────┐
│               ScenarioContext                       │
│    global: Map<String,Object>                       │
│    local:  Map<scenarioName, Map<String,Object>>    │
└─────────────────────────────────────────────────────┘

Step classes also use:

┌─────────────────────────────────────────────────────┐
│                  RestHandler                        │
│  post / get / put / patch / delete / head / options │
│  → Allure @Step + addAttachment per request         │
└──────────┬──────────────────────────────────────────┘
           │
┌──────────▼──────────────────────────────────────────┐
│              PropertyHandler                        │
│  config.properties → baseUrl, timeouts              │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│                  Generator                          │
│  Static random test data — email, username, etc.    │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│              TempMailHandler                        │
│  createMailbox / waitForMessage / getFullMessage    │
└─────────────────────────────────────────────────────┘
```

## Execution Flow

1. **Maven Surefire** discovers `RunnerForTest` (JUnit `@Suite`)
2. **JUnit Platform** hands off to the **Cucumber engine**
3. Cucumber scans `src/test/resources/tests/` for `.feature` files
4. Cucumber scans `com.testFramework.steps` for step definitions
5. Tag filter `@Run and not @Ignore and not @Bug and not @NotImplemented` selects scenarios
6. For each scenario:
   - `@Before` hooks run (rate-limit sleeps, scenario reference injection)
   - Each Gherkin step is matched to a Java method
   - Step method calls `RestHandler` → REST Assured → play-qa.com API
   - Response is stored in `ScenarioContext` under a named key
   - Subsequent steps retrieve and assert on the stored response
7. **AspectJ weaver** (loaded as `-javaagent`) intercepts every `@Step` method and records it in the Allure timeline
8. After all scenarios: Allure writes JSON results to `target/allure-results`
9. `mvn allure:report` generates the HTML report to `target/site/allure-maven-plugin`

## Key Design Decisions

### Composition over inheritance (Cucumber 7 constraint)
Cucumber 7 forbids step class inheritance — annotated step methods cannot be in a superclass. Solution: every step class holds `private final BaseSteps ctx = new BaseSteps()` and delegates all context operations through it.

### ScenarioContext as static store
Variables are passed between steps via two static maps (`global` / `local`). This avoids dependency injection complexity while keeping scenario data isolated by scenario name.

### `_g` / `_l` key suffix convention
- Keys ending with `_g` → stored in and read from the **global** map (shared across all scenarios)
- Keys ending with `_l` or no suffix → stored in the **local** map (isolated per scenario name)

### NON_NULL Jackson serialization on all Request DTOs
All `*Req` classes use `@JsonInclude(NON_NULL)`. Combined with Lombok `@Builder`, this allows partial request construction: `CreateUserReq.builder().email(x).build()` serializes as `{"email":"x"}` — no other keys. No separate `PatchUserReq` class needed.

### Rate-limit pacing via `@Before` hooks
Server-side rate limits (Nginx: 30 req/min for `/users/create`; Go: 5 req/min for `/login`) are handled by scoped `@Before` hooks that sleep before each tagged scenario:
- `@Before("@Users")` → 2 second sleep
- `@Before("@Login")` → 13 second sleep

### AspectJ + Allure `@Step`
Every `RestHandler` method is annotated with `@Step`. AspectJ load-time weaving intercepts these at runtime and records them as nested steps in the Allure report. **Important:** `Allure.parameter()` must not be called from within a nested `@Step` context — `allure-cucumber7-jvm` creates an unmodifiable parameter list at the test-case level, causing `UnsupportedOperationException`.

## Package Structure

```
src/test/java/com/testFramework/
├── RunnerForTest.java                  ← JUnit @Suite entry point
├── core/
│   ├── PropertyHandler.java            ← config.properties reader
│   ├── RestHandler.java                ← HTTP client wrapper
│   ├── Generator.java                  ← random test data
│   ├── TempMailHandler.java            ← mail API client
│   └── RunMode.java                    ← PROD/DEV enum
├── play_qa_api/
│   ├── ApiPaths.java                   ← endpoint path constants
│   └── models/
│       ├── createUser/                 ← request + response/
│       ├── login/
│       ├── mail/
│       ├── health/
│       ├── error/
│       └── options/
└── steps/play_qa_api/
    ├── ScenarioContext.java
    ├── BaseSteps.java
    ├── CommonSteps.java
    ├── AccountsSteps.java
    ├── MailSteps.java
    ├── HealthSteps.java
    └── OptionsSteps.java

src/test/resources/
├── config.properties
├── cucumber.properties
├── categories.json
└── tests/play_qa_api/
    ├── HealthTests.feature
    ├── LoginTests.feature
    ├── CreateUserTests.feature
    ├── GetUserTests.feature
    ├── ListUsersTests.feature
    ├── UserExistsTests.feature
    ├── UpdateUserTests.feature
    ├── PatchUserTests.feature
    ├── DeleteUserTests.feature
    ├── LogoutTests.feature
    ├── MailTests.feature
    └── OptionsTests.feature
```
