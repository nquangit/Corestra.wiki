**English** · [Tiếng Việt](VI-Manual-Testing)

# Manual Testing

**Manual Testing** is a workspace next to Flowise for poking at a multi-step flow by hand. You copy a flow (or capture requests) into a separate **manual flow**, edit the requests directly with `{{variable}}` placeholders, run one request or a range, change variables between runs, and choose which session each run uses. Nothing is sent until you press a Run button, and the original Flowise flow is never changed.

## Before you start

- Know the basics of flows and steps: [Flowise Flows and Steps](Flowise-Flows-and-Steps).
- To use a session (Alice, Bob, Admin) you need Session Handler profiles: [Session Handler](Session-Handler) and [Choosing a Session](Choosing-a-Session).
- A manual flow is a separate copy with its own ID. It is saved in the Burp project, but it is never used as a Flowise login, scheduler or auto-trigger flow.

## Get requests into Manual Testing

Pick one:

- **From a Flowise flow:** in **Flowise**, right-click the flow's tab and choose **Copy to Manual Testing** (it copies the tab you right-clicked, even if another tab is selected). Or in **Manual Testing** click **Flow ▾ > Copy from Flowise…** and choose the source flow.
- **From Proxy, Repeater or Logger:** select one or more requests, right-click **Corestra > Send to Manual Testing**, then pick an existing manual flow or **New manual flow…** (asks for a name; default `METHOD /path`).
- **Hotkey:** **Ctrl+Alt+J** opens the same chooser at the cursor (current manual flow first, **New manual flow…** last; arrow keys + Enter). Change it in **Project > Extension**, see [Project Settings and Hotkeys](Project-Settings-and-Hotkeys).
- **From scratch:** **Flow ▾ > New flow…**, then **+** to add a request.

When you send several requests at once, each becomes a step and Corestra analyses them and applies safe extract/inject rules automatically (including values from an earlier request reused in a later one). Review them in **Extract / Inject Rules**. For requests added one by one, run **Flow ▾ > Analyze & apply rules…**; if new rules could overwrite or duplicate existing ones, Corestra lists them and asks first.

Copying a Flowise flow also copies the child flows that its enabled **TRIGGER_FLOW** actions call, and points those actions at the new manual copies. A missing child flow is reported before anything is saved. One copy takes at most 64 flows, dependencies included. Copying sends no traffic and enables no trigger.

## The workspace

- Toolbar: manual flow dropdown, **Flow ▾** (**New flow…**, **Copy from Flowise…**, **Rename…**, **Delete**, **Analyze & apply rules…**), run icons, **Session** dropdown with **Reload**, and **Options ▾** (**Rule tool**, **Extra origins**, **Keep variables when changing session**).
- Left: request list with **Run progress** and **+**. Right-click a request for **Rename…**, **Duplicate**, **Enable/Disable**, **Send via** and **Delete…**. Drag a row to reorder; double-click a name to rename inline (Enter or click away saves, Esc cancels).
- Right: **Target origin**, **Send via**, **Save**, request editor and response viewer; below them the tabs **Variables**, **Extract / Inject Rules**, **Conditions & Actions**.
- **Editor / Flow Log** toggle above the right side switches between editing and the run log.

## Edit a request

1. Select a request. **Target origin** is where Corestra actually connects, e.g. `https://app.example.com:443`. Editing the `Host:` header does not change it. Exact `scheme://host:port`, no placeholders.
2. Edit method, path, headers and body in the request editor. The response viewer on the right is read-only.
3. Click **Save** to store method, path, headers, body and target in the manual flow without sending. Switching request or flow, or pressing a Run button, also saves. If the request or target is invalid, the switch is blocked so your edits are not lost.

The request text is a template: `{{name}}` placeholders are replaced only when you run. The request is the flow's HTTP/1.1 model, not a raw socket editor; the request-line version is normalized and `Content-Length` is recalculated. **Send via** (per request) overrides the project send mode.

## Placeholders and transforms

