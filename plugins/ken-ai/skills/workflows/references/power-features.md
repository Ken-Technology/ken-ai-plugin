# Power features

What the `workflows_power` feature adds to the format in `definition-format.md`. `SKILL.md` builds a workflow and takes it live. Calls to Apollo, Instantly, Smartlead, Attio and Close are in `api-recipes.md`.

## Is it on

Everything here needs the `workflows_power` feature next to `workflows`, and only Kenso turns a feature on. Two things every workspace has: the `plain.assumptions` list and the `changes` list of a version diff. Without the feature the operations on this page are not available, and a step type, a `{{vars.NAME}}` reference or a call to a function under "More formula functions" is a `feature_disabled` issue: an error at publish, nothing in a draft.

Read before you write: `workflows(operation="step-types-get", client_id=..., type=...)` gives a step's or trigger's every input, default and output, and `describe_tools` an operation's fields, limits and errors. This page has what they leave out.

The hosted form (`trigger.form@1`) also needs the `workflows_forms` feature, off until Kenso turns it on for the workspace (until then publish refuses it with `feature_disabled` naming `workflows_forms`). A form on a Studio page (`trigger.studio_form@1`) does not need it.

## Variables

A workspace variable is a named value every workflow of the workspace reads as `{{vars.NAME}}`, in a `with` value or in a formula: a score cutoff, a team channel, a list of blocked domains. A value that is an object reads by key as `{{vars.NAME.key}}`.

- List: `workflow_data(operation="workflow-variables-list", client_id=...)`
- Set (create or replace): `workflow_data(operation="workflow-variables-set", client_id=..., variable_name="MIN_SCORE", value=70)`
- Delete: `workflow_data(operation="workflow-variables-delete", client_id=..., variable_name="MIN_SCORE")`

A name is a capital letter followed by up to 63 capitals, digits or underscores (`invalid_variable_name`). A value is any JSON value except null, up to 16 KB (`variable_too_large`). A workspace holds up to 200 variables and 256 KB in all (`variable_limit_reached`). A running workflow reads a new value within 15 seconds. Publish refuses a name the workspace does not have (`unknown_variable`), and a variable deleted after publish renders empty. A variable is not a secret: a key or a token goes in a secret, behind a connection.

## Computed values

A `with` value written `{"$formula": "<formula>"}` is computed when the step runs and keeps its JSON type, so a number stays a number and a list stays a list:

```json
{ "id": "tell_sales", "type": "slack.message@1", "with": { "channel": "#sales-alerts", "text": { "$formula": "join(pluck({{fetch.items}}, 'email'), ', ')" } } }
```

It works in the `with` of every step that is not a `logic.*` or `flow.*` step or a trigger, and in the `inputs` of `flow.subworkflow@1`. These are read as written (`invalid_formula_value`):

- an input with a fixed list of values, and a `secrets` list
- `code.run@1`'s `code`, `campaign.refill@1`'s `filters` and `http.request@1`'s `connection`
- the `subject`, `body`, `text` and `voiceNote` of a step that sends (`send.*`, `campaign.enroll@1`, `campaign.send_step@1`, `reply.draft_in_thread@1`). To compute what a send says, put a `logic.formula@1` step before it and reference its output in the text.

The object holds the `$formula` key and nothing else, the formula is at most 4,000 characters, it cannot read `secrets`, and its result must fit the input's type (`formula_type_mismatch`). A result nested more than 32 levels deep, or a formula nested more than 256, is `formula_too_deep`, wherever a formula is evaluated.

## More formula functions

They work wherever a formula goes. Names are case-sensitive.

| Group | Functions |
|---|---|
| text | `replace(text, search, replacement)`, `substring(text, start, length)`, `join(list, separator)`, `matches(text, pattern)`, `extract(text, pattern, group)`, `titleCase(text)`, `emailDomain(email)`, `urlDomain(url)`, `htmlEscape(text)` (for a value put into HTML, such as a Pipedrive note or an HTML email body) |
| lists | `pluck(list, key)`, `where(list, key, op, value)`, `sum`, `min`, `max` and `avg` (a list and an optional key), `sort(list, key, direction)`, `unique(list, key)`, `slice(list, start, end)`, `concat`, `last`, `flatten` |
| objects | `get(value, path, default)`, `keys`, `merge`, `pick`, `object(key, value, ...)` |
| dates | `formatDate(date, format, timezone)`, `parseDate(text, format)`, `dateDiff(from, to, unit)` with the unit `minutes`, `hours` or `days`, `addHours`, `addMinutes`, `startOfDay(date, timezone)`, `weekday(date, timezone)` |
| numbers | `abs`, `floor`, `ceil` |
| other | `toJson`, `parseJson`, `hash` |

`where` takes the operators `eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `contains`, `in`, `is_empty` and `is_not_empty`. A pattern in `matches` and `extract` is a regular expression with no lookaround and no backreference, at most 200 characters, case-sensitive unless it starts with `(?i)`.

To look for a phrase in a long reply, scraped page or transcript:

- `contains(text, 'pricing')`: exact case, any length.
- `matches(text, '(?i)pricing')`: any case, up to 262,144 characters, the most a step output holds (longer is `formula_too_large`, as for `extract`).
- Not `contains(lower(text), ...)`: `lower` fails on text over 64 KB.
- `extract` reads text over 4,096 characters only with a pattern whose every repetition has an upper count (`{0,50}` for `*`, `{1,50}` for `+`, `{n,m}` for `{n,}`), as in `extract(text, '(?i)budget:? {0,3}([0-9,$]{1,12})', 1)`; else it is `formula_too_large`. Or cut the text first with `substring(text, 0, 4096)`.

`workflows(operation="workflow-formula-functions-list", client_id=...)` returns every function with its arguments and examples. To try a formula on sample data before it goes into a step:

`workflows(operation="workflow-formulas-evaluate", client_id=..., formula="join(pluck(where({{trigger.payload.people}}, 'seniority', 'eq', 'vp'), 'email'), ', ')", scope={"trigger": {"payload": {"people": [{"email": "a@x.com", "seniority": "vp"}, {"email": "b@x.com", "seniority": "manager"}]}}})`

`scope` is keyed by root (`trigger`, a step id, `vars`) and holds up to 256 KB. The answer has `ok`, `value`, `type`, `issues` and the `references` the formula reads.

## Tables

A table is the workspace's own small store for workflows: leads already seen, a routing list, a daily tally. A workspace holds up to 50 tables of up to 100,000 rows each, and 500,000 rows across all its tables.

Create the table before a step names it:

`workflow_data(operation="workflow-tables-create", client_id=..., name="inbound_leads", columns=[{"name": "email", "type": "text", "required": true}, {"name": "company", "type": "text"}, {"name": "score", "type": "number"}], key=["email"])`

- A table or column name is a lowercase letter followed by up to 62 lowercase letters, digits or underscores (`invalid_table_name`, `invalid_column`). A table has 1 to 50 columns of type `text`, `number`, `boolean`, `date` or `json`.
- `key` is one to three required columns, none of type `json` (`invalid_key`). Rows with the same key are the same row. The key cannot change later. A table with no key adds a row on every upsert.
- `workflow-tables-update` adds columns (`add_columns`). A column is never removed, renamed or made required.
- `workflow-tables-list`, `-get` and `-delete` list, read and remove tables.

Rows, from the agent side:

- `workflow_data(operation="workflow-table-rows-list", client_id=..., table_name="inbound_leads", where=[{"column": "score", "op": "gte", "value": 70}], sort="-score", limit=50)`
- `workflow_data(operation="workflow-table-rows-upsert", client_id=..., table_name="inbound_leads", rows=[{"email": "ada@example.com", "score": 82}], dry_run=true)` takes 1 to 500 rows, all or nothing. A row is at most 16,384 bytes (`row_too_large`).
- `workflow_data(operation="workflow-table-rows-delete", client_id=..., table_name="inbound_leads", keys=[{"email": "ada@example.com"}], dry_run=true)` takes `keys` or `where`, never both.

`where` is up to 10 conditions `{column, op, value}`, all of which must hold, with the operators `eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `contains`, `in` (1 to 100 values), `is_empty` and `is_not_empty`. `dry_run=true` reports what would change and writes nothing: use it before a delete.

