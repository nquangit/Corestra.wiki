**English** · [Tiếng Việt](VI-Getting-Started)

# Getting Started

Corestra is a Burp Suite extension for reusable multi-step HTTP flows, project-wide session handling and actor-based access-control testing. This page covers installing it, a tour of every tab, the core vocabulary, and a 10-minute first flow.

## Before you start

- Burp Suite with Montoya extension support. Use a recent release: the extension is built against Montoya API 2026.4.
- Java 21 if you build from source (Maven is also needed).
- Written authorization to test the target application.
- A dedicated Burp project file per assessment. Corestra stores flows, profiles, matrix rows and results inside the Burp project, so a temporary project loses them when Burp closes.

## Install the release JAR

1. Download `Corestra.jar` from the latest GitHub release. The file name is the same in every release, so this link always points at the newest one: https://github.com/nquangit/Corestra/releases/latest/download/Corestra.jar
2. In Burp, open **Extensions > Installed** and click **Add**.
3. Set **Extension type** to **Java** and select `Corestra.jar`.
4. Click **Next** and confirm the extension loads without errors.
5. On the **Output** tab of the extension dialog you should see a line such as `Corestra 0.3.3` (the installed version; a local build shows `dev`).
6. Open the **Corestra** tab in Burp's main tab bar.

Each release also publishes `SHA256SUMS.txt` next to the JAR if you want to verify the download.

## Build from source

```bash
git clone https://github.com/nquangit/Corestra.git
cd Corestra
mvn -q package
```

Load `target/corestra-0.1.0-SNAPSHOT-all.jar` (the shaded JAR, not the plain one) using the steps above. If Burp refuses the JAR, check that the build used Java 21.

## Update Corestra

1. Download the new `Corestra.jar` (or rebuild).
2. In **Extensions > Installed**, remove or unload the old Corestra entry, then add the new JAR. Project data stays in the Burp project and is loaded again by the new version.

Corestra can tell you when a new release exists. Turn on **Project > Extension (saved in Burp, all projects) > Check for Corestra updates on startup (one request to github.com)**. It is off by default. When on, each load sends one HEAD request to the GitHub latest-release page and, if a newer version exists, shows a banner above the Corestra tabs with **Open release page** and **Dismiss**. The same notice is written to **Output**. See [Project Settings and Hotkeys](Project-Settings-and-Hotkeys).

## Tour of the Corestra tabs

The tabs appear in this order:

| Tab | What you do there | Read |
|---|---|---|
| **Flowise** | Build and run reusable multi-step HTTP flows: steps, extract/inject rules, If/Then rules, auto-trigger rules, aggregation; Highlight view and pop-out detail window. | [Flowise: Flows and Steps](Flowise-Flows-and-Steps) |
| **Manual Testing** | Edit independent request templates with `{{variable}}` placeholders and run them by hand with a chosen session. | [Manual Testing](Manual-Testing) |
| **Authentication** | **Auth Providers** (how to log in, refresh, validate and inject) and **Auth Profiles** (the actors: Alice, Bob, Admin, Anonymous). | [Authentication](Authentication) |
| **Session Handler** | Project-wide session profiles that inject auth into live Burp traffic by scope, re-authenticate on a schedule or when a session is lost. | [Session Handler](Session-Handler) |
| **Access Testing** | Sub-tabs **Data Profiles**, **Templates**, **Flow Targets**, **Evaluation Profiles**, **Matrix**, **Results**, **Guide**: build and run authorization test matrices. | [Access Testing Overview](Access-Testing-Overview) |
| **Project** | Project details, HTTP send mode, import/export, extension settings and hotkeys, scheduler monitor, data cleanup. | [Project Settings and Hotkeys](Project-Settings-and-Hotkeys) |