```http
POST /api/items/{{objectId|urlEncode}} HTTP/1.1
Host: app.example.com
Authorization: Bearer {{auth.accessToken}}
Content-Type: application/json

{"processor":"{{processorId|jsonEscape}}","amount":"{{amount|jsonEscape}}"}
```

| Syntax | Result |
| --- | --- |
| `{{token}}` | value of variable `token` |
| `{{id\|urlEncode}}` | encode only this value |
| `{{name\|trim\|lowercase}}` | transforms applied left to right |
| `{{token\|prefix:Bearer }}` | adds `Bearer ` (trailing space kept) |
| `{{value\|jsonEscape}}` | escapes for a JSON string, without adding quotes |
| `{{totp:otpSecret}}` | current TOTP code computed at send time from the secret in variable `otpSecret` |
| `\{{literal}}` | sends `{{literal}}` literally |

- Names are case-sensitive. Do not put spaces in placeholders used in the path or query.
- Values are substituted **once**: a value containing `{{other}}` is not rendered again.
- A missing variable or a failing transform stops the request, even if the step is set to continue on error. An existing variable with an empty value is allowed (to test empty fields on purpose).
- Nothing is encoded for you. You decide where to use `urlEncode` / `jsonEscape` and where to send raw values.
- `|` separates transforms, so regexes containing `|` or complex arguments belong in an extractor or a retained inject rule, not inline. Full transform list: [Flowise Values and Transforms](Flowise-Values-and-Transforms).

## Worked example: cancel an order, then replay it as Bob

Flow copied from Flowise, two requests on `app.example.com`:

```http
GET /api/orders HTTP/1.1
Host: app.example.com
```

with an extractor `orderId` = JSON path `$.orders[0].id`, and

```http
POST /api/orders/{{orderId}}/cancel HTTP/1.1
Host: app.example.com
Content-Type: application/json

{"reason":"{{reason|jsonEscape}}"}
```

1. **Session**: choose `Use: Alice`.
2. **Variables** tab: right-click **Add variable**, key `reason`, value `test`.
3. Select request 1 and click **Run the selected request**. The response appears, and `orderId` shows up in **Variables**.
4. Select request 2 and run it. The row turns green with status `200`.
5. To try another order, edit `orderId` in **Variables**, or replace `{{orderId}}` in the path with a literal id, and run request 2 again. No rule needs to change.
6. Access check: open **Options ▾**, tick **Keep variables when changing session**, set **Session** to `Use: Bob`, select request 2 and run. Alice's `orderId` is now sent with Bob's session. A `200` here is worth investigating; a `403`/`404` is the expected denial.

## Variables

The **Variables** tab holds the runtime values for the current manual flow.

- Right-click: **Add variable**, **Copy placeholder** (Ctrl+C copies `{{key}}`), **Copy value** (Ctrl+Shift+C), **Remove**, **Clear all…**. While a cell is being edited, Ctrl+C copies the selected text as usual.
- **Auth profile** / **Data profile** (top of the tab): pick an enabled profile to load `credentials.*`, `auth.*`, `auth.header.*`, `auth.cookie.*` and `data.*` values. This loads stored values; it does not log in. Data profiles are listed only if they have no owner or belong to the chosen Auth profile. Changing a profile replaces the keys the old one loaded and keeps rows you added. The choice is remembered per manual flow (only the profile ID is saved) and reloaded after **Reset runtime**; a deleted or disabled profile shows `(missing)` / `(disabled)`.
- **Earlier steps extract:** under the table lists variables that enabled earlier steps will extract but that have no row yet. Type `{{name}}` directly, or add a row with the same key to set a test value.

Extractors update **Variables** after each run, and you can edit values before the next run. Each manual flow has its own runtime variables; to keep an independent variant, copy it into another manual flow.

## Run

The run buttons are icons on the toolbar (hover for tooltips):

| Button (tooltip) | What it does |
| --- | --- |
| **Run the selected request** | Runs only the selected request, even if disabled. Its **Conditions & Actions** do **not** run, so no surprise retries or child flows. Extraction still updates variables. |
| **Run from the selected request to the end** | Runs enabled steps from the selected one to the end with current variables. Conditions & Actions run. |
| **Run all requests** | Runs all enabled steps from the start with the current variables. Conditions & Actions run. |
| **Stop the run** (red) | Stops before the next send and closes a waiting prompt. A request already sent, or a login waiting on the network, cannot be recalled. |
| **Reset runtime** | Clears variables, session binding and progress for this manual flow. Templates and rules are kept. |

