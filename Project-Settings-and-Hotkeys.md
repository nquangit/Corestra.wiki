**English** · [Tiếng Việt](VI-Project-Settings-and-Hotkeys)

# Project Settings and Hotkeys

The **Project** tab holds everything that is not a feature on its own: project details, how Corestra sends its own HTTP requests, import/export with secret sanitization, extension-wide settings (update check and hotkeys), the scheduler monitor and the data cleanup button. Use it when you set up a new assessment, share a project, or something about sending or scheduling looks wrong.

## Before you start

Read [Getting Started](Getting-Started) for the tab tour and vocabulary.

## What is on the Project tab

| Section | Contents | Stored in |
|---|---|---|
| **Project Details** | **Name:**, **Owner:**, **Description:**, **Note:**, created/updated time, counts of flows, steps and rules | Burp project |
| **HTTP send mode** | **Standard** / **Proxy Pipeline**, **Proxy host:**, **Port:** | Burp project |
| **Organizer evidence (saved in this project)** | copy requests sent by Flowise and Manual Testing runs to Burp Organizer (on by default; see [Organizer Evidence](Organizer-Evidence)) | Burp project |
| **Import / Export** | **Import Project**, **Export Project**, **Access export:** mode, **Import Flow(s)**, **Export Flow(s)** | files you choose |
| **Reusable transforms** | **Transform groups…**: named transform chains used in rules as `group:NAME` (see [Values and transforms](Flowise-Values-and-Transforms#transform-groups)) | project data |
| **Extension (saved in Burp, all projects)** | update check checkbox, **TOTP: wait for a fresh code…** and **Re-authenticate shortly before an extracted JWT expires** checkboxes (both on by default), **TOTP clock offset** (seconds added to system time for every TOTP code, ±3600, default 0), hotkey fields, **Apply**, **Defaults** | Burp user settings |
| **Scheduler Jobs** | live monitor of Session Handler maintenance jobs | memory only |
| **Danger Zone** | current Corestra data size, **Refresh size**, **Clean Burp Project Data** | — |

Text fields save when you press Enter or leave the field.

## Choose the HTTP send mode

The send mode decides how Corestra sends requests it generates itself (flow runs, login/refresh/keep-alive, Access Testing, retries, auto-trigger prerequisite and downstream steps). It does not change how Burp sends your own Proxy or Repeater traffic.

| Mode | How requests go out | Use when |
|---|---|---|
| **Standard** (default) | Burp's Montoya HTTP API, like an extension request. | Almost always. |
| **Proxy Pipeline** | Corestra opens a socket to a Burp Proxy listener and sends the request through it (HTTPS via `CONNECT` and TLS through Burp). | You want Corestra traffic to pass Burp Proxy: show up in Proxy history, go through match/replace rules or an upstream proxy chain, or be seen by tools that only watch Proxy traffic. |

1. Open **Corestra > Project**.
2. In **HTTP send mode**, select **Standard** or **Proxy Pipeline**.
3. For Proxy Pipeline, set **Proxy host:** and **Port:** to an active listener from Burp's **Proxy > Proxy settings** (default `127.0.0.1` and `8080`). Press Enter or leave the field to save.

The proxy host and port stay editable even in Standard mode, because a single step can override the mode: in Flowise select the step and use **Send via** (**Use Project settings**, **Standard**, **Proxy Pipeline**). A step set to Proxy Pipeline always uses the host and port from this tab. See [Flowise: Flows and Steps](Flowise-Flows-and-Steps).

Proxy Pipeline timeouts: 10 s to connect to the listener, 30 s to read.

## Export a project

1. Open **Corestra > Project**.
2. Choose the **Access export:** mode (default `SANITIZED_EXPORT`). Despite its label, the mode applies to the whole project file: flows, manual drafts, Authentication, Access Testing, Session Handler profiles and watches.
3. Click **Export Project**. For `FULL_EXPORT` you must confirm a warning first.
4. Pick a file name (default: the project name, or `corestra-project.json`) and save.

| Mode | What happens to secrets | Use for |
|---|---|---|
| `SANITIZED_EXPORT` | Secret values are replaced with `<redacted>`. | Sharing with teammates or attaching to a ticket (default). |
| `EXCLUDE_SECRETS` | Secret values are removed (empty), auth state and session state values are dropped. | Sharing a configuration skeleton with no trace of secrets. |
| `FULL_EXPORT` | Everything as stored, including tokens, cookies, credentials and object IDs. | Your own backup in trusted storage. |
| `ENCRYPTED_EXPORT` | Not implemented; not offered in the UI. | — |

In both sanitized modes Corestra:

- redacts credentials, cached auth state, session state values and sensitive Data Profile keys;
- redacts `Authorization`, `Cookie` and other sensitive-named headers, JWTs, and inline fields such as `access_token`, `refresh_token`, `csrf_token`, `session_id`, `api_key`, `client_secret`, `password`, `device_id`, `card_number` in stored requests (paths, headers and bodies of flow steps, manual drafts and watch probes);
- redacts hardcoded values in inject rules and Session Handler injection rules, TOTP secrets and OTP-named keys;
- drops the captured last response of every step, because responses can contain arbitrary secrets;
- keeps placeholder-only values such as `Bearer {{auth.accessToken}}`, so the imported project still works once someone fills in credentials.

Runtime Access Testing scenarios are never stored in project files.

## Import a project

1. Click **Import Project** and choose a `.json` file exported by Corestra.
2. Read the summary: counts of flows, auth providers and profiles, data profiles, templates, evaluation profiles, matrix rows, results, evidence, report drafts, manual drafts, session profiles, watches, and the send mode.
3. Choose **Merge**, **Replace All** or **Cancel**.

What Merge and Replace All change:

| Data | Merge | Replace All |
|---|---|---|
| Flowise flows | Imported flows are added. A flow whose ID already exists is added as a separate copy with a new ID. | Existing flows are removed first. |
| Manual Testing drafts, watches | Added; an imported item with the same ID replaces the existing one. | Existing items are removed first. |
| Authentication, Access Testing (providers, profiles, data profiles, templates, matrix, results, evidence, drafts) | Replaced by the file's content. | Replaced. |
| Session Handler profiles | Replaced by the file's content. | Replaced. |
| Project settings (HTTP send mode, proxy listener, Global Retry profiles, session-selection settings) | Replaced by the file's settings. | Replaced. |

Import is refused while a Manual Testing request is being sent; wait for it to finish. After importing a sanitized file, re-enter every value shown as `<redacted>` or left empty (credentials, static secrets) before running anything.

## Export or import flows only

- **Export Flow(s)** opens **Select Flows to Export** (all flows selected; equal names are told apart by step count and position). The file is a flow-only document named `flows-export.json` by default.
- **Import Flow(s)** reads such a file and asks **Merge** or **Replace All** for the Flowise flows only.

Flow-only export is **not sanitized**: it contains the stored requests with their headers and the captured last responses. Treat it like a full export, or use **Export Project** with a sanitized mode to share flows.

## Turn the update check on or off

1. In **Extension (saved in Burp, all projects)**, tick or clear **Check for Corestra updates on startup (one request to github.com)**.
2. The setting is saved at once in Burp's user settings (never in project data) and takes effect on the next load of the extension.

When enabled, each load sends one HEAD request to `https://github.com/nquangit/Corestra/releases/latest` (no GitHub API, no retry). If a newer version exists, a banner appears above the Corestra tabs with **Open release page** and **Dismiss**, and a line is written to the extension **Output**. The installed version is always printed to **Output** on load.

## Hotkeys

Hotkeys are Burp-wide and stored in Burp user settings, so they apply to every project.

| Field on the Project tab | Default | Where it works | What it does |
|---|---|---|---|
| **Add to Flowise flow…** | `Ctrl+Alt+F` | Any Burp view with a selected request (HTTP history, Logger, site map, Repeater, Intruder, editors) | Opens a searchable chooser at the cursor listing the Flowise flows (the open one first) and **New Flowise flow…**. Arrow keys and Enter pick. Several selected requests become several steps. |
| **Send to Manual flow…** | `Ctrl+Alt+J` | Same as above | The same chooser for Manual Testing flows, with **New manual flow…**. |
| **Add session selection header (editor)** | `Ctrl+Alt+H` | An editable request editor, such as Repeater | Inserts a session-selection header (for example `X-Corestra-User: Alice`) chosen from the configured choices. |
| **Select session (editor)** | `Ctrl+Alt+S` | An editable request editor | Lists Session Handler profiles and sets the scope headers so the request matches the chosen profile. |
| **Copy credential / TOTP (anywhere in Burp)** | `Ctrl+Alt+O` | Every Burp window: any tab, dialog or the Corestra tab | Lists every Auth Profile credential (raw value) and TOTP secret (live code); Enter copies. See [Authentication](Authentication#copy-a-credential-or-totp-code-from-anywhere). |
| **Insert session variable (editor)** | `Ctrl+Alt+V` | An editable request editor | Lists the session variables (`{{auth.*}}`, `{{credentials.*}}`, `{{session.*}}`, `{{totp:...}}`) and inserts the chosen one at the caret or over the selection. See [Choosing a Session](Choosing-a-Session#request-templates-in-repeater). |

The two session hotkeys are explained in [Choosing a Session](Choosing-a-Session). The same actions are in the right-click **Corestra** menu, where the menu item shows the current hotkey.

### Keys inside the Corestra tab

These work while the Corestra tab (or the named area) has focus and are listed on the same Hotkeys page:

| Action | Default | Where |
|---|---|---|
| **Open command palette** | `Ctrl+Alt+K` | Anywhere in the Corestra tab: go to a tab, flow, profile or settings page, or run an action |
| **Collapse / restore detail tabs** | `Ctrl+Alt+D` | Flowise and Manual Testing detail tabs (brings a popped-out window to the front) |
| **Toggle the extract/inject Highlight view** | `Ctrl+Alt+I` | Flowise request/response editors |
| **Save the open extract/inject rule editor** | `Ctrl+S` | Flowise Rules tab, inline rule editor page |
| **Switch manual flow** | `Ctrl+Alt+P` | Manual Testing |
| **Check now** | `F5` | Watch > Console |
| **Show / hide the Watch view** | `Ctrl+Alt+W` | Anywhere in the Corestra tab (icon rail) |
| **Show / hide the Global Retry view** | `Ctrl+Alt+G` | Anywhere in the Corestra tab (icon rail) |
| **Show / hide the Log view** | `Ctrl+Alt+N` | Anywhere in the Corestra tab (icon rail) |
| **Show / hide the Sessions view** | `Ctrl+Alt+U` | Anywhere in the Corestra tab (icon rail) |
| **Hide / bring back the side drawer** | `Ctrl+Alt+B` | Anywhere in the Corestra tab (keeps the drawer's state) |
| **Save the open editor** | `Ctrl+S` | Auth Provider / Auth Profile drawer |

### Change a hotkey

1. Open **Corestra > Project > Hotkeys**.
2. Select a row and press Enter (or double-click), then press the new combination; Delete disables a hotkey; right-click **Reset to default** restores one.
3. A valid change is saved at once and works immediately; a toast offers **Undo**. A row in red is invalid and is not saved (the rest of the page still saves); **Revert** drops invalid edits, **All defaults** restores every default.

Format rules: one or more modifiers from `Ctrl`, `Alt`, `Shift`, `Meta`, `Cmd` (keys used inside the Corestra tab need `Ctrl`, `Alt` or `Meta` unless they are `F1`–`F24`), then exactly one key. Duplicates are allowed, so check that two actions you use in the same place do not share a key.

If Burp itself refuses a combination (for example it clashes with another shortcut), Corestra writes `Corestra: Burp did not register hotkey ...` to the Corestra [Log](Log) view (area **Hotkeys**) and to Burp's extension **Errors** output. Pick another combination.

### Rule copy and paste keys

Two fixed keys work on rule tables (Flowise and Manual Testing **Rules**, the **Shared rules** page of Flow settings) and on the step list, only while one of them has focus:

| Key | What it does |
|---|---|
| `Ctrl+Alt+C` | **Copy rule(s) to clipboard**: the selected rules (on the step list, all rules of the selected step) as JSON. |
| `Ctrl+V` | **Paste rules** from the clipboard into the selected step (or into Flow settings). |

They are not configurable on the Project tab, and Burp's own editors keep their Ctrl+V. Details: [Copy rules](Flowise-Extract-and-Inject#copy-rules-to-other-steps-or-through-the-clipboard).

## Monitor scheduler jobs

**Scheduler Jobs** shows the Session Handler maintenance jobs (scheduled re-authentication and keep-alive) as they run.

The summary line reads `Active · Workers: 1 / 4 · Queued: 0 · Handlers: 3` (state, busy and maximum workers, queued jobs, number of jobs). Columns:

| Column | Meaning |
|---|---|
| **Handler** | Session profile name. |
| **Actor** | Linked Auth Profile name, or `Standalone`. |
| **Flow / Mode** | `Authentication` or `Keep-alive`, plus the flow name (`(deleted flow)` if the flow no longer exists). |
| **State** | `Not started`, `Stopped`, `Disabled`, `No auth configured`, `Waiting for schedule`, `Due / waiting for worker`, `Queued`, `Running`, `Retry / backoff`. |
| **Interval** | Scheduler interval in seconds. |
| **Last started**, **Last finished**, **Duration** | Timing of the last attempt; a running job shows `... ms (running)`. |
| **Next run (estimated)** | `Due`, or `In N s · time`, including backoff after failures. |
| **Last result** | Outcome text of the last attempt. |

The table refreshes once per second only while the Project tab is visible; hiding it does not stop scheduling. It keeps runtime data in memory only, never shows HTTP messages or auth values, and adds nothing to the Burp project. Manual or traffic-triggered authentication can move the next run without appearing as a scheduler attempt. Setting up schedules is covered in [Session Handler](Session-Handler).

## Check data size and clean project data

**Danger Zone** shows `Current Corestra data: <size> in <n> project entries`, measured in the background when you open the tab. Click **Refresh size** to measure again. `(partial)` means some entries could not be read or measured; hover for the counts.

This is the size of Corestra's own stored strings (including auth checkpoints and recovery copies of damaged documents). It is not the size of the Burp project file and excludes Burp's HTTP history and Logger data, so a small number here does not explain a large project file.

**Clean Burp Project Data** permanently deletes, after a confirmation: all flows, Manual Testing drafts, Authentication and Access Testing configuration, results and evidence, Session Handler profiles and state, watches, project metadata, settings and recovery data. Export first if you need anything. Hotkeys and the update-check setting are kept because they live in Burp user settings.

## Limits and gotchas

- The **Access export:** mode covers the entire project file, not only Access Testing.
- **Export Flow(s)** is never sanitized and includes captured responses.
- Import replaces Authentication, Access Testing, Session Handler profiles and project settings even when you choose **Merge**; only flows, manual drafts and watches are merged.
- Sanitization is pattern-based. Secrets in unusual field names or free text can survive; review a sanitized file before sending it outside your team.
- Proxy Pipeline needs a running listener. If the listener is stopped or the port is wrong, every Corestra send fails with a connection error (see [Troubleshooting](Troubleshooting)).
- An invalid **Port:** value (not 1 to 65535) is rejected with **Invalid Project Settings** and the previous value is restored.
- Stored hotkeys that became invalid (for example edited by hand) fall back to the defaults.

## See also

- [Getting Started](Getting-Started)
- [Choosing a Session](Choosing-a-Session)
- [Session Handler](Session-Handler)
- [Flowise: Flows and Steps](Flowise-Flows-and-Steps)
- [Troubleshooting](Troubleshooting)
