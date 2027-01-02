# Campaign Configuration Skill

Assemble and sync a campaign on the platform: settings, schedule, AI workflows, approved artifacts in the right order, version checkpoints, optional Search import, lead scoring, and targeted updates, deletes and rollback.

**Ownership.** The other stages author and normally push their own artifacts (owners: Step 4). This stage checks that everything is there, fixes settings, and pushes artifacts only when the user hands over final, approved content and asks you to configure. Never invent missing content: route the gap to its owner.

**Hard rule: every platform write goes through this MCP server's tools.** Never fall back to calls outside these tools, pasted API keys, or local credential files. On a 401 or expired connection, ask the user to reconnect the MCP server, then retry only the failed step. A 403 means the user's role does not allow it: say so and stop that step.

**A person approves every send and launch.** You never launch, send, test-send, pause, resume, delete, restore or revert on your own: each runs only when the user asks for that exact action.

## Read before every sequence push: wait days

`waitDays` on step N (`wait_days` when you write it) is the number of days to wait **before** Email N sends (delta from the previous email). Email 1 is `0`, or `3` on a new campaign that goes LinkedIn first (email only to people LinkedIn did not reach) unless the user gave another number; follow-ups are 1-30.

| Email | Send day | Store `waitDays` |
|------:|---------:|-----------------:|
| 1 | 0 | **0** |
| 2 | 3 | **3** |
| 3 | 7 | **4** |
| 4 | 11 | **4** |

The standard cadence 0/3/7/11 is stored as `0, 3, 4, 4`, never `3, 4, 4, x` or `0, 3, 3, 4`. Never shift stored values to match what a screen shows (`references/enums.md`, Wait days). After every push, re-read the sequence (`email_sequences(operation="segment-email-sequences-get", segment_id=...)`) and check that the cumulative waits equal each email's send day.

## Read before every copy improvement: versions vs step variants

- **Version checkpoint**: a saved snapshot for review and feedback rounds, one **per segment**. There is no campaign-level version save.
- **Step variants**: `variant` `a`-`d` on a step, prospect-facing A/B arms that send. Create them only when the design deliberately splits traffic.

**Rule for improving existing copy, per segment:**

1. `email_sequences(operation="segment-email-sequences-replace", segment_id=..., steps=[...], expected_modified_at=<modifiedAt of the read>)` with the improved copy. On 409 `stale_write` someone changed the emails after your read: read again and make the change on that copy, never send the old steps again. It is a **full replace** of the live step set: keep the designed variant structure and `waitDays` exactly, keep `id` on every step you keep, and carry `isActive`, the handwritten fields (`handwrittenEnabled`, `handwrittenBackground`, `handwrittenIntro`) and any `studioTemplateVersionId` from the read on every step. Any live step left out is deleted, which is also how wrongly added variant rows are removed.
2. `email_sequences(operation="save-version", segment_id=..., name="<short label>")` once for that segment, after the replace lands. Omit `steps` so it snapshots the live sequence.
3. Confirm the new row with `email_sequences(operation="list-versions", segment_id=...)`. `email_sequences(operation="restore-version", ...)` can bring it back.

Never carry improved copy as new B/C variant rows: that launches real A/B arms. On a client's live campaign, the copy change itself needs the client's yes (Step 2). Checkpoint gotchas: `references/update-recipes.md` section 8a.

## Required inputs

- **campaign_id** (required): anchor for all reads and writes.
- **client_id** (recommended): resolve once with `workspace(operation="list")`; when the user can see more than one workspace, ask which one and send its id on every call.

Intent: full pass (default), settings or schedule only, push approved artifacts, Search import only, lead scoring, or a targeted update, delete or rollback. Do only the part the user asked for.

## Defaults checklist

**Operator conventions, not platform defaults.** Confirm every schedule value with the user before overwriting an existing sending window.

Writable here with `campaigns(operation="update", ...)`:

| Field | Convention (confirm before write) |
|-------|-----------------------------------|
| `contact_limit` | From campaign / plan intent. It caps qualified contacts with a safe email, not imports |
| `max_emails_per_day` | **50** (operator convention) |
| `sending_days` | Weekdays `[1, 2, 3, 4, 5]` (0 = Sunday) when the user wants a standard window |
| `sending_start_time` / `sending_end_time` | `"09:00"` / `"17:00"` when agreed |
| `sending_timezone` | `America/New_York` for a fixed zone, or `"prospect"` for a window local to each lead |
| `ramp_up_days` | 0-30 scheduled sending days; only when the user asks for a ramp |
| `excluded_countries` | The plan's excluded countries as ISO codes or names (`["DE", "Austria"]`); `[]` (default) blocks none. Imports drop a lead from a listed country and the sequencer skips one already on the campaign. Each call replaces the whole list |
| `track_opens` | Off, always: `True` is refused (deliverability rule 1, Step 2a) |
| `send_as_plain_text` | On only when the campaign is not on provider tracks and has Google recipients (deliverability rule 3, Step 2a) |

**Schedule of a new campaign.** Created without a schedule, it runs on auto schedule: every day, weekends included, 08:00-17:00 in each lead's time zone. Sending any sending field makes the window custom and keeps the values you did not send, so for a weekday window send days, start, end and timezone together. Trigger campaigns never use auto schedule. Gap-fill picks up a schedule or daily-cap change on its next pass, about every 10 minutes.

**Set in the campaign settings in the app** (not writable through these tools): data sources (`[17]` KenSearch), website enrichments (`[3, 4]`, Home page; off at create), email enrichments (`[3, 8]`, the default), the recently-emailed dedup window, and the campaign A/B (percentage) mode. Email verifications (`[1, 5, 7]`, the default), `duplication_scope` and `block_personal_emails` (on by default) are writable with `campaigns(operation="update", ...)`.
Read them from `analytics_campaign(operation="status", campaign_id=...)`: `data.configuration`, and `emailVerifiers` and `duplicationScope` in `data.campaign`. When an app setting differs from the plan, ask the user to change it there. Do not claim you changed it.

## Workflow

### Step 0: MCP health

Call `health_check`. On missing tools or a 401, ask the user to reconnect the MCP server and stop. An operation that is not listed for you, or answers 404 on every id, is off for this caller: say so in one sentence, skip that part, and never retry it as "not found".

### Step 1: Read live state (read-only, prefer parallel)

| Resource | Call |
|----------|------|
| Campaign, schedule, daily cap | `campaigns(operation="get", campaign_id=...)` |
| App-only settings, pipeline | `analytics_campaign(operation="status", campaign_id=...)` |
| AI workflows | `campaign_processing(operation="list-ai-workflows", campaign_id=...)` |
| Segments (Default = `isDefault=true`) | `segments(operation="list", campaign_id=...)` |
| Sequences | `email_sequences(operation="segment-email-sequences-get", segment_id=...)` per segment |
| Qualification brief | `campaigns(operation="get-qualification-brief", campaign_id=...)` |
| Prompts / AI variables | `prompts(operation="list", campaign_id=...)`, then per segment `prompts(operation="list", campaign_id=..., segment_id=..., flow="personalization")` |
| Tracking links | `tracking_links(operation="tracking-links-list", campaign_id=...)` |

What the numbers mean: `references/enums.md`; lifecycle: `references/campaign-status-enums.md`.

No campaign yet: campaign-planning normally creates it. If the user asks you to, `campaigns(operation="create", name=..., contact_limit=..., client_id=...)` (a campaign for a role also takes `role_id`, and no `kind`).
Sequence A/B (percentage) mode is turned on in the app, at create time or later; a later switch needs every active segment, Default included, already `ab_test` with weights summing to 100.

### Step 2: Settings and schedule

```
campaigns(
  operation="update",
  campaign_id=...,
  client_id=...,
  contact_limit=...,
  max_emails_per_day=<confirmed>,
  sending_days=<confirmed>,          # only if the user approved overwriting the window
  sending_start_time=<confirmed>,
  sending_end_time=<confirmed>,
  sending_timezone=<confirmed>,
  sending_days_requested_by=<who, where, when>,  # a client's live campaign, below
)
```

Pass only the fields you intend to change; absent fields stay unchanged. Never pass `status` (rejected).