**Run all requests** does not clear variables first: use **Reset runtime** if you want a clean start. Each run uses a snapshot of the manual flow taken when it starts; edits you make meanwhile apply to the next run. Only one manual run at a time. Child flows keep the engine's cycle and retry limits.

### Run progress

| Colour / label | Meaning |
| --- | --- |
| Yellow, **Running** | Being prepared or executed (render, inject, wait for auth/input, send, extract). Retries show `Running #2`. |
| Green, **Done** | Step executed. The HTTP status is shown next to the name (`200`, `302`, `403`; `—` if no response). |
| Red, **Failed** | Execution error, e.g. missing variable or send failure. Full error in the tooltip and **Flow Log**. |
| Gray, **Not run** | Not reached in this run. |
| Gray, **Skipped / Stopped** | Disabled or outside the chosen range, or stopped. |

The header shows done / total for the run. **Done** means the step ran, not that the test passed or the session was valid: a `302` or `4xx` still needs your review. Progress is kept per manual flow in memory, cleared by **Reset runtime**, and the running row scrolls into view without changing the selected request or your unsaved edits.

### Flow Log

Click **Flow Log** in the **Editor / Flow Log** toggle to give the log the full height. The table lists each step run (the request actually sent after rendering and session injection, the response, status and error); the message viewers are below. **Side by side** / **Stacked** changes the viewer layout. By default only the current flow is shown; tick **All flows (incl. child flows)** to include child flows. **Filter:** searches flow name, request name, request line, step ID, HTTP status and error. "Completed" means the run ended; "Completed with failed steps" happens with continue-on-error. The log keeps up to 1,000 steps / 32 MiB; older entries are evicted. Click **Editor** to go back with your edits intact.

## Choose the session

The **Session** dropdown decides how Session Handler is applied. Session injection always runs last:

```text
template {{variables}} -> retained inject rules -> session injection -> send -> extract
```

| Option | Behaviour |
| --- | --- |
| **Session Handler scope / selection** (default) | Each rendered request goes through Session Handler like live traffic: scope, login/refresh policy, provider and local injection, response extraction. If the project's **Send with session…** popup applies, you choose once and that session is kept for the rest of the runtime. Otherwise scope is checked per request: a selection header present only in request 1 is not copied to request 2. |
| **Ask once for this runtime** | Asks at the first request which existing session to use (no selection header needed). Only enabled, unexpired sessions with complete injection rules for the **Rule tool** are offered; run **Run Auth Now** first if none exists. Kept until **Reset runtime** or a session option change. |
| **Use:** *profile name* | Pins one enabled Session profile for every request in the runtime, child flows and later **Run the selected request** included. The destination is limited to the first request's origin; add others in **Options ▾ > Extra origins** (exact origins, comma-separated). |
| **No session injection** | Session Handler is not applied. Variables and retained inject rules still apply, and any literal `Cookie`/`Authorization` in the template is still sent: delete it to test anonymously. |

- **Rule tool** (default `REPEATER`): the tool type Session Handler rule filters see for manual sends. It does not send anything to the Repeater tab. Choose `PROXY`, `SCANNER` or `INTRUDER` to match other filters.
- Changing **Session** or **Rule tool** clears the runtime so you do not send one actor's values with another actor's session. To do that on purpose (IDOR testing), tick **Keep variables when changing session** first. The session binding is still cleared.
- Pinned modes (**Ask once**, **Use:**) need injection rules that overwrite and can be reapplied safely: Header, Cookie, Query, Form, JSON, Raw Body Replace. Regex and Raw Body Append cannot be used for pinned session injection.
- A pinned runtime stops when the session expires, the profile/actor/provider is disabled, login/refresh changes the session, or the token/cookie changes. **Reset runtime** and rerun the steps that fetch per-session data. Keep-alive that only extends the TTL does not stop it.
- Session Handler response extraction can update the profile's shared state like normal traffic. Manual flow variables are separate and are not synced from `auth.*` automatically: load the Auth profile or extract the key you need.