Three steps use a table inside a workflow:

```json
{ "id": "seen", "type": "table.find@1", "with": { "table": "inbound_leads", "where": [{ "column": "email", "op": "eq", "value": "{{trigger.fields.email}}" }], "limit": 1 } }
```

```json
{ "id": "remember", "type": "table.upsert@1", "when": "{{seen.found}} == false", "with": { "table": "inbound_leads", "row": { "email": "{{trigger.fields.email}}", "company": "{{trigger.fields.company_name}}" } } }
```

```json
{ "id": "forget", "type": "table.delete@1", "with": { "table": "inbound_leads", "key": { "email": "{{trigger.fields.email}}" } } }
```

`table.find@1` returns `rows`, `count`, `found`, `first` and, with `aggregate` (`{function, column}` with `count`, `sum`, `min`, `max` or `avg`), one number over every matching row. `limit` is 1 to 200 (50 by default), and it returns at most 200 KB of `rows`: past that the first ones that fit, with `truncated: true`. `table.upsert@1` returns `result` (`created`, `updated` or `unchanged`), `created`, `updated`, `unchanged`, `rowId` and `row`. `table.delete@1` takes `key` (one row) or `where`, never both and never an empty `where`.

- Publish refuses a table or a column the workspace does not have (`unknown_table`, `unknown_table_column`).
- **Two runs at once.** The upsert's `created` is the check that holds when two runs for the same key start at the same moment. Rarely, a step that runs again finds its own row and answers `created: false`, so a filter on it can stop a new record. Where a missed record matters, look the row up with `table.find@1` first and filter on its `found`, as above. In a live run a find that has `hiddenRows` in its output can answer `found: false` for a row its publisher can't read, so never send on it: see Live runs.
- **Tests.** In a test run these steps write and delete test rows only. Real runs never read them, and they are removed after 24 hours. A test reads its test rows plus the real rows no test row replaces; a real row its `table.delete@1` matches stays and is not counted. A test reads as the person who started it: `table.find@1` (the rows and every `aggregate`) and `table.upsert@1` skip a row of a workflow run that person can't open, as the table's own list does, and `table.delete@1` leaves such a test row alone. An upsert by the key of such a row answers `created` with the values the step gave; when that row is another person's test row, nothing is written and `rowId` is 0. When the table holds such a real row, the step's output has `hiddenRows`, one fixed sentence, on every test of that table whatever the step asked for: the test did not read those rows. A sub-workflow's run reads as the same person, and a replay of a test as the person who replays it. When somebody else restarts or retries the test, or skips a step or sets its output, the test from then on reads a row only when its starter and they may both read it.
- **Live runs.** A live run reads and changes table rows as the person who published the workflow, whatever their role, the Admin role too; only Kenso's own workflows and Kenso staff read every row. `table.find@1` (the rows and every `aggregate`) and `table.delete@1` leave out the rows of workflow runs that person can't open, and the output of a find or an upsert then has `hiddenRows`. `table.upsert@1` saves a key no row holds. On a key that a row they can't read holds, the step fails once with `table_holds_hidden_rows` and the run fails; nothing of that row is read or changed, and the error says only that the key is taken. That holds for a row the same run saved in an earlier step too, when the publisher can't open that run (a run about a record that is not theirs): there, save a key once per run, and do not send on a `table.find@1` that found nothing, since it misses such rows: send on the upsert's `created`. That run does not recover by itself, and a retry or restart does not help, because a run keeps the version it started on: someone who can open the run that saved the row publishes the workflow, and a new run is started. The publisher's role is asked again on every step, so one who lost a role or left reads less at once; a right gained later counts only after they publish again. Which runs they may open is judged once per run and table, and again 5 minutes later. A sub-workflow's run reads as the narrower of its own publisher and its caller's, and a replay keeps its run's. A person who calls the workflow with their own inputs, starts it on records, replays a run, restarts or retries a live run, skips a step, sets its output or decides an approval of the run narrows that run: it reads a row only when the publisher and they can both read it. `tablesReadAs` on the workflow says who the publisher is, and `mostLimitedBecause` there says when they can no longer be asked (a revoked key, a member who left). The publish answer warns once (`tables_read_as_publisher`) when a table holds rows the publisher can't read, and when somebody else saved the draft last.
- **Testing a dedupe twice.** A workflow that upserts first and then filters on `{{dedupe.created}} == true` passes the filter only on the first test of a key: that test's row stays for 24 hours, so the next one answers `created: false` and ends at the filter. To test the steps after it again, pin the upsert: `workflow_builder(operation="test", client_id=..., workflow_id=..., pinned_outputs={"dedupe": {"result": "created", "created": true, "updated": false, "unchanged": false}})`, or in a workflow with an interface send `inputs` with a new key. A pinned step counts as untested, so the first test is the one that tests the upsert itself.

## Connections

A connection holds how to reach one outside tool: its base address, the hosts a step may call, and the name of the secret that signs the call. A step names the connection and Kenso sends the credential itself, so no step holds a key.

For an app in the integration catalog, see Ready-made app calls first: a key connection for one is made by the person in Kenso, not here.

`workflow_connections(operation="workflow-connections-create", client_id=..., name="crm", type="bearer", secret_name="CRM_TOKEN", base_url="https://api.example.com")`

| `type` | What Kenso sends | `auth_name` |
|---|---|---|
| `bearer` | the header `Authorization: Bearer <secret>` | leave it out |
| `header` | the header named by `auth_name`, with the secret as its value | the header's name, e.g. `X-Api-Key` |
| `query` | the query parameter named by `auth_name`, with the secret as its value | the parameter's name |
| `basic` | HTTP Basic, with `auth_name` as the user name and the secret as the password | the user name |

Three more types hold no key a person pastes: `oauth2`, `crm` and `notion` (OAuth and CRM connections, below).

- `name` is a lowercase letter followed by up to 62 lowercase letters, digits or underscores. The name and the `type` never change.
- `secret_name` names the workflow secret that holds the value: a capital letter followed by capitals, digits or underscores, 2 to 64 characters. The secret need not exist yet.
- `base_url` is the https address a step's path is joined to: a public host, no query string. Give one: a connection test needs it.
- `allowed_hosts` lists up to 20 hosts a step may call through the connection, each exact or `*.example.com` (one label). Left out, it is the host of `base_url`.
- A workspace holds up to 50 connections (`connection_limit_reached`).
- Creating, changing, testing and deleting one needs the Integrations permission.

When the answer's `secretSet` is false, give the person its `setupUrl` so they enter the value themselves. Never ask for a key in the chat and never write one into a definition.

Then check it: `workflow_connections(operation="workflow-connections-test", client_id=..., connection_name="crm", method="GET", path="/v1/me", expect_status=200)` makes one GET or HEAD call and returns `ok`, `status` and `failure`. Test again after a change to `base_url`, `allowed_hosts` or `secret_name`. `workflow-connections-list`, `-get`, `-update` and `-delete` manage them.

A secret with no value shows as `secret_not_set` in the connection test, as the setup error `secret_missing:NAME` in a run (which waits in Needs attention), and as the need `connection_secret_missing` in the summary. All three mean: a person sets the value at the connection's `setupUrl`.

### In a step

`http.request@1` takes the connection by name. With one, `url` may be a path that starts with `/`:

```json
{ "id": "fetch", "type": "http.request@1", "with": { "connection": "crm", "url": "/v2/contacts", "method": "GET", "query": { "updated_since": "{{trigger.scheduledFor}}" }, "pagination": { "mode": "cursor", "itemsPath": "data", "cursorPath": "next", "cursorParam": "after", "maxPages": 5 } } }
```

