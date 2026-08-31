# Step Definitions

All step classes live in `com.testFramework.steps.play_qa_api`. Each class holds a `private final BaseSteps ctx = new BaseSteps()` for context access and forwards the `Scenario` reference in a `@Before` method.

---

## CommonSteps

**File:** `CommonSteps.java` — domain-agnostic reusable steps usable in any feature file.

### Data Generation

| Gherkin | Saves |
|---|---|
| `Given Save string {string} as {string}` | Literal string value |
| `Given Generate email and save as {string}` | `{10 alnum}@play-qa.com` |
| `Given Generate username and save as {string}` | `user_{8 alnum}` |
| `Given Generate password and save as {string}` | `Pass_{10 alnum}!1` |
| `Given Generate first name and save as {string}` | `Test{6 latin}` |
| `Given Generate last name and save as {string}` | `User{6 latin}` |
| `Given Generate sender email and save as {string}` | `{8 alnum}@example.com` |
| `Given Generate message subject and save as {string}` | `Subject {6 alnum}` |
| `Given Generate message body and save as {string}` | `Body {10 alnum}` |
| `Given Generate invalid email and save as {string}` | `notanemail_{4 alnum}` |
| `Given Generate short password and save as {string}` | `{4 alnum}` |
| `Given Generate fake mongo id and save as {string}` | 24 numeric digits |
| `Given Generate fake uuid and save as {string}` | `00000000-0000-0000-0000-{12 digits}` |
| `Given Generate phone number and save as {string}` | `+1{10 digits}` |
| `Given Generate string length {int} latin {string} numeric {string} and save as {string}` | Configurable character pool |
| `Given Generate string of length {int} and save as {string}` | `{n alnum}` |
| `Given Get current date and save as {string}` | `yyyy-MM-dd` |

### Assertions

| Gherkin | What it checks |
|---|---|
| `When Get and check status code {int} from {string}` | HTTP status code of stored `Response` |
| `Then Assert response header {string} equals {string} in {string}` | Exact header value match |
| `Then Assert response header {string} contains {string} in {string}` | Header value contains substring |
| `Then Assert response header {string} is present in {string}` | Header not null and not blank |
| `Then Assert response body contains {string} in {string}` | Body contains value (context-resolved) |
| `Then Assert response body does not contain {string} in {string}` | Body does not contain literal string |
| `Then Assert {string} not null` | Context value is not null and not `"null"` |
| `Then Assert {string} equals {string}` | Exact string equality |
| `Then Assert {string} contains {string}` | String contains substring |
| `Then Assert {string} matches regex {string}` | `String.matches(regex)` |

### Debug

| Gherkin | Behavior |
|---|---|
| `Then Print response {string}` | Prints HTTP status + body to stdout. No assertion. Remove after debugging. |

---

## AccountsSteps

**File:** `AccountsSteps.java` — user CRUD, auth, rate-limit hooks.

### Rate-Limit Hooks

```java
@Before("@allure.label.suite:User_Management")  // 2s sleep before each User_Management scenario
@Before("@allure.label.subSuite:Login")         // 13s sleep before each Login scenario
```

### Login

| Gherkin | Behavior |
|---|---|
| `Given Login with email {string} password {string} and save token as {string}` | POST /login, asserts 200 inline, saves `access_token` string |
| `Given Login with email {string} password {string} and save raw response as {string}` | POST /login, saves raw `Response` |
| `Given Login with no body and save response as {string}` | POST /login with `{}` body |
| `Then Convert login response {string} to LoginResp and save as {string}` | Deserializes to `LoginResp` |
| `Then Assert login response {string} has all required fields` | Checks 6 fields non-null/non-blank |
| `Then Save field accessToken from LoginResp {string} as {string}` | Extracts `.getAccessToken()` |
| `Then Save field userId from LoginResp {string} as {string}` | Extracts `.getUserId()` |

### Create User

| Gherkin | Behavior |
|---|---|
| `When Create user with email {string} username {string} password {string} firstName {string} lastName {string} and save response as {string}` | POST /users/create with 5 required fields |
| `When Create user with email {string} username {string} password {string} firstName {string} lastName {string} gender {string} and save response as {string}` | + gender in ProfileReq |
| `When Create user with employment status {string} and save response as {string}` | Auto-generates all fields; uses context for `status` only |
| `When Create user with theme {string} and save response as {string}` | Auto-generates all fields; uses context for `theme` only |
| `When Create user with username length {int} and save response as {string}` | Generates username of exact length |
| `When Create user with interests {string} and save response as {string}` | Comma-separated string → `List<String>` |
| `When Create user with bio of length {int} and save response as {string}` | Bio of exact length |
| `When Create user with firstName length {int} and save response as {string}` | firstName of exact length (0 = empty string) |
| `When Create minimal user and save response as {string}` | **Side effect:** saves `"generatedEmail"` and `"generatedPassword"` in local context |
| `When Create full user with all fields and save response as {string}` | All optional fields populated with hard-coded values |

