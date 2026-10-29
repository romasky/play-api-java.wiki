# Feature Files

All feature files are in `src/test/resources/tests/play_qa_api/`. Each file starts with `#language: en` and has three Allure label tags on the `Feature:` line.

## Tags

### Run-control and type tags (on each scenario)

| Tag | Meaning | Used on |
|---|---|---|
| `@Run` | Required by the run filter | all 126 scenario / outline headers |
| `@Smoke` | Minimum critical-path set | 19 |
| `@Positive` | Happy path | 49 |
| `@Negative` | Rejection, validation or error path | 59 |
| `@Flow` | Multi-call end-to-end flow | 18 |
| `@Bug` | Excluded: reproduces a known **server** defect | 0 |
| `@Ignore` | Excluded: temporary skip | 0 |
| `@NotImplemented` | Excluded: glue not written yet | 0 |

The filter is fixed in `RunnerForTest`:

```
@Run and not @Ignore and not @Bug and not @NotImplemented
```

`-Dcucumber.filter.tags` **cannot** change it (see [[Configuration]]). To run a subset, select feature files with `-Dcucumber.features=classpath:tests/play_qa_api/<File>.feature`.

### Allure label tags

The colon syntax is required: `@allure.label.<name>:<value>`.

| Tag | Where | Values |
|---|---|---|
| `@allure.label.epic:X` | Feature line | `System`, `Authentication`, `User_Lifecycle`, `Mail_Service` |
| `@allure.label.suite:X` | Feature line | `Health_Check`, `Authentication`, `User_Management`, `Mail_Service` |
| `@allure.label.subSuite:X` | Feature line | one per feature (see the table below) |
| `@allure.label.story:X` | scenario | `Positive_Scenario`, `Negative_Scenario`, `End_to_End_Flow` |
| `@allure.label.severity:critical` | scenario | 25 scenarios |

**The suite and sub-suite labels also drive rate-limit pacing.** `@allure.label.suite:User_Management` gets a 2 s pause and `@allure.label.subSuite:Login` gets a 13 s pause before each scenario. If you move a feature to another suite, its pacing changes too.

## Feature index

"Scenarios" counts executed scenarios, with each Examples row counted. The total is **152**, which is the number `mvn test -Dcucumber.execution.dry-run=true` reports.

| File | Feature | Epic / Suite / SubSuite | Headers (outlines) | Scenarios | Pause |
|---|---|---|---|---|---|
| `HealthTests.feature` | Health Check | System / Health_Check / Availability | 3 | 3 | none |
| `LoginTests.feature` | Login | Authentication / Authentication / Login | 11 | 11 | 13 s |
| `LogoutTests.feature` | Logout | Authentication / Authentication / Logout | 7 | 7 | none |
| `CreateUserTests.feature` | Create User | User_Lifecycle / User_Management / Create_User | 25 (3) | 34 | 2 s |
| `GetUserTests.feature` | Get User | User_Lifecycle / User_Management / Get_User | 4 (1) | 6 | 2 s |
| `ListUsersTests.feature` | List Users | User_Lifecycle / User_Management / List_Users | 6 (1) | 12 | 2 s |
| `UserExistsTests.feature` | User Exists | User_Lifecycle / User_Management / User_Exists | 6 | 6 | 2 s |
| `UpdateUserTests.feature` | Update User | User_Lifecycle / User_Management / Update_User | 7 | 7 | 2 s |
| `PatchUserTests.feature` | Patch User | User_Lifecycle / User_Management / Patch_User | 7 | 7 | 2 s |
| `DeleteUserTests.feature` | Delete User | User_Lifecycle / User_Management / Delete_User | 6 | 6 | 2 s |
| `OptionsTests.feature` | Options | User_Lifecycle / User_Management / Options | 2 | 2 | 2 s |
| `TokenSecurityTests.feature` | Token Security | Authentication / User_Management / Token_Security | 8 (1) | 12 | 2 s |
| `MailboxCreateTests.feature` | Mailbox Create | Mail_Service / Mail_Service / Mailbox_Create | 12 (1) | 15 | none |
| `MailboxGetTests.feature` | Mailbox Get | Mail_Service / Mail_Service / Mailbox_Get | 3 | 3 | none |
| `MailboxDeleteTests.feature` | Mailbox Delete | Mail_Service / Mail_Service / Mailbox_Delete | 5 | 5 | none |
| `MailMessagesTests.feature` | Mail Messages | Mail_Service / Mail_Service / Mail_Messages | 8 | 8 | none |
| `MailSendTests.feature` | Mail Send | Mail_Service / Mail_Service / Mail_Send | 6 (1) | 8 | none |
| **Total** | | | **126 (8)** | **152** | |

## Scenarios per file

Outlines show their Examples row count as ×N.

