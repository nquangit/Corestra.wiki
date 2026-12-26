**English** · [Tiếng Việt](VI-Troubleshooting)

# Troubleshooting

Symptom-to-fix tables for every Corestra feature. Start with the Corestra **Errors** tab (or Burp's extension log), find your symptom in the section for the feature, then follow the link for the full setup.

## Start with the Errors tab

Open **Corestra > Errors**. It collects runtime errors from every feature in one table: failed Flowise, Manual Testing and auth/setup runs, stopped Auto Trigger requests, Session Handler problems, Global Retry resend failures, Watch probe errors, refused hotkeys and saved data that could not be read. Filter by **Area** or **Search**, then select a row to read the full message. Messages name flows, steps, profiles and providers, never internal IDs. See [Log](Log).

The same messages still go to Burp's extension log, which also holds load failures.

## Read the extension log

1. In Burp open **Extensions > Installed** and select **Corestra**.
2. The lower pane has two tabs:
   - **Output**: the version line printed on load (`Corestra 0.3.3`, or `Corestra dev` for a local build) and the update notice.
   - **Errors**: everything Corestra reports while it works on live traffic, plus load failures (Java stack traces). This is Burp's error output, not the Corestra **Errors** tab.
3. Messages to look for in **Errors**:

| Message starts with | Source | Meaning |
|---|---|---|
| `Corestra stopped request:` | Session Handler | A live request was dropped instead of being sent with the wrong or missing session. The rest of the line gives the reason. |
| `Corestra:` | Session Handler | Other Session Handler diagnostics, such as re-login results. |
| `Auto-trigger stopped [flow / step] [messageId=...]:` | Auto Trigger | A trigger did not complete; the live request may have been dropped. |
| `[Corestra] Trigger stopped:` / `[SESSION_BINDING_ABORTED]` | Auto Trigger with a bound session | The pinned session was missing, changed, or the destination was not allowed. |
| `Corestra retry [profile]:` | Global Retry | What a retry rule did: which rule matched, whether the response was replaced. |
| `Corestra: Burp did not register hotkey ...` / `Corestra: could not register hotkey ...` | Hotkeys | Burp refused a hotkey, usually a clash with another shortcut. |

Flow runs started from the UI report their result on the Flowise toolbar (click a failed run's status to select the failed step), on the step rows and in the **Flow Log**, not in the extension log; a failed run is also listed in the Corestra **Errors** tab. Use **Last run** above the response editor to see the last response of a step without leaving the editor. A long error summary is truncated in the panel; hover over it to see the complete text.

## Install, hotkeys and UI

| Symptom | Likely cause | Fix |
|---|---|---|
| Burp refuses to load the JAR | Wrong file or old Java | Load `Corestra.jar` from a release or `target/corestra-0.1.0-SNAPSHOT-all.jar` (the `-all` shaded JAR). Build with Java 21. Use a recent Burp release. |
| Extension loads but no **Corestra** tab | Exception during start-up | Read **Errors**; report the stack trace. |
| No update banner although a new version exists | Update check is off (default) or GitHub unreachable | Tick **Project > Check for Corestra updates on startup** and reload the extension. The check sends one request and never retries. |
| A hotkey does nothing | Field empty (disabled), Burp refused the combo, or Ctrl+Alt acts as AltGr on your keyboard layout | Check **Project > Hotkeys:** and **Errors**; pick another combination and click **Apply**. |
| Toast `Corestra: select a request first` | No request selected when pressing **Ctrl+Alt+F** / **Ctrl+Alt+J** | Select one or more requests, then press the hotkey. |
| Toast `Corestra: focus an editable request editor (e.g. Repeater)` or `Corestra: this editor is read-only` | **Ctrl+Alt+H** / **Ctrl+Alt+S** only work in an editable request editor | Click inside a Repeater request first. |
| Toast `Corestra: no session headers configured...` | No session-selection header is available | Enable **Send with session**, or give a Session profile a HEADER scope condition with a literal value such as `^Alice$`. See [Choosing a Session](Choosing-a-Session). |
| Toast `Corestra: no Session Handler profiles yet` | **Select session** has nothing to offer | Create a Session Handler profile first. |
| All flows (or profiles) are gone after opening a project | The stored document could not be read; Corestra moved it to a recovery copy and started empty instead of overwriting it | Do not click **Clean Burp Project Data** (it deletes the recovery copy). Restore from your last project export, keep a copy of the Burp project file and report the issue. **Danger Zone** size still counts the recovery copy. |

## Flowise flows

| Symptom | Likely cause | Fix |
|---|---|---|
| Inject rule skipped, request sent with the old value | Variable not produced: extractor disabled, name differs, or you ran one step only | Compare **Target variable** of the extract rule with the inject rule key. **Run Step** does not run earlier steps; supply the value in **Run Context…** or run the whole flow. |
| Extractor finds nothing | Wrong **Source side**, regex searches the wrong part, wrong JSON selector | Use **Test extraction** / **Test regex** on the captured message. For regex choose BODY, HEADERS or FULL_MESSAGE. Press **Ctrl+Space** in **Selector** to pick a real JSON path. |
| Header becomes `Bearer Bearer ...` | Token already contains the prefix and the template adds it again | Remove the prefix from the template, or add the `stripPrefix:Bearer ` transform on extraction. |
| Retry on timeout never happens | Condition checks the HTTP status, but a timeout has no response | Use `FAILURE_TYPE IN TIMEOUT,CONNECTION_ERROR,CONNECTION_REFUSED,NO_RESPONSE,TRANSPORT_ERROR` or `EXECUTION_FAILURE EQUALS true`. `RESPONSE_STATUS EQUALS 0` never matches. Combine with a 403/429 condition using **Match = ANY**. |
| Retry or sleep ignored in Manual Testing | **Run selected** does not run If/Then rules | Use **Run from here** or **Run all**. |
| Flow stops before sending despite a retry rule | Missing required input, cancellation and session-binding errors stop the flow before conditions are evaluated | Fix the input or session; retry cannot bypass these checks. |
| Flow keeps failing after retries | Retry limit reached (0 to 10, default 1) | The log names the last HTTP status or failure type; check whether the endpoint really recovers. |

Details: [Flowise: Extract and Inject](Flowise-Extract-and-Inject), [Flowise: Conditions and Errors](Flowise-Conditions-and-Errors).

## Proxy Pipeline send mode

| Symptom | Likely cause | Fix |
|---|---|---|
| Every Corestra send fails with connection refused | No Burp Proxy listener at **Project > Proxy host:** / **Port:** | Start the listener or correct the host/port (default `127.0.0.1:8080`). |
| `proxy CONNECT failed with status ...` or `invalid proxy CONNECT status` | Listener reached, but the HTTPS tunnel was refused (upstream proxy, listener settings) | Check Burp's listener and upstream proxy settings. |
| `TLS handshake after proxy CONNECT failed` | TLS through Burp failed after the tunnel opened | Check the target's TLS and Burp's TLS settings; try **Standard** for that step via **Send via**. |
| Timeouts only in Proxy Pipeline | 10 s connect / 30 s read limits | Check the listener is not paused by Intercept; use **Standard** for slow endpoints. |

See [Project Settings and Hotkeys](Project-Settings-and-Hotkeys).

## Authentication and Auth Providers

| Symptom | Likely cause | Fix |
|---|---|---|
| No flows in the Auth Provider flow dropdowns | Flow not created yet, or provider points at a deleted flow | Create the flow in Flowise first, then reopen the provider editor; a deleted flow shows as a missing option you can replace. |
| A new Auth Provider without a login flow cannot be saved | The login flow is required unless **Fallback** is **Manual only** | Set **Flows > Fallback** to **Manual only** and leave **Failure & retry** at **No retry**, or select a login flow. |
| Login runs before every request | No expiry extracted and Auth State TTL is `0` | Extract the expiry or set a TTL. |
| Alice sends Bob's token | Wrong Auth Profile on the row, shared credentials, or a token hardcoded in the template | Check the profile choice, separate credentials per profile, replace literals with `{{auth.*}}`. |
| Cookie is not injected | COOKIE target selector must be the cookie name; the `auth.*` key does not exist after login | Check the selector and the provider's extracted keys. |
| Refresh succeeds but the target still returns 401 | Refresh flow does not extract the new token, or injection uses another key | Make the refresh flow extract into the same key the injection rule reads. |
| A 403 triggers re-login | A failure rule matches 403 | Remove 403 from failure rules when 403 is a real authorization denial. |
| Auth retry never happens | Manual provider, failure rules do not match, or login/refresh flow missing or disabled | Use a non-manual provider, match the real failure response, select and enable the flows. |
| Login reported successful but the session is not logged in | Success rule only checks status 200 | Use a stable marker of the logged-in page, or a validate flow. |

Details: [Authentication](Authentication), [Auth Recipes](Auth-Recipes).

## Session Handler

| Symptom | Likely cause | Fix |
|---|---|---|
| Nothing is injected into live traffic | Profile disabled (profiles created with a new Auth Profile start disabled), scope does not match, or the tool type is not allowed | Enable the profile, check the scope summary, check the rule's tools. |
| A new scope rule never matches | New rules start with HOST regex `(?!)`, which matches nothing | Edit the HOST condition of the rule. |
| Scope edits have no effect | They are not saved: the bar at the bottom of Session Handler says live traffic still uses the saved version | Click **Save** (Ctrl+S); it marks an invalid regex or a HEADER without selector. |
| Custom scope table ignored | Profile uses **BURP_TARGET_SCOPE** mode | Switch to custom scope, or add the host to Burp's target scope. |
| Wrong actor's session injected | Several profiles match; the first one wins. **General** can also match | Narrow scopes, check profile order and the General profile; choose the actor per request ([Choosing a Session](Choosing-a-Session)). |
| No re-login when the app returns 401 | No "session lost" condition configured | Linked: enable provider failure rules and a Target Retry Policy. Standalone: set **Re-login on status** / **Re-login if body contains**. |
| Re-login stops for a while | Failed logins back off (30 s up to 5 min); after 5 in a row automatic login is paused | Fix the login flow; read the pill in the **Sessions** view, then **Retry now**. |
| Burp gets `503` with `Corestra: session '…' not ready` | The session cannot be used (login failing, backing off with an expired session, an injection rule without value) and the policy is **Corestra response** | Fix the login (see the Log), or set **When the session is not ready** to **Drop** / **Send anyway** on the provider's **Live traffic** page. |
| Burp gets `503` `no session for X-Corestra-User: …`, or a Flowise or Manual Testing run fails with it | The named user's profile is off, does not take that tool, or does not exist; a named user never falls back to General | Enable the profile (the **Sessions** view offers **Enable**), widen its **Requests from**, or fix or remove the header. |
| Not sure which profile handled a request | Several profiles, binds, PwnFox colours | Open **Sessions › Why this session**: reason, rules applied and not applied, the request as sent. |
| PwnFox container gets no session on some sites | The colour only applies in Burp's target scope or on the profile's own non-header conditions | Add the host to Burp's target scope or to the profile's scope. |
| Request replayed twice | Re-login resends the failed request once | Use `NO_RETRY` (linked) or clear **Resend the failed request once** (standalone) for non-idempotent operations. |
| CSRF token refused although **Keep CSRF tokens fresh** is on | No token received on that host since the last login, the field name is not in **Token fields**, or a one-time token was already sent | Read the Log or **Sessions › Why this session**, add the name, reopen the page with this session, then send. See [CSRF tokens](Session-Handler#csrf-tokens). |
| Your own value in a CSRF field, or an Intruder payload, is not what gets sent | **Keep CSRF tokens fresh** replaces it with a valid token; the response then has `X-Corestra-Csrf: replaced …` | Add the request header `X-Corestra-Csrf: keep`. See [Send your own CSRF value](Session-Handler#send-your-own-csrf-value). |
| Requests stop with a message to take the session again | A JWT in a session that no flow can renew has passed its `exp` | Log in with the browser and [take the session again](Authentication#take-a-session-from-a-browser-request). |
| Scheduled re-auth looks late | Workers busy or backoff after failures | Check **Project > Scheduler Jobs**: **State**, **Next run (estimated)**, **Last result**. |

Details: [Session Handler](Session-Handler).

## Auto Trigger

| Symptom | Likely cause | Fix |
|---|---|---|
| Burp shows the live request as aborted | A prerequisite step failed, or session preparation failed before sending | Read the `Auto-trigger stopped` line in **Errors**. Prerequisite requests already sent are not undone. |
| `[SESSION_BINDING_ABORTED]` | Pinned session missing, changed by login/refresh mid-run, or destination origin not allowed | Start a new run after re-authentication; prefer keep-alive for apps with session-bound page IDs. |
| Live target timed out and nothing retried | Corestra does not resend the live request of Scanner or another extension | Retry happens only for prerequisite and downstream steps. |
| `auth.*` / `credentials.*` / `data.*` missing in a triggered flow | Session binding does not seed these variables | Provide them via the trigger's Auth Profile / Data Profile or an earlier extractor. |

Details: [Auto Trigger](Auto-Trigger).

## Global Retry

| Symptom | Likely cause | Fix |
|---|---|---|
| Timeouts or dropped connections are not retried | No response reaches Burp's response handler | Not supported by Global Retry; use flow conditions for Corestra-sent requests. |
| Scanner reports timing-based false positives | Retry waits add to the response time Scanner measures | Leave SCANNER out of the profile's tools unless you accept this. |
| A POST was executed twice | Retrying non-idempotent methods on `5xx` | Limit the profile's methods, or retry only on `429`. |

Details: [Global Retry](Global-Retry).

## Access Testing

| Symptom | Likely cause | Fix |
|---|---|---|
| Dry Run shows unresolved variables | Misspelled placeholder or scope, profile lacks the key, setup did not produce `scenario.*`, or no cached `auth.*` yet | Check spelling; confirm Auth and Data Profiles provide the keys; run auth live once. Dry Run does not send prerequisites. |
| `data.data.accountId` or `data.accountId` missing | Data Profile key includes the prefix | Name the key `accountId`, without `data.`. |
| URL still has the old ID after changing Data Profile | Request has no `{{data.*}}` placeholder or inject rule | Parameterize the template (Templates > Insights can propose it). |
| Wrong request in the flow is evaluated | Target step of the snapshot | Check the Flow Target's target step; avoid the Last Step shortcut when the target is in the middle. |
| Source flow changed but runs use the old request | Flow Target snapshot is stale | Create a new snapshot and select it in the Matrix row. |
| 401/302 accepted as a correct DENY | Actor's auth was invalid, not denied | Validate the actor's session; expired tokens do not prove authorization. A response that still matches the provider's failure rules is marked `REVIEW` "Actor session invalid". |
| Rows `SKIPPED` with "failed the pre-run check" | The actor could not log in or failed whoami/validate before the plan | Fix the actor's login, or test it with **Check now as** on the provider's **Check > Whoami**. |
| Burp shows "Authentication required" and a run, Shadow replay or re-login stalls | A `401` with `WWW-Authenticate: Basic`/`NTLM`/`Negotiate` makes Burp prompt for platform credentials; the sending thread waits until the prompt is closed | Before replaying as other actors (especially Anonymous), untick **Burp > Settings > Network > HTTP > Platform authentication > Prompt for credentials on platform authentication failure**, or tell the prompt not to ask again for that host. |
| 200 reported as SUSPICIOUS, or unexpected ALLOW/DENY | App returns business denials with HTTP 200 | Configure an Evaluation Profile for the app's deny body; add post-checks for state-changing operations. |
| **Run selected** ran a disabled row | **Enabled** only filters **Start plan** | Do not select rows you do not want to run. |
| Setup DATA_OWNER cannot choose an actor | Data Profile has no Owner Auth Profile | Set the owner on the Data Profile. |
| Imported template looks wrong | Wrong default scheme/host/base path, external `$ref`s, a Postman host variable with no value, an operation server on another host (ignored), unsupported scripts | Review import warnings and fix the defaults. |

Details: [Access Testing Overview](Access-Testing-Overview), [Access Testing: Flow Targets](Access-Testing-Flow-Targets), [Access Testing: Matrix and Results](Access-Testing-Matrix-and-Results).

## Project data and export

| Symptom | Likely cause | Fix |
|---|---|---|
| Imported project cannot log in | The file comes from a version before v0.53.0 that masked secrets (`<redacted>`) | Re-enter credentials and static secrets. |
| An import changed more than expected | A section was set to **Replace** in the preview | Click **Undo last import** on the Import / Export page. |
| Data is listed under **Danger Zone › Recovered data** | Corestra could not read a stored document (for example written by a newer version) and moved it aside | Right-click → **Restore…** (import preview) or **Export to file…**. |
| Shared export file contains tokens | Exports write every value as it is | Remove the secrets from the file before sharing; replace tokens already shared. |
| `Proxy port must be a number from 1 to 65535.` | Invalid port in **HTTP send mode** | Enter a valid port; the old value is restored. |
| Burp project file is large but Corestra data is small | Burp history and Logger data dominate | The **Danger Zone** number only counts Corestra's own data. |

## Limits and gotchas

- Burp's extension **Errors** output only gets messages from live-traffic handlers and hotkey registration; UI-started runs report in their own panels and in the Corestra **Errors** tab.
- The Corestra **Errors** tab keeps the newest 2,000 rows in memory only. It is empty after the extension reloads; copy what you need before that.
- Corestra never retries or replays a request on its own unless a rule you configured says so (flow conditions, Session Handler re-login resend, Global Retry).
- When a problem involves several features at once, disable Auto Trigger, Global Retry and extra Session Handler profiles, reproduce with one feature, then turn them back on one by one.

## See also

- [Log](Log)
- [Getting Started](Getting-Started)
- [Project Settings and Hotkeys](Project-Settings-and-Hotkeys)
- [Flowise: Conditions and Errors](Flowise-Conditions-and-Errors)
- [Session Handler](Session-Handler)
- [Auth Recipes](Auth-Recipes)
