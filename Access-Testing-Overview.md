**English** · [Tiếng Việt](VI-Access-Testing-Overview)

# Access Testing Overview

Access Testing checks authorization the way a tester does by hand: send the same request as different users against objects they do or do not own, and compare what the server returns with what the policy says should happen. Use it for BOLA/IDOR, role escalation, cross-tenant and maker-checker tests once you can log in as each user.

## Before you start

- Every user you want to test as needs an **Auth Profile** (and usually an Auth Provider that logs it in). That setup lives in the root **Authentication** tab: see [Authentication](Authentication) and [Auth Recipes](Auth-Recipes).
- Know the request you want to test. Capture it into Burp, or into a Flowise flow if it needs earlier requests (see [Flowise Flows and Steps](Flowise-Flows-and-Steps)).
- Use test accounts and non-production data. Access Testing sends real requests and can change server-side state.

## Concepts

| Term | Meaning |
| --- | --- |
| Actor | The user the request is sent as. In a Matrix row this is the **Target auth** (an Auth Profile). |
| Data Profile | A named set of object values (`accountId`, `tenantId`, ...) plus the actor who owns them. Rendered as `{{data.<key>}}`. |
| Template | One stand-alone request with placeholders. Sent on its own after the actor's auth is applied. |
| Flow Target | A saved snapshot of a Flowise flow plus the step whose response is evaluated. Earlier steps run first. See [Access Testing Flow Targets](Access-Testing-Flow-Targets). |
| Evaluation Profile | Rules that say what "allowed", "denied" and "masked" look like in this application's responses. |
| Matrix row | One test: target + actor + data + **Expected** result (+ optional setup, post-checks, teardown). |
| Expected | What the policy says should happen: `ALLOW`, `DENY`, `MASKED`, `READ_ONLY`, `REVIEW`, `CUSTOM`. |
| Verdict | How the real response compares with Expected: `OK`, `SUSPICIOUS`, `REVIEW`, `ERROR`, `NOT_RUN`. |

The key idea: the **actor** decides whose credentials go on the request, the **Data Profile** decides whose object ID goes in it. A BOLA test is "actor Bob, data owned by Alice, Expected DENY".

## Tabs and the order to fill them

Open **Access Testing**. The toolbar has **Validate Project** (checks references, placeholders, setup, post-checks and teardown; never sends HTTP) and **Authentication…** (jumps to the root Authentication tab). The sub-tabs are:

| Tab | What you do there |
| --- | --- |
| **Data Profiles** | Store object values and their owner. |
| **Templates** | Store stand-alone target requests, preview rendering, run **Insights…**, **Import…** OpenAPI/Postman. |
| **Flow Targets** | Snapshot a Flowise flow and pick the step to evaluate. |
| **Evaluation Profiles** | Define allow/deny indicators, sensitive fields and masking rules. |
| **Matrix** | Create rows, dry-run, run one row or a whole plan, race runs. |
| **Results** | Read verdicts, redacted evidence, post-check/teardown output, finding drafts. |
| **Guide** | A short built-in checklist. |

Recommended order:

```text
Authentication > Data Profiles > Templates or Flow Targets
> Evaluation Profiles (if status codes are not enough) > Matrix
> Validate Project > Dry run > live run > Results
```

A simple GET endpoint needs only 2 Auth Profiles, 1 Data Profile, 1 Template and 2 Matrix rows. Leave setup, post-checks and teardown empty unless you need them.

All tables use right-click menus: right-click for **Add…**, double-click or Enter to edit, Delete key to remove, **Duplicate** to copy a record.

## Test this request as other actors

The quickest way to ask "can Bob do what Alice just did?" without building anything by hand:

1. Right-click one or more requests anywhere in Burp (Proxy history, Repeater, Logger…) > **Corestra** > **Test this request as other actors…**. For a template that already exists, use the command palette (Ctrl+Alt+K) > **Test a template as other actors…**.
2. Pick the **Owner**: preselected when the request carries an `X-Corestra-User` header naming an Auth Profile, otherwise you must choose.
3. Tick the actors to test as (every enabled Auth Profile, Anonymous included, ticked by default) and click **OK**.

Corestra then:

- reuses the template captured from the very same request (same source hash) or creates one (without `X-Corestra-User`, enabled);
- replaces literal object ids with `{{data.*}}` values in a Data Profile owned by the owner (an empty one when the request has no ids);
- generates owner-vs-others rows: owner `ALLOW` as the baseline; same-role peers and Anonymous `DENY`; admins and other roles `REVIEW`;
- runs them one by one exactly like **Run Selected** (the request throttle applies) and opens a drawer in Access Testing with one line per actor: HTTP status, body length, verdict and reason. Double-click a line to open that result in **Results**.

The template, Data Profile and rows stay, so you can rerun them in a plan later.

