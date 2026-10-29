# Step Definitions

All glue is in `src/test/java/com/testFramework/steps/play_qa_api/`. The expressions below are copied from the pinned catalog `src/test/resources/pins/step-catalog.txt`, which `StepCatalogPinTest` keeps byte-identical to the code (see [[Quality-Gates]]). If you add, rename or remove a step, the pin fails until you update that golden in the same commit.

**132 steps + 3 hooks:** AccountsSteps 61, CommonSteps 30, MailSteps 31, OptionsSteps 6, HealthSteps 4.

Gherkin keywords are interchangeable at runtime. A step declared `@Then` can be written with `And`, `When` and so on. The tables show the keyword each step is declared with.

## How arguments are read

- **Input values are resolved.** An argument that supplies a value (an email, an id, a token, an expected value) goes through `ctx.str(...)`. If a context variable with that name exists, its value is used. Otherwise the text itself is used as a literal. See [[ScenarioContext]].
- **Target names are keys.** "save … as {string}" and "… in {string}" / "from {string}" name a context variable to write or read.
- **Some arguments are always literal.** They are marked *(literal)* below. For example, error codes, header names and values, and raw `Authorization` values are compared or sent exactly as written.
- **Request steps save the raw `Response`.** Use `Get and check status code …` on that response, or a `Convert …` step that turns it into a DTO for the field assertions.

```gherkin
When Create minimal user and save response as "createResp"
Then Get and check status code 201 from "createResp"
And Convert create user response "createResp" to CreateUserResp and save as "created"
And Save field id from CreateUserResp "created" as "userId"
And Save field accessToken from CreateUserResp "created" as "token"
When Patch user "userId" token "token" firstName "newFirst" and save response as "patchResp"
```

## Hooks

| Hook | Class | When | Effect |
|---|---|---|---|
| `before(Scenario)` | CommonSteps | every scenario | sets `ScenarioContext.scenarioName`, Allure name "Setup: init scenario context" |
| `paceCreateUserScenarios()` | AccountsSteps | `@allure.label.suite:User_Management` | `BaseSteps.pause("User Management", 2000)` |
| `paceLoginScenarios()` | AccountsSteps | `@allure.label.subSuite:Login` | `BaseSteps.pause("Login", 13000)` |

---

## CommonSteps (30)

### Data generation: each saves one fresh value

| Step | Value |
|---|---|
| `Given Save string {string} as {string}` | the first argument *(literal)* |
| `Given Generate email and save as {string}` | `Generator.email()` |
| `Given Generate username and save as {string}` | `Generator.username()` |
| `Given Generate password and save as {string}` | `Generator.password()` |
| `Given Generate first name and save as {string}` | `Generator.firstName()` |
| `Given Generate last name and save as {string}` | `Generator.lastName()` |
| `Given Generate sender email and save as {string}` | `Generator.senderEmail()` |
| `Given Generate message subject and save as {string}` | `Generator.messageSubject()` |
| `Given Generate message body and save as {string}` | `Generator.messageBody()` |
| `Given Generate invalid email and save as {string}` | `Generator.invalidEmail()` |
| `Given Generate short password and save as {string}` | `Generator.shortPassword()` |
| `Given Generate fake mongo id and save as {string}` | `Generator.fakeMongoId()` |
| `Given Generate fake uuid and save as {string}` | `Generator.fakeUuid()` |
| `Given Generate phone number and save as {string}` | `Generator.phoneNumber()` |
| `Given Generate string length {int} latin {string} numeric {string} and save as {string}` | `Generator.string(n, false, latin, numeric, false, false)`. `latin` / `numeric` are `"true"` / `"false"` *(literal)* |
| `Given Generate string of length {int} and save as {string}` | `Generator.alphanumericString(n)` |
| `Given Get current date and save as {string}` | today as `yyyy-MM-dd` |

### Status, headers, body

| Step | Checks |
|---|---|
| `When Get and check status code {int} from {string}` | exact status. The failure message shows the body |
| `Then Assert status code is one of {string} in {string}` | status is in a comma-separated list, e.g. `"200,400"` *(literal)* |
| `Then Assert response is not a server error in {string}` | status < 500 |
| `Then Assert response header {string} equals {string} in {string}` | header value equals *(literal name and value)* |
| `Then Assert response header {string} contains {string} in {string}` | header present and contains *(literal)* |
| `Then Assert response header {string} is present in {string}` | header present and not blank |
| `Then Assert response body contains {string} in {string}` | raw body contains the expected text. **The expected text is resolved from the context** |
| `Then Assert response body does not contain {string} in {string}` | raw body does not contain *(literal, not resolved)* |

