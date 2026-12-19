**English** · [Tiếng Việt](VI-Flowise-Target-Rules)

# Target Rules: Where a Step Connects, Host and SNI

Every Flowise step is sent to the origin (`scheme://host:port`) it was captured from. A **target rule** changes where Burp actually connects, the `Host` header and the TLS SNI, without recapturing the request.

Typical uses:

- A flow captured on dev, run against prod (or the other way round).
- A later step must send to a host or URL an earlier step returned (a presigned upload URL, a region node).
- Connect straight to an origin IP behind a CDN while keeping the domain in Host and SNI.
- Test an SNI that differs from the Host header (domain fronting, CDN routing, virtual hosts).

Path and other headers (Origin, Referer…) are still changed with inject rules (`FULL_REGEX_REPLACEMENT`, `HEADER`, see [Extract and Inject](Flowise-Extract-and-Inject)). A target rule only decides **where to connect, which Host, which SNI**.

## Before you start

- Corestra v0.29.0 or later.
- A flow with captured steps (see [Flows and Steps](Flowise-Flows-and-Steps)).
- For a custom SNI: the **Montoya** send mode (Project settings or the step's **Send via**).

## Two layers

| Layer | Where | Applies to |
| --- | --- | --- |
| Flow | **⚙ Flow settings → Target** tab | Every step whose captured host fits the rule's **Match**. The table is ordered: the first enabled rule that matches wins. **Exclude steps…** skips steps. |
| Step | The **Target** view on the icon rail (selected step) | That step only. It **wins** over every flow rule. |

A disabled step rule means the step uses the flow's rules again. **Use flow target** deletes the step's own rule.

Flow page: the rule table on top, the selected rule's form below. Right-click: **Add target rule**, **Edit** (double-click or Enter: jumps to the form), **Exclude steps…** (opens **Steps using '…'** under the table; each tick saves, **Done** closes), **Duplicate**, **Move up** / **Move down** (order = priority), **Remove**, **Clear all**. The **On** checkbox enables a rule.

Step **Target** view: a pill (**Captured**, **Flow rule** or **Own rule**), one line saying where the step goes ("Uses flow rule 'X'.", "Override 'X' (replaces the flow's rules).", "Sends to the captured origin."), and the check box **Override the target for this step**. Ticking it creates the step's own rule (from the matching flow rule, or the captured origin) and shows its form in the view; unticking asks **Use the flow target instead?** and removes the rule. The form's **Enabled** box turns the override off without deleting it.

Both forms save as you go: text fields when you leave the field or press Enter, combos and check boxes at once, and only when the rule is valid (a name is required). The state line shows **Saved · …** or the error; the preview follows.

The step list shows a `→ host` badge on every step a target rule applies to; hover it for the rule and its source.

## Fields

| Field | Meaning |
| --- | --- |
| Match (flow only) | **Any** (`*`); **Host glob**, case-insensitive (`*.dev.example.com`; with a `:` it compares `host:port`, e.g. `api.dev.example.com:8443`); **Regex** (stored as `re:REGEX`, matched on the host or `host:port`; groups `$1`..`$9` can be used in the fields below). |
| Connect to | Blank keeps the captured origin. An origin (`https://api.example.com[:port]`) or a full URL. Without a scheme the step's scheme is used. |
| Take path + query from the URL | Replaces the step's path with the path and query of the URL in **Connect to** (presigned URLs). |
| Host header | **Follow connect host** (default), **Keep original** (the captured Host), **Custom**. |
| SNI | **Burp default** (the connect host), **Same as Host header**, **Custom**. https only. |

Every field is **rendered at send time**: `{{var}}`, pipe transforms (`{{var | urlOrigin}}`), `{{totp:key}}` and `$1` from a Regex match. Values come from the current run, so something step 3 extracted can be used by step 4 straight away. The URL transforms `urlOrigin`, `urlHost`, `urlPort` and `urlPath` help here (see [Values and Transforms](Flowise-Values-and-Transforms)).

The rule editor shows a live **Preview**: one line per step with `captured origin → new origin · Host … · SNI …`, or `skipped`, `not matched`, `own step rule`, `needs {{x}} (filled at run time)`.

## Examples

**Whole flow dev → prod** (Flow settings → Target): Match **Regex** `^(api|auth)\.dev\.example\.com$`, Connect to `https://$1.example.com`, Host **Follow connect host**. Untick **On** to go back to dev.

**Environment from a variable**: Connect to `https://{{prodHost}}`, with `prodHost` in the **Default variables** tab.

**Step 3 returns a URL, step 4 PUTs to it**: step 3 extracts `uploadUrl`; step 4 → **Target** → **Set step rule…** → Connect to `{{uploadUrl}}`, tick **Take path + query from the URL**.

**Origin IP behind a CDN**: Connect to `https://203.0.113.10`, Host **Custom** `shop.example.com`, SNI **Same as Host header**.

**SNI different from Host**: Host **Custom** `api.example.com`, SNI **Custom** `cdn-front.example.net`.

## What happens when it runs

- Target rules are applied **before** inject rules, so a hand-written `HEADER Host` inject rule still wins.
- Session Handler, Global Retry and Watch see the new host, so they pick the target environment's session and cooldown.
- If a field cannot be rendered (missing variable, failed transform, bad URL, port outside 1–65535, control characters such as CR/LF), the step **stops before sending** with an error naming the variable. It never falls back to the captured origin. Error texts never contain the value.
- Missing-variable checks (Run Context, Auto Trigger inputs, Auth Provider) count the variables a target rule uses; a variable an earlier step extracts counts as present.
- Applies on every path that runs a flow through the engine: **Run Flow** / **Run Step**, triggered child flows, Auth Provider login and keep-alive flows, Auto Trigger downstream steps (Burp's live request itself is not changed), Access Flow Targets, scenario setup and teardown.

## Seeing where a step went

- **Flow Log**: the summary line shows `Target Target rule "X": https://host:443 · Host … · SNI …`.
- **[Log](Log)** tab: an INFO line `Step '…' retargeted by …` for each step sent through a target rule.

## Limits and gotchas

- A custom SNI needs the **Montoya** send mode. With **Proxy pipeline** the step is refused with an error: Corestra cannot choose the SNI Burp's proxy uses upstream.
- A Global Retry resend and **Send to Repeater** do not keep a custom SNI.
- A custom SNI over HTTP/2 has not been verified on every Burp version.
- **Manual Testing ignores target rules**; use the request's **Target…** button there. Copying a flow to Manual Testing drops its target rules.
- Rule copy/paste (Ctrl+Alt+C / Ctrl+V) does not carry target rules yet.
- Target rules are saved with the flow (`rules.targetRules`) and the step (`targetRule`); older projects open unchanged. Exports keep them as they are, so do not put secret literals in them.

## See also

- [Flows and Steps](Flowise-Flows-and-Steps#flow-settings-shared-rules-and-default-variables)
- [Extract and Inject](Flowise-Extract-and-Inject)
- [Values and Transforms](Flowise-Values-and-Transforms)
- [Project Settings and Hotkeys](Project-Settings-and-Hotkeys)
- [Log](Log)
