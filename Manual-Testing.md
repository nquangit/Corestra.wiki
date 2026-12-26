**English** · [Tiếng Việt](VI-Manual-Testing)

# Manual Testing

**Manual Testing** is a workspace next to Flowise for poking at a multi-step flow by hand. You copy a flow (or capture requests) into a separate **manual flow**, edit the requests directly with `{{variable}}` placeholders, run one request or a range, change variables between runs, and choose which session each run uses. Nothing is sent until you press a Run button, and the original Flowise flow is never changed.

## Before you start

- Know the basics of flows and steps: [Flowise Flows and Steps](Flowise-Flows-and-Steps).
- To use a session (Alice, Bob, Admin) you need Session Handler profiles: [Session Handler](Session-Handler) and [Choosing a Session](Choosing-a-Session).
- A manual flow is a separate copy with its own ID. It is saved in the Burp project, but it is never used as a Flowise login, scheduler or auto-trigger flow.

## Get requests into Manual Testing

Pick one:

- **From a Flowise flow:** in **Flowise**, right-click the flow's tab and choose **Copy to Manual Testing** (it copies the tab you right-clicked, even if another tab is selected). Or in **Manual Testing** click the **+** tab > **Copy from Flowise…** and pick the source flow.
- **A whole Flowise group:** **+** tab > **Copy Flowise group…**, or in Flowise right-click the group label > **Copy group to Manual Testing**. Every flow of the group (and the flows they trigger, copied once) lands in a new Manual Testing group.
- **From Proxy, Repeater or Logger:** select one or more requests, right-click **Corestra > Send to Manual Testing**, then pick an existing manual flow or **New manual flow…** (asks for a name; default `METHOD /path`). With several requests selected, **One flow per request, in a new group…** makes one manual flow per request, all in a new group you name.
- **Hotkey:** **Ctrl+Alt+J** opens the same chooser at the cursor (current manual flow first, **New manual flow…** last; arrow keys + Enter). Change it in **Project > Extension**, see [Project Settings and Hotkeys](Project-Settings-and-Hotkeys).
- **From scratch:** **+** tab > **New flow…** (with no flow yet, the start card offers the same three choices), then right-click the request list > **Add request**.

