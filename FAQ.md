**English** · [Tiếng Việt](VI-FAQ)

# FAQ

Questions about how Corestra is designed: how sessions live, who sends which request, and why some things are
deliberately **not** automatic. Each answer is short; the linked page has the details.

## General design

### Does Corestra send requests I did not ask for?

No, unless something you enabled says so. The only automatic senders:

- **Session Handler**: logs in when a matching request finds stale or missing state; logs in again when a
  response matches a Failure rule; runs the **Scheduler**/keep-alive on the schedule you set.
- **Auto Trigger**: runs a flow when a live request matches a step's trigger rule.
- **Global Retry**: resends responses that match a retry rule.
- **Watch**: before/after probes once you turn a watch or its poller on.
- **Shadow replay**: replays your live requests as other actors once you switch it on (off by default; see [Shadow Replay](Shadow-Replay)).

No rule, no send. The three live-traffic paths (Session Handler, Auto Trigger, Global Retry) are independent;
turn them off one at a time when narrowing a problem ([Troubleshooting](Troubleshooting)).

### Does Corestra process its own requests again?

No. Every request Corestra sends (flows, Manual Testing, Access runs, re-login, resends) is marked as Corestra
traffic, so Session Handler, Auto Trigger and Global Retry skip it. That is why there is no login → inject →
login loop.

### Does it use AI/LLMs or send data anywhere?

No. "Suggest", "Analyze & apply rules" and the Access Testing Insights are deterministic, explainable
heuristics that read captured data and never send traffic. Corestra calls no outside service.

### Why do Manual Testing and Watch never say "vulnerable / not vulnerable"?

On purpose. They are observation tools: they compare, highlight differences and line up before/after numbers;
the tester draws the conclusion. An automatic verdict on data it does not understand produces false positives
people trust. Only **Access Testing** gives verdicts, and those follow the **Expected** value and Evaluation
Profile you declare ([Matrix and results](Access-Testing-Matrix-and-Results)).

### Why does the UI show tokens, cookies and passwords raw?

Testers need the real value to verify things; masking only slows them down and misleads. The UI never masks and
wraps long values. Only finding drafts are redacted;
exported files hold every value as it is, so protect them. Table copy gives the `{{placeholder}}` by default; Copy value (Ctrl+Shift+C) gives the raw value.

### Where is my data stored?

- Flows, Auth/Session profiles, state, Access setup: in the **Burp project** (lost with a temporary project).
- Hotkeys, dialog sizes, extension options: Burp preferences (shared by all projects).
- Not stored: the Log (in-memory ring buffer), session binds, received CSRF tokens, cached compare results.
- Unreadable saved data is quarantined and logged, never overwritten with defaults.
- Project export strips secrets; Import **Merge** only merges flows, manual drafts and watches.

### How do I see what Corestra did and why?

Open the **Log** view on the right rail. Corestra logs what it did (INFO) and why it skipped something (DEBUG);
each live request has a trace `L-<message id>`, each run `M`/`F`/`A`/`S`/`T`/`W-n`. Switch to DEBUG to answer
"why was this request not injected?" ([Log](Log)).

## Sessions

### How are sessions managed?

Three layers, one job each:

| Layer | Answers | Where |
| --- | --- | --- |
| **Auth Provider** | How the app logs in/refreshes/validates, where auth goes, what "session lost" looks like | Authentication |
| **Auth Profile** | Who (the actor): credentials and **state** (tokens, cookies) | Authentication |
| **Session Profile** | Which live requests use which actor (scope, priority, scheduler) | Session Handler |

A **linked** Session Profile only points at an Auth Profile, so state is shared: a login caused by Repeater
traffic also refreshes that actor's state for Manual Testing. A **standalone** (legacy) profile runs its own
login flow and keeps its own state. Creating an Auth Profile creates a disabled linked Session Profile scoped by
`X-Corestra-User` ([Session Handler](Session-Handler)).

### What happens when a session expires?

"Expired" means Corestra's clock (TTL/expiry), not the server's:

1. A matching request arrives with stale or missing state → Corestra **logs in on demand** first, then sends.
   Other requests of the same actor wait for that login; there are no parallel logins.
