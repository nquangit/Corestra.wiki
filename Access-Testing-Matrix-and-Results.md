**English** · [Tiếng Việt](VI-Access-Testing-Matrix-and-Results)

# Access Testing Matrix and Results

The Matrix is where tests are defined and run: each row says "send this target as this actor with this data, and expect this outcome". This page covers editing rows, generating many rows at once, Evaluation Profiles, dry runs and plan safety, running plans and race tests, and reading Results and finding drafts.

## Before you start

- Read [Access Testing Overview](Access-Testing-Overview) and create at least two Auth Profiles, one Data Profile and one Template or Flow Target.
- Examples use `app.example.com`, users Alice and Bob (`CUSTOMER`) and Admin (`ADMIN`), template `Read account` (`GET /api/accounts/{{data.accountId}}`) and Data Profiles `Alice account` / `Bob account`.

## The Matrix tab

Toolbar: **Generate Matrix…**, **Run selected**, **Dry run**, **Start plan**, **Stop**, **Copy summary**, and a progress label.

Table columns: **Name**, **Target** (template name, or `Flow: <name>` for a Flow Target), **Target Auth**, **Data Profile**, **Expected**, **Enabled**, **Status** (last run status).

Right-click menu: **Add row…**, **Edit…**, **Duplicate**, **Suggest setup from flow…**, **Run**, **Run race…**, **Delete**, **Clear all…**.

## Edit a Matrix row

Right-click > **Add row…** or double-click a row opens **Add Matrix Row** / **Edit Matrix Row**.

Top: **Name**, **Target type** (`REQUEST_TEMPLATE` or `FLOW_TARGET`), **Enabled**.

Tab **Target**:

| Field | Meaning |
| --- | --- |
| Template | Target for `REQUEST_TEMPLATE` rows (disabled for Flow Target rows) |
| Flow target | Target for `FLOW_TARGET` rows (disabled for Template rows) |
| Target auth | Actor that sends the target request |
| Data profile | Object whose values fill `{{data.*}}` (may be empty) |
| Expected | `ALLOW`, `DENY`, `MASKED`, `READ_ONLY`, `REVIEW`, `CUSTOM` |
| Evaluation | Optional Evaluation Profile |
| Environment | Optional environment ID passed to auth acquisition. It does not create `env.*` variables. |

Tabs **Setup**, **Post-checks** and **Teardown** are described in [Access Testing Advanced](Access-Testing-Advanced). New rows start with Expected `REVIEW`; set it deliberately.

Expected values:

| Expected | Use when |
| --- | --- |
| `ALLOW` | The actor is entitled to the action |
| `DENY` | The actor must be refused |
| `MASKED` | The actor may read the response but sensitive fields must be hidden (needs an Evaluation Profile) |
| `READ_ONLY` | The actor may read but must not change state; prove it with post-checks |
| `REVIEW` | Policy unknown; always yields verdict `REVIEW` unless an Evaluation Profile or post-check decides |
| `CUSTOM` | Decided by an Evaluation Profile and/or post-checks |

`MASKED`, `READ_ONLY`, `REVIEW` and `CUSTOM` give verdict `REVIEW` from status codes alone. They only become `OK`/`SUSPICIOUS` through an Evaluation Profile or failing post-check assertions.

**Duplicate** copies everything, including Expected. After duplicating for another actor, re-check **Target auth**, **Data profile** and **Expected**.

## Generate rows

**Matrix > Generate Matrix…** proposes rows from Templates, Data Profiles and Auth Profiles. It works on Templates only; for flows use **Flow Targets > Create Matrix rows from flow…** ([Access Testing Flow Targets](Access-Testing-Flow-Targets)).

