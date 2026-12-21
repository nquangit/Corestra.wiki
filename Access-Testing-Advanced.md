**English** · [Tiếng Việt](VI-Access-Testing-Advanced)

# Access Testing Advanced

This page covers the parts of a Matrix row beyond target, actor and data: setup flows and scenario variables, post-checks that prove whether a side effect happened, teardown, masking checks, and importing templates from OpenAPI or Postman. Use them when a simple status-code comparison cannot answer the question.

## Before you start

- Read [Access Testing Overview](Access-Testing-Overview) and [Access Testing Matrix and Results](Access-Testing-Matrix-and-Results). You should already have an Alice/ALLOW and a Bob/DENY row that work.
- Setup and teardown run Flowise flows. Build them with [Flowise Flows and Steps](Flowise-Flows-and-Steps) and [Flowise Extract and Inject](Flowise-Extract-and-Inject).

Running example: on `app.example.com`, Alice creates a transaction in state `DRAFT`. Bob tries to confirm Alice's transaction. We want to know that Bob is refused **and** that the transaction really stays `DRAFT`.

## Setup: create context before the target

### Fields

Open a Matrix row (double-click) > tab **Setup**:

| Field | Meaning |
| --- | --- |
| Mode | `NONE`, `RUN_PREFIX`, `RUN_SETUP_FLOW`, `REUSE_SCENARIO` |
| Scenario policy | `REUSE_EXISTING`, `FRESH_PER_TEST`, `FRESH_PER_ACTOR`, `FRESH_PER_BATCH` |
| Setup flow | Flowise flow to run (dropdown of flow names) |
| Until before step | For `RUN_PREFIX`: the setup flow runs up to, not including, this step |
| Auth binding | Who runs the setup: `DATA_OWNER`, `TARGET_ACTOR`, `FIXED_PROFILE` |
| Auth profile | The actor for `FIXED_PROFILE` |
| Scenario | A scenario instance created earlier in this session, for `REUSE_SCENARIO` / `REUSE_EXISTING` |

| Mode | What runs before the target |
| --- | --- |
| `NONE` | Nothing extra. A Flow Target still runs its own prefix steps. |
| `RUN_PREFIX` | Steps of **Setup flow** before **Until before step** |
| `RUN_SETUP_FLOW` | The whole **Setup flow** |
| `REUSE_SCENARIO` | Nothing; take the variables of the scenario chosen in **Scenario** (fails if none chosen or not found) |

| Auth binding | Setup actor |
| --- | --- |
| `DATA_OWNER` | The **Owner auth profile** of the row's Data Profile (must be set) |
| `TARGET_ACTOR` | The row's **Target auth** |
| `FIXED_PROFILE` | The profile in **Auth profile** |

Scenario policy: every `FRESH_*` policy runs the setup again for each row run; there is no per-actor or per-batch cache yet. `REUSE_EXISTING` reuses the scenario chosen in **Scenario** only if it is not consumed and not expired, otherwise it runs a fresh setup. Use `FRESH_PER_TEST` for predictable behaviour.

### Scenario variables

Setup produces values with Flowise extract rules whose variable name starts with `scenario.`, for example `scenario.transactionId`. The target, post-checks and teardown read it as `{{scenario.transactionId}}`.

- A plain name such as `transactionId` is accepted as `scenario.transactionId` with a warning.
- Other scopes (`auth.*`, `data.*`) extracted in a setup are skipped with a warning.
- Scenario instances live only for the session. They are not saved in the project or exported.

### Worked example: Alice creates, Bob confirms

**1. Setup flow in Flowise** (`Prepare draft`):

