# Core — TempMailHandler

**File:** `src/test/java/com/testFramework/core/TempMailHandler.java`

Higher-level utility for temporary email inbox creation and message polling against the play-qa.com mail API. Enables end-to-end email verification without browser or external mail service.

## Constants

| Constant | Value | Description |
|---|---|---|
| `BASE_URL` | from `PropertyHandler.get("baseUrl")` | Resolved once at class load |
| `MAIL_CREATE` | `/api/v1/mail/create` | Mailbox creation endpoint |
| `MAIL_MESSAGES` | `/api/v1/mail/{token}/messages` | List messages (path param template) |
| `POLL_INTERVAL_MS` | `3000L` | 3 seconds between poll attempts |

## Methods

### createMailbox()

```java
@Step("Create temp mailbox")
public CreateMailboxResp createMailbox()
```

POSTs an empty body (`{}`) to `/api/v1/mail/create`. Server generates a random local part and domain. Throws `RuntimeException` if response is not HTTP 201.

**Returns:** `CreateMailboxResp` with `id`, `token`, `emailAddress`, `domain`, `expiresAt`, `createdAt`.

### createMailbox(String localPart)

```java
@Step("Create temp mailbox with local part: {localPart}")
public CreateMailboxResp createMailbox(String localPart)
```

Creates a mailbox with a specific local part (the part before `@`). Domain is assigned by the server.

**Use case:** when you need a deterministic address to match against a registered username.

### waitForMessage(String token, long timeoutSec)

```java
@Step("Wait for message in mailbox {token} (up to {timeoutSec}s)")
public MessageResp waitForMessage(String token, long timeoutSec)
```

Polling loop that calls `GET /api/v1/mail/{token}/messages` every 3 seconds until a message arrives or the timeout expires.

**Behavior:**
- On each iteration: if response is 200 and `count > 0` → fetches and returns the **first** message via `getFullMessage()`
- If no message yet: sleeps 3 seconds, retries
- On timeout: throws `RuntimeException` with token and timeout info
- `InterruptedException` restores the interrupt flag and wraps in `RuntimeException`

> **Note:** Only the first message is ever retrieved. If multiple emails arrive in the mailbox (e.g., in parallel tests sharing a mailbox), only `messages[0]` is returned. There is no filtering by subject or sender.

### getFullMessage(String token, String messageId)

```java
@Step("Get full message {messageId} from mailbox {token}")
public MessageResp getFullMessage(String token, String messageId)
```

`GET /api/v1/mail/{token}/messages/{messageId}`. Returns the full `MessageResp` including `body` and `htmlBody` fields (absent from the list endpoint).

Throws `RuntimeException` if response is not HTTP 200.

## Implementation Notes

- Uses REST Assured `given()` directly with `.baseUri(BASE_URL)` — does **not** go through `RestHandler`. This keeps it self-contained but means these requests appear as separate Allure steps via AspectJ `@Step` weaving rather than nested under `RestHandler` steps.
- `BASE_URL` is `static final`, resolved at class load before any `RestHandler` instance exists. Both read from the same `PropertyHandler`, so they are always consistent.
- Poll interval is a fixed constant — no exponential backoff.

## Usage Example (in Java, e.g., custom setup)

```java
TempMailHandler mail = new TempMailHandler();
CreateMailboxResp mailbox = mail.createMailbox();
String token = mailbox.getToken();

// ... trigger email sending via API ...

MessageResp message = mail.waitForMessage(token, 30);
System.out.println(message.getSubject());
System.out.println(message.getBody());
```

In BDD tests, the mail steps in `MailSteps` cover the same operations via Gherkin.