Fastest path for one request: **Test this request as other actors…** from any Burp request (see [Access Testing Overview](Access-Testing-Overview#test-this-request-as-other-actors)) creates the template, Data Profile and owner-vs-others rows, runs them and shows the outcome per actor.

1. Pick a **Strategy**.
2. Set **Expected result** defaults for each case: **Admin**, **Role escalation**, **Cross tenant**, **Cross branch**, **Maker self**, **Checker approval**, **Default review**.
3. Set **Keys and roles**: **Tenant key** (default `tenantId`), **Branch key** (`branchId`), **Maker role** (`MAKER`), **Checker role** (`CHECKER`), **Admin role** (`ADMIN`).
4. Narrow the **Templates**, **Data Profiles** and **Auth Profiles** lists (all selected by default; Ctrl-click to deselect).
5. Set filters: **Same role only**, **Same tenant only**, **Same branch only**, **Cross-tenant pairs**, **Cross-branch pairs**.
6. **OK** opens **Preview Generated Rows** (columns Add, Name, Template, Target Auth, Data Profile, Expected, Strategy, Reason, Confidence, Enabled). Untick **Add** to drop a row; edit **Expected** in place.
7. **OK** saves the selected rows **disabled**. A summary lists the row count, duplicates skipped, candidates skipped and warnings.

| Strategy | What it generates | Needs |
| --- | --- | --- |
| `OWNER_VS_OTHERS` | Owner ALLOW baseline, peers DENY, anonymous DENY, admin with the Admin expected | Data Profiles with an enabled owner |
| `ANONYMOUS_ACCESS` | Anonymous actor against each target | An Auth Profile whose name/role says anonymous, anon, guest or unauthenticated |
| `ROLE_ESCALATION` | Non-admin actors against each target | At least one non-admin, non-anonymous profile |
| `CROSS_ROLE` | Actors of different roles against owned data | Role labels on Auth Profiles |
| `MAKER_CHECKER` | Maker self-approval, checker approval, admin override | Profiles with the Maker/Checker roles; data owned by makers |
| `CROSS_TENANT` | Actors of another tenant against owned data | Tenant key in owners' Data Profiles |
| `CROSS_BRANCH` | Same for branches | Branch key in owners' Data Profiles |
| `OBJECT_OWNERSHIP_VARIANTS` | Ownership variants over the selected data | Owners plus tenant/branch metadata for the chosen filters |

How the generator reads your data:

- Admin and anonymous actors are recognised from whole words in the profile's name, ID or role: `admin`, `administrator`, `superuser`, `root`... and `anonymous`, `anon`, `guest`, `unauthenticated`. `Non-admin clerk` or `badminton` are not admins.
- An actor's tenant and branch come from the Data Profiles that actor owns. There is no tenant field on an Auth Profile.
- Duplicates are detected from template, target actor, data profile, scenario instance and setup config.
- Disabled templates are skipped with a warning. **Enable** captured or imported templates first.

Shortcut for one template: **Templates**, right-click > **Create owner-vs-others Matrix rows…**, choose **Admin expected**. Rows are saved disabled.

Generated rows are suggestions. The generator does not know your business rules: an admin may or may not be allowed to read every account, so keep `REVIEW` until you have checked.

## Evaluation Profiles

Status codes are not enough when the application answers `200 {"success":false,"error":"FORBIDDEN"}`. An Evaluation Profile teaches Corestra what allow and deny look like.

1. **Evaluation Profiles**, right-click > **Add evaluation profile**.
2. **Name** `Account permission`, **Enabled** ticked.
3. **Allow Indicators**:

   ```text
   JSON_PATH_EQUALS|success|true|Application success
   ```

4. **Deny Indicators**:

   ```text
   JSON_PATH_EQUALS|error|FORBIDDEN|Application deny
   STATUS_CODE_IN||401,403,404|HTTP deny
   ```

5. **OK**. Edit both rows and set **Evaluation** = `Account permission`. Run again and read **Reason**.

Line format: `TYPE|selector|expected value|name`, one per line.

| Type | Selector | Expected value |
| --- | --- | --- |
| `STATUS_CODE_IN` | empty | `200,201,204` or a range `200-299` |
| `BODY_CONTAINS` / `BODY_NOT_CONTAINS` | empty | Text to find / not find |
| `HEADER_EXISTS` | Header name | empty |
| `HEADER_VALUE_CONTAINS` | Header name | Text inside the header value |
| `JSON_PATH_EQUALS` | JSON path | Value as text (`true`, `42`, `FORBIDDEN`) |
| `JSON_PATH_EXISTS` / `JSON_PATH_NOT_EXISTS` | JSON path | empty |
| `BODY_MATCHES_REGEX` | empty | Regex searched in the body (not anchored) |
| `HEADER_VALUE_MATCHES_REGEX` | Header name | Regex |
| `JSON_PATH_MATCHES_REGEX` | JSON path | Regex; any match of the path counts |

JSON paths: `result.success`, `$.result.success`, `items[0].id`, `items[*].id` and `items.0.id` work. A field name applied to an array checks every element. Full JSONPath also works: filters (`$.items[?(@.owner=='bob')].id`), recursive descent (`$..id`), `['a.b']`. `null` counts as missing.

How a verdict is reached with a profile:

1. Inside each list, one matching indicator is enough (OR, not AND).
2. Deny is checked first. Deny matched: `OK` if Expected is `DENY`, otherwise `SUSPICIOUS`.
3. Allow matched: `OK` if Expected is `ALLOW`, otherwise `SUSPICIOUS`.
4. Nothing matched: fall back to the status-code table in [Access Testing Overview](Access-Testing-Overview).

So do not use `STATUS_CODE_IN||200|...` as the only allow indicator if denials also return 200. A disabled Evaluation Profile is ignored (status-only evaluation).

Bodies are read the way the application sends them: a `Content-Encoding: gzip`/`deflate` body is decoded, and JSON behind an XSSI prefix (`)]}'`, `while(1);`, `for(;;);`) or a JSONP callback is found. When the profile has JSON indicators and the body still is not JSON (an HTML error page, a binary file), a JSON value never counts as "absent": unless a text indicator decides, the verdict is `REVIEW` ("Response body is not JSON").

Row assertions stored on a matrix row (`assertions` in the project JSON) are checked against the target response too: a failed one makes a DENY/READ_ONLY/MASKED row `SUSPICIOUS` and other rows `REVIEW`. `CUSTOM` assertions are not checked automatically (a warning says so).

For `MASKED` rows, **Sensitive Fields** and **Masking Rules** are covered in [Access Testing Advanced](Access-Testing-Advanced).

## Dry run and plan safety

Tick **Dry run** in the Matrix toolbar before **Run selected** or **Start plan** to render without sending.

A dry run:

- renders the target, setup, post-check and teardown requests and reports unresolved variables and missing auth/data/template/scenario references,
- sends zero HTTP requests, so it does not log in, refresh, run setup or produce extracted values,
- ends with Status `COMPLETED` and Verdict `REVIEW` when everything rendered, or `INVALID` with `ERROR`/`NOT_RUN` when rendering failed.

When you click **Start plan**, a **Confirm Access Plan** (or **Confirm Dry Run**) dialog shows:

```text
Mode: Live HTTP Run
Enabled rows: 6
Rows with setup: 1
Rows with post-checks: 1
State-changing or consumable rows: 1
Warning: state-changing or consumable target templates are included.
Warning: post-checks will send additional HTTP requests.
```

plus a diagnostics table (Row, Severity, Category, Message). If diagnostics include errors you can still confirm, so read them first. Mark templates `STATE_CHANGING` / `CONSUMABLE` (template **Operation**, **State changing**, **Consumable**) so this summary is accurate; the flags never block or change a request.

## Run one row

1. Select a row.
2. **Run selected** (or right-click > **Run**).
3. A dialog shows `<Status> / <Verdict>` and the reason; the result is added to **Results**.

Disabled rows can be run this way. Only one run happens at a time; row actions are ignored while a run or plan is in progress.

## Run a plan

1. Review and tick **Enabled** on the rows to include (edit each row).
2. Decide on **Dry run** (applies to the whole plan).
3. **Start plan**, read the confirmation, **OK**.
4. Rows run **one after another** in table order. The label shows `Running n / total`.
5. **Stop** (in the place of **Start plan** while something runs) stops before the next row starts, or before the next login while accounts are being checked; the current request is not cancelled.
6. At the end a **Plan Summary** dialog shows totals (OK, Suspicious, Review, Error, Invalid, Skipped, Failed, Stopped). **Copy summary** copies it.

The plan works on a snapshot taken at start, so edits during the run do not affect queued rows. Configuration tabs are locked until it ends.

**Pre-run actor check.** Before the first row of a live plan (not a dry run), Corestra checks each actor of the selected rows once: it logs in when needed, then sends the provider's **whoami** request when it has one ([Authentication](Authentication#whoami-check)), else runs its validate flow, logging in again once if the check fails. Anonymous and manual actors are not checked. An actor that still fails gets a warning toast and a Log entry before any row runs; its rows are recorded `SKIPPED` / `NOT_RUN` with the reason (`actor "Bob" failed the pre-run check (login failed: …)`) instead of being sent with a dead session. These rows never trip stop-on-first-error.

**Burp asks for credentials during a plan?** On a `401`, Burp itself may open **Authentication required**, and the request waits until you answer. Tick **Don't ask again for this server** and press **Cancel**: the plan then gets the `401` like any other response.

**Request throttle.** **Project > Sending & evidence > Request throttle** limits requests per target host: **Max concurrent requests per host** and **Minimum delay between requests (ms)** (time between the starts of two requests to the same host); `0` = no limit, both off by default, saved in the project. It applies to Access Testing rows (target, post-checks, teardown; setup flows excepted), race runs and Manual Testing sends; Flowise, auth/login flows and live Burp traffic are not throttled. In the **Start plan** confirmation, **Throttle this run differently** sets other limits for that plan only. While requests wait, the Matrix run bar shows **throttled: N waiting**.

**Dead sessions are not denials.** When the final target response (after the retry, or with `NO_RETRY`) still matches an Auth Provider failure rule, the row verdict is `REVIEW` "Actor session invalid": a dead session never counts as a correct deny. A manual actor that gets `401` on a DENY row is `REVIEW` too (an Anonymous actor's `401` stays `OK`). On a DENY or READ_ONLY row a `403` that only a status-code rule matches is taken as the expected deny; a body or header rule that also matches (for example "token expired") still makes it `REVIEW`. When the provider has a retry policy but no flow that can log in, no retry is made, and such a `403` is `REVIEW` too: no fresh login has shown that it is not the end of the session.

### Baseline reconciliation

After a live plan, Corestra cross-checks DENY rows against the ALLOW rows with the same target and Data Profile in that run. If every ALLOW baseline failed (wrong path, everyone gets 404, server errors), each DENY row that was `OK` becomes `REVIEW` with the reason "Denied, but the ALLOW baseline for the same target and data also failed". A denial only proves access control when the rightful owner gets through. This applies to plans only, not to **Run selected** or dry runs, so include the Alice ALLOW row in the same plan as the Bob DENY row.

## Race / parallel runs

Use a race run to test a race-condition hypothesis (double spend, double submit) in an authorised environment.

1. Run the row normally first and confirm it works.
2. Right-click the row > **Run race…** (Template rows only).
3. In **Configure Race Run** set **Concurrency** (1–10, default 2) and **Iterations** (1–10, default 1). **Total requests** = Concurrency x Iterations.
4. **Scenario mode**:

   | Mode | Behaviour |
   | --- | --- |
   | `REUSE_SINGLE_SCENARIO` (default) | One setup scenario for every worker and iteration: same object, true contention |
   | `FRESH_SCENARIO_PER_WORKER` | Each worker prepares its own scenario and reuses it across its iterations |
   | `FRESH_SCENARIO_PER_ITERATION` | A new scenario for every worker/iteration pair |

5. **Auth mode**: `ENSURE_AUTH_BEFORE_GATE` (default; make sure auth is valid before releasing workers) or `SHARED_AUTH_PROFILE_STATE` (use the cached state as is).
6. Options: **Synchronize start** (on), **Dry-run / render only**, **Run post-checks after batch** (on), **Run teardown after batch** (on).
   - **Send**: **Single packet** (default) sends each iteration as one parallel batch through Burp (`http().sendRequests`): the single-packet attack on HTTP/2, where all requests complete in one TCP packet so network jitter does not spread them. On HTTP/1 Burp still sends the batch in parallel. It is used only when all requests go to the same scheme/host/port, **Synchronize start** is on and the project send mode is not *Proxy pipeline*; otherwise the iteration falls back to threads and the race warnings say why. **Threads**: one thread per worker, released together by a start gate.
   - **At most N successful (2xx) request(s)** (ticked with N = 1 when the template is marked consumable): more `2xx` responses than N makes the race **Suspicious** ("possible race condition"), whatever each response's own verdict says, so ten redemptions of a one-time coupon on an ALLOW row no longer show OK. Within the limit the race is OK (Error when a worker got no response). Without a limit the race takes the worst worker verdict.
7. **OK**. A live run asks again in **Confirm Race Run**, listing the request count and warnings (state-changing template, post-checks, no teardown, shared scenario).
8. The **Race Result** panel shows status, 2xx/4xx/5xx counts and a table (Worker, Iteration, Status Code, Verdict, Duration ms, Reason). The race is saved as **one result** in **Results**: the aggregate verdict, a reason with the 2xx count, and one evidence part per worker (`Worker 3 · iteration 1`, request and response) under **Race workers**, followed by the post-check and teardown evidence of the after-batch hooks.

Workers have 10 s to prepare and 60 s to finish after the start gate opens; late workers are cancelled and reported. With **Threads**, synchronised start on the client does not guarantee the server receives requests at the same instant; **Single packet** fixes that on HTTP/2. Teardown runs for **every scenario the race set up**: with the fresh scenario modes each worker's scenario is torn down (post-checks run once, with the first scenario), and scenarios already set up are torn down when a later setup or an iteration fails. Login, setup, post-checks and teardown add traffic on top of the target requests. Fresh scenario modes may mean each worker races on a different object.

## Results

**Results** lists every run: **Test case**, **Actor**, **Expected**, **Verdict**, **Reason**, **Vs owner**, **Finished**, **Status**. Selecting a result shows:

- **Request** and **Response** of the target (for a Flow Target, the evaluated step),
- **Post-checks**: each post-check's verdict, `PASS`/`FAIL` per assertion, its request/response, then a **Teardown** section with `OK`/`FAILED` per flow and `PASS`/`FAIL` per step.

Read in this order:

1. **Status**: `COMPLETED` (ran), `FAILED` (setup, auth or sending failed), `INVALID` (bad configuration or render failure), `SKIPPED`.
2. **Verdict**: `OK`, `SUSPICIOUS` (likely finding), `REVIEW` (a human must decide), `ERROR` (5xx or run error), `NOT_RUN`.
3. **Request**: endpoint, object ID, actor's auth present, no leftover `{{...}}`.
4. **Response**: the real body, not only the status code.

| Verdict | For a DENY row means |
| --- | --- |
| OK | The actor was refused, as expected |
| SUSPICIOUS | The actor got a success response, or a post-check found a side effect |
| REVIEW | Redirect, unusual status, failed baseline, or post-check without assertions |
| ERROR | 5xx, or a run error |

Results show the raw request and response; finding drafts and exported evidence redact tokens, passwords and cookies. A result whose row was deleted shows `(deleted row)`.

### Run history

The table lists the latest run of each matrix row. Re-running a row keeps earlier runs: **Run** (next to the filter) lists the kept runs of the selected row, newest first (`#3 · time · verdict (latest)`), and shows that run's evidence; the finding draft follows the run shown. The last **5 runs per row** are kept, plus the run a saved finding draft was written for, so a re-run never deletes a draft you edited. Deleting the matrix row deletes its runs, evidence and draft.

Results are written to the Burp project about one second after the last change (a plan or race that saves many times writes once per burst) and when the extension unloads. In the project file each result/evidence text is kept up to 256 KB and then cut with a `[Corestra: truncated when saved to the project; …]` marker; the full text stays on screen until the project is reopened. Templates and other configuration are never cut.

### Vs owner: diff against the owner's response

A row's *owner* is the ALLOW row with the same template (or flow target) and Data Profile. The **Vs owner** column compares a result's response with the owner's latest response: `same as owner` or `differs in N fields` (JSON leaves added, removed or changed, headers, status; a non-JSON body counts as one field).

- DENY rows that got a `2xx` are compared automatically; for any other row pick **Vs owner** under the editors and click **Compare with owner**.
- The view lists every difference (status, body hash, JSON path, header) with the owner's and this result's values; ignored ones stay listed, struck through, and do not count.
- **Ignore rules…** edits the project's rules (same format and built-ins as Manual Testing Compare, stored separately).
- **Learn noisy fields** sends the owner's request 3 more times (its setup, post-checks and teardown run too; these runs are not kept as results) and adds every field or header that changed between those identical requests to the ignore rules.

The comparison is a fact for you to read: it never changes a verdict.

### Back to Burp

Right-click a result; it acts on the run shown in **Run**:

- **Send to Repeater as…** picks an actor (the row's own first) and opens the row's request, rendered with that actor's current auth state, its provider's injection and AWS SigV4 signing and the row's Data Profile, in a Repeater tab named `Corestra · <row> · <actor>`. Nothing is sent and no login runs: log the actor in first if its session expired. Request-template rows only.
- **Add to Organizer** copies the run's evidence (and each race worker or flow step part) to Burp Organizer's Inbox with Notes `[Corestra Access #<key>] <row> · <actor> · run <id>`; every run of a row shares the key. Sent whatever the project's Organizer evidence switch says, because you asked for it. See [Organizer Evidence](Organizer-Evidence).
- **Create Burp issue…** (Suspicious and Review results only; Burp Professional) asks for name, severity and confidence and adds one issue to the site map with the row, actor, expected result, verdict, reason, warnings, post-checks and the evidence request/responses. Corestra never creates issues by itself.

### Retest after a fix

1. **Retest ▾** (next to Finding draft) → **Save results as baseline…** keeps, under a name, the newest result of every row that ran: verdict, response status and Vs owner summary. Baselines are saved in the Burp project and never edited or deleted.
2. After the fix, **Retest ▾ → Retest "name"** reruns that baseline's rows one by one (deleted rows are skipped; refused while a plan runs).
3. A drawer lists only the rows that moved: **Fixed** (verdict better: Suspicious → Review → OK), **Regressed** (worse), **Changed** (same verdict but another status class such as 2xx → 4xx, another Vs owner summary, or Error/Not run). Each DENY row is checked against its ALLOW baseline as in a plan run.

In a finding draft, **Retest this finding** reruns the owner row, then the draft's row, appends a `## Retest <time>` section (outcome, verdict, status, Vs owner before → after) to the draft and saves it.

## Finding drafts

1. Double-click a result (or right-click > **Finding draft…**).
2. The **Finding Draft** dialog shows Markdown: title, severity, Summary (affected template and endpoint, target auth profile, data profile / owner, expected, actual verdict, reason), Reproduction Steps, Evidence (post-check summary, redacted request and response), Impact and Remediation placeholders, Notes.
3. Edit the text, then **Save Draft** (stored with the result; reopening shows your edited version), **Copy Markdown** or **Save Markdown to File**.

Suggested severity: `SUSPICIOUS` = HIGH, `REVIEW`/`ERROR` = MEDIUM, `NOT_RUN` = LOW, `OK` = INFO. Always review and rewrite impact before sending a draft to anyone.

To keep the whole configuration and results, use **Project > Export Project** (see [Project Settings and Hotkeys](Project-Settings-and-Hotkeys)). Runtime scenarios are not exported.

## Limits and gotchas

- The Matrix runs with empty `env.*`, `scenario.*` and `legacy.*` inputs; values typed in the Templates preview tabs are not used.
- Expected is your policy, Verdict is the comparison. `OK` on a DENY row means "denied correctly", not "access allowed".
- Do not add 403 to the Auth Provider's failure rules if the application uses 403 for authorization denials: every correct DENY would trigger a refresh/login and a resend (Template rows). See [Authentication](Authentication).
- Generated and "created from flow" rows are disabled; enable them after review.
- `Run selected` ignores **Enabled**; only **Start plan** honours it.

## See also

- [Access Testing Overview](Access-Testing-Overview)
- [Access Testing Flow Targets](Access-Testing-Flow-Targets)
- [Access Testing Advanced](Access-Testing-Advanced)
- [Authentication](Authentication)
- [Troubleshooting](Troubleshooting)
