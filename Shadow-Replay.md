**English** · [Tiếng Việt](VI-Shadow-Replay)

# Shadow Replay

The **Shadow** view replays the requests you make through Burp as other actors and lines up the responses, like Autorize but with Corestra's Auth Profiles. Browse the application as one user; Shadow quietly sends the same requests as Bob, an admin or Anonymous, and shows where they got the same answer.

## Before you start

- Create an Auth Provider and one Auth Profile per actor in [Authentication](Authentication). Each Auth Provider already has an **Anonymous** profile.
- Shadow is **off** by default. Every replay is a real request to the target, once per actor: keep the default safe methods unless you are sure.
- If the target answers `401` with `WWW-Authenticate: Basic`/`NTLM`/`Negotiate`, turn off Burp's platform-authentication prompt first (see [Limits and gotchas](#limits-and-gotchas)).

## Open the view

Click the two-person icon in the **Live traffic** group of the right-edge icon rail. Like Watch and Log, it stays open when you switch tabs. The rail count is the number of result rows added since you last looked. The view has two tabs: **Settings** and **Results**.

## Settings

| Setting | Meaning |
| --- | --- |
| **Replay as** | One row per Auth Profile (avatar, name, role; "off" when the profile is disabled). Switch on the actors to replay as (up to 12); ↑/↓ set the column order. An Auth Provider's **Anonymous** profile sends the request with the auth removed. Saved as soon as you switch. |
| **Traffic from** | Source tools, as chips. Default: **Proxy** only. Saved at once. |
| **Scope** | **Burp's target scope**, or a host list (`*.example.com` also matches `example.com` and every subdomain). |
| **Methods** | Chips; saved at once. Default GET, HEAD, OPTIONS. Selecting POST/PUT/PATCH/DELETE asks first: every captured request of that method is sent again once per actor and can create, change or delete data. |
| **Skip extensions** / **Skip content types** | Static assets, by file extension and by response `Content-Type` prefix (type one, then Enter). |
| **Compare** | Ignore rules for the body comparison, in the Manual Testing Compare format (**Edit ignore rules…**); the built-ins (timestamps, request ids, CSRF) always apply. |
| **Dedupe** / **Queue** | The same method + path template + body is replayed once per window (ids in the path and query values do not count); queue size (a full queue drops new requests and counts them); concurrency; delay between two sends to one host. |

Scope, skip lists, Compare, Dedupe and Queue wait for **Save** (or **Ctrl+S**). While they are not saved the view shows **Not saved**; **Revert** drops them. Then turn the **Shadow replay** switch on and browse.

## What each replay does

1. Logs the actor in when its state is missing or stale (as Access Testing runs do). A failed login makes that actor's cell `!` with the reason.
2. Removes the captured identity: the header, cookie and query names the provider sets, the names in the actor's own state, and well-known ones (`Authorization`, `X-Api-Key`, session cookies, [platform login cookies](Session-Handler#strip-captured-identity)…). `X-Corestra-User` and `X-PwnFox-Color` are removed too.
3. Applies the actor's auth: provider rules, manual headers/cookies, AWS SigV4 signing last. Anonymous only removes. When that changed the body (for example a removed `access_token` form field), `Content-Length` is recomputed.
4. Sends straight through Burp (never through Proxy Pipeline) as Corestra traffic: Session Handler, Auto Trigger, Watch and Shadow itself never process it. Logger lists it as Extensions traffic.

Live traffic is never changed or delayed: Shadow only reads the finished exchange and queues it.

## Read the results

One row per original request, newest first: method, URL, original status · length, then one column per actor:

| Mark | Meaning |
| --- | --- |
| `=` | Same status and equal body after the ignore rules |
| `≈` | Same status class (2xx, 4xx…), another body |
| `≠` | Another status class |
| `!` | Not sent (the reason is in the tooltip and the detail line) |
| `…` | Waiting |

There is **no automatic verdict** and no Burp issue: an `=` for a user who should not see that data is what you check.

- Filters: host, actor, and **All | Same as original | Different** (Different = any mark other than `=` and `…`). Each actor cell is a coloured pill: mark, status · length.
- Selecting a row shows the original and the chosen actor's request/response side by side in Burp editors.
- Right-click: **Send to Repeater…** (the original or any actor's request), **Send to Manual Testing…**, **Remove**, **Clear all**.
- The header shows queued, running, replayed and dropped counts, and **Pause / Resume** (paused replays wait in the queue).

## Worked example

Alice browses `https://app.example.com/orders` in the Burp browser. Shadow is set to replay as Bob and Anonymous - Retail Web Login, GET only, Burp target scope.

1. `GET /api/orders/1001` (Alice's order) appears with Bob `≠ 403` and Anonymous `≠ 401`: expected.
2. `GET /api/orders/1001/invoice` appears with Bob `=`: Bob got exactly Alice's invoice. Select the row, compare the bodies, then right-click → **Send to Repeater…** → Bob's request to confirm by hand, or **Send to Manual Testing…** to build a repeatable check.
3. To keep the finding testable after a fix, turn it into an Access Testing row with **Test this request as other actors…** ([Access Testing Overview](Access-Testing-Overview#test-this-request-as-other-actors)).

## Limits and gotchas

- Memory only: at most 1,000 rows and 64 MB, oldest removed first; bodies are stored up to 256 KB each (the length column still shows the full size). Results are not saved with the project.
- Settings are saved with the project settings and travel with project export/import. An import never switches Shadow on: imported settings land switched off, and the import preview warns when they replay methods beyond GET/HEAD/OPTIONS or tools other than Proxy.
- HTTP/2 requests are replayed with an `HTTP/2` request line, as in Flowise; check Logger if the target only accepts HTTP/2.
- **Burp's "Authentication required" prompt**: a replayed request that gets `401` with `WWW-Authenticate: Basic`/`NTLM`/`Negotiate` (typical as Anonymous) makes Burp ask for platform credentials, and the replay waits until the prompt is closed (Shadow shows "running N" that never drops). Before replaying as other actors, untick **Burp > Settings > Network > HTTP > Platform authentication > Prompt for credentials on platform authentication failure**, or tell the prompt not to ask again for that host. Montoya offers no per-request way to suppress it.
- Each replay is a real request. Replaying POST/PUT/PATCH/DELETE repeats side effects once per actor.
- The CSRF token in a replayed request is still the original user's. With POST/PUT/PATCH/DELETE, a `403` or `419` may come from the CSRF check and not from access control.

## See also

- [Authentication](Authentication)
- [Access Testing Overview](Access-Testing-Overview)
- [Manual Testing](Manual-Testing)
- [GraphQL and WebSocket](GraphQL-and-WebSocket)
- [Troubleshooting](Troubleshooting)