### Context values

| Step | Checks |
|---|---|
| `Then Assert {string} not null` | the variable exists and does not stringify to `"null"` |
| `Then Assert {string} equals {string}` | `str(var)` equals the second argument *(literal)* |
| `Then Assert {string} contains {string}` | `str(var)` contains *(literal)* |
| `Then Assert {string} matches regex {string}` | `str(var)` matches the Java regex *(literal)* |
| `Then Print response {string}` | prints `[var] HTTP <status>` and the body to stdout, or the plain value |

The `equals` / `contains` / `matches regex` steps use `str(var)`. If the variable is missing, the **variable name itself** is compared, so `Assert "x" equals "x"` passes when `x` is undefined. Use `Assert {string} not null` first if presence matters.

---

## AccountsSteps (61)

### Login

| Step | Notes |
|---|---|
| `Given Login with email {string} password {string} and save token as {string}` | asserts 200, saves `access_token` |
| `Given Login with email {string} password {string} and save raw response as {string}` | saves the raw response |
| `Given Login with no body and save response as {string}` | posts the JSON string `{}` |
| `Then Convert login response {string} to LoginResp and save as {string}` | |
| `Then Assert login response {string} has all required fields` | access_token (non-blank), user_id, email, username, expires_at |
| `Then Save field accessToken from LoginResp {string} as {string}` | |
| `Then Save field userId from LoginResp {string} as {string}` | |

### Create user

| Step | Body |
|---|---|
| `When Create user with email {string} username {string} password {string} firstName {string} lastName {string} and save response as {string}` | exactly these fields |
| `When Create user with email {string} username {string} password {string} firstName {string} lastName {string} gender {string} and save response as {string}` | the same plus `profile.gender` |
| `When Create user with employment status {string} and save response as {string}` | `UserFixtures.randomUser()` + `employment.status` |
| `When Create user with theme {string} and save response as {string}` | random user + `settings.theme` |
| `When Create user with username length {int} and save response as {string}` | random user, username = `n` lowercase alphanumerics |
| `When Create user with interests {string} and save response as {string}` | random user, `profile.interests` = comma split. A blank value gives `[]` |
| `When Create user with bio of length {int} and save response as {string}` | random user, `profile.bio` of `n` chars |
| `When Create user with firstName length {int} and save response as {string}` | random user, `profile.first_name` of `n` chars (negative → `""`) |
| `When Create minimal user and save response as {string}` | random user. **Also saves `generatedEmail` and `generatedPassword`** |
| `When Create full user with all fields and save response as {string}` | random user + gender, bio, contacts, address, employment, settings |

| Step | Checks / saves |
|---|---|
| `Then Convert create user response {string} to CreateUserResp and save as {string}` | |
| `Then Assert CreateUserResp {string} has email {string}` | expected resolved |
| `Then Assert CreateUserResp {string} has username {string}` | expected resolved |
| `Then Assert CreateUserResp {string} has access token not null` | non-null, non-blank |
| `Then Assert CreateUserResp {string} metadata is_active is true` | |
| `Then Assert CreateUserResp {string} metadata is_verified is false` | |
| `Then Assert CreateUserResp {string} metadata login_count is 0` | |
| `Then Save field id from CreateUserResp {string} as {string}` | |
| `Then Save field accessToken from CreateUserResp {string} as {string}` | |

### Get / list users

| Step | Notes |
|---|---|
| `When Get user by id {string} and save response as {string}` | `GET /users/get/{id}` |
| `When Get users list and save response as {string}` | `GET /users/list` |
| `When Get users list page {string} perPage {string} and save response as {string}` | query params `page`, `per_page` (resolved, so any string can be sent) |
| `Then Convert get user response {string} to UserResp and save as {string}` | |
| `Then Assert UserResp {string} id equals {string}` | expected resolved |
| `Then Assert UserResp {string} has all core fields` | id, email, username, profile, metadata |
| `Then Convert users list response {string} to UsersListResp and save as {string}` | |
| `Then Assert users list {string} has pagination fields` | page, per_page, total_pages |
| `Then Assert users list {string} per page is {int}` | |
| `Then Assert users list {string} page is {int}` | |
| `Then Assert users list {string} count is at most {int}` | `users.size() <= n` |

