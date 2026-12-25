**English** · [Tiếng Việt](VI-Session-Handler)

# Session Handler

The **Session Handler** (third sub-tab of **Authentication**) keeps your live Burp traffic (Proxy, Repeater, Intruder, Scanner) authenticated. Each **Session Profile** says which requests it applies to (its scope), whose session to use, and how to inject it. Corestra logs in on demand, keeps sessions alive on a schedule, and re-logs in when a live response shows the session was lost.

## Before you start

- Set up an Auth Provider and one Auth Profile per actor in [Authentication](Authentication). Linked Session Profiles reuse them.
- To pick the actor per request (headers, hotkeys, popup), read [Choosing a session](Choosing-a-Session) after this page.

## The screen

- Left: **Session profiles** list. Each row has an avatar (Linked = the Auth Profile's avatar, General = globe, Standalone = plug, Linked with no user = dashed ring), the source on the second line (`Linked · <provider>`, `Standalone`, `Default · matched last`) and the session-state pill (a coloured dot on the avatar when the list is too narrow). The switch at the right edge turns a profile on or off at once (click it, or select the row and press Space; turning off asks first). A faded avatar means the profile is off; a blue ring means it is off but runs because an enabled profile is bound to it. Right-click for **Add profile**, **Rename**, **Duplicate**, **Delete profile**. The built-in **General** profile cannot be renamed or deleted. The list starts 300 px wide; drag its edge to resize it and the width is remembered. Each Auth Provider's **Anonymous - <provider>** profile is always on and not listed (see [Authentication](Authentication#anonymous-profile-of-each-provider)); sessions of archived Auth Profiles are hidden too, with a note under the list.
- Top bar: **Run Auth Now** with its **▾** menu of single auth steps, a status text (`Saved`, `Not saved: <reason>`, authentication results) and **Send with session…** (project-wide, see [Choosing a session](Choosing-a-Session)).
- Tabs for the selected profile: **General**, **Scope**, **Injection**, **Extraction**, **Scheduler**, **State**. Injection and Extraction are hidden for linked profiles.

Every edit saves immediately. Watch the status text: `Not saved: ...` means the previous valid configuration is still the one running.

## Linked vs standalone

| | **Linked Auth Profile (recommended)** | **Standalone Flow (legacy)** |
| --- | --- | --- |
| Credentials and state | The linked Auth Profile's (shared with Access Testing, Auto Trigger, Manual Testing) | The profile's own state |
| Login | Provider policy (login/refresh/validate) | **Auth flow:** one Flowise flow |
| Expiry | Provider expiry / State TTL | **TTL (s):** on the General tab (`0` = never expires) |
| Injection | Provider injection rules + profile Headers/Cookies, automatically | Local **Injection** rules using `{{session.key}}` |
| Live extraction | None (tab hidden; no local rules) | Local **Extraction** rules into session state |
| Live re-login | Provider **Failure** rules + **Target retry** + **Live resend** | **Live re-login on failure match:** policy + Failure Rules + **Live resend:** on General |
| Keep-alive | Provider **Keep-alive flow** | Scheduler re-runs the auth flow |

Use linked profiles for anything new. Standalone stays for older projects and special session-only flows.

## Set up a linked profile for Alice

Example: Alice and Bob log in to `app.example.com` through the provider `Retail Web Login`.

1. Creating the Auth Profiles already created disabled Session Profiles named `Alice` and `Bob`. Select `Alice` in **Session profiles**. (If it does not exist, right-click **Add profile**, then set the name.)
2. On **General**: **Name:** `Alice`, **Authentication:** **Linked Auth Profile (recommended)**, **Auth Profile:** Alice. Click **Reload** if Alice was created while this tab was open.
3. On **Scope**, decide which requests use Alice (next section). The auto-created profile already has `HEADER X-Corestra-User ^Alice$`.
4. Optional: on **Scheduler**, tick **Scheduled re-auth**, every `240` seconds.
5. Switch on **Enabled** (next to the name, or the switch in the list) once the status shows `Saved`.
6. Click **Run Auth Now**, then open **State** to see the acquired values (shown raw).
7. In Repeater send:

```http
GET /api/me HTTP/1.1
Host: app.example.com
X-Corestra-User: Alice
```

Corestra selects the Alice profile, injects her `Authorization`/cookies from the provider rules, and removes `X-Corestra-User` before sending.

You do not need injection rules on the Session Profile: the provider's rules run automatically. Linked profiles keep no local rules: switching a profile to **Linked Auth Profile** deletes its local Injection/Extraction rules after a confirmation, and local rules saved on linked profiles by older versions are dropped when the project loads. Put per-user injection in the Auth Provider / Auth Profile.

**Clear state** on a linked profile clears the actor's shared auth state (credentials are kept). Deleting the Auth Profile keeps the Session Profile; its Auth Profile field then shows `Missing Auth Profile`.

### Shortcut: Use for live traffic…

Right-click an Auth Profile → **Use for live traffic…** (also a button in the Auth Profile drawer, and **Live traffic…** on its row in the [Sessions view](#quick-actions-the-sessions-view)) does the steps above in one dialog:

- It enables the Auth Profile's linked Session profile (creating it when missing).
- It sets which requests get the session: **every request in Burp's target scope**, **requests to the hosts of the provider's login flow** (case-insensitive), or **only requests with `X-Corestra-User: <name>`** (the generated default). **Requests from** is kept as it is.
- When the Auth Provider has no failure rules, it offers the "session lost" rule status `401`, so live traffic logs in again and resends once. `403` is not offered: on most apps it is a correct denial; add it in the provider only when it means an expired session.
- **Apply and send test** saves, then sends one request picked from recent Proxy history (filtered by the scope choice) as that user, the way live traffic would go (login on demand, injection rules), through Corestra's own transport. The result names the rules injected and the ones that changed nothing, the status, and shows the sent request and the response in Burp editors. A session that is not ready (login failing, backing off) is not sent and the reason is shown.

## Scope: which requests use the profile

### Requests from

**Requests from** (top of **Scope**, applies in both scope modes) picks which live traffic the profile handles: **All Burp tools** (the default, kept by existing profiles) or **Only:** Proxy, Repeater, Intruder, Scanner, Other (Target, Sequencer, Organizer, Burp AI, Recorded login replayer). **Also requests sent by other extensions** is a separate opt-in: tick it so requests from another extension (a fuzzer, for example) get this session. Burp reports only that a request came from an extension, not which one, so keep the scope narrow (for example the `X-Corestra-User` header): every extension's matching requests get the session, including tools such as Autorize that send another user's session on purpose. A source that is not ticked makes the profile not match, so the request falls through to the next profile and finally to General. The Preview's first line repeats the choice. Corestra's own sends (Flowise, Manual Testing, Access runs) are never filtered. On a standalone profile the **Tools** column of each injection/extraction rule still narrows further: a rule limited to a tool the profile excludes never runs. **Select session** (Ctrl+Alt+S) shows a profile that does not take Repeater requests as not selectable (`not applied to Repeater requests`).

On **Scope**, **Scope mode:** is either:

- `BURP_TARGET_SCOPE`: the request must be in Burp's target scope. The Custom conditions are kept but ignored.
- `CUSTOM`: Corestra's own conditions.

Custom scope has **Scope groups** on the left (**Shared conditions** and `Rule: <name>` entries) and the selected group's conditions on the right, with a **Preview** box at the bottom that summarises the saved scope.

The logic:

```text
Rules exist:   Shared AND (Rule 1 OR Rule 2 OR ...)
No rules:      Shared
Both empty:    ALL requests
```

All conditions inside one rule must match the same request; a host from one rule is never combined with a header from another.

### Simple scope (one header)

1. **Scope mode:** `CUSTOM`.
2. Select **Shared conditions**, right-click the right table, **Add condition**.
3. Set **Type** `HEADER`, **Header name** `X-Corestra-User`, **Regex pattern** `^Alice$`.
4. Check the Preview, then enable the profile.

### Several hosts

1. Right-click **Scope groups** and choose **Add scope rule**. A new rule starts with HOST `(?!)` (matches nothing). Change its pattern to `^app\.example\.com$`, then right-click **Rename rule…** and name it `App`.
2. Add a second rule with HOST `^admin\.example\.com$`, name it `Admin`.
3. Select **Shared conditions** and add `HEADER / X-Corestra-User / ^Alice$`.

| Group | Conditions |
| --- | --- |
| Shared conditions | HEADER · `X-Corestra-User` · `^Alice$` |
| App | HOST · `^app\.example\.com$` |
| Admin | HOST · `^admin\.example\.com$` |

Each rule can also carry its own PORT, PROTOCOL, PATH or HEADER conditions. Right-click a condition and choose **Move condition to…** to move it between groups; **Remove rule** deletes a whole group. Names must be unique, non-empty and not `Common` (reserved for shared conditions in saved data).

### Condition types

| Type | Checks | Example |
| --- | --- | --- |
| HOST | Destination host or IP, no scheme | `^api\.example\.com$` |
| PORT | Destination service port (not Burp's listener) | `^(443\|8443)$` |
| PROTOCOL | `http` or `https` | `^https$` |
| PATH | Path without query string | `^/api(?:/\|$)` |
| METHOD | HTTP method | `^(GET\|POST)$` |
| HEADER | Value of the named header; the header must exist | `X-Corestra-User` / `^Alice$` |
| BODY | Request body text | `operation=read` |
| JSON_PATH | Values the JSON path in Selector picks from a JSON body (any value matching counts) | `$.user.role` / `^admin$` |
| GraphQL operation | Each operation of a GraphQL request body, written `mutation UpdateUser` (any operation matching counts; blank = any GraphQL request) | `^mutation (UpdateUser\|DeleteUser)$` |

- Patterns are Java regex searched anywhere (`find`). Anchor exact values with `^...$`, escape dots, add `(?i)` for case-insensitive.
- A blank pattern means "any value" (HEADER still requires the header to exist).
- Header names are case-insensitive; the first header with that name is used.
- To filter on a virtual host different from the destination, use `HEADER Host`.
- An invalid regex or a HEADER without a name shows `Not saved` and keeps the previous scope.
- **GraphQL operation** parses the body of every live request it is checked against; put it in a rule together with the GraphQL endpoint's `HOST`/`PATH`. See [GraphQL and WebSocket](GraphQL-and-WebSocket).
- Old flat scopes keep AND semantics; the Preview warns when several shared HOST conditions must all match. Move alternative hosts into separate rules.

When two profiles match the same request, the first enabled one in the list wins; the order of priority is explained in [Choosing a session](Choosing-a-Session).

## Injection and extraction (standalone profiles)

**Injection** columns: **Enabled**, **Target**, **Selector**, **Value Template**, **Write Strategy**, **Transforms (→)**, **Tools**.

- Target: `REQUEST_HEADER`, `REQUEST_COOKIE`, `REQUEST_QUERY_PARAMETER`, `REQUEST_FORM_FIELD`, `REQUEST_JSON_PATH`, regex and raw body targets.
- Value Template: `{{session.accessToken}}` (standalone). The dropdown suggests keys in the current state.
- Write Strategy: `OVERWRITE`, `APPEND`, `SKIP_IF_PRESENT`.
- Tools: **All tools** or a subset of `PROXY`, `REPEATER`, `SCANNER`, `INTRUDER`, `EXTENSIONS`.

**Extraction** columns: **Enabled**, **Source** (REQUEST/RESPONSE), **Extractor** (HEADER, COOKIE, JSON_PATH, REGEX, ...), **Selector**, **Regex Input**, **Group**, **Target Key**, **Transforms (→)**, **Tools**. Extracted values update the profile's state from live traffic.

Right-click either table for **Add rule**, **Duplicate**, remove. Full rule syntax: [Extract and inject](Flowise-Extract-and-Inject).

## Standalone profile setup

1. Right-click **Add profile**, set **Name:**.
2. **Authentication:** **Standalone Flow (legacy)**, **Auth flow:** your Flowise login flow, **TTL (s):** for example `600`.
3. Add Injection rules, for example `REQUEST_HEADER / Authorization / Bearer {{session.accessToken}} / OVERWRITE`.
4. Optional live re-login: **Live re-login on failure match:** `LOGIN_AND_RETRY_ONCE`, and add Failure Rules such as `STATUS_CODE 401`. Leave the table empty to rely on TTL only.

## Scheduler and on-demand login

TTL and Scheduler are different:

- **TTL** only marks state stale. When a matching request arrives with stale or missing state, Corestra authenticates on demand first, then sends.
- **Scheduler** (tab **Scheduler**): tick **Scheduled re-auth**, set **every** N **seconds**, optionally **Run at startup**. For a linked profile whose provider has a **Keep-alive flow**, the scheduler maintains the session with it; otherwise it re-runs authentication.

Buttons:

- **Run Auth Now** always runs the normal authentication policy.
- **▾ → Keep-alive** runs the provider's keep-alive flow once (see below).

Scheduler behaviour: it checks every second, starting about 5 seconds after load; the interval counts from the end of the last successful run; one maintenance per actor at a time; at most 4 actors in parallel; queue of 64. Watch it in **Project > Scheduler Jobs** (see [Project settings and hotkeys](Project-Settings-and-Hotkeys)). Keep the interval safely below the server's idle timeout. Keep-alive flow and its rules are configured in [Authentication](Authentication).

### Run one auth step on demand

**Run Auth Now** runs the provider's auth policy now (validate → refresh → login as its fallback policy says), even when the state is still fresh. The **▾** button next to it (also right-click a Session profile, or a row in **Authentication > Auth Profiles**, → **Auth actions…**) runs one step:

- **Login**, **Refresh**, **Validate**, **Keep-alive**: only that flow, no fallback. A failed refresh does not log in; a failed validation only reports and changes nothing; a keep-alive that finds the session expired does not log in (and ignores the scheduler's backoff).
- **Auto (provider policy)**: the same as Run Auth Now.
- **Expire now**: keeps the stored values but marks them expired, so the next matching request authenticates again (handy to test re-login).
- **Clear state**: deletes the stored values (credentials stay).

Actions that cannot run stay in the menu, greyed, with the reason (for example `Auth Provider 'X' has no refresh flow`, `Keep-alive is not enabled`, `No auth state yet: log in first`). A standalone profile only has its login flow; link an Auth Profile to use refresh, validate or keep-alive.

### Edit the state by hand

The **State** tab lists every stored value with its **Type** (`value` for a standalone profile; `variable`, `header` or `cookie` for a linked Auth Profile) and when it expires. Right-click: **Add value…**, **Edit…** (double-click / Enter; change the key, value or type), **Delete**, **Copy placeholder** (Ctrl+C, e.g. `{{auth.header.X}}`) / **Copy value** (Ctrl+Shift+C), **Set expiry…** (in N seconds, never, expired now) and **Undo last edit** (one step).

- A linked profile's state is the Auth Profile's state, so an edit also applies to that actor's Access Testing runs.
- If a login, refresh or live extract changed the state while you were editing, the save is refused and the table reloads.
- Edited values last until the next login, refresh or extraction overwrites them.

## Re-authentication before a JWT expires

When the auth flow extracts a JWT (raw or `Bearer <jwt>`) into a variable that an enabled injection rule uses, Corestra treats the session as expired shortly before the token's `exp`: 30 s early, or 20% of the remaining lifetime for short tokens. `iat` corrects a server clock that runs ahead. The scheduler and on-demand login use this time, so the token is renewed before it stops working.

- It only shortens the configured expiry, never extends it. A standalone **TTL (s)** of `0` lets the JWT set the expiry; a provider **State TTL** of `0` keeps meaning "authenticate every target".
- JWTs that no injection rule uses (an id_token, a CSRF or MFA token) are ignored.
- A token due in under 10 s (already expired, clock skew, a server returning a cached token) is ignored, so a JWT never causes a login loop.
- Turn it off in **Project > Extension**: "Re-authenticate shortly before an extracted JWT expires".

## Live re-login when the session is lost

TTL cannot notice a token revoked early. The Session Handler checks each live response of a profile against conditions you configure; with none, it does nothing.

- **Linked**: the provider's enabled **Failure** rules and its **Target retry**. `REFRESH_AND_RETRY_ONCE`, `LOGIN_AND_RETRY_ONCE`, `REFRESH_THEN_LOGIN_AND_RETRY_ONCE` re-authenticate and may resend the failed request once with the new session; Burp receives the resent response. `NO_RETRY` leaves it alone.
- **Standalone**: **Live re-login on failure match:** with `LOGIN_AND_RETRY_ONCE` (re-run the auth flow, then resend once) or `NO_RETRY`, plus its own Failure Rules table (`STATUS_CODE`, `HEADER_EXISTS`, `BODY_CONTAINS`, `BODY_NOT_CONTAINS`, `JSON_PATH`).
- **Live resend** (provider for linked, **Live resend:** row for standalone) decides what may be replayed: only the listed **Methods** (default `GET, HEAD, OPTIONS`) are resent, and a request whose path matches **Never re-login / resend paths** (default logout/signout/revoke) never triggers a re-login. See [Authentication](Authentication#live-resend).

Safeguards:

- Only one re-authentication per lost session; other in-flight responses from it are resent with the new session without another login.
- After a failed automatic login (login on demand, live re-login, scheduled), further attempts wait 30 s, then 1, 2, 4 and at most 5 minutes, so Intruder or Scanner cannot hammer the login endpoint or lock the account. A useless re-login counts as a failure too: the resent request still matches a failure rule (for example a rule matching an ordinary 403), or more than 5 re-logins happen within a minute.
- After 5 failures in a row the profile is **paused**: no automatic login until you press **Retry now** in the [Sessions view](#quick-actions-the-sessions-view). A manual login that works, **Clear state**, **Expire now**, a state edit or saving the profile also clears the back-off. Back-off and pause are runtime only.
- Rolling tokens and the expiry: see [Tokens that roll during a session](#tokens-that-roll-during-a-session).
- The resent request is built from the original one: `{{auth.*}}` is rendered again with the new session and an Append rule is applied once. Parts another handler changed (Auto Trigger, another extension) are kept. Nothing is resent when the new session is not ready, unless the policy is **Send anyway**.
- A failure page is never used as a source for extraction rules.
- The resend goes directly (not through Proxy Pipeline) and is Corestra traffic, so Session Handler and Auto Trigger do not process it again. History shows the original request; the tool gets the resent response.
- Every step goes to the Corestra [Log](Log) tab (area **Session**) under the live request's trace `L-<message id>`: the matched Failure rule, the re-login and its auth flow, and whether the request was resent or why not. A Manual Testing lane broken by that re-login names it as the cause.

Global Retry runs before the Session Handler, so a session-lost response after retries still triggers re-login. See [Global Retry](Global-Retry).

## Tokens that roll during a session

For linked profiles whose provider has **Live extract** rules (v0.56.1):

- A response that brings a **new session token** (a value the login or refresh flow also extracts and an injection rule uses) restarts the provider's **State TTL** from that moment, never past the JWT `exp`. Other values, such as a CSRF token, are updated without extending anything. TTL `0` still means "authenticate every target".
- This is automatic and has no switch. An app with an absolute limit (for example 8 hours even while active) needs a **Failure** rule so that Corestra notices the lost session.
- A **new login** drops live-extracted values the login flow does not return, so an old CSRF token never leaves with a new session. Until a response brings a new one, requests are sent **without that field**; this does not count as "not ready". A value the login should return still blocks when it is missing.
- In a login or refresh flow, an extractor that fails stops the flow instead of using the old value.
- A token that rolls during a Manual run with a pinned session, or between Auto Trigger steps, no longer stops the run: the next step uses the new token. A re-login or a hand-edited state still stops it.
- Cookies extracted from a response use the **last** `Set-Cookie` of that name, as browsers do; a deleted cookie is no value.

Standalone profiles are different: live extraction never extends their expiry.

## When the session is not ready (fail closed)

A profile that can log in is **not ready** when its login on demand failed, logins are backing off or paused and the stored session has expired, or an injection rule has no value. What happens then is set per Auth Provider (**Live traffic**) or on a standalone profile:

| Choice | Effect |
| --- | --- |
| **Corestra response** (default) | Burp gets `HTTP/1.1 503` with `Corestra: session 'Alice' not ready (login failed: …)` and an `X-Corestra-Blocked` header. Nothing reaches the target, so the captured or stale identity is never sent. |
| **Drop** | The request is dropped. |
| **Send anyway** | The request is sent as it is (the old behaviour), with a WARN in the Log. |

- Profiles without authentication (plain injection/extraction, for example General picking a token up from Proxy traffic) are never stopped.
- A session still valid by its expiry keeps being used while re-logins back off.
- A request naming a user with `X-Corestra-User` (or a mapped PwnFox colour) is served only by that user's profile and never falls back to General; see [Choosing a session](Choosing-a-Session#the-x-corestra-user-marker-header).

## Strip captured identity

**Strip captured identity** (Auth Provider → **Live traffic**, off by default): before a linked user's session is injected, the cookies, headers and query parameters the request was captured with are removed: the names the provider's rules set plus usual session names such as `PHPSESSID`, `token`, `Authorization`. A request captured as Alice and sent as Bob then no longer carries Alice's cookies.

Provider rules that inject into Body JSON, Body form or Path (old documents) have no effect anywhere, Access Testing included; the Session Handler logs one WARN per such rule. Write `{{auth.…}}` in the request instead.

## During renewal

While a profile is authenticating, matching requests wait, then render all injection rules from the newest state, so cookies such as `JSESSIONID` and `token` always come from the same login. Responses to requests sent before the renewal cannot overwrite the new state. Responses without a tracked outgoing request are passed through without extraction. Corestra's own login traffic through Proxy Pipeline is never used for live extraction.

## Case: new session, but the action still returns the login page

Renewal refreshes authentication; it does not rebuild the application's page, form or transaction context. A queued `POST` can carry fresh cookies but hidden fields (page ID, processor ID, session ID fields) from a form rendered for the old session, and the server answers with a redirect to login.

How to confirm: after renewal, reopen the page with the new session, take its hidden fields and send the action with them; compare with the old fields plus new cookies.

How to fix it:

1. Keep the Auth Provider for login only (cookies, tokens).
2. Build a setup step that reopens the page with the current session and extracts the hidden fields (regex on Response/Body, capture group 1).
3. Inject those fields into the action with `REQUEST_FORM_FIELD` / `OVERWRITE`.
4. For live traffic, run this through an [Auto Trigger](Auto-Trigger) on the action request; in Access Testing use a setup flow or a flow-target prefix ([Flow targets](Access-Testing-Flow-Targets)).

Also make the provider's success rule depend on a logged-in marker, not just `200`, and only enable resend-after-relogin for operations that tolerate being sent twice.

## Burp session handling rules (optional)

Corestra also registers the Burp session-handling action **Corestra: run prerequisite flows**. In Burp's session handling rules, add the action "Invoke a Burp extension" and pick it; every enabled flow with **Register as session-handling prerequisite** ticked runs before the request (failures do not block the request). The base request is not modified; flows act through their own sends. Most setups do not need this; Session Profiles are simpler.

## Bind a profile to another user's session

Use this to test as another user without reconfiguring the always-on profile (for example **General**, linked to `admin`, or linked with **Auth Profile = None — no user**):

1. Select **General**. Above the editor tabs, the **⇄ Session** strip shows **None — own session** (visible on every tab; right-click → **Bind to session…** opens it too).
2. Pick another linked profile, e.g. **Alice** (the profile created for the Alice Auth Profile; it may be off). The strip turns highlighted.
3. The list shows `General  → Alice` (note in an accent colour); Alice itself gets no note, and other pickers show plain names. To go back, pick **None** or press **↺**.

While bound, General still decides which requests it handles (its own scope), but each of them is processed exactly as Alice's: Alice's provider injection, `{{auth.*}}`/`{{credentials.*}}`/`{{session.*}}` values, on-demand login, live re-login and state updates. General's own state is not touched, so **None** returns to it at once, without **Run auth now**. Viewing a target, the strip reads **⇄ Used by …** with **Release**, which removes every bind pointing at it.

- **Auth Profile = None — no user** (Linked mode): the profile matches its scope but does nothing (no login, injection, extraction or scheduler; requests pass through unchanged) until bound. Shown as `General  (no user)`. It can be a bind source, never a target.
- **Order = priority:** the first enabled profile whose scope matches wins; General stays on top as the fallback. Drag profiles to reorder, or **Alt+↑/↓** / right-click **Move up/down**.
- The source must be in Linked mode and the target must have an Auth Profile; one hop (a target cannot be bound, a bound profile cannot be a target); several profiles may share one target. The picker greys out profiles that are not allowed and says why.
- A disabled target works (scheduler and keep-alive included) while an enabled profile is bound to it.
- Runtime only: not saved in the project, gone after unload or a Burp restart. Deleting a profile or switching it to standalone removes its binds.
- The bind shows next to the name everywhere: this list and banner, **Ctrl+Alt+S**, **Send with session…** choices, **Ctrl+Alt+H**, **Ctrl+Alt+V**, Manual Testing actor chips and session choices.
- Requests already prepared when you bind or unbind finish with the session they were prepared with.
- The session is shared: a re-login caused by traffic through General refreshes Alice's Auth Profile state for Access Testing and Manual Testing too.
- Manual Testing refuses to run two actors that end up on one session (a scoped actor while General → Alice plus an actor fixed on Alice). Access Testing never goes through Session Handler and is unaffected.

## Quick actions: the Sessions view

The key icon at the top of the **Live traffic** group of the right-edge icon rail ( `Ctrl+Alt+U`, customizable on Project > Hotkeys; command palette "Open Sessions") opens the **Sessions** view. The Session Handler tab stays the place to edit scope, rules and state; this view is for quick switches while you test in another tab.

- **Live session handling** (top switch, saved per project, on by default): turn it off to pause everything Session Handler does on Burp's live traffic: session injection, live extraction, re-login/resend and Burp session rules ("Corestra: run prerequisite flows"). Requests pass through untouched. Flowise, Manual Testing and Access Testing are **not** affected. While paused the rail icon shows an orange dot and its tooltip says "paused"; the Log gets one INFO line per switch (each skipped request is logged at DEBUG only).
- **Profile variables in Proxy** (second switch, off by default): fills `{{profile.<name>.<key>}}` in Proxy traffic to the allowed hosts; **Settings…** opens **Project > Profile variables**. See [Profile variables](Flowise-Values-and-Transforms#profile-variables-read-any-profile).
- One row per Session profile, in match-priority order: avatar (as in the Session Handler list; faded = off), name, status (`12 min left`, `valid · no expiry`, `expired`, `not authenticated`, `no user` = linked slot without a user, `disabled`), and a second line with the Auth Provider (or Standalone) and the last auth change, with time and trace id to find it in the Log.
- **Login health**: while logins fail the pill reads `Login failing · retry in 27 s` or `Paused after 5 failed logins` (hover for the last problem), the row offers **Retry now** (clears the back-off and logs in at once) and the rail icon gets an alert dot. See [Live re-login](#live-re-login-when-the-session-is-lost).
- **Enable**: when a request named a disabled profile with `X-Corestra-User`, the view offers to enable it.
- **Live traffic…**: opens [Use for live traffic…](#shortcut-use-for-live-traffic) for that row's Auth Profile.
- **⇄** (linked profiles only): bind to another profile's session, same rules as the "⇄ Session" strip in Session Handler (one hop, runtime only); **↺** goes back to its own session. A profile another one uses shows "⇄ used by …".
- **▶ Auth ▾**: the same menu as **Run Auth Now** (Login, Refresh, Validate, Keep-alive, …), run in the background; items that cannot run stay listed with the reason.
- **Open**: switches to **Authentication > Session Handler** with that profile selected.
- **Switch** at the right edge: turns the profile on or off (turning off asks first and lists what stops).

### Why this session

The switch at the top of the view (**Sessions | Why this session**) opens a page listing the last 200 live requests the Session Handler looked at, newest first (runtime only, never saved; **Clear** empties it):

- time, tool, request, and the session used (`Source ⇄ Target` when bound, `none`);
- why: `X-Corestra-User: Bob`, `PwnFox green → X-Corestra-User: Bob`, `scope: Host ~ ^api$ · rule 'Admin'`, `General (no other profile matched)`, `Send with session: chosen in the dialog`, `no session profile matches this Proxy request`, `live session handling is paused`;
- the outcome: `sent with session`, `stopped: Corestra 503 (…)`, `dropped (…)`, `sent anyway: session not ready (…)`, plus the response side (`session lost, re-login, resent`).

**Show** filters by session (or **No session**). Selecting a row shows the reason, the injection rules that ran and the ones that changed nothing (with why), and the request as Corestra sent it and the response in Burp editors (copies of at most 64 KB per message, 8 MB in all, oldest dropped first). Corestra's own sends (Flowise, Manual Testing, Access, resends) are not listed.

## Limits and gotchas

- **Add profile** creates `New Profile` already **enabled**, scoped to `BURP_TARGET_SCOPE` and linked to the first enabled Auth Profile. It can start injecting into in-scope traffic immediately; untick **Enabled** while configuring.
- For linked profiles, provider injection applies to every tool; there is no tool filter on provider rules.
- Linked profiles never keep local Injection/Extraction rules. Per-user AWS SigV4 signing and live extraction (rotating cookie/token) are configured on the Auth Provider: an `AWS_SIGV4` Injection row and the **Live extract** tab (see [Authentication](Authentication)).
- The **General** profile (Burp target scope) is used only when no other enabled profile matches; check it when you see unexpected injection.
- Only `X-Corestra-User` and `X-PwnFox-Color` are stripped before sending. Other selector headers you put in scope (for example `X-User`) reach the server.
- Traffic from other extensions is ignored unless an Auto Trigger session binding captures it; Corestra's own traffic is never processed.
- Access Testing uses actor-isolated transport; Session Handler never overwrites the tested actor.
- "Usable" means Corestra's local state and TTL; the server may have revoked the session earlier.

## See also

- [Choosing a session](Choosing-a-Session)
- [Authentication](Authentication)
- [Auth recipes](Auth-Recipes)
- [Auto Trigger](Auto-Trigger)
- [Global Retry](Global-Retry)
- [Project settings and hotkeys](Project-Settings-and-Hotkeys)
- [Troubleshooting](Troubleshooting)
