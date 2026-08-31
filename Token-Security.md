# Token Security

**Feature file:** `src/test/resources/tests/play_qa_api/TokenSecurityTests.feature`

Negative-only suite that guards the mutating user endpoints (`PUT` / `PATCH` / `DELETE` /
`logout`) against authentication-bypass and cross-account (IDOR) defects. Every scenario
asserts **both** the HTTP status **and** the error code, so a silent `200`/`204` would fail.

## Reported "empty Bearer" auth-bypass — verdict: NOT reproduced

A report claimed that `Authorization: Bearer ` (empty token, trailing space) bypasses auth
and re-authenticates a logged-out user, allowing PUT/PATCH/DELETE on another account.

**Verified against the live API (`https://www.play-qa.com`).** The server correctly rejects
the empty Bearer on every mutating endpoint:

```
HTTP 401
{
  "success": false,
  "error": {
    "code": "INVALID_TOKEN_FORMAT",
    "message": "Invalid authorization header format",
    "details": "Expected format: Bearer <token>"
  },
  "request_id": "..."
}
```

The core IDOR vector — a logged-out "attacker" sending an empty Bearer against **another**
account (DELETE and PATCH) — is also `401`. No bypass, no re-auth, no cross-account access.

The scenarios remain as green `@Run` regression tests expecting `401 INVALID_TOKEN_FORMAT`,
so any future regression to the reported behavior fails CI immediately.

## Error-code contract (observed)

| Situation | HTTP | error.code |
|---|---|---|
| No `Authorization` header | 401 | `MISSING_TOKEN` |
| Header present but malformed/empty (`Bearer `, `Basic ...`, no prefix) | 401 | `INVALID_TOKEN_FORMAT` |
| Well-formed but unknown / revoked / another user's token | 401 | `INVALID_TOKEN` |

## Supporting steps (AccountsSteps)

To send a **literal** Authorization header verbatim (bypassing the `bearerHeader()`
normalization), the suite uses raw-auth steps:

```gherkin
When Patch user "userId" with raw auth header "Bearer " firstName "newFirst" and save response as "patchResp"
When Update user "userId" with raw auth header "Bearer " and save response as "updateResp"
When Delete user "userId" with raw auth header "Bearer " and save response as "deleteResp"
When Logout user "userId" with raw auth header "Bearer " and save response as "logoutResp"
```

These map to `rest.patch/put/delete/postNoBody(path, "Authorization", rawHeader)` — the raw
value is passed straight through, which is exactly how a real client would send it. This is
what makes it possible to reproduce (and disprove) the "trailing space" report faithfully.

## Scenario index

See [[Feature-Files]] → TokenSecurityTests.feature for the full 12-scenario table.
