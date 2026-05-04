# API Endpoints

**File:** `src/test/java/com/testFramework/play_qa_api/ApiPaths.java`

All paths are built off `BASE = "/api/v1"`. Static constants for fixed paths, static methods for paths with URL parameters.

## Constants (no path parameters)

| Constant | Full Path | HTTP Method | Description |
|---|---|---|---|
| `ApiPaths.HEALTH` | `/api/v1/health` | GET | Server health check |
| `ApiPaths.LOGIN` | `/api/v1/login` | POST | Authenticate, receive JWT |
| `ApiPaths.USERS_CREATE` | `/api/v1/users/create` | POST | Create new user |
| `ApiPaths.USERS_LIST` | `/api/v1/users/list` | GET | Paginated user list |
| `ApiPaths.USERS_OPTIONS` | `/api/v1/users/options` | OPTIONS | Describe allowed methods and auth |
| `ApiPaths.MAIL_CREATE` | `/api/v1/mail/create` | POST | Create temporary mailbox |

## Methods (path parameter injection)

| Method | Generated Path | HTTP Method | Description |
|---|---|---|---|
| `ApiPaths.usersGet(id)` | `/api/v1/users/get/{id}` | GET | Get user by ID |
| `ApiPaths.usersExists(id)` | `/api/v1/users/exists/{id}` | HEAD or GET | Check user existence |
| `ApiPaths.usersUpdate(id)` | `/api/v1/users/update/{id}` | PUT | Full user replacement |
| `ApiPaths.usersPatch(id)` | `/api/v1/users/patch/{id}` | PATCH | Partial user update |
| `ApiPaths.usersDelete(id)` | `/api/v1/users/delete/{id}` | DELETE | Delete user |
| `ApiPaths.usersLogout(id)` | `/api/v1/users/logout/{id}` | POST (no body) | Invalidate session token |
| `ApiPaths.mailGet(token)` | `/api/v1/mail/{token}` | GET | Get mailbox info |
| `ApiPaths.mailMessages(token)` | `/api/v1/mail/{token}/messages` | GET | List messages in mailbox |
| `ApiPaths.mailMessage(token, id)` | `/api/v1/mail/{token}/messages/{id}` | GET | Get full single message |
| `ApiPaths.mailSend(token)` | `/api/v1/mail/{token}/send` | POST | Send message into mailbox |
| `ApiPaths.mailDelete(token)` | `/api/v1/mail/{token}` | DELETE | Delete mailbox |

## Authentication

Endpoints requiring authentication use Bearer token in the `Authorization` header:

```
Authorization: Bearer <access_token>
```

The token is obtained from:
- `POST /api/v1/users/create` → `access_token` field in response
- `POST /api/v1/login` → `access_token` field in response

**Endpoints requiring auth:** update, patch, delete, logout.

## Rate Limits (server-side)

| Endpoint | Limit | Behavior on exceed |
|---|---|---|
| `POST /users/create` | ~30 req/min, burst 10 (Nginx) | Returns 404 (not 429) |
| `POST /login` | ~5 req/min (Go rate limiter) | Returns 429 |

Framework handles this via `@Before` hooks — see [[Architecture]].

## Error Response Format

All non-2xx responses return:

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "...",
    "validation": [
      { "field": "email", "message": "...", "value": "..." }
    ]
  },
  "timestamp": "2024-01-01T00:00:00Z",
  "request_id": "uuid"
}
```

Common error codes:

| Code | HTTP | Meaning |
|---|---|---|
| `VALIDATION_ERROR` | 400 | Input validation failed |
| `INVALID_CREDENTIALS` | 401 | Wrong email or password |
| `MISSING_TOKEN` | 401 | Authorization header absent |
| `INVALID_TOKEN` | 401 | Token expired or revoked |
| `DUPLICATE_USER` | 409 | Email or username already exists |
| `USER_NOT_FOUND` | 404 | User ID does not exist |
| `ADDRESS_TAKEN` | 409 | Mailbox address already exists |
| `INVALID_DOMAIN` | 400 | Domain not allowed |
| `INVALID_LOCAL_PART` | 400 | Local part validation failed |
| `MAILBOX_NOT_FOUND` | 404 | Mailbox token does not exist |
| `MESSAGE_NOT_FOUND` | 404 | Message ID does not exist |
