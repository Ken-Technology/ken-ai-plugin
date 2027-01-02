# Runs: start, watch and recover

Part of the `workflows` skill: a live workflow's runs. `SKILL.md` builds the workflow and takes it live.

## Run on records: result statuses

| `status` in `results` | Meaning |
|---|---|
| `started` | a run started; `runId` is it |
| `not_live` | the workflow stopped being live during the call: nothing started, so tell the user |
| `deduplicated` | an existing run already covers this record; `runId` is that run |
| `over_limit` | the run was created but parked over a limit; restart it later (Watch and recover) |
| `not_found` | nothing started: the workflow was not found, or the record is one you cannot reach (an account or person outside your account access, a place this workspace never saw) |
| `failed` | the start failed; try again |

Other missing records are not caught up front: their run fails, and its trace says `record not found`.

## Watch and recover

List runs: `workflow_runs(operation="list", client_id=..., workflow_id=12, status="failed,needs_attention", is_test=False, created_after="2026-10-01T00:00:00Z")`. Filters: `workflow_id`, `status` (comma-separated, any of them), `record_type`, `record_id`, `is_test`, `created_after`, `created_before`. Newest first; pass `pagination.nextCursor` back as `cursor`.

Read one run: `workflow_runs(operation="get", client_id=..., run_id=5531)`. The trace has every step with its `status`, `input`, `output`, `errorClass`, `errorMessage`, credits and `attempts`. `errorClass` is `temporary` (retried with backoff on its own), `permanent` (failed now), `setup` (missing app, secret or permission: the run waits in Needs attention) or `budget` (credits or limits: the workflow's `atLimit` decides).

| Run `status` | Meaning | Do |
|---|---|---|
| `queued`, `running` | waiting for a worker, or a step is running | wait. While the workspace's `workflows_runtime` flag is off, live runs never leave `queued`: tell the user |
| `waiting` | on a wait step, an event, or a send waiting for approval | see A send step that waits |
| `needs_attention` | parked by a setup problem, or a limit with `atLimit: "ask"` | fix the cause, say what the retry costs (Failed runs, step 4), then `retry`; or `skip-step`, or `set-step-output` |
| `failed` | a step failed for good | `restart`, or skip the failed step |
| `cancelled` | someone cancelled it | `replay` for a fresh run |
| `over_limit` | over the hourly cap on runs an event trigger may start for one workflow (Kenso sets it; it is not in the definition) | `restart` once under the limit (409 `Workflow is still over its event limit; try again later.` until then) |

Each action is `workflow_runs(operation="retry", client_id=..., run_id=5531)` with its own operation and fields:

| Operation | Fields it adds | What it does |
|---|---|---|
| `retry` | | releases a parked step, or one waiting on a backoff, right away, and charges that step when it runs. Returns `stepsReleased` and the new `status` |
| `restart` | | re-runs only the failed steps in place and keeps the paid outputs, on a `failed`, `needs_attention` or `over_limit` run |
| `replay` | `from_node_id="research"` | a fresh run linked to the old one, on the same version, from that step (from the start without `from_node_id`). Any run status |
| `cancel` | | stops a run that is not finished |
| `skip-step` | `node_id="email"` | the run goes on with that top-level step as `failed_safely` |
| `set-step-output` | `node_id="qualify", output={"score": 80}` | the run goes on with your output for that top-level step; it runs no Save to field |

- **Many runs,** once the user said yes to the run count and the cost (Failed runs, step 4): `workflow_runs(operation="bulk", client_id=..., action="restart", workflow_id=12, status="failed")`, or `run_ids=[5531, 5532]` instead of the filter. `action` is `cancel`, `restart`, `retry` or `skip` (with `node_id`), and each result has its own `status`. A filter stops at the newest 1,000 runs with `truncated: true`: call again with the same filter and `cursor=<nextCursor>` until it is false.
- **The failing step:** `workflow_runs(operation="step-overview", client_id=..., workflow_id=12)` counts each step's statuses over the last 30 days (or `created_after` / `created_before`), with average duration, credits and the last error.

## A send step that waits

A send step whose text is written (an email `body`, or `text` on another channel) creates a touch that waits for approval in Today. On `"auto"`, Ken approves a LinkedIn, WhatsApp or iMessage touch itself once its text is final and passed review (`references/test-and-publish.md`, The publish gate, has the exceptions). Without text, the touch is planned and stays out of Today until Ken's writer drafts it (workspaces with the `accounts_writer` flag) or a person writes it on the account. The run stays `waiting` meanwhile.

- **Approved:** it sends where sending is on for the workspace, and the step succeeds with status `sent`. A sent message costs one send credit. `send.sms@1`, and a `send.text@1` text that went by SMS, cost the text message price for each part of the text instead (`billing(operation="credit-rate-card-get")` has it).
- **Skipped or deleted by a person:** the step ends with status `skipped` or `deleted` and charges nothing.
- **Failed to send:** the touch stays in Today for a retry, and the step keeps waiting. `send.imessage@1`, `send.text@1` and `send.sms@1` instead end and succeed when the touch is sent, skipped, deleted or failed: branch on the step's `status` and `reason`.
- **No send in 14 days:** the step fails with `wait timed out: touch.sent` and charges nothing.
- **Refused by the workspace's Contact limits:** no touch is created. The step succeeds at once with status `skipped`, `reason` `contact_limit`, the `rule` and `nextAllowedAt`; it charges nothing and the run goes on.
- **Refused only by the send window's day rule** (`send_window`; `agent_send_window` on a run from before it was renamed): the touch is created for the window's start (Monday to Friday at 08:00 America/New_York by default) on the next allowed day, at most a week out. The output's `deferredUntil` says when, and the 14 days count from then. Refused again at that time, the step skips as above.

## Outcome codes

These codes start a failed step's `errorMessage`. The step fails as `permanent` and Kenso never runs it again on its own: the first three because running it twice could act twice, `draft_changed` because the run no longer tests one draft.

| Code | Meaning | Do |
|---|---|---|
| `unknown_outcome` | an earlier attempt started and never finished, on a step that is not safe to run twice (a send, or an `http.request` that is not a GET or HEAD) | check the target (the API, Slack, the CRM, Today). If it acted, skip the step or set its output; if not, restart the run |
| `crm_unknown_outcome` | the CRM did not confirm a deal `crm.create_opportunity@1` sent, so the deal may exist | check the CRM. If the deal is there, set the step's output to the deal's id or skip it; if not, restart the run |
| `code_unknown_outcome` | a `code.run@1` record may have run, so its calls to your hosts may have gone out | check what the code calls, then skip the step or restart the run |
| `page_check_unknown_outcome` | the answer to a `web.page_change@1` check was lost after the page may have been read, so a second check could say unchanged and hide a change | look at the page, then restart the run |
| `draft_changed` | the draft was saved while a test run (or a replay of one) ran | read the workflow again and test the current draft. Do not edit the draft while a test runs |

## Failed runs, in one pass

When the user asks why a workflow fails, or for a daily check:

1. `step-overview`: which step fails, how often, and its last error.
2. `list` with `status="failed,needs_attention", is_test=False`, then `get` one run per failing step for its `errorClass` and `errorMessage`.
3. Group the runs by `errorClass` and fix each group's cause before you recover anything:

| `errorClass` | Cause | Do |
|---|---|---|
| `setup` | a missing app, secret or permission; the run waits in Needs attention | the user fixes it in Settings, then `retry` the runs (`bulk` with `action="retry"` for many) |
| `budget` | a credit or spend limit; the workflow's `atLimit` decided pause, ask or hold | raise the limit on the user's yes (`SKILL.md`, Publish), or wait for it to reset, then `retry` |
| `temporary` | a provider error Kenso retries with backoff by itself | wait; `retry` only to skip the backoff |
| `permanent` | bad input on the record, or a definition bug | a bad record: skip the step or set its output. A definition bug: fix the draft, test and publish (`SKILL.md`), then start new runs. `restart` and `replay` keep the run's version, so they repeat the bug |

4. Say what the recovery costs before you start it: `restart` charges again only the steps it re-runs and keeps the paid outputs, `replay` charges every step from `from_node_id` on (every step without it), `retry` charges the released step when it runs, and the steps after it charge as the run goes on. Skip and set-output charge nothing themselves. For a bulk action, give the run count and an upper bound from `workflows(operation="estimate-create", client_id=..., workflow_id=12, records=40)`, and wait for a yes.
5. Report per group: how many runs, the cause in plain words, what you did, and what still waits on the user.
