**English** · [Tiếng Việt](VI-Flowise-Conditions-and-Errors)

# Flowise: Conditions and Errors

Condition/action rules let a step react to what just happened: wait and retry on 429, start over when a token expired, stop when a value is missing, or run another flow. This page also explains when a step counts as failed and how execution failures (timeouts, refused connections) differ from HTTP error statuses.

## Before you start

You have a flow that runs; see [Flows and Steps](Flowise-Flows-and-Steps).

## How a step outcome is judged

- A step **succeeds** when an HTTP response arrives, whatever the status. HTTP 403, 429 or 500 is a successful send.
- A step **fails** when no usable response arrives (timeout, connection error, TLS, DNS) or the request could not be prepared.
- Some failures are **terminal**: missing required input, a cancelled interactive prompt or run, and an invalid session binding stop the flow immediately. Condition/action rules do not run for them, so retries cannot bypass these checks.
- For every other outcome, the step's extract rules run, then its condition/action rules.
- If a failed step is not retried by a rule, the flow stops with `Step '...' failed: ...`.

## Add a condition/action rule

1. Select the step and open its **If/Then** view on the icon rail (or click the step's **⑂ If** badge).
2. Right-click the list > **Add rule** (double-click or Enter edits a rule). The view switches to an inline editor page, no dialog: **← If/Then · name** with **Cancel** and **Save** on top.
3. Set **Name**, **Enabled** and the **When** switch (**All** = AND; **Any** = OR).
4. Click **+ Add condition**. Each condition is a compact card: **Source** and **Selector** (the placeholder says what to type: header name, JSON path, variable…), then **Operator**, value source and **Expected**; **Aa** = case-sensitive, **¬** = negate. The card's **⋮** menu has Enable / Disable, Duplicate, Move up / down and Remove.
5. Under **Then, top to bottom**, click **+ Add action**: one card per action with **Type** and its parameter (seconds, attempts, flow); same **⋮** menu.
6. Click **Save** (or **Ctrl+S**). Errors show inline under the cards. With unsaved changes, **Cancel**, **← If/Then**, Esc, picking another step or flow asks **Save / Discard / Keep editing**; a click outside the drawer stashes it (see [Workspace](Workspace)). The **If / Then** list shows each rule as one sentence (check box to turn it off) with the last run's result: `fired ×N`, `not matched` or `action failed`. Hover for the full When / Then; right-click offers **Duplicate**, **Enable / disable** and **Move up / down**.

Rules are evaluated top to bottom after the step. In a matching rule, actions run top to bottom; the first action that retries, breaks or fails ends processing for this step. A rule with no enabled conditions always matches.

## Conditions reference

Sources:

| Source | Selector | Value read |
| --- | --- | --- |
| `RESPONSE_STATUS` | (none) | Status code; absent when there was no response |
| `RESPONSE_HEADER` | Header name | First matching header value |
| `RESPONSE_BODY` | (none) | Response body |
| `RESPONSE_JSON_PATH` | Dot path or JSONPath, for example `data.status`, `items.0.status`, `$.items[?(@.id==5)].status` | JSON value (first match) |
| `RESPONSE_FORM_FIELD` | Field name | URL-encoded response field |
| `RESPONSE_FULL_MESSAGE` | (none) | Status line, headers, blank line, body; absent without a response |
| `REQUEST_HEADER`, `REQUEST_BODY`, `REQUEST_JSON_PATH`, `REQUEST_FORM_FIELD`, `REQUEST_FULL_MESSAGE` | As above | Same, from the request actually sent |
| `VARIABLE` | Variable name | Current variable value, including values extracted by this step |
| `EXECUTION_FAILURE` | (none) | `true` if the step failed to execute, else `false` |
| `FAILURE_TYPE` | (none) | Failure category (table below); `NONE` on success |
| `ERROR_MESSAGE` | (none) | Failure diagnostic; absent on success |

Operators:

| Operator | Matches when |
| --- | --- |
| `EXISTS` / `NOT_EXISTS` | The value is present / absent |
| `EQUALS` / `NOT_EQUALS` | Exact comparison |
| `CONTAINS` / `NOT_CONTAINS` | Substring |
| `MATCHES_REGEX` | Java regex found anywhere in the value |
| `IN` | Equals one item of a comma-separated list, for example `403,429` |
| `NUMERIC_GT`, `NUMERIC_GTE`, `NUMERIC_LT`, `NUMERIC_LTE` | Numeric comparison |

Other columns:

- **Value Source**: `STATIC` compares with **Expected** as typed; `VARIABLE` reads the variable named in **Expected**.
- **Case**: tick to compare case-sensitively. Unticked, `EQUALS`, `CONTAINS`, `IN` and `MATCHES_REGEX` ignore case.
- **Negate**: inverts the result.
- When the value is absent, `NOT_EQUALS` and `NOT_CONTAINS` match; the other comparisons do not.

The editor checks common mistakes on enabled rules: `RESPONSE_STATUS EQUALS 403,429` (use `IN`), and `ALL` with two different status `EQUALS` conditions (a response cannot be both; use `ANY` or one `IN`).

## Actions reference

| Type | Parameter | Effect |
| --- | --- | --- |
| `SLEEP` | Seconds, 0-300 | Waits, then continues with the next action. |
| `RETRY_CURRENT_STEP` | Additional attempts, 0-10 (default 1) | Re-sends this step from its stored template with the variables from before the step. |
| `RETRY_FLOW_FROM_START` | Additional attempts, 0-10 (default 1) | Restarts the flow at the first enabled step with the run's initial variables. |
| `BREAK_FLOW` | (none) | Stops the flow and reports success. |
| `TRIGGER_FLOW` | A flow (dropdown) | Runs that flow with a copy of the current variables. On success its variables are merged back; on failure the parent flow fails with `Triggered flow 'name' failed: reason`, where the reason is the child's own error (including the failing step's name). The child run has its own Flow Log entries. |

