**English** · [Tiếng Việt](VI-Auth-Recipes)

# Auth recipes

Copy-ready Auth Provider and Auth Profile configurations for common authentication schemes. Each recipe lists what the login flow must extract and the provider **Injection** rows to add. Use it after you know the basics from [Authentication](Authentication).

## Before you start

- Every recipe assumes a Flowise login flow that already extracts the named values into **unscoped** keys (`accessToken`, not `auth.accessToken`). See [Extract and inject](Flowise-Extract-and-Inject).
- Injection rows are written as `Location / Target / Value Template / Mode`, the four editable columns of **Authentication > Auth Providers > (edit) > Injection**. Add a row with right-click **Add Bearer header**, **Add session cookie**, **Add CSRF header**, or edit any row.
- Host used in examples: `app.example.com`. Actors: Alice, Bob, Admin, Anonymous.

## 1. Bearer token

Login extracts:

```text
access_token -> accessToken
expires_in   -> expiresIn
```

Injection:

```text
HEADER / Authorization / Bearer {{auth.accessToken}} / OVERRIDE
```

If the response already returns `Bearer ey...`, either extract the bare token with the `stripPrefix:Bearer ` transform, or use `{{auth.accessToken}}` without adding the prefix again. Otherwise the request carries `Bearer Bearer ...`.

## 2. Session cookie

Login response:

```http
HTTP/1.1 200 OK
Set-Cookie: SESSION=s-example; Path=/; HttpOnly; Secure
```

Flowise extract rule: Source side `RESPONSE`, Type `COOKIE`, Selector `SESSION`, variable `sessionId`.

Injection:

```text
COOKIE / SESSION / {{auth.sessionId}} / OVERRIDE
```

`COOKIE` injection merges into the request's Cookie header and replaces only the cookie with the same name. Cookie sessions usually return no expiry, so set **State TTL (s)** to a safe value (for example `180`); otherwise login may run before every target.

## 3. Bearer + cookie + CSRF

Login extracts `accessToken`, `sessionId`, `csrfToken`, `expiresIn`.

```text
HEADER / Authorization / Bearer {{auth.accessToken}} / OVERRIDE
COOKIE / SESSION       / {{auth.sessionId}}          / OVERRIDE
HEADER / X-CSRF-Token  / {{auth.csrfToken}}          / OVERRIDE
```

When the CSRF token is bound to the session cookie, extract both from the same login/refresh flow so you never pair values from two different sessions.

## 4. Several cookies

One row per cookie:

```text
COOKIE / SESSIONID / {{auth.sessionId}} / OVERRIDE
COOKIE / ROUTEID   / {{auth.routeId}}   / OVERRIDE
```

Never create one row with Target `Cookie` holding the whole cookie string. Target of a `COOKIE` row is a single cookie name.

## 5. Fixed API key per actor

No login flow needed.

1. Create the Auth Profile with **Provider** = **Manual**.
2. In its **Headers** tab add `X-API-Key = alice-api-key-example`.

Profile Headers and Cookies are injected (overwrite) into every request of that actor. If a template needs the key in a body or query, also add it to **Auth Variables** as `apiKey` and reference `{{auth.apiKey}}`.

## 6. Basic authentication

Pre-encoded, Manual profile, **Headers** tab:

```text
Authorization = Basic dXNlcjpleGFtcGxl
```

If a flow produces the base64 value, extract it to `basicCredential` and inject:

```text
HEADER / Authorization / Basic {{auth.basicCredential}} / OVERRIDE
```

## 7. Token in the query string

```text
QUERY / access_token / {{auth.accessToken}} / OVERRIDE
```

Target is the bare parameter name: no `?` or `=`. Only the written value (and the name, when the parameter is added) is URL-encoded; other parameters are left as they are. `OVERRIDE` replaces every parameter with that name in place, `APPEND` adds another one, `SKIP_IF_PRESENT` leaves the request alone if the name exists.

## 8. Device ID, nonce or precomputed hash at login

Stable per-actor values belong in **Credentials**:

```text
deviceId  = device-alice
loginHash = precomputed-hash-alice
```

The login flow injects them from `credentials.deviceId` and `credentials.loginHash`. If the hash depends on a timestamp or server nonce, compute it in the flow (Flowise transforms or an earlier step); never store an expiring hash as a credential. See [Values and transforms](Flowise-Values-and-Transforms).

## 9. Refresh token rotation

Provider: **Fallback** `REFRESH_THEN_LOGIN`, **Refresh flow** `Auth - Refresh`.

The refresh flow injects `auth.refreshToken` and extracts again:

```text
accessToken
refreshToken
expiresIn
```

If the refresh endpoint wants the refresh token in a header, put an inject rule on the refresh request itself: Target `REQUEST_HEADER`, Selector `Authorization`, Value source `TEMPLATE`, template `Bearer {{auth.refreshToken}}`, Write strategy `OVERWRITE`.

