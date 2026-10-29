# CI/CD

There are two independent GitHub Actions workflows in `.github/workflows/`.

| Workflow | File | Calls the live API? | Purpose |
|---|---|---|---|
| API Tests — play-qa.com | `test.yml` | yes | live Cucumber suite, Allure report, GitHub Pages |
| Quality Gates — ub-mode | `quality.yml` | no | offline unit tests, CRAP, CPD, PIT, Dryer |

`quality.yml` has no `needs:` on the API job, so an outage of play-qa.com never blocks the quality gates.

## test.yml: live suite and Allure report

### Triggers

| Event | Condition |
|---|---|
| `push` | `main`, `develop` |
| `pull_request` | into `main` |
| `schedule` | daily 08:00 UTC (`0 8 * * *`) |
| `workflow_dispatch` | manual, with an optional `tags` input (default `@Run`) |

> **The `tags` input has no effect.** The workflow runs `mvn test -Dcucumber.filter.tags="$TAG"`, but `RunnerForTest`'s `@ConfigurationParameter` overrides that property. Every run uses `@Run and not @Ignore and not @Bug and not @NotImplemented`, whatever you type (see [[Configuration]]).

### Permissions

`contents: write` (push to `gh-pages`), `pages: write`, `id-token: write`.

### Steps

| # | Step | Details |
|---|---|---|
| 1 | Checkout | `actions/checkout@v4` |
| 2 | Java 17 | `actions/setup-java@v4`, Temurin, Maven cache |
| 3 | Run tests | `mvn test -Dcucumber.filter.tags="$TAG" -DbaseUrl="${{ vars.BASE_URL \|\| 'https://www.play-qa.com' }}"` |
| 4 | Generate Allure report | `mvn allure:report` → `target/site/allure-maven-plugin/` (`if: always()`) |
| 5 | Upload raw Allure results | artifact `allure-results-<run_number>` from `target/allure-results`, kept 30 days |
| 6 | Upload Cucumber reports | artifact `cucumber-report-<run_number>` from `target/cucumber-reports` (JSON, JUnit XML, HTML), kept 30 days |
| 7 | Prepare report for Pages | `main` only: copies the report into `/tmp/gh-pages/<run_number>/` and `/tmp/gh-pages/latest/` |
| 8 | Deploy to GitHub Pages | `main` only: `peaceiris/actions-gh-pages@v3`, branch `gh-pages`, `keep_files: true` |

Steps 4–8 run even when tests fail (`always()`).

### Allure report

- During `mvn test`, `allure-cucumber7-jvm` writes raw results to `target/allure-results`, and `categories.json` is copied there in the same phase.
- `mvn allure:report` runs the **allure-maven** plugin, which downloads and runs the **Allure 3** report generator to build the HTML. The adapter, plugin and report-generator versions are set in `pom.xml` and are being upgraded, so see `pom.xml` for the current values.
- Published URLs, from `main` only:
  - Latest: **https://romasky.github.io/play-api-java/latest/**
  - Per run: `https://romasky.github.io/play-api-java/<run_number>/`
- Locally: `mvn allure:serve`, or `mvn allure:report` and then open `target/site/allure-maven-plugin/index.html`.

| Artifact / location | Contents | Retention |
|---|---|---|
| `allure-results-<N>` | raw Allure JSON | 30 days |
| `cucumber-report-<N>` | Cucumber JSON, XML, HTML | 30 days |
| Pages `/<N>/` | Allure HTML for run N | kept (`keep_files: true`) |
| Pages `/latest/` | most recent `main` run | overwritten each run |

### Variables

| Repository variable | Effect |
|---|---|
| `BASE_URL` | target environment for `-DbaseUrl`. If unset, `https://www.play-qa.com` is used |

## quality.yml: offline gates

Triggers: `push` to `main` / `develop`, `pull_request` into `main`, `workflow_dispatch`. Permissions: `contents: read`.

| # | Step | Command |
|---|---|---|
| 1 | Checkout, Java 17 (Temurin, Maven cache) | |
| 2 | Run quality gates | `mvn -B -ntp -Pquality verify` |
| 3 | Python for Dryer | `actions/setup-python@v5`, Python 3.12 |
| 4 | Dryer | `tools/dryer/dryer-gate.sh` |
| 5 | Upload gate reports (`always()`) | artifact `quality-reports-<run_number>`: `target/site/jacoco`, `target/pit-reports`, `target/cpd.xml`, kept 30 days |

What each gate checks and how to read a failure is on [[Quality-Gates]].
