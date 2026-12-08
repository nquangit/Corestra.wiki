**English** · [Tiếng Việt](VI-Parameters-and-Wordlists)

# Parameters and Wordlists

The **Parameters** tab builds target-specific wordlists passively from the traffic you already browse: parameter names, JSON keys, cookie and header names, paths, file names and short enum-like values. Export them as TXT or ZIP and feed them to Intruder, a fuzzer or a content-discovery tool. It never sends a request.

The tab has two sub-tabs: **Wordlists** (categorized, unique words for export) and **Observations** (an inventory of parameter names with location, host, path and count).

## Before you start

- Add the target to Burp's **Target > Scope**. By default only in-scope Proxy traffic is collected.
- Data lives in memory only. Unloading or reloading the extension empties it, and it is not saved in the Burp project. Export what you want to keep.

## Collect words while browsing

1. Open **Parameters > Wordlists**. By default **In-scope only** is ticked and only **Proxy** traffic is collected.
2. Use the application normally through Burp Proxy: log in, open every menu, submit forms, call the API. The table refreshes about twice a second while the tab is visible; collection continues when you switch tabs.
3. Narrow the view with **Category**, **Host** and **Word filter** (substring).
4. Clean noise: select rows, right-click **Remove selected** (or press Delete). Removal only affects the current host filter, and future traffic or a rescan can add the words back; it is not a permanent blacklist. **Clear all…** removes every word currently listed.
5. Right-click **Copy word** (Ctrl+C) to copy a word.

Collection options at the top:

| Option | Default | Effect |
| --- | --- | --- |
| **Pause live collection** | off | Stop taking new traffic. A running rescan is not affected. |
| **In-scope only** | on | Only requests in Burp's target scope. |
| **Include Repeater** | off | Also collect Repeater traffic. Off by default because Repeater often holds edited payloads. |
| **Categorical values** | on | Collect **Value words** (see below). Turning it off also clears the existing Value words. |

Scanner, Intruder and extension traffic is always excluded, even with **Include Repeater** ticked. Changing scope or sources does not remove words already collected: use **Clear runtime data** and then **Rescan Proxy History** to rebuild under the new settings.

## Worked example

Browsing `app.example.com` produces this request:

```http
GET /api/orders/123456/view.php?mode=summary HTTP/1.1
Host: app.example.com
Cookie: sid=fake-session-id
X-Client-Version: 4.2
```

Corestra records:

| Category | Words |
| --- | --- |
| Paths (dynamic IDs normalized) | `/api/orders/{id}/view.php` |
| Path segments | `api`, `orders`, `view.php` |
| File names / File extensions | `view.php` / `php` |
| Query parameters | `mode` |
| Value words | `summary` |
| Cookie names | `sid` (never the value) |
| Request headers | `host`, `cookie`, `x-client-version` |

Then: **Category** = `Query parameters`, **Host** = `app.example.com`, **Export filtered TXT…** gives a file to load into an Intruder payload set for parameter discovery on other endpoints.

## Categories

| Category (UI label) | Content | ZIP file name |
| --- | --- | --- |
| Query parameters | URL parameter names | `query-parameters.txt` |
| Form parameters | urlencoded body field names | `form-parameters.txt` |
| Request JSON keys | keys in request JSON bodies | `json-keys.txt` |
| XML names | element/attribute names in XML bodies | `xml-names.txt` |
| Multipart names | multipart field names | `multipart-names.txt` |
| Cookie names | names from `Cookie` and `Set-Cookie` (no values, no attributes like `Path`/`HttpOnly`) | `cookie-names.txt` |
| Request headers / Response headers | header names, lower-cased | `request-headers.txt`, `response-headers.txt` |
| Response JSON keys | keys in response JSON, nested objects and arrays included | `response-json-keys.txt` |
| HTML form names | `name` of input/select/textarea/button (quoted attribute) | `html-form-names.txt` |
| Paths (dynamic IDs normalized) | paths without query; ID/hash/UUID-like segments become `{id}` | `url-paths.txt` |
| Path segments | word-like segments; ID/hash/token-like segments dropped | `path-segments.txt` |
| File names / File extensions | `login.php` / `php` (no dot) | `file-names.txt`, `file-extensions.txt` |
| Value words | short categorical values (see below) | `value-words.txt` |