A 36 px icon rail at Corestra's right edge, on every tab, opens side views as drawers (Flowise also puts the selected step's Target, If/Then and Trigger there; Manual Testing its If/Then and Compare) (see [Workspace](Workspace#icon-rail)):

| View | What you do there | Read |
|---|---|---|
| **Watch** (`Ctrl+Alt+W`) | Before/after state checks around Repeater requests (for example the balance after a transfer). | [Watch](Watch) |
| **Global Retry** (`Ctrl+Alt+G`) | Retry rate-limited or WAF-blocked responses on live Proxy, Repeater, Intruder and Scanner traffic. | [Global Retry](Global-Retry) |
| **Log** (`Ctrl+Alt+N`) | Errors, warnings and what Corestra did at runtime (with trace ids and a debug level), kept in memory. | [Log](Log) |
| **Sessions** (`Ctrl+Alt+U`) | Quick switches for Session profiles, login health, **Why this session**. | [Session Handler](Session-Handler#quick-actions-the-sessions-view) |
| **Shadow** | Replay your live requests as other actors and compare the responses. | [Shadow Replay](Shadow-Replay) |
| **Getting started** | Three short recipes that tick themselves as the project gets there; opens by itself on an empty project. | [Workspace](Workspace#getting-started) |

Corestra also adds a **Corestra** submenu to Burp's right-click menu on requests (under **Extensions** in recent Burp versions): **Add to Access Templates**, **Add to Active Flow**, **Add to Corestra Flow**, **Send to Active Manual Flow**, **Send to Manual Testing**, **Test this request as other actors…**, **Take session for** (one request; see [Authentication](Authentication#take-a-session-from-a-browser-request)), **Open this WebSocket as actors…** (on WebSocket upgrades and messages), and, in an editable request editor, **Add session selection header** and **Select session**.

## Core concepts

| Term | Meaning |
|---|---|
| Flow | A named, ordered list of HTTP steps that Corestra runs as one unit. |
| Step | One stored request plus its extract/inject rules, conditions and actions, error strategy and last captured response. |
| Extract rule | Reads a value from a request or response (header, cookie, JSON path, regex, body, status code) into a variable. |
| Inject rule | Writes a value (static, variable, template or interactive prompt) into a later request (header, cookie, query, form, JSON, regex replacement, body). |
| Variable | A value in the run's execution context, used as `{{name}}`. Scoped variables have a prefix: `{{auth.*}}` (actor auth state), `{{credentials.*}}` (Auth Profile credentials), `{{data.*}}` (Data Profile fields), `{{scenario.*}}` (values produced by setup flows). |
| Auth Provider | Describes how to obtain, refresh, validate and inject authentication: which flows to run, what success and failure look like. |
| Auth Profile | One actor (Alice, Bob, Admin, Anonymous): credentials plus the provider to use, and cached auth state. |
| Session profile | A Session Handler entry that applies an actor's auth to live Burp traffic matching its scope. Linked profiles follow an Auth Profile; standalone profiles run their own auth flow. |
| Data Profile | A business object owned by an actor (account, order, wallet) whose fields feed `{{data.*}}`. |
| Access Template | A reusable target request for access testing. |
| Flow Target | A saved snapshot of a flow used as the target of an access test. |
| Matrix row | One access test case: target, actor, data object, setup, expected result, optional post-checks and teardown. |
| Evaluation Profile | Rules that decide whether a response means ALLOW or DENY for your application. |
| Send mode | How Corestra itself sends requests: **Standard** (Montoya API) or **Proxy Pipeline** (through a Burp Proxy listener). |

## Your first flow in 10 minutes

Example: `app.example.com` has `POST /api/login` that returns `{"token":"..."}` and `GET /api/me` that needs `Authorization: Bearer <token>`. The goal is a flow that logs in and calls `/api/me` with the fresh token.

1. Browse the app through Burp so both requests are in **Proxy > HTTP history**.
2. Select both requests (login first), right-click, choose **Corestra > Add to Corestra Flow > New Flowise flow…** and name the flow `Login + me`. Alternatively select them and press **Ctrl+Alt+F**, then pick **New Flowise flow…** in the chooser.
   - When you add several requests at once, Corestra correlates them and may already create the extract/inject pair for you. A summary dialog tells you what was applied. If it did, skip to step 6 and just check the rules.
3. Open **Corestra > Flowise**, select the `Login + me` flow tab and click the `POST /api/login` step.
4. Open the **Rules** tab (left column, below the steps). In **Extract Rules**, right-click the list and choose **Add extract rule**. Fill in:
   - **Name:** `token`
   - **Source side:** `RESPONSE`, **Type:** `JSON_PATH`
   - **Selector:** `token` (press **Ctrl+Space** to pick from the captured response)
   - **Target variable:** `accessToken`
   - Click **Test extraction** to check it against the captured response, then **Save** (the rule opens as a page inside the Rules tab).
5. Click the `GET /api/me` step. In **Inject Rules**, right-click and choose **Add inject rule**:
   - **Name:** `bearer`
   - **Target:** `REQUEST_HEADER`, **Selector:** `Authorization`
   - **Value source:** `TEMPLATE`, **Value template:** `Bearer {{accessToken}}`
   - Click **Save**.
6. Click **▶ Run flow** on the Flowise toolbar. Corestra sends the login, extracts `accessToken`, injects it into `/api/me` and sends it.
7. Check the run in the **Flow Log** and on the step rows (status code and time); **◉ Highlight** (Ctrl+Alt+I) shows where the token was read and written: `/api/me` should now return 200 with the logged-in user.

Next: make this flow the login flow of an Auth Provider so every actor can reuse it ([Authentication](Authentication)), or attach it to live traffic ([Session Handler](Session-Handler), [Auto Trigger](Auto-Trigger)).

## Recommended assessment workflow

For access-control testing, this order avoids most rework:

1. Capture the important requests into Flowise.
2. Build small, single-purpose flows: login, refresh, validate, setup, target, post-check, teardown.
3. Create Auth Providers and one Auth Profile per actor under **Authentication**.
4. If you browse manually, enable a Session Handler profile per actor and choose the actor per request ([Choosing a Session](Choosing-a-Session)).
5. Create Data Profiles for objects each actor owns.
6. Turn requests into Access Templates (right-click **Add to Access Templates**, or import OpenAPI/Postman) or Flow Targets.
7. Generate or add Matrix rows; keep them disabled until reviewed.
8. Dry run / render only to validate variables before sending anything.
9. Run selected rows or the whole plan.
10. Review results, evidence, post-checks and finding drafts.
11. Export the project as a backup; the file contains every secret ([Project Settings and Hotkeys](Project-Settings-and-Hotkeys)).

## Safety notes

- Only test systems you are authorized to test.
- Dry run before sending real requests; keep generated matrix rows disabled until you have read them.
- Mark state-changing and consumable templates accurately, add post-checks for denied state-changing attempts, and use teardown for test data you create.
- Session Handler, Auto Trigger, Global Retry and Shadow replay act on live Burp traffic (including Scanner and Intruder when enabled). Scope them narrowly and disable them when not needed.
- An export contains tokens, cookies and credentials as they are. Remove them before sharing the file.

## Limits and gotchas

- Corestra data lives in the Burp project. A temporary project, or **Project > Danger Zone > Clean Burp Project Data**, loses it. Hotkeys and the update-check setting are stored in Burp user settings instead and apply to every project.
- Default hotkeys use Ctrl+Alt. On some Windows keyboard layouts Ctrl+Alt behaves like AltGr; change the keys in **Project** if a hotkey does nothing.
- Requests Corestra sends itself are marked so Session Handler, Auto Trigger and Global Retry do not process them a second time.
- A step added from Burp keeps the captured response; it is used by previews, **Test extraction** and suggestions until the step runs again.

## See also

- [Project Settings and Hotkeys](Project-Settings-and-Hotkeys)
- [Flowise: Flows and Steps](Flowise-Flows-and-Steps)
- [Flowise: Extract and Inject](Flowise-Extract-and-Inject)
- [Authentication](Authentication)
- [Access Testing Overview](Access-Testing-Overview)
- [Troubleshooting](Troubleshooting)
