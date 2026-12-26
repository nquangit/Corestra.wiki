**English** · [Tiếng Việt](VI-Authentication)

# Authentication

The **Authentication** tab defines how Corestra logs in and who it logs in as. An **Auth Provider** describes the login behaviour once (which flows to run, how to inject the result, how to recognise success and failure). An **Auth Profile** is one real actor (Alice, Bob, Admin, Anonymous) with its own credentials and its own cached auth state. Session Handler, Auto Trigger, Manual Testing and Access Testing all reuse these objects, so you build login once and use it everywhere.

## Before you start

- Build the login flow (and optionally refresh, validate and keep-alive flows) in Flowise first. Provider dropdowns only list existing Flowise flows. See [Flowise flows and steps](Flowise-Flows-and-Steps) and [Extract and inject](Flowise-Extract-and-Inject).
- Ready-made provider configurations for common schemes are in [Auth recipes](Auth-Recipes).

## How the pieces fit

| Object | Holds | One per |
| --- | --- | --- |
| Auth Provider | Login / Refresh / Validate / Keep-alive flows, fallback policy, target retry policy, State TTL, injection rules, success/failure rules, keep-alive rules | login mechanism (for example "Retail Web Login") |
| Auth Profile | Name, Role, Provider, Credentials, TOTP secrets, Auth Variables, Headers, Cookies, expiry | real user / actor |

At run time Corestra takes the Auth Profile, runs the provider's flows with that profile's `credentials.*`, stores the extracted values in that profile's **Auth Variables**, and then injects them into the target request with the provider's injection rules. Alice's and Bob's state never mix.

Worked example used on this page: `app.example.com` has `POST /api/login` returning a JSON `access_token`, `refresh_token`, `expires_in` and a `SESSION` cookie. Alice and Bob are two customers.

## Prepare the login flow

1. In **Flowise**, capture the login request into a flow named `Auth - Login`.
2. Replace the hard-coded credentials with inject rules that read profile credentials, for example a `REQUEST_JSON_PATH` rule with selector `username` and variable `credentials.username`, and another for `password` with `credentials.password`.
3. Add extract rules on the response, using **unscoped** names:
   - JSON path `access_token` to `accessToken`
   - JSON path `refresh_token` to `refreshToken`
   - JSON path `expires_in` to `expiresIn`
   - Cookie `SESSION` to `sessionId`
4. Test it from **Execution > Run Context…** with an Auth Profile or with custom `credentials.username` / `credentials.password` values.

Name extractors `accessToken`, not `auth.accessToken`. The provider exposes every extracted key as `{{auth.<key>}}`. Older `auth.`-prefixed names still work (they are normalised when stored) but produce warnings; see **Fix auth.\* extractor names** below.

Optional flows:

- **Refresh flow** (`Auth - Refresh`): injects `auth.refreshToken` (or `auth.sessionId`) and extracts the new `accessToken`, expiry and, if the server rotates it, a new `refreshToken`.
- **Validate flow**: a cheap read-only request such as `GET /api/me`. Never use a state-changing endpoint.
- **Keep-alive flow**: a request that keeps an existing session alive; see "Keep the session alive" below.

## Create an Auth Provider

