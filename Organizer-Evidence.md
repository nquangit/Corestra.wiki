**English** · [Tiếng Việt](VI-Organizer-Evidence)

# Organizer Evidence: Keep Flow Runs After a Burp Restart

The Flow Log lives in memory and is gone when Burp closes. To keep evidence of the cases you tested, Corestra copies every request a **Flowise** or **Manual Testing** run sent, with its response, to **Burp Organizer**. Organizer is saved in the project file, so the items are still there after a restart, and **Burp Search** (and the Organizer filter box) finds them by their Notes.

Available from v0.33.0.

## What is copied

- Runs you start: **Run flow** / **Run step** / **Run from here** on the Flowise toolbar, and every Manual Testing run (one request, a range, the whole flow, every actor). Child flows triggered during those runs are copied too.
- Never copied: Auth Provider login flows, Access Testing setup/teardown, flows run by Burp session-handling rules, Auto Trigger on live traffic. **Render** (not sent) is not copied.
- Access Testing results are not copied automatically. To keep one, right-click it in **Results** > **Add to Organizer** (Notes `[Corestra Access #<key>] <row> · <actor> · run <id>`, key per matrix row; always sent, whatever the project switch says). See [Matrix and Results](Access-Testing-Matrix-and-Results#back-to-burp).
- The request is the one Corestra handed to Burp: variables, inject rules and session already applied, but **before** extensions loaded below Corestra rewrite it (for example body encryption). The response is the one Corestra received.
- Only exchanges with a response. A request that timed out or hit a network error stays in the Flow Log and Burp's Logger only.

## Find a flow's runs

Montoya does not let an extension create or choose an Organizer collection, so every item lands in the **Inbox**. The first Notes line is a flow tag:

```
[Corestra Flowise #7c2e91ab] Checkout · Pay as user B · run 3f9a1c2e
```

- `#7c2e91ab` is the first 8 hex digits of SHA-256(`corestra:` + area + `:` + flow id). Renaming a flow keeps it; **Duplicate** creates a new flow id, so the copy gets a new key; Flowise and Manual Testing never share a key.
- Type `#7c2e91ab` in Burp Search or the Organizer filter to list every run of that flow; type `run 3f9a1c2e` for one run. You can create your own collection in Organizer and drag the items into it.
- The item's tool is "Extensions"; Organizer's Time column is empty for items an extension adds.

## Turn it off: project, flow, step

| Where | Setting | Effect |
|---|---|---|
| **Project > Organizer evidence (saved in this project)** | checkbox, **on by default** | Switch for the whole project. Saved in the project (not in Burp's settings), so each project has its own, and it travels with project export/import. |
| **⚙ Flow settings** | **Organizer log (steps without their own):** `Full` / `Omit response body` / `Off` | Mode of every step that has no mode of its own. |
| Right-click a step > **Organizer log** | `Same as flow (…)` / `Full` / `Omit response body` / `Off` | The step's own mode wins over the flow's. Steps not at Full show `Org: no body` or `Org: off` on their row. |

`Omit response body` keeps the request and the response headers and drops the body; the Notes get a second line such as `[response body omitted: 2.4 MB image/png]`. Use it for steps that download images or files.

`Off`, at any level, only stops the copy: the request is still sent and still appears in Burp's **Logger**.

## Project file size

The project file grows by about the raw size of each request plus response; Burp does not compress it. For example 1,000 runs × 5 steps × 8 KB ≈ 40 MB, about the size of a normal session's Proxy history. Large images or files sent again and again are what make the file grow: set those steps to `Omit response body` or `Off`.

## Limits and gotchas

- Temporary projects and Burp Community have no project file: Organizer is lost when Burp closes.
- Corestra never reads Organizer back or deletes items; clean up in Organizer yourself.
- Notes and messages show raw values (tokens, cookies). Treat Organizer like Proxy history when you share a project file.

## See also

- [Flows and Steps](Flowise-Flows-and-Steps#inspect-traffic-in-the-flow-log): the in-memory Flow Log.
- [Manual Testing](Manual-Testing)
- [Project Settings and Hotkeys](Project-Settings-and-Hotkeys)
