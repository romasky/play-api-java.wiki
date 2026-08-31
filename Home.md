# play-api-java — API Test Framework

Automated API test framework for [play-qa.com](https://www.play-qa.com), built on Java 17 + BDD stack.

## Tech Stack

| Component | Library | Version |
|---|---|---|
| Language | Java | 17 |
| BDD | Cucumber | 7.15.0 |
| Test runner | JUnit Platform Suite | 5.10.2 |
| HTTP client | REST Assured | 5.4.0 |
| Serialization | Jackson | 2.17.0 |
| Reporting (adapter) | Allure JVM | 2.29.1 |
| Reporting (generator) | Allure Report | 3.8.0 |
| Code generation | Lombok | 1.18.38 |

## Coverage

| Domain | Endpoints | Scenarios |
|---|---|---|
| Health | `GET /api/v1/health` | 3 |
| Auth / Login | `POST /api/v1/login` | 11 |
| Create User | `POST /api/v1/users/create` | 28 |
| Get User | `GET /api/v1/users/get/{id}` | 5 |
| List Users | `GET /api/v1/users/list` | 12 |
| User Exists | `HEAD/GET /api/v1/users/exists/{id}` | 6 |
| Update User | `PUT /api/v1/users/update/{id}` | 7 |
| Patch User | `PATCH /api/v1/users/patch/{id}` | 7 |
| Delete User | `DELETE /api/v1/users/delete/{id}` | 6 |
| Logout | `POST /api/v1/users/logout/{id}` | 7 |
| Token Security | mutating user endpoints (PUT/PATCH/DELETE/logout) | 12 |
| Mail | `POST/GET/DELETE /api/v1/mail/...` | 38 |
| Options | `OPTIONS /api/v1/users/options` | 2 |

**Total: 152 scenarios** (full `mvn test`: 152 run, 0 failures)

## Quick Start

```bash
# Run all active tests
mvn test

# Run specific tag
mvn test -Dcucumber.filter.tags="@Smoke"

# Override base URL
mvn test -DbaseUrl=https://staging.play-qa.com

# Generate Allure report
mvn allure:report
open target/site/allure-maven-plugin/index.html
```

## Default Tag Filter

```
@Run and not @Ignore and not @Bug and not @NotImplemented
```

## Wiki Pages

- [[Architecture]] — layers, execution flow, design decisions
- [[Configuration]] — config.properties, PropertyHandler, priority system
- [[Core-RestHandler]] — HTTP client, all methods, Allure integration
- [[Core-Generator]] — random test data generation
- [[ScenarioContext]] — global/local variable scoping
- [[Step-Definitions]] — all Cucumber steps reference
- [[Models]] — all Request/Response DTOs
- [[API-Endpoints]] — ApiPaths constants and methods
- [[Feature-Files]] — all feature files and scenario index
- [[Token-Security]] — auth-bypass / IDOR guards + verdict on the "empty Bearer" report
- [[CI-CD]] — GitHub Actions workflow