Extracted values are merged into the actor's state, so a new refresh token replaces the old one; if the refresh response has no new refresh token, the old one is kept. On the very first run there is no refresh token yet: refresh is skipped before sending and login runs. Key names must match exactly: if login extracts `refresh_token`, refresh must use `auth.refresh_token`.

## 10. Validate with `/me`

```text
Fallback:       VALIDATE_THEN_REFRESH_THEN_LOGIN
Validate flow:  GET /api/me
Success rule:   STATUS_CODE / 200
Failure rule:   STATUS_CODE / 401
```

The validate flow runs with the actor's state; give its step its own inject rule (for example `Bearer {{auth.accessToken}}`), because provider injection rules do not apply to the provider's own flows.

## 11. Anonymous actor

Create an Auth Profile `Anonymous` with **Provider** = **Manual** and no Headers, Cookies or Auth Variables. Use it in matrix rows that check unauthenticated access. Make sure the target template has no hard-coded `Authorization` or `Cookie`.

## 12. Login that needs a TOTP code

Store the secret in the profile's **TOTP** tab with key `otp`, then in the login flow inject:

```text
Target: REQUEST_JSON_PATH   Selector: otp   Value source: TEMPLATE   Template: {{totp:credentials.otp}}
```

The code is computed when the login request is sent. See [Authentication](Authentication).

## 13. Login that needs an e-mail OTP (Mailpit / MailHog)

In a lab where the app sends codes to Mailpit, the login flow can read the mail itself: clear the mailbox (`DELETE /api/v1/messages`), log in, search (`GET /api/v1/search?query=to:user@example.test`, regex `"ID":"([^"]+)"` → `mailId`), read `GET /api/v1/message/{{mailId}}` and extract the code with a regex such as `"Text":"[^"]*?\b(\d{6})\b`, then inject it into the verify step. Add a Sleep/Retry condition for mail that arrives late. Step-by-step: [Mail OTP guide](https://github.com/nquangit/Corestra/blob/main/guides/MAIL_OTP.md).

## What is not supported

| Case | Workaround |
| --- | --- |
| Auth value in a JSON body, form field or URL path | Provider injection only does `HEADER`, `COOKIE`, `QUERY`. Old `BODY_JSON`, `BODY_FORM`, `PATH` rows only warn. Put `{{auth.key}}` in the Access Template, use a Flow Target with Flowise inject rules, or add a local Session Handler injection rule (it supports form, JSON path and body targets). |
| Success/failure on a JSON field or custom logic | Use `JSON_PATH` with an operator (e.g. `$.authenticated EQUALS true`), `VARIABLE` on an extracted token, and AND groups to combine checks. See [Success and Failure rules](Authentication#success-and-failure-rules). |
| Counter-based OTP (`otpauth://hotp`) | Not supported; enter the code interactively (see [Values and transforms](Flowise-Values-and-Transforms)). |
| CAPTCHA on login | Not automated. Log in manually and type the resulting values into the profile (Manual provider, or Auth Variables with `MANUAL_ONLY`). |

## Quick diagnosis

| Symptom | Check |
| --- | --- |
| Login runs before every target | Does login extract an expiry? Is **State TTL (s)** `0`? |
| Alice's request carries Bob's token | Right Target Auth Profile on the row / right Session Profile selected? Separate credentials per profile? Token hard-coded in the template? |
| Cookie missing | `COOKIE` target must be the cookie name; does the `auth.*` key exist after login (Auth Variables tab)? |
| `Bearer Bearer ...` | Extracted token already has the prefix; drop it in the template or use `stripPrefix:Bearer `. |
| Refresh succeeds but target still gets 401 | Does refresh extract a new token under the same key the injection uses? |
| A 403 causes a re-login | Remove the 403 failure rule if 403 is a legitimate authorization denial. |
| Dry Run shows unresolved `auth.*` | The profile has no cached state yet; run auth once (for example **Run Auth Now** on a linked Session Profile). |
| Flow Contract warns about `auth.` names | Click **Fix auth.\* extractor names**. |
| Login "succeeds" but the session is not logged in | Success rule is only `STATUS_CODE = 200`; add a `BODY_CONTAINS` marker from the logged-in page. |

## Limits and gotchas

- Provider injection is not applied to the provider's own login, refresh, validate or keep-alive steps.
- Profile Headers and Cookies always overwrite; use them only for values that really belong to that actor.
- Never put real secrets in shared exports; use the sanitized export.

## See also

- [Authentication](Authentication)
- [Session Handler](Session-Handler)
- [Flowise extract and inject](Flowise-Extract-and-Inject)
- [Access Testing overview](Access-Testing-Overview)
- [Troubleshooting](Troubleshooting)