When you send several requests at once, each becomes a step and Corestra analyses them and applies safe extract/inject rules automatically (including values from an earlier request reused in a later one, and [hidden form fields and redirect parameters](Flowise-Extract-and-Inject#html-forms-and-redirects)). Review them in the **Rules** tab. For requests added one by one, right-click the flow tab → **Analyze & apply rules…**; if new rules could overwrite or duplicate existing ones, Corestra lists them and asks first.

Copying a Flowise flow also copies the child flows that its enabled **TRIGGER_FLOW** actions call, and points those actions at the new manual copies. A missing child flow is reported before anything is saved. One copy takes at most 64 flows, dependencies included. Copying sends no traffic and enables no trigger.

## The workspace

- Toolbar: two split buttons (**▶ Run ▾** and **⏩ Run all ▾**, see [Run](#run)), one chip per actor (see [Multiple actors](#multiple-actors-lanes)) and **⋯** (**Undo** for a removed actor, **Render**, **Reset runtime…**, **Send via**, **Options…**: **Rule tool**, **Extra origins**, **Keep variables when changing session**, **Breakpoint opens on**). Settings not at their default show as chips.
- Flow tabs (top): one tab per manual flow, as in Flowise. Click to open, double-click to rename, drag to reorder; right-click for **Rename…**, **Duplicate** (unsaved editor text included; runtime variables and session binding are not copied), **Add to group ▸** / **Remove from group**, **Analyze & apply rules…** and **Delete…**. Groups work as in Flowise (coloured label, collapse, **Add flow…**, **Duplicate group**, **Rename…**, **Ungroup**) and are saved in the project. The dot on a tab is the flow's last run in this session (green done, red failed, yellow running, gray not run/stopped). **Ctrl+Alt+P** anywhere in the tab opens a quick flow switcher. While a run is active you cannot switch to or edit another flow: the tab snaps back and the status line says why.
- Left column (420 px): the request list on top, with **Run progress**; the pinned **⚙ Flow settings** row at its top holds the flow's shared rules and default variables (see [Shared rules and default variables](#shared-rules-and-default-variables)). Right-click a request for **Add request**, **Rename…**, **Duplicate**, **Enable/Disable**, **Toggle breakpoint**, **Promote to Access Testing…** and **Delete…**. Drag a row to reorder; double-click a name to rename inline (Enter or click away saves, Esc cancels). Below the list are the tabs **Variables** and **Rules** (the open tab is kept per flow); **If/Then** (badge = enabled rules; rules are edited on the same inline card page as Flowise, see [Conditions and errors](Flowise-Conditions-and-Errors)) and **Compare** are on the icon rail at the right edge. ⤢ maximizes them, ▾ or **Ctrl+Alt+D** collapses them, **«** hides the column, and ⧉ pops them out, together with **If/Then**, to a separate window (`Corestra · Manual · flow › Step n: name`; **Bring back** or closing the window docks them again). See [Workspace](Workspace).
- Right, full height: the request editor and the response viewer, each with a view dropdown (Template / Rendered / Response, see [Rendered requests](#rendered-requests)); **Target…** above the request editor.
- **Editor / Flow Log** toggle above the right side switches between editing and the run log; **Send via** sits at the right end of that strip, as in Flowise.

## Edit a request

1. Select a request. Click **Target…** (top right of the request editor; hover it to see the current value) to set the **Target origin**, where Corestra actually connects, e.g. `https://app.example.com:443`. Editing the `Host:` header does not change it. Exact `scheme://host:port`, no placeholders. Flowise [target rules](Flowise-Target-Rules) do not apply here; a flow copied from Flowise leaves them behind.
2. Edit method, path, headers and body in the request editor. The response viewer on the right is read-only.
3. There is no Save button. Method, path, headers and body are saved into the manual flow when you leave the request editor, switch request or flow, or press Run; the target is saved when you click OK in **Target…**; **Ctrl+S** saves at once. Saving never sends. A template that cannot be parsed is reported in the status bar and not saved, and switching request or flow is blocked so your edits are not lost.

The request text is a template: `{{name}}` placeholders are replaced only when you run. The request is the flow's HTTP/1.1 model, not a raw socket editor; the request-line version is normalized and `Content-Length` is recalculated. **Send via** (per request: `default` = Project settings, or Standard / Proxy Pipeline) overrides the project send mode.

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

1. Double-click the actor chip on the toolbar and set its session to `Alice`.
2. **Variables** tab: right-click **Add variable**, key `reason`, value `test`.
3. Select request 1 and click **Run the selected request**. The response appears, and `orderId` shows up in **Variables**.
4. Select request 2 and run it. The row turns green with status `200`.
5. To try another order, edit `orderId` in **Variables**, or replace `{{orderId}}` in the path with a literal id, and run request 2 again. No rule needs to change.
6. Access check: open **⋯ › Options…**, tick **Keep variables when changing session**, double-click the actor chip and change its session to `Bob`, select request 2 and run. Alice's `orderId` is now sent with Bob's session. A `200` here is worth investigating; a `403`/`404` is the expected denial.

## Variables

The **Variables** tab holds the runtime values for the current manual flow.

- Right-click: **Add variable**, **Copy placeholder** (Ctrl+C copies `{{key}}`), **Copy value** (Ctrl+Shift+C), **Remove**, **Clear all…**. While a cell is being edited, Ctrl+C copies the selected text as usual.
- **Auth profile** / **Data profile** (double-click the actor chip; the first line of the tab describes the selected actor): pick an enabled profile to load `credentials.*`, `auth.*`, `auth.header.*`, `auth.cookie.*` and `data.*` values. This loads stored values; it does not log in. Data profiles with no owner or owned by the chosen Auth profile come first; profiles owned by another Auth profile follow as `— data of <owner>`. Pick one of those to send another actor's `data.*` with this actor's identity (cross-actor / IDOR test); the chip tooltip then says `(data of <owner>)`. Changing a profile replaces the keys the old one loaded and keeps rows you added. The choice is remembered per actor of each manual flow (only profile and session IDs are saved) and reloaded after **Reset runtime**; a deleted or disabled profile shows `(missing)` / `(disabled)`.
- **Earlier steps extract:** under the table lists variables that enabled earlier steps will extract but that have no row yet. Type `{{name}}` directly, or add a row with the same key to set a test value.
- Default variables from **⚙ Flow settings** are the starting values of every run. A non-blank lane value wins over a default, and a value extracted during the run wins over both.

Each row has a source badge (**C** credentials, **A** auth, **D** data, **S** session, **V** other) and rows are ordered by source, then name. The Variable column fits the longest key (140 px to 45% of the table) until you drag it. **Filter variables** matches names and values. The pane on the right shows the selected value in full, its source, and a decoded JWT payload or pretty JSON. A yellow bar on the left marks values the last run changed (the tooltip gives the old value).

Extractors update **Variables** after each run, and you can edit values before the next run. Each manual flow has its own runtime variables; to keep an independent variant, copy it into another manual flow.

## Run

The toolbar has two split buttons. **▶ Run** (orange) runs the selected request; while a run is active the same button is **Stop**, then **Stopping…** (disabled) until the request in flight returns. Clicks in the 0.7 s after a run ends are ignored, so a late Stop never starts a new run. Its **▾** menu holds **Run selected request** and **Render**; **⋯** holds **Reset runtime…** (asks first). **⏩ Run all ▾** runs a range: pick **Run all**, **Run from** or **Run to** in its menu to set what the button runs (picking sends nothing; click the button to run); the choice stays on the button (remembered across Burp sessions). With two or more actors this menu also sets how actors run. Hotkeys always call their own action, whatever the button shows.

| Button | What it does |
| --- | --- |
| ▶ **Run selected** | Runs only the selected request, even if disabled. Its **If/Then** rules do **not** run, so no surprise retries or child flows. Extraction still updates variables. |
| \|▶ **Run from here** | Runs enabled steps from the selected one to the end with current variables. If/Then rules run. |
| ▶\| **Run to here** | Runs enabled steps from the first request up to and including the selected one. If/Then rules run. |
| ▶▶ **Run all** | Runs all enabled steps from the start with the current variables. If/Then rules run. |
| ■ **Stop** (red) | Stops before the next send and closes a waiting prompt. A request already sent, or a login waiting on the network, cannot be recalled. |
| **Render** | Sends the enabled requests before the selected one, then renders the selected one **without sending it** (see below). |
| **Reset runtime…** (Run ▾) | Asks, then clears variables, session binding and progress for this manual flow. Templates and rules are kept. |

**Run all** does not clear variables first: use **Reset runtime** if you want a clean start. Each run uses a snapshot of the manual flow taken when it starts; edits you make meanwhile apply to the next run. Only one manual run at a time. Child flows keep the engine's cycle and retry limits.

While a run is in progress you can still click any request to see its Template / Rendered / Response, and switch actor with **Response of**. Dragging, enabling/disabling, adding, deleting or renaming requests, breakpoints, context menus and switching flow are locked until the run ends. The list does not jump to the running step.

### Rendered requests

Each side of the editor has a view dropdown at its top left:

| Left | Right | Use it to |
| --- | --- | --- |
| Template | Response | Default: edit the template and read the response |
| Template | Rendered | Compare the template with the rendered request (which variable became which value) |
| Rendered | Response | See the real request ↔ response pair, like Repeater |

Only one side can show Rendered: choosing it on one side switches the other back to Template/Response.

**Rendered** is the latest request of the selected actor after every `{{variable}}`, inject rule and session injection was applied; read-only. The label next to the dropdown gives its source: `Sent 10:42:07 · 200` or `Rendered, not sent` (from **Render**). It is what Corestra hands to Burp: the `X-Corestra-User` marker header is removed afterwards, and with Proxy Pipeline Burp or other extensions may change it further, so the final bytes are in **Logger**. The choice is remembered across Burp restarts; **Ctrl+Alt+L** cycles the three layouts. Requests larger than the Flow Log limit are not kept.

### Render without sending

**Render** (**Ctrl+Alt+R**) really sends the enabled requests before the selected one (extracting variables as usual), then renders the selected request and stops; that request is not sent. If the selected request is the first, it is rendered at once. Variables and session binding are kept, so running that request right after continues normally. A login can still happen if the actor's session needs one.

The result shows in **Rendered**: if neither side shows Rendered, the left side switches to it; a side already on Rendered is kept. If an earlier request fails, or you press Stop before the render step, the view does not change. The rendered step turns gray in the request list and the Flow Log reads `Rendered, not sent`. Send-time values (`{{totp:…}}`, `{{runtime.*}}`, timestamps) will differ when you really send it. Render never waits for a fresh TOTP code and does not use up the code's window. Breakpoints still apply; with several actors each actor renders its own copy (per run mode).

### Hotkeys

Active while focus is inside the Manual Testing tab:

| Key | Action |
| --- | --- |
| Ctrl+Enter | Run selected |
| Ctrl+Shift+Enter | Run from the selected request to the end |
| Ctrl+Alt+Shift+Enter | Run from the first request to the selected one |
| Ctrl+Alt+Enter | Run all |
| Ctrl+Alt+X | Stop |
| Ctrl+Alt+R | Render: send the earlier requests, then render the selected one |
| Ctrl+Alt+L | Cycle Template / Rendered / Response layouts |
| F9 | Toggle a breakpoint on the selected request |
| Ctrl+Alt+← / → | Previous / next actor |
| Ctrl+S, Ctrl+Alt+P | Save, quick flow switcher |

Burp's editor may keep keys it uses itself; click outside the editor (e.g. the request list) and press the key again.

When a request waits for a fresh TOTP code, the status bar counts down the seconds and shows **Send now**, which sends immediately with the current code (the server may reject a reused code).

### Run progress

| Colour / label | Meaning |
| --- | --- |
| Yellow, **Running** | Being prepared or executed (render, inject, wait for auth/input, send, extract). Retries show `Running #2`. |
| Green, **Done** | Step executed. The HTTP status is shown next to the name (`200`, `302`, `403`; `—` if no response). |
| Red, **Failed** | Execution error, e.g. missing variable or send failure. Full error in the tooltip and **Flow Log**. |
| Gray, **Not run** | Not reached in this run. |
| Numbered disc | Position in the run order; coloured by the HTTP status: green 2xx, amber 3xx or running, red 4xx/5xx or failed. |
| Gray, **Skipped / Stopped** | Disabled or outside the chosen range, or stopped. |

The header shows done / total for the run. **Done** means the step ran, not that the test passed or the session was valid: a `302` or `4xx` still needs your review. Progress is kept per manual flow in memory, cleared by **Reset runtime**, and the running row scrolls into view without changing the selected request or your unsaved edits. When the project's request throttle holds sends back, the status line shows **throttled: N waiting** (see [Request throttle](Access-Testing-Matrix-and-Results#run-a-plan)).

### Flow Log

Click **Flow Log** in the **Editor / Flow Log** toggle to give the log the full height. The table lists each step run (the request actually sent after rendering and session injection, the response, status and error); the message viewers are below. **Side by side** / **Stacked** changes the viewer layout. By default only the current flow is shown; tick **All flows (incl. child flows)** to include child flows. **Filter:** searches flow name, request name, request line, step ID, HTTP status and error. "Completed" means the run ended; "Completed with failed steps" happens with continue-on-error. The log keeps up to 1,000 steps / 32 MiB; older entries are evicted. Click **Editor** to go back with your edits intact.

## Choose the session

Each actor's session (double-click its chip on the toolbar) decides how Session Handler is applied. Session injection always runs last:

```text
template {{variables}} -> retained inject rules -> CSRF tokens (if on) -> session injection -> send -> extract
```

| Option | Behaviour |
| --- | --- |
| **default**: Session Handler scope / selection | Each rendered request goes through Session Handler like live traffic: scope, login/refresh policy, provider and local injection, response extraction. If the project's **Send with session…** popup applies, you choose once and that session is kept for the rest of the runtime. Otherwise scope is checked per request: a selection header present only in request 1 is not copied to request 2. A request that names a user no enabled profile serves is [not sent](Choosing-a-Session#the-x-corestra-user-marker-header). |
| **ask once** | At the actor's first send, a chooser lists every enabled Session profile (no selection header needed). Profiles that are not ready carry a note (expired, not logged in, Auth Profile disabled, injection rule has no value…); an expired session that still has values can be picked and sends its last values, the others are shown but not pickable. Corestra does not log in for you: use **Run Auth Now**. Kept for that actor until **Reset** or a session change. |
| *profile name* | Pins one enabled Session profile for every request in the runtime, child flows and later **Run selected** included. The destination is limited to the first request's origin; add others in **⋯ › Options… > Extra origins** (exact origins, comma-separated). |
| **no session** | Session Handler is not applied. Variables and retained inject rules still apply, and any literal `Cookie`/`Authorization` in the template is still sent: delete it to test anonymously. |

- **Rule tool** (default `REPEATER`): the tool type Session Handler rule filters see for manual sends. It does not send anything to the Repeater tab. Choose `PROXY`, `SCANNER` or `INTRUDER` to match other filters.
- Changing an actor's session or the **Rule tool** clears the runtime so you do not send one actor's values with another actor's session. To do that on purpose (IDOR testing), tick **Keep variables when changing session** first. The session binding is still cleared.
- Pinned modes (**ask once**, a profile name) need injection rules that overwrite and can be reapplied safely: Header, Cookie, Query, Form, JSON, Raw Body Replace. Regex and Raw Body Append cannot be used for pinned session injection.
- A pinned runtime stops when the session expires, the profile/actor/provider is disabled, a login/refresh replaces the session, or its state is edited by hand. Running again keeps the old session: use **Reset this actor** or **Reset runtime**, then rerun the steps that fetch per-session data. A token that a response rolls within the same login (provider **Live extract**) does not stop it, nor does a keep-alive that only extends the TTL.
- Session Handler response extraction can update the profile's shared state like normal traffic. Manual flow variables are separate and are not synced from `auth.*` automatically: load the Auth profile or extract the key you need.
- **CSRF tokens**: when the actor's Auth Provider has **Keep CSRF tokens fresh** on, run the step that loads the page first, then the step that posts; no extractor is needed. A page opened in live traffic with the same Session profile counts too. The token is filled in after the variables and retained inject rules and before the session, so it also replaces a value from the **Variables** table. The step's response has the header `X-Corestra-Csrf` when a token was replaced, kept or not known. To send a wrong token, add `X-Corestra-Csrf: keep` to the request, or edit the token in the **Request** or **Body** tab at a [breakpoint](#breakpoints-and-swapping-values-between-actors); an edit in the **Variables** tab is still replaced. Not applied with **no session**. See [CSRF tokens](Session-Handler#csrf-tokens).

## Multiple actors (lanes)

The toolbar has one chip per actor, after the run buttons: a colour dot, the name, the session (**default**, **ask once**, **no session** or a Session profile name) and, after a run, a summary such as `3✓ 1✗` (`2/5` while running; red when a request failed, green when all are done). The selected chip has a bold name and an orange bar along its bottom edge. Chips wrap when there are many. A flow with one actor runs exactly as before.

1. Click **＋** to add an actor (up to 8). With several unused Auth Profiles it opens a menu: the Auth Profiles, then each provider's **Anonymous - <provider>** profile (sends the request with the auth removed), then **Actor without Auth Profile**. The actor is named after its Auth Profile (otherwise A1, A2…) and uses its linked Session profile. On an untouched flow (only the default A1, never run) the first **＋** replaces A1. When the linked Session profile is disabled, Corestra asks **Enable & use** or **Add, strip captured identity**, because an actor without its own session would send the capturer's cookies.
2. Double-click a chip (or Enter, or right-click → **Edit actor…**) to set name, Auth Profile, Data Profile, session and **Strip captured identity** (removes the captured Authorization header, token query parameters, session-like cookies and [platform login cookies](Session-Handler#strip-captured-identity) before the actor's session is applied; CSRF and other cookies stay, and so does a body token this run obtained itself). Each actor needs its own session: two actors cannot both use default/ask once, or the same Session profile (also counting [bound sessions](Session-Handler)). A new actor whose session would clash starts with **no session** and strips the captured identity until you choose.
3. Right-click a chip: **Duplicate actor**, **Reset this actor** (clears only that actor's runtime). **×** on the chip or Delete removes the actor (**⋯ › Undo** brings it back with its variables, session and responses). **Reset runtime…** in the **⋯** menu clears every actor.
4. With two or more actors the **Run all ▾** menu also offers **All actors · one by one**, **All actors · in parallel**, **Selected actor only**. Each actor runs the whole chosen range; Stop cancels all of them.
5. Click a chip to see that actor's variables; **Response of** switches the response shown; request rows (tint, state, HTTP status) always follow the **selected actor** and change when you click another chip; under each request a row of pills shows every actor (colour, name when it fits, HTTP status, or `✗` failed / `…` running / `—` not run; the selected actor's pill is emphasised; hover for details; with 4+ actors the pills use two lines, and if they still do not fit they drop names, then fold the rest into `+N`); the dot of a flow in the Flows pane shows the worst actor; the Flow Log has an actor filter.
6. **Copy variables to ▾** copies data variables to another actor, never `credentials.*` / `auth.*`.
7. Right-click a request → **Test as the other actors** (or a Compare cell → **Test this step as the other actors**): lends the selected actor's data variables to every other actor for that send only, runs that request for all actors and opens Compare. Afterwards every actor has its own variables again (v0.56.0).

Quick IDOR check: run actor Alice to create or fetch an `orderId`, right-click the request that reads the order → **Test as the other actors**, then read Compare. Corestra never decides whether something is a vulnerability; you do.

Two actors sharing one TOTP secret wait for each other's fresh code (about 30 s).

### Breakpoints and swapping values between actors

1. Click the small dot left of a request (or right-click → **Toggle breakpoint**, or **F9**) to pause **before** that request. Breakpoints live only while Burp runs; **Clear all breakpoints** removes them.
2. Run as usual. At a breakpoint every actor pauses and a dialog shows the variables the next request uses (filters: used only, with/without `auth.*`), one column per actor (with three or more actors, pick the left/right pair in the header).
3. **→** / **←** copies one value to the other actor, **⇄** swaps one value, **⇄ Swap all** swaps every value shown. You can also edit cells directly; changed cells are highlighted; **Undo changes** restores them.
4. **Swap sessions**: the two actors use each other's session for the rest of the run (Bob holding Alice's session while keeping Bob's variables).
5. **Request** tab: the next request of the left/right pair side by side in Burp's HTTP editor (the same pair as the Variables tab; one editor with one actor). It is prepared (variables, inject rules, session) when the tab opens, without sending. Not edited: Continue prepares it again, so TOTP codes, nonces and signatures stay fresh; variable or session changes re-render the tab. Edited by hand (status "● Edited"): Continue sends **exactly that request** for that actor, without applying variables, inject rules or session again (AWS SigV4 rules still re-sign it); a Host header edit does not change where it connects (that is **Target…**). **↺ Re-render** discards the edit. It applies to this send only: the template is unchanged, it is not promoted, and Skip/Stop drop it.
   **Body** tab: only the body of that request, in Burp's raw editor (empty when the request has none; typing adds one). It is the same request as the Request tab: a body edit is a request edit (status "● Edited"), both tabs show the same content, Continue sends exactly that, and Content-Length follows the new body.
   Which tab the dialog opens on: **⋯ › Options… → Breakpoint opens on** — Variables (default), Request, Body, or *Last used* (the tab you had open at the previous pause). It is a user preference for every project.
6. **Keep running** (2+ actors): untick the actors you no longer need. On **Continue** or **Skip step** they stop before this request: they send nothing more in this run and later breakpoints do not show them. They keep the variables and responses they have, and the next Run includes them again. You can still copy a value or take the session of an actor that stops here.
7. **Continue** sends the next request, **Skip step** skips it for every ticked actor, **Stop** ends the run for all actors.

Example: Alice and Bob each create an order up to step 2; a breakpoint on `GET /orders/{{orderId}}`; in the dialog press **⇄** on the `orderId` row, then Continue; each actor reads the other's order and you compare the responses.

With one actor, a breakpoint is just a chance to edit variables before sending. Retries and jumps do not cross a breakpoint. Confirmed swaps are remembered for **Promote to Access Testing**.

### Compare actors and promote to Access Testing

- The **Compare** view (icon rail, right edge, while Manual Testing is shown) shows every actor at once: one row per request, one column per actor (with its last run time). A cell reads `status · size · group`: actors with the same letter got the same status and body (after ignore rules); the **Reference** actor is always A. 3xx cells show the redirect target. For a GraphQL request the step column also names the operation (`POST /graphql · mutation UpdateUser`), and the pair detail says whether the two actors sent the same GraphQL operation (identical/differs).
- **⚑n**: n values of the Reference actor (its variables and identifiers from its own responses) appear in the other actor's response. Values the other actor sent itself (just echoed) are not counted and stay gray in the detail.
- **A\***: equal to A only because an ignore rule left something out. A cell without a response says why, for example `not sent: csrf missing`.
- Click a cell for the Reference ↔ actor detail: summary (status, size, time, field count), JSON diff per field (Changed / Same / Ignored; arrays matched by `id`/`uuid` when present), headers, leaked values and where they are, and whether the two requests' Authorization / session cookie / token parameter **differ or match**, to catch an actor that still carries another actor's session (false positive).
- **Ignore rules…** (per project): built-in volatile fields (`*At`, timestamps, requestId/traceId/nonce, csrf, iat/exp/jti; Date, ETag, Set-Cookie, X-Request-Id, Content-Length) plus your own (JSON key, JSON path, header, body regex), with match counts. Ignored fields are still shown (struck through), they just do not count for grouping.
- Right-click a cell: compare with another actor, send every actor's response for that step to Burp Comparer, ignore a JSON path, promote.
- **Your mark** (— / Vulnerable / OK / Note) and a note are your verdict, saved in the project. **Export summary…** writes Markdown (matrix, marks, notes, leaked values) with raw values. Corestra draws no conclusion.
- To make a check repeatable, right-click the request (or a Compare cell) → **Promote to Access Testing…**:
  1. Choose the expected result per actor (default REVIEW).
  2. Map variables that exist only in Manual Testing (e.g. values you typed) to a Data Profile key or a static value; Create stays disabled until they are mapped.
  3. **Create** adds a disabled Flow Target that renders the manual flow's `{{var}}` at send time, plus one disabled matrix row per actor with an Auth Profile. Actors without one are left out with the reason. Swaps confirmed at breakpoints become overrides; the request's mark and note are added to the row name. Nothing is sent.
- `{{pkce.*}}` is not generated in Access runs, so it shows up as a variable to map. See [Access Testing Flow Targets](Access-Testing-Flow-Targets).

### Watch on manual sends

The [Watch](Watch) view (icon rail, `Ctrl+Alt+W`) → **Console** runs your Watch definitions around a manual request:

- Tick **Run on manual sends** (off by default, not saved). The first enabled Watch whose scope matches probes BEFORE, the request is sent, then it probes AFTER.
- **Probe as**: the sending actor's own headers, or the headers of the latest request the owner actor sent to the same origin. So when Bob acts on Alice's data, the probe reads the state with Alice's rights.
- Results appear in the Console with the source `Manual · <actor>`; PASS/FAIL only comes from the expectation you wrote in the Watch. A probe error becomes a note and does not block the request.
- AFTER waits for the Watch's settle time, so Stop takes effect after the probe finishes.

## Inject rules after copying

When you copy from Flowise, safe inject rules become part of the request text:

| Flowise inject rule | Becomes in the manual request |
| --- | --- |
| Header `Authorization`, template `Bearer {{token}}` | `Authorization: Bearer {{token}}` |
| Cookie `token` from variable `token` | `Cookie: token={{token}}` |
| Query/Form `id` from variable `objectId` | `id={{objectId\|urlEncode}}` |
| JSON path `token` from variable `token` | `"token":"{{token\|jsonEscape}}"` |
| Raw Body Replace from variable `payload` | `{{payload}}` in the body |
| Static value (no send-time-only transform) | applied to the copy immediately |
| Static value with a send-time-only transform such as `totp` | `{{static.<rule>\|chain}}` plus a `static.<rule>` default variable in **⚙ Flow settings** |

Transforms on VARIABLE values are kept in the placeholder when they can be expressed. Unrelated query text stays as it was. A static value whose chain has a send-time-only transform (`totp`, also inside a transform group) is not applied at copy time, so the TOTP code is computed at each send; a name clash with an existing default variable gets `_2`, `_3`… Static chains whose arguments contain placeholders (for example `hmac:sha256:{{runtime.uuid}}`) stay in **Rules** to run at send time. After the copy, the dialog lists the static rules written into the request, the `static.*` defaults created and the rules retained in **Rules**.

Regex replacements, interactive input, templates with complex transforms and other mutations that cannot be converted safely stay as **retained** rules in the **Rules** tab; so do the rules after them, to keep the order. A dialog lists them after the copy. Retained rules run **after** the template and can overwrite what you typed.

To pause retained rules, untick **Apply inject rules for this request** in the **Rules** tab; tick it again to run the rules whose **Enabled** is on. The checkbox does not change individual Enabled flags, does not stop inline templates, extractors or session injection, is saved per request in the manual flow (duplicate, export/import and reopen included), and is locked during a run. New requests and older projects default to applying inject rules. An unticked request also skips the flow's shared inject rules.

## Shared rules and default variables

Select the pinned **⚙ Flow settings** row at the top of the request list to set, for the whole manual flow, inject and extract rules that apply to every request and default variables for every run. It works exactly as in Flowise; see [Flow settings](Flowise-Flows-and-Steps#flow-settings-shared-rules-and-default-variables). A request's own rule with the same target and selector (or extractor of the same variable) wins over the shared one.

Adding or editing a rule (in a request's **Rules** tab or in **⚙ Flow settings**) opens the inline rule page, as in Flowise; see [The rule editor page](Flowise-Extract-and-Inject#the-rule-editor-page). Leaving the **Rules** tab with unsaved changes asks **Save**, **Discard** or **Keep editing**.

## Copy rules between requests

In the **Rules** tab, select one or more rules and right-click > **Copy rule(s) to steps…** to copy them to other requests of the flow, or use **Ctrl+Alt+C** / **Ctrl+V** to copy and paste them as JSON through the clipboard (also on the request list: **Copy all rules of step** / **Paste rules**). The request editor is saved first. Details: [Copy rules](Flowise-Extract-and-Inject#copy-rules-to-other-steps-or-through-the-clipboard).

## Suggest extractors from a response

Available in both Flowise and Manual Testing:

1. Select a request with a response displayed (run it first in Manual Testing).
2. In the **Rules** tab, click **Auto extract** (or right-click the extract table, **Auto-extract from response…**). Only the response is analysed; nothing is sent.
3. The **Auto extract — response only** dialog lists cookies (one per `Set-Cookie`), headers, status code, JSON values and text body. Cache, CDN and browser-policy headers are hidden.
4. Tick **Use** on the fields you want, check **Sample value**, rename the variable. **Select all** / **Clear selection** help.
5. **Apply selected** creates normal extract rules for that request.

Nested JSON uses selectors like `pointer:/data/items/0/id`. Sources that already have a rule are skipped. With several headers of the same name, the first value is shown; with several cookies, the last `Set-Cookie` that is not deleted, as at run time. Analysis is limited to 500 suggestions, 2,000 JSON nodes, depth 32 and 1 Mi characters of JSON. Details on selectors: [Flowise Extract and Inject](Flowise-Extract-and-Inject).

## Binary responses

Binary response bodies are extracted from the original bytes. Keep a rule like **Response > Raw body > base64Encode** into `image`, then use it in a later request:

```json
{"image":"data:image/png;base64,{{image}}"}
```

Do not convert a binary response with `bodyToString` before base64. See [Flowise Values and Transforms](Flowise-Values-and-Transforms).

## Limits and gotchas

- Saved in the Burp project (separately from Flowise flows) and in project export/import: manual flows, request templates, rules, step order, send-mode overrides, the inject-rule checkbox and **⚙ Flow settings** (shared rules, excluded steps, default variables).
- Also saved in the project: actors (name, Auth/Data profile and session IDs), Compare marks and notes, Compare ignore rules.
- Runtime only (lost on reload): variables, session binding, run progress, rendered requests, breakpoints and Flow Log.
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