2. With the **Scheduler** on, the session is refreshed (or the provider's keep-alive flow runs) before it
   expires, so requests never wait.
3. When the token is a JWT used by an injection rule, the session counts as expired a little before `exp`
   (30 s, or 20% of the remaining lifetime for short tokens). This only shortens expiry, never extends it; a
   token due in under 10 s is ignored so it cannot cause a login loop.

A provider **State TTL of 0** means "authenticate every target" (Access Testing), not "never expires"; on a
standalone profile **TTL 0** does mean never expires.

### What if the server kills the session early (401, redirect to login)?

TTL cannot notice that, so Corestra relies on the **Failure rules** you configure (provider for linked
profiles, the profile itself for standalone ones). With none, it does nothing. When a live response matches:

- It logs in again **once per lost session**; other responses of that session are resent with the new session
  without another login.
- After a failed login, new attempts back off (30 s, then 1, 2, 4, at most 5 minutes), so Intruder/Scanner
  cannot hammer the login or lock the account; after 5 failures in a row automatic login pauses until you press
  **Retry now** in the Sessions view.
- While the session is not ready (login failing and the stored session expired), Burp gets a `503` from
  Corestra by default instead of a request sent with a stale or captured identity
  ([Session Handler](Session-Handler#when-the-session-is-not-ready-fail-closed)).
- The original request is resent **at most once**, and only when its method is in **Live resend** (default
  `GET, HEAD, OPTIONS`). Paths matching logout/signout/revoke never trigger a re-login.
- A failure page is never used as an extraction source.

### Why is a POST not resent after re-login?

POST/PUT/DELETE usually change server data: a resend could place an order or move money twice. Only safe
methods are resent by default. Add a method to **Live resend** only when that operation tolerates being sent
twice.

### What about requests in flight while the session renews?

While a profile authenticates, matching requests wait, then render every injection rule from the **newest**
state, so cookies such as `JSESSIONID` and `token` always come from the same login. Responses to requests sent
before the renewal cannot overwrite the new state. Requests already prepared finish with the session they were
prepared with.

### New session, but the request still lands on the login page?

Usually the request carries new cookies but hidden fields (page ID, processor ID, CSRF) from a form opened
**before** the re-login. The Session Handler renews authentication, not the form context. Fix it with a setup
step that reopens the page with the new session, extracts the hidden fields (**Suggest** writes the rules) and
injects them into the action
([Session Handler](Session-Handler#case-new-session-but-the-action-still-returns-the-login-page)).
If only the CSRF field is old, switch on [CSRF tokens](Session-Handler#csrf-tokens) and reopen the page; Corestra
never requests the page itself.

### Which session does a live request get?

In order: Corestra's own traffic is skipped → a request naming a user (`X-Corestra-User` or a mapped PwnFox colour) gets that user's profile or a Corestra `503`, never General → the **Send with session…** popup (when enabled and matching) →
the **first** enabled profile whose scope matches → **General** → sent unchanged. List order is priority. The
quickest way to pick an actor is the header `X-Corestra-User: Alice`, which is always removed before the
request leaves Burp ([Choosing a session](Choosing-a-Session)). **Sessions › Why this session** shows the decision for each recent request.

### Do sessions survive a Burp restart?

State (tokens, cookies) is saved in the project and loaded again; if it has expired, the first matching request
logs in. Session **binds** (⇄) are runtime only and disappear on unload/restart. The server may have revoked an
old session while Corestra still thinks it is valid, which is why Failure rules matter.

### Does Corestra touch Scanner, Intruder or other extensions?

Session Handler, Auto Trigger and Global Retry apply to live traffic that matches their scope, Scanner and
Intruder included. Each profile's **Requests from** limits it by tool. Requests from other extensions are handled
only when you tick **Also requests sent by other extensions**; Burp does not say which extension, so keep that
scope narrow (tools such as Autorize send another user's session on purpose).

## Flowise

### Does Flowise send the session along?

Yes. Flowise requests pass through the Session Handler like Proxy traffic: when an enabled Session Profile's
scope matches the request, its session is injected, logging in on demand if the state is stale. Order: template
→ target rules → flow/step inject rules → session injection → send. The **Requests from** filter does not apply
to Corestra's own requests. [CSRF tokens](Session-Handler#csrf-tokens) are not filled in for Flowise: extract and
inject them in the flow.

To keep a flow **without** a session: disable or narrow the profile's scope (for example scope on
`X-Corestra-User` instead of Burp's target scope), and make sure General does not match.

A step whose `X-Corestra-User` header names a user without a usable session stops the flow instead of being sent
([details](Choosing-a-Session#the-x-corestra-user-marker-header)). Remove the header from the step to send it as it is.

### Can I use a session I logged in to with the browser (SSO, CAPTCHA, passkey)?

Yes. Right-click one request sent after the login > **Corestra > Take session for** > the user
([Take a session from a browser request](Authentication#take-a-session-from-a-browser-request)). No login flow is
needed.

### A step gets a 401 mid-flow. Does Corestra log in again?

Not by itself. Failure-rule re-login only runs for **live** traffic (Repeater, Proxy, …). In a flow you say it
with If/Then: condition "body contains `session expired`" → `TRIGGER_FLOW` your refresh flow →
`RETRY_CURRENT_STEP` ([Conditions and errors](Flowise-Conditions-and-Errors)). By design: a flow is a script you
control step by step, with no hidden behaviour skewing the result.

### Does a failed flow undo the requests already sent?

No. HTTP has no rollback; a sent request stays sent. Terminal failures (missing input, cancellation, invalid
session binding) stop the flow at once and skip retry rules, so retries cannot bypass those checks.

### Why does Last sent differ from the template?

The template is what you captured and never changes. **Last sent** is the request actually sent: after target
rules, injection, session and `Content-Length`. If an extension loaded below Corestra (body encryption, for
example) rewrites it further, Corestra records the request **it handed to Burp**, not the rewritten one.

### Flowise, Manual Testing or Auto Trigger?

| | Use for | Session |
| --- | --- | --- |
| **Flowise** | Repeatable request chains: login → token → API | Session Handler scope |
| **Auto Trigger** | Running a flow automatically when a live request matches | Can pin the triggering request's session for the whole flow |
| **Manual Testing** | Hand editing, running ranges, comparing actors | Per lane: project selection, ask once, a fixed profile, or none |

Manual Testing refuses two lanes on one session, so cross-actor comparisons are not contaminated.

## Access Testing

### Does Access Testing use the Session Handler?

No. Access Testing uses an actor-isolated transport: each row authenticates with its own Auth Profile, and live
project sessions never overwrite the tested actor. Identity already in the captured request (cookies,
`Authorization`) is stripped first. The Live resend policy does not apply to Access runs.

### Does a 401/302 count as a correct DENY?

Only if the actor really was logged in. An expired token also returns 401, which proves nothing about
authorization. Validate the actor's session and use an Evaluation Profile to describe the app's own "deny"
(for example `200 {"error":"FORBIDDEN"}`). When the ALLOW baseline fails in the same run, the matching DENY rows
are no longer counted as OK, so you check them again.

## See also

- [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting) · [Log](Log)
- [Authentication](Authentication) · [Session Handler](Session-Handler) · [Choosing a session](Choosing-a-Session)
