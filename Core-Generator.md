# Core — Generator

**File:** `src/test/java/com/testFramework/core/Generator.java`

Stateless utility class for random test data generation. All methods are `public static`. Uses `ThreadLocalRandom` — thread-safe, no contention, safe for parallel execution.

## Character Pools

| Constant | Characters |
|---|---|
| `LATIN` | `abcdefghijklmnopqrstuvwxyz` (lowercase only) |
| `NUMERIC` | `0123456789` |
| `SPECIAL` | `!@#$%^&*()_+-=[]{}|;:,.<>?` |

## Methods

### Email

```java
Generator.email()
// → "xf3ab7kq2m@play-qa.com"  (10 alphanumeric chars)

Generator.email(String domain)
// → "xf3ab7kq2m@example.com"
```

### User Credentials

```java
Generator.username()
// → "user_xf3ab7kq"  (prefix + 8 alphanumeric)

Generator.password()
// → "Pass_xf3ab7kq2m!1"  (prefix + 10 alphanumeric + suffix)
// Satisfies: uppercase, lowercase, digit, special char policies
```

### Names

```java
Generator.firstName()
// → "Testabcdef"  ("Test" + 6 latin)

Generator.lastName()
// → "Userabcdef"  ("User" + 6 latin)
```

### Contact Data

```java
Generator.phoneNumber()
// → "+11234567890"  ("+1" + 10 digits)

Generator.senderEmail()
// → "xf3ab7kq@example.com"  (8 alphanumeric + @example.com)
```

### Mail Content

```java
Generator.messageSubject()
// → "Subject abc123"  ("Subject " + 6 alphanumeric)

Generator.messageBody()
// → "Body abc1234567"  ("Body " + 10 alphanumeric)
```

### Invalid / Boundary Data

```java
Generator.invalidEmail()
// → "notanemail_abc1"  (no @ — fails email validation)

Generator.shortPassword()
// → "abc1"  (4 chars — fails minimum length validation)

Generator.fakeMongoId()
// → "482519384726483910572839"  (24 numeric digits)
// Note: numeric-only, not proper hex — use for "ID does not exist" scenarios

Generator.fakeUuid()
// → "00000000-0000-0000-0000-482519384726"
// Structurally valid UUID string but not version-4 compliant
// Use for "resource does not exist" negative tests
```

### Generic Strings

```java
Generator.alphanumericString(int length)
// → n chars from [a-z0-9]

Generator.latinString(int length)
// → n chars from [a-z]

Generator.numericString(int length)
// → n chars from [0-9]

Generator.string(int length, boolean cyrillic, boolean latin,
                 boolean numeric, boolean spaces, boolean special)
// Builds a character pool from enabled sets, then picks randomly.
// If all flags are false, falls back to LATIN pool.
// Cyrillic pool: lowercase Russian alphabet (33 chars)
```

## Usage in Steps

All `Generator` methods are called from `CommonSteps` and bound to Gherkin steps:

```gherkin
Given Generate email and save as "email"
Given Generate password and save as "password"
Given Generate fake mongo id and save as "userId"
Given Generate string of length 31 and save as "longUsername"
```

The generated value is stored in `ScenarioContext` under the given key for use in subsequent steps.
