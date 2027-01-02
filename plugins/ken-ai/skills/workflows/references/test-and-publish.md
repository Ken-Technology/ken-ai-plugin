# Validate, test and publish: issue codes, test controls and refusals

Part of the `workflows` skill. `SKILL.md` has each call and what makes its step done; this file is for when a call answers something else.

## Validate issues

Each issue has a `path` (such as `$.steps[2].with.prompt`), a `code` and a `fix`. `fix` is the instruction to follow: apply it, save the draft, validate again. `valid` is true when no issue has severity `error`; warnings never block, but read them.

| `code` | Fix |
|---|---|
| `limits_required` | Add `limits` with `creditsPerMonth`, `creditsPerRun`, `runsPerDay` and `atLimit`. Publish mode. |
| `missing_secret` | Ask the user to add it in Kenso under Settings > Integrations > Secrets and tell you only its name (`references/plain-steps.md`, Secrets). Never ask for a value or put one in a definition: a value pasted here stays in the chat. `workflow_connections(operation="workflow-secrets-list", client_id=...)` lists the names that exist. |
| `secret_header_only` | A step other than `code.run@1` names a header-only secret. Use a plain secret there. A secret stays header-only until the user deletes it and creates it again without the mark. |
| `secret_host_not_listed` | A `code.run@1` step names a header-only secret whose host is not in its `allowedHosts`. Add the host `fix` names. |
| `secret_header_conflict` | Two header-only secrets of one `code.run@1` step set the same header on the same host. Keep one of them in `secrets`. |
| `too_many_hosts` | A `code.run@1` step's `allowedHosts` plus the hosts its wildcards cover for header-only secrets pass 20. Replace the wildcard with the exact host, or remove a host. |
| `app_not_connected` | The user connects Slack (for `slack.message@1`) or a CRM (for `crm.*` steps) under Settings > Integrations, or removes the step. `workflows(operation="workflow-slack-connection-get", client_id=...)` checks Slack; the CRM connection is on Settings > Integrations > CRM. |
| `feature_disabled` | The step needs a flag that is off for this workspace: remove the step, or ask Kenso to turn the flag on. |
| `unknown_reference` | A reference names a step, root or output field that does not exist. Use the step's `exampleOutput` from `workflows(operation="step-types-get", client_id=..., type="ai.qualify@1")`. |
| `unknown_record_field` | A warning, so it still publishes, but the reference renders empty: the record has no such field (`account.domain`). Use the field `fix` names (`account.primaryDomain`, `lead.companyDomain`); `references/definition-format.md` lists each record's fields. |
| `unknown_step_type` | Use the type `fix` suggests, or find one with `workflows(operation="step-types-list", client_id=...)`. |
| `invalid_formula` | A `when` or formula does not parse or check. The message starts with the formula's own code (`syntax_error`, `unknown_function`, `type_mismatch`). |
| `approval_required` | Comes only from publish: a step is on `"auto"` in a workspace that may not send it automatically (The publish gate). Set `approval` to `"required"`. |
| Parser codes: `invalid_json`, `invalid_type`, `missing_property`, `unsupported_format`, `invalid_name`, `missing_trigger`, `invalid_step_type`, `no_steps`, `invalid_id`, `reserved_id`, `invalid_on_failure`, `unknown_property` (a warning) | The definition's shape is wrong at `path`: fix it as `fix` says. `references/definition-format.md` lists every other code. |

## What a test run does

While the workspace's `workflows_runtime` flag is off, a test answers 404 `Workflow runs are not enabled for this workspace (workflows_runtime is off).` and starts nothing: stop and tell the user that Kenso has to turn workflow runs on. What a step does in a test depends on its type's `test` field (`workflows(operation="step-types-get", ...)`):

| `test` | In a test run |
|---|---|
| `simulate` or `sample` | returns the type's fixed example output, calls nothing and costs nothing. The output is the same on every test, not built from the record: `send.email@1` returns `touchId` 48213, `campaign.promote@1` returns `accountId` 1042. To check what the step would have done, read its rendered `input` in the run's steps. Every send is simulated: a test never sends. |
| `live` | runs for real and is charged: AI and data steps, `campaign.protect@1`, `campaign.sequence@1`, the segment steps (`campaign.segment@1`, and the older `campaign.manual_segments@1` and `campaign.ai_segments@1`) and the A/B test step. `code.run@1` runs its code for real too (free in credits), except a code step with `allowedHosts`, which is simulated (output `{}`) unless `live_steps` names it, since its code can call outside Kenso. Without the `workflows_code` feature, a test of a draft with a code step answers `feature_disabled` unless you pin that step's output. For any other type, read its `test` field. |