### User exists

| Step | Notes |
|---|---|
| `When Check user exists by id {string} and save response as {string}` | `HEAD /users/exists/{id}` |
| `When Check user exists GET by id {string} and save response as {string}` | `GET /users/exists/{id}` |
| `Then Assert user exists header is {string} in response {string}` | `X-User-Exists` equals `"true"` / `"false"` *(literal)* |

### Update / patch (Bearer token from a context variable)

| Step | Body |
|---|---|
| `When Update user {string} token {string} firstName {string} lastName {string} email {string} username {string} and save response as {string}` | email, username, profile names |
| `When Update user {string} with no auth header and save response as {string}` | `UserFixtures.randomUpdate()`, no `Authorization` |
| `When Update user {string} with token {string} and invalid email and save response as {string}` | random update with `email: "notanemail"` |
| `When Patch user {string} token {string} firstName {string} and save response as {string}` | profile `first_name` + `last_name: "PatchedLastName"` |
| `When Patch user {string} token {string} email {string} and save response as {string}` | `{email}` only |
| `When Patch user {string} token {string} username {string} and save response as {string}` | `{username}` only |
| `When Patch user {string} with no auth header and save response as {string}` | random profile, no `Authorization` |
| `When Patch user {string} with empty body token {string} and save response as {string}` | `{}` |

### Delete / logout

| Step |
|---|
| `When Delete user {string} with token {string} and save response as {string}` |
| `When Delete user {string} with no auth header and save response as {string}` |
| `When Logout user {string} with token {string} and save response as {string}` (POST, no body) |
| `When Logout user {string} with no auth header and save response as {string}` |

### Raw Authorization header (security tests)

The header value is sent **verbatim** *(literal)*. `bearerHeader()` normalization is skipped, so `"Bearer "`, `"Basic …"` or a bare token reach the server exactly as written.

| Step | Body |
|---|---|
| `When Delete user {string} with raw auth header {string} and save response as {string}` | |
| `When Patch user {string} with raw auth header {string} firstName {string} and save response as {string}` | `first_name` + `last_name: "RawAuthLast"` |
| `When Update user {string} with raw auth header {string} and save response as {string}` | `UserFixtures.randomUpdate()` |
| `When Logout user {string} with raw auth header {string} and save response as {string}` | |

### Errors

| Step | Checks |
|---|---|
| `Then Convert error response {string} to ErrorResp and save as {string}` | |
| `Then Assert error code is {string} in {string}` | `error.code` equals *(literal)* |
| `Then Assert error message contains {string} in {string}` | `error.message` contains *(literal)* |
| `Then Assert error response has request_id in {string}` | non-blank `request_id` |
| `Then Assert error validation array is not empty in {string}` | `error.validation` non-empty |

Internally, every per-user request goes through one private helper per verb (`sendPut`, `sendPatch`, `sendDelete`, `sendLogout`), every create goes through `postCreateUser`, and both login steps share one `login(...)` request builder.

---

## MailSteps (31)

### Create mailbox

| Step | Body |
|---|---|
| `When Create mailbox with empty body and save response as {string}` | `{}` |
| `When Create mailbox with local part {string} and save response as {string}` | `local_part` |
| `When Create mailbox with domain {string} and save response as {string}` | `domain` |
| `When Create mailbox with domain {string} local part {string} and save response as {string}` | both |
| `Then Convert create mailbox response {string} to CreateMailboxResp and save as {string}` | |
| `Then Save field token from CreateMailboxResp {string} as {string}` | |
| `Then Save field emailAddress from CreateMailboxResp {string} as {string}` | |
| `Then Assert CreateMailboxResp {string} has all required fields` | id, token, email_address, domain, expires_at, created_at |
| `Then Assert CreateMailboxResp {string} token is UUID format` | |
| `Then Assert CreateMailboxResp {string} email contains domain {string}` | email ends with `@<domain>` (resolved) |
| `Then Assert CreateMailboxResp {string} email starts with {string}` | prefix resolved |