Limits: each retry action counts its own attempts during one run; `0` means "do not resend". When attempts are exhausted the flow fails with `Retry ... limit reached (N); last response status: ...` or the last failure type. Triggered flows can nest up to 5 flows deep; a flow that is already running in the chain cannot be triggered again (cycle detection). A deleted target flow shows `(missing flow)`.

## Recipes

### Wait and retry on 403 or 429

1. **Add rule** `Rate limited`, **Match** `ALL`.
2. Condition: `RESPONSE_STATUS` / `IN` / `STATIC` / `403,429`.
3. Actions: `SLEEP` `10`, then `RETRY_CURRENT_STEP` `3`.

The step is sent at most 4 times. If the last answer is still 403, the flow fails and the log shows the last status.

### Retry on timeouts and connection errors

1. Condition: `FAILURE_TYPE` / `IN` / `STATIC` / `TIMEOUT,CONNECTION_ERROR,CONNECTION_REFUSED,NO_RESPONSE,TRANSPORT_ERROR`.
2. Actions: `SLEEP` `5`, `RETRY_CURRENT_STEP` `2`.

To react to HTTP 403/429 **or** a send failure in one rule, add both conditions and set **Match** to `ANY`. To catch every execution failure use `EXECUTION_FAILURE` / `EQUALS` / `true` (not `EXISTS`: the value is always present, `true` or `false`).

### Start over when the session expired

Condition `RESPONSE_STATUS` / `EQUALS` / `401` on the target step; action `RETRY_FLOW_FROM_START` `1`. The login step at the top of the flow runs again with fresh credentials.

### Stop when a value was not extracted

On the producing step: condition `VARIABLE` / `NOT_EXISTS`, Selector `csrfToken`; action `BREAK_FLOW`. Note that `BREAK_FLOW` reports success; use a retry with Parameter `0` if you want the run to fail instead.

### Run a helper flow

Condition `RESPONSE_BODY` / `CONTAINS` / `session expired`; action `TRIGGER_FLOW` `Auth - Refresh`, then `RETRY_CURRENT_STEP` `1`. The refresh flow's extracted values are merged back before the retry.

## FAILURE_TYPE values

| Value | Meaning |
| --- | --- |
| `NONE` | The step completed (any HTTP status) |
| `NO_RESPONSE` | The transport returned no valid HTTP response |
| `TIMEOUT` | Connect, read or HTTP timeout |
| `CONNECTION_REFUSED` | The destination refused the connection |
| `CONNECTION_ERROR` | Socket failure, including reset/abort |
| `DNS_ERROR` | Host name could not be resolved |
| `TLS_ERROR` | TLS setup or negotiation failed |
| `TRANSPORT_ERROR` | Send failed without a more specific cause |
| `API_UNAVAILABLE` | Burp's HTTP API was unavailable |
| `REQUEST_PREPARATION` | The request could not be built before sending |
| `INPUT_ERROR` | Required input missing or a template invalid (terminal) |
| `SESSION_BINDING` | The pinned session is no longer usable or the destination is not allowed (terminal) |
| `CANCELLED` | Cancelled, interrupted or extension unloaded (terminal) |
| `UNKNOWN` | Older failure records without a category |

Both Standard and Proxy Pipeline keep the structured cause when Burp provides one. When Burp reports only a generic error, Corestra does not guess from the message text: expect `TRANSPORT_ERROR` or `NO_RESPONSE`. `RESPONSE_STATUS EQUALS 0` never matches; use `RESPONSE_STATUS NOT_EXISTS` for "no HTTP response".

## Error strategy and preconditions

- Every step Corestra creates uses the error strategy **fail flow**: an unretried failure stops the flow. There is no editor for it. A step imported from JSON with `"errorStrategy": "CONTINUE_FLOW"` records the failure and continues (Auth Provider flows still stop on missing input).
- The flow format also has step preconditions (`VARIABLE_PRESENT`, `VARIABLE_ABSENT`, `METADATA_PRESENT`, `STEP_COMPLETED`). They are kept on import and export, but the current build neither edits nor evaluates them. Use a condition/action rule on the previous step instead (for example `VARIABLE NOT_EXISTS` then `BREAK_FLOW`).

## Limits and gotchas

- A timeout or reset may still have been processed by the server. Retrying steps that create OTPs, transfers or orders can repeat the side effect.
- Sleep does not guarantee the server recovered; retries are bounded and there is no infinite retry.
- **Run Step** runs the step as a one-step flow and still applies its condition/action rules; there `RETRY_FLOW_FROM_START` only repeats that step. Use **► Run Flow** to test flow-level retries.
- In Auto Trigger, rules apply to prerequisite and downstream steps. The live request itself (sent by Burp) is not retried by Corestra; see [Auto Trigger](Auto-Trigger). For retrying live Burp traffic use [Global Retry](Global-Retry).
- Older builds hid the retry Parameter and could lose the stored attempt count; check it after upgrading.

## See also

- [Flows and Steps](Flowise-Flows-and-Steps)
- [Extract and Inject](Flowise-Extract-and-Inject)
- [Auto Trigger](Auto-Trigger)
- [Global Retry](Global-Retry)
- [Troubleshooting](Troubleshooting)
