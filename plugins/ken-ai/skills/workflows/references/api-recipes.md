# API recipes: Apollo, Instantly, Smartlead, Attio, Close

Part of the `workflows` skill. Each recipe is a connection and an `http.request@1` step, for a workspace with the `workflows_power` feature. `power-features.md` has the rules for connections, `query`, `neverError` and `pagination`, and the ready-made app calls: use one of those when it does the job.

## The pattern

1. **Connect once per workspace.** These five are in Kenso's integration catalog, so the person makes the connection on Kenso's New connection screen, which takes the key as the app shows it. Give them the steps in the app's `connection.setupByType` from `workflow_connections(operation="workflow-integrations-list")`, for the type in its recipe. Do not make a key connection for them with `workflow-connections-create`: its `setupUrl` page keeps what is pasted as is, which an app such as Close cannot read.
2. **Keys stay out of the chat.** Never ask for a key in the chat, and never pass one to a tool, one the person already pasted included: no tool here takes a key.
3. **Check it before you write the step,** on a path the tool answers with a plain GET: `workflow_connections(operation="workflow-connections-test", client_id=..., connection_name="smartlead", path="/api/v1/campaigns/")`.
4. **Write the step** with `connection` and a path. The recipes name the connection after the app: use the name the person gave it (`workflow_connections(operation="workflow-connections-list", ...)`). Try that one step with `workflows(operation="workflow-step-tests-create", ...)`: it is simulated, and `wouldSend` shows the call with the secret hidden.
5. **Test the whole workflow, then publish.** Publishing a step with a connection needs the Integrations permission.

Each tool changes its API on its own calendar. When a call answers 404 or 422, read the tool's API reference and correct the path or the body: the pattern stays the same.

Ids that differ per workspace (a campaign in the other tool, a list) belong in a workspace variable, read as `{{vars.NAME}}`.

To send a record to another tool only once, save it in a table first and send only when the row is new:

```json
{ "id": "mark_sent", "type": "table.upsert@1", "with": { "table": "synced_leads", "row": { "email": "{{lead.email}}", "tool": "instantly" } } }
```

Put `"when": "{{mark_sent.created}} == true"` on the step that sends, after `mark_sent`. Do not look the record up with `table.find@1` and send when nothing is found: a live run reads only the rows its publisher can read, so a find misses a row that a run the publisher can't open saved (its output then has `hiddenRows`), and the record would be sent again. The upsert fails on such a key with `table_holds_hidden_rows`, and nothing is sent.

## Apollo

A `header` connection: the key goes in `X-Api-Key`, on `https://api.apollo.io`.

Enrich a person by email. The email goes in the query, not in a body:

```json
{ "id": "apollo_match", "type": "http.request@1", "with": { "connection": "apollo", "url": "/api/v1/people/match", "method": "POST", "query": { "email": "{{person.email}}" }, "neverError": true } }
```

Read the match from `{{apollo_match.json.person}}`, and guard the next step with `{{apollo_match.ok}}`. Create a contact:

```json
{ "id": "apollo_contact", "type": "http.request@1", "with": { "connection": "apollo", "url": "/api/v1/contacts", "method": "POST", "body": { "first_name": "{{person.firstName}}", "last_name": "{{person.lastName}}", "email": "{{person.email}}", "organization_name": "{{account.name}}" } } }
```

## Instantly

A `bearer` connection on `https://api.instantly.ai` (API v2).

Add a lead to one of its campaigns (`campaign` is Instantly's campaign id, a UUID):

```json
{ "id": "to_instantly", "type": "http.request@1", "with": { "connection": "instantly", "url": "/api/v2/leads", "method": "POST", "body": { "campaign": "{{vars.INSTANTLY_CAMPAIGN}}", "email": "{{lead.email}}", "first_name": "{{lead.firstName}}", "last_name": "{{lead.lastName}}", "company_name": "{{lead.companyName}}" } } }
```

List its campaigns, every page. The answer holds the list in `items` and the next cursor in `next_starting_after`:

```json
{ "id": "instantly_campaigns", "type": "http.request@1", "with": { "connection": "instantly", "url": "/api/v2/campaigns", "method": "GET", "query": { "limit": "100" }, "pagination": { "mode": "cursor", "itemsPath": "items", "cursorPath": "next_starting_after", "cursorParam": "starting_after", "maxPages": 5 } } }
```

## Smartlead

A `query` connection: the key goes in the query parameter `api_key`, on `https://server.smartlead.ai`.

Add leads to a campaign. The campaign id is part of the path, and `lead_list` takes up to 400 leads a call:

```json
{ "id": "to_smartlead", "type": "http.request@1", "with": { "connection": "smartlead", "url": "/api/v1/campaigns/{{vars.SMARTLEAD_CAMPAIGN}}/leads", "method": "POST", "body": { "lead_list": [{ "email": "{{lead.email}}", "first_name": "{{lead.firstName}}", "last_name": "{{lead.lastName}}", "company_name": "{{lead.companyName}}" }] } } }
```

## Attio

A `bearer` connection on `https://api.attio.com`.

Create the person, or update them when the email is already there. The `matching_attribute` says which attribute decides that:

```json
{ "id": "to_attio", "type": "http.request@1", "with": { "connection": "attio", "url": "/v2/objects/people/records", "method": "PUT", "query": { "matching_attribute": "email_addresses" }, "body": { "data": { "values": { "email_addresses": ["{{person.email}}"] } } } } }
```

## Close

A `header` connection on `Authorization`. Walk the person through Close's `connection.setupByType.header` steps, which end with pasting the plain key on the New connection screen: Kenso builds the HTTP Basic value from it, so never ask them to encode the key or paste it in the chat.

Create a lead with one contact (the path ends with a slash):

```json
{ "id": "to_close", "type": "http.request@1", "with": { "connection": "close", "url": "/api/v1/lead/", "method": "POST", "body": { "name": "{{lead.companyName}}", "contacts": [{ "name": "{{lead.fullName}}", "emails": [{ "email": "{{lead.email}}", "type": "office" }] }] } } }
```

List leads, every page. Close pages with `_skip` and `_limit` and holds the list in `data`:

```json
{ "id": "close_leads", "type": "http.request@1", "with": { "connection": "close", "url": "/api/v1/lead/", "method": "GET", "pagination": { "mode": "offset", "offsetParam": "_skip", "limitParam": "_limit", "pageSize": 100, "itemsPath": "data", "maxPages": 5 } } }
```
