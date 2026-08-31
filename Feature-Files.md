# Feature Files

All feature files are in `src/test/resources/tests/play_qa_api/`.

Active filter: `@Run and not @Ignore and not @Bug and not @NotImplemented`

## Tag Taxonomy

Tags fall into two groups: **functional** tags (control what runs and how it's categorized)
and **Allure label** tags (drive the report's Behaviors/Suites tree). Note the syntax is a
colon (`@allure.label.epic:...`), not `=`.

### Functional tags

| Tag | Meaning |
|---|---|
| `@Run` | Included in the default test run (the filter requires it) |
| `@Smoke` | Critical path — minimum viable smoke set |
| `@Positive` | Happy-path scenario |
| `@Negative` | Error / validation / rejection scenario |
| `@Flow` | End-to-end flow spanning multiple calls |
| `@Ignore` | Excluded — temporary skip |
| `@Bug` | Excluded — reproduces a known defect (kept out of the green run) |
| `@NotImplemented` | Excluded — scenario written, steps not yet created |

> `@Ignore`, `@Bug`, `@NotImplemented` are defined by the filter but **not currently used**
> by any scenario (all suites are green). They exist so a failing/pending scenario can be
> parked without breaking CI.

**Default filter** (from `RunnerForTest` / `junit-platform.properties`):
```
@Run and not @Ignore and not @Bug and not @NotImplemented
```

### Allure label tags

| Tag | Meaning |
|---|---|
| `@allure.label.epic:X` | Top-level Behaviors grouping (`System`, `Authentication`, `User_Lifecycle`, `Mail_Service`) |
| `@allure.label.suite:X` | Suites grouping (`Health_Check`, `Authentication`, `User_Management`, `Mail_Service`) |
| `@allure.label.subSuite:X` | Per-feature sub-suite (e.g. `Login`, `Create_User`, `Token_Security`, `Mailbox_Create`) |
| `@allure.label.story:X` | Story per scenario: `Positive_Scenario`, `Negative_Scenario`, `End_to_End_Flow` |
| `@allure.label.severity:critical` | Severity marker (used on smoke/critical scenarios) |

### Rate-limit pacing (driven by labels)

`@Before` hooks in `AccountsSteps` key off Allure **suite/subSuite** labels to stay within
the server's nginx/Go rate limits:

| Label on the Feature line | Pause before each scenario |
|---|---|
| `@allure.label.suite:User_Management` | 2 s |
| `@allure.label.subSuite:Login` | 13 s (Go LoginRateLimiter: 5 r/min) |

New scenarios inherit the pause automatically by carrying the matching Feature-level label.

### Epic → Suite → SubSuite map

| Epic | Suite | SubSuites |
|---|---|---|
| `System` | `Health_Check` | `Availability` |
| `Authentication` | `Authentication` | `Login`, `Logout` |
| `Authentication` | `User_Management` | `Token_Security` |
| `User_Lifecycle` | `User_Management` | `Create_User`, `Get_User`, `List_Users`, `User_Exists`, `Update_User`, `Patch_User`, `Delete_User`, `Options` |
| `Mail_Service` | `Mail_Service` | `Mailbox_Create`, `Mailbox_Get`, `Mailbox_Delete`, `Mail_Messages`, `Mail_Send` |

---

## HealthTests.feature

**Feature tags:** `@allure.label.epic:System @allure.label.suite:Health_Check @allure.label.subSuite:Availability`
**Scenarios: 3**

| # | Tags | Description |
|---|---|---|
| 1 | `@Run @Smoke` | Health endpoint returns 200 with `status: ok` and timestamp |
| 2 | `@Run @Smoke` | Response includes auto-generated `X-Request-ID` header |
| 3 | `@Run` | Response echoes provided `X-Request-ID` header value |

---

## LoginTests.feature

**Feature tags:** `@allure.label.epic:Authentication @allure.label.suite:Authentication @allure.label.subSuite:Login`
**Scenarios: 11** (4 positive, 7 negative)

| # | Tags | Description |
|---|---|---|
| 1 | `@Run @Smoke` | Login with valid credentials returns 200 and access token |
| 2 | `@Run` | Login response contains all required fields |
| 3 | `@Run` | Login invalidates previous token (re-login → old token rejected with 401) |
| 4 | `@Run` | Login after logout succeeds |
| 5 | `@Run` | Wrong password → 401 `INVALID_CREDENTIALS` |
| 6 | `@Run` | Non-existent email → 401 `INVALID_CREDENTIALS` |
| 7 | `@Run` | Invalid email format → 400 `VALIDATION_ERROR` |
| 8 | `@Run` | Short password → 400 `VALIDATION_ERROR` |
| 9 | `@Run` | Empty body → 400 `VALIDATION_ERROR` |
| 10 | `@Run` | Error body contains `request_id` |
| 11 | `@Run` | `X-Request-ID` echoed in error response header |

---

## CreateUserTests.feature

**Feature tags:** `@allure.label.epic:User_Lifecycle @allure.label.suite:User_Management @allure.label.subSuite:Create_User`
**Scenarios: 28** (13 positive incl. outlines, 15 negative)

| # | Tags | Description |
|---|---|---|
| 1 | `@Run @Smoke` | Minimal required fields → 201 with access token |
| 2 | `@Run` | All optional fields → 201 |
| 3 | `@Run` | Response body never contains `"password"` field |
| 4 | `@Run` | `access_token` matches regex `usr_\d+_[a-f0-9]{32}` |
| 5 | `@Run` | Metadata: `is_active=true`, `is_verified=false`, `login_count=0` |
| 6 | `@Run` | Username at minimum length (3) → 201 |
| 7 | `@Run` | Username at maximum length (30) → 201 |
| 8 | `@Run` | Empty interests array → 201 |
| 9 | `@Run` | Multiple interests (`coding,travel,music`) → 201 |
| 10 | `@Run @Smoke` | **Outline:** valid gender × 4 examples (`male`, `female`, `other`, `prefer_not_to_say`) |
| 11 | `@Run` | **Outline:** valid employment status × 5 examples |
| 12 | `@Run` | **Outline:** valid theme × 3 examples (`light`, `dark`, `system`) |
| 13 | `@Run` | Duplicate email → 409 `DUPLICATE_USER` (uses `_g` global scope) |
| 14 | `@Run` | Duplicate username → 409 `DUPLICATE_USER` |
| 15 | `@Run` | Invalid email → 400 `VALIDATION_ERROR` |
| 16 | `@Run` | Short password → 400 `VALIDATION_ERROR` |
| 17 | `@Run` | Username < 3 chars → 400 |
| 18 | `@Run` | Username > 30 chars → 400 |
| 19 | `@Run` | Missing `firstName` → 400 |
| 20 | `@Run` | `firstName` = 1 char → 400 |
| 21 | `@Run` | Invalid gender enum → 400 |
| 22 | `@Run` | Invalid employment status → 400 |
| 23 | `@Run` | Invalid theme → 400 |
| 24 | `@Run` | Bio > 500 chars → 400 |
| 25 | `@Run` | `VALIDATION_ERROR` response contains `request_id` |

---

## GetUserTests.feature

**Feature tags:** `@allure.label.epic:User_Lifecycle @allure.label.suite:User_Management @allure.label.subSuite:Get_User`
**Scenarios: 5**

| # | Tags | Description |
|---|---|---|
| 1 | `@Run @Smoke` | Get by ID → 200, body does NOT contain `access_token` or `password` |
| 2 | `@Run` | Get by ID → 200, returns same id and all core fields (typed `UserResp`) |
| 3 | `@Run` | Non-existent 24-char ID → 404 `USER_NOT_FOUND` |
| 4 | `@Run` | **Outline:** malformed IDs × 3 examples (`abc`, 24×`z`, `123`) → 404 |

---

## ListUsersTests.feature

**Feature tags:** `@allure.label.epic:User_Lifecycle @allure.label.suite:User_Management @allure.label.subSuite:List_Users`
**Scenarios: 12** (5 positive, 7 negative/boundary)

| # | Tags | Description |
|---|---|---|
| 1 | `@Run @Smoke` | Default list → 200, pagination fields present, page=1, perPage=10 |
| 2 | `@Run` | `per_page=10` → at most 10 results |
| 3 | `@Run` | `per_page=100` → at most 100 results |
| 4 | `@Run` | Response does NOT contain `access_token` or `password` |
| 5 | `@Run` | `Cache-Control` header contains `no-store` |
| 6 | `@Run` | **Outline:** invalid pagination × 7 (per_page 0/-5/100000, page 0/-1, non-numeric page/perPage) → no 5xx, status in {200,400} |

---

## UserExistsTests.feature

**Feature tags:** `@allure.label.epic:User_Lifecycle @allure.label.suite:User_Management @allure.label.subSuite:User_Exists`
**Scenarios: 6**

| # | Tags | Description |
|---|---|---|
| 1 | `@Run @Smoke` | HEAD existing user → 200, `X-User-Exists: true` |
| 2 | `@Run` | HEAD non-existent → 404, `X-User-Exists: false` |
| 3 | `@Run` | GET alias (existing) → 200, header `true` |
| 4 | `@Run` | GET alias (non-existent) → 404, header `false` |
| 5 | `@Run` | Malformed ID → 404, header `false` |
| 6 | `@Run` | After delete → exists returns `false` |

---

## UpdateUserTests.feature

**Feature tags:** `@allure.label.epic:User_Lifecycle @allure.label.suite:User_Management @allure.label.subSuite:Update_User`
**Scenarios: 7**

| # | Tags | Description |
|---|---|---|
| 1 | `@Run @Smoke` | Valid token → 200, response does NOT contain `access_token` |
| 2 | `@Run` | Changed email persists in subsequent GET |
| 3 | `@Run` | No auth header → 401 `MISSING_TOKEN` |
| 4 | `@Run` | Another user's token → 401 `INVALID_TOKEN` |
| 5 | `@Run` | Non-existent user ID with another user's token → 401 `INVALID_TOKEN` |
| 6 | `@Run` | Invalid email in body → 400 `VALIDATION_ERROR` |
| 7 | `@Run` | After logout, token is revoked → 401 `INVALID_TOKEN` |

---

## PatchUserTests.feature

**Feature tags:** `@allure.label.epic:User_Lifecycle @allure.label.suite:User_Management @allure.label.subSuite:Patch_User`
**Scenarios: 7**

| # | Tags | Description |
|---|---|---|
| 1 | `@Run @Smoke` | Patch `firstName` → 200, no `access_token` in body |
| 2 | `@Run` | Patch email only → 200, new email in response |
| 3 | `@Run` | Patch username only → 200 |
| 4 | `@Run` | Empty body `{}` → 200 (no-op) |
| 5 | `@Run` | No auth header → 401 `MISSING_TOKEN` |
| 6 | `@Run` | Another user's token → 401 `INVALID_TOKEN` |
| 7 | `@Run` | After logout → 401 `INVALID_TOKEN` |

---

## DeleteUserTests.feature

**Feature tags:** `@allure.label.epic:User_Lifecycle @allure.label.suite:User_Management @allure.label.subSuite:Delete_User`
**Scenarios: 6**

| # | Tags | Description |
|---|---|---|
| 1 | `@Run @Smoke` | Valid token → 204, subsequent GET → 404 `USER_NOT_FOUND` |
| 2 | `@Run` | 204 with empty body (no `"error"` in response) |
| 3 | `@Run` | No auth header → 401 `MISSING_TOKEN` |
| 4 | `@Run` | Non-existent ID with another user's token → 401 `INVALID_TOKEN` |
| 5 | `@Run` | Another user's token → 401 `INVALID_TOKEN` |
| 6 | `@Run` | Delete twice → second GET still returns 404 |

---

## LogoutTests.feature

**Feature tags:** `@allure.label.epic:Authentication @allure.label.suite:Authentication @allure.label.subSuite:Logout`
**Scenarios: 7**

| # | Tags | Description |
|---|---|---|
| 1 | `@Run @Smoke` | Returns 200 with `"true"` and `"revoked"` in body |
| 2 | `@Run` | PATCH with revoked token → 401 `INVALID_TOKEN` |
| 3 | `@Run` | PUT with revoked token → 401 |
| 4 | `@Run` | DELETE with revoked token → 401 |
| 5 | `@Run` | Double logout → second → 401 `INVALID_TOKEN` |
| 6 | `@Run` | No auth header → 401 `MISSING_TOKEN` |
| 7 | `@Run` | Re-login after logout succeeds, new token has all required fields |

---

## TokenSecurityTests.feature

**Feature tags:** `@allure.label.epic:Authentication @allure.label.suite:User_Management @allure.label.subSuite:Token_Security`
**Scenarios: 12** (all negative)

Guards auth-bypass and cross-account (IDOR) on the mutating user endpoints. See [[Token-Security]] for the full write-up, including the verified verdict on the reported "empty Bearer" bug.

| # | Tags | Description |
|---|---|---|
| 1 | `@Run` | PATCH with empty Bearer (`"Bearer "`) → 401 `INVALID_TOKEN_FORMAT` |
| 2 | `@Run` | PUT with empty Bearer → 401 `INVALID_TOKEN_FORMAT` |
| 3 | `@Run` | DELETE with empty Bearer → 401 `INVALID_TOKEN_FORMAT` |
| 4 | `@Run` | Logout with empty Bearer → 401 `INVALID_TOKEN_FORMAT` |
| 5 | `@Run` | Logged-out attacker with empty Bearer cannot DELETE another account → 401 |
| 6 | `@Run` | Logged-out attacker with empty Bearer cannot PATCH another account → 401 |
| 7 | `@Run` | **Outline:** malformed Authorization header × 5 (garbage, no `Bearer` prefix, `Basic`, `Bearer` only, numeric junk) → 401 |
| 8 | `@Run` | User B's valid token cannot logout user A → 401 `INVALID_TOKEN` |

> **Reported "empty Bearer auth-bypass" — NOT reproduced.** Verified against the live API: `Authorization: Bearer ` (empty token, trailing space) is rejected on all mutating endpoints with `401 INVALID_TOKEN_FORMAT`; the logged-out-attacker IDOR vector is also 401. These scenarios lock in that correct behavior.

---

## Mail feature files

Mail is split across five files, all under epic `Mail_Service` / suite `Mail_Service`:
`MailboxCreateTests` (`subSuite:Mailbox_Create`), `MailboxGetTests` (`Mailbox_Get`),
`MailboxDeleteTests` (`Mailbox_Delete`), `MailMessagesTests` (`Mail_Messages`),
`MailSendTests` (`Mail_Send`).

**Feature tags (per file):** `@allure.label.epic:Mail_Service @allure.label.suite:Mail_Service @allure.label.subSuite:<Mailbox_Create|Mailbox_Get|Mailbox_Delete|Mail_Messages|Mail_Send>`
**Scenarios: 38 total**

### Create Mailbox (13)
- Empty body → 201, all required fields present, token is UUID
- Custom `local_part` → email starts with local part
- **Outline:** 4 valid domains → email ends with `@{domain}`
- Boundary: local_part 3 chars (min) → 201
- Boundary: local_part 30 chars (max) → 201
- Allowed special chars (underscore, hyphen) → 201
- Duplicate domain + local_part → 409 `ADDRESS_TAKEN`
- Invalid domain → 400 `INVALID_DOMAIN`
- local_part < 3 chars → 400 `INVALID_LOCAL_PART`
- local_part > 30 chars → 400 `INVALID_LOCAL_PART`
- Uppercase in local_part → 400 `INVALID_LOCAL_PART`
- `@` in local_part → 400 `INVALID_LOCAL_PART`

### Get Mailbox (3)
- Valid token → 200, all fields, token matches
- Non-existent UUID token → 404 `MAILBOX_NOT_FOUND`
- Malformed non-UUID token → 404 `MAILBOX_NOT_FOUND`

### Get Messages (4)
- New mailbox → 200, count=0
- List items have no full `body` / `html_body` field (asserted via typed `MessagesListResp`)
- After send → count=1
- Non-existent mailbox → 404 `MAILBOX_NOT_FOUND`

### Get Single Message (4)
- Returns 200 with `body`, `subject`, `from`
- Non-existent message ID in valid mailbox → 404 `MESSAGE_NOT_FOUND`
- Non-existent mailbox token → 404 `MAILBOX_NOT_FOUND`
- Cross-mailbox access (message from A accessed via B token) → 404 `MESSAGE_NOT_FOUND`

### Send Message (7)
- Returns 201 with `subject` and `from`
- Without `html_body` → 201
- Sent message appears in GET messages list
- Sent message retrievable via GET by ID
- **Outline:** missing required field × 3 (`from`, `subject`, `body`) → 400 `VALIDATION_ERROR`
- Non-existent mailbox token → 404 `MAILBOX_NOT_FOUND`

### Delete Mailbox (7)
- Valid delete → 204, subsequent GET mailbox → 404
- After delete: GET messages → 404
- After delete with messages: GET individual message → 404
- Non-existent mailbox → 404 `MAILBOX_NOT_FOUND`
- Double delete → second → 404 `MAILBOX_NOT_FOUND`

---

## OptionsTests.feature

**Feature tags:** `@allure.label.epic:User_Lifecycle @allure.label.suite:User_Management @allure.label.subSuite:Options`
**Scenarios: 2**

| # | Tags | Description |
|---|---|---|
| 1 | `@Run @Smoke` | OPTIONS request → 204 |
| 2 | `@Run` | OPTIONS does not require Authorization header |
