**English** · [Tiếng Việt](VI-Flowise-Extract-and-Inject)

# Flowise: Extract and Inject

Extract rules read a value from a step's request or response and store it in a variable. Inject rules write a variable (or a fixed or typed value) into a later request before it is sent. Together they turn a captured sequence into a flow that works with fresh tokens, IDs and CSRF values every time.

## Before you start

- You have a flow with captured requests and responses; see [Flows and Steps](Flowise-Flows-and-Steps).
- Rules live on the **Rules** tab of the selected step (left column): **Inject Rules** above **Extract Rules**.
- Each rule is one line: check box · what it does (`AccessToken ← JSON pointer:/AccessToken`, `Header Authorization = Bearer {{auth.AccessToken}}`) · a pill with the last run's result (the extracted or injected value, `no match`, `missing x`). Hover a row for every field (name, side or value source, transforms, write strategy). Tick the box (or press Space) to enable or disable a rule in place. Shared rules from **⚙ Flow settings** follow under **⚙ From flow settings** (`flow` pill; `overridden` when a step rule replaces one).
- Switch the editors to **◉ Highlight** (**Ctrl+Alt+I**) to see where each rule reads or writes in the message; see [Highlight view](Flowise-Flows-and-Steps#highlight-view).

## The rule editor page

Adding or editing a rule (double-click, Enter) opens it on a page inside the **Rules** tab, not in a dialog, so the request and response stay visible. The header reads **← Rules · Extract rule** (or **Inject rule**) with the **Enabled** switch and **Save** (**Ctrl+S**). The page shows the everyday fields and a one-line **Result** (the value found, or what changes in the request); name, write strategy, transforms and the full live test are under **▸ More**, which uses the whole column while open. Errors show inline; **Regex from selection** reads the editor selection at the moment you click it. Leaving the page with unsaved changes (**← Rules**, Esc, another step, flow or detail tab) asks **Save**, **Discard** or **Keep editing**. If the rule or its step was deleted meanwhile, the page says so and offers **Save as new rule**. Manual Testing's **Rules** tab and the shared rules of **⚙ Flow settings** use the same inline page: in the Flow settings drawer the page replaces the rule tables, saves into the flow the drawer was opened for, and while it holds unsaved edits the drawer shows **Not saved**, Esc or a click outside only hides it, and **Ctrl+S** saves.

## How values move through a flow

For each step, in order:

1. Enabled inject rules are applied to the stored request, top to bottom.
2. The request is sent.
3. Extract rules run against the request that was actually sent and the response that came back. Successful values are stored as variables.
4. Condition/action rules run (see [Conditions and Errors](Flowise-Conditions-and-Errors)).

So a value extracted in step 1 can be injected in step 2 or later, never into step 1 itself. A REQUEST-side extractor reads the final request (after injection).

Variables are flat keys such as `token`, `auth.accessToken` or `data.accountId`. Keys are case-sensitive. A later extractor with the same key overwrites the earlier value.

## Add an extract rule

1. Select the step that receives (or sends) the value.
2. Right-click the **Extract Rules** table > **Add extract rule**. Double-click or Enter edits a rule; Delete removes it; right-click also offers **Duplicate**.
3. Fill the extract rule page:
   - **Name:** and **Enabled**.
   - **Source side:** `REQUEST` or `RESPONSE`. **Type:** the extractor type (table below).
   - **Selector:** header or cookie name, JSON selector or regex, depending on type.
   - **Target variable:** the key to store, for example `accessToken`.
   - **Transforms:** optional, one per line; see [Values and Transforms](Flowise-Values-and-Transforms).
4. Click the test button (**Test regex**, **Test / Preview JSON** or **Test extraction**). It runs off the UI thread against the displayed or stored response and the stored request, and shows the extracted value or the exact error. Nothing is sent.
5. Click **Save**.

Copy shortcuts on the Extract Rules table: **Ctrl+C** (right-click **Copy placeholder**) copies `{{targetVariable}}`; **Ctrl+Shift+C** (**Copy selector**) copies the selector.

### Extractor types

| Type | Selector | Result |
| --- | --- | --- |
| `HEADER` | Header name, case-insensitive | Value of the first matching header. |
| `COOKIE` | Cookie name | RESPONSE side: from `Set-Cookie` headers (name=value part only). REQUEST side: from the `Cookie` header. |
| `JSON_PATH` | Dot path, `pointer:` JSON Pointer or `$` JSONPath | See "JSON extraction" below. |
| `REGEX` | Java regex | First match; choose **Regex input:** and **Capture group:**. |
| `BODY_TEXT` | (none) | The whole body as text. |
| `BODY_RAW` | (none) | The exact body bytes. Must end with a conversion transform (`base64Encode`, `hexEncode` or `decodeText`); see [Values and Transforms](Flowise-Values-and-Transforms). |
| `STATUS_CODE` | (none) | The response status code, for example `200`. |

### Regex extraction

- **Regex input:** chooses the text searched:
  - `BODY`: the body only.
  - `HEADERS`: the start line plus headers (request line `GET /path HTTP/1.1`, or status line `HTTP/1.1 200 OK`; HTTP/2 without reason phrase is `HTTP/2 200`).
  - `FULL_MESSAGE`: start line, headers, blank line and body.
  This works on both sides: a REQUEST rule with `FULL_MESSAGE` can read the method, path, query, any header and the body.
- **Capture group:** `0` returns the whole match; `1` and up return that group.
- **Regex from selection**: select the exact value in the response (or request) editor. Choose type `REGEX` and click the button. Corestra sets the source side from the editor, picks `HEADERS`, `BODY` or `FULL_MESSAGE` from where the selection is, writes a regex with group `1`, and verifies it against the same text the rule will search at run time. A response selection wins when both editors have one.

Example (response body contains `"csrf":"x9F2kq"`):

```text
Type: REGEX   Regex input: BODY   Capture group: 1
Selector: "csrf":"([^"]+)"
Target variable: csrfToken
```

### JSON extraction

The selector of a `JSON_PATH` extractor has three formats:

| Format | Example | Use for |
| --- | --- | --- |
| Dot path, no `$` | `data.token`, `items.0.id` | Simple paths (older rules). When the object-only reading finds nothing, array steps such as `items.0.id` are tried; exactly one value must match. |
| JSON Pointer, prefix `pointer:` | `pointer:/data/items/0/id` | An exact position, including array elements and keys with dots. Escape `/` as `~1` and `~` as `~0`. |
| JSONPath, starts with `$` | `$.data.token`, `$..id`, `$.items[?(@.id == 20)].name` | Filters, regex (`=~ /.../i`), wildcards, slices, recursive search (Jayway JsonPath syntax). |

For `$` queries choose **JSONPath results:**

| Option | Behaviour |
| --- | --- |
| **Require one match** (default) | Exactly one match succeeds; several matches is an error. |
| **First match** | The first match in query order. |
| **All matches (JSON array)** | Every match as a JSON array, even for a single match. |

Value rules: strings are stored without quotes, numbers and booleans as text (`10`, `false`), objects and arrays as JSON text. No match is an extraction failure (also for All matches); a `null` match fails for Require one / First. `$.items` on `{"items":[1,2]}` is one match whose value is `[1,2]`; use `$.items[*]` for separate matches.

### One JSON selector everywhere

Every place that picks a value out of JSON uses the same selector: extract and inject rules (Flowise, Manual Testing, Session Handler), condition/action rules, Auth Provider and Session Handler outcome rules (`JSON_PATH`), Access Evaluation Profiles, Sensitive Fields, Masking Rules and post-checks, Global Retry, the `jsonPath` transform, Watch collections, Manual Testing ignore rules, Auto Trigger match rules and Session Handler scope.

- Simple paths keep their old meaning: `data.token`, `$.data.token`, `items.0.id`, `items[1].id`, `items[*].id` (a field name on an array reads every element).
- Anything else is standard JSONPath: `$..id`, `$.items[?(@.role=='admin')].id`, `$['a.b']`, `$.items[-1]`, `$.items[0,1]`, slices. A query written without `$` is rooted for you.
- `pointer:/a/0` is JSON Pointer. `null` and missing values never count as present.
- Injection with a JSONPath query writes **every existing match** and never creates fields; a simple path still creates missing objects. Conditions that compare one value use the first match.

**Selector autocomplete**: in an Extract rule of type `JSON_PATH` (or an Inject rule with target `REQUEST_JSON_PATH`) type in **Selector:** or press **Ctrl+Space** to list real paths from the sample body with a value preview. Up/Down and Enter or click pick; Esc closes. Plain text gives a dot path, `$` gives JSONPath, `pointer:` gives a JSON Pointer.

### Auto extract from a response

1. Select a step whose response is shown in the editor.
2. Click **Auto extract** above the Extract Rules table (or right-click > **Auto-extract from response…**).
3. In **Auto extract — response only**, tick **Use** for the fields you want, edit **Variable (editable)** names, then **Apply selected**.

Candidates cover cookies, headers, JSON fields (nested and array values use `pointer:` selectors), the status code and text. Nothing is pre-selected and nothing is sent. Cache, CDN and browser-policy headers (`Cache-Control`, `CF-*`, `X-Cache*`, `Server`, HSTS, CSP, CORS, `Cross-Origin-*`) are hidden; write a `HEADER` rule by hand if you need one.

## Add an inject rule

1. Select the step that must carry the value.
2. Right-click the **Inject Rules** table > **Add inject rule**.
3. Fill the inject rule page:
   - **Name:** and **Enabled**.
   - **Target:** where to write (table below). **Selector:** header, cookie, parameter or field name, JSON path, or regex.
   - **Value source:** `VARIABLE`, `STATIC`, `TEMPLATE` or `INTERACTIVE`. **Write:** the write strategy.
   - **Variable key:** (VARIABLE and TEMPLATE) an editable dropdown of known keys; **Value template:** or **Static value:** for the other sources.
   - **Transforms:** optional, applied to the final value.
4. Click **Save**.

### Inject targets

| Target | Selector | Notes |
| --- | --- | --- |
| `REQUEST_HEADER` | Header name | |
| `REQUEST_COOKIE` | Cookie name | Edits the `Cookie` header. |
| `REQUEST_QUERY_PARAMETER` | Parameter name | Encodes only the new value (and the name when adding); the rest of the query is kept byte for byte. |
| `REQUEST_FORM_FIELD` | Field name | URL-encoded body. The body is rebuilt and re-encoded; duplicate field names collapse into one. |
| `REQUEST_JSON_PATH` | `a.b`, `$.a.b`, `a[0].b`, `a.0.b`, or a JSONPath query such as `$..token` / `$.items[?(@.role=='admin')].id` | Simple paths create missing objects; a query writes every existing match and creates nothing. A numeric or boolean field keeps its JSON type when the new value is a plain number or `true`/`false`; everything else is written as a string. |
| `REQUEST_REGEX_REPLACEMENT` | Java regex | Replaces matches in the body only. |
| `REQUEST_FULL_REGEX_REPLACEMENT` | Java regex | Replaces matches in `request-line CRLF headers CRLF CRLF body`, so it can rewrite a path segment, method, any header or the body. The blank-line separator must survive, otherwise the rule is skipped. |
| `REQUEST_RAW_BODY_APPEND` | (none) | Appends the value to the body. |
| `REQUEST_RAW_BODY_REPLACE` | (none) | Replaces the whole body. |
| `REQUEST_REMOVE_HEADER` | Header name | Removes every request header with that name (case-insensitive). Takes no value, so the value fields are hidden. Typical as a shared [Flow settings](Flowise-Flows-and-Steps#flow-settings-shared-rules-and-default-variables) rule, for example to drop `If-None-Match` or `Accept-Encoding`. |
| `REQUEST_AWS_SIGV4` | (none; AWS fields instead) | Signs the request with AWS Signature V4: Access key, Secret key, optional Session token (use `{{credentials.*}}`), Region, Service, Signed headers (`all` or a `;` list), Payload `signed`/`unsigned`, **Send X-Amz-Content-Sha256** (default on for `s3`). Always runs after the other inject rules of the request; sets `X-Amz-Date`, `X-Amz-Security-Token`, `Authorization`. Also available in standalone Session Handler profiles. Details: [AWS SigV4 guide](https://github.com/nquangit/Corestra/blob/main/guides/AWS_SIGV4.md). |

For both regex targets, `STATIC` and `TEMPLATE` values use Java replacement syntax (`$1` refers to a group); `VARIABLE` and `INTERACTIVE` values are inserted literally, so captured values containing `$` or `\` are safe.

**Regex from selection** (inject rule page, under Target): select the value to replace in the request editor, then click. Corestra writes a regex whose whole match is exactly that value, using lookarounds such as `(?<=Bearer )\S+`, and checks it against the request. A body selection uses `REQUEST_REGEX_REPLACEMENT`. A selection in the request line or a header uses `REQUEST_FULL_REGEX_REPLACEMENT`, which is also kept when it is already chosen. The line under the button says whether the regex matches only the selection or several places; every match is replaced. The button is not shown in **⚙ Flow settings**, which has no editor.

Example: rewrite the account ID in the path with `REQUEST_FULL_REGEX_REPLACEMENT`, selector `/accounts/\d+`, source `TEMPLATE`, template `/accounts/{{data.accountId}}`.

### Value sources

| Source | Input | Result |
| --- | --- | --- |
| `VARIABLE` | One key, no braces: `auth.accessToken` | The variable's value. |
| `STATIC` | Literal text | Sent as typed, braces included. |
| `TEMPLATE` | Text with placeholders: `Bearer {{auth.accessToken}}` | Each `{{key}}` replaced once. **Insert selected variable** inserts the key chosen in **Variable key:** at the cursor. |
| `INTERACTIVE` | **Input prompt:**, **Mask input**, **Timeout (s):** | Asks you for the value just before this request is sent (OTP, SMS code). See [Values and Transforms](Flowise-Values-and-Transforms). |

Template syntax, `{{totp:key}}` and transforms are covered in [Values and Transforms](Flowise-Values-and-Transforms).

### Write strategies

| Strategy | Header | Cookie | Query / form | JSON |
| --- | --- | --- | --- | --- |
| `OVERWRITE` | Replaces the first header of that name, removes duplicates, adds it if missing | Replaces or adds | Updates every occurrence in place, adds if missing | Writes the value |
| `APPEND` | Adds another header line | Adds another pair | Query: adds another occurrence. Form: same as OVERWRITE | Skips if the field already has a non-null value |
| `SKIP_IF_PRESENT` | Leaves an existing header, adds if missing | Same idea | Same idea | Skips if the field already has a non-null value |

Use `OVERWRITE` whenever the request must carry the fresh value.

## Copy rules to other steps or through the clipboard

Works in both rule tables: Flowise **Rules** and Manual Testing **Rules**. Select several rules with Ctrl+click or Shift+click; **Edit** still opens one rule, **Delete** removes every selected rule.

**Copy to other steps of the flow**

1. Right-click the selected rules > **Copy rule(s) to steps…**.
2. The dialog lists the rules being copied, **All steps (except source)** and a checklist of the flow's other steps. Tick the targets.
3. Choose what happens when a target step already has a rule with the same target + selector (inject; header names ignore case) or the same target variable (extract): **Skip that rule** (default), **Replace the existing rule**, or **Add anyway as "(copy)"**.
4. A preview line such as `Adds to 3 steps, skips 1 on 1 step (Get orders)` follows your choices. **OK** applies everything at once.

Copies get new IDs and keep the source rule's Enabled flag; a name already used in the target step gets `(copy)`. This is also the way to add one rule to every step. For a rule that should always apply to the whole flow, a shared rule in [Flow settings](Flowise-Flows-and-Steps#flow-settings-shared-rules-and-default-variables) is simpler to maintain.

**Copy and paste through the clipboard**

- **Copy rule(s) to clipboard** (**Ctrl+Alt+C**) writes the selected rules as readable JSON, `{"corestra": "rules", "version": 1, "extract": […], "inject": […]}`, without IDs and with non-ASCII text kept as is. Keep it in your notes or send it to a teammate.
- **Paste rules** (**Ctrl+V**, also on an empty table) adds them to the selected step. The Extract table takes only `extract`, the Inject table only `inject` (the rest is reported), and the step list takes both.
- On the step list, right-click a request > **Copy all rules of step** / **Paste rules**; the same keys work while the list has focus.
- Paste accepts a leading BOM or a ```` ```json ```` block and ignores unknown fields. Every valid rule is added; invalid ones are listed by name with the reason. Text that is not valid JSON (for example curly quotes “ ” added by Word or Slack) is rejected with its line and column, and nothing is added.
- Values are copied as they are. When an inject rule holds a `STATIC` literal or an AWS SigV4 block, Corestra asks before putting it on the clipboard.
- The keys work only while a rule table or the step list has focus, so Burp's own editors keep their Ctrl+V.

**Right-click menus** are grouped by kind, with separators and a thin coloured bar on the left: Create (blue: Add…, Duplicate), Edit (plain text: Edit, Rename, Enable/Disable, Move, Send via), Copy/Paste (purple), Run/Send (green: Run, breakpoints), Suggest/convert (amber: Suggest…, Auto-extract…, Analyze & apply, Convert/Promote to Access) and Delete (red text on a light red background: Remove, Delete…, Clear all…). The colours have light and dark variants; if a Burp theme ignores menu text colours, the bars and separators still show the groups.

## Variables and where they come from

| Key pattern | Supplied by |
| --- | --- |
| Any name you extract (`token`, `transferId`) | An extractor in an earlier step of the same run. |
| `credentials.*` | The Auth Profile selected in the toolbar's **Context ▾**, Auto Trigger inputs, or the actor whose Auth Provider runs the flow. |
| `auth.*`, `auth.header.*`, `auth.cookie.*` | That Auth Profile's stored auth state (variables, headers, cookies). |
| `data.*` | The selected Data Profile. |
| `scenario.*`, `env.*` | Access Testing, when the flow runs as a setup, target or teardown flow; see [Access Testing Advanced](Access-Testing-Advanced). |
| Anything else | **Context ▾ > Custom variables…** (one `key=value` per line). |

The **Variable key:** dropdown groups known keys from earlier enabled extractors, Auth Profile credentials and state, and Data Profiles. Choosing a profile-backed key stores only the key (`credentials.username`), never the profile, so the same flow works for Alice, Bob or Admin. The **Preview:** shows stored values raw (credentials, tokens, headers and cookies included). You can also type any custom key; the hint below tells you where it must be supplied.

**Save value to profile…** (for a new `credentials.*` or `data.*` key) lets you pick or create a profile and store the value there after confirmation. Saving the rule never changes a profile by itself.

Missing values: in a normal **Run Flow** a rule whose variable is missing is skipped and the request keeps its captured value (a diagnostic is logged). Auth Provider flows, Auto Trigger and other "required" paths stop the request instead, so a captured token is never sent by mistake.

## Let Corestra suggest rules

| Feature | Where | What it does |
| --- | --- | --- |
| Auto-correlation on capture | Adding 2+ requests at once | Applies safe extract+inject pairs and reports applied and skipped counts. |
| **Suggest** | Button above Inject Rules (or right-click **Suggest from earlier steps…**) | Matches literal values in this request against earlier steps' captured responses, earlier requests and extractor names. Opens **Review injection suggestions**; tick the ones to apply. LOW items are not pre-selected. |
| `[STORED]` suggestions | Same dialog | A request field whose name equals the last segment of a stored `credentials.*` / `auth.*` / `data.*` key (case-insensitive), or whose value equals the stored value. Values under 3 characters and `true`/`false`/`null` are not value-matched. |
| **Analyze & apply rules…** | Right-click the flow tab | Correlates the whole flow. If new rules would overwrite or duplicate existing ones, a dialog lists each conflict: **Apply new only (skip conflicts)**, **Apply all (overwrite)** or **Cancel**. |

Correlation looks at headers (including the `Bearer` prefix), cookies, query, form and JSON fields and path segments. Response sources win over request sources; a value first sent in an earlier request becomes a REQUEST-side extractor. Noise is ignored: Host, User-Agent, Content-Length, short values and values present in every request. Words without digits are only offered at low confidence and never auto-applied. New extractors are re-verified against the stored message before they are proposed.

### HTML forms and redirects

**Suggest**, **Analyze & apply rules…** and multi-request capture also read the pages a classic or SSO login goes through. Capture the whole chain (page with the form → POST → redirects) and send the requests to Flowise at once, or press **Suggest** on the step that needs the value.

| Source in an earlier response | Examples | Rule made |
| --- | --- | --- |
| `<input name value>`, `<meta name content>` | `csrf_token`, `__VIEWSTATE`, `__EVENTVALIDATION`, `SAMLResponse`, meta `csrf-token` | `REGEX` on the body, group 2, transform `htmlDecode` |
| Parameters in a form's `action` URL | Keycloak `session_code`, `execution`, `tab_id` | `REGEX` on the body, transform `urldecode` |
| Query or fragment parameters of the `Location` header | OAuth `code`, `state`; `SAMLRequest`, `RelayState` | `REGEX` on the headers, transform `urldecode` |
| URL-encoded cookie that a later header sends decoded | Laravel `XSRF-TOKEN=abc%3D` → `X-XSRF-TOKEN: abc=` | `COOKIE`, transform `urldecode`, variable `XSRF-TOKEN_decoded` |

- Only values that a later request really sends are proposed. Nothing is sent to find them. The results are ordinary rules you can edit; attribute order and quote style do not matter.
- **Two forms with the same field name** and different values: the rule is tied to its form by the first of `action` path, `id` and `name` that the other form lacks. If there is none, nothing is proposed. A page captured with one such form gives a rule that is not tied to it; check the rule if other forms can appear later.
- **ASP.NET postbacks**: each step uses the `__VIEWSTATE` of the last full page before it (`{{__VIEWSTATE}}`, `{{__VIEWSTATE2}}`, …). UpdatePanel answers (`|hiddenField|__VIEWSTATE|…`) are not read: such a match is listed unticked and names the step with the newer value; add that extractor by hand.
- **Reissued cookies** (a `laravel_session` that changes) get one extractor per issue (`{{laravel_session2}}`). A value issued again later wins over an older extractor that only shares its name.
- **LOW**, so listed but never ticked or applied for you: words and URLs without a digit (`Login`, `redirect_uri`), numbers read from a page (`id=100236`) and, under another field name, anything that does not look like a token (dates, versions).
- **Not read**: fields sent in a multipart form, values in links, scripts, `<select>` or `<textarea>`, a field after an attribute that contains `<` or `>`, values with spaces or line breaks, values over 256 K characters, and anything after the first 2 MB of a page.

## Worked example

Flow `Accounts - Read` on `app.example.com`: step 1 `POST /api/login` returns `{"data":{"accessToken":"tkn-test-111"}}`; step 2 `GET /api/accounts/1001` needs `Authorization: Bearer ...`.

1. Step 1 > **Add extract rule**: Source side `RESPONSE`, Type `JSON_PATH`, Selector `data.accessToken`, Target variable `accessToken`. **Test / Preview JSON** shows `tkn-test-111`.
2. Step 2 > **Add inject rule**: Target `REQUEST_HEADER`, Selector `Authorization`, Value source `TEMPLATE`, Value template `Bearer {{accessToken}}`, Write `OVERWRITE`.
3. To read another account, add on step 2: Target `REQUEST_FULL_REGEX_REPLACEMENT`, Selector `/accounts/\d+`, source `TEMPLATE`, template `/accounts/{{data.accountId}}`; then pick a Data Profile in **Run Context…**.
4. **► Run Flow** and check the **Flow Log**: step 2 carries the new token and account ID.

## Limits and gotchas

- An extract rule with **Enabled** unticked is skipped everywhere: Flowise runs, Auto Trigger, Access Testing and teardown.
- A failed extraction does not fail the step; the variable is simply not set (or keeps its earlier value). Use a `VARIABLE NOT_EXISTS` condition if you need to stop.
- An extractor cannot feed an inject rule of the same step.
- Conditions and injection use the same JSON selector as extraction (see "One JSON selector everywhere"); the JSONPath results mode exists only for extraction.
- `REQUEST_REGEX_REPLACEMENT`, `REQUEST_FULL_REGEX_REPLACEMENT`, `REQUEST_RAW_BODY_APPEND` and `REQUEST_REMOVE_HEADER` cannot be used as session-binding injections (see [Auto Trigger](Auto-Trigger)).
- `totp` is refused in extract rules; use it only when injecting.

## See also

- [Flows and Steps](Flowise-Flows-and-Steps)
- [Values and Transforms](Flowise-Values-and-Transforms)
- [Conditions and Errors](Flowise-Conditions-and-Errors)
- [Authentication](Authentication)
- [Manual Testing](Manual-Testing)
