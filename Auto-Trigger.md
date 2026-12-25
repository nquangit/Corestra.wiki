**English** · [Tiếng Việt](VI-Auto-Trigger)

# Auto Trigger

Auto Trigger runs a flow around live Burp traffic. When a request from Repeater, Proxy, Scanner, Intruder or another tool matches a step's trigger, Corestra first runs the steps before it, injects their values into the live request, lets Burp send it, then extracts from the live response and runs the steps after it. Use it to scan or replay a request that needs a fresh token, processor ID or CSRF value obtained by earlier requests.

## Before you start

- Build and test the flow by hand first ([Flows and Steps](Flowise-Flows-and-Steps), [Extract and Inject](Flowise-Extract-and-Inject)). If **► Run Flow** does not work, Auto Trigger will not either.
- The flow must be enabled (flow tab menu **Enable**), and so must the step.

## How a triggered run works

For each live request, Corestra scans enabled flows and their enabled steps in order; the first step whose trigger matches wins (one match per request).

1. **Check inputs.** Every variable the executed steps need must come from the selected profiles or an earlier extractor. Otherwise the live request is [stopped](#when-a-request-is-stopped).
2. **Prerequisites.** Steps before the matched step run from their stored templates, with their own inject, extract and condition/action rules.
3. **Live request.** REQUEST-side extract rules of the matched step read the live request, then its inject rules are applied to it (required mode: a rule that cannot be applied stops the request). Burp sends the result; the original live payload is kept everywhere no rule writes.
4. **Live response.** RESPONSE-side extract rules of the matched step read the real response.
5. **Downstream.** Steps after the matched step, up to the chosen scope, run in the background with all those variables.

Each live request gets its own isolated context. Concurrent Scanner payloads never share tokens or responses, even when responses arrive out of order. Extracted values never update shared Auth or Data Profiles.

## Enable a trigger

1. In **Flowise**, select the step that the live request should replace.
2. Open its **Trigger** view on the icon rail. The form shows directly; its header reads **Auto trigger On/Off** with a one-line summary and warning pills (for example *Matches every request from the selected tools* when it has no match rules).
3. Tick **Enable auto-trigger for this step**. If the step has no match rules yet, exact **Method**, **Host** and **Path** rules are added from its request (a toast says how many).
4. In **When**, under **Tools**, tick the tools whose requests may trigger: **Proxy**, **Repeater**, **Scanner**, **Intruder**, **Target**, **Logger**, **Extensions**.
5. In **What runs** choose:
   - **Up to this step**: prerequisites and the live request only.
   - **Up to step…** a later step (downstream stops there).
   - **Full flow**: every step after the live request too.
6. Optional, in **As whom**: choose **Auth Profile:** and **Data Profile:** inputs, then **Check inputs…** (see below).
7. Review the match rules (next section). Settings save as you change them; the step shows the **Trigger** badge.
8. Send a matching request from the chosen tool and check **Flow Log** (with **All flows (incl. child flows)**) for the prerequisite and downstream exchanges.

A captured step already has a disabled trigger with exact Method, Host and Path rules of the captured request (shown as `Host is app.example.com`, `Path is /api/transfer`). **↻ From request** adds whichever of them is missing.

## Match rules

Right-click the match rule list > **Add match rule** (double-click edits; **Duplicate**, **Remove** (Delete), **Clear all**). The rule opens in a card right under the list: **Apply** (Enter) or **Cancel** (Esc). **Match on:** one part of the request:

| Match on | Reads | Notes |
| --- | --- | --- |
| **Method** | HTTP method | Tick **GET**, **POST**, **PUT**, **PATCH**, **DELETE**, **HEAD**, **OPTIONS**, or type **Or custom regex:**. |
| **Host** | Host name | |
| **Path** | Path without query | |
| **Query string** | Raw query, no `?` | |
| **URL (path + query)** | Path plus `?query` | |
| **Header** | Value of **Header name:** | Empty pattern = header present. |
| **Cookie** | Value of **Cookie name:** | Empty pattern = cookie present; a missing cookie never matches. |
| **Parameter (query or form)** | Value of **Parameter name:** | Query or URL-encoded form field. Same presence rule. |
| **Content-Type** | `Content-Type` header | |
| **Body** | Request body | |
| **JSON body (JSONPath)** | Values **JSON path:** selects in a JSON body | e.g. `$.user.role`, `$..id`, `$.items[?(@.type=='admin')]`. The regex runs on each selected value; any match counts. Empty pattern = path exists; a non-JSON body never matches. |
| **GraphQL operation** | Each operation of a GraphQL request (JSON body, batch array, `application/graphql` or a GET `?query=`) | Written `mutation UpdateUser` (anonymous: `query user,viewer`; persisted query: `operation Name`). Empty pattern = any GraphQL request; a batch matches when one operation matches. See [GraphQL and WebSocket](GraphQL-and-WebSocket). |

- **Pattern (regex):** is a Java regex searched anywhere in the value; anchor exact values with `^...$`. Invalid regexes are rejected in the editor.
- **NOT (match when this does not match)** inverts the rule, for example `NOT Path ~ ^/logout`.
- **Ignore case** makes the regex case-insensitive.
- **Requests must match:** **All rules** (default) or **Any rule**. With no rules, every request from the selected tools matches (the header warns about it).

## Supply profile inputs

The **Auth Profile:** and **Data Profile:** selectors in the **Trigger** view's **As whom** section are optional sources of variables for this trigger only:

| Selection | Supplies |
| --- | --- |
| **Auth Profile = Alice** | `credentials.*` and unexpired auth state as `auth.*`, `auth.header.*`, `auth.cookie.*` (plus unprefixed aliases such as `username` for older login flows) |
| **Auth Profile = Same user as the session** | The same, from the user the live request's session belongs to; found again on every run |
| **Data Profile = Account A** | `data.*` |
| **None** | Nothing from that profile type |

Choosing an Auth Profile only reads its data. It does not log in, does not apply Auth Provider injection rules and does not change the Session Handler. Expired auth state is left out (credentials are still supplied, so a login step can run). A Data Profile owned by Bob does not select Bob's credentials; pairing Alice with Bob's data is a valid cross-access test.

**Same user as the session** is offered once **Use the session of the triggering request for the whole run** is on, and is preselected if you had not picked a profile. With **Session from** = the Session profile, it is the Auth Profile linked to that Session profile. With **Own cookies/headers**, it is the only enabled Auth Profile of that provider whose stored values equal those in the request (for example the same token). If no user or several users fit, Corestra does not guess: the flow still runs unless it needs a profile value such as `credentials.pin`. Pick a fixed profile for cross-user tests. Existing triggers keep their choice.

**Check inputs…** opens **Auto-trigger input check**: each **Step**, **Variable** and **Source / status** (`Selected profile`, an extractor, or `Missing / blank`). No values are displayed. The status line under the selectors summarises missing inputs.

What stops the live request:

- A required key is missing or blank, and no earlier extractor provides it.
- A selected profile was deleted or disabled.
- An enabled inject rule cannot be applied (for example invalid JSON body).
- An extractor that should have produced a value did not, by the time the step that needs it runs.

### When a request is stopped

Nothing is sent to the server for the live request. Repeater, Proxy, Intruder and other tools show a `503` written by Corestra (header `X-Corestra-Blocked`) with the flow, the step and the detailed reason, for example the missing keys or the prerequisite that failed. Scanner and other extensions get a dropped request instead, so they never take that text for a server response.

**None** never means "use the value in the captured request". Fields with no inject rule keep their live value; fields with an enabled rule are never sent stale. Disabled rules and steps outside the scope need no input.

A prerequisite step whose `X-Corestra-User` header names a user without a usable session also stops the live request: see [Choosing a session](Choosing-a-Session#the-x-corestra-user-marker-header).

## Keep Scanner payloads: Target inject rules

If Scanner fuzzes `accountId` while the matched step injects `data.accountId`, the injection would overwrite every payload.

1. In the **Trigger** view, click **Target inject rules…** (dialog **Auto-trigger target inject rules**).
2. Untick **Apply on live target** for the `accountId` rule; keep the token and processor-ID rules ticked.
3. Confirm.

This only affects the live request of this trigger. The saved rule stays enabled for **Run Flow**, Auth Provider, prerequisites and downstream steps. If you later delete an excluded rule, the trigger reports a stale reference; reopen the dialog and confirm to clean it up.

## Bind the triggering session to the whole run

When a Repeater request carries `X-User: user-x`, the Session Handler picks Session Profile X for it, but the flow's stored steps do not carry that header. To make every step use X:

1. Configure Session Profiles X and Y (linked to Auth Profiles, scoped by the header) and run authentication once; see [Session Handler](Session-Handler) and [Choosing a Session](Choosing-a-Session).
2. In the **Trigger** view (**As whom**), tick **Use the session of the triggering request for the whole run**.
3. Leave **Where** empty unless steps call other origins. Enter exact origins (scheme, host, port), for example `https://api.example.test, https://files.example.test:8443`, and press **Enter**. No wildcards, paths or credentials.
4. Send from Repeater with `X-User: user-x`; the next run with `user-y` uses Y. Child flows started by `TRIGGER_FLOW` inherit the binding.

No Session profile for that request? Set **Session from** to **Own cookies/headers · (Auth Provider name)**: the provider's enabled Header, Cookie and Query injection rules say where the session sits in the live request. The values are read before the first step and pinned on every step, and placeholders such as `Bearer {{auth.accessToken}}` also become variables for the flow. A missing or differently shaped field stops the request, and the Log names every one. Body, Path, AWS SigV4 and TOTP rules cannot be read back, so they stop it too.

**Without the binding** (v0.56.0): when an inject rule of the step would replace a field the request's session put there (for example the `Authorization` of another login), the request is stopped with the reason instead of leaving as another user. Turn the binding on to run the whole flow as that user, or turn on **Let this step's rules replace that session** when the other sign-in is intended (the Log then names the replaced fields). A trigger with a chosen Auth Profile is not checked, and tokens that belong to one request (CSRF, nonce) do not count.

How it behaves:

- Ordinary inject rules run first; the bound session's injection is applied last, so stale tokens in templates cannot win. Session injection uses the original tool (for example REPEATER) for its tool filter.
- Only the triggering request's origin plus the extra origins may receive the session; other destinations stop the run.
- Session rules must be `OVERWRITE` with a resolvable, non-empty value, and must use Header, Cookie, Query Parameter, Form Field, JSON Path or Raw Body Replace targets. Regex replacement and Raw Body Append rules are refused for binding.
- Before each request Corestra checks that the profile is still enabled, unexpired and on the same login. A login or refresh during the run invalidates it and the run stops; a token rolled by a response within that login (provider **Live extract**) or a keep-alive that only extends TTL does not.
- Failures stop the run (even with retry actions) and are logged as `Trigger stopped` / `Auto-trigger stopped` with `[SESSION_BINDING_ABORTED]`.
- The binding injects authentication only. Variables such as `auth.*`, `credentials.*` or `data.*` used by inject rules still need a profile input or an extractor.

## Trigger from other extensions

1. Tick **Extensions** in **Tools** (also **Scanner** if Burp reports that extension's traffic as Scanner).
2. Keep match rules specific. For a JSON `POST` target add **Method** `^POST$`, because tools such as Param Miner send variants with other methods and bodies.
3. With session binding, the Session Handler injection rules must allow the `EXTENSIONS` tool.

Burp reports only the tool type `EXTENSIONS`, not which extension, so the checkbox covers all of them; narrow with match rules. Corestra's own sends (flows, logins, Access Testing, Manual Testing) never trigger, whichever transport they use. Some legacy extensions show a dropped request as an empty response and may log their own error.

## Show prerequisite and downstream responses in the live response

In the step's **Trigger** view, section **Live response**, tick **Add the output of these steps to the live response**, pick **Raw responses**, **Summaries** or **Extracted variables** (optionally limited to some **Variables**), and tick the steps to include; the list holds only the steps this trigger runs ("k of N steps included"; the first enable ticks them all). Each trigger has its own setting, so several triggers in one flow can aggregate differently. The live response body that Burp displays is then replaced by the included responses in step order. If an included step is downstream, Burp waits for them (up to 60 seconds); on timeout or failure a `[Corestra] ...` line is appended to what completed. See [Flows and Steps](Flowise-Flows-and-Steps).

## Worked example: scan step 3 of a 4-step flow

Flow `Transfer - Create` on `app.example.com`:

```text
1. POST /api/login        inject credentials.username/password, extract token
2. GET  /api/transfer/new inject auth.token, extract processorId
3. POST /api/transfer     inject auth.token, processorId, data.accountId   <- scan this
4. GET  /api/transfer/last checks the result of step 3
```

1. Select step 3 > **Trigger** view > **Enable auto-trigger for this step** (adds `Method is POST`, `Host is app.example.com`, `Path is /api/transfer`).
2. **Tools:** **Repeater** and **Scanner** only.
3. **What runs:** **Full flow** (step 4 needs step 3's response).
4. **Auth Profile:** Alice; **Data Profile:** Account A (only because step 3 uses `data.accountId`).
5. **Check inputs…**: everything resolves; `processorId` shows its extractor as the source.
6. Match rules: keep the generated ones.
7. **Target inject rules…**: untick `accountId` so Scanner payloads survive.
8. Send step 3 to Repeater and send it; then start an active scan on it.

Output `token` from step 1 is usable as `token` or `auth.token` in later steps (triggered runs alias unscoped outputs under `auth.`; keys already scoped as `data.*` and similar are left alone).

## Limits and gotchas

- One trigger per live request: the first matching step in the first enabled flow wins. Make match rules specific when several flows watch the same host.
- Generated rules are exact (`^\Q…\E$`), so `/api/users` does not match `/api/users/5`. Edit the Path rule (for example `^/api/users(/|$)`) to match more.
- Clearing every **Tools** chip means the trigger never fires. **Extensions** must always be ticked explicitly.
- Condition/action rules of the matched step do not run on the live request, and Corestra never re-sends the live request; a connection error on it is handled by Burp. Prerequisites and downstream steps do get retries. For live retries see [Global Retry](Global-Retry).
- When a prerequisite has a retry action, prerequisite runs of that flow are serialised: other payloads wait during Sleep and retry. This slows scans but avoids hammering a rate-limited endpoint.
- A failure before the live request [stops it](#when-a-request-is-stopped). Prerequisites already sent are not undone. After the live request, a failure stops only downstream steps.
- Downstream steps wait for the live response for at most 5 minutes; after that the pending run is discarded.
- Errors appear in the Corestra [Log](Log) tab (area **Auto Trigger**) as `Auto-trigger stopped [flow / step] [messageId=N]: reason`, naming the missing keys and the producing step. Injection errors describe the body shape (method, Content-Type, size), never its content.
- Profile selections store only IDs. A flow exported alone does not carry profiles; reselect them after import. Projects without bindings open with **None**.

## See also

- [Flows and Steps](Flowise-Flows-and-Steps)
- [Extract and Inject](Flowise-Extract-and-Inject)
- [Conditions and Errors](Flowise-Conditions-and-Errors)
- [Session Handler](Session-Handler)
- [Choosing a Session](Choosing-a-Session)
- [Global Retry](Global-Retry)
- [Watch](Watch)