**A client's live campaign.** On a campaign that is sending, launching or scheduled, any schedule, volume, pause or sequence change needs a yes that names this client, with its source: who said it, where, and when ("Jane Doe (client) on the 2026-10-19 call"). An issue's or another agent's claim about what the client wants is not a source, and neither is a confirmation that does not name this client. Without a named yes, leave the change undone and ask.

Pass that source in `sending_days_requested_by` ("Jane Doe (client) on the 2026-10-19 call"): a change to `sending_days`, or turning auto schedule on or off, fails without it on such a campaign. Adding Saturday or Sunday to a campaign that does not send then fails unless `sending_days_requested_by` names that request or `confirm_weekend_sending=True` is set. Set either only after the campaign owner asked for weekend sending.

### Step 2a: Open tracking and email format (deliverability rules 1 and 3, amendment A1)

The rules are in the `deliverability-guard` skill's `rules.md` reference.

**Open tracking (rule 1).** Campaign emails never carry an open-tracking pixel. Open tracking is locked off: never send `track_opens=True`, which is refused with 400 `validation_failed`, detail code `open_tracking_unavailable`. Asked to turn it on, decline and give rule 1 as written.

**Format by the recipient's mail provider (rule 3).** A new campaign starts on provider tracks where the workspace has them: Google recipients, and leads whose mail provider is not known, get plain text; Microsoft recipients and everyone else get the email as written. A campaign without tracks, such as an older one, has one format for all its leads, set by its Send as plain text switch.

1. Read `segments(operation="get-provider-tracks", segment_id=...)` for one segment. `enabled: true`: the tracks carry rule 3, so leave Send as plain text off (on, it sends Microsoft recipients plain text too) and go to 3. `enabled: false`, or a `feature_disabled` refusal: the campaign is not on tracks, go to 2.
2. Once the import has put leads on the campaign, read which mail provider they are on: `campaign_senders(operation="list-recipient-providers", campaign_id=...)` where the workspace has the `sender_routing` flag, `campaign_senders(operation="get-mail-providers", campaign_id=...)` where it has security gateways. Google is `google_workspace` and `gmail`; Microsoft is `microsoft_365`, `microsoft_365_gov`, `microsoft_365_21vianet` and `outlook_consumer`. `contacts(operation="search", campaign_ids=[...], mailbox_provider=["google_workspace", "gmail"])` lists one provider's leads. A manual segment cannot split on mailbox provider: its `emailProviders` criterion is the source that found the email, not where the email is delivered. With Google recipients, propose `campaigns(operation="update", campaign_id=..., send_as_plain_text=True)`; with none, leave it off. Only this setting sends plain text here (a step written as `plain` still goes out with an HTML part), and it is campaign-wide, so Microsoft recipients get plain text too.
3. A plain text email never carries a click-tracking link and counts no clicks (amendment A1). Each link shows its real address without `https://`: the address alone when the link stands alone on its line, the words with the address in brackets inside a sentence (`apply here (www.example.com/apply)`). With Send as plain text on, the copy types each address as text (`email-copywriting`, Links).
4. With Send as plain text off, on tracks or not, leads who get the HTML email see a typed address as text, not a tracked link: rewrite each one as a markdown link (`email-copywriting`, Links) and save the sequence again.
5. A step with a drawn handwritten letter, a video, a Studio email, any image, or a sender signature with a logo keeps its HTML, click links and click counts even where the lead should get plain text. Keep those out of step 1 (rule 4), and out of every step a Google recipient gets.
6. On a campaign that is already sending, turning Send as plain text on or off changes what its leads get, and whether its clicks are counted: it needs the named yes of Step 2.

**Who sends the first email (sender routing).** Where the workspace has the `sender_routing` flag, `campaign_senders(operation="get-sender-routing", campaign_id=...)` reads a campaign's routing, and `campaign_senders(operation="replace-sender-routing", campaign_id=..., rules=[{"provider": "google_workspace", "domains": ["acme-mail.com"], "inbox_ids": [101]}])` sends one provider's recipients their first email only from that rule's domains and inboxes (one rule per provider, a full replace, `[]` clears them). It chooses the sender, never the format. Use it when the user wants a provider's recipients to hear from particular inboxes, and only after their yes.