**CSRF.** The request keeps the CSRF token of the user it was captured from: [Keep CSRF tokens fresh](Session-Handler#limits-of-csrf-tokens) does not apply to Access Testing. A `403` or `419` may then come from the CSRF check and not from access control. For such a request, use a [flow target](Access-Testing-Flow-Targets) that opens the page and extracts the token first.

## Worked example: does Bob read Alice's account?

Alice and Bob are both `CUSTOMER` users of `app.example.com`. Alice owns account `acct-alice-001`. The endpoint is `GET /api/accounts/{accountId}`.

### 1. Prepare the actors

In **Authentication > Auth Profiles** create `Alice` and `Bob`, each with their own credentials and the same Auth Provider (see [Authentication](Authentication)). The **Role** field is only a label used by the matrix generators; it does not change what the server allows.

For a quick start without a login flow, use a Manual profile with a fixed `Authorization` header or session cookie per user. A Manual profile never logs in or refreshes by itself.

### 2. Create Data Profiles

1. Open **Access Testing > Data Profiles**, right-click > **Add data profile**.
2. **Name**: `Alice account`. **Owner auth profile**: `Alice`. Keep **Enabled** ticked.
3. In **Values**, right-click > **Add row** and enter:

   | Key | Value |
   | --- | --- |
   | `accountId` | `acct-alice-001` |
   | `tenantId` | `tenant-a` |

4. Press Enter to finish the cell, then **OK**.
5. Repeat for `Bob account` (owner `Bob`, `accountId = acct-bob-002`, `tenantId = tenant-a`).

Type the key as `accountId`, not `data.accountId`; the `data.` prefix is added when rendering. Right-click a value row > **Copy placeholder** (Ctrl+C) copies `{{data.accountId}}` for use in a request.

Use the same keys in every profile so one template works with any of them. Leave **Owner auth profile** as `None` for shared data that belongs to nobody, but note that the owner-based generators and the `DATA_OWNER` setup/post-check/teardown binding need an owner.

Right-click > **Duplicate as blank template** copies the keys with empty values and saves the copy disabled, a fast way to add another user's object.

### 3. Create the target Template

1. Open **Templates**, right-click > **Add manual template…**.
2. Fill in:

   | Field | Value |
   | --- | --- |
   | Name | `Read account` |
   | Method | `GET` |
   | Scheme / Host / Port | `https` / `app.example.com` / `443` (host name only, no `https://`) |
   | Path / Query | `/api/accounts/{{data.accountId}}` |
   | Operation | `READ_ONLY` |
   | Headers, one per line | `Host: app.example.com` and `Accept: application/json` |

3. Leave **Body** empty, **OK**.

Do not paste Alice's token into the template. At run time Corestra strips captured identity (Authorization, X-Api-Key and similar headers, session-like and [platform login cookies](Session-Handler#strip-captured-identity), token query parameters, and anything the actor's auth will set) before applying the actor's own auth. Values that contain a `{{...}}` placeholder are kept.

Other ways to get a Template:

| Start from | Action | Result |
| --- | --- | --- |
| Burp Proxy/Repeater/etc. | Right-click > **Corestra** > **Add to Access Templates** | One disabled template per selected request |
| Flowise step | Right-click step > **Convert Step to Access Template** | Disabled template copied from the step's stored request |
| Flowise step | Right-click step > **Add Step as Matrix Target** | Template (created or reused) plus a disabled Matrix row |
| Flowise flow tab | Right-click tab > **Create Templates from Flow Steps** | One disabled template per enabled step |
| API description | **Templates > Import…** | See [Access Testing Advanced](Access-Testing-Advanced) |

Converting a step copies the raw request only. It does not turn the step's inject rules into placeholders, so a literal `acct-alice-001` stays literal. Use **Insights…** (below) or **Edit…** the template to parameterize it.

Captured and imported templates are saved **disabled**. Right-click > **Enable** before using them with **Generate Matrix…**, which skips disabled templates.

### 4. Preview the template

1. Select `Read account` in **Templates**.
2. In the toolbar, **Preview as** = `Bob`, **Data** = `Alice account`.
3. Click **Preview**.
4. **Rendered Preview** must show `/api/accounts/acct-alice-001`. **Unresolved Variables** must be empty.

Preview only renders placeholders. It does not log in, does not strip captured identity and does not apply the Auth Provider's injection or a Manual profile's Headers/Cookies, so the `Authorization` header appears only in a Matrix dry run or live run. The **Env**, **Scenario** and **Legacy** tabs beside the preview supply sample values for this preview only; they are never passed to Matrix runs. **Compatibility** renders unresolved variables leniently instead of failing.

### 5. Create the two Matrix rows

Control row (Alice reads her own account):

1. Open **Matrix**, right-click > **Add row…**.
2. **Name** `Alice reads Alice account`, **Target type** `REQUEST_TEMPLATE`.
3. Tab **Target**: **Template** `Read account`, **Target auth** `Alice`, **Data profile** `Alice account`, **Expected** `ALLOW`, **Evaluation** empty, **Environment** empty.
4. Leave **Setup** mode `NONE`, **Post-checks** empty, **Teardown** mode `NONE`. **OK**.

