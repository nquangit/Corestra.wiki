**English** · [Tiếng Việt](VI-Flowise-Values-and-Transforms)

# Flowise: Values and Transforms

This page covers how a value is shaped between "read" and "sent": transform chains, inject templates, binary bodies, values you type while the flow runs (OTP, SMS codes), and TOTP codes generated at send time.

## Before you start

Read [Extract and Inject](Flowise-Extract-and-Inject) first; transforms and templates are fields of extract and inject rules.

## Where transforms run

- **Extract rule**: read the value, run each transform, store the result in the variable.
- **Inject rule**: take the value from VARIABLE, STATIC, TEMPLATE or INTERACTIVE, run each transform, write the result into the request. For TEMPLATE the chain runs on the whole rendered text, not on each placeholder.

Enter one operation per line in **Transforms:**; they run top to bottom. Leading indentation is ignored. If any step fails, the whole rule is skipped (or the request is stopped on required paths) and no partial value is stored or sent.

## Transform reference

Operation names are case-insensitive. Arguments are literal text, without quotes.

| Syntax | Meaning | Example input → output |
| --- | --- | --- |
| `trim` | Remove whitespace at both ends | `  abc  ` → `abc` |
| `lowercase` or `lower` | Lower case | `AbC` → `abc` |
| `uppercase` or `upper` | Upper case | `AbC` → `ABC` |
| `urlEncode` | Form-style UTF-8 URL encoding | `a b+c` → `a+b%2Bc` |
| `urlDecode` | Form-style decoding, `+` becomes space | `a+b%2Bc` → `a b+c` |
| `base64Encode` | Standard Base64; raw bytes as-is, text as UTF-8 | `abc` → `YWJj` |
| `base64Decode` | Standard Base64 to UTF-8 text | `YWJj` → `abc` |
| `hexEncode` | Hex; raw bytes as-is, text as UTF-8 | bytes `00 ff` → `00ff` |
| `decodeText[:CHARSET]` | Raw bytes to text, default UTF-8, strict | bytes `61 62 63` → `abc` |
| `substring:START` | From START (0-based) to the end | `substring:2` on `abcdef` → `cdef` |
| `substring:START:END` | END excluded; `substring:2:` also allowed | `substring:1:4` on `abcdef` → `bcd` |
| `prefix:TEXT` | Add TEXT in front | `prefix:id-` on `123` → `id-123` |
| `suffix:TEXT` | Add TEXT at the end | `suffix:-ok` on `123` → `123-ok` |
| `stripPrefix:TEXT` | Remove TEXT from the start if present | `stripPrefix:id-` on `id-123` → `123` |
| `stripSuffix:TEXT` | Remove TEXT from the end if present | `stripSuffix:-ok` on `123-ok` → `123` |
| `replaceRegex:PATTERN=>REPLACEMENT` | Java regex, replace all; `$1` refers to groups | `replaceRegex:user-(\d+)=>id:$1` on `user-123` → `id:123` |
| `urlOrigin` / `urlHost` / `urlPort` / `urlPath` | Parts of an absolute http(s) URL; the origin drops default ports, the path keeps `?query`, the fragment is dropped | `urlOrigin` on `https://a.test:443/x?y=1` → `https://a.test`; `urlPath` → `/x?y=1` |
| `totp[:DIGITS[:PERIOD[:ALGORITHM]]]` | Secret (Base32 or `otpauth://` URI) to the current TOTP code. Inject rules only | `totp`, `totp:8`, `totp::60`, `totp:6:30:SHA256` |
| `md5`, `sha1`, `sha256`, `sha512`, `crc32` | Checksum of raw bytes or UTF-8 text, lowercase hex | `crc32` on `abc` → `352441c2` |
| `hmac:ALG:KEY`, `hmacBase64:ALG:KEY` | HMAC (ALG `md5`, `sha1`, `sha256`, `sha384`, `sha512`) of raw bytes or UTF-8 text, hex / Base64. KEY is the rest of the line (may contain `:`); in inject rules it may be a placeholder | `hmac:sha256:{{credentials.api_secret}}` |
| `pkceS256` | PKCE code_verifier → code_challenge (Base64URL SHA-256, no padding) | `dBjftJeZ…jXk` → `E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM` |
| `base64UrlEncode`, `base64UrlDecode` | Base64URL (encode without padding; decode accepts both) | `?>` → `Pz4` |
| `jwtHeader`, `jwtPayload` | Decode a JWT part to JSON; the signature is **not** checked | `eyJhbGciOi…` → `{"sub":"alice",…}` |
| `jwtClaim:PATH` | One payload claim; objects/arrays come back as JSON | `jwtClaim:sub`, `jwtClaim:realm_access.roles[0]` |
| `htmlDecode`, `htmlEncode` | HTML entities: named, decimal and hex; unknown entities stay unchanged | `&lt;b&gt;` → `<b>` |
| `jsonEscape`, `jsonUnescape` | Body of a JSON string (without the quotes); `\uXXXX` and surrogate pairs | `a\"b` ↔ `a"b` |
| `unicodeUnescape` | `\uXXXX` and `\xHH` in any text (UTF-8 byte runs are joined) | `café` → `café` |
| `gunzip`, `inflate[:raw]` | Decompress raw bytes (zlib, or raw deflate with `:raw`); bytes in and out, 16 MiB output limit | `base64Decode` → `gunzip` → `decodeText` |
| `qrDecode`, `qrDecode:all` | Read a QR code from image bytes, a `data:image/...;base64,` URI or Base64 image data; returns the text exactly as encoded (otpauth, a payment QR, a link…). `:all` returns every QR, one per line. Images up to 10 MB / 4096×2048 px | `BODY_RAW` → `qrDecode` |
| `group:NAME` | Run the project transform group `NAME` (see [Transform groups](#transform-groups)) | `group:jwt-payload` |

Argument rules:

- Trailing spaces in an argument are kept. `prefix:Bearer ` (with one space) differs from `prefix:Bearer`. Quotes are literal: `prefix:"Bearer "` adds the quotes too.
- No escape decoding in `prefix`/`suffix`: `\s` is two characters.
- In `replaceRegex` the first `=>` separates pattern and replacement. Type `\d`, not `\\d`.
- `stripPrefix`/`stripSuffix` are case-sensitive and leave the value unchanged when they do not match.
- `substring` on text counts Java (UTF-16) characters; on raw bytes it counts bytes. Negative indexes, START > END or END beyond the length are errors.
- `urlEncode` is form encoding, not whole-URL encoding. Query and form injection already encode the value; add `urlEncode` only when the server needs a second layer.
- `base64Decode` is standard Base64, not JWT Base64URL.

## Test a chain

1. In an Extract or Inject rule, click **Syntax & test…** (dialog **Value transforms**).
2. Choose **Sample type:** **Text**, or **Raw bytes (hex)** and type bytes such as `89 50 4e 47 00 ff`.
3. Enter **Sample input** and click **Test current transforms**.
4. Read **Transformed output**: `Success — length: N` and the value, or the exact error.

The tester uses only your sample; nothing is sent. For a TEMPLATE inject rule the sample is the rendered value, for example `Bearer abc123`.

**Add Bearer prefix** next to the Transforms box inserts `prefix:Bearer ` with the required trailing space. Add it only once.

## Inject templates

With **Value source:** `TEMPLATE`, **Value template:** mixes text and placeholders:

```text
Bearer {{auth.accessToken}}
{{credentials.username}}:{{data.accountId}}
{{token}}
```

- Each `{{key}}` is replaced once from the current variables. Spaces around the key are ignored (`{{ auth.accessToken }}`); spaces inside the key are invalid. Keys are case-sensitive.
- There are no functions or expressions except `{{totp:key}}` and the generated `{{runtime.*}}` values (see [Dynamic values](#dynamic-values)).
- Rendering is not recursive: if a value contains `{{other}}`, it is sent as is. Use `STATIC` to send literal braces.
- Empty, unclosed, stray-closing or nested placeholders are rejected when saving or importing.
- If any placeholder is missing at run time, the whole rule is skipped and the target keeps its captured value (a diagnostic names the key). Required paths (Auth Provider flows, Auto Trigger) stop the request instead.

Bearer header, two equivalent ways:

| Way | Settings |
| --- | --- |
| Template | Target `REQUEST_HEADER`, Selector `Authorization`, source `TEMPLATE`, template `Bearer {{auth.refreshToken}}` |
| Variable + transform | Same target, source `VARIABLE`, key `auth.refreshToken`, Transforms `prefix:Bearer ` |

Keep tokens without the prefix in state. If a token may already carry it, normalise first:

```text
trim
stripPrefix:Bearer 
prefix:Bearer 
```

(The last two lines end with one space.)

## Send a binary response to the next request

Example: step 1 `GET /api/captcha.png` on `app.example.com` returns a PNG; step 2 `POST /api/solve` expects `{"image":"data:image/png;base64,..."}`.

1. Capture both requests into one flow, image request first, and enable both.
2. Step 1 > **Add extract rule**: Source side `RESPONSE`, Type `BODY_RAW`, Selector empty, Target variable `imageUrl`, Transforms:

   ```text
   base64Encode
   prefix:data:image/png;base64,
   ```

3. Click **Test extraction**: the result must start with `data:image/png;base64,`. The test reads the stored raw response bytes.
4. Step 2 > **Add inject rule**: Target `REQUEST_JSON_PATH`, Selector `image`, source `VARIABLE`, key `imageUrl`, Write `OVERWRITE`.
5. **► Run Flow** (not **Run Step**, which would not run step 1).

Variations:

- Base64 only: keep just `base64Encode` and name the variable `imageBase64`; add the prefix later with TEMPLATE `data:image/png;base64,{{imageBase64}}`. Add the prefix in one place only.
- JPEG: `prefix:data:image/jpeg;base64,`. Corestra does not detect the MIME type.
- Other chains: `substring:8` then `base64Encode` (drop 8 bytes), `hexEncode`, or `decodeText:UTF-8` then `trim`.
- Form body: target `REQUEST_FORM_FIELD`; the injector encodes `+`, `/`, `=` itself, so do not add `urlEncode`.
- Text body: put `IMAGE_PLACEHOLDER` in the body and use `REQUEST_REGEX_REPLACEMENT` with that selector.

Rules for raw bytes:

- Bytes stay binary until `base64Encode`, `hexEncode` or `decodeText`. Text operations (`trim`, `prefix`, `replaceRegex`) must come after that conversion. The editor checks the order when saving.
- Variables are text; a `BODY_RAW` chain without a conversion is rejected.
- The extractor takes the body bytes Burp provides. It does not decompress `Content-Encoding` or remove chunk framing; send the image request with `Accept-Encoding: identity` if needed.
- If a message has no raw bytes (for example one rebuilt from text), extraction fails with "Raw body bytes are unavailable" rather than re-encoding text.
- Base64 output is about 4/3 of the binary size; large files make large variables and requests. Multipart file upload is not supported.
- Older `BODY_BASE64` rules load as `BODY_RAW` plus a leading `base64Encode`.

## Ask for a value while the flow runs (INTERACTIVE)

Use this for an SMS code, an e-mailed OTP or any value only you can see.

Example: login on `app.example.com` is `POST /login` (sends the SMS and returns `txId`), then `POST /verify` with `txId` and `otp`.

1. Step 1: extract `txId`. Step 2: inject `txId` with source `VARIABLE`.
2. Step 2 > **Add inject rule**:

   | Field | Value |
   | --- | --- |
   | **Name:** | `SMS OTP` |
   | **Target:** / **Selector:** | `REQUEST_FORM_FIELD` / `otp` |
   | **Value source:** | `INTERACTIVE` |
   | **Input prompt:** | `Enter the SMS code for this login` |
   | **Mask input** | ticked (default) |
   | **Timeout (s):** | `120` (default 300, range 1-3600) |
   | **Write:** | `OVERWRITE` |
   | **Transforms:** | `trim` |

3. **► Run Flow**. Before step 2 is sent, the dialog **Corestra — Interactive input** opens. Type the code and click **Continue**.

Behaviour:

- Blank input is not accepted. **Cancel**, closing the dialog, Esc, timeout or unloading the extension stops the request and the flow; the captured value is never sent instead. A transform or injection error on this rule also stops the flow.
- A cancel is not retried by condition/action rules and does not trigger Auth Provider refresh-to-login fallback.
- Only one prompt is shown at a time; other flows wait (the wait counts toward their timeout).
- Each execution of the rule asks again; two rules never share an answer. The answer is not saved to profiles or variables.
- **Mask input** only hides typing in the dialog. The value is part of the request and may appear in the Flow Log, evidence and Burp history.
- It works anywhere a flow runs (Auth Provider login, Session Handler, Access Testing, Auto Trigger), but needs the Burp UI. A scheduled keep-alive flow with an interactive rule would wait for you, so keep OTP in the login flow only.

## Signatures and PKCE

Transform arguments in **inject rules** are rendered before they run, so an HMAC key can come from a variable. A missing variable skips the rule like a missing template value, and HMAC errors never print the key.

API signature example: rule 1 injects header `X-Timestamp` = `{{runtime.epoch}}`; rule 2 injects header `X-Signature` from the TEMPLATE `{{runtime.epoch}}GET/api/orders` with transform `hmac:sha256:{{credentials.api_secret}}`. All rules of one send get the same `{{runtime.epoch}}`, so the header and the signature match.

PKCE: Corestra generates a fresh code_verifier for every **flow run**. In the authorize step inject `code_challenge` = `{{pkce.challenge}}` (and `code_challenge_method=S256`); in the token step inject `code_verifier` = `{{pkce.verifier}}`. Every step of the same run gets the same 43-character verifier (256 bits); each new login, retry or triggered flow gets a new one. Nothing is stored. Works in Flowise flows, Auth Provider and Session Handler auth flows, Auto Trigger and Manual Testing (run the authorize and token steps in one **Run**); not in Repeater requests. Both keys are listed in the inject rule variable picker. Need a fixed verifier instead? Store it as a credential and use the `pkceS256` transform on it.

## Transform groups

A chain you repeat in many rules (for example `stripPrefix:Bearer ` → `base64Decode` → `replaceRegex:...`) can be saved once per Burp project.

1. In a rule's **Transforms:** box, write the lines as usual.
2. Click **Groups ▾ > Save these lines as group…** and give it a name (letters, digits, `.`, `_`, `-`).
3. The lines become a group, and the rule now holds the single line `group:NAME`.
4. In other rules use **Groups ▾ > Insert group**, or type `group:NAME`. It also works in Session Handler transform cells and in Manual Testing (`{{key|group:NAME}}`).

Editing a group changes every rule that uses it. Manage groups from **Groups ▾ > Manage groups…** or **Project > Transform groups…**: right-click for New group, Edit (with the tester), Duplicate, Copy reference and Delete.

- Groups can use other groups, up to 5 levels; cycles are refused.
- A missing group fails the rule with an error naming the group.
- `totp` inside a group is still refused in extract rules.
- Groups are saved in the Burp project and in **Export Project**, not in **Export Flow(s)**.
- Rules refer to a group by name: renaming or deleting it breaks those references (Corestra warns first).

## Dynamic values

`{{runtime.*}}` placeholders are generated when the request is sent. They work in Flowise inject templates, Manual Testing requests, Access Testing templates, and Repeater requests sent through a session ([Choosing a Session](Choosing-a-Session#request-templates-in-repeater)).

| Placeholder | Value |
| --- | --- |
| `{{runtime.uuid}}` | Random UUID v4 |
| `{{runtime.timestamp}}` / `{{runtime.epoch}}` | Epoch milliseconds / seconds |
| `{{runtime.isoTime}}` | UTC time, ISO-8601 |
| `{{runtime.nonce}}` | 16 random bytes, Base64URL |
| `{{runtime.randomAlnum}}`, `{{runtime.randomAlnum.N}}` | N random letters/digits (default 16) |
| `{{runtime.randomHex.N}}`, `{{runtime.randomDigits.N}}` | N hex characters / digits (N up to 256) |
| `{{runtime.randomInt.MIN.MAX}}` | Integer from MIN to MAX |

The same placeholder repeated in one request gets one value, so a UUID in a header and in the body match. Add a label for different values: `{{runtime.uuid.a}}`, `{{runtime.uuid.b}}`. Unique sign-up e-mail: `user+{{runtime.randomAlnum.6}}@example.test`. In a request editor, **Ctrl+Alt+V** lists these values.

## Profile variables: read any profile

`{{profile.<name>.<key>}}` reads the stored value of the profile with that name, whatever session the request uses (or none). One request can mix values of several users.

| Write | Reads |
| --- | --- |
| `{{profile.alice.auth.token}}`, `{{profile.alice.auth.header.X-Csrf}}`, `{{profile.alice.auth.cookie.sid}}` | state of Auth Profile "Alice" |
| `{{profile.alice.credentials.password}}`, `{{totp:profile.alice.credentials.otp}}` | credentials of Auth Profile "Alice" |
| `{{profile.alice-card.data.cardId}}` | Data Profile "Alice card" |
| `{{profile.api.session.token}}` | standalone Session profile "api" |

- **Name**: lower case, no accents, every character other than letters and digits becomes `-` (`Alice (VIP)` → `alice-vip`). After renaming a profile, update the placeholders. Two profiles of the same kind with the same name are an error; Corestra does not pick one.
- **Read-only**: it never logs in and never writes back. The value of an expired session is still used, with a WARN line in the **Log**.
- **A missing value stops the send**: Flowise and Manual Testing stop the step; Repeater, Intruder and Proxy get a Corestra `503` with the reason.
- Pipe transforms work as usual: `{{profile.alice.auth.token|urlEncode}}`.
- **Ctrl+Alt+V** in Repeater > **Any profile** lists them; the variable picker of inject rules has the group *Profile (any session)*.

Where they are filled (**Project > Variables**, saved per project):

| Where | Default |
| --- | --- |
| Flowise (inject rules, target rules), Manual Testing, inject rules of an Auto Trigger | Always on |
| Repeater, Intruder | On; no matching session needed |
| Proxy | **Off**. When on, only for hosts in Burp's target scope or in the host list you enter |
| Access Testing, Auth Provider login flows | Not supported; the step stops with an error |

**Proxy: one master switch.** **Render variables in Proxy traffic** decides about every `{{variable}}` in Proxy requests, not only `{{profile.…}}`: off (the default) sends all of them as written. When it is on, pick below it:

- **Render**: which kinds: **Profile**, **Credentials**, **Auth**, **Session**, **Runtime** (all by default). `{{totp:credentials.otp}}` counts as Credentials. `{{profile.alice.credentials.password}}` needs both Profile and Credentials.
- **Only for**: Burp's target scope, or a list of hosts.

Injection rules are not affected: the session of a matching profile is applied to Proxy requests either way. Except for `{{profile.…}}`, a variable still needs a session that handles the request.

Proxy is for apps, scripts and tools that send through Burp. Any page or app using the proxy can write a placeholder to ask for a value, so keep the host list narrow. Placeholders encoded as `%7B%7B…%7D%7D` in a URL or form are recognised too, and the value is percent-encoded. Proxy history shows the request as received, with the placeholder; **Logger** shows what was sent.

The **Sessions** view on the rail has the quick switch **Variables in Proxy** and tells you when Proxy just saw a placeholder it did not fill, and why. Turning off **Live session handling** also stops filling in Repeater, Intruder and Proxy. A project import (Replace) always lands with the Proxy part off.

## Pipe transforms in placeholders

Append transforms to any placeholder with `|`. They run in order after the value is looked up.

| Write | Sent |
| --- | --- |
| `{{runtime.randomHex.16\|uppercase}}` | `9F3A0C1BD27E4A55` |
| `{{credentials.password\|urlEncode}}` | `P%40ss%21` |
| `{{session.token\|prefix:Bearer }}` | `Bearer eyJ…` |
| `{{runtime.uuid\|sha256\|substring:0:12}}` | first 12 characters of the SHA-256 |
| `{{credentials.user\|group:SignedUser}}` | runs a project transform group |

- Works wherever placeholders work: Repeater requests sent through a session, Manual Testing, Flowise inject templates and Access Testing templates. Every transform in the [reference](#transform-reference) works, including `group:NAME`.
- Spaces around a transform name are ignored; an argument keeps its spaces (`prefix:Bearer ` ends with a space). Write `\|` for a literal pipe inside an argument.
- A repeated placeholder shares one base value: `{{runtime.uuid}}` and `{{runtime.uuid|uppercase}}` in one request are the same UUID.
- A failing or unknown transform is treated like a missing variable: Repeater leaves the placeholder and logs it as unresolved in the Corestra [Log](Log) tab; Flowise and Manual Testing stop with an error naming the variable; Access reports `TRANSFORM_FAILED`. Errors never contain the value.

### JSON types: `number`, `bool`, `json`

A placeholder that fills a whole JSON string and ends with one of these transforms is sent **without its quotes**. The template stays valid JSON, so Burp's Pretty view keeps working, and the request carries a typed value.

| In the template | Sent |
| --- | --- |
| `"userId": "{{data.id\|number}}"` | `"userId": 1024` |
| `"admin": "{{data.admin\|bool}}"` | `"admin": true` |
| `"filter": "{{data.f\|json}}"` | `"filter": {"a":[1]}` |

- The value is checked first: a JSON number, `true`/`false`, or valid JSON. An invalid value is an error and is never sent.
- Anywhere else (query, header, inside a longer string) they only validate.
- A JSON path inject rule whose chain ends with `number`/`bool`/`json` writes that type, even over a string or into a new field.
- Copying a flow to Manual Testing picks the cast from the original field (`|number`, `|bool`, `|json`; strings keep `|jsonEscape`).
- Flowise **Suggest** shows each proposal as *current value → `{{variable}}` = new value* and adds the cast when the field is typed.

## TOTP codes

Corestra computes RFC 6238 codes at send time from a secret (Base32, or an `otpauth://totp/...` URI with optional `digits`, `period`, `algorithm`). Defaults: 6 digits, 30 seconds, SHA1; 6-8 digits and SHA1/SHA256/SHA512 are supported. `otpauth://hotp` is not.

Store the secret in an Auth Profile's **TOTP** tab (see [Authentication](Authentication)); it becomes `credentials.<key>`. Then use either:

| Way | Settings |
| --- | --- |
| Placeholder | Source `TEMPLATE`, template `{{totp:credentials.otp}}` |
| Transform | Source `VARIABLE`, key `credentials.otp`, Transforms `totp` (or `totp:8`, `totp::60`, `totp:6:30:SHA256`; empty parts keep the URI or default value) |

Where `{{totp:key}}` finds the secret:

| Used in | Secret from | Example |
| --- | --- | --- |
| Auth Provider login/refresh flow | The actor's Auth Profile credentials | `{{totp:credentials.otp}}` |
| Flowise run | Run Context profile, custom variables, earlier extractors | `{{totp:credentials.otp}}`, `{{totp:otp}}` |
| Manual Testing | Runtime variables | `{{totp:otp}}` or `{{otp\|totp}}` |
| Access Testing template | Data Profile or environment | `{{totp:data.otpSecret}}` |
| Session Handler injection | Session state | `{{totp:session.otp}}` |

Typical 2FA setup: put `{{totp:credentials.otp}}` in the login flow used by the Auth Provider.

## Limits and gotchas

- `totp` is refused in extract rules (a stored code would expire). Older or imported rules that contain it fail at run time.
- Servers accept each TOTP code once (RFC 6238 §5.2). Sending the same `{{totp:...}}` request several times in one 30 s window, or after a session re-login used that code, would get one success and then rejections. So when a secret's current code was already sent (or copied with **Ctrl+Alt+O**), Corestra waits for the next code before sending (Repeater may wait up to ~30 s) and logs the wait in the extension **Output**. Access Testing race runs and previews never wait. To resend a code on purpose (OTP replay testing), clear **TOTP: wait for a fresh code…** in [Project > Extension](Project-Settings-and-Hotkeys). Per system, an Auth Profile can override this with **Code reuse** on its TOTP tab ([Authentication](Authentication)).
- TOTP codes use the system clock (Unix time, so time zones do not matter). If the target's clock is off, set **Project > Extension > TOTP clock offset** (seconds the target is ahead, negative if behind).
- Diagnostics name the variable, never the secret or the value.
- A transform chain that is valid can still fail on run-time data of a different length or format; test with realistic samples.
- Project exports contain `otpauth://` secrets as they are; see [Project Settings and Hotkeys](Project-Settings-and-Hotkeys).

## See also

- [Extract and Inject](Flowise-Extract-and-Inject)
- [Authentication](Authentication)
- [Auth Recipes](Auth-Recipes)
- [Manual Testing](Manual-Testing)
- [Troubleshooting](Troubleshooting)
