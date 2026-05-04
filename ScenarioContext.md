# ScenarioContext

**File:** `src/test/java/com/testFramework/steps/play_qa_api/ScenarioContext.java`

Static variable store used to pass data between Cucumber steps within and across scenarios.

## Structure

```java
public class ScenarioContext {
    public static final Map<String, Object> global = new HashMap<>();
    public static final Map<String, Map<String, Object>> local  = new HashMap<>();
}
```

Two static maps that persist for the entire JVM lifetime of a test run. No lifecycle hooks — maps are never cleared between scenarios.

## Scoping Rules

Variable scope is determined by the **key suffix** at write time:

| Key ends with | Effective stored key | Storage |
|---|---|---|
| `_g` | key minus `_g` | `global` map |
| `_l` | key minus `_l` | `local[scenarioName]` map |
| anything else | key as-is | `local[scenarioName]` map |

## Read-Time Resolution (BaseSteps.get)

For keys **without** `_g` suffix:
1. Look in `local[scenarioName][cleanKey]`
2. If not found → fall back to `global[cleanKey]`
3. If not found and `failIfMissing=true` → `Assertions.fail()`
4. If not found and `failIfMissing=false` → return the raw key string (passthrough)

For keys **with** `_g` suffix:
1. Look only in `global[cleanKey]`

## Passthrough Behavior

When `get(key)` cannot find a value and `failIfMissing=false`, it returns the key string itself. This allows literal Gherkin strings to pass through as-is:

```gherkin
Then Assert response body contains "true" in "response"
# "true" has no context entry → resolves to the literal "true"
```

## Global Scope Usage

The `_g` suffix enables cross-scenario data sharing. Primary use case — duplicate detection tests where the same email must be used in two consecutive create calls:

```gherkin
Given Generate email and save as "email_g"
When Create user with email "email_g" username ...
# second scenario or step:
When Create user with email "email_g" username ...
# → 409 DUPLICATE_USER
```

## Local Scope (default)

Most steps save with no suffix or `_l` suffix — data is isolated per scenario name:

```gherkin
Given Generate email and save as "email"      # local to this scenario
When Create user with email "email" ...
Then Assert CreateUserResp "resp" has email "email"
```

## Implicit Convention: createMinimalUser

The `createMinimalUser` step (`AccountsSteps`) saves two well-known keys as a side effect:

```java
ctx.save("generatedEmail", email);
ctx.save("generatedPassword", password);
```

Any subsequent step referencing `"generatedEmail"` or `"generatedPassword"` depends on this implicit contract. The feature file must call `Create minimal user` before any login step that uses these keys.

## Known Limitation

`ScenarioContext.local` is keyed by `Scenario.getName()`. If two scenarios share the exact same name, their local maps collide. Scenario names should be unique within a feature file.
