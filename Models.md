# Models

All models live in `src/test/java/com/testFramework/play_qa_api/models/`.

**Naming convention:**
- `*Req` — request body (sent to API). Annotations: `@Data @Builder @NoArgsConstructor @AllArgsConstructor @JsonInclude(NON_NULL)`
- `*Resp` — response body (received from API). Annotations: `@Data @JsonIgnoreProperties(ignoreUnknown = true)`

`@JsonInclude(NON_NULL)` on all request classes means null fields are omitted from JSON — enabling partial/minimal request construction from the same class used for both create and patch operations.

---

## createUser Package

### CreateUserReq — `POST /users/create`, `PUT /users/update/{id}`, `PATCH /users/patch/{id}`

| Field | Type | Notes |
|---|---|---|
| `email` | `String` | |
| `username` | `String` | |
| `password` | `String` | Plain text, never returned in responses |
| `profile` | `ProfileReq` | |
| `contacts` | `ContactsReq` | |
| `address` | `AddressReq` | |
| `employment` | `EmploymentReq` | |
| `settings` | `SettingsReq` | |

### ProfileReq

| Field | Type | JSON key |
|---|---|---|
| `firstName` | `String` | `first_name` |
| `lastName` | `String` | `last_name` |
| `middleName` | `String` | `middle_name` |
| `avatarUrl` | `String` | `avatar_url` |
| `bio` | `String` | `bio` |
| `dateOfBirth` | `String` | `date_of_birth` |
| `gender` | `String` | `gender` — enum: `male`, `female`, `other`, `prefer_not_to_say` |
| `interests` | `List<String>` | `interests` |

### ContactsReq

| Field | Type | JSON key |
|---|---|---|
| `phone` | `String` | `phone` |
| `phoneVerified` | `Boolean` | `phone_verified` |
| `telegram` | `String` | `telegram` |
| `whatsapp` | `String` | `whatsapp` |
| `linkedin` | `String` | `linkedin` |
| `github` | `String` | `github` |
| `website` | `String` | `website` |
| `emergencyContact` | `String` | `emergency_contact` |

### AddressReq

| Field | Type | JSON key |
|---|---|---|
| `country` | `String` | `country` |
| `state` | `String` | `state` |
| `city` | `String` | `city` |
| `street` | `String` | `street` |
| `building` | `String` | `building` |
| `apartment` | `String` | `apartment` |
| `zipCode` | `String` | `zip_code` |
| `coordinates` | `CoordinatesReq` | `coordinates` |

### CoordinatesReq

| Field | Type |
|---|---|
| `latitude` | `Double` |
| `longitude` | `Double` |

### EmploymentReq

| Field | Type | JSON key |
|---|---|---|
| `status` | `String` | `status` — enum: `employed`, `unemployed`, `student`, `retired`, `freelancer` |
| `company` | `String` | `company` |
| `position` | `String` | `position` |
| `department` | `String` | `department` |
| `startDate` | `String` | `start_date` |
| `salary` | `SalaryReq` | `salary` |

### SalaryReq

| Field | Type |
|---|---|
| `amount` | `Double` |
| `currency` | `String` |

### SettingsReq

| Field | Type | JSON key |
|---|---|---|
| `language` | `String` | `language` — e.g., `"en"` |
| `timezone` | `String` | `timezone` — e.g., `"America/Los_Angeles"` |
| `theme` | `String` | `theme` — enum: `light`, `dark`, `system` |
| `notificationsEnabled` | `Boolean` | `notifications_enabled` |
| `emailNotifications` | `Boolean` | `email_notifications` |
| `smsNotifications` | `Boolean` | `sms_notifications` |
| `twoFactorEnabled` | `Boolean` | `two_factor_enabled` |
| `privateProfile` | `Boolean` | `private_profile` |

---

## createUser/response Package

### CreateUserResp — `POST /users/create` response

| Field | Type | JSON key | Notes |
|---|---|---|---|
| `id` | `String` | `id` | MongoDB ObjectId |
| `email` | `String` | `email` | |
| `username` | `String` | `username` | |
| `accessToken` | `String` | `access_token` | JWT — only in create response, not in GET |
| `profile` | `ProfileResp` | `profile` | |
| `contacts` | `Object` | `contacts` | Untyped — not individually asserted |
| `address` | `Object` | `address` | Untyped |
| `employment` | `Object` | `employment` | Untyped |
| `settings` | `Object` | `settings` | Untyped |
| `metadata` | `MetadataResp` | `metadata` | |

### UserResp — `GET /users/get/{id}` and list items

Same fields as `CreateUserResp` except **no `accessToken`** field — the GET endpoint does not return a JWT.

### ProfileResp

Mirrors `ProfileReq` field-for-field (same fields, same JSON keys). Separate class because it is a deserialization target (`@Data` only, no `@Builder`).

### MetadataResp

| Field | Type | JSON key | Notes |
|---|---|---|---|
| `createdAt` | `String` | `created_at` | |
| `updatedAt` | `String` | `updated_at` | |
| `expiresAt` | `String` | `expires_at` | |
| `lastLoginAt` | `String` | `last_login_at` | |
| `lastLoginIp` | `String` | `last_login_ip` | |
| `loginCount` | `Integer` | `login_count` | Expected `0` on fresh create |
| `isActive` | `Boolean` | `is_active` | Expected `true` on fresh create |
| `isVerified` | `Boolean` | `is_verified` | Expected `false` on fresh create |
| `isPremium` | `Boolean` | `is_premium` | |
| `role` | `String` | `role` | |
| `tags` | `List<String>` | `tags` | |
| `source` | `String` | `source` | |
| `userAgent` | `String` | `user_agent` | |

