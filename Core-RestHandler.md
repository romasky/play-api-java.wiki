# Core — RestHandler

**File:** `src/test/java/com/testFramework/core/RestHandler.java`

The single HTTP client used by all step definition classes. Wraps REST Assured, applies the base URI and timeouts per-request, and records every request as an Allure `@Step` with a JSON attachment.

## Constructor

```java
public RestHandler()
```

Reads three values from `PropertyHandler` and stores them on the instance (no global REST Assured state):
- `baseUrl` — applied per-request via `given().baseUri(baseUrl)` in `buildSpec()`.
- `connectionTimeout` / `socketTimeout` (ms) — built once into a `RestAssuredConfig`:

```java
RestAssuredConfig.config().httpClient(
    HttpClientConfig.httpClientConfig()
        .setParam("http.connection.timeout", connectionTimeout)
        .setParam("http.socket.timeout", socketTimeout));
```

The config is attached to every request in `buildSpec()` via `given().config(config)`. The Apache HttpClient parameter keys are used as string literals (`http.connection.timeout` / `http.socket.timeout`, i.e. `CoreConnectionPNames.CONNECTION_TIMEOUT` / `SO_TIMEOUT`) so no dependency on the Apache class being on the classpath.

## Public Methods

### POST

```java
@Step("POST {path}")
public Response post(String path, Object body, String... headers)
```

Sends a JSON POST request. `body` is serialized by Jackson. If `body` is `null` or an empty string, no body is sent. `headers` is a flat key-value varargs array.

```java
@Step("POST {path} (no body)")
public Response postNoBody(String path, String... headers)
```

POST with no body and no `Content-Type`. Used for logout and similar signal-only endpoints.

### GET

```java
@Step("GET {path}")
public Response get(String path, String... headers)
```

Simple GET with optional headers.

```java
@Step("GET {path}")
public Response get(String path, String[] queryParams, String... headers)
```

GET with query parameters. `queryParams` is a flat key-value array: `["page", "1", "per_page", "10"]`.

### PUT / PATCH

```java
@Step("PUT {path}")
public Response put(String path, Object body, String... headers)

@Step("PATCH {path}")
public Response patch(String path, Object body, String... headers)
```

Both send a JSON body. Body is mandatory (not null-guarded).

### DELETE

```java
@Step("DELETE {path}")
public Response delete(String path, String... headers)
```

No body. Returns the full `Response` (DELETE responses may include a body).

### HEAD

```java
@Step("HEAD {path}")
public Response head(String path)
```

No custom headers supported. No Allure attachment (HEAD has no body). Goes through `buildSpec()`, so it carries the base URI and timeout config.

### OPTIONS

```java
@Step("OPTIONS {path}")
public Response options(String path)
```

No custom headers supported. Goes through `buildSpec()` (base URI + timeout config).

### Static Helper

```java
public static String bearerHeader(String token)
```

Guards against double-prefixing: if `token` already starts with `"Bearer "`, returns it unchanged; otherwise prepends `"Bearer "`.

**Usage pattern in step classes:**

```java
rest.get(ApiPaths.usersGet(id),
    "Authorization", RestHandler.bearerHeader(token));
```

## Headers Convention

All methods accept headers as a flat varargs `String...` array treated as key-value pairs:

```java
// Correct — even number of strings
rest.post(path, body, "Authorization", "Bearer xyz", "X-Custom", "value");

// Edge case — odd count: last element silently ignored
```

## Allure Integration

Every response (except HEAD) is processed by the private `attachResponse()` method:

```java
private static void attachResponse(Response r) {
    int status = r.getStatusCode();
    String body = r.getBody().asPrettyString();
    if (!body.isBlank()) {
        Allure.addAttachment("Response " + status, "application/json", body, ".json");
    }
}
```

- HTTP status is visible in the attachment name: `"Response 201"`, `"Response 401"`, etc.
- Empty bodies (e.g., 204 No Content) are not attached — avoids clutter in the report.
- `Allure.parameter()` is intentionally **not** called here — `allure-cucumber7-jvm` freezes the parameter list before nested `@Step` methods run, causing `UnsupportedOperationException`.

## Important Notes

- No global REST Assured state: base URI and timeouts are applied per-request in `buildSpec()`. Constructing `RestHandler` has no global side effect, which keeps requests self-contained.
- `head()` and `options()` go through `buildSpec()` (so they get base URI + timeouts) but still accept no custom headers.
- Timeouts come from `config.properties` (`connectionTimeout` / `socketTimeout`) and are actually enforced — a request that exceeds the socket timeout fails with `java.net.SocketTimeoutException: Read timed out`.
- AspectJ weaver (`-javaagent:aspectjweaver`) must be active (configured in Surefire) for `@Step` annotations to appear in Allure reports.
