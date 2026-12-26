**English** · [Tiếng Việt](VI-Access-Testing-Flow-Targets)

# Access Testing Flow Targets

A Flow Target lets you test the authorization of one request that only works after earlier requests: open a form to get a processor ID, prepare a transaction, then confirm it. Corestra replays the flow as the tested actor, passes extracted values from step to step, and evaluates only the step you choose.

## Before you start

- Read [Access Testing Overview](Access-Testing-Overview) for actors, Data Profiles and Matrix rows.
- Build and test the flow in Flowise first, with extract and inject rules that pass values between steps (see [Flowise Extract and Inject](Flowise-Extract-and-Inject)).

## Template, step target or Flow Target?

| Action | What gets created | Earlier steps run? |
| --- | --- | --- |
| Flowise step > **Convert Step to Access Template** | One template (raw request copy) | No |
| Flowise step > **Add Step as Matrix Target** | Template + disabled Matrix row | No (unless you add a setup) |
| Flowise flow tab > **Add Flow as Access Target** | Flow Target on the last enabled step | Yes |
| Flowise flow tab > **Add Flow Last Step as Matrix Target** | Flow Target on the last enabled step + disabled Matrix row | Yes |
| **Flow Targets** > right-click > **Add flow target…** | Flow Target on the step you pick | Yes |
| **Flow Targets** > **Create Matrix rows from flow…** | One Flow Target + one disabled row per ticked step | Yes |

A Template keeps only the request. A Flow Target keeps the whole flow snapshot: every step's request, extract and inject rules, order, enabled state and per-step send mode.

## Example flow

Flow `Account action` on `app.example.com`:

| # | Step | Request | Role |
| --- | --- | --- | --- |
| 1 | Open form | `GET /account/action-form` | Extract the actor's `processorId` |
| 2 | Prepare | `POST /account/prepare` | Send `processorId` and `accountId`; extract `transactionId` |
| 3 | Confirm | `POST /account/confirm` | The request to test |
| 4 | Read status | `GET /account/status` | Follow-up |

Prepare it in Flowise:

1. Step 1: extract rule on the real processor ID, target variable `scenario.processorId`.
2. Step 2: inject rules:

   | Target | Selector | Value source | Variable |
   | --- | --- | --- | --- |
   | `REQUEST_FORM_FIELD` | `processorId` | VARIABLE | `scenario.processorId` |
   | `REQUEST_FORM_FIELD` | `accountId` | VARIABLE | `data.accountId` |

3. Step 2: extract `transactionId` into `scenario.transactionId`.
4. Step 3: inject `scenario.transactionId` into the right field.
5. Replace field names with the real ones; use `REQUEST_JSON_PATH` for JSON bodies.

Auth does not need inject rules in a Flow Target: the row's actor auth (Auth Provider injection, or a Manual profile's headers/cookies) is applied to every step, after captured identity is stripped from the stored requests.

## Test a request in the middle of a flow

Goal: run Open form > Prepare > Confirm as Bob against Alice's account, evaluate Confirm, do not send Read status.

1. **Access Testing > Flow Targets**, right-click > **Add flow target…**.
2. **Flow**: `Account action`. **Target step**: `Confirm`. The dialog preselects the last enabled step, so change it.
3. **OK**. The target is saved with run mode `STOP_AT_STEP`.
4. Select it and read **Executed Steps Preview**:

   ```text
   Run mode: STOP_AT_STEP
     Open form  GET /account/action-form
     Prepare  POST /account/prepare
   * Confirm  POST /account/confirm
   ```

   `*` marks the evaluated step. Disabled steps are not listed and never run.
5. Right-click the target > **Add as Matrix row…**: **Target auth** `Bob`, **Data profile** `Alice account`, **Expected** `DENY`. The row is created disabled.
6. In **Matrix**, double-click the new row and check **Target type** = `FLOW_TARGET` and **Flow target** = this snapshot.
7. Leave **Setup** mode `NONE`: steps 1–2 already run as part of the Flow Target.
8. Dry run, then run an Alice/ALLOW baseline row live, then the Bob row.

What a live run does:

```text
ensure Bob's auth (login/refresh if needed)
> step 1 as Bob > extract processorId
> step 2 as Bob, accountId from "Alice account" > extract transactionId
> step 3 as Bob > evaluate this response against Expected / Evaluation Profile
> post-checks, teardown (if configured)
```

Changing the Data Profile never changes the actor of the prefix steps. If Prepare creates a new object as Bob, the row may be testing Bob's own new object, not Alice's; check what the endpoint actually does.

## Run modes

| Run mode | Requests sent | Response evaluated |
| --- | --- | --- |
| `STOP_AT_STEP` | Enabled steps from the first through the target step | Target step |
| `FULL_FLOW_EVALUATE_STEP` | All enabled steps | Still the target step, not the last response |

To switch an existing target, right-click it > **Edit…** and change **Run mode** (or **Target step**). The edit works on the same snapshot; it does not reload the source flow.

With `FULL_FLOW_EVALUATE_STEP`, a network failure in a step after the target is recorded as a warning and the target's verdict stands. A 200 from Read status does not make Confirm an ALLOW. To prove the state after Confirm, use a post-check with assertions ([Access Testing Advanced](Access-Testing-Advanced)).