### Get mailbox and messages

| Step | Notes |
|---|---|
| `When Get mailbox by token {string} and save response as {string}` | |
| `Then Convert get mailbox response {string} to CreateMailboxResp and save as {string}` | |
| `Then Assert mailbox {string} token matches {string}` | expected resolved |
| `When Get messages for mailbox {string} and save response as {string}` | |
| `Then Convert messages list response {string} to MessagesListResp and save as {string}` | |
| `Then Assert messages list {string} count is {int}` | |
| `Then Assert messages list {string} count is greater than {int}` | |
| `Then Assert messages list {string} items have no body field` | reads the **raw response**: no item has `body` or `html_body` |
| `Then Save first message id from messages list {string} as {string}` | fails if the list is empty |
| `When Get message {string} from mailbox {string} and save response as {string}` | message id first, then token |
| `Then Convert message response {string} to MessageResp and save as {string}` | |
| `Then Assert message {string} has full body not null` | |
| `Then Assert message {string} has subject {string}` | expected resolved |
| `Then Assert message {string} has from {string}` | expected resolved |

### Send / delete

| Step | Body |
|---|---|
| `When Send message to mailbox {string} from {string} subject {string} body {string} and save response as {string}` | from, subject, body |
| `When Send message with html to mailbox {string} from {string} subject {string} body {string} htmlBody {string} and save response as {string}` | + `html_body` |
| `When Send message with missing field {string} to mailbox {string} and save response as {string}` | fixed valid values, leaving out the named field `from` / `subject` / `body` *(literal)* |
| `Then Convert send message response {string} to MessageResp and save as {string}` | |
| `Then Save field id from MessageResp {string} as {string}` | |
| `When Delete mailbox {string} and save response as {string}` | |

---

## HealthSteps (4)

| Step | Notes |
|---|---|
| `When Get health and save response as {string}` | |
| `When Get health with request id {string} and save response as {string}` | sends `X-Request-ID` (resolved) |
| `Then Convert health response {string} to HealthResp and save as {string}` | |
| `Then Assert health status is ok in {string}` | `status == "ok"` and non-blank `time` |

## OptionsSteps (6)

| Step | Notes |
|---|---|
| `When Send OPTIONS request to users and save response as {string}` | `OPTIONS /users/options` |
| `Then Convert options response {string} to UserOptionsResp and save as {string}` | |
| `Then Assert options allowed methods contains {string} in {string}` | *(literal)* |
| `Then Assert options allowed methods has {int} items in {string}` | |
| `Then Assert options endpoints map is not empty in {string}` | |
| `Then Assert options authentication type is {string} in {string}` | *(literal)* |

---

## Steps defined but not used by any feature

These steps are available and unit-tested, but no current scenario calls them:

- **Generation:** `Generate fake uuid…`, `Generate phone number…`, `Generate string length … latin … numeric …`, `Get current date…`
- **Context asserts and printing:** `Assert {string} not null`, `Assert {string} equals {string}`, `Assert {string} contains {string}`, `Print response {string}`
- **Login:** `Login with email … and save token as …`, `Save field accessToken from LoginResp…`, `Save field userId from LoginResp…`
- **Errors:** `Assert error message contains…`, `Assert error validation array is not empty…`
- **Mail:** `Save field emailAddress from CreateMailboxResp…`, `Save first message id from messages list…`, `Assert messages list … count is greater than …`
- **Options:** every step except `Send OPTIONS request…`. Both Options scenarios expect `204` and check only the status code. A 204 has no body, so the `UserOptionsResp` steps have nothing to parse against the live API

## Adding a step

1. Look for an existing expression first. The catalog above is complete.
2. Put the step in the class for its domain. It should hold `ctx` (and `rest` if it sends a request), resolve inputs with `ctx.str`, read stored objects with `ctx.required` / `ctx.response`, and build bodies from DTOs or `UserFixtures`.
3. Add an offline unit test in the matching `*StepsTest`. If the step sends a request, also add a case to `RequestPinTest`.
4. Update `src/test/resources/pins/step-catalog.txt` (and `requests.txt`) in the same commit, then run `mvn -Pquality verify`. See [[Quality-Gates]].