### UsersListResp — `GET /users/list` response

| Field | Type | JSON key |
|---|---|---|
| `users` | `List<UserResp>` | `users` |
| `page` | `Integer` | `page` |
| `perPage` | `Integer` | `per_page` |
| `totalPages` | `Integer` | `total_pages` |

---

## login Package

### LoginReq — `POST /api/v1/login` request

| Field | Type |
|---|---|
| `email` | `String` |
| `password` | `String` |

### LoginResp — `POST /api/v1/login` response

| Field | Type | JSON key |
|---|---|---|
| `success` | `Boolean` | `success` |
| `message` | `String` | `message` |
| `accessToken` | `String` | `access_token` |
| `userId` | `String` | `user_id` |
| `email` | `String` | `email` |
| `username` | `String` | `username` |
| `expiresAt` | `String` | `expires_at` |

---

## health Package

### HealthResp — `GET /api/v1/health` response

| Field | Type | Notes |
|---|---|---|
| `status` | `String` | Expected value: `"ok"` |
| `time` | `String` | Server timestamp |

---

## error Package

### ErrorResp — top-level error envelope (all non-2xx responses)

| Field | Type | JSON key |
|---|---|---|
| `success` | `Boolean` | `success` — always `false` |
| `error` | `ErrorDetailResp` | `error` |
| `timestamp` | `String` | `timestamp` |
| `requestId` | `String` | `request_id` |

### ErrorDetailResp

| Field | Type | Notes |
|---|---|---|
| `code` | `String` | Machine-readable, e.g., `INVALID_CREDENTIALS`, `DUPLICATE_USER`, `VALIDATION_ERROR` |
| `message` | `String` | Human-readable description |
| `details` | `String` | Extended description |
| `field` | `String` | Field name for field-level errors |
| `validation` | `List<ValidationErrorResp>` | Per-field validation failures |

### ValidationErrorResp

| Field | Type | Notes |
|---|---|---|
| `field` | `String` | Offending field name |
| `message` | `String` | Validation failure message |
| `value` | `Object` | The rejected value (untyped) |

---

## options Package

### UserOptionsResp — `OPTIONS /api/v1/users/options` response

| Field | Type | JSON key |
|---|---|---|
| `allowedMethods` | `List<String>` | `allowed_methods` |
| `endpoints` | `Map<String, String>` | `endpoints` |
| `authentication` | `AuthInfo` (inner class) | `authentication` |

**AuthInfo (static inner class):**

| Field | Type | JSON key |
|---|---|---|
| `type` | `String` | `type` — e.g., `"Bearer"` |
| `header` | `String` | `header` — e.g., `"Authorization"` |
| `format` | `String` | `format` — e.g., `"Bearer <token>"` |
| `requiredFor` | `List<String>` | `required_for` — methods requiring auth |

---

## mail Package

### CreateMailboxReq — `POST /api/v1/mail/create` request

| Field | Type | JSON key | Notes |
|---|---|---|---|
| `domain` | `String` | `domain` | Optional — server assigns default if null |
| `localPart` | `String` | `local_part` | Optional — server generates if null |

Sending `{}` (all null, `@JsonInclude(NON_NULL)`) is valid and creates a fully random mailbox.

### CreateMailboxResp — `POST /api/v1/mail/create` and `GET /api/v1/mail/{token}` response

Both endpoints return the same shape, so this model is reused for both.

| Field | Type | JSON key |
|---|---|---|
| `id` | `String` | `id` |
| `token` | `String` | `token` — UUID, used in all subsequent mail API calls |
| `emailAddress` | `String` | `email_address` |
| `domain` | `String` | `domain` |
| `expiresAt` | `String` | `expires_at` |
| `createdAt` | `String` | `created_at` |

### MessagesListResp — `GET /api/v1/mail/{token}/messages` response

| Field | Type | Notes |
|---|---|---|
| `messages` | `List<MessageResp>` | Items omit `body` and `html_body` (only `body_preview`) |
| `count` | `Integer` | Total message count |

### MessageResp — single message and list item

| Field | Type | JSON key | Notes |
|---|---|---|---|
| `id` | `String` | `id` | |
| `from` | `String` | `from` | |
| `subject` | `String` | `subject` | |
| `bodyPreview` | `String` | `body_preview` | Present in list response |
| `body` | `String` | `body` | Only in single-message GET |
| `htmlBody` | `String` | `html_body` | Only in single-message GET |
| `headers` | `Map<String, String>` | `headers` | Raw email headers |
| `receivedAt` | `String` | `received_at` | |

### SendMessageReq — `POST /api/v1/mail/{token}/send` request

| Field | Type | JSON key | Notes |
|---|---|---|---|
| `from` | `String` | `from` | Required |
| `subject` | `String` | `subject` | Required |
| `body` | `String` | `body` | Required |
| `htmlBody` | `String` | `html_body` | Optional |
