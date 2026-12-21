**English** · [Tiếng Việt](VI-Global-Retry)

# Global Retry

The **Global Retry** view (icon rail at Corestra's right edge, `Ctrl+Alt+G`) handles rate limits and blocks on live Burp traffic (Proxy, Repeater, Intruder, Scanner). For every response it decides: **retry** (wait, resend, give the Burp tool the new response), **stop** (deliver the response as is and mark it), or do nothing. Use it when a target throws 429/503 under load, or when you want WAF block pages flagged instead of silently mixed into your results.

## Before you start

- Global Retry is **off** by default. Nothing happens until you tick **Enable global retry** and click **Save**.
- It only sees traffic from Burp tools. Corestra's own requests (flows, Access Testing, Watch probes, its own resends) are never retried here; flows have their own retry actions, see [Flowise Conditions and Errors](Flowise-Conditions-and-Errors).
- A new profile only covers requests in Burp's target scope, so set **Target > Scope** first.

## How it decides

```text
Profiles (which requests)          tried left to right; the first enabled profile that covers the request is used
 └─ Rules (what to do)             tried top to bottom on every response; the first match decides
     └─ Conditions                 same Group number = AND, different groups = OR
```

- No profile covers the request: nothing happens.
- No rule matches the response: it is delivered unchanged and nothing is noted.
- A **STOP** rule matches: the response is delivered unchanged, noted and optionally highlighted.
- A **RETRY** rule matches: Corestra waits, resends the same request, and checks the new response against the rules again. It ends when a resend matches no rule (recovered), matches a STOP rule, or a limit is reached.

## Set it up (worked example)

`api.example.com` returns `429` with `Retry-After` when you browse fast, sits behind Cloudflare, and `/api/v2/orders` sometimes returns `502`.

1. Open **Global Retry**. The profiles are a **tab strip** above the form, in priority order (leftmost is tried first); the dot is green when the profile is enabled, grey when off. It already has a `Default` profile (Proxy, Repeater and Intruder, in scope, retry 429/503). With no profile at all the view shows a **No retry profiles** card with **+ New profile**.
2. Click the **+** tab to add a profile (double-click a tab to rename it inline: Enter saves, Esc cancels; right-click a tab for Rename, Duplicate, Move left / right, Delete…, Clear all…). Open the **Scope & limits** tab:
   - **Name:** `API`, tick **Profile enabled**.
   - **Tools:** tick **PROXY**, **REPEATER**, **INTRUDER** (leave **SCANNER** off, see limits).
   - Tick **Only requests in Burp's target scope**.
   - **Host regex:** `api\.example\.com` (full match, case-insensitive).
   - **Path regex:** leave blank. **Methods:** leave blank.
   - Waiting: **Max retries:** `3`, **Max total wait (s):** `60`, **Base delay (ms):** `1000`, **Max per wait (ms):** `30000`, **Multiplier:** `2`. Keep **Honor Retry-After header (when the rule has no fixed delay)** and **Host cooldown: hold other requests to a host while it is being retried** ticked.
3. Drag the `API` tab left of `Default` (or right-click it > **Move left**). Specific profiles must come before catch-all ones.
4. Open the **Rules** tab. The profile already has `Rate limited (429/503)`. Click **Add preset...** and add, in this order (each new rule goes below the selected one):
   1. **Cloudflare challenge (stop)**
   2. **Cloudflare WAF block (stop)**
   3. **Rate limited (429/503)** (already there; select it and use **Move up** / **Move down** to place it here)
   4. **Gateway error (502/504)**
   5. **Application 403 (stop)**
5. Select **Gateway error (502/504)**. In **Selected rule** set **Max retries:** `2` and **Delay ms:** `2000`. Because a retried POST can create a second order, add a condition: right-click the conditions table, **Add condition (AND)**, set **Source** `REQUEST_METHOD`, **Operator** `IN`, **Value** `GET, HEAD`.
6. Open the **Test** tab. Set **Tool:** `REPEATER`, **Method:** `GET`, **Host:** `api.example.com`, **Path:** `/api/v2/orders`, keep **In Burp scope** ticked, paste a real response and click **Evaluate**:

   ```http
   HTTP/1.1 429 Too Many Requests
   Retry-After: 5
   Content-Type: text/plain

   slow down
   ```

   The result shows the chosen profile, the matching rule, why it matched, and the first wait (here 5000 ms from `Retry-After`). Nothing is sent, and unsaved edits are used.
7. Tick **Enable global retry** and click **Save**. The status line shows something like `Saved. Enabled — 2 of 2 profiles active`.
8. Browse through Proxy. A throttled request now reaches the browser or Repeater with the final response, and its notes say what happened.

## Build your own rule

1. Select a profile, open **Rules**, right-click the rule table and choose **Add rule** (a RETRY rule named `New rule` with `status = "429"` is created).
2. In **Selected rule** set **Name:**, **Action:** (`RETRY` or `STOP`), optionally **Delay ms:** (fixed wait; blank = profile backoff), **Max retries:** (blank = profile value) and **Highlight:**.
3. Edit the conditions table. Right-click **Add condition (AND)** adds a row to the selected row's group; **Add OR group** starts a new group.
4. Check the combined expression shown under the table, for example:

   ```text
   (status = "403" AND header[Server] contains "cloudflare")
   OR (status = "403" AND json[error.code] = "FORBIDDEN")
   ```

5. Click **Save**.

Example: an API that returns `403 {"error":{"retryable":true}}` while a token is propagating. Add a RETRY rule with `RESPONSE_JSON_PATH`, selector `$.error.retryable`, `EQUALS`, `true`, and place it **above** `Application 403`.

## Reference: profile fields (Scope & limits)

| Field | Default (new profile) | Notes |
| --- | --- | --- |
| **Name:** / **Profile enabled** | `Profile N`, on | Name appears in response notes. |
| **Tools:** | PROXY, REPEATER, INTRUDER | An enabled profile needs at least one tool. |
| **Only requests in Burp's target scope** | on | |
| **Host regex:** | blank = any | Full match, case-insensitive (`api\.example\.com`, `.*\.example\.com`). |
| **Path regex:** | blank = any | Searched in path including query, case-sensitive (`^/api/`). |
| **Methods:** | blank = any | Comma or space list. |
| **Max retries:** | 3 | 1-10 resends per request. |
| **Max total wait (s):** | 60 | 1-300. If the next wait would exceed it, Corestra gives up. |
| **Base delay (ms):** / **Max per wait (ms):** / **Multiplier:** | 1000 / 30000 / 2 | Backoff wait = `base × multiplier^n` (n = resends so far), capped by Max per wait. Delays 0-300000 ms, multiplier 1-10. |
| **Honor Retry-After header (when the rule has no fixed delay)** | on | Seconds or HTTP-date. |
| **Host cooldown: hold other requests to a host while it is being retried** | on | Other requests to the same host (and port) wait before being sent, up to the profile's total wait. |

Wait order for a RETRY: the rule's **Delay ms** if set, else `Retry-After` (if honored and present), else backoff.

## Reference: conditions

Columns: **On**, **Group**, **Source**, **Header / JSON path**, **Operator**, **Value**, **Case**, **Not**.

| Source | Reads | Shown in expression as |
| --- | --- | --- |
| `STATUS` | response status code | `status` |
| `RESPONSE_HEADER` | first response header with that name (absent if missing) | `header[Name]` |
| `RESPONSE_HEADERS` | status line + headers | `headers` |
| `RESPONSE_BODY` | body text | `body` |
| `RESPONSE_FULL_MESSAGE` | status line, headers, blank line, body | `response` |
| `RESPONSE_JSON_PATH` | value(s) selected from a JSON body, e.g. `$.error.code`, `items[*].id` | `json[...]` |
| `BODY_LENGTH` | body length in characters | `body.length` |
| `REQUEST_METHOD` | request method | `method` |
| `REQUEST_PATH` | request path including query | `path` |
| `REQUEST_HEADER` | first request header with that name | `request.header[Name]` |

| Operator | Value |
| --- | --- |
| `EQUALS`, `NOT_EQUALS` | text (trimmed) |
| `CONTAINS`, `NOT_CONTAINS` | text |
| `MATCHES_REGEX` | Java regex, searched |
| `IN` | comma list, e.g. `429, 503` |
| `NUMERIC_GT`, `NUMERIC_GTE`, `NUMERIC_LT`, `NUMERIC_LTE` | number |
| `EXISTS`, `NOT_EXISTS` | none |

Text and regex comparisons ignore case unless **Case** is ticked. **Not** inverts one condition. With a JSON path that selects several values, positive operators match if any value matches; `NOT_EQUALS` / `NOT_CONTAINS` match only if no value has the property.

## Reference: presets

**Add preset...** inserts a ready-made rule below the selected one.

| Preset | Action | Matches |
| --- | --- | --- |
| Rate limited (429/503) | RETRY | status IN 429, 503 |
| Retry-After header present | RETRY | `Retry-After` exists |
| Cloudflare rate limit (1015) | RETRY, fixed 10 s | 429 and `Server` contains cloudflare |
| Cloudflare challenge (stop) | STOP, orange | `cf-mitigated: challenge`, or 403/503 + cloudflare + "Just a moment" / challenge-platform |
| Cloudflare WAF block (stop) | STOP, red | 403 + cloudflare + "Attention Required" or error 1006-1020 |
| AWS WAF / CloudFront block (stop) | STOP, red | 403 + "Request blocked", or 403 + `X-Cache: Error from cloudfront` |
| Akamai block (stop) | STOP, red | 403 + "Access Denied" + reference number |
| Imperva / Incapsula block (stop) | STOP, red | "Incapsula incident ID", or 403 + `X-Iinfo` |
| F5 BIG-IP ASM block (stop) | STOP, red | "The requested URL was rejected" |
| Gateway error (502/504) | RETRY | status IN 502, 504 |
| Application 403 (stop) | STOP | any 403 (put it last) |

Order 403 rules from specific to general: challenge, WAF signatures, retryable application errors, then **Application 403**. WAF signatures vary between deployments, so test presets against a real response in **Test** before relying on them.

## What you see in Burp

The Burp tool receives the final response. Response **Notes** record the outcome:

```text
Corestra retry [API]: 2 resends (rule 'Rate limited (429/503)'), waited 3.0s, final status 200 - recovered
Corestra retry [API]: rule 'Cloudflare WAF block' - stop, not retried
Corestra retry [API]: 3 resends (rule 'Rate limited (429/503)'), waited 7.0s, final status 429 - gave up: max retries
Corestra retry [API]: rule 'Rate limited (429/503)' - not retried (wait budget)
```

A rule's **Highlight:** colour is applied when that rule decides the final outcome: a STOP rule, or a RETRY rule that gave up (max retries, wait budget). A recovered response is noted but not highlighted. Resends go directly (not through the proxy pipeline) as Corestra traffic: they appear in Logger as Extensions traffic, and Session Handler and Auto Trigger do not process them again. Global Retry runs before the Session Handler and Auto Trigger, so they see the final response: if the session is still lost after retrying, live re-login still runs.

**Save** (or **Ctrl+S**) stores the configuration in project settings (carried by project export/import). While the form holds edits not saved yet, the view shows a **Not saved** pill and Esc or a click outside only hides it, keeping the edits. **Revert** drops unsaved edits; **Load defaults** puts the default configuration in the form (click **Save** to keep it). Projects saved with the older single-policy format are migrated into one `Default` profile.

## Limits and gotchas

- **No response, no retry.** Timeouts, connection resets and WAFs that drop the connection never reach the response handler.
- **Scanner:** retry waits add to the response time Scanner measures and can cause false positives in time-based checks (blind SQLi). Only tick **SCANNER** if you accept that.
- **Non-idempotent methods:** retrying POST/PUT/DELETE on `5xx` can repeat a side effect. Limit **Methods:** or add a `REQUEST_METHOD` condition. `429` is usually safe.
- **Blocks repeat.** Signature blocks, challenges and IP bans return the same page on resend: use STOP rules, not RETRY.
- The Burp tool's thread is held while waiting. Unloading the extension releases every waiting request at once.
- Burp's history shows the original request; the resend is the same request (as sent, including session injection).
- Enabling the master switch requires at least one enabled profile; invalid regexes and out-of-range numbers are rejected on **Save**.
- Switching away from the tab keeps unsaved edits; the form only reloads from storage when it has no unsaved changes.

## See also

- [Session Handler](Session-Handler): live re-login after a retried response still shows a lost session.
- [Auto Trigger](Auto-Trigger): sees the final, retried response.
- [Flowise Conditions and Errors](Flowise-Conditions-and-Errors): retry actions inside flows.
- [Project Settings and Hotkeys](Project-Settings-and-Hotkeys): send mode and project export.
- [Troubleshooting](Troubleshooting)
