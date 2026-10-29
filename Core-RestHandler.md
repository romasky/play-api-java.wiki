# Core: RestHandler

`src/test/java/com/testFramework/core/RestHandler.java` is the only class that sends HTTP. It is a thin Rest Assured wrapper with one method per verb.

## Construction

```java
private final RestHandler rest = new RestHandler();
```

The constructor reads `baseUrl`, `connectionTimeout` and `socketTimeout` through `PropertyHandler` (see [[Configuration]]) and builds a `RestAssuredConfig` with the Apache HttpClient params `http.connection.timeout` and `http.socket.timeout`. Every request starts as `given().config(config).baseUri(baseUrl)` and then gets the headers.

## Methods

Each verb is one line that returns `attachResponse(spec.<verb>(path))`, except `head`.

| Method | `@Step` name | Notes |
|---|---|---|
| `post(String path, Object body, String... headers)` | `POST {path}` | `Content-Type: application/json`. A `null` body is not set |
| `postNoBody(String path, String... headers)` | `POST {path} (no body)` | No body, no JSON content type. Used for logout |
| `get(String path, String... headers)` | `GET {path}` | |
| `get(String path, Map<String,String> queryParams, String... headers)` | `GET {path}` | Query parameters, e.g. `page` / `per_page` |
| `put(String path, Object body, String... headers)` | `PUT {path}` | JSON body |
| `patch(String path, Object body, String... headers)` | `PATCH {path}` | JSON body |
| `delete(String path, String... headers)` | `DELETE {path}` | |
| `head(String path)` | `HEAD {path}` | **Not attached**: a HEAD response has no body |
| `options(String path)` | `OPTIONS {path}` | |

`head` and `options` take no headers.

### Query parameters are a `Map`
Pagination is sent as **query parameters**:

```java
Map<String, String> query = new LinkedHashMap<>();
query.put("page", ctx.str(pageVar));
query.put("per_page", ctx.str(perPageVar));
ctx.save(varName, rest.get(ApiPaths.USERS_LIST, query));
```

The parameter is a `Map` on purpose, so it can never bind to the `String...` headers of the other `get` overload. An earlier array-based signature did exactly that and sent pagination as headers.

### Headers are name/value pairs
`String... headers` is a flat `{name, value, name, value, …}` array. An **odd** number of elements throws:

```
IllegalArgumentException: Expected name-value pairs but got 1 element(s): [Authorization]
```

A dropped `Authorization` header would make a "no auth → 401" test pass for the wrong reason. This guard prevents that.

## Authorization helpers

| Member | Returns |
|---|---|
| `RestHandler.AUTHORIZATION` | `"Authorization"` |
| `RestHandler.authorization(String headerValue)` | `{"Authorization", headerValue}`. The value is sent **verbatim** |
| `RestHandler.bearerHeader(String token)` | `"Bearer " + token`, unless the token already starts with exactly `"Bearer "` |

Step classes usually call `BaseSteps.bearerAuth(tokenVar)`, which resolves the token variable from the context and returns `authorization(bearerHeader(token))`:

```java
sendPatch(idVar, varName, body, ctx.bearerAuth(tokenVar));            // Authorization: Bearer <token>
sendPatch(idVar, varName, body, RestHandler.authorization(rawHeader)); // raw value, e.g. "Bearer " or "Basic …"
sendPatch(idVar, varName, body);                                       // no Authorization header at all
```

The raw form is what the [[Token-Security]] scenarios use.

## Allure integration

- Every public verb has `@Step("<VERB> {path}")`. The steps appear in the report only because Surefire loads the **AspectJ weaver** as `-javaagent` (both in the default build and under `-Pquality`). `RestHandlerTest.verbsAreRecordedAsAllureSteps` verifies that weaving happens.
- `attachResponse` adds the pretty-printed body as an attachment named `Response <status>` (`application/json`) to the current step. A blank body (for example a `204`) is not attached.

## Behaviour that RestHandlerTest checks offline

`core/RestHandlerTest` runs against a local JDK `HttpServer` and checks the following:

- Every verb returns the server response.
- Every verb except HEAD attaches the response.
- A blank body is not attached.
- POST sends the JSON body and the headers.
- A `null` body sends no body.
- `postNoBody` sends no JSON content type.
- `get` without headers sends no `Authorization`.
- Query parameters are sent, with or without headers.
- An empty `Authorization` value is sent as an empty header, not dropped.
- An unpaired header is rejected before any request is sent.
- `bearerHeader` only keeps an existing prefix when it is exactly `Bearer `.
