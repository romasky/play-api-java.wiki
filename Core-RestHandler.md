# Core — RestHandler

**File:** `src/test/java/com/testFramework/core/RestHandler.java`

The single HTTP client used by all step definition classes. Wraps REST Assured, sets `RestAssured.baseURI` from config, and records every request as an Allure `@Step` with a JSON attachment.

## Constructor

```java
public RestHandler()
```

Reads `baseUrl` from `PropertyHandler.get("baseUrl")` and assigns it to `RestAssured.baseURI` (global REST Assured state). All subsequent requests use this base URI.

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

No custom headers supported. No Allure attachment (HEAD has no body).

### OPTIONS

```java
@Step("OPTIONS {path}")
public Response options(String path)
```

No custom headers supported.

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

- `RestAssured.baseURI` is a global static field. Constructing `RestHandler` has a global side effect. Safe for single-threaded sequential test execution.
- `head()` and `options()` bypass `buildSpec()` — they cannot accept custom headers.
- AspectJ weaver (`-javaagent:aspectjweaver`) must be active (configured in Surefire) for `@Step` annotations to appear in Allure reports.