### HealthTests.feature (3)
- Health endpoint returns 200 with status ok and timestamp
- Health response includes X-Request-ID header auto-generated
- Health response echoes provided X-Request-ID header

### LoginTests.feature (11)
- Login with valid credentials returns 200 and token
- Login response contains all required fields
- Login invalidates previous token — old token returns 401 on PATCH
- Login after logout succeeds and issues new token
- Login with wrong password returns 401 INVALID_CREDENTIALS
- Login with non-existent email returns 401 INVALID_CREDENTIALS
- Login with invalid email format returns 400 VALIDATION_ERROR
- Login with password shorter than 8 chars returns 400 VALIDATION_ERROR
- Login with empty body returns 400 VALIDATION_ERROR
- Login error response contains request_id in body
- Login X-Request-ID is echoed in response header

### LogoutTests.feature (7)
- Logout returns 200 with success true message
- Logout revoked token — PATCH returns 401
- Logout revoked token — PUT also returns 401
- Logout revoked token — DELETE also returns 401
- Double logout — second attempt returns 401 INVALID_TOKEN
- Logout with no auth header returns 401 MISSING_TOKEN
- User can re-login after logout and receives new valid token

### CreateUserTests.feature (34)
- Create user with minimal required fields returns 201 with token
- Create user with all optional fields returns 201
- Response body never contains password field
- access_token format matches usr_{timestamp}_{hex} pattern
- Create user metadata fields are correct on creation
- Create user with username at minimum length 3 chars returns 201
- Create user with username at maximum length 30 chars returns 201
- Create user with empty interests array returns 201
- Create user with multiple interests returns 201
- *Outline:* Create user with valid gender enum returns 201, ×4 (`male`, `female`, `other`, `prefer_not_to_say`)
- *Outline:* Create user with valid employment status returns 201, ×5 (`employed`, `unemployed`, `student`, `retired`, `freelancer`)
- *Outline:* Create user with valid theme returns 201, ×3 (`light`, `dark`, `system`)
- Create user with duplicate email returns 409 DUPLICATE_USER
- Create user with duplicate username returns 409 DUPLICATE_USER
- Create user with invalid email returns 400 VALIDATION_ERROR
- Create user with password shorter than 8 chars returns 400 VALIDATION_ERROR
- Create user with username shorter than 3 chars returns 400 VALIDATION_ERROR
- Create user with username longer than 30 chars returns 400 VALIDATION_ERROR
- Create user missing profile.first_name returns 400 VALIDATION_ERROR
- Create user with first_name shorter than 2 chars returns 400 VALIDATION_ERROR
- Create user with invalid gender enum returns 400 VALIDATION_ERROR
- Create user with invalid employment status enum returns 400 VALIDATION_ERROR
- Create user with invalid theme enum returns 400 VALIDATION_ERROR
- Create user with bio longer than 500 chars returns 400 VALIDATION_ERROR
- VALIDATION_ERROR response contains request_id and error details

### GetUserTests.feature (6)
- Get user by ID returns 200 with expected fields
- Get user by ID returns the same id and all core fields
- Get user by non-existent ID returns 404 USER_NOT_FOUND
- *Outline:* Get user with malformed ID returns 404 USER_NOT_FOUND, ×3 (`abc`, 24 × `z`, `123`)

### ListUsersTests.feature (12)
- Get users list returns 200 with pagination fields
- Get users list with per_page 10 returns at most 10 results
- Get users list with per_page 100 returns 200
- Users list response does not contain access_token or password
- Users list has Cache-Control no-store header
- *Outline:* Users list with invalid pagination `<label>` does not 5xx, ×7 (per_page zero, negative or over max; page zero or negative; non-numeric page or per_page)

### UserExistsTests.feature (6)
- HEAD existing user returns 200 with X-User-Exists true
- HEAD non-existent user returns 404 with X-User-Exists false
- GET alias for exists with existing user returns 200 with X-User-Exists true
- GET alias for exists with non-existent user returns 404
- Check exists with malformed ID returns 404 with X-User-Exists false
- After delete user exists returns false

### UpdateUserTests.feature (7)
- Full update user with valid token returns 200
- PUT update persists changed email in subsequent GET
- PUT update with no Authorization header returns 401 MISSING_TOKEN
- PUT update with another user token returns 403 FORBIDDEN
- PUT update non-existent user with another user token returns 403 FORBIDDEN
- PUT update with invalid email returns 400 VALIDATION_ERROR
- PUT update after logout returns 401 INVALID_TOKEN

### PatchUserTests.feature (7)
- Partial update firstName returns 200
- Patch only email — other fields remain unchanged
- Patch only username returns 200
- Patch with empty body returns 200 with no changes
- Patch with no auth header returns 401 MISSING_TOKEN
- Patch with another user token returns 403 FORBIDDEN
- Patch after logout returns 401 INVALID_TOKEN

