**English** · [Tiếng Việt](VI-Errors)

# Errors

The **Errors** tab (just before **Project**) collects Corestra's runtime errors from every feature in one place. Failures on live traffic and in background work no longer get lost in Burp's extension output, and failed runs started from the UI stay visible after you move on.

## Before you start

- Corestra is installed and loaded (see [Getting Started](Getting-Started)).
- Nothing to configure: the tab fills itself as errors happen.

## What is recorded

| Area | Examples |
| --- | --- |
| **Flowise** / **Manual Testing** | A flow run failed: the flow name and the reason, including the name of the step that failed. A failed triggered child flow reads `Triggered flow 'name' failed: reason`. |
| **Auth** | An Auth Provider login/setup flow or a scenario setup flow failed. |
| **Auto Trigger** | A live request was stopped because an input or the session was missing, or the "stop at" step was deleted. |
| **Session** | A request template still has unresolved variables, a request was stopped, or a scheduled re-authentication failed. |
| **Global Retry** | Resending a request failed. |
| **Watch** | A probe before or after the Repeater request failed. |
| **Hotkeys** | Burp refused to register a hotkey. |
| **Storage** | Saved data could not be read and was moved to a `*.quarantine` key (see [Troubleshooting](Troubleshooting#install-hotkeys-and-ui)). |

Not recorded: informational messages, runs you cancelled from a prompt, and input validation errors, which stay in their dialogs as before. Every error still goes to Burp's **Extensions > Corestra > Errors** output too.

## Read the log

1. Open **Corestra > Errors**. The tab title shows how many errors arrived since you last opened it, for example `Errors (3)`.
2. The table has the columns **Time** (`HH:mm:ss.SSS`), **Area**, **Source** (flow › step, profile or provider name), **Message** (first line) and **×N**. Identical errors in a row collapse into one row: its count goes up and its time is updated.
3. Narrow the list with **Area:** (**All areas** or one area) and **Search:** (text in the source or message). The counter on the right shows, for example, `12 of 40 entries`.
4. Select a row to read the full entry below the table: full date and time, the first time for a repeated error, area, source and the complete message.
5. **Clear** removes every entry.

Messages use names for flows, steps, profiles and providers, never internal IDs. Two steps with the same name are told apart by position, for example `Login (#2)`; something that was deleted since shows as `(deleted)`.

## Worked example

A Flowise flow `Orders - Create` calls `Auth - Refresh` through a `TRIGGER_FLOW` action, and the run fails.

1. The tab title shows a count of new errors, for example `Errors (1)`. Open it.
2. A row shows area **Flowise**, source `Orders - Create` and the message `Triggered flow 'Auth - Refresh' failed: …` followed by the refresh flow's own reason, which names its failing step.
3. Go back to Flowise, open **Flow Log** with **All flows (incl. child flows)**: the refresh run has its own entries, so you can read the request and response of the step that failed.

## Limits and gotchas

- The log lives in memory only: at most the newest 2,000 rows, each message up to 16 KB (longer ones end with `… [truncated]`). It is never saved with the project and is empty after the extension reloads.
- Only consecutive identical errors are collapsed. The same error with other errors in between gets a new row.
- Run results still appear in their own panels (Flowise **Execution**, Manual Testing run progress); the Errors tab adds a central list, it does not replace them.

## See also

- [Troubleshooting](Troubleshooting)
- [Flowise: Flows and Steps](Flowise-Flows-and-Steps)
- [Flowise: Conditions and Errors](Flowise-Conditions-and-Errors)
- [Session Handler](Session-Handler)
- [Project Settings and Hotkeys](Project-Settings-and-Hotkeys)
