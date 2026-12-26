**English** · [Tiếng Việt](VI-Log)

# Log

The **Log** view (icon rail at Corestra's right edge, `Ctrl+Alt+N`) is Corestra's single runtime log: errors, warnings and what Corestra did on its own, with trace ids that link a cause to its effects. Nothing is written to Burp's **Extensions** output any more.

## Before you start

- Corestra is installed and loaded (see [Getting Started](Getting-Started)).
- Nothing to configure. The default record level is **Info**.

## Levels

| Level | What is recorded |
| --- | --- |
| **ERROR** | A flow run failed; a live request was sent **without its session** because injection failed; Manual Testing refused to send a request; a scheduled refresh crashed; saved data was quarantined. |
| **WARN** | A live re-login or resend failed; a session was injected into a logout-like request; an exception was caught on a traffic path. |
| **INFO** | What Corestra did: a Failure rule matched a live response, re-login started/succeeded, the request was resent (final status) or why not; every auth flow run (actor, provider, LOGIN/REFRESH/VALIDATE/keep-alive, what triggered it, duration); Manual Testing lane started/finished and the pinned session; Global Retry resends and host cooldowns; Auto Trigger runs and stopped requests; Watch probes; scheduled refreshes; Access runs; the version on load. |
| **DEBUG** | Every Session Handler decision per request (profile chosen or why skipped, rules applied, generation, live-extract keys), per-step flow details, rules that did not match, stack traces. |

**Record:** sets the lowest level kept. It is saved in Burp's user preferences, so it applies to every project. Switch to **Debug** while you reproduce a problem, then back to **Info**: Debug records every live request.

## Traces

Every entry carries the trace that was active when it was written:

| Trace | Started by |
| --- | --- |
| `L-<message id>` | A live Burp request (Proxy, Repeater, Intruder, Scanner) |
| `M-n` | A Manual Testing run (all its lanes) |
| `F-n` / `A-n` | A Flowise run / an Access Testing run |
| `S-n` | A scheduler job |
| `T-n` / `W-n` | Auto Trigger / Watch |

Work caused by something keeps its trace. A re-login started by request `L-4821`, and the auth flow it runs, are logged under `L-4821`. A flow started by a Manual Testing run stays under `M-n`. When a Manual Testing lane fails because its pinned session changed, the error names the cause, for example:

```
Authentication changed during this flow; start a new run with the current session; cause: re-login triggered by REPEATER POST /api/logout (L-4821)
```

## Read the log

1. Click the **Log** icon on the rail (or `Ctrl+Alt+N`). A dot on the icon marks new ERROR and WARN entries and its tooltip gives the count; INFO and DEBUG never raise it.
2. Columns: **Time**, **Level**, **Area**, **Source** (flow › step, profile, actor), **Message**, **Trace**, **×N**. Identical consecutive entries collapse into one row.
3. Narrow the list with **Show** (level), **Area**, **Search** (message, source, details and trace) or the trace chip.
4. Select a row: the pane below shows the details, such as tool, method and URL, message id, profile and actor, matched rule, authentication generation and injected values. Values are shown raw, like the rest of the UI.
5. Right-click a row: **Show trace L-4821** filters to the whole chain (click the chip to clear it), **Copy row**, **Copy trace** (the chain, oldest first, as text), **Show only Session**.
6. **Clear** asks first, then removes every entry.

## Worked example

A logout request in Repeater still carries `X-Corestra-User: alice`. While a Manual Testing run uses alice's session, someone sends that Repeater tab.

1. The title shows `Log (2)`. The Manual Testing ERROR reads `… cause: re-login triggered by REPEATER POST /api/logout (L-4821)` or, with the default Live resend policy, the lane fails with HTTP 401 right after the logout.
2. Right-click it → **Show trace L-4821**:
   - WARN `Session injected into logout-like request REPEATER POST /api/logout — this may end alice's session`
   - INFO `Failure rule '401' matched (HTTP 401) on REPEATER POST /api/logout`
   - INFO `Ignored: POST /api/logout matched the ignore pattern; no re-login`
3. Remove the `X-Corestra-User` header from that Repeater tab. The [Live resend](Authentication#live-resend) policy already stopped Corestra from logging in again and replaying the logout.

## When Burp's window freezes

When something holds Burp's UI thread for more than half a second, the Log gets one entry (area Extension, source **Burp UI**) once the window answers again:

- **WARN** `UI blocked 1.6 s · ChooserPopup.show (ChooserPopup.java:267)`: caused by Corestra, with the method's name. The details hold the stack; copy this entry when you report the problem.
- **DEBUG** `UI blocked 1.6 s, not by Corestra`: caused by Burp or another extension.

A freeze over 10 seconds also gets a "still blocked" entry. The Log lives in memory only: if you have to end Burp while it is frozen, the entry is lost.

## Limits and gotchas

- In memory only: the newest 5,000 entries, messages up to 16 KB and details up to 32 KB. Never saved with the project; empty after the extension reloads.
- Request and response bodies are not logged; use Burp's Logger or HTTP history.
- Only consecutive identical entries collapse.

## See also

- [Session Handler](Session-Handler#live-re-login-when-the-session-is-lost)
- [Authentication](Authentication)
- [Manual Testing](Manual-Testing)
- [Troubleshooting](Troubleshooting)