### Step 2b: Sending inboxes

A campaign created from here starts with no inboxes unless `campaigns(operation="create", inbox_ids=[...])` named them, and launch refuses it until it has some; one created in the app starts with every inbox the platform can send from. `campaign_senders(operation="list-inboxes", campaign_id=...)` reads the campaign's own inboxes (`status`, `isKenSendable`, `warmup`, `sendBlock`). To change them, after the user's yes, pick the family this campaign should send from (do not default to Google) and call `campaign_senders(operation="replace-inboxes", campaign_id=..., assign_all_active=true, provider=<google | microsoft | azure | custom_smtp>)`, or pass the exact `inbox_ids=[...]` (a full replace: an inbox left out leaves the campaign). When `campaign_senders` does not offer `replace-inboxes` (it needs Campaigns edit), tell the user to assign inboxes in the campaign's settings in the app and move on.

### Step 3: AI workflows and rewriting readiness

Read the attached workflows with `campaign_processing(operation="list-ai-workflows", campaign_id=...)` (ids: 1 qualification, 2 personalization, 3 rewriting, 4 segmentation, 6 scoring, 8 line check). The baseline is `[1, 4]`, plus:

- **2 Personalization** whenever any segment has AI variables. Creating a variable does not attach it.
- **3 Rewriting** when any segment has a rewriting prompt or variables marked `to_rewrite=1`. It needs both: without a rewriting prompt on the campaign nothing is rewritten. Set `to_rewrite=1` on every rewritten variable except Subject Line: `prompts(operation="update", prompt_id=..., changes={"to_rewrite": 1}, confirm=False)`. If rewriting is unused, leave 3 off.
- **4 Segmentation** off for Manual segments (Step 8b).
- **8 Line check** with 2. A new campaign with personalization gets it by default: it grades each AI line before it is saved and holds a contact whose lines fail until someone approves or regenerates it. Keep it unless the user asked to turn it off.

To change them, read first, then send the full list the campaign should run: `campaign_processing(operation="replace-ai-workflows", campaign_id=..., ai_workflow_ids=[1, 2, 3, 4, 8])`. It is a full replace: an id you leave out is detached, 8 included. While the campaign is scheduled, launching or sending, only adding 3 and changing 6 or 8 are allowed; any other change answers 409 until the campaign is paused, and pausing a client's campaign needs the client's yes (Step 2).

### Step 4: Completeness and push order

Classify gaps:

| Gap | Owner |
|-----|-------|
| No campaign / wrong workspace | campaign-planning |
| Missing segments or Default description | segmentation |
| Missing qualification brief | knowledge-setup `qualification` |
| Empty or missing sequence steps, tracking links | campaign-strategy / email-copywriting |
| Missing personalization variables or Subject Line | knowledge-setup `prompt-writer` |
| Settings, schedule, AI workflows, rewriting readiness | this stage (Steps 2-3) |
| No sending inboxes | this stage (Step 2b) or the app |

When the user supplies final, approved content and asks you to push it, use this order (exact calls in `references/update-recipes.md`):

1. Qualification: `campaigns(operation="update-qualification-brief", campaign_id=..., changes={...}, confirm=False)`, for a first brief and for a change.
2. Segments: bind the existing Default (`isDefault=true`, never create or rename it), then `segments(operation="create", campaign_id=..., name=..., segmentation_type="ai")` for the rest.
3. Segment descriptions: `segments(operation="update", segment_id=..., description=...)`, Default included (description only).
4. Per segment, in order: tracking links, then the sequence (get, then `segment-email-sequences-replace`), then AI variables (one call per variable), then `to_rewrite`, then the rewriting prompt when rewriting is used. Segments can run in parallel; steps inside a segment cannot.
5. AI workflows: attach 2 (and 3 when used) as in Step 3.

### Step 5: Sync summary and hard stop

Show every intended write:

```
## Campaign Configuration Summary

**Campaign**: {name} (id {campaign_id})
**Status**: {status name} ({n})

**Settings to apply**: contact_limit / max_emails_per_day / schedule ...
**Requested by** (live client campaign only): {who, where, when}
**AI workflows**: {current} -> {new}
**Settings to change in the app** (not writable here): {list or none}

**Completeness**:
- Segments / Qualification / Sequences / AI variables / Tracking links: {ok | gap -> owner | will push}
- Rewriting readiness: {ok | will set to_rewrite | will attach workflow 3}

**Checkpoint**: save-version per segment after writes? {yes/no}
**Search import**: {offer later / skip / requested}

Proceed with platform writes? [Yes/No]
```

No platform write before an explicit Yes, unless the user already said to apply without asking. A prompt write sends `confirm=False` first; a 409 means it would refresh AI results the campaign already produced: show the impact and ask which they want. `confirm` set to true clears the results and runs every lead again; on an update, `keep_existing_output=true` keeps what leads have and uses the new prompt from now on. Never set either up front.

### Step 6: Apply approved writes

Settings first, then pushes in the Step 4 order, then AI workflows, then the checkpoint. Re-read each touched resource to confirm. On a partial failure, re-read live state and resume from the remaining work (`references/error-recovery.md`).

### Step 7: Version checkpoint (best-effort)

A replace, create or update saves no version. After the first full configure and after every copy round, call `email_sequences(operation="save-version", segment_id=..., name="<short label>")` once per segment, Default included. If one fails, note it and continue. Rollback, only when the user asks: `references/update-recipes.md` section 8.

### Step 8: Search import (optional)

Offer: "Import contacts from Search now? [Yes / No / Custom limit]" with a default limit of `5 * contact_limit`. An import spends credits on enrichment: before a large one, say the cost from the campaign estimate (`references/configuration-guide.md`, Cost optimization).

1. Filters come from the campaign's saved people searches: `saved_searches(operation="list")`, then `saved_searches(operation="get", search_id=...)`. Multi-list campaigns import each list separately; never pass an accounts search as `people_filters_json`. No saved search is a gap: build one with the ken-search skill. Never import invented or pasted filter JSON. Rules and gotchas: `references/configuration-guide.md` (Search import).
2. Import: `contact_imports(operation="import-to-campaign", campaign_id=..., select_all=True, people_filters_json=<saved filters>, import_limit=<5 * contact_limit or custom>)`. It waits up to about 60 seconds for the job to finish.
3. A receipt or a timeout is not success: poll `contact_imports(operation="export-status", job_id=<jobId>)` until Ready / Failed / Expired. Report imported / skipped / failed counts; do not blind-retry.

### Step 8b: Manual vs AI segments after import

- **Manual** (plan says Manual): non-default segments get `segmentation_type="manual"` with `filter_criteria`, then `segments(operation="process-filters", campaign_id=..., segment_id=...)`. Preview a filter first with `segments(operation="preview", campaign_id=..., criteria={...})`. Detach Segmentation (workflow 4) with `campaign_processing(operation="replace-ai-workflows", ...)`; the other workflows stay as needed. Prefer Manual whenever industry, title, or geo filters are enough: it is free.
- **AI**: keep `segmentation_type="ai"` and workflow 4; segment descriptions are the assignment prompts.

### Step 9: Lead scoring (opt-in)

Off unless the user asks. Enable with `campaign_processing(operation="replace-scoring", campaign_id=..., is_enabled=True)`, run with `campaign_processing(operation="run-scoring", campaign_id=..., limit=...)` (manual only, spends model usage), read with `campaign_processing(operation="get-scoring", campaign_id=...)`. Limits and the shared evaluation pass: `references/configuration-guide.md`. After a successful configure, offer: "Want me to enable lead scoring? It adds 1-10 fit scores on top of qualification."

### Step 10: Targeted updates, sync, deletes, rollback

Recipes: `references/update-recipes.md` to patch one resource, `references/delete-cascades.md` to delete a segment, resources or the whole campaign, `references/error-recovery.md` for errors mid-flight.

Order: campaign settings, qualification, segments, then per-segment resources (parallel across segments, sequential within one), AI workflows, deletes last in cascade order. Resolve IDs from live reads; never invent them. The Default segment is never deleted or renamed. A delete or restore runs only when the user asks for it; a whole-campaign delete requires the user to type the campaign name exactly.

