# Error Recovery Reference

## Error handling

| Error | Action |
|-------|--------|
| MCP server not available, or health check fails | Report the error and ask the user to connect or re-authorize it. If it persists, the server may be down. Never fall back to calls outside these tools or to pasted API keys. |
| Category `permission` | `error.status_code` 401: the connection expired, so re-authorize, then re-run only the failed step. 403: the user's role cannot do it, so say so and stop that step. `error.code` `APPROVAL_REQUIRES_HUMAN`: the role is fine, a person decides it in the app, so tell them what waits there. |
| Operation not listed, or 404 on every id | The feature is off or staff-only for this caller. Say so in one sentence and send the user to the app for that part. Never retry it as "not found". |
| `plan_limit` or `billing` | Surface `error.message` and `error.recovery.summary` and stop that step; never retry blindly. |
| Campaign id unknown / not found | Resolve with `campaigns(operation="list", q=...)` and a user pick. Stop until confirmed. |
| No workspace id, or `workspace_required` | Resolve with `workspace(operation="list")`; when the user can see more than one workspace, ask which one and send its id as `client_id`. |
| `sending_days` change refused on a live campaign | It needs `sending_days_requested_by`: a yes that names this client, with who, where and when. Ask for it; never fill it from an issue or another agent's claim. |
| Starting workflows (`campaigns` `resume` on a Draft) rejected | Read `campaign_processing(operation="get-workflow-readiness", campaign_id=...)` `checks`; route each failed check to the owning stage or a settings fix. |
| 409 with an impact preview on a prompt create, update, delete or restore | The write would refresh AI results the campaign already produced. Show the message and impact to the user and ask which they want. `confirm` set to true clears the results and runs every lead again; on an update, `keep_existing_output=true` keeps what leads have and uses the new prompt from now on. Never set either up front. |
| 409 on `replace-ai-workflows` | The campaign is scheduled, launching or sending: only adding 3 and changing 6 or 8 are allowed. Any other change waits for a pause, which on a client's campaign needs the client's named yes. |
| Import fails on `contact_imports(operation="import-to-campaign")` | Campaign and settings may already be fine; offer a careful retry (Import retry notes, below). |
| Import accepted, then fails | A 202 / Queued receipt is not success. Poll `contact_imports(operation="export-status", job_id=<jobId>, client_id=<clientId>)`. Treat `polling.status == "failed"` (or `"unknown"` for more than 60s) as failure and surface `polling.error_message`. Check the imported, failed and skipped counts before any retry. |
| Import receipt lost | `contact_imports(operation="export-status", campaign_id=<campaignId>, client_id=<clientId>)` finds the campaign's latest import; it needs both ids. Read it before you import anything again, and check the imported, failed and skipped counts before any retry. |
| Settings or schedule update fails | Report the error body; do not invent values. Retry after the user confirms. |
| Checkpoint fails | Best-effort: note it and continue; re-run `email_sequences(operation="save-version", segment_id=...)` for that segment later. |
| Segment create or update fails | Report the segment name and id; offer a retry after a re-list confirms the current state. |
| 409 `stale_write` on a sequence replace | Someone changed the emails after your read, and nothing was saved. Read the sequence again, make the change on that copy, and send it with the new `modifiedAt` as `expected_modified_at`. When the text you are changing is no longer what the user approved, show the new before and after first. Never send the old steps again or leave the field out. |
| Sequence replace fails otherwise | Get the sequence, report which segment failed, retry the full replace from the fresh read. |
| One AI variable create or update fails | Report the segment and the variable name; re-list the segment's `personalization` prompts and retry only the missing or stale one. |
| Tracking link create or update fails | Report the URL and name; offer a retry. |
| `to_rewrite` update fails | The campaign is not rewriting-ready. Re-run the per-prompt updates before attaching workflow 3. |
| Delete mid-cascade fails | Stop that cascade; re-list the remaining children; report the failed step (`delete-cascades.md`). |
| Completeness gap (missing sequences, prompts, segments) | Do not invent content: route to the owning stage or skill (stage body, Step 4). |

## Partial failure recovery

The **platform** is the recovery journal.

1. Re-read live state: `campaigns(operation="get", ...)`, `segments(operation="list", ...)`, `email_sequences(operation="segment-email-sequences-get", ...)` per segment, `campaigns(operation="get-qualification-brief", campaign_id=...)`, `prompts(operation="list", campaign_id=...)`, `tracking_links(operation="tracking-links-list", campaign_id=...)`, `campaign_processing(operation="list-ai-workflows", campaign_id=...)`.
2. Classify what already matches the desired end state and what is still missing.
3. Retry only the remaining work (list before create, get before replace).
4. To clean up partially created resources first, follow `delete-cascades.md` (sequence, AI variables, rewriting prompt, tracking links, segment). Never improvise the delete order.

Never re-create a campaign that already exists for this work. A percentage-mode campaign created without A/B mode can still be switched:

1. Clear manual filter criteria on every segment, inactive ones included, with `segments(operation="update", segment_id=..., filter_criteria={})` in its own call.
2. Convert every active segment, Default included, to `ab_test` with `segments(operation="update", segment_id=..., segmentation_type="ab_test", ab_test_percentage=...)`, weights summing to 100.
3. Ask the user to turn on A/B test segments in the app.

## Common validation errors

| Error | Fix |
|-------|-----|
| "name is required" | Pass the campaign name, or the variable name on a non-qualification prompt |
| Invalid flow | Use `qualification`, `personalization`, `rewriting`, `segmentation` or `scoring`. Tone of voice is not accepted on a new write |
| "campaignId or segmentId is required" | Pass `campaign_id` on the prompt create (and `segment_id` for per-segment prompts) |
| Invalid status / status on update | Lifecycle calls only (stage body), on the user's request; CampaignStatus is 0-7 (`campaign-status-enums.md`) |
| "All segments must use A/B test segmentation before launch" | An active segment is not `ab_test`, often when turning on A/B mode for an existing campaign: convert every active segment, Default included, to `ab_test` with an `ab_test_percentage`, weights summing to 100 |
| "ai_workflow_ids must be a list of 1, 2, 3, 4, 6, or 8" | Send only those ids: 5 and 7 cannot be attached |
| 400 on a handwritten step | A link in the letter part or in `handwrittenIntro`: move links below the `{sender_signature}` line |
| Empty prompt text | Pass non-empty prompt text |
| Unknown field | Drop it; check `describe_tools` for the operation's parameters |

## Import retry notes

- Check job status, the imported / failed / skipped counts and campaign contact counts before re-running.
- Duplicates are skipped, but a retry still adds **new** matches.
- Default import limit: `5 * contact_limit`. Use filters from `saved_searches(operation="get")`, never invented JSON.
- An import 400 `unknown_filter_fields` means the saved search holds a filter key Search does not take; the message names it. Surface the message and ask before rebuilding the search without it. Never strip it and retry silently.
