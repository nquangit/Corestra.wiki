**English** · [Tiếng Việt](VI-GraphQL-and-WebSocket)

# GraphQL and WebSocket

Corestra reads GraphQL requests wherever it decides "which request is this", can turn GraphQL templates into per-operation and alias-variant templates for Access Testing, and can open a captured WebSocket as several actors at once. Nothing here gives an automatic verdict: you read the results.

## Before you start

- For actor work (templates, WebSocket), create one Auth Profile per actor in [Authentication](Authentication).
- GraphQL templates live in Access Testing; see [Access Testing Overview](Access-Testing-Overview).

## How Corestra recognises a GraphQL request

A request is GraphQL when its body is:

- JSON `{"query": "...", "operationName": "...", "variables": {...}}`;
- a JSON array of such objects (a batch);
- a `Content-Type: application/graphql` body (the document only);
- or, for a GET with no body, `?query=...&variables=...` (Auto Trigger, Insights).

A persisted query (`operationName` + `extensions`, no `query`) is recognised by its name. Each operation gets a label:

| Case | Label |
| --- | --- |
| Named | `mutation UpdateUser` |
| Anonymous | `query user,viewer` (its root fields) |
| Persisted query | `operation GetUser` |

The operation name is `operationName` when present, else the first named operation in the document. A broken or non-GraphQL body simply counts as "not GraphQL" (no error). Documents over 1 MiB are not read.

## Select requests by GraphQL operation

| Where | How |
| --- | --- |
| **Session Handler > Scope** | Condition **GraphQL operation**: the regex runs on each operation's label (one match is enough), e.g. `^mutation (UpdateUser\|DeleteUser)$`; blank = any GraphQL request. It parses the body of every live request it is checked against, so put it in a rule together with the GraphQL endpoint's `HOST`/`PATH`. See [Session Handler](Session-Handler#condition-types). |
| **Flowise > Trigger** | Match on **GraphQL operation**, same syntax; a batch matches when one operation matches. See [Auto Trigger](Auto-Trigger#match-rules). |
| **Manual Testing > Compare** | The step column reads `POST /graphql · mutation UpdateUser`; the pair detail says "GraphQL operation identical/differs", so you see whether two actors sent the same operation. See [Manual Testing](Manual-Testing#compare-actors-and-promote-to-access-testing). |
| **Access Testing > Insights** | A mutation makes the template state-changing, queries/subscriptions only read-only (the reason names the operation). Ids in `variables` are found, also when `variables` is a JSON string or in a GET query string. |

## GraphQL templates in Access Testing

Right-click a template in **Access Testing > Templates**.

### Split GraphQL batch into one template per operation

A batch body (two or more operations) becomes one template per operation, added right after it and named `<name> · mutation X`. The batch template is kept. On a template that is not a batch a toast says so and nothing changes.

### GraphQL alias variants…

The classic GraphQL IDOR / rate-limit bypass: ask for the same root field many times in one request, each time under an alias with another value.

1. Pick the **Root field** and **Argument** (for example `user` / `id`).
2. Type the values, one per line, or pick a key under **Values from Data Profiles** to list that key's value from every Data Profile (the other users' ids).
3. **Add template**.

One template is added: the original field stays first (a `$id` variable is still used), followed by `v1: user(id: 7) { name } v2: user(id: 8) { name }`. Whole numbers are written as numbers unless the original argument was a string literal.

Both actions keep `{{placeholders}}` (also unquoted ones such as `{"id": {{data.userId}}}`), the HTTP version and headers, and send nothing. New templates are classified again (Insights) and their placeholders recounted.

## Open this WebSocket as actors

1. Right-click a WebSocket upgrade request (Proxy HTTP history, Repeater…) or a message in **Proxy > WebSockets history** → **Corestra → Open this WebSocket as actors…**.
2. A drawer opens (it stays when you switch tabs). Tick the actors (enabled Auth Profiles; Anonymous profiles start unticked) and press **Connect**.
3. For each actor the upgrade request is prepared like a [Shadow](Shadow-Replay) replay: login if needed, captured identity removed, the actor's auth added, `X-Corestra-User` removed. Burp opens one socket with that whole request, headers and cookies included.
4. Type a message and click **Send to all**: it goes as one text message to every open socket. Placeholders get [each actor's own value](#each-actors-own-values-in-a-message).
5. One column per actor lists what was sent (`→`) and received (`←`) with the time; binary frames show as hex. A socket that did not open shows why (login failed, `Burp could not open the WebSocket: connection failed (server answered 403 Forbidden)`, …); the column title's tooltip shows the request sent.
6. **Reconnect** closes and reopens; the log goes on below a `reconnected` line. A click outside while sockets are open only sets the drawer aside; **Close sockets** or **Close** ends them all.

Example: open a chat socket as Alice and Bob, send `{"type":"whoami"}` and compare the two columns; Logger shows two upgrade requests with different auth.

### Each actor's own values in a message

Many apps log in with the first WebSocket message. If you paste one user's token, every socket becomes that user and the comparison is wrong. Use a placeholder instead:

```json
{"type":"auth","token":"{{auth.token}}"}
```

- **What you can use**: `{{auth.*}}`, `{{credentials.*}}`, `{{totp:credentials.otp}}`, `{{runtime.*}}` and `{{profile.<name>.<key>}}`, with pipe transforms. `{{profile.…}}` reads the named profile, so every actor gets the same value. **Insert variable…** (or Ctrl+Alt+V in the message box) lists the variables of the ticked actors.
- **What was sent**: the box keeps the placeholders, each column shows the text really sent, and the line under the box counts the actors sent and not sent.
- **Not sent**: an actor with a missing or empty value, a failed transform or a malformed placeholder gets no message. Its column says `not sent: …` with the reason; the others still get theirs. Anonymous has no `auth.*` or `credentials.*`.
- **Session**: values are read when you send, so a new login is used at once. Sending never logs in; an expired login is sent with a note in the column.
- **Quotes and line breaks** in a value break a JSON message. It is still sent, with a note. Write `"{{credentials.name | jsonEscape}}"`.
- **TOTP**: a code already used waits for the next one, usually up to 30 seconds. Actors that share a secret wait one after another: 3 actors, up to 3 periods.
- **Keys** with spaces or accents work (`{{credentials.mật khẩu}}`). Keys with `|`, `{` or `}` do not, so they are not listed.
- **Other `{{…}}` text**, such as `{{7*7}}`, goes out as typed. Text that starts with `{{auth.`, `{{credentials.`, `{{runtime.`, `{{profile.`, `{{data.`, `{{session.` or `{{totp:` is always read as a placeholder, so `{{session.clear()}}` cannot be sent from here. `data.*` and `session.*` are only available through `{{profile.<name>.…}}`.
- There is no special support for Socket.IO, SignalR or STOMP: type the whole frame.

## Limits and gotchas

- WebSocket results are memory only: at most 2,000 messages per actor and 64K characters per message. The Log (area WebSocket) gets an INFO line when a socket opens and a WARN when it cannot.
- Burp attaches Corestra's message handler right after the socket opens, so a message the server pushes in that instant can be missed. Only text messages are sent.
- Alias variants need the field written in the operation itself (not in a named fragment) and a body with one operation (split a batch first). The JSON body is rewritten by Jackson: escaping may differ, values do not.
- A GraphQL operation condition in a session scope parses request bodies on the live path; keep it narrow.

## See also

- [Session Handler](Session-Handler)
- [Auto Trigger](Auto-Trigger)
- [Manual Testing](Manual-Testing)
- [Access Testing Overview](Access-Testing-Overview)
- [Shadow Replay](Shadow-Replay)