1. Open **Authentication > Auth Providers**.
2. Right-click the provider cards (or the empty area) and choose **Add provider**. The **Add Auth Provider** dialog opens.
   Each provider is a card: an icon for its login kind (token, cookie, SigV4 or flow, read from its injection rules), **Login / Refresh / Validate / Keep-alive** chips (green with ✓ = a flow is set, dashed = none), the Health pill, TTL, Inject/OK/Fail rule counts and the avatars of the users on it (up to 5, then `+N`). Tooltips appear only where something is not written out: the kind icon (how it was chosen), a set flow chip (the flow name), the Health pill (each error or warning), the avatars (who they are) and clipped text; the rest of the card shows nothing on hover. Avatar colours: up to six roles get six different colours, and a new role never changes the colour of an existing one.
   Shortcut: in **Flowise**, right-click the login flow's tab and choose **Create Auth Provider from Flow…**. The same dialog opens with that flow as **Login Flow** and its name as provider name (disabled while an Access plan runs).
   OAuth 2.0 / OIDC: **+** (or right-click the list) → **New provider from template…** generates the provider and its Flowise flows for client credentials, password, rotating refresh token or authorization code + PKCE; see [Auth recipes](Auth-Recipes#14-oauth-20--oidc-from-a-template).
3. Fill the top fields:

| Field | What to set |
| --- | --- |
| **Name** / **Enabled** | A reusable name, for example `Retail Web Login`. A disabled provider is not used. |
| **Description** | Free text. |
| **Login flow** | The flow that sends credentials and extracts auth state. Required unless Fallback is `MANUAL_ONLY`. |
| **Refresh flow** | Optional. Used by refresh policies. |
| **Validate flow** | Optional. Used by `VALIDATE_THEN_REFRESH_THEN_LOGIN`. |
| **Keep-alive flow** | Optional. Used only by the Session Handler scheduler and when local TTL expires on traffic. **None** keeps the old behaviour. |
| **Fallback** | What to run when the state is missing or stale (table below). |
| **Target retry** | What to do when a target or live response matches a Failure rule (table below). |
| **Live resend** | Drawer section **Re-login & resend**: method chips and path pattern rows that decide what the Session Handler may replay on live traffic after a re-login (see [Live resend](#live-resend)). |
| **State TTL (s)** | Reuse period when the flows do not extract an expiry. Default 300, range 0 to 86400. `0` means the state is stale immediately, so every target authenticates again. |

4. Read the **Flow Contract** box. It lists **Required inputs** (for example `credentials.username`), **Produced Auth State** (each extracted key and its `{{auth.key}}` form, with the flow and step that produces it), the number of **Suggested target rules**, and `ERROR:` / `WARNING:` lines. Errors block saving. A lone `}}` in a nested JSON body (`{"user":{"meta":{}}}`) is plain text, not a malformed placeholder. Click **Refresh analysis** after changing a flow in Flowise.
5. Open the **Injection** tab and add the rules that put auth state into target requests (see next section).
6. Open **Success** and **Failure** and add outcome rules.
7. Click OK. If there are blocking errors you get **Auth Provider has blocking errors** and the dialog stays open.

Fallback policies:

| Fallback | Behaviour when the state is missing or stale |
| --- | --- |
| `LOGIN_ONLY` (default) | Run the login flow. |
| `REFRESH_THEN_LOGIN` | Run the refresh flow; if it fails, run login. If the refresh inputs (for example `auth.refreshToken`) are missing or blank, refresh is skipped before anything is sent and login runs. |
| `VALIDATE_THEN_REFRESH_THEN_LOGIN` | Run the validate flow first; refresh, then login, only if validation fails. |
| `MANUAL_ONLY` | Never run flows. Use the values you typed into the Auth Profile. Or [take them from a browser request](#take-a-session-from-a-browser-request). |

Target retry policies (used by Access Testing, Race runs and live traffic of Session Handler profiles linked to this provider):

| Target retry | Behaviour when a response matches an enabled Failure rule |
| --- | --- |
| `NO_RETRY` (default) | Leave the response untouched. |
| `REFRESH_AND_RETRY_ONCE` | Refresh, then send the request once more. |
| `LOGIN_AND_RETRY_ONCE` | Log in again, then send it once more. |
| `REFRESH_THEN_LOGIN_AND_RETRY_ONCE` | Refresh, fall back to login, then send it once more. |

### Live resend

Open the provider and pick **Re-login & resend** in the drawer. Live traffic only (Session Handler profiles linked to this provider); Access Testing and Race runs ignore the resend rules.

| Control | Default | Meaning |
| --- | --- | --- |
| **Re-login on live failure** | Off | **Off** / **Re-login only** / **Re-login + resend**. Off sets **Target retry** to `NO_RETRY`, which Access Testing and Race runs also use. |
| **Resend after re-login** | GET, HEAD, OPTIONS | Click a method chip to turn it on or off. Quick sets: **Safe methods (default)**, **All**, **Never**. No method = never resend: the re-login still happens and Burp gets the original response. |
| **Never re-login or resend for these paths** | logout/sign-off row + `revoke` row | One pattern per row, matched against the path with its query: **Regex · i** (case-insensitive), **Contains**, **Prefix** or **Advanced regex**. Each row has an on/off box and **⚗ Test**. A matching request never triggers a re-login and is never resent; injecting a session into one logs a WARN in the [Log](Log) tab. No rows = none. |
| **Test path** | | Type a path such as `/api/logout?x=1`: the line below names the pattern that matches, or says re-login and resend apply. |
| **When the session is not ready** | Corestra response | **Corestra response** (Burp gets a `503` from Corestra, nothing reaches the target), **Drop** or **Send anyway**. See [Session Handler](Session-Handler#when-the-session-is-not-ready-fail-closed). |
| **Strip captured identity before injecting this user's session** | Off | Removes the captured cookies, headers and query parameters (the provider's names plus usual session names) before this user's session is injected, so a request captured as Alice and sent as Bob does not keep Alice's cookies. |

Replaying a POST or a logout can change server state or end the session you just obtained. Add `POST` only when your reads use it (for example GraphQL). **Reset to defaults** restores the default rows. The rows are stored as one regex, so older projects load unchanged (a regex that is not in row form shows as one **Advanced regex** row). The Flow Contract warns when **Target retry** is not `NO_RETRY` and the methods go beyond GET/HEAD/OPTIONS or no pattern is left.

Expiry order: an extracted `expiresAt` (Unix epoch milliseconds) wins; otherwise `expiresIn` or `expires_in` (seconds from the end of the auth flow); otherwise **State TTL (s)**. A JWT that an injection rule uses can then shorten this, never extend it (see [Session Handler](Session-Handler#re-authentication-before-a-jwt-expires)). Do not extract `jwtClaim:exp` into `expiresAt`: `exp` is in seconds, `expiresAt` in milliseconds.

Right-click a provider for **Duplicate** or **Delete**. If a delete is refused, the reason is shown in **Cannot delete Auth Provider**; an Auth Profile whose provider no longer exists shows `Missing provider`.

### Injection rules

Columns: **Enabled**, **Location**, **Target**, **Value Template**, **Mode**.

| Column | Values |
| --- | --- |
| Location | `HEADER`, `COOKIE`, `QUERY`, `AWS_SIGV4` |
| Target | Header name, single cookie name, or query parameter name |
| Value Template | Any text with placeholders, for example `Bearer {{auth.accessToken}}`. The editable dropdown suggests `{{auth.key}}` for every produced key, and `Bearer {{auth.key}}` for keys named like a token. |
| Mode | `OVERRIDE` replaces an existing value, `APPEND` adds another, `SKIP_IF_PRESENT` keeps the request's own value. |

Right-click the table for presets: **Add Bearer header** (`Authorization: Bearer {{auth.accessToken}}`), **Add session cookie** (`SESSION={{auth.sessionId}}`), **Add CSRF header** (`X-CSRF-Token: {{auth.csrfToken}}`) and **Generate from flow**, which adds the Bearer/Cookie/CSRF suggestions derived from the selected flows without replacing existing rules. Always review the generated names.

For the example: one rule `HEADER / Authorization / Bearer {{auth.accessToken}} / OVERRIDE`.

**Per-user AWS SigV4.** Right-click → **Add AWS SigV4 signing…** adds an `AWS_SIGV4` row; the form starts with `accessKey={{credentials.accessKey}}` and `secretKey={{credentials.secretKey}}` (add a Session token such as `{{auth.sessionToken}}` if the login flow extracts one). Change it later with **Edit AWS SigV4 signing…**; Target and Mode are unused. Each Auth Profile supplies its own `accessKey`/`secretKey` credentials, so Alice signs with Alice's keys. It signs linked Session Handler traffic (a bound profile signs as the bound user) and Access Testing runs, always as the last change to the request. A row whose placeholders do not resolve is skipped: Session Handler reports the session as unavailable, Access Testing warns and sends unsigned.

### Live extract

Use the **Live extract** tab when the server rotates a cookie or token in ordinary responses. Each row is **Enabled**, **Side**, **Type** (`COOKIE`, `HEADER`, `JSON_PATH`, `REGEX`, …), **Selector** and **Save to auth.** (the key). The rules run on every response the Session Handler handles for a linked user of this provider, after the Failure rules, and store a match as `auth.<key>` of that user, so `{{auth.<key>}}` injection sends the new value on the next request. No match or an empty value keeps the old value; a response to a request sent before a re-login is ignored. How a rolled token affects the TTL and a later login: [Tokens that roll during a session](Session-Handler#tokens-that-roll-during-a-session). Access Testing runs do not use Live extract. A CSRF token that changes with every page needs no rule here: use [CSRF tokens](#csrf-tokens). Right-click for **Add rule**, **Add header rule**, **Add JSON path rule**.

Provider injection rules apply to target and live traffic only. They are **not** applied to the steps of the provider's own login, refresh, validate or keep-alive flows; those steps need their own Flowise inject rules.

### CSRF tokens

Drawer section **Live traffic > CSRF tokens**: switch on **Keep CSRF tokens fresh** when the app puts a CSRF token in its pages or forms. **Token fields** is one list of field and header names for the whole app; no flow or extract rule is needed. It works in live traffic and Manual Testing, not in Access Testing. An Injection rule such as **Add CSRF header** for the same header wins over it, so remove that rule if only live traffic and Manual Testing need the token. Setup, choice of token, tests with a wrong token and limits: [CSRF tokens](Session-Handler#csrf-tokens).

### Success and Failure rules

Columns: **Enabled**, **Group**, **Type**, **Selector**, **Operator**, **Value**, **NOT**, **Aa**, and for provider Failure rules **Applies to**. Each row reads one thing from the response and compares it.

| Type | Reads | Selector |
| --- | --- | --- |
| `STATUS_CODE` | The status code | – |
| `HEADER` | A response header's value | Header name, e.g. `WWW-Authenticate` |
| `BODY` | The response body | – |
| `JSON_PATH` | Every value a JSON path selects in the body | JSON path, e.g. `$.data.token`, `$.errors[?(@.code=='EXPIRED')]` |
| `FULL_RESPONSE` | Status line, headers and body | – |
| `BODY_LENGTH` | Body length in characters | – |
| `VARIABLE` | A value the auth flow extracted (login/refresh/validate/keep-alive only) | Variable, e.g. `auth.accessToken` (`auth.` optional) |

| Operator | Value |
| --- | --- |
| `EXISTS` / `NOT_EXISTS` | none (header present, JSON path selects something, variable extracted) |
| `EQUALS` / `NOT_EQUALS`, `CONTAINS` / `NOT_CONTAINS` | text |
| `MATCHES_REGEX` | regex found anywhere, e.g. `^2\d\d$` |
| `IN` | comma list, e.g. `401,403` |
| `NUMERIC_GT` / `GTE` / `LT` / `LTE` | number, e.g. status `< 300` |

**NOT** inverts the row. **Aa** pressed = match case; off = ignore case, for text and regex comparisons.

**Group** combines rows. `alone` (0) means the row counts by itself. Rows with the same number 1-20 must **all** match (AND). The rule set matches when any lone row or any whole group matches (OR). Example of a success group: `AND 1` status `IN 200,201` + `AND 1` `VARIABLE auth.accessToken MATCHES_REGEX ^.+$` + `AND 1` body `NOT_CONTAINS error` (ignore case).

**Applies to** (provider Failure rules): `ANY` checks the login/refresh/validate response and target/live responses, `AUTH_FLOW` only the flow's response (e.g. "Invalid password"), `TARGET` only target/live responses (e.g. `401` on an API call). Keep-alive and Session Handler rules always apply to their own responses.

How they are evaluated after a login/refresh/validate run: a flow execution failure is always a failure; then a matching Failure rule (or group) makes it a failure; then, if there are enabled Success rules, one row or group must match; with no Success rules, a successful flow run counts as success. The run reason names the rule that decided, for example `status in [401,403]`.

Failure rules are also checked against target responses (Access Testing, Race) and live responses of linked Session Handler profiles; the **Target retry** policy decides what happens next.

Rules saved by older versions keep their meaning: they open as the new types (`HEADER_EXISTS` → `HEADER EXISTS`, `BODY_CONTAINS` → `BODY CONTAINS`, case-sensitive) and are stored unchanged until you edit them. A rule that cannot be evaluated (for example an invalid regex) never matches and is reported in the run's warnings.

Use a success marker that only appears when logged in. Many applications return `200` for the login page too, so `STATUS_CODE = 200` alone can mark a failed login as fresh: combine it with a `VARIABLE` or body marker in one group. Use `403` as a failure only if the application really uses it for expired sessions; otherwise a correct authorization denial triggers a needless re-login. New failure rows, the OAuth templates and the "session lost" offer of **Use for live traffic…** therefore default to `401` only.

### Whoami check

Drawer section **Check > Whoami**: an optional raw request (for example `GET /api/me HTTP/1.1` plus headers) and a **Target** (`https://host[:port]`; empty = the full URL on the first line or the `Host` header).

- It is sent as the actor: this provider's injection and the actor's Auth State are applied, `{{auth.*}}` / `{{credentials.*}}` are rendered.
- **Whoami succeeded** cards work like Success rules; with no card any `2xx` passes.
- When set, the Access Testing pre-run actor check sends it instead of the validate flow, logging in again once when it fails (see [Matrix and results](Access-Testing-Matrix-and-Results#run-a-plan)).
- **▶ Check now as** an Auth Profile saves the provider, logs that profile in when needed, sends the request and shows the status, the reason and the start of the body (also in the [Log](Log)).
- Clear the request to remove the check.

### Fix auth.\* extractor names

If Flow Contract warns about extractors named `auth.accessToken`, click **Fix auth.\* extractor names**. It renames safe extractors in the selected auth flows to the unscoped name and updates later Flowise injection references in one step, then reports **Renamed N extractor(s) and M later injection reference(s)**. Ambiguous collisions (both `accessToken` and `auth.accessToken` exist) are skipped.

## Create an Auth Profile per actor

On an Auth Provider card or Auth Profile row, click the switch at its right (or select it and press Space); in the Data Profiles, Templates and Flow targets tables of Access Testing, click the **Enabled** cell or press Space. A double-click on the switch toggles once and does not open the editor. Turning a record on saves at once; turning it off asks first and lists what stops working: profiles that can no longer log in, linked Session profiles that stop injecting, Matrix generation that skips it. The drawers have one **Enabled** checkbox, in the header.

1. Open **Authentication > Auth Profiles**.
2. Right-click the list and choose **Add profile**. The **Add Auth Profile** dialog opens.
   The list is grouped by Auth Provider (**Manual** last, then **Archived**; Anonymous profiles are not listed). Click a group heading to fold it; a folded group shows a summary (`2 valid`, `1 expired`, `1 JWT ended`), and the right-click menu has **Collapse all groups** / **Expand all groups**. The **▦ / ☰** button next to **+** and **⋯** switches between cards (default) and rows; Corestra remembers the layout you used last and the folded groups. Each profile shows an avatar (initials, soft colour by role; the same user keeps its colour in Session Handler), name, role and `TOTP` chips, the identifying credential (username, email, login…), a state pill with relative time (`Valid · 12 min left`, `Expired 5 min ago`; the exact time is in the pill's tooltip; the rest of a profile shows no tooltip, except clipped text) and the switch. With cards, ↑/↓ at a group's edge move to the next group. Right-click → **Open session profile** opens the user's Session profile in the **Session Handler** sub-tab; from a linked Session profile, **Open Auth Profile** comes back.
3. Fill **Name** (for example `Alice`), **Enabled**, **Role** (for example `customer`) and **Provider** (`Retail Web Login`, or **Manual** for a profile with typed-in values and no flows).
4. In the **Credentials** tab, add the stable login inputs as key/value rows: `username = alice`, `password = alice-password-example`, `deviceId = alice-device`. Type the key without prefix; flows read it as `credentials.username`.
5. Leave **Auth Variables**, **Headers** and **Cookies** empty for a provider-driven profile; Corestra fills Auth Variables after login. For a **Manual** profile, type the values here.
6. Click OK. Repeat for Bob with his own credentials.

```text
Name: Alice          Name: Bob
Role: customer       Role: customer
Provider: Retail Web Login
Credentials:         Credentials:
  username = alice     username = bob
  password = (fake)    password = (fake)
```

The tabs:

| Tab | Contents | Placeholder (Ctrl+C on a row) |
| --- | --- | --- |
| Credentials | Stable login inputs | `{{credentials.key}}` |
| TOTP | TOTP secrets (see below) | Ctrl+C current code, Ctrl+Shift+C `{{totp:credentials.key}}` |
| Auth Variables | Extracted or typed state: `accessToken`, `refreshToken`, `csrfToken`, `sessionId` | `{{auth.key}}` |
| Headers | Fixed headers, for example an API key | `{{auth.header.Name}}` |
| Cookies | Fixed cookies | `{{auth.cookie.Name}}` |

Headers and Cookies of the profile are always injected (overwrite) into the actor's target and live requests, after the provider's injection rules. This is how a Manual API-key profile works.

The table shows **Name**, **Role**, **Provider**, **Auth State** and **Enabled**. Auth State reads `Not acquired`, `Valid until <time>`, `Expired <time>`, `Expiry unknown` or `Manual`; Provider shows `Missing provider` when the provider was deleted.

Right-click actions on a profile:

- **Duplicate**: a copy named `Alice (copy)` with all values.
- **Duplicate as blank template**: same keys, values cleared, saved disabled. Use it to create Bob from Alice without copying her secrets.
- **Clear auth state**: removes cached Auth Variables, Headers, Cookies and expiry; Credentials are kept. The next use authenticates again.
- **Delete**.

Editing a profile keeps its credentials, cached state and expiry. Role is only a label used by matrix generation; it does not change anything server-side.

While an Access Testing plan is running, Authentication editing is locked and a banner says so.

### Anonymous profile of each provider

Every Auth Provider owns an Auth Profile **Anonymous - <provider name>** (role `anonymous`) and a Session Handler profile of the same name, **enabled** and scoped by `X-Corestra-User: Anonymous - <provider name>`. Creating, duplicating or renaming the provider creates or renames them; older projects get them when opened; deleting the provider deletes them.

It does the opposite of a normal profile: it never logs in and keeps no session, and instead of adding auth it **removes** it: every header, cookie and query parameter the provider's injection rules write (AWS SigV4 adds `Authorization`, `X-Amz-Date`, `X-Amz-Security-Token`, `X-Amz-Content-Sha256`), plus the default identity names Access Testing strips (`Authorization`, `X-API-Key`, `X-Auth-Token`…, `access_token`/`api_key` query parameters, session/sid/token/auth/jwt/remember-like cookies and [platform login cookies](Session-Handler#strip-captured-identity); CSRF/XSRF cookies stay). It keeps working while the provider is disabled.

- Use it wherever an actor is picked: matrix rows (the Anonymous strategy recognises it), Manual Testing lanes, Watch accounts, Ctrl+Alt+S. To strip auth from another profile's traffic, **⇄ bind** that profile to the Anonymous one.
- It is **not listed** in Auth Profiles, Session Handler or Sessions and has no switch: it is always on and only affects requests that name it or a profile bound to it. Menus group them under one **Anonymous** entry.
- It is **read-only**: edit, delete, duplicate and credentials are not offered; **Clear all** skips it.

### Linked Session Handler profile is created for you

Creating a new Auth Profile (from the form, the Flowise credential editor, **Duplicate** or **Duplicate as blank template**) also creates a **disabled** Session Handler profile with the same name (`Alice (2)` if the name is taken), linked to the new actor, with a Custom scope of one condition: `HEADER X-Corestra-User` matching `^Alice$`. Enable it in **Authentication > Session Handler** and send requests with `X-Corestra-User: Alice` to use Alice's session in Proxy or Repeater. Nothing is created on edits, on project import, or when a Session Profile already links that Auth Profile. Renaming the Auth Profile later renames that Session profile and rewrites its `X-Corestra-User` condition, unless you already changed the name or the condition yourself. An Auth Profile backs at most one Session profile: the Session profile's Auth Profile list hides ones already in use, a second link is refused (the message names the profile that has it), and **Duplicate** of a linked Session profile gives a copy with no Auth Profile. Details are in [Choosing a session](Choosing-a-Session).

## Archive a provider or profile you no longer use

Right-click an Auth Provider or Auth Profile > **Archive** to set it aside without deleting it. Credentials, tokens, flows and every switch are kept.

- Archiving an **Auth Provider** also hides its Auth Profiles (its Anonymous one included) and their linked Session profiles.
- Archiving an **Auth Profile** also hides its linked Session profile.
- Session Handler has no archive action; a line under its list says how many sessions are hidden.

**Archived (n)**, folded at the end of the Auth Providers and Auth Profiles tabs, lists them: right-click > **Restore** brings an item back with its switches as they were. A profile marked `with provider X` is hidden only because of its provider: restore the provider. A profile archived on its own stays archived when its provider is restored. **Clear all** never deletes archived items.

While archived:

- No login, refresh, keep-alive or schedule runs, not even by hand.
- Live traffic skips that session (the next matching profile, or General, is used). A request that names it with `X-Corestra-User` or a mapped PwnFox colour is not sent: it gets a 503 "is archived".
- Actor pickers leave it out. Places that already use it (matrix rows, lanes, Watch, Shadow, PwnFox colours) keep it, marked `(archived)`; matrix rows are skipped when run, other places say why.

An older Corestra version does not know the flag: archived items show and work again there.

## Store a TOTP secret

1. Edit the Auth Profile and open the **TOTP** tab.
2. Right-click and choose **Add TOTP secret**.
3. Fill **Key** (for example `otp`) and **Secret (Base32 or otpauth:// URI)**: a Base32 secret such as `JBSWY3DPEHPK3PXP` (case, spaces, `-` and `=` are ignored) or the full `otpauth://totp/...?secret=...&digits=8&period=30&algorithm=SHA256` URI from the QR code.
4. **Current code** shows the live code and seconds left, only while the tab is open.
5. Click OK. The secret is stored in the profile's credentials as a normalised `otpauth://` URI, so flows read it as `credentials.otp`.

Use it in the login flow inject rule as a TEMPLATE value `{{totp:credentials.otp}}`, or as a VARIABLE `credentials.otp` with the `totp` transform. Codes are computed when the request is sent. Right-click **Copy code** (Ctrl+C) copies the current code; **Copy placeholder** (Ctrl+Shift+C) copies `{{totp:credentials.otp}}`. Defaults are 6 digits, 30 s, SHA1; 6 to 8 digits and SHA1/SHA256/SHA512 are supported; `otpauth://hotp` is not. Full syntax: [Values and transforms](Flowise-Values-and-Transforms).
**Code reuse** (TOTP tab) sets how this profile's secrets handle a code that was already sent in the current window: *Project default* (follows **TOTP: wait for a fresh code…** in Project > Extension), *Wait for a fresh code* (always wait, even if the project switch is off) or *Allow reuse* (never wait, for servers that accept the same code twice). It applies everywhere: Manual Testing, Flowise, Session Handler and Access Testing.

### Import a secret from a QR code

Right-click the TOTP table → **Import QR image…** (PNG/JPEG/GIF/BMP), or select the table and press **Ctrl+V** with a screenshot on the clipboard. The decoded `otpauth://` URI fills the selected row only when that row has no secret yet; otherwise it goes into a new row named after the issuer (with a unique key), so an import never replaces a secret you already have. Text that is neither an `otpauth://totp` URI nor a Base32 secret (a payment QR, a link) is shown in a selectable box for copying and never stored.

Below the table the selected row is inspected: issuer, account, digits, period and algorithm ("Base32 secret" for a bare secret, the error for an invalid one). The secret itself is never shown. In a flow, an MFA enrollment response that returns the QR as an image or Base64 field can be read with the `qrDecode` transform.

### Copy a credential or TOTP code from anywhere

During manual testing (for example logging in to the web UI in a browser) you do not need to open the profile. Press **Ctrl+Alt+O** in any Burp window (Repeater, Proxy, a dialog, the Corestra tab), or right-click a request and choose **Corestra > Copy credential**.

1. A picker opens at the pointer listing the users (Auth Profiles) in bold with their role and value count. Press **Enter** or **→** to open a user; its non-blank credentials are listed. **←** (or Backspace with an empty filter, or a click on the `‹` path) goes back. Plain values (username, password, …) are shown raw. TOTP secrets show the current code and the seconds left, refreshed every second.
2. Typing at the user list searches every user's values: every word must match the user, key or value, so `alice pass` finds Alice's password directly. Use ↑↓ or PgUp/PgDn, then press **Enter** or click.
3. A plain value is copied as is. A TOTP code is computed at that moment; with 3 seconds or less left it is still copied, with a warning. A small toast names what was copied.

For 5 minutes after a copy, Ctrl+Alt+O opens straight into the same user, so a browser login is: Ctrl+Alt+O → pick the user → username, paste; Ctrl+Alt+O → password, paste; Ctrl+Alt+O → OTP, paste. With a single Auth Profile the picker opens inside it.

The right-click menu has one submenu per user; it shows the values as of opening the menu (a TOTP click still recomputes) and ends with **Live picker…**. A TOTP secret itself is never copied. Change or clear the key in **Project > Extension** (field **Copy credential / TOTP**). To send the code without copying it, write `{{totp:credentials.otp}}` in a Repeater request that goes through a session: see [Request templates in Repeater](Choosing-a-Session#request-templates-in-repeater).

## Take a session from a browser request

Use this when there is no login flow, or you do not want to write one: SSO, CAPTCHA, passkey, OTP. You log in with the browser and Corestra takes over that session.

1. The Auth Provider needs **Injection** rules that say where the session goes, for example cookie `sid` = `{{auth.sid}}`, or header `Authorization` = `Bearer {{auth.token}}`. On a new provider without a login flow, set **Flows > Fallback** to **Manual only** and leave **Failure & retry** at **No retry**; otherwise it cannot be saved.
2. Log in with the browser through Burp. Right-click **one** request sent after the login (Proxy history, Repeater, Logger…) → **Corestra > Take session for** → the user.
3. The dialog lists each value (**Value**, **New**, **Current**, **Read from**), the expiry and any warnings. **OK** stores all of them.

The next send uses the new session in Session Handler, Flowise, Access Testing, Shadow replay, WebSocket as actors and Manual Testing. A Manual Testing actor that is already pinned to its session needs **▾ > Reset runtime…** first. If the user's Session profile is off, the dialog says that live traffic does not use the session yet.

What is read:

- The enabled Header, Cookie and Query injection rules, read backwards, plus the headers and cookies the profile stores itself. So a **Manual** profile works too: add the header or cookie names first in **Session Handler > State**.
- **Nothing is stored** when a value is missing, one place has two different values, or a value is still a `{{placeholder}}`. The message names each one. A missing value that **Live extract** brings with the next response is only a warning; when nothing can log the user in, that holds for CSRF tokens only (a name with `csrf` or `xsrf`).
- A rule that cannot be read backwards (a transform, an AWS SigV4 secret, a templated name) is named with the reason. If the profile has no value for it yet, enter it in **Session Handler > State** and take the session again. If it has one, the old value stays, with a warning.
- Values the request does not carry, such as a refresh token, are kept and listed.

| Warning | Meaning |
| --- | --- |
| `equals the current value of 'Bob'` | The browser may be logged in as Bob, not as the user you picked. |
| `These values are stored already` | The Session Handler may have put the old session into this request. Pick a request sent after the new login. |
| `This request asks for 'Bob'` | The request has Bob's `X-Corestra-User` or PwnFox colour. |
| A different `credentials.…` value | The request may belong to another user. |
| An expired JWT | The token in the request has already ended. |

**The browser and Corestra share one session.** Logging out in the browser ends it for both. If the provider has a login or refresh flow, a later login or refresh by Corestra may end the browser's session. Nothing is synchronized: after a new login in the browser, take the session again.

### How long a taken session is used

When the provider has no login, refresh or keep-alive flow, **State TTL (s)** does not apply. The session is used until a JWT in it passes its `exp`, or until you replace it.

- **The target refuses it**: add a **Failure** rule, for example status `401`. The Log then tells you once per session. The session is kept, because a `401` may be a correct denial.
- **A JWT in it has ended**: requests stop with a message to take the session again. If that also blocks the browser's own login, pause **Live session handling** in the **Sessions** view meanwhile.
- **You took or pasted a JWT that had already ended**: it is still sent, so you can test whether the server checks `exp`. The state pill reads **JWT ended**.
- **Another stored expiry has passed**, for example the TTL of an earlier validation: the session is still sent and the Log warns once. **Session Handler > State > Expiry > Never** removes that expiry.

Other cases:

| Case | What happens |
| --- | --- |
| [Auto Trigger](Auto-Trigger) with a chosen Auth Profile | Does not use a session past its stored expiry, whatever set it. |
| Access Testing with a **Manual** profile | Still sends the session after its JWT has ended. |
| Provider with a keep-alive flow but no login flow | Requests stop in the same way when keep-alive finds the session expired. |
| Provider with a login or refresh flow, but a policy that runs none (**Manual only**) | After the expiry, live traffic and Access Testing still send the old session. A Manual Testing actor needs a login, or the session taken again. |

## Keep the session alive (Keep-alive flow)

TTL only marks state stale; it never sends anything. To keep an idle session alive, give the provider a keep-alive flow and let a Session Handler scheduler run it.

1. In Flowise create `Session - Keep alive` from a request you verified keeps the session alive without changing application state.
2. Remove hard-coded auth values and add `OVERWRITE` inject rules reading the actor's state, for example cookie `SESSION` from `auth.sessionId`, header `Authorization` from template `Bearer {{auth.accessToken}}`. Provider injection rules do not apply to this flow.
3. Only add extractors if the server rotates a value; extract it into the same key. Do not extract empty values or login-page cookies.
4. Edit the provider: set **Keep-alive flow**, and set **State TTL (s)** longer than the scheduler interval (for example interval 60, TTL 180).
5. Open the **Keep-alive** tab. Fill both tables:
   - **Keep-alive Success**: at least one enabled rule is required (Flow Contract error **Keep-alive success rule is required**). Any match, on a 2xx/3xx response from a successful run, confirms the session. Prefer `BODY_CONTAINS` with text only shown to logged-in users.
   - **Session Expired**: checked first. Any match allows re-authentication with the normal fallback policy. Without rules, keep-alive failures never trigger a login (Flow Contract warns **Keep-alive will not re-authenticate on failure**).
6. In **Session Handler**, link a Session Profile to each actor, enable **Scheduled re-auth** on its **Scheduler** tab and test it with **▾** (next to **Run Auth Now**) → **Keep-alive**: it runs only the keep-alive flow, ignores the scheduler backoff and never logs in. See [Session Handler](Session-Handler).

| Situation | What happens |
| --- | --- |
| No auth state yet | The normal Login/Refresh/Validate policy runs. |
| Due, state exists | Keep-alive runs with that actor's state, even if local TTL has expired. |
| Keep-alive success | Values kept, new extracted values merged, timestamp and expiry renewed. No login. |
| Session Expired matched | The normal fallback policy runs. |
| Timeout, network error, inconclusive response | State kept; retried with backoff 30, 60, 120, 240 s, max 5 min. No login. |

When traffic finds the local TTL expired, the auth runtime also tries keep-alive first.

## Limits and gotchas

- Provider injection supports only `HEADER`, `COOKIE` and `QUERY`. Older documents with `BODY_JSON`, `BODY_FORM` or `PATH` produce a warning and change nothing. Put body/path auth values directly in an Access Template as `{{auth.key}}`, or use a Flow Target with Flowise inject rules.
- Outcome rules read the final response of the flow (and its extracted variables); they cannot target an earlier step. Use a `VARIABLE` rule on a value an earlier step extracted.
- `COOKIE` targets are single cookie names. One rule per cookie; never a rule with target `Cookie` holding the whole header.
- Flow Contract "Produced Auth State" is a declaration from extractors, not proof that the last run extracted them. Login must extract the exact key refresh consumes (`refresh_token` is not `refreshToken`).
- A login, refresh or keep-alive flow may hand part of the work to a child flow through a `TRIGGER_FLOW` action: values extracted inside the child flow reach Auth State too (anything new or changed compared with the flow's inputs). Inputs themselves (`credentials.*`, environment values, current `auth.*` values) are not stored. Shared rules and default variables from the flow's [Flow settings](Flowise-Flows-and-Steps#flow-settings-shared-rules-and-default-variables) also apply to these flows.
- Failed login, setup and scheduled re-authentication runs are listed in the [Log](Log) tab.
- Auth flows run in required mode: a missing variable, failed transform or unmatched regex stops the flow instead of sending a half-rendered login. `CONTINUE_FLOW` does not override this, and a `200` success rule cannot turn an execution failure into success.
- The keep-alive scheduler runs at most 4 actors in parallel, one maintenance per actor at a time; backoff is runtime-only and reset by reloading the extension.
- Keep-alive keeps the session, not the application's form context. See [Session Handler](Session-Handler) for stale page/processor IDs.
- TOTP: never put `totp` in an extract rule (the editor refuses it). Codes use the system clock; if the server's clock is off, set **Project > Extension > TOTP clock offset**. TOTP secrets are not visible in `auth.*`.
- A project export contains credentials and `otpauth://` secrets as they are; see [Project Settings and Hotkeys](Project-Settings-and-Hotkeys).

## See also

- [Auth recipes](Auth-Recipes)
- [Session Handler](Session-Handler)
- [Choosing a session](Choosing-a-Session)
- [Flowise values and transforms](Flowise-Values-and-Transforms)
- [Access Testing overview](Access-Testing-Overview)
- [Troubleshooting](Troubleshooting)
