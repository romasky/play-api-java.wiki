# ScenarioContext and BaseSteps

Steps pass data to each other through named **context variables**. The store is `ScenarioContext`, and step classes reach it only through `BaseSteps`.

## ScenarioContext

`steps/play_qa_api/ScenarioContext.java`. It holds three static fields:

| Field | Type | Meaning |
|---|---|---|
| `scenarioName` | `String` | Name of the running scenario. Set by `CommonSteps.before` (the single untagged `@Before`) |
| `global` | `Map<String,Object>` | Shared by all scenarios in the JVM run |
| `local` | `Map<String, Map<String,Object>>` | One map per **scenario name** |

Neither map is cleared during a live run. Local variables are kept apart by scenario name.

## Scope suffixes: `BaseSteps.ContextKey`

The suffix is parsed once by `ContextKey.parse(key)` and stripped from the stored name:

| Key in Gherkin | Stored as | Scope |
|---|---|---|
| `token_g` | `token` | global |
| `token_l` | `token` | current scenario |
| `token` | `token` | current scenario |

**Reading:**
- A `_g` key reads **global only**.
- A `_l` key or a key without a suffix reads the **current scenario first, then falls back to global**.

```gherkin
Given Generate email and save as "email_g"      # global: visible in later scenarios as "email_g" or "email"
When  Create minimal user and save response as "resp"   # scenario-local
```

## Missing variable → the key itself

`get(key)` returns the **literal key** when no value is stored (a stored `null` counts as missing). That is why one step can take either a variable name or a literal:

```gherkin
When Get user by id "userId" and save response as "getResp"                     # userId resolved from context
When Get user by id "000000000000000000000000" and save response as "getResp"   # not a variable → sent as is
```

A side effect is that a **typo in a variable name is sent as a literal** and does not fail. Steps that need a stored object use `required(...)` / `response(...)`, and those fail loudly.

## BaseSteps helpers

`steps/play_qa_api/BaseSteps.java` is a plain class with no Cucumber annotations, because Cucumber 7 forbids step-class inheritance. Every step class holds `private final BaseSteps ctx = new BaseSteps();`.

| Helper | What it does |
|---|---|
| `save(String key, Object value)` | Stores under the parsed key in global or current-scenario scope |
| `get(String key)` | Value, or the key itself when missing |
| `get(String key, boolean failIfMissing)` | With `true`, fails with `Context variable '<name>' (global\|local) not found.` |
| `str(String key)` | `String.valueOf(get(key))`. The usual way to resolve a Gherkin argument |
| `required(String key, Class<T> type)` | Stored value cast to `type`. Fails when missing, throws `ClassCastException` naming both types when the type is wrong |
| `response(String varName)` | `required(varName, Response.class)`: the raw Rest Assured response |
| `convertAndSave(String rawVar, Class<T> type, String saveAs)` | `save(saveAs, response(rawVar).as(type))`. Backs every "Convert … to X and save as …" step |
| `bearerAuth(String tokenVar)` | `RestHandler.authorization(RestHandler.bearerHeader(str(tokenVar)))`: an `Authorization: Bearer <token>` header pair |
| `assertStatusCode(int expected, String varName)` | Asserts the status of the stored response. The failure message includes the body |
| `static pause(String scope, long millis)` | Renames the current Allure hook to `pauseName(scope, millis)`, then sleeps. Used by the rate-limit hooks |
| `static pauseName(String scope, long millis)` | `"Rate limit pause: <scope> (<seconds>s)"` |
| `static renameCurrentHook(String name)` | Renames the running Allure fixture (hook) |

Typical step body:

```java
@Then("Save field id from CreateUserResp {string} as {string}")
public void saveIdFromCreateUserResp(String varName, String saveAs) {
    ctx.save(saveAs, ctx.required(varName, CreateUserResp.class).getId());
}
```

## Pitfalls

- **Same scenario name means a shared local map.** The local scope is keyed by scenario name. Examples of a `Scenario Outline` whose title has no `<placeholder>` (for example "Create user with valid gender enum returns 201") all get the same name, so a later example can still see an earlier example's local variables. Overwrite what you read.
- Some steps save fixed keys as a side effect. `Create minimal user and save response as {string}` also saves `generatedEmail` and `generatedPassword` (scenario-local).
- The store is static and not thread-safe. The suite does not run scenarios in parallel.

## Tests

`BaseStepsTest` checks the context contract:

- suffix parsing and the scope each suffix writes to;
- global-only reads for `_g`, and the scenario-then-global fallback;
- isolation between scenarios;
- literal fallback, with `null` treated as missing;
- failure messages of `required` / `response`;
- `convertAndSave`, `bearerAuth`, `pause` and `pauseName`.

Offline step tests use `support/StepContext` (`@ExtendWith(StepContext.class)`). It runs each test in scenario `"unit"` with an empty context and clears it afterwards.
