# CI/CD

**File:** `.github/workflows/test.yml`

## Triggers

| Event | Condition |
|---|---|
| `push` | branches: `main`, `develop` |
| `pull_request` | target: `main` |
| `schedule` | Daily at 08:00 UTC (`cron: '0 8 * * *'`) |
| `workflow_dispatch` | Manual — accepts optional `tags` input |

## Manual Run (workflow_dispatch)

In GitHub → Actions → API Tests → Run workflow:

| Input | Default | Example |
|---|---|---|
| `tags` | `@Run` | `@Smoke`, `@Negative`, `@allure.label.suite:Mail_Service` |

## Permissions

```yaml
permissions:
  contents: write   # needed to push to gh-pages branch
  pages: write
  id-token: write
```

## Job Steps

### 1. Checkout
```yaml
uses: actions/checkout@v4
```

### 2. Set up Java 17
```yaml
uses: actions/setup-java@v4
with:
  java-version: '17'
  distribution: 'temurin'
  cache: maven        # caches ~/.m2 between runs
```

### 3. Run tests
```bash
TAG="${{ github.event.inputs.tags || '@Run' }}"
mvn test -Dcucumber.filter.tags="$TAG" -DbaseUrl="${{ vars.BASE_URL || 'https://www.play-qa.com' }}"
```

- `vars.BASE_URL` — optional repository variable to override the target environment
- If not set, defaults to `https://www.play-qa.com`

### 4. Generate Allure report
```bash
mvn allure:report
# Output: target/site/allure-maven-plugin/index.html
```
Runs `if: always()` — executes even if tests failed.

Uses `allure-maven 3.0.1` which automatically downloads and runs **Allure Report 3.8.0** CLI to generate the HTML report. The JVM adapter (`allure-cucumber7-jvm 2.29.1`) writes raw results during `mvn test`; the report generator is a separate step.

### 5. Upload Allure results (raw)
```yaml
uses: actions/upload-artifact@v4
name: allure-results-${{ github.run_number }}
path: target/allure-results
retention-days: 30
```

Raw JSON results — can be downloaded and merged with historical data via Allure CLI locally.

### 6. Upload Cucumber HTML report
```yaml
uses: actions/upload-artifact@v4
name: cucumber-report-${{ github.run_number }}
path: target/cucumber-reports
retention-days: 30
```

Contains: `CucumberTests.json`, `CucumberTests.xml`, `index.html`

### 7. Deploy Allure report to GitHub Pages
```yaml
uses: peaceiris/actions-gh-pages@v3
publish_branch: gh-pages
publish_dir: target/site/allure-maven-plugin
destination_dir: ${{ github.run_number }}
keep_files: true
```

Only runs on `main` branch pushes. Each run gets its own directory by run number.

**Report URL:** `https://romasky.github.io/play-api-java/{run_number}/`

### 8. Update Pages index (latest)
```yaml
uses: peaceiris/actions-gh-pages@v3
destination_dir: latest
keep_files: true
```

Keeps `latest/` always pointing to the most recent run's report.

**Latest report:** `https://romasky.github.io/play-api-java/latest/`

## Report Artifacts

| Artifact | Contents | Retention |
|---|---|---|
| `allure-results-{N}` | Raw Allure JSON | 30 days |
| `cucumber-report-{N}` | HTML + JSON + XML | 30 days |
| GitHub Pages `/{N}/` | Allure HTML report | Permanent |
| GitHub Pages `/latest/` | Latest Allure HTML | Permanent (overwritten each run) |

## Environment Variables

Set in **Settings → Secrets and variables → Actions → Variables**:

| Variable | Description |
|---|---|
| `BASE_URL` | Override base URL (e.g., `https://staging.play-qa.com`) |

## Allure Failure Categories

Defined in `src/test/resources/categories.json`, copied to `target/allure-results` during `test` phase:

| Category | Status | Pattern |
|---|---|---|
| Product Defects | `failed` | `AssertionError`, `expected…but was` |
| Test Defects | `broken` | `NullPointerException`, `ClassCastException`, `Context variable.*not found` |
| Rate Limit Errors | `broken`/`failed` | `429`, `RATE_LIMIT_EXCEEDED`, `Too Many Requests` |
| Infrastructure Problems | `broken` | `Connection refused`, `SocketTimeout`, `UnknownHost` |
| Skipped Tests | `skipped` | (all skipped) |