**Trigger values.** What steps read as `trigger.<field>` comes from the record under test, for the fields the trigger declares: a lead gives `leadId`, `campaignId`, `campaignSegmentId` and `createdAt`, an account `accountId` and `stage`, a person `personId` and its first account link. A field the record cannot supply, such as a signal's `signal`, `payload` and `occurredAt`, keeps the trigger type's example value, and the result's `exampleFields` lists those names: steps that read them ran on made-up values.

**Table rows.** A test's table steps read as the person who started it: they skip a row of a workflow run that person can't open. When a table holds such a row, the step's output says so in `hiddenRows` ("This table holds rows of workflow runs you can't open. This test did not read them."): tell the person, and do not read a short `rows` or a low `count` as the table's whole content. A live run reads as the person who publishes the workflow, in the same way, whatever their role: it may read fewer rows than the test, or more. The publish answer warns once (`tables_read_as_publisher`) when a table it uses holds rows the publisher can't read ("Live runs of this workflow read and change only the table rows you can read. When a step saves a row whose key a row you can't read already has, that step fails and nothing is saved.") and when somebody else saved the draft last, and `tablesReadAs` on the workflow names the publisher. When a live run must read rows its publisher can't, someone who can open the runs that saved them publishes the workflow. A table step's output in a test run is shown only to the person who started the test, on a sign-in of theirs that opens at least what the test started with. For anyone else, and for that person on a key held to less, the output is `{"hiddenRows": "..."}` alone (status, times and error stay), and a replay from a later step runs that step again as you. The rows travel: a step that took what a table step read (it names the table step, or a step that took from it; the steps of a for-each over its rows) is shown the same way, with its error message hidden too, in a test run and in a live run, and a test case made from the run pins none of them. In a live run a table step is shown whole only to the publisher and to the person whose request started the run, each on a sign-in that opens at least what the publish or the start did: an admin or the version's author reads the note like anyone else, whatever the table holds now. A step that ended after a `table.upsert@1` or `table.delete@1` began counts as one that took a row. A step that took nothing from a table step is shown and pinned as ever. Say that the rows are not the reader's to read; do not report such a step as empty.

**Pins.** To force a branch, pin a step's output, keyed by step id: `pinned_outputs={"qualify": {"score": 85}}` records that output for step `qualify` without running it, so the branch after it takes the qualified arm. A pinned step costs nothing: pin the steps you already checked while you fix the rest, and pin only what you need to steer the run. Pinned steps count as untested: when pins stand in for every action step that ran (branches, filters, formulas, waits and for-each do not count), the run can succeed but records no pass.

**Waits.** A test never waits: `logic.wait@1` goes on at once, and `logic.wait_for_event@1` goes on as if the event arrived (`timedOut` false), with no `event` payload. For the timeout path, pin the wait step: `pinned_outputs={"reengaged": {"timedOut": true}}`. When a later step reads the event (such as `reengaged.event.reason`), pin one: `{"reengaged": {"timedOut": false, "event": {"reason": "reply"}}}`.

**Live steps.** `live_steps=["notify"]` runs that step for real: a webhook, HTTP, Slack, CRM, Clay or placement test step, or a code step with `allowedHosts`. It writes to the real tool. Name a step in `live_steps` only after the user says yes to that step: a CRM or app write changes real records, a Slack step posts to the real channel, and a placement test is charged. Sends never run live in a test.

**The result.** The call waits up to `wait_seconds` (default 50, at most 50), then answers:

- `publishPassRecorded` true: the pass is recorded on this draft. `testPassed` only says the run succeeded.
- `publishPassRecorded` false: `publishPassReason` says why.
  - `all_steps_pinned`: test again with fewer pins.
  - `filtered`: a filter stopped the record before any action step ran, and `publishPassMessage` names it. Test a record that passes it.
  - `draft_changed`: the draft was saved during or after the run. Test the current draft again. Do not edit the draft while a test runs: the run fails, and so does a replay of a test run after the draft changed.
  - `published_version`: the run tested the published version.
  - `not_passed`: the run is still going or did not succeed, as below.
- `timedOut` true: the run is still going. Poll `workflow_runs(operation="get", client_id=..., run_id=5531)` until its status is `succeeded`, `failed` or `cancelled`, then call `workflow_builder(operation="test", client_id=..., workflow_id=12, run_id=5531)` to record the pass.
- The run ended `failed` or `needs_attention`: read its trace (`references/runs.md`), fix the draft, test again.

