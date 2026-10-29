# Models (DTOs) and UserFixtures

DTOs live in `src/test/java/com/testFramework/play_qa_api/models/`. Every body the framework sends is a DTO, and every response a step inspects field by field is converted into one. The only exception is the `Login with no body` step, which posts the JSON string `{}`.

| Kind | Annotations | Effect |
|---|---|---|
| Request `*Req` | `@Data @Builder @NoArgsConstructor @AllArgsConstructor @JsonInclude(NON_NULL)` | Unset fields are **omitted** from the JSON, so a partial body is just a builder with fewer calls |
| Response `*Resp` | `@Data @JsonIgnoreProperties(ignoreUnknown = true)` | New server fields do not break deserialization |

JSON names are snake_case through `@JsonProperty` (for example `firstName` ↔ `first_name`). The DTO packages are excluded from CRAP, CPD, PIT and Dryer (see [[Quality-Gates]]).

## Requests

### `createUser/`. Also used as the body of PUT and PATCH.

| Class | Fields (JSON names) |
|---|---|
| `CreateUserReq` | `email`, `username`, `password`, `profile`, `contacts`, `address`, `employment`, `settings` |
| `ProfileReq` | `first_name`, `last_name`, `middle_name`, `avatar_url`, `bio`, `date_of_birth`, `gender`, `interests` (list) |
| `ContactsReq` | `phone`, `phone_verified`, `telegram`, `whatsapp`, `linkedin`, `github`, `website`, `emergency_contact` |
| `AddressReq` | `country`, `state`, `city`, `street`, `building`, `apartment`, `zip_code`, `coordinates` |
| `CoordinatesReq` | `latitude`, `longitude` |
| `EmploymentReq` | `status`, `company`, `position`, `department`, `start_date`, `salary` |
| `SalaryReq` | `amount`, `currency` |
| `SettingsReq` | `language`, `timezone`, `theme`, `notifications_enabled`, `email_notifications`, `sms_notifications`, `two_factor_enabled`, `private_profile` |

### Others

| Class | Fields |
|---|---|
| `login/LoginReq` | `email`, `password` |
| `mail/CreateMailboxReq` | `domain`, `local_part` |
| `mail/SendMessageReq` | `from`, `subject`, `body`, `html_body` |

## Responses

| Class | Fields |
|---|---|
| `createUser/response/CreateUserResp` | `id`, `email`, `username`, `access_token`, `profile` (`ProfileResp`), `contacts` / `address` / `employment` / `settings` (untyped `Object`), `metadata` (`MetadataResp`) |
| `createUser/response/UserResp` | the same as `CreateUserResp` without `access_token` |
| `createUser/response/UsersListResp` | `users` (list of `UserResp`), `page`, `per_page`, `total_pages` |
| `createUser/response/ProfileResp` | the same fields as `ProfileReq` |
| `createUser/response/MetadataResp` | `created_at`, `updated_at`, `expires_at`, `last_login_at`, `last_login_ip`, `login_count`, `is_active`, `is_verified`, `is_premium`, `role`, `tags`, `source`, `user_agent` |
| `login/LoginResp` | `success`, `message`, `access_token`, `user_id`, `email`, `username`, `expires_at` |
| `error/ErrorResp` | `success`, `error` (`ErrorDetailResp`), `timestamp`, `request_id` |
| `error/ErrorDetailResp` | `code`, `message`, `details`, `field`, `validation` (list of `ValidationErrorResp`) |
| `error/ValidationErrorResp` | `field`, `message`, `value` |
| `health/HealthResp` | `status`, `time` |
| `mail/CreateMailboxResp` | `id`, `token`, `email_address`, `domain`, `expires_at`, `created_at`. Also used for GET mailbox |
| `mail/MessageResp` | `id`, `from`, `subject`, `body_preview`, `body`, `html_body`, `headers` (map), `received_at` |
| `mail/MessagesListResp` | `messages` (list of `MessageResp`), `count` |
| `options/UserOptionsResp` | `allowed_methods`, `endpoints` (map), `authentication` (nested `AuthInfo`: `type`, `header`, `format`, `required_for`) |

Conversion always goes through a step that calls `BaseSteps.convertAndSave(rawVar, Type.class, saveAs)`, i.e. `response.as(Type.class)`.

## UserFixtures

`play_qa_api/UserFixtures.java` returns **fresh builders** with random valid values, so a step overrides only the field its scenario is about:

| Method | Returns |
|---|---|
| `randomProfile()` | `ProfileReq.builder()` with `Generator.firstName()` / `lastName()`, the only profile fields the API requires |
| `randomUser()` | `CreateUserReq.builder()` with random email, username, password and `randomProfile()` |
| `randomUpdate()` | `randomUser()` with `password(null)`, because an update never sends a password key |

```java
postCreateUser(varName, UserFixtures.randomUser()
        .settings(SettingsReq.builder().theme(ctx.str(themeVar)).build())
        .build());
```

`UserFixturesTest` covers the fixtures offline.

## Adding a DTO

1. Put it in the package for its domain.
2. Use the request or response annotation set above, and `@JsonProperty` for every snake_case name.
3. Convert into it through a `Convert … and save as …` step that uses `ctx.convertAndSave`. Do not add raw JSON or `Map` bodies.