### Create User Response

| Gherkin | Behavior |
|---|---|
| `Then Convert create user response {string} to CreateUserResp and save as {string}` | Deserializes to `CreateUserResp` |
| `Then Assert CreateUserResp {string} has email {string}` | Email field matches |
| `Then Assert CreateUserResp {string} has username {string}` | Username field matches |
| `Then Assert CreateUserResp {string} has access token not null` | Token not null and not blank |
| `Then Assert CreateUserResp {string} metadata is_active is true` | `metadata.isActive == true` |
| `Then Assert CreateUserResp {string} metadata is_verified is false` | `metadata.isVerified == false` |
| `Then Assert CreateUserResp {string} metadata login_count is 0` | `metadata.loginCount == 0` |
| `Then Save field id from CreateUserResp {string} as {string}` | Extracts `.getId()` |
| `Then Save field accessToken from CreateUserResp {string} as {string}` | Extracts `.getAccessToken()` |

### Get / List Users

| Gherkin | HTTP |
|---|---|
| `When Get user by id {string} and save response as {string}` | `GET /api/v1/users/get/{id}` |
| `When Get users list and save response as {string}` | `GET /api/v1/users/list` |
| `When Get users list page {string} perPage {string} and save response as {string}` | `GET /api/v1/users/list?page=X&per_page=Y` |
| `Then Convert get user response {string} to UserResp and save as {string}` | Deserializes to `UserResp` |
| `Then Convert users list response {string} to UsersListResp and save as {string}` | Deserializes to `UsersListResp` |
| `Then Assert users list {string} has pagination fields` | `page`, `perPage`, `totalPages` not null |
| `Then Assert users list {string} per page is {int}` | Integer equality |
| `Then Assert users list {string} page is {int}` | Integer equality |
| `Then Assert users list {string} count is at most {int}` | `list.size() <= max` |

### User Exists

| Gherkin | HTTP |
|---|---|
| `When Check user exists by id {string} and save response as {string}` | `HEAD /api/v1/users/exists/{id}` |
| `When Check user exists GET by id {string} and save response as {string}` | `GET /api/v1/users/exists/{id}` |
| `Then Assert user exists header is {string} in response {string}` | Checks `X-User-Exists` header |

### Update / Patch

| Gherkin | HTTP |
|---|---|
| `When Update user {string} token {string} firstName {string} lastName {string} email {string} username {string} and save response as {string}` | `PUT /api/v1/users/update/{id}` with Bearer |
| `When Update user {string} with no auth header and save response as {string}` | `PUT` without Authorization |
| `When Update user {string} with token {string} and invalid email and save response as {string}` | `PUT` with `"notanemail"` in body |
| `When Patch user {string} token {string} firstName {string} and save response as {string}` | `PATCH /api/v1/users/patch/{id}` |
| `When Patch user {string} token {string} email {string} and save response as {string}` | `PATCH` email only |
| `When Patch user {string} token {string} username {string} and save response as {string}` | `PATCH` username only |
| `When Patch user {string} with no auth header and save response as {string}` | `PATCH` without Authorization |
| `When Patch user {string} with empty body token {string} and save response as {string}` | `PATCH` with `{}` body |

### Delete / Logout

| Gherkin | HTTP |
|---|---|
| `When Delete user {string} with token {string} and save response as {string}` | `DELETE /api/v1/users/delete/{id}` |
| `When Delete user {string} with no auth header and save response as {string}` | `DELETE` without Authorization |
| `When Logout user {string} with token {string} and save response as {string}` | `POST /api/v1/users/logout/{id}` (no body) |
| `When Logout user {string} with no auth header and save response as {string}` | `POST /logout` without Authorization |

### Error Assertions

| Gherkin | Behavior |
|---|---|
| `Then Convert error response {string} to ErrorResp and save as {string}` | Deserializes to `ErrorResp` |
| `Then Assert error code is {string} in {string}` | `error.getError().getCode()` equals |
| `Then Assert error message contains {string} in {string}` | `error.getError().getMessage()` contains |
| `Then Assert error response has request_id in {string}` | `requestId` not null and not blank |
| `Then Assert error validation array is not empty in {string}` | `validation` list not empty |

