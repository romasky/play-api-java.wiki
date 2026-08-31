# Configuration

## config.properties

**Location:** `src/test/resources/config.properties`

```properties
baseUrl=https://www.play-qa.com
runMode=production

configFilePropertiesPriority=1
systemVariablesPropertiesPriority=2

connectionTimeout=20000
socketTimeout=20000
```

| Key | Default | Description |
|---|---|---|
| `baseUrl` | `https://www.play-qa.com` | Base URL for all API requests |
| `runMode` | `production` | Environment label (not yet parsed into `RunMode` enum) |
| `configFilePropertiesPriority` | `1` | Priority of file values |
| `systemVariablesPropertiesPriority` | `2` | Priority of `-D` system properties |
| `connectionTimeout` | `20000` | ms — applied per-request via `RestHandler`'s `RestAssuredConfig` (`http.connection.timeout`) |
| `socketTimeout` | `20000` | ms — applied per-request via `RestHandler`'s `RestAssuredConfig` (`http.socket.timeout`); exceeding it raises `SocketTimeoutException: Read timed out` |

## PropertyHandler

**File:** `src/test/java/com/testFramework/core/PropertyHandler.java`

Centralized configuration resolver. Loads `config.properties` once at class-load time via a `static` initializer block. Fails fast with `RuntimeException` if the file is missing.

### Priority System

Two numeric priority constants control which source wins when a key exists in both:

```
systemVariablesPropertiesPriority=2  (higher = wins)
configFilePropertiesPriority=1
```

With defaults (2 > 1): **system property wins over file**.

```bash
# This overrides baseUrl from config.properties at runtime:
mvn test -DbaseUrl=https://staging.play-qa.com
```

To make the file always win (lock config in CI), set `configFilePropertiesPriority=3`.

### Usage

```java
// Static convenience method — used everywhere
String baseUrl = PropertyHandler.get("baseUrl");
```

`get(key)` creates a new `PropertyHandler` instance and calls `getProperty(key)`. The `props` map is `static final`, so all instances share the same loaded data. Throws `IllegalArgumentException` if the key is not found in either source.

## cucumber.properties

**Location:** `src/test/resources/cucumber.properties`

```properties
cucumber.publish.quiet=true
```

Suppresses the Cucumber "share results" publication banner after each run.

## RunMode enum

**File:** `src/test/java/com/testFramework/core/RunMode.java`

```java
public enum RunMode { PROD, DEV }
```

Exists as a typed placeholder for future environment-conditional logic. The `runMode=production` value in config.properties is not currently parsed into this enum.

## Environment Override (CI)

The workflow passes `baseUrl` as a GitHub Actions variable:

```yaml
mvn test -DbaseUrl="${{ vars.BASE_URL || 'https://www.play-qa.com' }}"
```

Set `BASE_URL` as a repository variable in **Settings → Secrets and variables → Actions → Variables** to override the target environment without modifying `config.properties`.