- `connection` is written in the step, never a reference. Set no secret header beside it. An absolute `url` must be https on one of its allowed hosts (`connection_host_not_allowed`). Publish refuses an unknown name (`unknown_connection`) and needs the Integrations permission.
- `query` and `form` (sent as the body: set `form` or `body`, never both) take text values and encode them for you.
- `neverError: true`: the step succeeds on any HTTP status and the output `ok` says whether it was 2xx, so a later step can branch on `status`. A timeout or a blocked address still fails.
- `pagination` follows a GET API's pages, or a POST search's, and returns every item in `items`, with `pages` and `stopReason`. `mode` is `cursor` (needs `cursorPath`, where the answer holds the next cursor, and `cursorParam`, the query parameter that sends it), `offset` (needs `offsetParam` and `pageSize`; `limitParam` sends the page size) or `next_url` (needs `nextUrlPath`, where the answer holds the next page's address).
- `itemsPath` is where the list sits in the answer; without it the answer itself is the list. `pageSize` is 1 to 1,000 and `maxPages` 1 to 20 (5 by default). `stopReason` is `no_more`, `max_pages`, `max_items`, `repeated_page`, `empty_page` or `response_too_large` (below). It stops at 1,000 items, 200 KB of items and 120 seconds in all. A wrong block is `invalid_pagination`.
- A paginated step's output has no `json`: read `items`. `status` and `headers` are the last page's.
- An answer over 1 MB is never read as whole. A later page ends the loop with `stopReason` `response_too_large` and the items before it; a first page, or a JSON answer without pagination, fails the step with `response_too_large`. Ask for less: a filter, fewer fields or a smaller page.

A search sent as POST that takes its cursor in the JSON body (HubSpot's `after`) pages with `"in": "body"` in a `cursor` block: `cursorParam` is then the dot path in `body` that takes the cursor, and `body` must be a JSON object. Every page is the same POST with only the cursor changed. A POST is never retried automatically, so a failed page fails the step. Use it only on an endpoint that reads, never on a POST that creates or changes anything.

```json
{ "id": "find", "type": "http.request@1", "with": { "connection": "hubspot", "url": "/crm/v3/objects/contacts/search", "method": "POST", "body": { "filterGroups": [{ "filters": [{ "propertyName": "lifecyclestage", "operator": "EQ", "value": "lead" }] }], "limit": 100 }, "pagination": { "mode": "cursor", "itemsPath": "results", "cursorPath": "paging.next.after", "cursorParam": "after", "in": "body", "maxPages": 5 } } }
```

### OAuth and CRM connections

Three connection types hold no key a person pastes:

- `oauth2`: a token from the workspace's own OAuth app at the provider. `oauth` takes a `preset` (`hubspot`, `salesforce`, `salesforce_sandbox`, `google_sheets`) that fills the rest, or `custom` (the default), which needs `tokenUrl`, and `authorizeUrl` with `authorization_code`, each https on a public host; and the app's `clientId` (required, not a secret). With the `grant` `authorization_code` (the default) a person signs in; with `client_credentials` nobody does. `scopes`, `clientAuth` (`body` or `basic`), `audience` and `extraAuthorizeParams` are optional. `secret_name` names the workflow secret that holds the app's client secret: a person sets it at the connection's `setupUrl`, never in chat.
- `crm`: the token of the CRM the workspace connected under Settings > Integrations. `crm_provider` is `hubspot`, `salesforce`, `pipedrive` or `attio`, and must be the CRM the workspace connected (409 `crm_not_connected` otherwise).
- `notion`: the token of the workspace's Notion connection. It needs the `notion` feature. Name it `notion`: the ready-made Notion flows call that connection.

For `crm` and `notion` leave out `secret_name`, `auth_name`, `base_url` and `allowed_hosts`.

`workflow_connections(operation="workflow-connections-create", client_id=..., name="hubspot", type="oauth2", secret_name="HUBSPOT_CLIENT_SECRET", oauth={"preset": "hubspot", "clientId": "<the app's client id>"})`

Walk the person through the answer's `oauth.setup`, the steps to create the app at the provider, where they register `oauth.redirectUri`. `connectUrl` is the app page that connects it. Changing `clientId`, a URL, `scopes`, `clientAuth` or `secret_name` makes it `not_connected` again and forgets the sign-in.

To connect it: `workflow_connections(operation="workflow-connection-authorizations-create", client_id=..., connection_name="hubspot")`.

- For `authorization_code` it returns `authorizeUrl`, the provider's sign-in page, valid for 10 minutes and once: give it to the person, who opens it in a browser signed in to Kenso as the member who made the call, and the Kenso app finishes when the browser comes back. Never open it yourself or ask for a password. If the browser does not reach the app, finish with `workflow_connections(operation="workflow-connection-authorizations-complete", client_id=..., redirect_url="<the whole URL it landed on>")`.
- A `client_credentials` or `crm` connection connects at once: `authorizeUrl` is null and `status` is `connected`.
- 409 `oauth_client_secret_missing`: send the person to the `setupUrl` in the message. 400 `oauth_state_invalid` (expired, used, started by someone else, or the connection changed since): start again. 404 `oauth_unavailable`: Kenso has OAuth connections switched off. 429 comes after 30 starts and completions an hour, and a sign-in spends 2.

A step names the connection as any other, and Kenso sends and refreshes the token. Publish refuses a step whose `oauth2` connection is not connected (`connection_not_connected` at `<step>.with.connection`), and the summary shows it as the need `setup_missing` ("Connect HubSpot", or "Reconnect HubSpot") with the action `open_setup` to the `connectUrl`.

In a run a step can stop with these codes:

| Code | What to do |
|---|---|
| `connection_not_connected`, `connection_needs_reconnect` | setup: a person connects it (again) |
| `crm_not_connected` | setup: the CRM was disconnected under Settings > Integrations |
| `oauth_unavailable` | setup: Kenso has OAuth connections switched off |
| `oauth_refresh_busy`, `oauth_token_refused` | temporary: the step retries |

## Ready-made app calls

`integration.call@1` runs one operation of an app Kenso already knows (HubSpot, Salesforce, Google Sheets, Attio, Close, Pipedrive, Notion, Apollo, Instantly, Smartlead), with a connection of this workspace, instead of a hand-built `http.request@1`.

- `workflow_connections(operation="workflow-integrations-list", client_id=...)` lists the apps, their operations and the workspace's `connections` that fit each.
- `workflow_connections(operation="workflow-integrations-get", client_id=..., app_key="hubspot")` gives every operation's `inputs`, `sideEffects`, `paginated` and `example.with`, a complete `with` block to paste.

**With no connection that fits**, walk the person through `connection.setupByType[<type>]` from the list: one short step each, in plain words, ending on Kenso's New connection screen where they paste the key. That screen builds the value the app reads from the key as the app shows it, so nobody encodes a key or writes a header. No tool here takes the key itself, one the person pasted in the chat included, so do not make a key connection for a catalog app with `workflow-connections-create`: its `setupUrl` page keeps what is pasted as is, which an app such as Close cannot read. A `crm` connection takes no key.

```json
{ "id": "find", "type": "integration.call@1", "with": { "operation": "hubspot.contacts.search", "connection": "hubspot", "inputs": { "email": "{{person.email}}" } } }
```

- `operation` is `<app>.<key>`. `connection` is one whose type the app takes, on a host the app allows. Both are written in the step, never a reference.
- `inputs` holds up to 30 inputs, as references or computed values. An optional one left out takes its catalog default. A required one given as blank text is missing (`integration_input_missing`).
- `maxItems` (1 to 1,000, 100 by default) is the most items the step returns, with `truncated: true` when there were more. `neverError` works as in `http.request@1`.
- An input the catalog marks `literal` (Salesforce's `soql`, Google Sheets' `range` in `rows.read`) takes only fixed text written in the step: a reference or a formula there could change what it reads, and is `integration_input_type`. To find Salesforce records by a value from the run, use `salesforce.records.find` with `object`, `field` and `value` (and `fields`, `limit`).
- An input marked `scalarRefs` (the `filter` of Attio's `records.query` and Notion's `data_sources.query`) is written out in the step, never as one reference. References inside it must each give a single value (text, a number, true/false or null); an object or a list, such as a webhook sending `{"$not_empty": true}` for an email, fails the step with `integration_input_type` before anything is sent.
- The output holds `data`, or for an operation that returns a list `items`, `count` and `truncated`.
- Only an operation that reads is retried. One that writes is final once it is sent, even one the app takes as a GET (Apollo's `organizations.enrich`), except after a 429.
- An upsert operation finds the record by one of its inputs first, then updates it or creates one; two runs at the same moment never both create it. Its output adds `upserted` (`created` or `updated`) and `recordId`. It is retried as a read is, since the retry finds what an earlier try created.
- A step test and a test run send an operation that reads for real; one that writes or deletes, upserts included, is simulated unless a test run names the step in `live_steps`.

Publish checks it against the catalog: `unknown_integration_operation`, `integration_input_missing`, `integration_input_unknown`, `integration_input_type`, `integration_connection_mismatch` (the connection is the wrong type or host; the fix names the preset), `unknown_connection` and `connection_not_connected`. A run's step fails with the codes of `http.request@1` and of OAuth and CRM connections. It is free and counts against the workspace's HTTP request limits.

## Connected apps in a workflow

`app.call@1` ("Use an app") runs one action of a connected app (Typeform, Asana and over 1,000 more) while the workspace has `connected_apps_workflows` on. Find the app with `apps(operation="list")`, its action with `apps(operation="actions-search")`, and the action's fields and current version with `apps(operation="actions-get")`; `apps(operation="connections-list")` gives the connection ids.

```json
{ "id": "forms", "type": "app.call@1", "with": { "app": "typeform", "action": "TYPEFORM_LIST_FORMS", "connection": 12, "version": "20261218_00", "input": { "page_size": 10 } } }
```

- `app`, `action`, `version` and `connection` are written in the step, never taken from run data. `input` holds the action's fields and may use references.
- `version` is the version `actions-get` gave when the step was tested. The step always runs it, and publish needs it (`app_version_missing`).
- The step runs as the member who last saves the workflow: its connection must be theirs or one shared with the workspace. Publish refuses anyone but the owner of a member's own connection (`app_connection_private`), and the owner on a draft another member saved last (`app_connection_draft_not_yours`: they save it themselves first). You cannot share a connection for anyone: only its owner does, signed in to the app. `apps(operation="connections-update", shared=true)` answers 403 `share_in_app` with the app's page: give the owner that link, say they turn sharing on there, and do not call it again. An app that needs no connection takes none.
- The output is `app`, `action`, `kind` (`read`, `change` or `delete`), `version` and `data`, the app's answer, a list in it cut to 200 KB with `truncated: true`.
- A test run sends a read for real and never sends a change or delete: it returns `dryRun: true` and `wouldSend`, the fields it would send.
- A test is not a dry run: besides `liveSteps`, it runs reads, page reads, web searches, AI steps, lookups and `table.upsert` for real. On a draft, or a published version, that sends or saves what it reads through a member's own connection and that this member has not confirmed at publish, only that member, signed in to the Kenso app, tests all of it for real. From an agent, an API key or the MCP the test still runs: the private read runs, and every step that would send or write that content is simulated (example output, attempt log `simulated in test run: ...`). `liveSteps` there is 403 `private_content_live_test_in_app`, and so is a replay, restart or retry of a test run that ran those steps for real: test without `liveSteps`, or ask the owner to run it in the app.
- The publish answer for such a workflow also lists `readFrom` (a private read whose query comes from a workspace variable, a record field, the trigger's payload, a table row, a secret or another step's answer) and `gatesFrom` (a filter, branch, wait or approval in front of a listed step whose condition comes from one). Whoever can change that value changes what is read, or which runs go through, with no publish: tell the owner.
- Only a read is retried, and never one whose fields the app refused: fix the step's fields. A change is sent once, and one that ends with no answer fails as `unknown_outcome`: check the app before running the step again.
- Kenso never sends a message to someone outside the workspace through an app (`sending_blocked`). Each run counts against the workspace's monthly app calls; at the limit the step waits for the next month and runs then.
- Where Kenso has its own step for an action (a CRM lookup or update, Slack, or an operation of `integration.call@1`), publish refuses the action with `app_action_has_kenso_step` and names that step.

Publish also checks `unknown_app`, `app_action_mismatch`, `app_connection_required`, `unknown_app_connection`, `app_connection_mismatch`, `not_connected`, `needs_reconnect` and `kenso_integration` (an app Kenso integrates itself that cannot be connected for Ken, with no connection the step can run as). A run's step waits for a person with `not_configured`, `not_connected`, `needs_reconnect`, `kenso_integration` (an app Kenso integrates itself that cannot be connected for Ken, connected from its own card in Settings > Integrations), `unknown_app_connection`, `app_not_allowed` or `reads_only`, and fails with `app_call_failed` when the app refused the action.

## A workflow that calls a workflow

A workflow says what it takes and what it gives back with a top-level `interface`: typed inputs, and outputs written as formulas.

```json
{
  "interface": {
    "inputs": { "domain": { "type": "text", "required": true, "description": "The company's website domain" } },
    "outputs": { "score": "{{qualify.score}}" }
  }
}
```

- An input's type is `text`, `number`, `boolean`, `list` or `object`. A name is a lowercase letter followed by up to 62 letters, digits or underscores. Up to 30 inputs and 30 outputs (`invalid_interface`).
- Inside the workflow an input reads as `{{trigger.domain}}`.
- An output is a formula over `trigger`, the top-level steps, `run` and `vars`, checked like a step's when the workflow is saved (`unknown_reference`, `unknown_variable`, `unknown_error_step`).

Another workflow calls it with `flow.subworkflow@1`:

```json
{ "id": "score_account", "type": "flow.subworkflow@1", "with": { "workflowId": 812, "inputs": { "domain": "{{account.primaryDomain}}" }, "wait": true } }
```

- `inputs` may hold references and computed values. It is checked against the interface at publish and again when it runs (`subworkflow_input_missing`, `subworkflow_input_unknown`, `subworkflow_input_type`).
- With `wait`, the called workflow's outputs come back as `{{score_account.outputs.score}}`, next to `runId` and `status`.
- An optional `record` (`{"type": "person", "id": "{{item.id}}"}`) makes the called run about that record instead of the caller's: that is how a for each runs a workflow per item.
- A called workflow with no interface gets its `inputs` unchecked and gives no `outputs` back.
- A called workflow starts at most five levels below the first run (`subworkflow_too_deep`).

To call one from outside a workflow: `workflow_runs(operation="workflow-calls-create", client_id=..., workflow_id=812, inputs={"domain": "acme.com"}, wait_seconds=30)`. It starts a real run, waits up to `wait_seconds` (0 to 50; left out, it does not wait) and returns `runId`, `status` (`succeeded`, `failed`, `cancelled`, `needs_attention`, `over_limit` or `running`) and, for a run that succeeded within the wait, `outputs`. For one still `running`, do not call again: `workflow_runs(operation="get", client_id=..., run_id=<runId>)` carries the same `outputs` once the run has succeeded.

- `workflow_not_callable`: it is not published and on, the workspace's workflow runs are off, or its trigger runs on places.
- `record_required`: its trigger runs on account, person or lead records, so send `record_type` and `record_id` of that type.

To test a workflow with an interface, give the test sample values: `workflow_builder(operation="test", client_id=..., workflow_id=812, inputs={"domain": "acme.com"})`. Left out, each input gets a sample of its type. A test that succeeded returns `outputs` as a call would, so check the output formulas there before you publish.

## A workflow as an agent's tool

`ai.agent@1` can run workflows as tools. List up to 5 in `workflowTools`:

```json
{ "id": "research", "type": "ai.agent@1", "with": { "instructions": "Decide whether {{account.name}} is worth a call. Score it first.", "workflowTools": [{ "workflowId": 812, "name": "score_company", "description": "Scores a company from its domain" }] } }
```

- Each one is a published workflow of this workspace with an `interface`. It runs on the run's record, and the agent passes the interface inputs as the tool's arguments.
- `name` is a lower-case letter followed by 2 to 39 lower-case letters, digits or `_`, unique in the step; left out, it is `wf_` and the workflow's name. `description` is what the tool is for; left out, the workflow's own.
- The step's output adds `toolRuns`, one `{tool, runId, status}` per run the agent started.
- One step run starts at most 10 workflow runs, its retries included. A call that repeats an earlier one gets the same run back.
- **Waits.** A call waits up to 30 seconds, and all of a step's calls 60 seconds in total. A run still going after that keeps running, and its result does not come back to the agent, which gets the `status` and `runId`.
- Each workflow run charges its own steps, outside the step's `creditCap`.
- One level only: a workflow an agent started as a tool, and any sub-workflow below it, cannot start workflows through its own agent's tools. List the workflows it runs in this step instead, or call it with `flow.subworkflow@1`.

| Code | When |
|---|---|
| `agent_tool_not_callable` | save: the workflow is not published or declares no interface |
| `agent_tool_name` | save: the name is taken, a built-in tool's or not valid |
| `agent_tool_self` | save: it is the workflow the step is part of |
| `agent_tool_nested` | save (a warning): a listed workflow has such an agent itself; run: this run, or one above it, was started by an agent's tool |
| `agent_tool_refused` | run: the workflow cannot run now |
| `agent_tool_limit` | run: the step already started 10 |

In a run the agent hears the code and answers without that tool.

## Approvals

`human.approve@1` stops the run until a person decides.

```json
{ "id": "approve", "type": "human.approve@1", "with": { "title": "Send the proposal to {{account.name}}?", "summary": "Fit score {{qualify.score}}", "assignee": "owner", "fields": [{ "name": "discount", "type": "number", "required": false, "label": "Discount in percent" }], "notify": ["email", "slack:#sales-ops"], "timeoutHours": 24, "onTimeout": "reject" } }
```

- `assignee` is `owner` (who published the workflow), `anyone` (any member who can edit workflows) or a member id as text or as a reference. A named member decides their own approval whatever their Workflows access, so a view-only rep can be the approver. A member on a Client or Network member seat cannot: `unknown_assignee`, at publish for an id written in the step and when the step runs for a reference.
- To pick the assignee with `team.pick_member@1`, name `roles: ["member"]` or member ids to include view-only members: with neither, it picks among the members who can edit workflows.
- `fields` collects up to 10 values with the decision, each `{name, type, required, label}` with the type `text`, `number` or `boolean`.
- `notify` lists `email` and `slack:#channel` (`invalid_notify_target`). A notification that fails never fails the step.
- `timeoutHours` is 1 to 720 (72 by default). `onTimeout` is `reject` (the default), `approve` or `fail`.

Its output is `decision` (`approved` or `rejected`), `decidedBy`, `decidedAt`, `note`, `fields`, `timedOut`, `simulated` and `approvalId`. Guard what follows: `"when": "{{approve.decision}} == 'approved'"`.

- A test run does not wait: the step is simulated as approved, with `simulated` true.
- When a run is restarted, an approval that was cancelled, or timed out under `"onTimeout": "fail"`, opens again. One that timed out under `reject` or `approve` keeps that decision.
- With the feature turned off for the workspace nobody can decide: the step fails with `feature_disabled` instead of opening an approval, and one already open fails the same way when it times out, whatever `onTimeout` says.

The waiting approvals are a queue: `workflow_runs(operation="workflow-approvals-list", client_id=..., status="pending", assignee="me")` (`status` is `pending`, `approved`, `rejected`, `timed_out`, `cancelled` or `decided`), then `workflow_runs(operation="workflow-approvals-get", client_id=..., approval_id=31)`.

`assignee="me"` is the queue of the person you act for: their own approvals and the ones for `anyone`. A member id lists only the approvals assigned to that member.

An approval for a member or the owner belongs to that person, whatever their Workflows access, or an Admin, and one for `anyone` to any member who can edit workflows. **Decide only when that person tells you to:** `workflow_runs(operation="workflow-approvals-decide", client_id=..., approval_id=31, decision="approve", note="Agreed on the call", fields={"discount": 10})`. `decision` is `approve` or `reject`. The same decision again returns the stored approval; the other decision, or one on an approval that timed out or was cancelled, answers `approval_already_decided`.

## Wait for an outside system

`webhook.wait@1` stops the run until another system posts to the run's resume address, `{{run.resumeUrl}}`. Hand that address over in an earlier step, then wait:

```json
{ "id": "ask_signature", "type": "http.request@1", "with": { "connection": "esign", "url": "/v1/envelopes", "method": "POST", "body": { "email": "{{person.email}}", "callbackUrl": "{{run.resumeUrl}}" } } }
```

```json
{ "id": "signed", "type": "webhook.wait@1", "with": { "timeoutSeconds": 259200, "onTimeout": "continue" } }
```

- `timeoutSeconds` is 60 to 2,592,000 (one day by default), and `onTimeout` is `continue` or `fail`. A post's body is up to 256 KB.
- The output is `timedOut`, `body` (the posted JSON, or `{"raw": "..."}` for anything else) and `receivedAt`.
- It is for systems. For a person, use `human.approve@1`.
- The address belongs to one run. A post is not matched to a step: it resumes the run's oldest waiting `webhook.wait@1`, or is kept for one hour for the next one.
- Use one `webhook.wait@1` for each time the outside system posts to the address. Because a post is not matched to a step, a sender that retries a post it already delivered answers the run's next `webhook.wait@1` with the repeat. In a run that waits more than once, have each wait check the body (an event id, a `type` field) before it trusts it.
- A workspace keeps early posts for at most 100 runs at a time; past that a post is answered 503 with `Retry-After`, and the sender should send it again.

A wait can also end on an event. `orEvent` names one, any event `logic.wait_for_event@1` takes, that ends it when it comes first for the run's lead, person or account, and `orMatch` the payload fields it must have:

```json
{ "id": "signed", "type": "webhook.wait@1", "with": { "timeoutSeconds": 604800, "onTimeout": "continue", "orEvent": "reply.received" } }
```

With `orEvent` the output adds `resumedBy` (`webhook`, `event` or `timeout`) and `event` (`{type, payload}` when the event came first, else null). A run about no record, such as a webhook trigger or a mailbox label trigger with `createPerson` false, is refused with `wait_event_needs_record`.

## Engagement trigger

`trigger.engagement@1` starts a lead run when a lead opens, clicks, accepts or unsubscribes:

```json
{ "trigger": { "type": "trigger.engagement@1", "with": { "event": "link_clicked", "campaignId": 4411, "minCount": 2, "oncePerRecordDays": 7 } } }
```

- `event` is `email_opened`, `link_clicked`, `linkedin_invite_accepted` or `unsubscribed`. `campaignId` narrows it to one campaign; left out, every campaign counts.
- `minCount` (1 to 20) starts the run once the lead has done it that many times in one campaign. Only opens and clicks repeat, so it stays 1 for the other two (`invalid_engagement_trigger`). Machine opens and bot clicks never count. The tally lasts 30 days after the lead's latest counted one, so a lead whose opens or clicks are further apart starts again at 1.
- `oncePerRecordDays` is 7 unless you set it (1 to 365): one run per lead and event in that many days.
- The run reads `{{trigger.event}}`, `{{trigger.count}}`, `{{trigger.contactId}}`, `{{trigger.campaignId}}`, `{{trigger.occurredAt}}` and, for a click, `{{trigger.url}}`.

## Record change triggers

Four triggers start a run when a record changes in Kenso: `trigger.lead_changed@1`, `trigger.person_changed@1`, `trigger.account_changed@1` and `trigger.deal_changed@1`.

```json
{ "trigger": { "type": "trigger.account_changed@1", "with": { "on": ["updated"], "fields": ["ownerMemberId"], "match": { "ownerMemberId": { "to": 88 } }, "oncePerRecordDays": 30 } } }
```

- `on` is a list: `["updated"]` (the default), `["created"]` or `["created", "updated"]`. A lead trigger takes `updated` only: `trigger.new_leads@1` starts on new leads.
- `fields` starts only when one of these changed, up to 20 (left out: any field). A custom field is `custom.<key>`. The fields each record has: lead `firstName`, `lastName`, `email`, `title`, `linkedinUrl`, `ownerMemberId`; person `fullName`, `firstName`, `lastName`, `title`, `email`, `phone`, `linkedinUrl`, `leadStatus`, `relationship`, `ownerMemberId`; account `name`, `domain`, `industry`, `employeeCount`, `tier`, `type`, `customer`, `ownerMemberId`; deal `name`, `amount`, `closeDate`, `nextStep`, `dealType`, `ownerMemberId`.
- `match` starts only when each named field changed this way: field to `{"to": ..., "from": ...}`, either or both, each a value or a list of values. Up to 5 fields; all must hold.
- `oncePerRecordDays` is 0 to 365 (default 0, a run for every change).
- `includeWorkflowChanges` also starts on a change another workflow made (default false). It needs `oncePerRecordDays` of 1 or more, and a lead trigger refuses it.
- A workflow never starts on a change its own steps saved. Work a step hands to Kenso to finish later (research, finding an email or phone, mapping a buying committee) is saved by Kenso, not by the workflow, so it can start the same workflow again: list only the `fields` that matter, or set `oncePerRecordDays`, to stop that.
- A bulk edit of many leads starts no run, and neither does a lead owner that a workflow sets.
- A deal's stage or status is not here: start from `trigger.opportunity_stage@1`.
- A wrong setting is `invalid_record_trigger`.

The run is about the record and reads `{{trigger.recordId}}`, `{{trigger.change}}`, `{{trigger.changedFields}}`, `{{trigger.changes.<field>.from}}` and `{{trigger.changes.<field>.to}}`, `{{trigger.actor.kind}}` (`user`, `api`, `agent`, `workflow` or `system`) and `{{trigger.occurredAt}}`.

## Forms

`trigger.form@1` starts a run each time someone sends the workflow's own form, a page Kenso hosts:

```json
{ "trigger": { "type": "trigger.form@1", "with": { "title": "Book a demo", "intro": "Tell us about your team.", "fields": [{ "name": "email", "label": "Work email", "type": "email", "required": true, "mapsTo": "email" }, { "name": "size", "label": "Team size", "type": "select", "options": ["1-10", "11-50", "51+"] }], "dedupField": "email", "dedupWindowDays": 30 } } }
```

- It takes a `title` and 1 to 20 `fields`, each `{name, label, type, required, options, placeholder, mapsTo, textConsent}`. `type` is `text`, `long_text`, `email`, `phone`, `url`, `number`, `date`, `select` (with `options`) or `checkbox`.
- `mapsTo` maps a field to the person: `email`, `firstName`, `lastName`, `fullName`, `company`, `companyDomain`, `title`, `phone` or `linkedinUrl`. `createPerson` (default true when a field maps to `email` or `linkedinUrl`) creates or matches that person first and needs `lead_intake`. The run is then about the person.
- `dedupField` with `dedupWindowDays` starts one run per value in that window; without `dedupWindowDays` a value blocks another run forever.
- `redirectUrl` sends the browser to your own https page after a submission; otherwise the page shows `successMessage`. `submitLabel` names the button.
- `calendarMeetingTypeId` (a meeting type's id, from `scheduler(operation="meeting-types-list")`) sends the browser to a public booking page for that meeting type after a submission instead: with `createPerson`, the page of the person's account owner when that member can take the meeting, else the type's page. The visitor types their name and email there. The form never opens a person's own prefilled link, because a typed email does not prove who is typing. A JSON post gets it as `bookingUrl` in its 202 answer. It needs the `form_to_calendar` and `scheduler` features and cannot be combined with `redirectUrl`. A form framed on a site the workspace approved (booking defaults `embed_domains`) shows the calendar in the same frame; framed anywhere else, the success page shows a "Pick a time" link. A visitor who has not booked 30 minutes later gets one email with the calendar link, unless `calendarFollowUp` is `false`.
- `textConsent: true` on one `phone` field puts an unticked box under it that asks for a yes to texts from the workspace, in Kenso's fixed wording. It needs the `sms` feature, and the workspace's privacy policy and terms links under Settings > Scheduler. A visitor who ticks it must give a US or Canadian mobile number that starts with `+1`. `{{trigger.textConsent}}` is `true` when their yes was stored, `false` when it was not, and absent when no field has the box. `{{trigger.textNumber}}` is the number the yes was stored for, absent without one: pass it as `number` on `send.text@1`. Every text of the run, whichever step sends it, goes to that number or to nobody. With `createPerson`, that number is saved as the person's phone, whether or not its field has `mapsTo`, in place of another field that maps to `phone`. A JSON post never gives a yes.
- A field that asks for a password, card or ID number is refused.
- The run reads `{{trigger.fields.<name>}}`, `{{trigger.submittedAt}}` and `{{trigger.page}}` (`referrer` and `utm`).
- A form problem is `invalid_form` at publish.

Publishing creates the form. Reading the workflow then returns its link as `form.url` and an iframe embed code as `form.embedHtml`, and the summary carries it as `share` ("Form link").

**Never put the form's link in cold email:** it is a Kenso address on api.ken.so, and publish refuses it in a send, campaign, reply or voice note step (`form_link_in_send`). For a form in outreach, put the form on a Studio page, which is served on the workspace's own link host, and start from `trigger.studio_form@1`:

- It does not need `workflows_forms`.
- It takes `assetId` and `formId`, either left out for all, and `oncePerRecordDays` (0 to 365, default 0).
- The run is about the lead whose page link it was, or about no record for a page that is not a lead's. It reads `{{trigger.fields.<name>}}`, `{{trigger.assetTitle}}`, `{{trigger.formId}}` and `{{trigger.submittedAt}}`.

## Answer the sender

A `trigger.webhook@1` with `respond` answers the system that sent the data with the run's interface outputs, so a form tool or another app can wait for a score:

```json
{ "trigger": { "type": "trigger.webhook@1", "with": { "preset": "generic", "createPerson": false, "respond": { "waitSeconds": 10, "body": "envelope" } } } }
```

The workflow needs an `interface` with outputs (`webhook_respond_needs_outputs`). The request waits up to `waitSeconds` (1 to 25, 10 by default) for the run:

| The run | Answer with `"body": "envelope"` | Answer with `"body": "outputs"` |
|---|---|---|
| succeeded | 200 `{status, runId, outputs}` | 200, the outputs object alone |
| failed or cancelled | 200, `outputs` null and `error` `workflow_failed` | 502 |
| not finished in time | 202 with `runId` | 202 with `runId` |

- The sender never sees a step's error text.
- Keep waits and approvals out of such a workflow (the warning `webhook_respond_slow_step`).
- When Kenso cannot wait (too many requests waiting, or the hourly quota is used), the answer is the plain 202 with `runId` and the header `Ken-Sync: skipped`, so the sender does not send it again.
- A webhook without `respond` answers 202.

## Schedules

`trigger.schedule@1` takes two more shapes. Chosen days:

```json
{ "trigger": { "type": "trigger.schedule@1", "with": { "every": "day", "at": "09:00", "weekdays": ["monday", "wednesday", "friday"], "timezone": "Europe/Berlin" } } }
```

Or a five-field cron (minute, hour, day of month, month, day of week), read in `timezone`:

```json
{ "trigger": { "type": "trigger.schedule@1", "with": { "every": "cron", "cron": "30 8 1 * *", "timezone": "America/New_York" } } }
```

- `weekdays` is 1 to 7 English day names and goes with `every: "day"` (`invalid_weekdays`).
- A cron's fire times are at least 15 minutes apart (`cron_too_frequent`; a wrong one is `invalid_cron`).
- A schedule runs in UTC unless it names a `timezone`.

To show the person when it fires next: `workflows(operation="workflow-schedules-get", client_id=..., workflow_id=12, version="draft")` returns each schedule source with its next five fire times in UTC (`version` is `draft` or `published`).

## For each: results and failures

`logic.for_each@1` takes two more inputs:

- `collect: true` adds `items` to its output, one `{index, status, outputs}` per item in order (up to 200 entries and 200 KB), so a later step can read what each item produced.
- `maxItems` (1 to 5,000) runs only the first items of a longer list and reports how many it left out as `skippedItems`. Without it, a list of more than 5,000 items fails (`for_each_too_many_items`): set it wherever the list can grow that long.

```json
{ "id": "each_lead", "type": "logic.for_each@1", "with": { "items": "{{fetch.items}}", "collect": true, "maxItems": 100, "steps": [{ "id": "check", "type": "data.verify_email@1", "with": { "email": "{{item.email}}" } }] } }
```

After a step failed under `onFailure: continue` or `branch:<step id>`, a later step reads why: `{{run.errors.fetch.class}}`, `{{run.errors.fetch.message}}` (cut at 500 characters) and `{{run.errors.fetch.attempts}}`. They are null for a step that did not fail. The errors of steps inside a for each are read only by a step of the same body (`unknown_reference` anywhere else).

| `class` | Meaning |
|---|---|
| `temporary` | a passing cause, such as a time limit or a provider that was briefly unavailable; the step was already retried (a sub-workflow's start is not) |
| `permanent` | it cannot work as written, or the other side refused |
| `setup` | a person must connect or fix something first |
| `budget` | a spending or run limit was reached |

`message` is the step's own error text. Most start with a code and a colon, so compare the start in a formula: `startsWith({{run.errors.wait.message}}, 'webhook_wait_timed_out')`. The forms these steps give:

| `message` | Step and cause |
|---|---|
| `approval timed out` | `human.approve@1`: nobody decided in time under `"onTimeout": "fail"` (no code, the whole text) |
| `approval cancelled` | `human.approve@1`: the approval was closed without a decision (the whole text) |
| `unknown_assignee: ...` | `human.approve@1`: the assignee is not an active member, or is on a Client or Network member seat |
| `approval_limit_reached: ...` | `human.approve@1`: the workspace already has 1,000 approvals waiting, so none opened. Decide them or cancel the runs that wait on them, then restart the run |
| `feature_disabled: ...` | `human.approve@1`, `webhook.wait@1`, or `flow.subworkflow@1` with a called workflow that has an interface, a computed input or a `record` input: the feature is off for the workspace |
| `webhook_wait_timed_out: ...` | `webhook.wait@1`: nothing was posted in time under `"onTimeout": "fail"` |
| `webhook_wait_limit_reached: ...` | `webhook.wait@1`: the workspace already has 5,000 webhook waits open, so none opened. Post to their resume URLs or cancel the runs that wait, then restart the run |
| `for_each_items_failed: ...` | a `logic.for_each@1` inside another: some of its items failed, so its outer item fails too. Give the inner one `"onFailure": "continue"` to let the outer item go on and read the inner `failed` count |
| `for_each_too_many_items: ...` | `logic.for_each@1` with no `maxItems`: its list has more than 5,000 items. Set `maxItems`, or narrow the list before the loop |
| `for_each_nested_limit: ...` | a `logic.for_each@1` inside another: the two lists together would run more than 5,000 items. Lower `maxItems` on either loop |
| `unexpected_error: <type>` | any step: something failed on Kenso's side (`temporary`) |

## A loop inside a loop

A for each's body may hold one more `logic.for_each@1`, two levels at most (`nested_for_each` for a third). Both loops need `maxItems` (`nested_for_each_needs_max_items`), and the two together run at most 5,000 items (`nested_for_each_too_large`; at run time `for_each_nested_limit`):

```json
{ "id": "rows", "type": "logic.for_each@1", "with": { "items": "{{fetch.items}}", "maxItems": 50, "steps": [{ "id": "people", "type": "logic.for_each@1", "with": { "items": "{{item.people}}", "maxItems": 20, "steps": [{ "id": "save", "type": "table.upsert@1", "with": { "table": "contacts", "row": { "email": "{{item.email}}" } } }] } }] } }
```

- Inside the inner body, `{{item.email}}` reads the inner item and `{{run.itemIndex}}` its position in its own loop (in a single loop too). `{{run.parentItem.<field>}}` and `{{run.parentItemIndex}}` read the outer item.
- A step run of the inner body has the iteration id `<outer id>:<i>/<inner id>:<j>`, such as `rows:2/people:0`.
- A failed step fails its inner item; an inner loop with failed items then fails with `for_each_items_failed` and ends its outer item, unless the inner for each has `"onFailure": "continue"`. A top-level loop never fails on its items.

## List steps

Both steps are free and run for real in a test.

`list.map@1` turns each item of a list into a new one, with formulas that read the item (`{{item.email}}`), its position (`index`, from 0) and `context`:

```json
{ "id": "lines", "type": "list.map@1", "with": { "items": "{{week.rows}}", "where": "{{item.sent}} > 0", "value": "{{item.campaignName}} + ': ' + text({{item.sent}}) + ' sent'" } }
```

- Set `fields` (an object of name to formula, up to 30) or `value` (one formula), not both. `where` first drops the items it is not true for, and `keep` starts each object from the item's own keys.
- A formula reads nothing else: pass a value from the run as `"context": {"min": "{{score.value}}"}` and read `{{context.min}}` (`map_reference_not_allowed`).
- `maxItems` is 1 to 5,000 (5,000 by default). `onItemError` is `null` (the field is null, the default), `skip` or `fail`.
- The output is `items`, `count`, `dropped`, `errors` and `truncated`. A problem with the formulas is `invalid_map` when the workflow is saved.

`list.merge@1` puts lists together:

```json
{ "id": "all", "type": "list.merge@1", "with": { "mode": "combine", "inputs": ["{{crm.items}}", "{{search.items}}"], "key": "email", "join": "left" } }
```

`mode` is `append` (one list after another; `dedupeBy` drops a later item whose value at that field an earlier one has), `combine` (matches items by `key`, a field or a dot path of up to 3 levels; `join` is `inner`, `left` or `outer`, the default; `onConflict` is `first` or `last`, the default) or `first_present` (the first input that is not empty). `inputs` holds 2 to 10 lists for `append` and `combine`, 1 to 10 values for `first_present`. `append` and `combine` return `items`; `first_present` returns `value` and `found`.

## Reports and team steps

`report.query@1` reads the workspace's own numbers for a digest:

```json
{ "id": "week", "type": "report.query@1", "with": { "dataset": "replies", "windowDays": 7, "filters": { "campaignId": 4411 }, "groupBy": "classification", "limit": 50 } }
```

| `dataset` | `filters` | `groupBy` |
|---|---|---|
| `workflow_runs` | `workflowId`, `status`, `isTest` (false by default) | `status`, `workflow`, `day` |
| `replies` | `campaignId`, `classification` | `classification`, `campaign`, `day` |
| `sends` | `campaignId`, `channel` (`email`, `linkedin`) | `campaign`, `day`, `channel` |
| `opens`, `clicks`, `meetings` | `campaignId` | `campaign`, `day` |
| `campaigns` | `campaignId`, `status` | none |

- `windowDays` is 1 to 90 whole UTC days ending at the start of today (7 by default), and `limit` 1 to 200 rows (50 by default).
- With `groupBy` a row is `{key, count}`, largest first (a campaign row adds `id`). Without it `workflow_runs` and `replies` give the newest ones, and the others one totals row: `sends` (`sent`, `delivered`, `bounced`, `contacted`), `opens` (`opens`, `uniqueOpens`), `clicks` (human clicks), `meetings` (`booked`, `held`).
- `campaigns` gives one row per campaign with activity in the window, most sent first: `campaignId`, `campaignName`, `status`, `sent`, `delivered`, `bounced`, `uniqueOpens`, `clicks`, `replies`, `interested`, `meetings`, `replyRate`, `positiveReplyRate`, `bounceRate`. A rate is a fraction (0.042), null when nothing was contacted.
- `dataset` is written in the step, never a reference. A filter written beside `filters` instead of inside it is not read.
- Saving checks the names: `invalid_input` for a wrong `dataset`, `unknown_group_by`, `unknown_filter`. A `groupBy` that is a reference, or a computed `filters`, is checked when the step runs (there a wrong dataset is `unknown_dataset`).
- **Opens are estimates** (Apple Mail and some scanners open every message they receive), in `opens` and in `campaigns`.
- `held` is null, never 0, where the workspace does not track held meetings.
- `sends`, and `sent`, `delivered` and `bounced` in `campaigns`, count email. For LinkedIn invites and messages filter `sends` on `channel` `linkedin`, or group it by `channel` for both. `replies` and `interested` in `campaigns` include LinkedIn replies.
- Every dataset but `workflow_runs` needs the Campaigns view of whoever tests or publishes the workflow (403 `permission_denied` otherwise). A workflow already on keeps running.

`team.pick_member@1` picks one active member:

```json
{ "id": "owner", "type": "team.pick_member@1", "with": { "strategy": "round_robin", "roles": ["editor"], "key": "inbound" } }
```

- `strategy` is `round_robin`, `least_loaded` (fewest picks in the last 7 days) or `random`.
- It picks from `members` (ids) and `roles` (`admin`, `editor`, `member`, `client`, `network_member`), up to 50 candidates; with neither, from every member who can edit workflows.
- `prefer` is a member id or a reference such as `{{lead.ownerMemberId}}`: when that person is an active member who fits `members` and `roles` (with neither, who can edit workflows), the step returns them, Kenso staff included, and spends no turn; otherwise it picks as if `prefer` were left out.
- Steps of one workflow with the same `key` share one rotation.
- `ifNone` says what happens when there is nobody to pick: `wait` (the default) holds the run in Needs attention and tries again until there is, whatever `onFailure` says; `fail` fails the step, so with `"onFailure": "continue"` the run goes on and `{{owner.memberId}}` is empty.
- The output is `memberId`, `name` and `email`.

`notify.email@1` emails workspace members, never a lead:

```json
{ "id": "tell_owner", "type": "notify.email@1", "with": { "to": ["{{owner.memberId}}"], "subject": "New inbound lead: {{trigger.fields.company_name}}", "body": "Fit score {{qualify.score}}. Reply within a day." } }
```

- `to` is a member id, `owner` (who published the workflow), or a list of up to 20. `subject` is up to 200 characters and `body` up to 10,000 of plain text. A test run simulates it.
- A workspace sends up to 5,000 workflow emails a day on most plans, one per recipient, approval emails included: a step past the limit mails nobody and waits for the limit to reset.

At publish, a member id written in either step that is not an active member is `unknown_member`.

## Owners

`record.set_owner@1` makes a workspace member the owner of the run's lead, person or account, or of a deal:

```json
{ "id": "assign", "type": "record.set_owner@1", "with": { "memberId": "{{owner.memberId}}", "record": "lead", "ifSet": "keep", "cascade": true } }
```

- `memberId` is an active member of this workspace, written as an id or a reference (`owner_not_member`, or `unknown_member` at publish for an id written in the step).
- `record` is `lead`, `person`, `account` or `deal` (with `dealId`); left out, the run's own record. On a lead run, `person` is the lead's person and `account` the lead's account; on a person run, `account` is the person's account. A record the run does not have is `unknown_owner_record` at publish and `owner_record_missing` when it runs.
- `ifSet` is `replace` (the default: set it whoever owns it now, a person included) or `keep` (leave a record that has an owner as it is).
- `cascade` on a lead also makes the member the owner of the lead's person and account, each only when it has no owner yet. A lead that `keep` leaves with another owner cascades nothing.
- `campaign.promote@1` gives a company with no owner its owner itself: the owner of the lead or person when they are an active Admin or Editor, else the next Admin or Editor in turn. A `cascade` after the promote finds the company owned and leaves it, so to keep a lead and its company with one person, give the lead its owner before the promote. To move the company afterwards, use `"record": "account"` with `"ifSet": "replace"`. A separate workflow that routes leads on the same reply can finish after the promote: the lead then gets its pick and the company keeps the promote's.
- The output is `ownerMemberId`, `previousOwnerMemberId` and `changed`.
- The step is free, and a test run simulates it.

A save to `account.ownerMemberId` or `person.ownerMemberId` leaves an owner a person set by hand alone, but a save to `lead.ownerMemberId` always replaces the lead's owner, since a lead does not record who set it: to leave a lead's owner alone, use this step with `"ifSet": "keep"`.

## Runs at once

`limits.maxConcurrentRuns` (1 to 100) caps how many runs of the workflow go at the same time, and `limits.concurrencyScope` says what it counts: `workflow` (the default) or `record` (each lead, person or account on its own).

```json
{ "limits": { "creditsPerMonth": 1, "creditsPerRun": 0.1, "runsPerDay": 500, "atLimit": "ask", "maxConcurrentRuns": 1, "concurrencyScope": "record" } }
```

Set it only when the goal needs it, for example one run per lead at a time so two replies cannot pick two owners. A run past the cap waits its turn before its first step (its reads show `hold` with `reason` `concurrency`) and starts when another run ends or parks on a wait. Test runs are not counted. Out of range is `invalid_concurrency`.

## Try one step

`workflows(operation="workflow-step-tests-create", client_id=..., type="logic.formula@1", with_={"outputs": {"domain": "emailDomain({{trigger.email}})"}}, scope={"trigger": {"email": "ada@example.com"}})`

It runs one step by itself, with no workflow and no run: use it to check one formula or one outside call before testing the whole workflow. The step's input goes in `with_` (with the underscore). The answer's `status` says how far it went: `evaluated` (a formula, filter or branch, computed for real), `simulated` (nothing left Kenso, and `wouldSend` shows what would have), `sample` (the step type's sample output, not yours) or `invalid` (the input does not fit, or a feature the step needs is off: read `issues`, each with a `path` and a `fix`).

A step test loads no record (`record_not_supported`): put the record's sample values in `scope` (`{"person": {"firstName": "Ana"}}`).

## Saved test cases

A test case is a named test request of one workflow and what its run must end with. Saving one runs nothing:

`workflow_data(operation="workflow-test-cases-create", client_id=..., workflow_id=12, name="interested reply", request={"record": {"type": "lead", "id": 4411}}, expect={"status": "succeeded", "assertions": [{"formula": "{{steps.assign.changed}} == true", "label": "the lead got an owner"}]})`

- `request` takes `record`, `inputs`, `trigger` (a trigger payload) and `pinnedOutputs`, as a workflow test does. Left out, the case tests the newest record.
- `expect` is `status` (`succeeded`, the default, or `failed`), an optional `reason` (`filtered`) and up to 20 `assertions`, each a formula that must be true against the finished run. It reads `{{outputs.<name>}}`, `{{steps.<id>.<path>}}`, `{{trigger.<path>}}`, `{{run.status}}` and `{{run.reason}}`. Compare with `==`, and write function names in lower case (`lower(...)`).
- `from_run_id` copies the request from a run of this workflow, test or live, with each succeeded step's output pinned. A table step of a test run is never pinned: it runs again in each test of the case, as the person who runs it.

A workflow holds up to 50 cases with unique names. Run them with `workflow_data(operation="workflow-test-case-runs-create", client_id=..., workflow_id=12)`: all of them, or `test_case_ids`, up to 20 a call. It returns `passed`, `failed` and `running` counts and one result per case with its `failures`. Each case is a test run: a passing one counts as the draft's test pass for publish, and its charges are a test's.

`workflow-test-cases-list`, `-get`, `-update` and `-delete` manage them.

## Assumptions, titles, summary, changes

- **Assumptions.** When you had to guess, say so in the draft: `plain.assumptions` is a list of `{id, text, stepIds, status, why}` with the status `open` or `confirmed`, up to 50 entries of up to 300 characters. Ask the person about each open one, then save the draft with `status: "confirmed"`. An id is never reused: give a new one the next `a<n>` past both the highest id in the list and `plain.assumptionsIssued` (the highest number the workflow has given; leave it as it is). An id used twice is the error `plain_assumption_duplicate_id`, which publish refuses. Warnings: `plain_assumption_unknown_step`, `plain_assumption_invalid_status`.
- **Titles.** With the feature on, a save rewrites the title of a filter, branch, wait, for each, approval, report, pick member, email or table step from its settings, and `plain.when.summary` from the trigger. Set `titlePinned` on a step to keep your own title.
- **Changes.** `workflows(operation="versions-diff", client_id=..., workflow_id=12, number=3)` also returns `changes`, each changed value as `{path, before, after}` with steps named by id.
- **Summary.** `workflows(operation="workflow-summaries-get", client_id=..., workflow_id=12)` is the workflow in plain words. Read it to the person instead of the JSON, and say "turn on", never "publish".

- `status` is `draft`, `off`, `problem`, `needs_you` or `working`. `needs` is what a person must do, `problems` what is broken, and `outcome` the last 7 days. `allSteps` has every step, where `does` stops at six lines.
- A need's `action` of kind `ask_ken` carries `prompt`, a sentence the person could send you: on a `setup_missing` need for a table or a saved connection the workspace lacks, create the table or save the connection.
- Do not turn on an off workflow that has a refusal need (`approval_required`, `voice_notes_off`, `voice_note_channel_mismatch`, `imessage_line_required`, `plan_required`, `linkedin_limit` or `publish_blocked`): do what its action says first. `draft_unpublished` has no action while turning the workflow on would be refused (an error, a refusal need, or no test passed on the draft yet), and its `detail` says what to do first.