### DeleteUserTests.feature (6)
- Delete user with valid token returns 204 and subsequent GET returns 404
- Delete returns 204 with empty body
- Delete with no Authorization header returns 401 MISSING_TOKEN
- Delete non-existent user with another user token returns 403 FORBIDDEN
- Delete with another user token returns 403 FORBIDDEN
- Delete same user twice — second delete returns 404

### OptionsTests.feature (2)
- OPTIONS returns 204
- OPTIONS does not require Authorization header

### TokenSecurityTests.feature (12)
- PATCH with empty Bearer token is rejected 401 INVALID_TOKEN_FORMAT
- PUT with empty Bearer token is rejected 401 INVALID_TOKEN_FORMAT
- DELETE with empty Bearer token is rejected 401 INVALID_TOKEN_FORMAT
- Logout with empty Bearer token is rejected 401 INVALID_TOKEN_FORMAT
- Logged-out user with empty Bearer token cannot DELETE another account
- Logged-out user with empty Bearer token cannot PATCH another account
- *Outline:* PATCH with malformed Authorization header `<label>` is rejected 401, ×5
- Valid token of user B cannot logout user A (403 FORBIDDEN)

Details are on [[Token-Security]].

### MailboxCreateTests.feature (15)
- Create mailbox with empty body returns 201 with all required fields
- Create mailbox with custom local_part returns 201 with matching email
- *Outline:* Create mailbox with valid domain returns 201, ×4 (`play-qa.com`, `mail.play-qa.com`, `temp.play-qa.com`, `inbox.play-qa.com`)
- Create mailbox with local_part at minimum boundary 3 chars returns 201
- Create mailbox with local_part at maximum boundary 30 chars returns 201
- Create mailbox with allowed special chars underscore and hyphen returns 201
- Create duplicate mailbox local_part and domain returns 409 ADDRESS_TAKEN
- Create mailbox with invalid domain returns 400 INVALID_DOMAIN
- Create mailbox with local_part shorter than 3 chars returns 400 INVALID_LOCAL_PART
- Create mailbox with local_part longer than 30 chars returns 400 INVALID_LOCAL_PART
- Create mailbox with uppercase in local_part returns 400 INVALID_LOCAL_PART
- Create mailbox with @ in local_part returns 400 INVALID_LOCAL_PART

### MailboxGetTests.feature (3)
- Get mailbox by token returns 200 with all expected fields
- Get mailbox with non-existent token returns 404 MAILBOX_NOT_FOUND
- Get mailbox with malformed token returns 404 MAILBOX_NOT_FOUND

### MailboxDeleteTests.feature (5)
- Delete mailbox returns 204 and subsequent GET returns 404
- Delete mailbox — GET messages also returns 404
- Delete mailbox with messages — message retrieval also returns 404
- Delete non-existent mailbox returns 404 MAILBOX_NOT_FOUND
- Delete mailbox twice — second returns 404 MAILBOX_NOT_FOUND

### MailMessagesTests.feature (8)
- Get messages for new mailbox returns 200 with count 0
- Messages list does not contain html_body field
- After sending message count is 1
- Get messages for non-existent mailbox returns 404 MAILBOX_NOT_FOUND
- Get message by ID returns 200 with full body and html_body
- Get message with non-existent message ID returns 404 MESSAGE_NOT_FOUND
- Get message with non-existent mailbox token returns 404 MAILBOX_NOT_FOUND
- Cross-mailbox message access returns 404 MESSAGE_NOT_FOUND

### MailSendTests.feature (8)
- Send message returns 201 with full message object
- Send message without html_body returns 201
- Sent message appears in GET messages list
- Sent message is retrievable via GET messages ID
- *Outline:* Send message missing required field `<field>` returns 400 VALIDATION_ERROR, ×3 (`from`, `subject`, `body`)
- Send message to non-existent mailbox returns 404 MAILBOX_NOT_FOUND

## Writing a scenario

```gherkin
@Run @Negative @allure.label.story:Negative_Scenario
Scenario: Patch with another user token returns 403 FORBIDDEN
  When Create minimal user and save response as "ownerResp"
  Then Get and check status code 201 from "ownerResp"
  ...
```

- Tag every scenario with `@Run`, one of `@Positive` / `@Negative` / `@Flow`, and the matching `@allure.label.story:...`. Add `@Smoke` and `@allure.label.severity:critical` for critical-path scenarios.
- Use only existing steps ([[Step-Definitions]]). Before calling the API, check the bindings with a dry run.
- If a scenario asserts the correct contract and fails because the **server** is wrong, tag it `@Bug` instead of `@Run` and report the defect. Do not bend the assertion to match the bug.
- If you add scenarios on purpose, the dry-run count changes. Update the expected `152` wherever it is documented (this wiki, `.claude/skills/ub-mode/SKILL.md`).
