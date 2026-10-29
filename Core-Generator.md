# Core: Generator

`src/test/java/com/testFramework/core/Generator.java` holds static random-data helpers. All randomness comes from `ThreadLocalRandom`, and the methods return a fresh value on every call.

## Methods

| Method | Shape | Example |
|---|---|---|
| `latinString(int n)` | `n` × `[a-z]` | `qwhzkd` |
| `numericString(int n)` | `n` × `[0-9]` | `40917` |
| `alphanumericString(int n)` | `n` × `[a-z0-9]` | `k3x9a0` |
| `email()` | `alphanumericString(10)` + `@play-qa.com` | `a1b2c3d4e5@play-qa.com` |
| `username()` | `user_` + 8 × `[a-z0-9]` | `user_ab12cd34` |
| `password()` | `Pass_` + 10 × `[a-z0-9]` + `!1` | `Pass_ab12cd34ef!1` |
| `firstName()` | `Test` + 6 × `[a-z]` | `Testqwerty` |
| `lastName()` | `User` + 6 × `[a-z]` | `Userasdfgh` |
| `phoneNumber()` | `+1` + 10 digits | `+15551234567` |
| `senderEmail()` | 8 × `[a-z0-9]` + `@example.com` | `ab12cd34@example.com` |
| `messageSubject()` | `Subject ` + 6 × `[a-z0-9]` | `Subject ab12cd` |
| `messageBody()` | `Body ` + 10 × `[a-z0-9]` | `Body ab12cd34ef` |
| `invalidEmail()` | `notanemail_` + 4 × `[a-z0-9]` | `notanemail_ab12` |
| `shortPassword()` | 4 × `[a-z0-9]` (below the 8-char minimum) | `ab12` |
| `fakeMongoId()` | 24 digits | `123456789012345678901234` |
| `fakeUuid()` | `00000000-0000-0000-0000-` + 12 digits | `00000000-0000-0000-0000-123456789012` |
| `string(int n, boolean cyrillic, boolean latin, boolean numeric, boolean spaces, boolean special)` | `n` chars from the union of the selected pools | |

`string(...)` pools are: Latin `a-z`, digits, specials `` !@#$%^&*()_+-=[]{}|;:,.<>? ``, a space, and the lowercase Cyrillic alphabet including `ё`. If no pool is selected, it falls back to Latin.

`Generator.uuid()` and `Generator.email(domain)` no longer exist. They were dead code and were deleted.

## Who uses it

- `CommonSteps`' "Generate … and save as" steps. Each saves one value into the context (see [[Step-Definitions]]).
- `UserFixtures` builds random valid user bodies from `email()`, `username()`, `password()`, `firstName()` and `lastName()`.
- `AccountsSteps` uses `alphanumericString(n)` for length-boundary steps (username, bio, firstName) and `phoneNumber()` for the full-user body.

## Tests

`core/GeneratorTest` checks the following:

- Every generated value matches the shape the API accepts.
- Plain strings have the exact requested length.
- `string(...)` draws only from the selected pools, combines them, and falls back to Latin.
- The Cyrillic pool includes `ё`.

`RequestPinTest` normalizes these shapes (`<email>`, `<username>`, …) in its golden file, so changing a shape fails the request pin.