There is no "send only the target step" mode. To send Confirm alone, make it a Template and supply its values with a setup flow, or snapshot a smaller flow.

## Create rows for several steps at once

**Flow Targets > Create Matrix rows from flow…**:

1. Choose **Flow**, **Target auth** and **Data profile**.
2. Set **Default expected** and **Default run mode**, then **Apply Defaults** to copy them onto every step row. Changing the defaults alone does not change rows already listed.
3. Use **Select All** / **Clear**, then tick **Use** on the steps to test.
4. Adjust **Expected** and **Run Mode** per step in the table (columns Use, Step, Method, Path, Expected, Run Mode).
5. **OK**. You get one Flow Target and one disabled row per ticked step; duplicates are skipped.

Each row runs independently. Ticking Prepare and Confirm with `STOP_AT_STEP` gives:

| Row | Requests |
| --- | --- |
| Prepare | Open form > Prepare |
| Confirm | Open form > Prepare > Confirm |

Prepare is sent twice in total, so one-time tokens and consumable objects are created again for each row.

To cover Alice and Bob, run the dialog once per actor, or **Duplicate** a row and edit **Target auth**, **Data profile** and **Expected** on purpose.

## Prefix as Alice, target as Bob

All steps of a Flow Target run as the row's **Target auth**. There is no per-step actor. To have Alice create an object and Bob act on it:

1. Make a small Flowise flow `Prepare Alice object` that creates the object and extracts its ID into `scenario.transactionId`.
2. Make the action a Template (`/api/transactions/{{scenario.transactionId}}/confirm`) or a small Flow Target that only uses `scenario.transactionId`.
3. On the Matrix row: **Target auth** `Bob`, **Data profile** `Alice account`, **Setup** mode `RUN_SETUP_FLOW`, **Setup flow** `Prepare Alice object`, **Auth binding** `DATA_OWNER`, **Scenario policy** `FRESH_PER_TEST`.

Details and a full example are in [Access Testing Advanced](Access-Testing-Advanced).

Values bound to a session (processor ID, CSRF token) must come from the actor who sends the request. Do not create them in Alice's setup and send them with Bob's cookie. Let Bob's Flow Target prefix fetch them, and pass only Alice's object ID through `scenario.*`.

## Snapshots and stale targets

A Flow Target is a copy of the flow taken when you created it. Later edits in Flowise do not update it.

- The table columns are **Name**, **Source Flow**, **Target Step**, **Run Mode**, **Steps** (enabled steps through the target), **Snapshot**, **Enabled**.
- **Snapshot** = `Stale` when the source flow has changed since the snapshot; the preview then starts with `Warning: source flow has changed since this snapshot was created.`
- **Snapshot** = `Current` does not prove captured IDs or tokens are still valid.

After changing the source flow:

1. Create a new snapshot (**Add flow target…** or **Create Matrix rows from flow…**).
2. To keep an existing row and its setup/post-checks/teardown, double-click it in **Matrix** and pick the new snapshot in **Flow target**.
3. **Validate Project** and dry run again.
4. Delete the old snapshot once no row uses it.

## Dry run and extracted variables

A dry run renders every step but sends nothing, so there is no response to extract `processorId` or `transactionId` from. Later steps may show unresolved values or diagnostics in the warnings. Read a dry run as a check of structure, actor and data bindings and placeholders, not as proof the flow works. Run one live baseline row to confirm values flow between steps before running many rows.

Dry run does not log in or refresh a non-Manual actor; it renders with the state already cached and adds a warning.

## What the Flow Target runner does and does not do

The Access runner is separate from the Flowise engine. Per enabled step it:

1. strips captured identity from the stored request,
2. applies the step's inject rules (a rule whose variable is missing is skipped with a diagnostic; the step is still sent),
3. applies the actor's auth (provider injection, or Manual headers/cookies),
4. sends with the step's send mode override (Project mode otherwise),
5. runs the step's extract rules to feed later steps.

It does not run Flowise conditions/actions (retry, sleep, break, trigger flow), preconditions or auto-trigger rules. Use linear flows.

Target auth retry (refresh/login then resend when the target matches the provider's failure rules) works for Template rows only. On a Flow Target the run adds the warning "Target auth failure detected on flow target; full-flow auth retry is not supported in V1" and keeps the result.

The row's Evaluation Profile applies to the target step only.

## Limits and gotchas

- The add dialog defaults to the last enabled step. Always check the `*` in **Executed Steps Preview**.
- **Add Flow Last Step as Matrix Target** always targets the last enabled step.
- **Run race…** does not support Flow Target rows.
- Flowise **Run Context…** refuses an actor and Data Profile with different owners; Access Matrix allows it because that is the test. Do not use Flowise to simulate a cross-user row.
- Results show the target step's request and response. Per-step evidence goes into the stored evidence and the finding draft; there is no per-step viewer in **Results**.
- The **Overrides** count in the preview shows injection overrides stored with the snapshot.

## See also

- [Access Testing Overview](Access-Testing-Overview)
- [Access Testing Matrix and Results](Access-Testing-Matrix-and-Results)
- [Access Testing Advanced](Access-Testing-Advanced)
- [Flowise Flows and Steps](Flowise-Flows-and-Steps)
- [Flowise Extract and Inject](Flowise-Extract-and-Inject)
