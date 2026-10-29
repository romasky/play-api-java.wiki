# play-api-java — API Test Framework

BDD API test framework for [play-qa.com](https://www.play-qa.com): Java 17, Cucumber 7 on the JUnit 5 Platform, Rest Assured, Jackson + Lombok DTOs, Allure reporting. All framework code lives in `src/test/java/com/testFramework`; scenarios live in `src/test/resources/tests/play_qa_api`.

**Latest Allure report:** https://romasky.github.io/play-api-java/latest/ (published by CI from `main`, see [[CI-CD]]).

Library and plugin versions are defined in `pom.xml` and change over time. This wiki deliberately does not repeat them.

## Coverage at a glance

17 feature files, **152 executed scenarios** (Scenario Outline examples counted individually). Every scenario carries `@Run`. Per-file counts are on [[Feature-Files]].

| Domain | Endpoints | Scenarios |
|---|---|---|
| Health | `GET /api/v1/health` | 3 |
| Login | `POST /api/v1/login` | 11 |
| Logout | `POST /api/v1/users/logout/{id}` | 7 |
| Create user | `POST /api/v1/users/create` | 34 |
| Get user | `GET /api/v1/users/get/{id}` | 6 |
| List users | `GET /api/v1/users/list` | 12 |
| User exists | `HEAD` / `GET /api/v1/users/exists/{id}` | 6 |
| Update user | `PUT /api/v1/users/update/{id}` | 7 |
| Patch user | `PATCH /api/v1/users/patch/{id}` | 7 |
| Delete user | `DELETE /api/v1/users/delete/{id}` | 6 |
| Token security | PUT / PATCH / DELETE / logout | 12 |
| Options | `OPTIONS /api/v1/users/options` | 2 |
| Mail | `/api/v1/mail/...` (5 feature files) | 39 |

## Running tests

| What | Command |
|---|---|
| Full live suite (calls play-qa.com) | `mvn test` |
| One feature file | `mvn test -Dcucumber.features=classpath:tests/play_qa_api/LoginTests.feature` |
| Check step bindings, no HTTP calls | `mvn test -Dcucumber.execution.dry-run=true` (expect `Tests run: 152`) |
| Another environment | `mvn test -DbaseUrl=https://staging.example.com` |
| Allure report, local | `mvn allure:serve`, or `mvn allure:report` and then open `target/site/allure-maven-plugin/index.html` |
| Offline quality gates | `mvn -Pquality verify` and `tools/dryer/dryer-gate.sh` (see [[Quality-Gates]]) |

> **Trap: `-Dcucumber.filter.tags` does nothing.** `RunnerForTest` sets `cucumber.filter.tags` through `@ConfigurationParameter`, and that setting overrides the system property. The filter is always `@Run and not @Ignore and not @Bug and not @NotImplemented`. To narrow a run, use `-Dcucumber.features=...`. The `tags` input of the CI workflow has no effect for the same reason (see [[CI-CD]]).

The live suite is slow on purpose. Rate-limit hooks pause **2 s** before every `User_Management` suite scenario and **13 s** before every `Login` sub-suite scenario (see [[Architecture]]).

## Pages

- [[Architecture]]: layers, execution flow, design decisions, rate-limit hooks
- [[Configuration]]: `config.properties`, `PropertyHandler` priority, Cucumber settings
- [[Core-RestHandler]]: the HTTP wrapper, the header-pair contract, Allure steps and attachments
- [[Core-Generator]]: random test data
- [[ScenarioContext]]: context variables, `_g` / `_l` scopes, `BaseSteps` helpers
- [[Step-Definitions]]: every step expression, grouped by class
- [[Models]]: request and response DTOs, `UserFixtures`
- [[API-Endpoints]]: `ApiPaths`, auth, error codes
- [[Feature-Files]]: tags, every feature file and its scenarios
- [[Token-Security]]: auth-bypass and cross-account guards
- [[CI-CD]]: GitHub Actions workflows and Allure on GitHub Pages
- [[Quality-Gates]]: ub-mode gates (CRAP, CPD, PIT, Dryer), pins, offline unit tests, Claude Code agents
