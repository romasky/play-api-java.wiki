# Token Security

**Feature file:** `src/test/resources/tests/play_qa_api/TokenSecurityTests.feature`
**Labels:** epic `Authentication`, suite `User_Management` (so the 2 s pacing applies), sub-suite `Token_Security`
**Size:** 8 headers, 12 executed scenarios, all `@Run @Negative`

This file guards the mutating user endpoints (PUT, PATCH, DELETE, logout) against authentication bypass and cross-account (IDOR) access. Every scenario asserts the HTTP status, and all except the malformed-header outline also assert the error code. A silent `200`/`204` therefore fails.

## The "empty Bearer" report: not reproduced

A report claimed that `Authorization: Bearer ` (empty token, trailing space) bypasses authentication, including for a logged-out user acting on another account. Checked against `https://www.play-qa.com`, the server rejects it on every mutating endpoint:

```
HTTP 401
{ "error": { "code": "INVALID_TOKEN_FORMAT",
             "message": "Invalid authorization header format",
             "details": "Expected format: Bearer <token>" } }
```

These scenarios stay as green regression tests, so a regression to the reported behaviour fails CI.

## Scenarios

| Scenario | Request | Expected |
|---|---|---|
| PATCH with empty Bearer token | `Patch user … with raw auth header "Bearer " …` | 401 `INVALID_TOKEN_FORMAT` |
| PUT with empty Bearer token | `Update user … with raw auth header "Bearer " …` | 401 `INVALID_TOKEN_FORMAT` |
| DELETE with empty Bearer token | `Delete user … with raw auth header "Bearer " …` | 401 `INVALID_TOKEN_FORMAT` |
| Logout with empty Bearer token | `Logout user … with raw auth header "Bearer " …` | 401 `INVALID_TOKEN_FORMAT` |
| Logged-out user with empty Bearer cannot DELETE another account | attacker logs out, then sends DELETE on the victim with `"Bearer "` | 401 `INVALID_TOKEN_FORMAT` |
| Logged-out user with empty Bearer cannot PATCH another account | the same with PATCH | 401 `INVALID_TOKEN_FORMAT` |
| *Outline:* PATCH with malformed Authorization header ×5 | `Bearer notarealtoken`, `deadbeefdeadbeef`, `Basic dXNlcjpwYXNz`, `Bearer`, `Bearer 000000000000` | 401 (status only) |
| Valid token of user B cannot logout user A | `Logout user "userAId" with token "userBToken" …` | **403 `FORBIDDEN`** |

## Auth error contract (as asserted across the suite)

| Situation | HTTP | `error.code` |
|---|---|---|
| No `Authorization` header | 401 | `MISSING_TOKEN` |
| `Bearer ` with an empty token | 401 | `INVALID_TOKEN_FORMAT` |
| Garbage, no prefix, `Basic`, `Bearer` without a space | 401 | not asserted |
| Revoked token (after logout, or replaced by a newer login) on the user's own account | 401 | `INVALID_TOKEN` |
| **Valid token of another user** (PUT, PATCH, DELETE, logout; also when the target id does not exist) | **403** | **`FORBIDDEN`** |

The last row changed on the server on **2026-10-23**. It used to be `401 INVALID_TOKEN`, and the credential is now accepted but permission is denied. The six cross-user scenarios now expect 403 FORBIDDEN:

- Update ×2 (`UpdateUserTests`)
- Delete ×2 (`DeleteUserTests`)
- Patch ×1 (`PatchUserTests`)
- Logout ×1 (this file)

## How raw headers are sent

The four "raw auth header" steps pass the value straight to `RestHandler.authorization(rawHeader)`. `bearerHeader()` normalization is skipped, so `"Bearer "` reaches the server with its trailing space, exactly as a real client would send it. Normal token steps use `BaseSteps.bearerAuth(tokenVar)` instead. The "no auth header" steps send no `Authorization` header at all. See [[Core-RestHandler]] and [[Step-Definitions]].

`RequestPinTest` pins the outgoing `Authorization` of every step. Its golden distinguishes an absent header, an empty value and a real value, so a refactor cannot silently change what these tests send.
