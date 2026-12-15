**English** · [Tiếng Việt](VI-Flowise-Flows-and-Steps)

# Flowise: Flows and Steps

Flowise stores Burp requests as reusable, ordered **flows**. Each request becomes a **step** that can extract values, inject values, retry, and trigger other flows. Use it for any multi-request sequence you want to replay: login, refresh, setup, the action under test, post-checks and cleanup.

## Before you start

- Corestra is installed and loaded (see [Getting Started](Getting-Started)).
- You have the requests you need in Proxy history, Repeater or Logger, with responses if possible. The captured response is what rule previews and suggestions work from.

## The Flowise workspace

Open **Corestra > Flowise**.

| Area | What it holds |
| --- | --- |
| Flow tabs (top) | One tab per flow, optionally in coloured [flow groups](#group-flows-on-the-tab-strip). **+** (tooltip "Add new flow") creates a flow; right-click a tab for the flow menu. |
| Step list (left) | The pinned **⚙ Flow settings** row (see [Flow settings](#flow-settings-shared-rules-and-default-variables)), then the flow's requests in execution order, with enable checkbox, badges and live run state. |
| **Editor / Flow Log** toggle | **Editor** shows the selected step's request and response: the stored **Template** / **Saved** by default, or **Last sent** / **Last run** from the Flow Log (see [Last sent and Last run](#see-the-last-sent-request-and-last-run-response)); **Flow Log** shows everything that was actually sent and received. **Send via** sits at the right of this strip. |
| Detail sub-tabs (bottom) | **Rules**, **Conditions & Actions**, **Execution**, **Auto Trigger Flow**, **Aggregation**, **Notes**, all for the selected step (or flow). |

## Create a flow

1. Click **+** on the flow tab strip (or **+ New Flow** on the empty screen).
2. Enter the name in the **New Flow** dialog. Use a purpose name such as `Auth - Login`, `Accounts - Read` or `Transfer - Create`.
3. Add steps by capturing requests (next section). Flowise has no "blank step" button: every step comes from a captured request.

Keep flows small and single-purpose. Separate login, refresh, setup, target, post-check and teardown flows are easier to reuse in [Authentication](Authentication) and [Access Testing](Access-Testing-Overview) than one large flow.

## Capture requests into a flow

From any Burp request view (Proxy history, Repeater, Logger, a message editor):

1. Select one request, or several rows in Proxy history / Logger.
2. Right-click > **Corestra**, then choose:
   - **Add to Active Flow  [name]** to append to the flow currently open in Flowise, or
   - **Add to Corestra Flow** > a flow, or **New Flowise flow…** (the name prompt defaults to `METHOD /path`).
3. A small toast confirms `Corestra: added N requests to flowise flow ...`. The new step is selected.

Hotkey: **Ctrl+Alt+F** (default) opens a chooser at the cursor listing the flows (the open one first) plus **New Flowise flow…**. Use arrow keys and Enter. Change or clear it in **Project > Extension**; see [Project Settings and Hotkeys](Project-Settings-and-Hotkeys).

What a captured step contains:

- The request (method, path and query, headers, body, host, port, scheme). The `Host` header is rebuilt from the stored host and port.
- The response that came with it, stored Base64 in the project so it survives reloads. This is the "last stored response" used by previews, suggestions and the status badge.
- A **disabled** Auto Trigger rule pre-filled with Host and Path criteria of this request.
- Error strategy "fail flow" (see [Conditions and Errors](Flowise-Conditions-and-Errors)).

Capturing two or more requests in one go also correlates them: Corestra looks for values from earlier steps that reappear in later requests and adds the matching extract and inject rules automatically. A summary dialog reports how many rules were applied and how many were skipped (conflicts or low confidence). Details are in [Extract and Inject](Flowise-Extract-and-Inject).

## Manage steps

| Action | How |
| --- | --- |
| Reorder | Drag a step in the list. Execution follows list order. |
| Enable / disable | Click the checkbox on the row, or right-click > **Enable** / **Disable**. Disabled steps are skipped by every run, prerequisite and downstream execution. |
| Rename | Double-click the name or right-click > **Rename…**, type, then Enter or click elsewhere. Esc cancels. |
| Duplicate | Right-click > **Duplicate**. The copy (`name (copy)`) is inserted below. It stays enabled unless the source has an enabled Auto Trigger, in which case the copy is disabled so the trigger cannot fire twice. |
| Delete | **×** on the row, or right-click > **Delete…** (confirmation). |
| Send mode | Right-click > **Send via** (see below). |
| Access Testing | Right-click > **Convert Step to Access Template**, **Add Step as Matrix Target**, **Suggest Setup from This Step**. See [Access Testing Overview](Access-Testing-Overview). |

Row badges:

| Badge | Meaning |
| --- | --- |
| Method + host/path | The stored request. |
| HTTP status (right of the name) | Status of the stored (captured) response. |
| **E** n / **I** n / **C** n | Number of extract rules, inject rules and condition/action rules. |
| **Std** / **Proxy** | This request overrides the Project send mode. |
| **Trigger** | Auto Trigger is enabled on this step. |
| **Agg** | This step's response is included in the flow's response aggregation. |

## Manage flows

Right-click a flow tab:

| Menu item | Effect |
| --- | --- |
| **Rename…** | Rename inline (double-click on the tab also works). |
| **Duplicate** | Copy the flow with a unique `(copy)` name. |
| **Analyze & apply rules…** | Correlate all steps and add extract/inject pairs; see [Extract and Inject](Flowise-Extract-and-Inject). |
| **Disable** / **Enable** | A disabled flow is skipped by Burp session handling and Auto Trigger. You can still run it by hand. |
| **Copy to Manual Testing** | Creates an editable copy in [Manual Testing](Manual-Testing). No traffic is sent. |
| **Add Flow as Access Target**, **Add Flow Last Step as Matrix Target**, **Create Templates from Flow Steps** | Create disabled Access Testing objects; see [Access Testing Flow Targets](Access-Testing-Flow-Targets). |
| **Create Auth Provider from Flow…** | Opens the Add Auth Provider dialog with this flow as Login Flow; see [Authentication](Authentication). |
| **Add to group ▸** / **Remove from group** | Put the flow in a new or existing flow group, or take it out (next section). |
| **Change Color** | Tab colour. |
| **Delete…** | Delete the flow (confirmation). |

## Group flows on the tab strip

Group related flows the way Burp Repeater groups its tabs:

1. Right-click a flow tab > **Add to group ▸ New group…** and type a name, or pick an existing group from the same submenu.
2. The group shows as a coloured label before its tabs, and its flows take the group's colour.
3. Click the label to collapse or expand the group. A collapsed group still shows the flow you are working on.
4. Right-click the label for **Add flow…**, **Duplicate group**, **Rename…**, **Expand/Collapse**, **Change Color** and **Ungroup** (the flows stay, only the group goes).
   - **Add flow…** opens a searchable list of the flows outside the group (a flow already in another group shows "in <group>"). The flow you pick moves to the end of this group.
   - **Duplicate group** copies every flow of the group, keeping their names, into a new group called `<name> (copy)` placed right after the original.

**Drag and drop** reorders flows and groups:

| Drag | Drop on | Result |
|---|---|---|
| A flow tab | Another flow tab | Lands before or after it (left or right half) and joins that tab's group; dropped on an ungrouped tab it leaves its group |
| A flow tab | A group label | Joins that group as its first flow |
| A flow tab | **+** | Moves to the end of the strip, ungrouped |
| A group label | A tab or another group | The whole group moves before or after it |

A blue bar shows where the drop will land.

**Group names in pickers.** Everywhere you pick or see a flow by name (Auth Provider login/refresh/validate flows, Session Handler auth flow, Access Testing setup/teardown flows, **Trigger flow** actions, Scheduler, **Send to flow**), a grouped flow is shown as `group → flow`, for example `dev auth → Login`. A `#n` number is added only when the whole label repeats (same group name and same flow name).

A flow belongs to one group at most; **Remove from group** takes it out, and **Add to group ▸ <group>** adds it at the end of that group. **Duplicate** keeps the copy in the same group, and a group disappears when its last flow is removed. Groups are saved in the Burp project and in **Export Project**, not in a single-flow export. They only arrange tabs: there is no "run group".

## Flow settings: shared rules and default variables

The pinned **⚙ Flow settings** row above step 1 holds settings for the whole flow. Its badge counts the enabled shared rules plus the default variables. Select it and the step editor area is replaced by three tabs. The row cannot be dragged or deleted. Manual Testing flows have the same row.

**Header & rules** tab:

- **Shared inject rules** run on every step, *before* the step's own inject rules. When a step has its own enabled rule with the same target and selector (header names ignore case), the step's rule wins and the shared one is skipped on that step. Example: `User-Agent: MyApp/5.2` for the whole flow, or `Authorization: Bearer {{auth.accessToken}}` on every step except the login.
- **Shared extract rules** run on every step's response, *after* the step's own extractors. A step extractor that writes the same variable wins. Example: pick up the latest CSRF token from the `XSRF-TOKEN` cookie after every request.
- Right-click the table for **Add** / **Edit** (also double-click or Enter), **Exclude steps…** (a checklist of steps; untick the steps that should skip the rule, listed in the **Skips steps** column), **Copy rule(s) to clipboard** / **Paste rules** (the same rule clipboard as the step tables, see [Copy rules](Flowise-Extract-and-Inject#copy-rules-to-other-steps-or-through-the-clipboard)), **Duplicate**, **Remove** and **Clear all**. The **On** checkbox enables or disables a rule.
- A step's **Rules** sub-tab shows a read-only line "From Flow settings: …" with the shared rules that apply to that step.
- [`REQUEST_REMOVE_HEADER`](Flowise-Extract-and-Inject#inject-targets) is handy here, for example to drop `If-None-Match` or `Accept-Encoding` from every request.

**Default variables** tab: a `key = value` table, edited in the cells. These are the starting values of every run, usable in rules (`{{device}}`) and Manual Testing templates. Priority, lowest first:

`default variable < Run Context or Manual Testing lane value (non-blank) < value extracted during the run`

Blank keys are ignored; with duplicate keys the first one counts.

**Target** tab: ordered target rules that change where matching steps connect, their Host header and TLS SNI (for example a dev-captured flow run on prod). A step's own **Target** sub-tab overrides them. See [Target Rules](Flowise-Target-Rules). Manual Testing ignores target rules.

Flow settings apply on every path that runs the flow: **Run Flow** / **Run Step**, Manual Testing, triggered child flows, Auth Provider login and keep-alive flows, Auto Trigger (prerequisites, the live request, downstream steps), Access Flow Targets, scenario setup and teardown. Missing-variable checks (Run Context, Auto Trigger inputs, Auth Provider) also count shared rules and treat default variables as present. They are saved with the flow and copied with it; older projects open unchanged. Sanitized exports redact shared literal inject values and default variable values the same way as step values; placeholders such as `{{credentials.password}}` are kept.

## Change a stored request

The request and response editors in Flowise are read-only. To change a request:

- Re-capture the corrected request (for example edit it in Repeater, send it, then add it to the flow and delete the old step), or
- Use **Copy to Manual Testing**, which gives you editable request templates with `{{variable}}` placeholders. See [Manual Testing](Manual-Testing).

Values that change per run (tokens, IDs, OTPs) should not be edited by hand at all: add inject rules instead.

## Choose how a request is sent

1. Select the step.
2. Use **Send via** at the right of the **Editor / Flow Log** strip, or right-click the step > **Send via**:
   - **Use Project settings** (default) follows the Project send mode.
   - **Standard** sends through Burp's HTTP API, even when the Project default is Proxy Pipeline.
   - **Proxy Pipeline** sends through the proxy listener configured in **Project**, even when the default is Standard.
3. The choice is saved at once for that request and survives reload and project export/import.

There is no flow-wide setting; a flow can mix modes. The override applies to every Corestra-generated send of that step: Run Flow, Run Step, Auth Provider login/keep-alive, Access setup, flow targets, teardown, retries, and Auto Trigger prerequisite and downstream steps. The live request matched by Auto Trigger is always sent by Burp itself. Send modes are explained in [Project Settings and Hotkeys](Project-Settings-and-Hotkeys).

## Run a flow or a single step

Open the **Execution** sub-tab.

1. Optional: click **Run Context…** (title **Configure Flowise Run Context**):
   - **Auth Profile:** supplies `credentials.*`, `auth.*`, `auth.header.*`, `auth.cookie.*` from that actor.
   - **Data Profile:** supplies `data.*`. If the Data Profile has an owner, a different Auth Profile is rejected.
   - **Custom variables (key=value)**: one per line; `#` lines are ignored; values may contain `=`. Custom values override profile values.
   The label under the buttons shows the current context, for example `Context: Alice (user) · 1 custom`. Run Context is local UI state; it is not saved in the flow.
2. Click **► Run Flow** to run every enabled step from first to last, or select a step and click **Run Step** to send only that one.
3. Before sending, Corestra checks that every `credentials.*`, `auth.*` and `data.*` key used by enabled inject rules is available (from the context or an earlier enabled extractor). If not, **Incomplete Run Context** names the missing keys.

Results:

- The summary line reads `Last run: SUCCESS — flow` or `Last run: FAILED — reason`.
- The table lists each executed step (one row per attempt, so retries appear more than once): **Step**, **Status** (`OK` / `FAIL`), **Code**, **Duration (ms)**, **Variables** (number of values extracted). Double-click a row to select that step.
- While the run is in progress the summary reads `Running flow…` or `Running step…` and the run buttons are disabled.

**Run Step** does not run earlier steps, so variables those steps would extract must be supplied in **Run Context…**. Use **Run Flow** when steps depend on each other. **Run Step** also runs a disabled step, which is handy for testing it before enabling it.

## See the last sent request and last run response

The editors show the stored **Template** request and **Saved** response by default. To see what a run actually did with the selected step, without leaving the editor:

1. Above the request editor, switch **Template** to **Last sent**: the newest request of this step kept in the Flow Log, after injection and session handling.
2. Above the response editor, switch **Saved** to **Last run**: the response to that request.
3. A label shows when it was sent, for example `Sent 12:41:08 · 200 · 184 ms` (with `· failed: …` when the step failed). `No run of this step yet` means the Flow Log has no entry for it; `Not retained (over the Flow Log size limit)` means the exchange was too large to keep.

These views are read-only: nothing is rendered, sent or saved, and the stored request and response are not changed. The choice stays while you switch steps or flows, and the view refreshes when a new Flow Log entry arrives. Because they read the Flow Log, they are empty after **Clear log** or a reload.

## Inspect traffic in the Flow Log

Click **Flow Log** on the **Editor / Flow Log** strip.

- The table lists exchanges: **Time**, **Flow**, **Request**, **Step**, **Status**, **Code**. Select one to see **Actual request sent** and **Response received**, side by side or stacked.
- **Filter:** searches the log. **All flows (incl. child flows)** includes flows started by Trigger flow actions: every triggered child run gets its own entries, so you can open the child's steps when it fails.
- **Clear log** empties it; this does not reset variables.
- The log keeps up to 1,000 exchanges and 32 MiB of raw HTTP; older entries are evicted. An oversized exchange keeps its metadata with a "payload omitted" marker. The log lives in memory only; runs you start are also copied to Burp Organizer, which survives a restart (see [Organizer Evidence](Organizer-Evidence)).

The logged request is the final one: after injection, session handling and `Content-Length` recalculation. The stored step request never changes.

## Aggregation and session-handling registration

The **Aggregation** sub-tab has flow-level and step-level settings:

| Control | Effect |
| --- | --- |
| **Enable this flow** | Same as the tab menu Enable/Disable. |
| **Register as session-handling prerequisite** | The flow runs whenever a Burp session handling rule invokes the action **Corestra: run prerequisite flows** (configure it in Burp Settings > Sessions). The live request is returned unchanged; the flow only refreshes state through its own requests. |
| **Include this step's response in aggregation result** | Per step. |
| **Mode:** | `APPEND_RAW_RESPONSES` (bodies one after another), `APPEND_NORMALIZED_SUMMARIES` (`[Step: id] Status: code` then the body), `APPEND_SELECTED_EXTRACTS` (one `name=value` line per variable extracted by each included step; **Variables (comma-separated):** limits the list, blank = all). |
| **Final step:** | **Triggered step (relative)**, **— none —**, or a specific step. Aggregation is on when this is not "none". |

Aggregation only affects Auto Trigger: when the live triggered step is the final step, Burp receives a response whose body combines the included prerequisite, live and downstream steps in the chosen mode. See [Auto Trigger](Auto-Trigger).

## Worked example

Alice's account page on `app.example.com` needs a login token.

1. In Proxy history select `POST /api/login` and `GET /api/accounts/1001` (both made as Alice), right-click > **Corestra** > **Add to Corestra Flow** > **New Flowise flow…**, name it `Accounts - Read`.
2. The correlation summary reports one extract rule (the token from the login response) and one inject rule (the `Authorization` header of step 2). Check them on the **Rules** sub-tab.
3. Rename the steps `Login` and `Read account`.
4. **Execution > Run Context…**: choose Auth Profile **Alice** if the login step injects `credentials.username` / `credentials.password`; otherwise leave it empty.
5. **► Run Flow**. Both rows show `OK` and `200`; the login row shows `1` under **Variables**.
6. Open **Flow Log** and confirm step 2 carried the fresh token.

## Limits and gotchas

- Steps can only be created by capturing requests; the Flowise editors are read-only.
- The stored response is the one captured with the request. Running the flow does not replace it; actual responses are in the Execution table, the Flow Log and the **Last run** view.
- Error messages name steps, not internal IDs. Two steps with the same name are told apart by position, for example `Login (#2)`. Failed runs are also listed in the [Log](Log) tab.
- A step "succeeds" when any HTTP response arrives. HTTP 403 or 500 is still `OK`; use condition/action rules to react to status codes.
- Flowise sends pass through the Session Handler like Proxy traffic: an enabled Session Profile whose scope matches the request can inject its session. See [Session Handler](Session-Handler).
- `Content-Length` is recalculated for every generated request after injection; an explicitly framed body that becomes empty is sent with `Content-Length: 0`.

## See also

- [Extract and Inject](Flowise-Extract-and-Inject)
- [Values and Transforms](Flowise-Values-and-Transforms)
- [Conditions and Errors](Flowise-Conditions-and-Errors)
- [Auto Trigger](Auto-Trigger)
- [Manual Testing](Manual-Testing)
- [Project Settings and Hotkeys](Project-Settings-and-Hotkeys)
