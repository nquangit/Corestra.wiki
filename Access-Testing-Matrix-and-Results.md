**English** · [Tiếng Việt](VI-Access-Testing-Matrix-and-Results)

# Access Testing Matrix and Results

The Matrix is where tests are defined and run: each row says "send this target as this actor with this data, and expect this outcome". This page covers editing rows, generating many rows at once, Evaluation Profiles, dry runs and plan safety, running plans and race tests, and reading Results and finding drafts.

## Before you start

- Read [Access Testing Overview](Access-Testing-Overview) and create at least two Auth Profiles, one Data Profile and one Template or Flow Target.
- Examples use `app.example.com`, users Alice and Bob (`CUSTOMER`) and Admin (`ADMIN`), template `Read account` (`GET /api/accounts/{{data.accountId}}`) and Data Profiles `Alice account` / `Bob account`.

## The Matrix tab

Toolbar: **Generate Matrix…**, **Run Selected**, **Dry run**, **Start Plan**, **Stop**, **Copy Summary**, and a progress label.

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

**Matrix > Generate Matrix…** proposes rows from Templates, Data Profiles and Auth Profiles. It works on Templates only; for flows use **Flow Targets > Create Matrix Rows from Flow…** ([Access Testing Flow Targets](Access-Testing-Flow-Targets)).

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

JSON paths: `result.success`, `$.result.success`, `items[0].id`, `items[*].id` and `items.0.id` work. A field name applied to an array checks every element. Full JSONPath also works: filters (`$.items[?(@.owner=='bob')].id`), recursive descent (`$..id`), `['a.b']`. `null` counts as missing.

How a verdict is reached with a profile:

1. Inside each list, one matching indicator is enough (OR, not AND).
2. Deny is checked first. Deny matched: `OK` if Expected is `DENY`, otherwise `SUSPICIOUS`.
3. Allow matched: `OK` if Expected is `ALLOW`, otherwise `SUSPICIOUS`.
4. Nothing matched: fall back to the status-code table in [Access Testing Overview](Access-Testing-Overview).

So do not use `STATUS_CODE_IN||200|...` as the only allow indicator if denials also return 200. A disabled Evaluation Profile is ignored (status-only evaluation).

For `MASKED` rows, **Sensitive Fields** and **Masking Rules** are covered in [Access Testing Advanced](Access-Testing-Advanced).

## Dry run and plan safety

Tick **Dry run** in the Matrix toolbar before **Run Selected** or **Start Plan** to render without sending.

A dry run:

- renders the target, setup, post-check and teardown requests and reports unresolved variables and missing auth/data/template/scenario references,
- sends zero HTTP requests, so it does not log in, refresh, run setup or produce extracted values,
- ends with Status `COMPLETED` and Verdict `REVIEW` when everything rendered, or `INVALID` with `ERROR`/`NOT_RUN` when rendering failed.

When you click **Start Plan**, a **Confirm Access Plan** (or **Confirm Dry Run**) dialog shows:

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
2. **Run Selected** (or right-click > **Run**).
3. A dialog shows `<Status> / <Verdict>` and the reason; the result is added to **Results**.

Disabled rows can be run this way. Only one run happens at a time; row actions are ignored while a run or plan is in progress.

## Run a plan

1. Review and tick **Enabled** on the rows to include (edit each row).
2. Decide on **Dry run** (applies to the whole plan).
3. **Start Plan**, read the confirmation, **OK**.
4. Rows run **one after another** in table order. The label shows `Running n / total`.
5. **Stop** stops before the next row starts; the current request is not cancelled.
6. At the end a **Plan Summary** dialog shows totals (OK, Suspicious, Review, Error, Invalid, Skipped, Failed, Stopped). **Copy Summary** copies it.

The plan works on a snapshot taken at start, so edits during the run do not affect queued rows. Configuration tabs are locked until it ends.

### Baseline reconciliation

After a live plan, Corestra cross-checks DENY rows against the ALLOW rows with the same target and Data Profile in that run. If every ALLOW baseline failed (wrong path, everyone gets 404, server errors), each DENY row that was `OK` becomes `REVIEW` with the reason "Denied, but the ALLOW baseline for the same target and data also failed". A denial only proves access control when the rightful owner gets through. This applies to plans only, not to **Run Selected** or dry runs, so include the Alice ALLOW row in the same plan as the Bob DENY row.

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
7. **OK**. A live run asks again in **Confirm Race Run**, listing the request count and warnings (state-changing template, post-checks, no teardown, shared scenario).
8. The **Race Result** dialog shows status, 2xx/4xx/5xx counts and a table (Worker, Iteration, Status Code, Verdict, Duration ms, Reason). Results also appear in **Results**.

Workers have 10 s to prepare and 60 s to finish after the start gate opens; late workers are cancelled and reported. Synchronised start on the client does not guarantee the server receives requests at the same instant. Login, setup, post-checks and teardown add traffic on top of the target requests. Fresh scenario modes may mean each worker races on a different object.

## Results

**Results** lists every run: **Test Case**, **Status**, **Verdict**, **Reason**, **Finished**. Selecting a result shows:

- **Redacted Request** and **Redacted Response** of the target (for a Flow Target, the evaluated step),
- **Post-checks**: each post-check's verdict, `PASS`/`FAIL` per assertion, its request/response, then a **Teardown** section with `OK`/`FAILED` per flow and `PASS`/`FAIL` per step.

Read in this order:

1. **Status**: `COMPLETED` (ran), `FAILED` (setup, auth or sending failed), `INVALID` (bad configuration or render failure), `SKIPPED`.
2. **Verdict**: `OK`, `SUSPICIOUS` (likely finding), `REVIEW` (a human must decide), `ERROR` (5xx or run error), `NOT_RUN`.
3. **Redacted Request**: endpoint, object ID, actor's auth present, no leftover `{{...}}`.
4. **Redacted Response**: the real body, not only the status code.

| Verdict | For a DENY row means |
| --- | --- |
| OK | The actor was refused, as expected |
| SUSPICIOUS | The actor got a success response, or a post-check found a side effect |
| REVIEW | Redirect, unusual status, failed baseline, or post-check without assertions |
| ERROR | 5xx, or a run error |

Tokens, passwords and cookies are redacted in Results and drafts. A result whose row was deleted shows `(deleted row)`.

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
- `Run Selected` ignores **Enabled**; only **Start Plan** honours it.

## See also

- [Access Testing Overview](Access-Testing-Overview)
- [Access Testing Flow Targets](Access-Testing-Flow-Targets)
- [Access Testing Advanced](Access-Testing-Advanced)
- [Authentication](Authentication)
- [Troubleshooting](Troubleshooting)