## Inject rules after copying

When you copy from Flowise, safe inject rules become part of the request text:

| Flowise inject rule | Becomes in the manual request |
| --- | --- |
| Header `Authorization`, template `Bearer {{token}}` | `Authorization: Bearer {{token}}` |
| Cookie `token` from variable `token` | `Cookie: token={{token}}` |
| Query/Form `id` from variable `objectId` | `id={{objectId\|urlEncode}}` |
| JSON path `token` from variable `token` | `"token":"{{token\|jsonEscape}}"` |
| Raw Body Replace from variable `payload` | `{{payload}}` in the body |
| Static value | applied to the copy immediately |

Transforms on VARIABLE values are kept in the placeholder when they can be expressed. Unrelated query text stays as it was.

Regex replacements, interactive input, templates with complex transforms and other mutations that cannot be converted safely stay as **retained** rules in **Extract / Inject Rules**; so do the rules after them, to keep the order. A dialog lists them after the copy. Retained rules run **after** the template and can overwrite what you typed.

To pause retained rules, untick **Apply inject rules for this request** in **Extract / Inject Rules**; tick it again to run the rules whose **Enabled** is on. The checkbox does not change individual Enabled flags, does not stop inline templates, extractors or session injection, is saved per request in the manual flow (duplicate, export/import and reopen included), and is locked during a run. New requests and older projects default to applying inject rules.

## Suggest extractors from a response

Available in both Flowise and Manual Testing:

1. Select a request with a response displayed (run it first in Manual Testing).
2. In **Extract / Inject Rules**, click **Auto extract** (or right-click the extract table, **Auto-extract from response…**). Only the response is analysed; nothing is sent.
3. The **Auto extract — response only** dialog lists cookies (one per `Set-Cookie`), headers, status code, JSON values and text body. Cache, CDN and browser-policy headers are hidden.
4. Tick **Use** on the fields you want, check **Sample value**, rename the variable. **Select all** / **Clear selection** help.
5. **Apply selected** creates normal extract rules for that request.

Nested JSON uses selectors like `pointer:/data/items/0/id`. Sources that already have a rule are skipped. With several headers/cookies of the same name, the first value is shown, as at run time. Analysis is limited to 500 suggestions, 2,000 JSON nodes, depth 32 and 1 Mi characters of JSON. Details on selectors: [Flowise Extract and Inject](Flowise-Extract-and-Inject).

## Binary responses

Binary response bodies are extracted from the original bytes. Keep a rule like **Response > Raw body > base64Encode** into `image`, then use it in a later request:

```json
{"image":"data:image/png;base64,{{image}}"}
```

Do not convert a binary response with `bodyToString` before base64. See [Flowise Values and Transforms](Flowise-Values-and-Transforms).

## Limits and gotchas

- Saved in the Burp project (separately from Flowise flows) and in project export/import: manual flows, request templates, rules, step order, send-mode overrides and the inject-rule checkbox. Sanitized / exclude-secrets exports apply to manual flows too.
- Runtime only (lost on reload): variables, session binding, run progress and Flow Log.
- **Clean Burp Project Data** removes manual flows. Cleanup and import are blocked while a manual run is active.
- A missing variable stops the request before sending, even with continue on error.
- Changing the session clears variables unless **Keep variables when changing session** is ticked.
- Local TTL and session signatures do not prove that the server still accepts the session; check the response.

## See also

- [Flowise Flows and Steps](Flowise-Flows-and-Steps)
- [Flowise Extract and Inject](Flowise-Extract-and-Inject)
- [Flowise Values and Transforms](Flowise-Values-and-Transforms)
- [Flowise Conditions and Errors](Flowise-Conditions-and-Errors)
- [Session Handler](Session-Handler) and [Choosing a Session](Choosing-a-Session)
- [Project Settings and Hotkeys](Project-Settings-and-Hotkeys)