When a segment or a variant should just stop, do not delete it: `segments(operation="deactivate", segment_id=...)` (never the Default), or set the variant's `isActive` to false in a replace. To clone a campaign into a fresh Draft, use `campaigns(operation="duplicate", campaign_id=..., name=...)` (`include_contacts=True` also copies the contacts).

### Step 11: Report and handoff

```
## Campaign Configuration Complete

**Campaign**: {name} (id {id}), status {status}
**Applied**: settings {summary}; AI workflows {ids}; pushes {summary}; checkpoint {ok | partial | skipped}; import {job status or skipped}
**Change in the app**: {settings the tools cannot write, inbox assignment without Campaigns edit, or none}
**Remaining gaps**: {owners}
**Next**: run verify-campaign
```

Offer: "Want me to run verify-campaign? [Yes/No]"

## Lifecycle (only on the user's explicit request)

Never pass `status` to `campaigns(operation="update")` (rejected). Run a lifecycle call only when the user explicitly asks for that action, after confirming the campaign and the effect. Launch is the user's decision, after verify-campaign passes; on a client's live campaign, pause and resume also need the client's named yes (Step 2).

| Goal | Call |
|------|------|
| Check launch readiness (read-only) | `campaigns(operation="get-launch-readiness", campaign_id=...)` |
| Start enrichment / AI processing (Draft -> Building; enrichment on credits, AI on the plan's AI limit, or credits on a plan without one) | `campaigns(operation="resume", campaign_id=...)` on the Draft campaign |
| Qualify a Draft's leads before its start, keeping it Draft (AI work: the plan's AI limit, or credits on a plan without one) | `models(operation="ai-runs-create", campaign_id=..., flow="qualification", process_all=True)`: needs workflow 1, a qualification brief and no pause; run again while `models(operation="get-eligibility", campaign_id=...)` still counts qualification leads |
| Start sending when Ready | `campaigns(operation="launch", campaign_id=...)`. On a Draft whose leads were never prepared it starts preparing them (AI work: the plan's AI limit, or credits on a plan without one; each email found costs credits), and then launches on its own: say so before the yes |
| Pause / resume (sending, processing and AI workflows together) | `campaigns(operation="pause", campaign_id=...)` / `campaigns(operation="resume", campaign_id=...)` |
| Archive (pause sending first) | `campaigns(operation="archive", campaign_id=...)` |

Before starting, and when a start is rejected, read `campaign_processing(operation="get-workflow-readiness", campaign_id=...)` and route each failed check in `checks` (often missing sequences, an AI variable the copy uses with no prompt, such as `{{Subject Line}}`, workflows, or the import).

## Recruiting campaigns

A recruiting campaign is one with a role (`roleId` set; its `kind` then reads `recruiting`), and it fills that role. `campaigns(operation="update", campaign_id=..., role_id=...)` gives any campaign a role or moves it to another live role of the workspace (needs the `recruiting` feature), and `clear_role=True` removes the role, which makes it a sales campaign again. Before you give a campaign that already has leads its first role, tell the user what changes: it sends at most one first email and one first LinkedIn message per company a day, so people at the same company wait their turn, and a reply no longer stops the rest of that person's company, unless the same call sends `stop_company_on_reply=True`. LinkedIn usually goes first, so check that the campaign has LinkedIn accounts (`campaign_senders(operation="list-linkedin-accounts", campaign_id=...)`) before you call it ready.
Never configure a manual segment filter, qualification field or scoring criterion on age, gender, race, religion, disability, family status or nationality, or on a guess at any of them.

## Errors

Tools return `success: false` with `error.category`: `plan_limit` | `billing` | `permission` | `validation` | `not_found` | `conflict` | `transient` | `unknown`. `permission` covers a 401 (reconnect) and a 403 (the user's role): `error.status_code` tells them apart. With `error.code` `APPROVAL_REQUIRES_HUMAN` the role is fine: a person decides it in the app. On `conflict`, read the state again before any retry. On `plan_limit` or `billing`, surface `error.message` and `error.recovery.summary` and stop that step; never retry blindly. More: `references/error-recovery.md`.