Rules:

- A word appears once per category even if seen on many hosts; the **Host** filter still works because the source host is kept internally. Export removes duplicates across hosts.
- Parameter names keep their case (`userId` and `UserId` are different); header names are lower-cased.
- Paths containing `{id}` are endpoint templates: replace the placeholder before using them as real URLs.
- No raw HTTP and no values (other than Value words) are stored with the wordlists.

## Value words

With **Categorical values** ticked, Corestra keeps short values of these keys only: `action`, `mode`, `type`, `role`, `format`, `status`, `state`, `operation`, `op`, `method`, `sort`, `order`, `direction`, `view`, `category`, `scope`, `response_type`, `grant_type`.

A value is kept only if it is one short word that starts with a letter, followed by letters, digits, `_` or `-` (for example `export`, `admin`, `active`, `json`, `authorization_code`). Token/hash/ID-like values, payload characters, sensitive keys, long values and values with spaces are dropped. Cookie and header values are never collected.

## Export

1. Set **Category**, **Host** and **Word filter**. They all apply to the export. To export everything, choose **All categories** / **All hosts** and clear the filter.
2. Click one of:
   - **Export filtered TXT…**: needs one Category selected. UTF-8, one word per line, sorted and unique.
   - **Export filtered ZIP…**: one TXT file per category that has words (file names in the table above).
3. Pick a file. If it exists, Corestra asks before replacing it, and the file is only replaced when writing succeeds.

The table shows at most 5,000 rows to keep the UI fast; the line under the table says "showing first 5,000; export includes all matches" when that happens. Export always contains every matching word at the moment you click.

## Rebuild from Proxy history (Rescan)

Use this after reopening a Burp project that has saved Proxy history, or after changing scope.

1. Set scope and **Categorical values** as you want them.
2. Click **Rescan Proxy History**. It reads saved request/response pairs only: it does **not** resend requests, run flows, log in, scan, or read the Site map. The status line says "Reading saved Proxy History… no request will be sent."
3. Watch the progress, then the summary: records examined, collected, skipped. Results are merged without duplicates. Observation counts can go up because the history is read again.
4. **Cancel job** stops at the next record; words already collected are kept. Clear, export and the option checkboxes are disabled while the job runs.

If the history is gone, the lost traffic cannot be rebuilt; use your exported files.

## Observations

**Parameters > Observations** lists each parameter name with **Name**, **Location**, **Host**, **Path**, **Count**, **Example** and **Last seen**. Use **Filter:** to search name, location, host and path. **Store redacted examples (observations only)** (off by default) keeps a redacted example value; examples are never exported with wordlists and never become Value words.

## Limits and gotchas

- **Runtime only.** Unload/reload clears everything. **Clear runtime data** empties both Wordlists and Observations; it does not touch Proxy history or exported files.
- **Capacity:** 20,000 wordlist entries (per category/host pair), oldest evicted first; Observations keep 5,000 entries. The counter line under the table shows unique words, scoped entries, evictions, queue/processing drops and skipped messages.
- **Live analysis is bounded:** one worker with a queue of 32 messages. Messages with a body over about 1 MB, or arriving when the queue is full, are skipped rather than slowing your traffic. JSON/HTML size, field count and depth are limited; binary bodies are not parsed. Rescan can still take header names from large responses.
- **Noise filtering:** requests carrying Corestra's proxy-pipeline marker are ignored. Exchanges that look like attack payloads (SQLi, XSS, traversal, template injection, OAST callbacks, common scanner markers, including usual percent-encoded forms) are skipped entirely, response included. Field names must look like real names.
- **Rescan** skips records edited in Proxy and records with Corestra's marker on the original or final request. The Proxy history API does not give the original tool for every record, so traffic from an external scanner chained through Burp Proxy can look like normal browsing. Filters reduce noise but cannot catch every payload, and legitimate names containing suspicious words may be dropped: review the list before using it.

## See also

- [Getting Started](Getting-Started): tour of every tab.
- [Project Settings and Hotkeys](Project-Settings-and-Hotkeys): project data that is saved (wordlists are not).
- [Troubleshooting](Troubleshooting)