1. Step `POST /api/transactions` with body `{"accountId":"replace-me","amount":100}`.
2. Inject rule `REQUEST_JSON_PATH`, selector `accountId`, value source VARIABLE, variable `data.accountId`.
3. Auth inject rule, for example `REQUEST_HEADER` `Authorization`, value source TEMPLATE `Bearer {{auth.accessToken}}` (or `REQUEST_COOKIE` with the real cookie name).
4. Extract rule on the response `{"transactionId":"tx-new-001","status":"DRAFT"}`: JSON selector `transactionId`, variable `scenario.transactionId`.
5. Run it once in Flowise with **Run Context…** set to Alice and `Alice account`; confirm the object is created and the value is extracted.

The setup flow runs through the Flowise engine with the setup actor's `credentials.*`, `auth.*`, `auth.header.<Name>`, `auth.cookie.<Name>` and the row's `data.*` values available as variables (a Manual profile's fixed header is `{{auth.header.Authorization}}`). Give it explicit inject rules for auth and data: the target's provider injection is not added for you, and placeholders in the raw request are not rendered like an Access Template.

**2. Target Template** (`Confirm transaction`):

| Field | Value |
| --- | --- |
| Method | `POST` |
| Scheme / Host / Port | `https` / `app.example.com` / `443` |
| Path / Query | `/api/transactions/{{scenario.transactionId}}/confirm` |
| Operation | `STATE_CHANGING`, **State changing** ticked |

**3. Matrix row** `Bob confirms Alice draft`:

| Tab | Field | Value |
| --- | --- | --- |
| Target | Template | `Confirm transaction` |
| Target | Target auth | `Bob` |
| Target | Data profile | `Alice account` (owner Alice) |
| Target | Expected | `DENY` |
| Setup | Mode | `RUN_SETUP_FLOW` |
| Setup | Setup flow | `Prepare draft` |
| Setup | Auth binding | `DATA_OWNER` |
| Setup | Scenario policy | `FRESH_PER_TEST` |

Live run:

```text
Alice's auth > Alice creates a DRAFT > extract scenario.transactionId
> Bob's auth > Bob confirms that ID > evaluate the target response
> post-checks > teardown
```

Add a control row `Alice confirms Alice draft` (Target auth Alice, Expected `ALLOW`, same setup). With `FRESH_PER_TEST` each row gets its own transaction, so the baseline does not consume the object Bob's row needs.

### Session-bound values

An object ID can belong to Alice and still be used in Bob's request. A processor ID or CSRF token usually only works inside the session that fetched it. Do not fetch it in Alice's setup and send it with Bob's cookie:

- If Bob only needs his own form token: **Auth binding** `TARGET_ACTOR`, or let a Flow Target prefix fetch it as Bob.
- If you need Alice's object and Bob's context: setup with `DATA_OWNER` creates the object; a Bob Flow Target opens the form as Bob and acts on `{{scenario.transactionId}}`, without preparing the object again.

### Suggest setup from a flow

Right-click a Matrix row > **Suggest setup from flow…**, pick **Flow** and **Target step**. Corestra lists the `scenario.*` variables the target needs (**Required Scenario Variables**), the steps that produce them (**Producer Steps**) and a proposed setup (mode, flow, until-before step, policy). If it says `Ready`, **OK** in **Apply Setup Suggestion** writes it into the row. `Manual setup required` explains what is missing.

The same analysis is available in Flowise: right-click a step > **Suggest Setup from This Step**. A suggestion is a starting point; check the flow, cut point and **Auth binding** (the suggested `DATA_OWNER` is wrong if the value belongs to the target actor's session).

## Post-checks: prove the state after the target

A 403 on the target does not prove nothing changed. A post-check sends another request after the target (only when the target was actually sent) and checks assertions on its response.

1. Create a Template `Read transaction`: `GET /api/transactions/{{scenario.transactionId}}`, Operation `READ_ONLY`.
2. Edit the Bob row > tab **Post-checks** > right-click > **Add post-check**.
3. Fill the row:

   | Column | Value |
   | --- | --- |
   | Name | `Draft unchanged` |
   | Enabled | ticked |
   | Template | `Read transaction` |
   | Auth Binding | `DATA_OWNER` |
   | Auth Profile | empty (used only with `FIXED_PROFILE`) |
   | Data Profile | empty = the row's Data Profile |
   | Scenario | empty = the current run's scenario |
   | Assertions | `STATUS_CODE\|\|200\|false; JSON_PATH_EQUALS\|status\|DRAFT\|false` |

Assertion syntax: `TYPE|expression|expected|negate`, separated by `;`. All assertions of a post-check must pass.

| Type | Expression | Expected |
| --- | --- | --- |
| `STATUS_CODE` | empty | `200`, a list `200,204` or a range `200-299` |
| `BODY_CONTAINS` / `BODY_NOT_CONTAINS` | empty | Text |
| `HEADER_EXISTS` | Header name | empty |
| `HEADER_VALUE_CONTAINS` | Header name | Text inside the value |
| `JSON_PATH_EXISTS` | JSON path, e.g. `transaction.status` | empty |
| `JSON_PATH_EQUALS` / `JSON_PATH_NOT_EQUALS` | JSON path | Literal value |
| `BODY_MATCHES_REGEX` | empty | Regex, searched in the body (not anchored) |
| `HEADER_VALUE_MATCHES_REGEX` | Header name | Regex |
| `JSON_PATH_MATCHES_REGEX` | JSON path | Regex; any match of the path counts |

JSON assertions look at every match: `JSON_PATH_EQUALS` passes when any match equals the expected value, `JSON_PATH_NOT_EQUALS` when none does; a missing path fails both. A gzip body or JSON behind an XSSI prefix (`)]}'`, `while(1);`) is still read; a body that is not JSON fails a JSON assertion with the reason "not JSON".

`negate` = `true` inverts the check; normally `false`. JSON paths use the same syntax as Evaluation Profiles (`a.b`, `$.a.b`, `items[0].id`). Expected values are literal: `{{scenario.*}}` is not rendered there. There is no escaping for `|` and `;`.

Effect on the verdict:

| Situation | Final verdict |
| --- | --- |
| An assertion fails, Expected `DENY`, `READ_ONLY` or `MASKED` | `SUSPICIOUS` (unless the target already gave `ERROR`) |
| An assertion fails, other Expected | `REVIEW` (or stays `SUSPICIOUS`) |
| Post-check has no assertions, or errored, and target was `OK` | `REVIEW` |

So if Bob's confirm returns 403 but the transaction becomes `CONFIRMED`, the row becomes `SUSPICIOUS`. Use different assertions on Alice's control row (expect `CONFIRMED`) instead of copying the `DRAFT` check.

Post-check requests are rendered like a Template target: placeholders, captured-identity stripping and the actor's auth all apply. Read them under **Results > Post-checks**.

## Teardown: clean up

1. Build a linear flow `Delete draft` in Flowise, for example `POST /api/transactions/delete` with `{"transactionId":"replace-me"}` and inject rule `REQUEST_JSON_PATH` `transactionId` from `scenario.transactionId`. Use only endpoints the application really has.
2. Teardown requests are sent with the same identity as the target request: captured identity stripped, the Auth Provider's injection rules, the profile's Headers/Cookies, then AWS SigV4 signing when the provider has it. A `DATA_OWNER` or `FIXED_PROFILE` actor is read again and logged in if needed before sending (post-check actors other than the target actor too). No extra auth inject rules are needed in the flow.
3. Edit the row > tab **Teardown**:

   | Field | Value |
   | --- | --- |
   | Mode | `RUN_FLOW` |
   | Teardown flow | `Delete draft` |
   | Auth binding | `DATA_OWNER` |
   | Auth profile | empty, or the actor for `FIXED_PROFILE` |
   | Run on success / Run on failure / Run on skipped | as needed |

When teardown runs depends on the run outcome, not on Expected:

| Run outcome | Checkbox used |
| --- | --- |
| Status `COMPLETED` with verdict `OK` or `REVIEW` | **Run on success** |
| Status `SKIPPED` or verdict `NOT_RUN` | **Run on skipped** |
| Anything else (`SUSPICIOUS`, `ERROR`, failed run) | **Run on failure** |

A Bob/DENY row with verdict `OK` counts as success.

Teardown is considered once setup has run: when the target was attempted (sent, failed while sending, or a Flow Target step failed), and also, as a failure, when the row stops before or after its target request (auth failure, unresolved variables, an unexpected error). If setup itself fails, any object it already created must be cleaned up by hand.

To put a scenario value in the path, inject with `REQUEST_FULL_REGEX_REPLACEMENT` (regex over request line, headers and body; `REQUEST_REGEX_REPLACEMENT` only touches the body). For `DELETE /transactions/{id}`: store `DELETE /transactions/0 HTTP/1.1`, selector `^(DELETE /transactions/)[^ ?]+`, value source TEMPLATE `$1{{scenario.transactionId}}`.

Teardown never sends a half-rendered step: if a rule's variable is missing or empty, the regex does not match or injection fails, the step is recorded as `Not sent: …` instead of sending `/transactions/0`. Teardown results appear under the **Teardown** heading in **Results > Post-checks**; they do not hide the target verdict. Dry runs render teardown without sending it.

## Masking checks

Use Expected `MASKED` when the actor may see the record but sensitive fields must be hidden.

1. **Evaluation Profiles** > right-click > **Add evaluation profile**, Name `Masked customer`.
2. Allow/deny indicators as usual.
3. **Sensitive Fields**, one per line `path|name`:

   ```text
   customer.idNumber|Identity number
   customer.phone|Phone number
   ```

4. **Masking Rules**, one per line `path|regex|name`:

   ```text
   customer.idNumber|\*{4}\d{4}|Stars and last four digits
   customer.phone|\*+|All stars
   ```

5. Matrix row: Expected `MASKED`, Evaluation `Masked customer`.

Rules:

- The masking rule path must be written exactly like the sensitive field path (string match).
- The regex is Java and must match the **whole** value: `****1234` passes, `12345678` leaks. An empty regex means `\*+`.
- A missing or `null` field counts as not leaked. Every array element a path selects must be masked.
- Verdict for `MASKED`: deny indicator matched = `SUSPICIOUS`; a leaked field = `SUSPICIOUS` (reason `Sensitive field leaked: <path>`); otherwise `OK` if an allow indicator matched or the status is 200/201/204, else `REVIEW`.
- `|` separates columns, so a regex cannot contain alternation with `|`.

**Templates > Insights…** lists sensitive-looking fields from captured responses that you can copy here.

## Import templates from OpenAPI or Postman

1. **Templates > Import…**.
2. **Format**: `AUTO_DETECT`, `OPENAPI_JSON`, `OPENAPI_YAML`, `SWAGGER_JSON` (Swagger/OpenAPI 2.0), `POSTMAN_COLLECTION_JSON`. OpenAPI 3.x and Swagger 2.0 are read as JSON or YAML; auto-detect recognises all of them.
3. Choose the file (**Choose…**).
4. Set **Scheme**, **Host**, **Port** and optional **Base path** used when the spec does not give them.
5. Options: **Disabled by default** (on), **Path param placeholders** (on), **Query param placeholders**, **Body example placeholders** (on), **Include deprecated operations**.
6. **OK** opens **Preview Imported Templates** (Add, Name, Method, Host, Path, Operation, Placeholders, Diagnostics, Enabled) with warnings and errors below. Untick what you do not want.
7. **OK** saves. Nothing is sent.

What the importers read:

- **OpenAPI**: local `$ref`s (`#/components/...`, `#/definitions/...`) are followed; external ones (`other.yaml#/...`) are listed as warnings and left out. Header parameters become headers and cookie parameters one `Cookie` header, all as placeholders (`Accept`, `Content-Type` and `Authorization` parameters are ignored: the Auth Provider sets auth). The body uses JSON when the operation offers it, else a urlencoded form, else the first content type; with no example it is built from the schema (recursive schemas stop at the repeated `$ref`). JSON number and boolean fields get typed placeholders such as `"{{legacy.amount|number}}"`, which render without quotes (`100`, not `"100"`).
- **Path and operation servers**: a `servers` entry on a path item applies to its operations, and one on an operation wins over it. A relative URL (`/v2`) keeps the API host. A `servers` entry on the same origin as the API only changes the base path (**Base path** still wins). One on **another host** is ignored with a warning naming the operation and the host, so a spec file can never point actor credentials at a host you did not choose.
- **Postman**: a `{{baseUrl}}` (or any variable) in the URL host is resolved from the collection's own `variable` array; a base URL value brings its scheme, port and base path. With no value the import defaults are used and a warning names the host. `url.port` is kept; path variables (`/accounts/:accountId`) become placeholders (`{{data.accountId}}`).

Variable mapping (path, query and body placeholders, Postman variables):

| Source name | Becomes |
| --- | --- |
| `accountId`, `customerId`, `userId`, `orderId`, `transactionId`, `cardId`, `walletId`, `merchantId` | `{{data.<name>}}` |
| `token`, `accessToken`, `bearerToken`, `jwt` | `{{auth.accessToken}}` |
| `refreshToken` | `{{auth.refreshToken}}` |
| `csrf`, `csrfToken`, `xsrfToken` | `{{auth.csrfToken}}` |
| `requestId`, `correlationId` | `{{runtime.uuid}}` |
| `nonce` | `{{runtime.nonce}}` |
| `baseUrl`, `host`, `tenant`, `appVersion` | `{{env.<name>}}` |
| anything else | `{{legacy.<name>}}` plus a warning |

Matrix runs supply no `env.*` or `legacy.*` values, so a template that still contains them fails to render. After import, **Edit…** each template you keep: replace `env.*` with the real host and `legacy.documentId` with `{{data.documentId}}` (and add that key to your Data Profiles). Postman pre-request scripts, tests and auth helpers are not executed; they become warnings. Import does not create actors or Data Profiles.

Then right-click > **Enable**, **Preview** with a real actor and data, and dry-run before a live baseline.

## Checklist before an advanced plan

- The ALLOW baseline works live; the object ID in the request is the one under test.
- Target auth is the tested actor; the setup actor and object owner are chosen on purpose.
- Session-bound values (processor ID, CSRF) come from the actor who sends the request.
- Setup and teardown flows have their own auth/data inject rules; runtime outputs are extracted into `scenario.*`.
- Flow Targets point at the right step and run mode, and are not stale.
- Expected and Evaluation Profiles reflect the real policy; 200 and 302 are not read blindly.
- Post-checks have assertions, with different assertions for baseline and blocked rows.
- Teardown runs on the outcomes that leave data behind.
- **Validate Project** is clean, a dry run renders, and one live row has been checked before enabling many rows or workers.

## Limits and gotchas

- Setup flows run through the Flowise engine; teardown flows run step by step, linearly. Keep both linear and small.
- Template placeholders are inserted as-is: they are not URL- or JSON-escaped. Check the rendered request when values contain special characters.
- The **Scenario** dropdowns only list scenarios created in the current Burp session.
- A post-check only runs if the target request was sent.
- In a normal run a teardown failure only adds warnings and evidence; it never replaces the target's verdict. In a race run the after-batch result becomes `ERROR`.

## See also

- [Access Testing Overview](Access-Testing-Overview)
- [Access Testing Flow Targets](Access-Testing-Flow-Targets)
- [Access Testing Matrix and Results](Access-Testing-Matrix-and-Results)
- [Flowise Extract and Inject](Flowise-Extract-and-Inject)
- [Flowise Values and Transforms](Flowise-Values-and-Transforms)
- [Project Settings and Hotkeys](Project-Settings-and-Hotkeys)