BOLA row (Bob reads Alice's account):

1. Right-click the control row > **Duplicate**, then double-click the copy.
2. **Name** `Bob reads Alice account`, **Target auth** `Bob`. Keep **Data profile** = `Alice account`.
3. **Expected** `DENY`. **OK**.

If you change both the actor and the Data Profile to Bob, you are testing Bob reading his own account, not a cross-user access.

### 6. Validate, dry run, run

1. Click **Validate Project** and fix every error in the **Access Project Validation** dialog (columns Severity, Category, Title, Object, Message, Suggested Fix).
2. In **Matrix** tick **Dry run**, select the control row and click **Run Selected**. Repeat for the Bob row.
3. In **Results** check the **Redacted Request** of each: right object ID, auth header present.
4. Untick **Dry run**. Run the Alice row first, then the Bob row.

**Run Selected** runs the selected row even if it is disabled. **Enabled** only decides which rows **Start Plan** includes. Running and planning are covered in [Access Testing Matrix and Results](Access-Testing-Matrix-and-Results).

### 7. Read the result

Open **Results** and select the row. The table shows **Test Case**, **Status**, **Verdict**, **Reason**, **Finished**.

- **Status** says whether the run itself worked (`COMPLETED`, `FAILED`, `INVALID`, `SKIPPED`).
- **Verdict** compares the response with Expected. For the Bob row, `OK` means Bob was denied as expected. `SUSPICIOUS` means Bob got a success status (200/201/204): a likely finding.

With no Evaluation Profile the verdict uses status codes only:

| Expected | Response | Verdict |
| --- | --- | --- |
| ALLOW | 200, 201, 204 | OK |
| ALLOW | 401, 403, 404 | SUSPICIOUS |
| DENY | 401, 403, 404 | OK |
| DENY | 200, 201, 204 | SUSPICIOUS |
| any | 3xx | REVIEW |
| any | 5xx | ERROR |
| ALLOW/DENY | any other status | REVIEW |
| MASKED, READ_ONLY, REVIEW, CUSTOM | any | REVIEW |

If the application returns 200 with an error body for a denial, add an Evaluation Profile ([Access Testing Matrix and Results](Access-Testing-Matrix-and-Results)).

## Template Insights

**Templates > Insights…** opens **Template Insights**, a deterministic, explainable ranking of your templates. Nothing is sent.

| Column | Meaning |
| --- | --- |
| Risk / Level | Score from the request, its captured response and the workspace |
| Operation (inferred) | `READ_ONLY`, `STATE_CHANGING`, `CONSUMABLE`... guessed from method/path/body; for GraphQL, a mutation is state-changing and a query read-only; `*` means it differs from the template |
| Identifiers | Object IDs found (also in GraphQL `variables`); "(n literal)" means hard-coded values not yet parameterized |
| Recommended strategies / Ready | Matrix generators that fit this template, and how many have all prerequisites |

The details pane explains each score, lists what is missing before generating a matrix, and lists sensitive fields seen in the captured response (candidates for an Evaluation Profile).

Buttons:

- **Apply Inferred Operation** stores the inferred operation type on the template.
- **Parameterize Identifiers…** replaces literal IDs with `{{data.<name>}}` placeholders and stores the original values in a Data Profile. Choose **Owner** (the actor who captured the request) and **Store in** (an existing Data Profile or `<New Data Profile>`). A key already used for another value gets a numeric suffix.

GraphQL templates also offer **Split GraphQL batch into one template per operation** and **GraphQL alias variants…** in their right-click menu; see [GraphQL and WebSocket](GraphQL-and-WebSocket).

## Limits and gotchas

- Role, tenant and branch labels only drive the generators. They never change server-side permissions.
- A Data Profile key must not start with `data.`; otherwise the template must use `{{data.data.accountId}}`.
- Editing a Data Profile or Template changes the next run of every row that uses it (rows store IDs, not copies). Deleting one leaves rows pointing at a missing object; **Validate Project** reports it.
- Templates do not carry Flowise inject/extract rules. If the request needs values from earlier requests, use a Flow Target or a setup flow.
- Results redact tokens, passwords and cookies. Two `<redacted>` values looking alike does not mean two actors share a token.
- While a plan runs, the Data Profiles, Templates, Flow Targets and Evaluation Profiles tabs are locked.
- A 401 on a DENY row may just mean the actor's session expired. Corestra marks a response that still matches the provider's failure rules `REVIEW` ("Actor session invalid") and checks every actor before a live plan, but still confirm the actor's ALLOW baseline works before trusting a denial.

## See also

- [Access Testing Flow Targets](Access-Testing-Flow-Targets)
- [Access Testing Matrix and Results](Access-Testing-Matrix-and-Results)
- [Access Testing Advanced](Access-Testing-Advanced)
- [Authentication](Authentication)
- [Auth Recipes](Auth-Recipes)
- [Flowise Extract and Inject](Flowise-Extract-and-Inject)