A pass belongs to the definition the run tested (`definitionId`): any edit except to the `plain` words, a rename included, means test again.

## The publish gate

The gate, in order; the first failure wins:

1. **The draft validates in publish mode.** Otherwise 400 `invalid_definition`, with each issue's code and fix. Two voice note codes come only from here:
   - `voice_notes_off`, on a send step's `voiceNote`: the workspace has only the `imessage` feature, and a note on LinkedIn, WhatsApp or Facebook needs `linkedin_voice_notes` or `whatsapp` (on Instagram, `instagram` and `linkedin_voice_notes`).
   - `voice_note_channel_mismatch`, on the note step's `channel`: a note made for `instagram` is carried by another send step.
2. **No step is on `"auto"` that this workspace may not send automatically.** Otherwise `approval_required`. `"required"` always passes, and is what you write unless the user asks for automatic sends. `"auto"` passes only when the workspace has the `workflows_auto_send` flag. Then Ken approves a `send.linkedin@1`, `send.whatsapp@1`, `send.imessage@1` or `send.text@1` touch itself once its text is final and passed review and, for WhatsApp and iMessage, its number is found and its voice note (if any) is ready. An email (a meeting reminder aside), a reply or a browser step that submits is still refused on `"auto"` unless the workspace also has `workflows_auto_send_email`, and then it goes out with no person reading it. Per step:

   | Step on `"auto"` | Publishes when the workspace has | Then |
   |---|---|---|
   | `send.linkedin@1`, `send.whatsapp@1`, `send.imessage@1`, `send.text@1` | `workflows_auto_send` | Ken approves the touch itself, as above |
   | `send.email@1`, `reply.draft_in_thread@1`, `browser.run@1` with `canSubmit: true` | `workflows_auto_send` and `workflows_auto_send_email` | the email or form goes out with no person reading it. Leave these at `"required"` |
   | `send.email@1` where every trigger is a meeting trigger (a meeting reminder) | the meeting emails feature | an email with a fixed subject and body goes to the meeting's guest by itself |
   | `send.facebook@1`, `send.instagram@1` | `workflows_auto_send` | it still waits for a person |

   On `"auto"`, an iMessage text still waits for a person when it would answer the person in a conversation, goes to a person who said no on any channel, or is a first text with a link, email address, phone number or money amount. In a conversation means an unclear reply on any channel in the last 7 days: one Kenso could not class, or any WhatsApp, Facebook or Instagram message. A reply classed as interested does not hold the text. A `send.text@1` text waits for the conversation and the no on every channel. By SMS, one Ken writes also waits, and so does every one of a workflow an agent or an API key wrote or started. By WhatsApp it also waits when the person has ever written to the workspace on WhatsApp, to any of its accounts, a disconnected one included (of an account removed from Kenso, only the chats already matched to them count); by iMessage, when they have texted the line it goes from, and as a first text with those four. A no by email, LinkedIn, iMessage, WhatsApp, Facebook or Instagram, or a request on WhatsApp to stop, that came before a `send.text@1` step ends it as `skipped` (`refused`), with no text to approve. At `"required"` a send waits in Today, and a submitting browser step's plan waits for the inbox owner. A read-only browser step never waits.
3. **A test passed on the current draft.**

An iMessage voice note goes only once the person has replied on an iMessage thread. Until then its voice note step fails at once with `recipient_must_reply` or `sms_thread`, unwritten and uncharged, and the text goes alone: branch on that step's `status`. `references/definition-format.md` (Step types, `send.imessage@1`) has every reason it can fail with.

A workflow that is off and has no draft (turned off, or a default workflow Kenso set up off) is turned back on instead: the same call puts its published version live through gates 1 and 2, with no new test and no new version.

| 409 | Do |
|---|---|
| `Workflow has no draft to publish.` | The workflow is live with no draft. To change it, save a draft first (`SKILL.md`, Change a workflow). |
| `The workflow could not be turned on with its published version. Open it, test it and publish it again.` | Its trigger no longer binds. Save a draft, test it, then publish. |
| `A test run must pass on this draft before publishing. Call POST /v1/workflows/{workflowId}/test, then publish again.` | Test this draft, then publish again. |
| `version_conflict` | Someone saved the draft during the publish. Read it again with `workflows(operation="get", ...)`, test again if it changed, and retry. |

On success the workflow is `live`, its trigger is registered, and new runs use the published version. Runs already going keep the version they started on.
