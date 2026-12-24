**English** · [Tiếng Việt](VI-Watch)

# Watch

The **Watch** view (icon rail at Corestra's right edge, `Ctrl+Alt+W`) checks what a Repeater request really changed on the server. Before the request goes out, Corestra sends a read-only "probe" request (for example `GET /api/accounts`) and records some values; after the response arrives it probes again until the values stop changing, compares BEFORE with AFTER, and checks your expectations (for example "balance went down by exactly the amount plus a 1.1% fee"). Use it for business-logic tests: transfers, refunds, coupons, quotas, stock counts, anything where the HTTP response alone does not prove what happened.

## Before you start

- Watch works on **Repeater traffic only**. Proxy, Intruder, Scanner and Corestra's own requests are never watched.
- You need a read-only endpoint that shows the state you care about (balance, cart, quota...). Find it in Proxy history first.
- Read [Flowise Extract and Inject](Flowise-Extract-and-Inject) if you are new to JSON paths and regex selectors; Watch uses the same syntax.

## How a watched request runs

```text
Repeater Send
  -> first enabled watch whose scope matches (list order)
  -> read request variables from the live request
  -> BEFORE: send the probe (Cookie/Authorization copied from the live request)
  -> live request is sent (Auto Trigger, if any, runs as usual)
  -> response arrives (Auto Trigger downstream steps finish first)
  -> AFTER: probe again, repeat until values are stable
  -> compare, check expectations, decorate the Repeater response, add a row to the History tab
```

The Repeater send waits for the BEFORE probe (up to **Probe timeout**) and the response waits for the AFTER probes (up to **Settle max** plus probe time). Expect Repeater to feel slower while a watch is enabled.

## Create a watch (worked example)

Scenario: Alice transfers money on `app.example.com`. The transfer request is:

```http
POST /api/transfer HTTP/1.1
Host: app.example.com
Content-Type: application/json
Cookie: session=alice-fake-session

{"fromAccount":"1001","toAccount":"3003","amount":500000}
```

The state endpoint `GET /api/accounts` returns:

```json
{"accounts":[{"accountNo":"1001","balance":"1,250,000"},{"accountNo":"2002","balance":"80,000"}]}
```

The bank charges a 1.1% fee with a minimum of 5000, so account `1001` should go down by `500000 + max(500000 * 0.011, 5000) = 505500`, and account `2002` should not move.

1. Open **Watch**. In the **Watches** list, right-click and choose **Add watch**. A new disabled watch named `Watch 1` is selected.
2. **General** tab: set **Name** to `Transfer balance`. **Methods**: `POST` (comma list, empty = any). **Host regex**: `app\.example\.com`. **Path regex**: `^/api/transfer`. Leave **Enabled** unticked for now.
3. **Probe** tab:
   - **Host** `app.example.com`, **Port** `443`, tick **HTTPS**.
   - **Inherit headers**: keep `Cookie, Authorization` (the default). These headers are copied from the live Repeater request, so the probe sees the same user.
   - In the request editor type the probe:

     ```http
     GET /api/accounts HTTP/1.1
     Host: app.example.com
     Accept: application/json
     ```

4. **Request variables** tab: right-click **Add variable**. The default row is already what we need: **Variable** `amount`, **Type** `JSON_PATH`, **Selector / name / regex** `$.amount`.
5. **Observations** tab: right-click **Add observation** and set:
   - **Name** `balance`, **Source** `JSON_COLLECTION`
   - **Items path** `$.accounts`, **Key path** `accountNo`, **Value path** `balance`
   - **Value type** `NUMBER`, **Auto number** ticked

   This creates one key per account: `balance[1001]`, `balance[2002]`.
6. **Expectations** tab: right-click **Add expectation** twice:

   | On | Key glob | Type | Expression | Expression 2 | Tolerance |
   | --- | --- | --- | --- | --- | --- |
   | yes | `balance[1001]` | `DELTA_EQUALS` | `-{{amount}} - max({{amount}} * 0.011, 5000)` | | |
   | yes | `balance[2002]` | `UNCHANGED` | | | |

7. **Display & timing** tab: keep **Response headers (X-Corestra-Watch\*)** and **Burp notes + highlight** ticked (the defaults). Timing defaults are fine for most apps.
8. Click **Save**. Errors are listed under the buttons ("Not saved: ..."); warnings save anyway ("Saved with warnings: ...").
9. Tick the **On** checkbox of the watch in the list (or **Enabled** on **General**, then **Save**). Corestra refuses to enable a watch that has no probe or no observation and shows why.
10. In Repeater, send Alice's transfer. The response gets headers such as:

    ```text
    X-Corestra-Watch: PASS changed=1 fail=0 settled=yes 700ms
    X-Corestra-Watch-1: balance[1001] 1,250,000 -> 744,500 d=-505500 [delta -505500 == expected ...] OK
    X-Corestra-Watch-2: balance[2002] 80,000 -> 80,000 d=0 [UNCHANGED: '80,000'] OK
    ```

    The Repeater item is highlighted green and the same result appears on the **History** tab of the Watch view.

## Check the probe before enabling

On **Definition → Probe** click **Test probe**. It sends the probe as currently edited (unsaved edits included) in the background and fills the table with **Key**, **Raw value** and **Parsed number**, plus errors such as `body is not valid JSON` or `items path matched no elements`.

**Test probe** reuses the request variables and inherited headers of the last live request this watch matched (Repeater or a Manual Testing send); the message under the table names that request. Before the watch has seen any request it sends without them, so:

- a probe that uses `{{name}}` placeholders fails with `unresolved probe placeholder(s)` until one matching request has gone through;
- an authenticated probe then needs a header in the template. Adding `Cookie: session=alice-fake-session` to the probe template is safe: at live time the inherited `Cookie` from the Repeater request replaces a template header with the same name.

## Check on demand (Console)

The **Console** tab probes whenever you want, without sending a Repeater request:

- **Context** picks whose request context the probe uses (the last live request by default); **Run on manual sends** also runs the watch around Manual Testing sends (results show the source `Manual · <actor>`; **Probe as** picks whose headers the probe inherits).
- **Snapshot baseline** records the current values; **Check now** (`F5`, customizable) probes again; **Poll** repeats every 5 s, 30 s or 1 min (Off stops).
- The **Timeline** shows every capture (baseline, changed, same, failed). Compare **vs baseline**, **vs previous** or **pick 2** (click a point, Ctrl+click the second). A point is red (failed) when any account could not be read.
- **Observed keys** lists Baseline / Now / Δ / Expect / Result for your observations (**Changed** or **All** rows).
- **Probe response diff** (JSON or Raw) lists every path that changed between the two captures (with several accounts, pick whose response; accounts that changed are marked); select a row and click **Watch this JSON path** to add it as an observation, or **Send both to Comparer**.

Console checks send only the probe, never the watched request.

## Read the results

The **History** tab keeps the last 200 results (runtime only; right-click **Clear results**); its title shows the count. Columns: **Time**, **Source** (Repeater, Manual Testing lane, Baseline, Check now, Poll), **Watch**, **Status**, **Summary**. Selecting a row shows **Key**, **Before**, **After**, **Delta**, **Verdict**, **Explanation** and the notes (errors, auto-trigger notes).

| Status | Meaning | Highlight |
| --- | --- | --- |
| `PASS` | Every enabled expectation matched at least one key and passed | green |
| `FAIL` | An expectation failed, or an enabled expectation matched no key at all | red |
| `CHANGED` | No expectation applied, and some value changed | yellow |
| `NO_CHANGE` | No expectation applied, and nothing changed | none |
| `ERROR` | BEFORE or AFTER produced no values, or an expectation could not be computed (missing variable, non-numeric value) | red |

Row verdicts: `OK`, `FAIL`, `INFO` (no expectation for this key), `ERROR`.

"Settled" means the AFTER values stayed identical for **Stable captures needed** probes in a row. `settled=no` means they were still changing when **Settle max** ran out; the result uses the last good capture and adds a note like `AFTER still changing after 9 captures in 6000 ms`.

## Reference: probe and variables

| Field | Behaviour |
| --- | --- |
| **Methods** | Comma list, upper-cased. Empty = any method. Default for a new watch: `POST`. |
| **Host regex** | Java regex, searched (not full match) in the host, case-insensitive. Blank = any host. |
| **Path regex** | Java regex, searched in path + query, case-sensitive. Blank = any path. |
| **Host / Port / HTTPS** | Where the probe is sent. Host is required when the editor has a request. |
| **Inherit headers** | Header names copied from the live request (after Session Handler injection). `Host` and `Content-Length` are never inherited. An inherited header replaces a template header of the same name. |
| Probe editor | Raw HTTP request. `{{name}}` is replaced literally with a request variable; an unknown placeholder fails the probe without sending. Leave it empty for "no probe" (the watch cannot be enabled). |

Request variables read the **live Repeater request** only. Columns: **On**, **Variable**, **Type**, **Selector / name / regex**, **Regex source**, **Group**.

| Type | Selector example |
| --- | --- |
| `JSON_PATH` | `$.amount`, `pointer:/amount`, `amount` |
| `REGEX` | `amount=(\d+)` with **Regex source** `BODY`, `HEADERS` or `FULL_MESSAGE` and **Group** `1` |
| `HEADER` | `X-Request-Id` |
| `COOKIE` | `session` |
| `BODY_TEXT` | (no selector) |

Variable names: letters, digits, `_ . -`, not starting with a digit, unique per watch. A variable that cannot be extracted is skipped and noted; expectations that use it then end in `ERROR`.

## Reference: observations

Columns: **Name**, **Source**, **Selector / regex**, **Items path**, **Key path**, **Value path**, **Value type**, **Auto number**, **Decimal sep**, **Group sep**, **Minor-unit scale**, **Strip regex**. Cells that do not apply to the chosen source are disabled.

| Source | Keys produced | Settings |
| --- | --- | --- |
| `JSON_SELECTOR` | `name` | **Selector / regex**: `$.wallet.balance`, `pointer:/wallet/balance` or `wallet.balance`. Must select one value. |
| `JSON_COLLECTION` | `name[key]` per array element | **Items path** (JSONPath to the array; `$.` is added if missing), **Key path** and **Value path** are dot paths inside each element (`accountNo`, `balance.available`). |
| `REGEX` | `name` | Regex over the probe **body**. Uses named group `value` if present, else group 1. |
| `REGEX_COLLECTION` | `name[key]` per match | Regex with named groups `(?<key>...)` and `(?<value>...)`, e.g. `"id":"(?<key>\d+)","qty":(?<value>\d+)`. |

Names must be unique and must not contain `[` or `]`. Collections stop after 10,000 elements (noted). Duplicate keys keep the first value.

**Value type** `NUMBER` parses the value as an exact decimal (never floating point); `TEXT` compares raw text. A NUMBER that does not parse keeps its raw text and makes numeric expectations `ERROR`.

Number parsing:

| Setting | Effect |
| --- | --- |
| **Auto number** ticked (default) | Separators are guessed: if both `.` and `,` appear, the last one is the decimal point (`1.234.567,89` -> 1234567.89); one kind repeated is grouping (`1,234,567`); a single separator followed by exactly three digits is grouping (`1,234` -> 1234), otherwise decimal (`12,34` -> 12.34). |
| **Decimal sep** / **Group sep** | Used when **Auto number** is off. |
| **Minor-unit scale** | Divide by 10^n (0-8). `123456` with scale 2 -> `1234.56` (amounts stored in cents). |
| **Strip regex** | Removed before parsing. Default `[^0-9.,\-]` drops currency signs like `VND` or `$`. |

`(1,000)` is read as -1000, and a trailing minus (`500-`) is negative. JSON numbers are read as written (`1.234` in JSON stays 1.234).

## Reference: expectations

Columns: **On**, **Key glob**, **Type**, **Expression**, **Expression 2**, **Tolerance**. A key glob matches snapshot keys with `*` (any run of characters) and `?` (one character): `balance[*]`, `balance[10??]`, `total`.

| Type | Passes when | Needs |
| --- | --- | --- |
| `CHANGED` | value differs (or appears/disappears) | nothing |
| `UNCHANGED` | value identical | nothing |
| `DELTA_EQUALS` | `after - before = Expression`, within **Tolerance** | Expression; optional Tolerance (non-negative decimal) |
| `DELTA_BETWEEN` | `Expression <= after - before <= Expression 2` | both bounds |
| `AFTER_AT_LEAST` | `after >= Expression` | Expression |

Expression grammar (also shown in the **Expression grammar** box): exact decimals, `+ - * /`, parentheses, unary minus, `min(a,b)`, `max(a,b)`, `abs(a)`, `round(a,scale)` (half-up). Variables: request variables as `{{amount}}` or bare `amount`, plus `before` and `after` of the key being checked.

```text
DELTA_EQUALS    -{{amount}}                                   exact debit, no fee
DELTA_EQUALS    -{{amount}} - max({{amount}} * 0.011, 5000)   debit plus fee
DELTA_BETWEEN   -{{amount}} - 10000   and   -{{amount}}       fee up to 10000
AFTER_AT_LEAST  0                                             balance never negative
DELTA_EQUALS    round(before * 0.05, 0)                       5% interest credited
```

A placeholder that is not a request variable of this watch only gives a save warning, but evaluates to `ERROR` at run time.

## Reference: display and timing

**Display & timing** > "Show the result on the Repeater response (any combination)":

| Option | What Repeater shows |
| --- | --- |
| **Response headers (X-Corestra-Watch\*)** (default on) | `X-Corestra-Watch: <STATUS> changed=<n> fail=<n> settled=<yes/no> <ms>ms`, then `X-Corestra-Watch-1`... one per key (max 20, then `X-Corestra-Watch-More`), and `X-Corestra-Watch-Note-<n>` per note (max 10). ASCII only. |
| **JSON envelope {"corestraWatch":…,"response":…}** | Body replaced by `{"corestraWatch":{status, rows, errors, notes...},"response":<original JSON>}`. If the body is not JSON, the text block is used instead and a note says so. |
| **Text block prepended to the body** | A readable `[Corestra Watch] ...` block, a blank line, then the original body. |
| **Burp notes + highlight** (default on) | Notes get `Watch <name>: <STATUS> ...`; highlight red (FAIL/ERROR), green (PASS), yellow (CHANGED). |

| Timing field | Default | Range | Meaning |
| --- | --- | --- | --- |
| **Probe timeout (ms)** | 5000 | 500-60000 | Max time for one probe. |
| **Settle interval (ms)** | 700 | 100-30000 | Pause between AFTER probes. |
| **Stable captures needed** | 2 | 1-10 | Identical AFTER captures in a row to call it settled. 1 = take the first AFTER. |
| **Settle max (ms, 0 = no re-capture)** | 6000 | 0-300000 | Stop re-probing after this long and report `settled=no`. |
| **Downstream flow wait (ms)** | 60000 | 1000-600000 | When the request starts an Auto Trigger, max wait for its downstream steps before AFTER. |

## Board, several accounts, Run and Transfers (v0.43–v0.44)

The view has two modes at the top: **Board** (default once a watch exists) and **Configure** (one tab per watch over the editor; `+` new, double-click rename, drag to reorder, right-click Duplicate / Delete). With no watch it shows **+ New watch**.

**Board.** One row per enabled watch. The left cell shows status, last run time and the triggering request (`POST /api/transfer (alice)`), **▶** Check now and **⟳** auto refresh (Off / 5 s / 30 s / 1 min, off by default, one watch at a time). Then one tile per observation, one line per account: the value after the last request and that request's own change (`▲ +3` / `▼ -50` / `=`), `➜` marking the sender, a sparkline per account, a green/red edge from the expectations and a short flash on change. A later poll that reads a different value adds `now X`; a value that could not be read says `not read`, never `0`. Above the tiles, chips show that request's parameters (request variables first, then query/body parameters; cookies left out).

**Several accounts.** General › **Accounts** ticks up to 8 Auth Profiles. Each run probes once per account, in turn, with the session of the account's linked Session profile (enable it in Session Handler), like a fixed Manual Testing lane. The sender is recognised from `X-Corestra-User` or the session the Session Handler applied. Expectations get **Applies to**: All accounts / Triggering account / Other accounts.

**Run and Transfers.** Click a Board row to open, under it, Console · **Run** · **Transfers** · History.
- **Run**: the newest request (or the History row you pick): one line per account with before, after and Δ per observation.
- **Transfers**: one line per request, newest first: time, request, sender, parameters, then a signed Δ per account and observation (`alice Δ balance_khr -10`, `bob Δ balance_usd +0.0024`). **Hide unchanged columns** is on by default; sort by any column; right-click **Copy all as CSV**.

Corestra never converts currencies or decides whether a transfer was right. Read the parameters as "what was asked" and the Δ columns as "what each account actually lost or gained":

| Request | Transfers row | What it shows |
| --- | --- | --- |
| alice → bob 10 KHR as USD | alice −10, bob +0.0024 USD | compare with your own rate: rounding loss? |
| alice → bob 10 KHR | alice −10, carol +10 | money landed on the wrong account |
| alice → bob 10 KHR | alice −20, bob +10 | double debit |
| alice → bob 10 KHR | alice −10, bob +9.5 | a fee nobody asked for |

## Manage watches

Right-click the **Watches** list: **Add watch**, **Edit** (jumps to **General**), **Duplicate** (copies the last saved version, disabled, named "(copy)"), **Delete** and **Clear all…**. Rows in the **Request variables**, **Observations** and **Expectations** tables are edited in place (double-click a cell); right-click for **Add variable** / **Add observation** / **Add expectation**, **Move up**, **Move down**, **Remove** (or the Delete key) and **Clear all…**. Switching to another watch with unsaved edits asks "Discard unsaved changes...?". **Revert** reloads the saved version.

Watches are saved in the Burp project, included in **Project** import/export (sanitized and exclude-secrets exports also sanitize the probe request), and removed by project data cleanup. Results and snapshots are never saved.

## Limits and gotchas

- Only the **first** enabled watch whose scope matches is used, in list order. Put specific watches above general ones.
- A watch never changes the request that is sent. It can change the **response Repeater shows** (headers, envelope, text block): remember this when you copy the response elsewhere.
- Watch is not atomic. Other users, background jobs or your own parallel requests between BEFORE and AFTER show up as changes. Test on quiet accounts.
- Probe failures (timeout, non-2xx status, unparseable body) are recorded as errors; if BEFORE or AFTER has no values at all, the status is `ERROR` and no expectation is checked.
- An enabled expectation whose glob matches no key makes the result `FAIL` (a mistyped glob or a vanished account must not pass silently).
- If an Auto Trigger rewrites a request variable in the request it sends, expectations still use the value read before (a note says so). If the Auto Trigger stops the request, the watch is skipped.
- Probes are Corestra traffic: Session Handler, Auto Trigger, Global Retry and Watch do not process them again. They are sent directly, not through the proxy pipeline.
- Pending watches waiting for a response are dropped after 10 minutes (max 256 at once).
- Use a real read-only endpoint for the probe. A probe with side effects runs at least twice per send.

## See also

- [Auto Trigger](Auto-Trigger): flows started by the watched request; Watch waits for their downstream steps.
- [Session Handler](Session-Handler): injects the Cookie/Authorization that the probe inherits.
- [Flowise Extract and Inject](Flowise-Extract-and-Inject): JSON path and regex selector syntax.
- [Global Retry](Global-Retry): retries happen before Watch sees the response.
- [Project Settings and Hotkeys](Project-Settings-and-Hotkeys): project import/export.
