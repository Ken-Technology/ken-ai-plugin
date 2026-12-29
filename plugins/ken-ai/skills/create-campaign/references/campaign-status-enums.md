# Campaign Status Enum (Canonical Reference)

A campaign's lifecycle status: the values, where to read them, and the calls that change them.

## CampaignStatus

| Value | Name | Canonical string | Meaning |
|-------|------|------------------|---------|
| 0 | Draft | `draft` | Being configured, no processing. Every campaign starts here. |
| 1 | Building | `building` | Leads are being prepared (enrichment, qualification, segmentation). |
| 2 | Ready | `ready` | Leads are prepared, awaiting launch. |
| 3 | Sending | `active` | Emails are going out. |
| 4 | Paused | `paused` | Sending is halted. |
| 5 | Completed | `completed` | The sequence has finished for every contact. |
| 6 | Error | `error` | A fatal error stopped it. A person has to fix it. |
| 7 | Archived | `archived` | Retired by the user. Hidden from the active list. |

Show a status as name and number: `Draft (0)`, `Sending (3)`. Map the string back to this table (`active` is `Sending (3)`).

## Where to read it

- `campaigns(operation="get", campaign_id=...)` returns the `status` string above. When the campaign is both building and ready it says `ready`; a sending or launching campaign is `active`. `campaigns(operation="list", status=...)` filters on the same strings.
- `analytics_campaign(operation="status", campaign_id=...)` returns `campaignStatuses`, a list of the numbers (for example `[1, 2]` while building and ready overlap). Read that list, not the campaign's own `status` number there.
- `sendingStatus` on `campaigns(operation="get")` is the sending state, not the lifecycle: `not_started`, `scheduled`, `launching`, `sending`, `paused`, `completed`, `error`, `archived`. A campaign whose `sendingStatus` is `scheduled`, `launching` or `sending` is live: schedule, volume, pause and sequence changes there need a yes that names the client, with who said it, where and when.
- While `sendingStatus` is `paused`, `pausedReason.kind` says why (`user`, `bounce_guard`, `sending_error`, `holiday`, `client_approval`, `billing`, `workspace_locked`, `other`, `unknown`; tolerate new values). A `bounce_guard` or `sending_error` pause means something needs fixing first: report it with `pausedReason.detail` before anyone talks about resuming.
- `processingStatus` lists the processing flags (or `["none"]`).
- `sourceStatus` on `campaigns(operation="get")` (`draft`, `in_progress`, `scraped`, `error`) and the `status` number of `analytics_campaign` are an older word computed from the campaign's state, with other numbers for the same words. Never report them as the campaign's status.

## Lifecycle

Draft -> Building -> Ready -> Sending <-> Paused, then Completed. A fatal failure moves any state to Error. Only a Draft, Paused or Completed campaign can be archived.

## Changing status

**Never set `status` through `campaigns(operation="update")`** (it is rejected). Use the calls below, only on the user's explicit request for that action. Launch is the user's decision, after verify-campaign passes. On a client's live campaign, pause and resume also need a yes that names that client, with who said it, where and when. Verification never calls any of them.

- `campaigns(operation="resume", campaign_id=...)` on a Draft campaign - Draft -> Building (starts enrichment, on credits, and AI workflows, on the plan's AI limit, or credits on a plan without one)
- `campaigns(operation="launch", campaign_id=...)` - Ready -> Sending. On a Draft whose leads were never prepared (a duplicate, say), it starts preparing them (AI work: the plan's AI limit, or credits on a plan without one; each email found costs credits), and the campaign then launches on its own once its first leads are ready.
- `campaigns(operation="pause", campaign_id=...)` and `campaigns(operation="resume", campaign_id=...)` - while live (each covers sending, processing and AI workflows together)
- `campaigns(operation="archive", campaign_id=...)` - Archived (pause sending first; a sending campaign answers 409)

An auto-launch preference the user set also moves a Ready campaign to Sending. Field-level updates (name, contact limit, schedule) use `campaigns(operation="update", ...)`: `update-recipes.md` section 1.
