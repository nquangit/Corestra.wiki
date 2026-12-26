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
| Toolbar | **Run flow**, **Run step**, **Run from here** (see [Run a flow](#run-a-flow-or-a-single-step)) and the run status. **⋯** holds **Render**, **Strict**, **Context** and **Send via**; a setting that is not at its default shows as a chip beside the Run buttons (`as Bob`, `step 4 via Proxy`), click it to change it. On the right the **Editor / Flow Log** switch. |
| Left column, top | The pinned **⚙ Flow settings** row (see [Flow settings](#flow-settings-shared-rules-and-default-variables)), then the steps as a timeline in execution order: numbered disc, enable switch, name, host (first step and where it changes), status code and time of the last run, method, endpoint, badges. [Value lanes](#value-lanes) join the selected step to the steps it shares values with. From 15 steps the list has a filter. |
| Left column, bottom | The **Rules** tab of the selected step (see [Step details](#step-details)). ⧉ pops it out to its own window. |
| Icon rail (far right) | **Target**, **If/Then** and **Trigger** of the selected step, each with a number badge (see [Step details](#step-details)). |
| Right, full height | **Editor** shows the selected step's request and response: the stored **Template** / **Saved** by default, or **Last sent** / **Last run** from the Flow Log (see [Last sent and Last run](#see-the-last-sent-request-and-last-run-response)); **Editor \| ◉ Highlight** shows where rules read and write (see [Highlight view](#highlight-view)). **Flow Log** shows everything that was actually sent and received. |

The column is 420 px wide (at least 340); drag the divider to change it, **«** hides it. ⤢ maximizes the detail tabs (the step list becomes a `Step n/N · name ▾ ◀ ▶` selector), ▾ or **Ctrl+Alt+D** collapses them; the mode and divider are kept per flow. See [Workspace](Workspace).

## Value lanes

Lines left of the step list join the **selected** step to the steps it gets values from and gives values to; those rows say `gives token` or `uses token`.

- Solid line: a rule passes the value.
- Dashed line: the value matches, but no rule passes it yet. Use **Suggest** to add one.
- Amber ring: a variable the step needs and nothing in the flow sets.

Hover a line for its details, click it to go to the step. An inject rule shows `from step N`, with **Go to step N** in its menu.

**Diagram for a report:** right-click the flow tab → **Copy as Mermaid diagram**. It copies the flow as a sequence diagram (GitHub, Obsidian and HackMD draw it) with the names of the values, never the values; paths are as captured, without the query.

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

- The request (method, path and query, headers, body, host, port, scheme). A `Host` line is kept only when it differs from the destination (a virtual host); otherwise it is rebuilt from the stored host and port. The HTTP version is kept (HTTP/2 stays HTTP/2), and a body that is not plain UTF-8 text is kept as its raw bytes, so it is sent byte for byte while the body is unchanged. Both survive export/import and copying to Manual Testing.
- A request without a target host is refused (there is no `example.com` fallback). When several requests are captured at once, steps follow the order the requests were sent.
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

Step row (two lines):

| Part | Meaning |
| --- | --- |
| Numbered disc | Position, joined by a line in run order and coloured by the last run: green 2xx, amber 3xx or running, red 4xx/5xx or failed, plain before any run. |
| Name, method, endpoint | Step name over the request method and endpoint. Hover for the rule counts and the step's note; right-click > **Clear note** removes a note. |
| Status (right) | Status code and time of the last run in this session; updated live while a run is going (running / done / failed). The list follows the running step until you scroll away from it, and the bar counts `step 14 of 200`. |
| **E**n / **I**n | Number of extract and inject rules. |
| **⑂ If** | The step has If/Then rules; click it to open the **If/Then** view. |
| **⚡** | Auto Trigger is enabled on this step. |
| **×** | Removes the step (asks first). Shown on the row under the pointer and on the selected one. |

## Manage flows## Manage flows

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

The pinned **⚙ Flow settings** row above step 1 holds settings for the whole flow. Its badge counts the enabled shared rules plus the default variables. Click it and Flow settings opens in a drawer with the pages **Shared rules**, **If/Then**, **Default variables**, **Target** and **Flow**. The row cannot be dragged or deleted. Manual Testing flows have the same row.

**Shared rules** page:

- **Shared inject rules** run on every step, *before* the step's own inject rules. When a step has its own enabled rule with the same target and selector (header names ignore case), the step's rule wins and the shared one is skipped on that step. Example: `User-Agent: MyApp/5.2` for the whole flow, or `Authorization: Bearer {{auth.accessToken}}` on every step except the login.
- **Shared extract rules** run on every step's response, *after* the step's own extractors. A step extractor that writes the same variable wins. Example: pick up the latest CSRF token from the `XSRF-TOKEN` cookie after every request.
- Right-click the table for **Add** / **Edit** (also double-click or Enter), **Exclude steps…** (a checklist of steps; untick the steps that should skip the rule, listed in the **Skips steps** column), **Copy rule(s) to clipboard** / **Paste rules** (the same rule clipboard as the step tables, see [Copy rules](Flowise-Extract-and-Inject#copy-rules-to-other-steps-or-through-the-clipboard)), **Duplicate**, **Remove** and **Clear all**. The **On** checkbox enables or disables a rule for the whole flow; **Enable all** / **Disable all** (also on the Target and If/Then pages) switch every rule of the table.
- A step's **Rules** tab lists every enabled shared rule under **⚙ From flow settings** (italic, with a `flow` pill; struck through and marked `overridden` where a step rule replaces one). Its checkbox means *applies to this step*: untick it and only this step skips the rule (the row stays, struck through, pill `skipped here`). Double-click one to open Flow settings.
- [`REQUEST_REMOVE_HEADER`](Flowise-Extract-and-Inject#inject-targets) is handy here, for example to drop `If-None-Match` or `Accept-Encoding` from every request.
- **Add** / **Edit** opens the rule on the same inline page as a step rule ([The rule editor page](Flowise-Extract-and-Inject#the-rule-editor-page)), in place of the tables. It saves into the flow the drawer was opened for; while it holds unsaved edits the drawer shows **Not saved**, Esc or a click outside only hides it, and **Ctrl+S** saves.

**If/Then** page: condition/action rules (retry, sleep, stop the flow, run another flow) checked on **every** step's response, *after* the step's own If/Then rules (once a step action broke or retried, the shared ones do not run). Example: `status = 401 → Stop flow` for the whole flow. Add/Edit opens the same card editor as a step's If/Then; **Exclude steps…** works as on Shared rules and a `skips N steps` pill shows on the row. A step's **If/Then** view (icon rail) lists them under **⚙ From flow settings** with the same *applies to this step* checkbox, and its badge counts them. *Retry current step* counts per step; *Retry flow from start* of a shared rule uses one counter for the whole flow (still at most 10).

**Per step, all at once**: right-click a step > **Skip all flow settings here** (every current shared rule, target rule and If/Then) or **Use all flow settings here**. Rules added later still apply to that step. The step's **Target** view also has **Use the flow target on this step**: untick it to send that step to its captured origin.

**Default variables** page: a `key = value` table, edited in the cells. These are the starting values of every run, usable in rules (`{{device}}`) and Manual Testing templates. Priority, lowest first:

`default variable < Run Context or Manual Testing lane value (non-blank) < value extracted during the run`

Blank keys are ignored; with duplicate keys the first one counts.

**Target** page: ordered target rules that change where matching steps connect, their Host header and TLS SNI (for example a dev-captured flow run on prod): the rule table on top, the selected rule's form below (saves as you go). A step's own target rule (its **Target** view on the icon rail) overrides them. See [Target Rules](Flowise-Target-Rules). Manual Testing ignores target rules.

There is no Aggregation page: each trigger aggregates on its own (see [Aggregation](#aggregation-and-session-handling-registration)). **Flow** page: **Enable this flow**, **Register as session-handling prerequisite** and the flow's **Organizer log** mode.

Flow settings apply on every path that runs the flow: **Run flow** / **Run step**, Manual Testing, triggered child flows, Auth Provider login and keep-alive flows, Auto Trigger (prerequisites, the live request, downstream steps), Access Flow Targets, scenario setup and teardown. Missing-variable checks (Run Context, Auto Trigger inputs, Auth Provider) also count shared rules and treat default variables as present. They are saved with the flow and copied with it; older projects open unchanged. Exports contain their values as they are.

## Change a stored request

The request and response editors in Flowise are read-only. To change a request:

- Re-capture the corrected request (for example edit it in Repeater, send it, then add it to the flow and delete the old step), or
- Use **Copy to Manual Testing**, which gives you editable request templates with `{{variable}}` placeholders. See [Manual Testing](Manual-Testing).

Values that change per run (tokens, IDs, OTPs) should not be edited by hand at all: add inject rules instead.

## Choose how a request is sent

1. Select the step.
2. Use **⋯ › Send via** on the toolbar, or right-click the step > **Send via**:
   - **Use Project settings** (default) follows the Project send mode.
   - **Standard** sends through Burp's HTTP API, even when the Project default is Proxy Pipeline.
   - **Proxy Pipeline** sends through the proxy listener configured in **Project**, even when the default is Standard.
3. The choice is saved at once for that request and survives reload and project export/import.

There is no flow-wide setting; a flow can mix modes. The override applies to every Corestra-generated send of that step: Run Flow, Run Step, Auth Provider login/keep-alive, Access setup, flow targets, teardown, retries, and Auto Trigger prerequisite and downstream steps. The live request matched by Auto Trigger is always sent by Burp itself. Send modes are explained in [Project Settings and Hotkeys](Project-Settings-and-Hotkeys).

## Run a flow or a single step

The buttons are on the Flowise toolbar.

1. Optional: set **⋯ › Context** (the button shows the current choice, for example `Context: Alice · 1 custom`):
   - **Auth Profile** supplies `credentials.*`, `auth.*`, `auth.header.*`, `auth.cookie.*` from that actor.
   - **Data Profile** supplies `data.*`. Picking an Auth Profile clears a Data Profile owned by a different Auth Profile.
   - **Custom variables…** (title **Run Context · custom variables**): one `key=value` per line; `#` lines are ignored; values may contain `=`. Custom values override profile values.
   - **Clear context** resets all three.
   The context is local UI state; it is not saved in the flow.
2. Click **Run flow** to run every enabled step from first to last, select a step and click **Run step** (`Ctrl+Enter`) to send only that one, or **Run from here** to run from the selected step to the end. **Run step** and **Run from here** reuse the values the last run of the flow ended with. **Stop** (`Ctrl+Alt+X`) takes the place of Run flow during a run and sends no further step; Run stays disabled until the request in flight has ended. **Run flow** is disabled while the flow has no enabled step.
3. Before sending, Corestra checks that every `credentials.*`, `auth.*` and `data.*` key used by enabled inject rules is available (from the context or an earlier enabled extractor). If not, **Incomplete Run Context** names the missing keys.

Results:

- Each step row shows its state live (running, done with status code and time, failed). There is no separate results table.
- A step row gets an **N not applied** pill when inject rules or extractors did not apply in the last run (missing variable, no match, empty JSON value); hover lists them.
- The run status on the toolbar names the outcome; when a step failed, click it to select that step. Every attempt, including retries, is in the [Flow Log](#inspect-traffic-in-the-flow-log); **Last sent** / **Last run** show the selected step's latest exchange.

**Run step** does not run earlier steps: variables they would extract come from the last run of the flow or from **⋯ › Context**. Use **Run flow** when steps depend on each other. **Run step** also runs a disabled step, which is handy for testing it before enabling it.

- **Render** shows the request the selected step builds (target rule, inject rules, AWS SigV4 signing) in a read-only dialog, without sending it. A Session Handler session is added only when **Run step** sends, so Render does not show it; read the sent request in the Flow Log. The [Flow Log](#inspect-traffic-in-the-flow-log) lists it as `RENDERED` (not sent), not as a failure.
- **Strict** refuses to start while a referenced variable has no value, and stops at the first inject rule that cannot be applied instead of sending the request without it. It is remembered per flow while Burp runs.
- An empty flow shows how to capture requests (right-click › Extensions › Corestra › Add to Corestra Flow, or **Ctrl+Alt+F**).

## Step details

Only **Rules** stays in the left column. **Target**, **If/Then** and **Trigger** are views on the icon rail at Corestra's right edge; they open as a drawer over the request | response area and follow the selected step. Their badges: Target `1` when a target rule applies to the step (its own or a matching flow rule), If/Then = enabled rules, Trigger `1` when the auto trigger is on.

| Tab / view | What it shows |
| --- | --- |
| **Rules** | **Inject** above **Extract**, one sentence per rule with a pill for the last run's result (the value, `no match`, `missing x`), then the shared rules under **⚙ From flow settings**. Editing opens an inline page in the tab. See [Extract and Inject](Flowise-Extract-and-Inject). |
| **Target** | The step's effective target in one line with a pill; tick **Override the target for this step** to edit the step's own target rule right there. See [Target Rules](Flowise-Target-Rules). |
| **If/Then** | Condition/action rules as sentences, each with `fired ×N` from the last run. See [Conditions and Errors](Flowise-Conditions-and-Errors). |
| **Trigger** | The form itself (no Edit button): a header **Auto trigger On/Off** with a one-line summary and warning pills, then When · What runs · As whom · Where · **Live response** (this trigger's aggregation). One column below 760 px, When beside the rest from 760 px. See [Auto Trigger](Auto-Trigger). |

There is no Execution or Notes tab.

**Pop-out window.** ⧉ on the tab strip moves the Rules tab and the step's **If/Then**, **Trigger** and **Target** views to a separate window (one per workspace, title `Corestra · flow › Step n: name`), for example on a second screen. It follows the selected step; the column keeps the step list over a **Bring back · Focus** bar. **Bring back**, the window's close button or Esc dock the tabs again with their tab, divider and maximized state. The window position is remembered and moved back onto a connected screen if needed.

## Highlight view

**Editor | ◉ Highlight** next to the Template / Saved combos (**Ctrl+Alt+I**, remembered per flow) replaces both Burp editors with a read-only view of the same message:

- Where extract rules read: filled with the variable's colour. Where inject rules write: dashed outline. One colour = one variable in the whole flow.
- A rule that adds a header, field or parameter shows the added text in italics where it will go (`+` in the gutter). A variable without a value is red; rules that find nothing are listed in a banner.
- JSON is pretty-printed and long lines wrap; the gutter marks highlighted lines (tooltip = rule details); the legend lists every variable, click a chip to focus it. **Ctrl+F** searches.
- Select a rule row in **Rules** to outline its spans, hover a row to tint them; click a span to select its rule (a shared rule opens Flow settings).
- It follows Template / Last sent / Saved / Last run. Bodies over 512 KB show a notice instead. Switch back to **Editor** for Burp's Pretty / Hex views.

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
- A **Render** appears as `RENDERED` (not sent).
- The log keeps up to 1,000 exchanges and 32 MiB of raw HTTP; older entries are evicted. An oversized exchange keeps its metadata with a "payload omitted" marker. The log lives in memory only; runs you start are also copied to Burp Organizer, which survives a restart (see [Organizer Evidence](Organizer-Evidence)).

The logged request is the final one: after injection, session handling and `Content-Length` recalculation. The stored step request never changes.

## Aggregation and session-handling registration

**Enable this flow** and session-handling registration are on the **Flow** page of **⚙ Flow settings**. Aggregation belongs to each trigger: the **Live response** section of the step's **Trigger** view.

| Control | Effect |
| --- | --- |
| **Enable this flow** | Same as the tab menu Enable/Disable. |
| **Register as session-handling prerequisite** | The flow runs whenever a Burp session handling rule invokes the action **Corestra: run prerequisite flows** (configure it in Burp Settings > Sessions). The live request is returned unchanged; the flow only refreshes state through its own requests. |
| **Add the output of these steps to the live response** | Turns this trigger's aggregation on; the list below has one check box per step in this trigger's run range ("k of N steps included"; the first enable ticks them all). |
| Mode | **Raw responses** (bodies one after another), **Summaries** (step, status code, then the body), **Extracted variables** (one `name=value` line per variable extracted by each included step; **Variables** chips limit the list, none = all). |

Aggregation only affects Auto Trigger: when this trigger fires, Burp receives the live response with the included prerequisite, live and downstream steps appended in the chosen mode (it waits for downstream steps only when one is included). Each trigger of a flow can aggregate differently. A flow-level aggregation from an older project is moved into the triggers it applied to when the project loads. See [Auto Trigger](Auto-Trigger).

## Worked example

Alice's account page on `app.example.com` needs a login token.

1. In Proxy history select `POST /api/login` and `GET /api/accounts/1001` (both made as Alice), right-click > **Corestra** > **Add to Corestra Flow** > **New Flowise flow…**, name it `Accounts - Read`.
2. The correlation summary reports one extract rule (the token from the login response) and one inject rule (the `Authorization` header of step 2). Check them on the **Rules** tab (or switch to **◉ Highlight** to see where they read and write).
3. Rename the steps `Login` and `Read account`.
4. **⋯ › Context**: choose Auth Profile **Alice** if the login step injects `credentials.username` / `credentials.password`; otherwise leave it empty.
5. **Run flow**. Both step rows show `200` and a time; the login's extract rule shows the token in its pill.
6. Open **Flow Log** and confirm step 2 carried the fresh token.

## Limits and gotchas

- Steps can only be created by capturing requests; the Flowise editors are read-only.
- The stored response is the one captured with the request. Running the flow does not replace it; actual responses are in the Flow Log and the **Last run** view.
- Error messages name steps, not internal IDs. Two steps with the same name are told apart by position, for example `Login (#2)`. Failed runs are also listed in the [Log](Log) tab.
- A step "succeeds" when any HTTP response arrives. HTTP 403 or 500 still counts as done; use If/Then rules to react to status codes.
- Flowise sends pass through the Session Handler like Proxy traffic: an enabled Session Profile whose scope matches the request can inject its session. See [Session Handler](Session-Handler).
- `Content-Length` is recalculated for every generated request after injection; an explicitly framed body that becomes empty is sent with `Content-Length: 0`.

## See also

- [Extract and Inject](Flowise-Extract-and-Inject)
- [Values and Transforms](Flowise-Values-and-Transforms)
- [Conditions and Errors](Flowise-Conditions-and-Errors)
- [Auto Trigger](Auto-Trigger)
- [Manual Testing](Manual-Testing)
- [Project Settings and Hotkeys](Project-Settings-and-Hotkeys)
