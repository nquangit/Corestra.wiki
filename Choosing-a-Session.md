**English** · [Tiếng Việt](VI-Choosing-a-Session)

# Choosing a session

When several Session Profiles exist (Alice, Bob, Admin), each live request needs to end up with exactly one of them. This page shows the four ways to choose: the `X-Corestra-User` marker header, **Select session** (Ctrl+Alt+S), **Add session selection header** (Ctrl+Alt+H) and the **Send with session…** popup, and explains which profile wins when more than one matches.

## Before you start

- Session Profiles must exist and be configured; see [Session Handler](Session-Handler).
- Each actor normally comes from an Auth Profile in [Authentication](Authentication).

Running example: `app.example.com`, Auth Profiles Alice, Bob and Admin, each with the Session Profile Corestra created automatically.

## Which way to use

| Method | You do | Best for |
| --- | --- | --- |
| `X-Corestra-User` header | Type `X-Corestra-User: Bob` in the request | Repeater work, saved requests, Intruder |
| **Select session** (Ctrl+Alt+S) | Pick a profile from a list; Corestra writes the headers its scope needs | Switching actor quickly without remembering header names |
| **Add session selection header** (Ctrl+Alt+H) | Pick one of the header values configured in scopes | Inserting a known selector header |
| **Send with session…** | A popup asks which existing session to use when the request is sent | Deciding at send time, comparing actors on the same request |

## The X-Corestra-User marker header

Every new Auth Profile gets a disabled Session Profile with the same name and a Custom scope of one condition:

```text
HEADER  X-Corestra-User  ^Alice$
```

1. In **Session Handler**, select the `Alice` profile and tick **Enabled**. Do the same for Bob and Admin.
2. In Repeater, add the header and send:

```http
GET /api/accounts/42 HTTP/1.1
Host: app.example.com
X-Corestra-User: Bob
```

3. Corestra picks the Bob profile, injects Bob's session, and **removes `X-Corestra-User` before the request leaves Burp**. The server never sees it. Logger shows the request without the header.

Details:

- The value is the Session Profile name with accents folded to ASCII (`Quản trị` becomes `Quan tri`, `đ` becomes `d`) because Burp sends header bytes as Latin-1; any other non-printable character becomes `-`.
- Regex metacharacters `\ ^ $ . | ? * + ( ) [ ] { }` in the name are escaped once in the pattern: `Alice` gives `^Alice$`, `a.b` gives `^a\.b$`. The header value you type is the plain name (`a.b`).
- If the name was taken, the profile is `Alice (2)` and the header value is `Alice (2)`.
- The header is stripped on every path: live traffic through the Session Handler, and Corestra's own sends (flows, Manual Testing, Access Testing).
- Every copy of the header is removed before a request leaves.
- Only `X-Corestra-User` (and PwnFox's `X-PwnFox-Color`) is stripped. If you build scopes on another header such as `X-User`, it reaches the server unless the **Send with session…** strip header removes it.

**A named user never falls back to General.** A request naming a user is served only by that user's profile, even when another profile's scope (for example Burp target scope) also matches. If preparing its session fails, the not-ready policy applies (default `503`, see [Session Handler](Session-Handler#when-the-session-is-not-ready-fail-closed)) instead of sending the request with the captured identity. A live request naming a user that no enabled profile matches gets the same Corestra `503` and a WARN with the value, for example:

- `no session for X-Corestra-User: Bob (session 'Bob' is off …)`; the **Sessions** view then offers **Enable** for it;
- `… does not take INTRUDER requests` (the profile's **Requests from** excludes the tool);
- `no Session profile matches …`.

**Flowise and Manual Testing stop too.** This covers Flowise runs and Manual Testing actors on **default** (Session Handler scope / selection). A request naming such a user is not sent, and the run fails with the same `no session for X-Corestra-User: Bob (…)`, also in the Log. They also stop when Bob's profile is on but not ready (login failed, Auth Profile or Provider off), whatever the provider's **Live traffic** choice is. When a prerequisite step of an [Auto Trigger](Auto-Trigger#when-a-request-is-stopped) names such a user, the live request is stopped. Requests that name nobody are not affected. To send a step as it is, remove the header from it.

## PwnFox colours

If you browse with PwnFox containers, map each container colour to a user: **PwnFox colours…** (Session Handler, next to **Send with session…**) maps blue, cyan, green, yellow, orange, red, pink and magenta to Auth Profiles. Stored per project.

- A request from a mapped container (`X-PwnFox-Color`) uses that Auth Profile's linked Session profile, found by link, so a renamed profile such as `admin (2)` still works. It never falls back to General: when that user is off or has no linked profile, Burp gets the same Corestra `503`.
- A container sends its colour to every site it opens, so the session is added only when the request is **in Burp's target scope** or matches the **profile's own non-header conditions** (for example its login hosts). Other hosts get no session: one WARN line per host in the Log, and **PwnFox colours…** lists the hosts it skipped (v0.56.0).
- An explicit `X-Corestra-User` wins over the colour.
- An unmapped colour is logged once at WARN and the request uses the normal scope.
- `X-PwnFox-Color` is always removed before a request leaves.

## Select session (Ctrl+Alt+S)

Select session lists every Session Profile and, for the one you pick, writes exactly the headers its scope needs into the request in the editor. It never changes the Host, target, path, method or body.

1. Open a request in an editable editor (Repeater, or any request editor you can type in).
2. Press **Ctrl+Alt+S**, or right-click and choose **Corestra > Select session**.
3. A list titled **Select session** opens at the pointer ("Sets the headers the profile's scope needs (never Host)"). Type to filter, Up/Down to move, Enter to pick, Esc to close. In the right-click menu the same rows appear as a submenu.
4. Pick `Bob`. Corestra sets `X-Corestra-User: Bob` (replacing any existing `X-Corestra-User`, whatever its case) and shows a toast such as `Corestra: Bob — X-Corestra-User: Bob`.
5. Send the request.

How each row reads:

| Row | Meaning |
| --- | --- |
| `Bob` · `X-Corestra-User: Bob` | Selectable; these headers will be set. |
| `Alice` · `already matches` | The request already meets Alice's scope; picking it only confirms (`Corestra: request already matches Alice`). |
| `Admin  (off)` · `X-Corestra-User: Admin` | The profile is disabled. You can still pick it, the headers are written, and the toast adds `(profile is off)`; enable the profile in Session Handler or it will not be used. |
| `Bob` · `X-Corestra-User: Bob · Alice matches first` | Selectable, but after the change an earlier enabled profile (Alice) would still win. Fix the scopes or the list order. |
| greyed row with red text | Not selectable; the text is the reason (table below). |

Reasons a profile cannot be picked:

| Reason | Cause | What to do |
| --- | --- | --- |
| `host mismatch: needs ^admin\.example\.com$` | A HOST condition, or a `HEADER Host` condition, is not met. Select session never rewrites Host. | Point the Repeater target at the right host. |
| `port mismatch: needs ...`, `protocol mismatch`, `path mismatch`, `method mismatch`, `body mismatch` | A non-header condition is not met. | Change the request yourself. |
| `header X-Role: needs ^(a\|b)$` | A HEADER condition whose pattern is a real regex, not a literal value, or an invalid header name. | Type the header yourself, or simplify the pattern to `^value$`. |
| `X-User conditions conflict` | Two conditions on the same header need different values. | Fix the scope. |
| `outside Burp target scope` | The profile uses `BURP_TARGET_SCOPE` and the request is not in Burp's target scope. | Add the host to Burp's target scope. |
| `invalid scope condition` | A condition has an invalid regex. | Fix it in Session Handler > Scope. |
| `no usable scope rule` | Every scope rule is empty. | Add conditions to a rule. |

Which headers are written:

- Only unmet HEADER conditions whose pattern is a plain literal: `^Alice$`, `Alice`, `^a\.b$`, `\Qa.b\E`. The anchors and escapes are removed to get the value.
- A HEADER condition with a blank pattern ("header must exist") gets the value `1`.
- With scope rules, shared conditions plus one rule are used; among the rules that can be satisfied, the one needing the fewest headers wins.
- Conditions the request already meets are left alone.
- The built-in **General** profile is not listed.

If no Session Profiles exist, the hotkey shows `Corestra: no Session Handler profiles yet`; the menu item reads `Select session  (no Session Handler profiles)`. In a read-only viewer the hotkey shows `Corestra: focus an editable request editor (e.g. Repeater)`.

## Add session selection header (Ctrl+Alt+H)

This inserts one header value taken from your configuration, without checking any other condition.

1. In an editable request editor press **Ctrl+Alt+H**, or right-click **Corestra > Add session selection header**.
2. With one configured value it is inserted directly; with several, a chooser titled **Add session selection header** lists them (label on the left, `Header: value` on the right).
3. The header replaces an existing one with the same name.

The list contains:

- The **Send with session…** selection header, labelled `Ask for session when sent`, when session selection is enabled (for the preset: `X-User-Selection: 1`).
- Every literal HEADER condition of **enabled** Custom-scope Session Profiles, labelled with the profile name, or `Profile / Rule` for rule conditions.

Duplicates (same header and value) appear once. With nothing configured you get a toast explaining to enable Send with session or add a literal HEADER condition such as `^Alice$`.

Difference from Select session: Ctrl+Alt+H lists header values (enabled profiles only) and inserts one; Ctrl+Alt+S lists profiles (including disabled ones), checks the whole scope against the request and writes every header the profile needs.

## Send with session… popup

A project-wide prompt that asks, at send time, which existing session to apply.

1. Prepare sessions: enable each Session Profile, click **Run Auth Now** and check its **State**.
2. In **Session Handler**, click **Send with session…**. The dialog **Send with session — project settings** opens.
3. Tick **Enable session selection for matching live requests**.
4. **Tools:** tick the tools that may ask: `REPEATER` (default), `PROXY`, `INTRUDER`, `SCANNER`. At least one is required.
5. **Scope:** request conditions, edited like a Session Profile scope. Click **X-User-Selection preset** for the default: a shared `HEADER X-User-Selection` condition with a blank pattern (header present, any value).
6. **Timeout (s):** 1 to 3600, default 300.
7. **Strip header (blank = keep):** default `X-User-Selection`; removed only when selection actually runs.
8. Click **Save**.

Then in Repeater:

```http
POST /api/transfer HTTP/1.1
Host: app.example.com
X-User-Selection: ask
Content-Type: application/json

{"from":"acct-42","amount":1}
```

Click **Send**. The **Corestra — Send with session** dialog shows the tool, method and URL, and a list of usable sessions (profile name, plus linked actor name and role). Choose one and click **Continue**. Corestra re-checks the session, applies its injection rules in required mode and sends. Each matching request asks again; nothing is remembered.

A session is offered only when:

- the Session Profile is enabled and its state is present and not expired by Corestra's TTL;
- for linked profiles: the actor is enabled and its provider exists and is enabled (or the actor is Manual);
- no authentication or maintenance is running for that profile or actor;
- every applicable injection rule renders completely from the current state and uses `OVERWRITE` (provider mode `OVERRIDE`). `APPEND` or `SKIP_IF_PRESENT` rules make the profile unavailable, because they could keep or mix the original authentication.

**Cancel**, closing the dialog, Esc, timeout, no usable session, a session that expires while you choose, or an injection failure all **drop** the request. There is no fallback to the original session, another profile, or a login. The reason is in the Corestra [Log](Log) tab. The popup shares its queue with interactive input prompts, and the timeout includes waiting time.

The popup never logs in. If no session is offered, check Enabled, **Run Auth Now**, State/TTL, tool filters on local rules, and write strategies.

## Request templates in Repeater

A request that goes through a session (a scope match, including `X-Corestra-User`, or the **Send with session…** popup) has its placeholders filled in just before it is sent, before the profile's injection rules run. Write them anywhere: request line, headers or body. Nothing else needs setting up, except in **Proxy** traffic, where **Project > Variables > Render variables in Proxy traffic** must be on (off by default).

| Placeholder | Value from |
| --- | --- |
| `{{auth.<key>}}`, `{{auth.header.<name>}}`, `{{auth.cookie.<name>}}` | State of the linked Auth Profile |
| `{{credentials.<key>}}` | Credentials of the linked Auth Profile (username, password, …) |
| `{{session.<key>}}` | State of a standalone (unlinked) Session Profile |
| `{{totp:<any key above>}}` | Current TOTP code of a stored secret, for example `{{totp:credentials.otp}}` |

Example:

```http
POST /api/mfa/verify HTTP/1.1
Host: app.example.com
X-Corestra-User: Alice
Content-Type: application/json

{"user":"{{credentials.username}}","code":"{{totp:credentials.otp}}"}
```

To avoid typing names, press **Ctrl+Alt+V** in the request editor (or right-click **Corestra > Insert session variable**). The picker lists the variables of the session that already matches the request, with a short value preview (first 8 characters, TOTP with its live code; the `{{runtime.*}}` templates sit in a **Runtime values ›** sub-list); when no session matches yet it lists every profile's variables. The pick is inserted at the caret or replaces the selected text.

- A placeholder the session does not have is sent unchanged and listed in the Corestra [Log](Log) tab. Other `{{...}}` text (outside `auth`, `credentials`, `session`, `data`) is never touched.
- Requests no session handles are not rendered.
- Repeater keeps showing your template; the rendered request that was actually sent is in **Logger**.
- `{{data.*}}` (Data Profiles) is not filled in here.

## Which profile wins

For each live request the Session Handler decides in this order:

1. **Corestra's own traffic** (flows, retries, Proxy Pipeline sends) and traffic from **other extensions** are not processed (unless an Auto Trigger session binding captures extension traffic). `X-Corestra-User` is still stripped.
2. **Named user**: a request with `X-Corestra-User` (or a mapped PwnFox colour) gets that user's profile or a Corestra `503`; nothing below is tried.
3. **Send with session…**: if enabled and the request matches its tools and scope, the popup decides. The chosen profile's own scope is ignored for this request; tool filters of its local rules still apply.
4. **Scope match**: otherwise the **first enabled** profile in the **Session profiles** list (General excluded) whose scope matches. If several match, the first one wins. New profiles are appended to the end; **Duplicate** inserts the copy right after the original.
5. **General**: if nothing matched, the General profile is used when it is enabled and its scope (Burp target scope by default) matches. By default it has no authentication, so nothing is injected.
6. Otherwise the request is sent unchanged.

To see which step decided for a given request, open **Sessions › Why this session** ([Session Handler](Session-Handler#why-this-session)).

Select session shows the result of step 4 in advance: `Alice matches first` means Alice would still win after the headers are set.

Other features choose sessions on their own: Access Testing uses each row's Target Auth Profile with an isolated transport; Auto Trigger can bind the triggering request's session for the whole flow ([Auto Trigger](Auto-Trigger)); Manual Testing can follow the project selection or a fixed session ([Manual Testing](Manual-Testing)).

## Change the hotkeys

**Project > Extension** has the fields **Add session header (editor)** (default `Ctrl+Alt+H`), **Select session (editor)** (default `Ctrl+Alt+S`) and **Insert session variable (editor)** (default `Ctrl+Alt+V`). Clear a field to disable it. Each Corestra hotkey must be different. If Burp refuses a combination (clash with another shortcut), the reason is logged in the Corestra [Log](Log) tab; on some Windows layouts Ctrl+Alt behaves as AltGr, so pick other keys. See [Project settings and hotkeys](Project-Settings-and-Hotkeys).

## Limits and gotchas

- Select session only edits headers. A profile scoped to another host stays unselectable until you change the request target.
- Picking a disabled profile writes its headers but the Session Handler will not use it until you enable it.
- Header values are only derived from literal patterns. `(?i)^alice$` or `^(alice|bob)$` are not literals; type those headers yourself.
- Both hotkeys work only in a request editor (Burp's message-editor hotkey context). Ctrl+Alt+H only lists enabled profiles; Ctrl+Alt+S lists all.
- Only `X-Corestra-User` and `X-PwnFox-Color` are always stripped; other selector headers reach the server unless they are the Send with session strip header.
- The Send with session popup lists profiles by name (plus actor/role for linked profiles). Profiles with the same name appear as `Name #1`, `Name #2` in Session Handler list order.
- Send with session checks Corestra's local state only; the server may already have revoked the session.
- Session selection applies authentication only. Page IDs, processor IDs or other session-bound body fields are not updated; see [Session Handler](Session-Handler).

## See also

- [Session Handler](Session-Handler)
- [Authentication](Authentication)
- [Auto Trigger](Auto-Trigger)
- [Manual Testing](Manual-Testing)
- [Project settings and hotkeys](Project-Settings-and-Hotkeys)
- [Troubleshooting](Troubleshooting)
