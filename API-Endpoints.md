# API Endpoints

`src/test/java/com/testFramework/play_qa_api/ApiPaths.java` holds every path. All paths start with `BASE = "/api/v1"`. Fixed paths are constants, and paths with parameters are static methods. `ApiPathsTest` pins each one.

## Constants

| Constant | Path | Verb |
|---|---|---|
| `ApiPaths.HEALTH` | `/api/v1/health` | GET |
| `ApiPaths.LOGIN` | `/api/v1/login` | POST |
| `ApiPaths.USERS_CREATE` | `/api/v1/users/create` | POST |
| `ApiPaths.USERS_LIST` | `/api/v1/users/list` | GET (query `page`, `per_page`) |
| `ApiPaths.USERS_OPTIONS` | `/api/v1/users/options` | OPTIONS |
| `ApiPaths.MAIL_CREATE` | `/api/v1/mail/create` | POST |

## Methods

| Method | Path | Verb | Auth |
|---|---|---|---|
| `usersGet(id)` | `/api/v1/users/get/{id}` | GET | none |
| `usersExists(id)` | `/api/v1/users/exists/{id}` | HEAD or GET | none |
| `usersUpdate(id)` | `/api/v1/users/update/{id}` | PUT | Bearer |
| `usersPatch(id)` | `/api/v1/users/patch/{id}` | PATCH | Bearer |
| `usersDelete(id)` | `/api/v1/users/delete/{id}` | DELETE | Bearer |
| `usersLogout(id)` | `/api/v1/users/logout/{id}` | POST, no body | Bearer |
| `mailGet(token)` | `/api/v1/mail/{token}` | GET | mailbox token in the path |
| `mailMessages(token)` | `/api/v1/mail/{token}/messages` | GET | |
| `mailMessage(token, id)` | `/api/v1/mail/{token}/messages/{id}` | GET | |
| `mailSend(token)` | `/api/v1/mail/{token}/send` | POST | |
| `mailDelete(token)` | `/api/v1/mail/{token}` | DELETE | |

## Authentication

Mutating user endpoints require `Authorization: Bearer <access_token>`. The token comes from `access_token` in the response of `POST /users/create` or `POST /login`. In steps this header is built by `BaseSteps.bearerAuth(tokenVar)`. Raw values for negative tests are built by `RestHandler.authorization(raw)` (see [[Core-RestHandler]]).

## Rate limits (server side)

From the comments on the pacing hooks in `AccountsSteps`:

| Endpoint | Limit | Framework pacing |
|---|---|---|
| `POST /users/create` | Nginx `create_user` zone, 30 r/min, burst 10 | 2 s before each `User_Management` suite scenario |
| `POST /login` | Go `LoginRateLimiter`, 5 r/min | 13 s before each `Login` sub-suite scenario |

## Error response

Non-2xx responses have this shape (`ErrorResp`):

```json
{
  "success": false,
  "error": { "code": "VALIDATION_ERROR", "message": "...", "details": "...", "field": "...", "validation": [ ] },
  "timestamp": "...",
  "request_id": "..."
}
```

Error codes asserted by the current features:

| Code | HTTP | Asserted when |
|---|---|---|
| `VALIDATION_ERROR` | 400 | invalid create/login/update/send-message input |
| `INVALID_DOMAIN` | 400 | mailbox domain not allowed |
| `INVALID_LOCAL_PART` | 400 | mailbox local part too short or too long, uppercase, contains `@` |
| `INVALID_CREDENTIALS` | 401 | wrong password, unknown email |
| `MISSING_TOKEN` | 401 | no `Authorization` header |
| `INVALID_TOKEN_FORMAT` | 401 | `Authorization: Bearer ` (empty token) |
| `INVALID_TOKEN` | 401 | revoked token (after logout or re-login) |
| `FORBIDDEN` | 403 | valid token of **another** user (update, patch, delete, logout), even for a non-existent target id |
| `USER_NOT_FOUND` | 404 | unknown or malformed user id |
| `MAILBOX_NOT_FOUND` | 404 | unknown, malformed or deleted mailbox |
| `MESSAGE_NOT_FOUND` | 404 | unknown message id, or a message that belongs to another mailbox |
| `DUPLICATE_USER` | 409 | email or username already taken |
| `ADDRESS_TAKEN` | 409 | mailbox address already taken |

The server changed on **2026-10-23**: a valid token of a different user used to get `401 INVALID_TOKEN` and now gets **`403 FORBIDDEN`**. The six affected scenarios were updated to expect 403.