---

## HealthSteps

**File:** `HealthSteps.java`

| Gherkin | Behavior |
|---|---|
| `When Get health and save response as {string}` | `GET /api/v1/health` |
| `When Get health with request id {string} and save response as {string}` | `GET /api/v1/health` + `X-Request-ID` header |
| `Then Convert health response {string} to HealthResp and save as {string}` | Deserializes to `HealthResp` |
| `Then Assert health status is ok in {string}` | `status == "ok"` and `time` not blank |

---

## MailSteps

**File:** `MailSteps.java`

### Create Mailbox

| Gherkin | Behavior |
|---|---|
| `When Create mailbox with empty body and save response as {string}` | POST with `{}` |
| `When Create mailbox with local part {string} and save response as {string}` | POST with `local_part` only |
| `When Create mailbox with domain {string} and save response as {string}` | POST with `domain` only |
| `When Create mailbox with domain {string} local part {string} and save response as {string}` | POST with both fields |
| `Then Convert create mailbox response {string} to CreateMailboxResp and save as {string}` | Deserializes |
| `Then Save field token from CreateMailboxResp {string} as {string}` | Extracts token |
| `Then Save field emailAddress from CreateMailboxResp {string} as {string}` | Extracts email address |
| `Then Assert CreateMailboxResp {string} has all required fields` | 6 fields not null |
| `Then Assert CreateMailboxResp {string} token is UUID format` | `UUID.fromString()` must succeed |
| `Then Assert CreateMailboxResp {string} email contains domain {string}` | `email.endsWith("@domain")` |
| `Then Assert CreateMailboxResp {string} email starts with {string}` | `email.startsWith(localPart)` |

### Get Mailbox

| Gherkin | HTTP |
|---|---|
| `When Get mailbox by token {string} and save response as {string}` | `GET /api/v1/mail/{token}` |
| `Then Convert get mailbox response {string} to CreateMailboxResp and save as {string}` | Reuses `CreateMailboxResp` model |
| `Then Assert mailbox {string} token matches {string}` | Token equality |

### Messages

| Gherkin | HTTP |
|---|---|
| `When Get messages for mailbox {string} and save response as {string}` | `GET /api/v1/mail/{token}/messages` |
| `Then Convert messages list response {string} to MessagesListResp and save as {string}` | Deserializes |
| `Then Assert messages list {string} count is {int}` | Exact count |
| `Then Assert messages list {string} count is greater than {int}` | `count > min` |
| `Then Assert messages list {string} items have no body field` | Raw JSON does not contain `"html_body"` |
| `Then Save first message id from messages list {string} as {string}` | `messages.get(0).getId()` |
| `When Get message {string} from mailbox {string} and save response as {string}` | `GET /api/v1/mail/{token}/messages/{id}` |
| `Then Convert message response {string} to MessageResp and save as {string}` | Deserializes |
| `Then Assert message {string} has full body not null` | `body != null` |
| `Then Assert message {string} has subject {string}` | Subject equals |
| `Then Assert message {string} has from {string}` | From equals |

### Send / Delete

| Gherkin | HTTP |
|---|---|
| `When Send message to mailbox {string} from {string} subject {string} body {string} and save response as {string}` | `POST /api/v1/mail/{token}/send` |
| `When Send message with html to mailbox {string} from {string} subject {string} body {string} htmlBody {string} and save response as {string}` | POST with `html_body` |
| `When Send message with missing field {string} to mailbox {string} and save response as {string}` | POST omitting `from`/`subject`/`body` |
| `Then Convert send message response {string} to MessageResp and save as {string}` | Deserializes |
| `Then Save field id from MessageResp {string} as {string}` | Extracts message id |
| `When Delete mailbox {string} and save response as {string}` | `DELETE /api/v1/mail/{token}` |

---

## OptionsSteps

**File:** `OptionsSteps.java`

| Gherkin | Behavior |
|---|---|
| `When Send OPTIONS request to users and save response as {string}` | `OPTIONS /api/v1/users/options` |
| `Then Convert options response {string} to UserOptionsResp and save as {string}` | Deserializes |
| `Then Assert options allowed methods contains {string} in {string}` | `allowedMethods.contains(method)` |
| `Then Assert options allowed methods has {int} items in {string}` | `list.size() == count` |
| `Then Assert options endpoints map is not empty in {string}` | `endpoints` not null and not empty |
| `Then Assert options authentication type is {string} in {string}` | `authentication.type` equals |
