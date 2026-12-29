# Verify Campaign Skill

Final read-only gate after campaign-configuration and the copy/prompt skills: confirm a campaign is fully and correctly set up before launch. It uses **MCP tools only**.

This skill reads and reports PASS or FAIL per check. It never writes, launches, sends, test-sends, pauses, resumes, exports, starts workflows, triggers AI runs, or starts a placement test or a domain health check. It never fixes anything on its own: it lists each fix with its exact call, and after the user's yes, the configuration stage (campaign-configuration) or the stage that owns the artifact applies it. Launch is the user's button.

## Required inputs

A **campaign_id**, or a **campaign name**. All context is platform state: do not accept local paths or folders.

## Workflow

### Step 1: Resolve Campaign ID

- **campaign_id provided:** use it directly.
- **Name provided:** call `campaigns(operation="list", q="<name>", limit=100)`; follow `cursor` while `pagination.hasMore` is true. Or call `analytics_campaign(operation="status", campaign_name="<name>")`, which resolves the name and returns `candidates` on ambiguity. Prefer an exact match (ignoring case) when unique. Several matches: show candidates (`id`, `name`) and ask the user to pick. None: stop and ask for a correct id or name.
- **Nothing provided:** "Provide a campaign ID or campaign name to verify."

### Step 2: Gather Data (MCP only)

**Phase A - campaign-level (prefer parallel):**

1. **`analytics_campaign(operation="status", campaign_id=X)`** - `data.campaign` (the `campaigns` get fields: `status`, `emailVerifiers`, limits, dedup), `data.configuration` (`dataSourceIds`, `dataEnrichmentIds`, `emailEnrichmentIds`, `websitePages`, `recentlyEmailedDedupDays`, `allowPersonalEmails`, `segmentationMode`), `data.workspaceId`, `data.segments`, `data.statistics`, and `data.pipeline` (`import` through `sending`; `verification` and `qualification` carry a `breakdown`).
2. **`campaigns(operation="get", campaign_id=X)`** - lifecycle `status` string (see Status Label Map), the send schedule (a field that is unset is omitted), `sendingError`, `replyTo`, `kind`, `roleId`, `excludedCountries` (`[]` blocks none), `trackOpens`, `sendAsPlainText`, `effectiveDuplicationScope`.
3. **`campaigns(operation="get-launch-readiness", campaign_id=X)`** - `data.canLaunch`, `data.reasons`, `data.warnings`, the sending estimate and `data.forecast`. `canLaunch=true` is not a promise that launch succeeds.
4. **`campaign_processing(operation="list-ai-workflows", campaign_id=X)`** - the attached AI workflows.
5. **`lists(operation="list", campaign_id=X)`** - campaign lists and their contact counts.
6. **`segments(operation="get", segment_id=...)`** - only when you need a segment's `filterCriteria`.
7. **`campaigns(operation="get-qualification-brief", campaign_id=X)`** - `audience`, `qualifyWhen`, `disqualifyWhen`, `scoringCriteria`, or an older campaign's free text in `legacyText`. A field that is not set is left out.
8. **`prompts(operation="list", campaign_id=X)`** - the other prompts; follow `cursor`. Filter by `flow`: `personalization` (AI variables), `rewriting`.
9. **`models(operation="list", campaign_id=X)`** - model overrides. If not visible to this account, SKIP the model checks.
10. **`tracking_links(operation="tracking-links-list", campaign_id=X)`** - all tracking links for the campaign; follow `cursor`.
11. **`campaign_processing(operation="get-scoring", campaign_id=X)`** - the scoring flag `isEnabled` (no score rows).
12. **`segments(operation="get-provider-tracks", segment_id=...)`** for one segment - `enabled` says whether the campaign is on provider tracks. A `feature_disabled` refusal means it is not.

**Phase B - AI variables (personalization):**

AI variables are the rows of `prompts(operation="list", campaign_id=X, segment_id=Y, flow="personalization")`, per segment. A row with no `segmentId` is campaign-level: count it as inherited, not as segment-owned.

**Phase C - Per-segment email sequences:**

For each segment: `email_sequences(operation="segment-email-sequences-get", segment_id=...)`; add `email_sequences(operation="list-versions", segment_id=...)` when you need every version. Read the `subject` and `body` of every step and variant.

**Phase D - Prelaunch and list reads:**

- Sending inboxes: the campaign's own pool is `campaign_senders(operation="list-inboxes", campaign_id=X)`; `inboxes(operation="list", role="sending")` is every sending inbox in the workspace.
- Domains: `domains(operation="get-health", domain_id=...)` once per sending domain (`checkedAt` is the date of the DNS check). `domains(operation="get-dns", domain_id=...)` adds the tracking DNS status.
- Placement: `placement_tests(operation="placement-tests-list", campaign_id=X)`, newest first (`inboxRate`, `spamRate` are fractions 0-1); `placement_tests(operation="placement-tests-get", test_id=...)` for one test. A test on the platform's seed network (`provider` `kenso`) adds `verdict`: quote `verdict.summary` as is. Needs Delivery view (check 64).
- Rendering: `email_sequences(operation="segment-email-sequences-preview", segment_id=..., use_random=True)`, 2-3 calls per segment.
- Contacts for the list audit: `contacts(operation="list", campaign_id=X, limit=200)`; follow `cursor` while the campaign is small enough to read whole (a few thousand contacts), else audit the first 200 and say the counts come from a sample.
- Blocklist: `lists(operation="blocklist-entries-list", entry_type="domain")` and `entry_type="email"`.

**Phase E - The plan (for drift checks only):**

For checks 24 / 53, with Knowledge on: `knowledge(operation="list", tag="campaign-<campaign id>")`, then `knowledge(operation="get", file_id=...)` for the campaign's `Campaign plan - <campaign name>` file. Without Knowledge, compare against a plan the user shared in this conversation. No plan => SKIP those checks (not FAIL) with "No campaign plan found - skipped plan drift comparison."

**Export readiness:** read the `export` and `sending` stages from `data.pipeline`. Never run an export from this skill; if the user wants a CSV sample, tell them it is a separate request.

### Step 3: Run Check Matrix

Execute ALL applicable checks below, each with one result:

- **PASS** - condition met
- **FAIL** - critical issue; campaign will not work correctly, or the prelaunch gate blocks launch
- **WARN** - non-critical; may work but suboptimally
- **SKIP** - not checked; always give the reason (not applicable, not visible to this account, or no tool reads it yet)
- **INFO** - informational only (does not count as fail)

## Check Matrix

Fields: `data.campaign` and `data.configuration` from `analytics_campaign` status unless noted. "Attached workflows" are the ids from `campaign_processing` `list-ai-workflows`.

### Campaign Level Checks

| # | Check | Pass Condition | Fail/Warn | Details |
|---|-------|---------------|-----------|---------|
| 1 | Has campaign segments | `data.segments` not empty | FAIL | "No campaign segments configured." |
| 2 | Campaign status | lifecycle is building / ready / active (sending); WARN if draft / paused / completed / error / archived | WARN | "Status is {name} ({n})." |
| 3 | Data sources | `dataSourceIds` includes 17 (the built-in people search) | FAIL | "No built-in people search data source. Expected [17]." |
| 4 | Data enrichments | `dataEnrichmentIds` includes [3, 4] (website content + website metadata) | WARN | "Missing website enrichments. Expected [3, 4]. Found: {list}." |
| 5 | Email enrichments | `emailEnrichmentIds` includes 8 and 3 | FAIL | "Missing email finders. Expected at minimum 8 and 3." |
| 6 | Email verification | `emailVerifiers` includes `kenso` (verifier 1) | FAIL | "Missing email verification. Expected verifier 1." |
| 7 | AI workflows (core) | Attached workflows include 1 (Qualification), and 4 (Segmentation) when any non-Default segment is an AI segment (`segmentationType` 2 / `ai`). Manual segments and percentage arms need no 4 | FAIL | "Missing AI workflows. Expected Qualification (1){ and Segmentation (4) for AI segments}." |
| 8 | Personalization attached | If any segment has personalization variables, the attached workflows include 2 | FAIL | "AI variables exist but Personalization (2) is not attached. Saving a variable does not attach it." |
| 9 | Contact limit | `contactLimit` > 0 | FAIL | "Contact limit is 0 or not set." |
| 10 | Duplication scope | `duplicationScope` is set | WARN | "Duplication scope not set." Its meaning is check 70. |
| 11 | Allow personal emails | `allowPersonalEmails` is false | WARN | "allowPersonalEmails=true - campaign will send to gmail/yahoo etc. Intended?" Counts are check 72. |
| 11b | Recently-emailed dedup | INFO only - report `recentlyEmailedDedupDays` (off when absent) | INFO | "Recently-emailed dedup: {n} days / off. For reactivation/winback this should usually be ON; for fresh cold lists, off is fine." |

### Campaign Settings Checks (from `campaigns` get)

| # | Check | Pass Condition | Fail/Warn | Details |
|---|-------|---------------|-----------|---------|
| 12 | Sending days | `sendingDays` is a non-empty array | FAIL | "sendingDays not set. Campaign won't send. Default: [1,2,3,4,5] (Monday-Friday, 0=Sunday)." |
| 12b | Weekend sending | `sendingDays` contains neither 0 (Sunday) nor 6 (Saturday), or the campaign owner asked for weekend sending | WARN | "Campaign sends on weekends (sendingDays includes 0 and/or 6). Ask the campaign owner." With `autoScheduleWindow` `auto`, add that every day 08:00-17:00 in each lead's time zone is the default of a new campaign. Pass confirm_weekend_sending=true only after they ask for weekend days. |
| 13 | Sending start time | `sendingStartTime` is set (HH:MM) | FAIL | "sendingStartTime not set. Default: '10:00'." |
| 14 | Sending end time | `sendingEndTime` is set (HH:MM) | FAIL | "sendingEndTime not set. Default: '18:00'." |
| 15 | Sending timezone | `sendingTimezone` is set (IANA name, or `prospect` for each lead's own zone) | FAIL | "sendingTimezone not set. Default: 'America/New_York'." |
| 16 | Max emails/day | `maxEmailsPerDay` > 0 | FAIL | "maxEmailsPerDay not set. Set it: 50 unless the user gave a number." |
| 17 | Website page selections | If [3, 4] in data enrichments: `websitePages` has at least 1 page | FAIL | "Website enrichments enabled but no website pages selected. Default: Home." |

### Campaign List & Contact Checks

| # | Check | Pass Condition | Fail/Warn | Details |
|---|-------|---------------|-----------|---------|
| 18 | Campaign lists exist | At least 1 campaign list, OR the Import stage is still empty/not started | WARN | "No campaign lists found. If import wasn't run, run the campaign-configuration import step." |
| 19 | Lists have contacts | If lists exist, at least 1 has a contact count > 0 | WARN | "Lists exist but have no contacts. Import may still be processing - check the Import stage in the pipeline." |

### Segmentation Checks (description-based)

AI Segmentation picks among the campaign's AI segments by their `description` (the name when it is blank); without a clear match the contact lands in Default, so vague descriptions push contacts into Default. Manual segments are never offered (contacts reach them by filter or by hand), and the Default segment's own description is never read. `segmentation` prompt rows do not change this; do not FAIL on them.

| # | Check | Pass Condition | Fail/Warn | Details |
|---|-------|---------------|-----------|---------|
| 20 | Default segment exists | At least 1 segment with isDefault=true | FAIL | "No Default segment. Required as the catchall for contacts no other segment takes." |
| 21 | Default segment description | INFO only: report its length. Assignment never reads it, so empty is fine | INFO | "Default description: {n} chars (not used for assignment)." |
| 22 | Default segment has sequence | Default segment has an email sequence with at least 1 step | FAIL | "Default segment has no email sequence. Contacts assigned to Default will have nothing to send. Copy a fallback segment's sequence into Default." |
| 23 | AI segment descriptions | Every non-default AI segment (`segmentationType` 2 / `ai`) has a non-empty `description`. SKIP manual segments (no description needed) and pure percentage mode | WARN | "Segment '{name}' has no description. AI Segmentation matches on its name alone, so most contacts will land in Default." |
| 24 | Segment inventory vs the plan | If the campaign's plan was found (Phase E): count/names of non-default segments roughly match the plan | WARN | "The plan defines {plan_count} segments, the campaign has {live_count}. Review drift." SKIP if no plan. |

### AI Qualification Checks (if workflow 1 attached)

The `qualification` pipeline breakdown (`qualified` / `unqualified` / `unprocessed`) is the authoritative split. A contact already judged is skipped by later runs.

| # | Check | Pass Condition | Fail/Warn | Details |
|---|-------|---------------|-----------|---------|
| 26 | Qualification brief exists | `get-qualification-brief` returns `audience`, `qualifyWhen`, `disqualifyWhen` or `legacyText` | FAIL | "No qualification brief found." |
| 27 | Qualification fields populated | At least 2 of {audience, qualifyWhen, disqualifyWhen} populated | FAIL | "Qualification requires at least 2 of 3 structured fields to be populated." |

### AI Personalization Checks (per segment)

Run these per segment, including Default.

| # | Check | Pass Condition | Fail/Warn | Details |
|---|-------|---------------|-----------|---------|
| 29 | Email sequence per segment | Each active segment has an email sequence | FAIL | "Segment '{name}' has no email sequence." |
| 29b | Active version per step | Each step has at least one variant (a-d) with `isActive=true` | FAIL | "Segment '{name}' Email {N}: every version is inactive - nothing will send for this step." |
| 30 | AI variables per segment | Each active segment has at least 1 personalization variable | FAIL | "Segment '{name}' has no AI variables." |
| 31 | Variable names valid | Each variable has a non-empty `name`, length <= 30 chars | FAIL | "Segment '{name}' variable has missing/oversized name: '{var}'." |
| 32 | Variable prompts valid | Each variable has a non-empty `prompt`, length > 10 and <= 4096 | FAIL | "Segment '{name}' variable '{var}' has empty or oversized prompt." |
| 33 | Names unique per segment | Variable names are unique (case-insensitive) within a segment | FAIL | "Segment '{name}' has duplicate variable name: '{var}'." |
| 34 | Orders positive | All variable `order` values are positive integers | FAIL | "Segment '{name}' has variable with invalid order." |
| 35 | Placeholders covered | Every `{{Variable Name}}` placeholder in the segment's live `subject` and `body` matches a personalization variable by name (ignore lead fields like `{firstName}` and `{{tracking_link:ID}}`). Any square-bracket placeholder (`[First Line]`) FAILs: the copy lint rejects it | FAIL | "Segment '{name}' sequence references variables without matching prompts: {missing}." / "Segment '{name}' Email {N} has a square-bracket placeholder {placeholder}; write it as {{Variable Name}}." |
| 37 | Company context populated | `workspace(operation="get", workspace_id=<data.workspaceId>)` has a non-empty `companyContext` | WARN | "Workspace company context is empty. The platform builds its system prompts from it - without it, personalization will lack company context." |

### AI Rewriting Checks (if workflow 3 attached or variables use rewrite)

| # | Check | Pass Condition | Fail/Warn | Details |
|---|-------|---------------|-----------|---------|
| 38 | Custom rewriting prompt | With workflow 3 attached, a `rewriting` prompt exists on the campaign or a segment | WARN | "Rewriting (3) is attached but the campaign has no rewriting prompt, so nothing is rewritten." |
| 39 | Custom prompt quality | If custom exists, length > 10 and <= 4096 | WARN | "Custom rewriting prompt is empty or too short. Fill it in, or delete it and detach workflow 3." |

### Lead Scoring Checks (if workflow 6 attached or the user asked for scoring)

Scoring is opt-in per campaign: SKIP both when nobody asked for it. Scores run 1-10 (1 = no fit, 10 = perfect fit), land on the contact as `qualityScore` and leave qualification untouched. The scoring prompt is built from the qualification fields; the brief's `scoringCriteria` only adds tuning, so a missing one is not a FAIL.

| # | Check | Pass Condition | Fail/Warn | Details |
|---|-------|---------------|-----------|---------|
| 57 | Scoring workflow attached | Attached workflows include 6 when the user asked for scoring | WARN | "Scoring requested but workflow 6 not attached." |
| 58 | Scoring flag | `campaign_processing(operation="get-scoring", campaign_id=X)` returns `isEnabled=true` when the user asked for scoring | WARN | "Scoring requested but not enabled. Once on, it runs only on a manual trigger, over Qualified contacts." |

### Tracking Link Checks (live sequences + tracking links, one link per URL per segment)

Each segment has one tracking link per destination URL, named `{segment-slug} url_{n}`, and every email, variant and occurrence of that URL in the segment reuses it. Links are never shared across segments: the same URL in two segments is two tracking links. Source of truth is the **live** sequence `body`. Per segment:

1. From each step's `body`, collect every `{{tracking_link:ID}}` token (including those inside `<a href="{{tracking_link:ID}}">`) with its step and variant.
2. Resolve each ID against the `tracking_links` list.
3. Flag raw `https?://` URLs still in the body (skip LinkedIn profile URLs that are clearly not CTAs).

| # | Check | Pass Condition | Fail/Warn | Details |
|---|-------|---------------|-----------|---------|
| 41 | Tracking tokens present when CTAs expected | If body has CTA-like raw URLs, FAIL unless intentionally untracked; if body has no URLs and no tokens, SKIP | FAIL/WARN | "Segment '{name}' Email {N}: raw URL(s) remain without {{tracking_link:ID}} tokens." |
| 42 | Token IDs resolve | Every `{{tracking_link:ID}}` in body resolves to an existing tracking link for this campaign | FAIL | "Segment '{name}': tracking token ID {id} does not resolve to a tracking link on this campaign." |
| 43 | One link per URL | Within the segment, every occurrence of the same destination URL uses one tracking link ID | WARN | "Segment '{name}': {url} has {n} tracking links ({ids}). Reuse one link per URL per segment." |
| 44 | No cross-segment reuse | No tracking link ID used by this segment appears in any other segment's body | FAIL | "Segment '{name}' reuses tracking link IDs from segment '{other}': {ids}. Each segment needs its own link set." |
| 45 | Link name filled | Every referenced tracking link has a non-empty `name` | FAIL | "Tracking link ID {id} has no name." |
| 46 | Link URL filled | Every referenced tracking link has a non-empty `domainName` (the destination URL) | FAIL | "Tracking link '{name}' has no destination URL (domainName)." |
| 48 | Link text_value filled | Every referenced tracking link has a non-empty `textValue` (display text; create takes `text_value`) | FAIL | "Tracking link '{name}' has no textValue." |
| 49 | Tokens live in href | Body CTAs use `<a href="{{tracking_link:ID}}">display</a>`. Bare colon-id tokens are OK (the platform wraps them at save or send). A leftover occurrence slot `tracking_link_N` in double braces FAILs | FAIL | "Segment '{name}' Email {N}: leftover occurrence-slot tracking_link_N - replace with colon-id href." |

### Live percentage / Subject Line / rewriting alignment

| # | Check | Pass Condition | Fail/Warn | Details |
|---|-------|---------------|-----------|---------|
| 53 | Segment descriptions vs the plan | If the plan was found: live segment descriptions contain or semantically match the plan's segment criteria | WARN | "Segment '{name}' description drifts from the plan." SKIP if no plan. |
| 55a | A/B weights sum (percentage mode) | If any segment is AbTest / has `abTestPercentage` set (or `segmentationMode` is `ab_test`): all arm weights including Default are integers summing to exactly 100 | FAIL | "A/B arm weights sum to {sum}, expected 100." SKIP when not in percentage mode. |
| 55b | Subject Line output prompt exists | Per segment whose live subjects use `{{Subject Line}}`: a personalization variable named "Subject Line" exists with `toOutput`=true and `toRewrite`=0. SKIP when no subject uses it | FAIL | "Segment '{name}' has no Subject Line output variable (toOutput=true, toRewrite=0) - workflow start will fail when the copy uses {{Subject Line}}." |
| 55c | Rewriting workflow matches usage | If any non-Subject-Line personalization variable has `toRewrite` >= 1 OR a custom `rewriting` prompt exists: the attached workflows include 3. If nothing uses rewriting, 3 absent is fine | WARN | "Rewriting usage and workflow 3 disagree for segment '{name}'." |

### Quality Checks

| # | Check | Pass Condition | Fail/Warn | Details |
|---|-------|---------------|-----------|---------|
| 56 | Campaign name | Not generic (not matching: test, campaign 1, untitled, draft, new campaign) | WARN | "Campaign name '{name}' looks generic. Consider a descriptive name." |
| 28, 36, 40 | Qualification, Personalization, Rewriting model (if override) | The override's model id is returned by `models(operation="ai-supported-models", flow=1)`, `flow=2` or `flow=3`. No override: SKIP, the platform picks the model | WARN | "Using {model} for the {flow} override. Confirm it's still in the allowed list - the catalog is dynamic." |

### Prelaunch Gate

The gate a campaign passes before its first send.

| # | Check | Pass Condition | Fail/Warn | Details |
|---|-------|---------------|-----------|---------|
| 60 | Launch readiness | `get-launch-readiness` `data.canLaunch` is true. Each `reasons` entry is a FAIL with its message and `fixUrl`; each `warnings` entry a WARN. `not_ready` on a Draft or Building campaign is expected until its workflows finish: report it as INFO with the status. `no_reply_ingest_path` and `migration_source_still_active` are advisory: WARN | FAIL | "{code}: {message}" |
| 61 | Domains authenticated | Every sending domain's `spfStatus`, `dkimStatus` and `dmarcStatus` is `pass` | FAIL (`fail`) / WARN (`unknown`, or not checked yet) | "{domain}: {record} fails." This checks the records exist and are valid, not DMARC alignment of each message; when `checkedAt` is old or missing, say so and offer a fresh check (Proposed fixes). |
| 62 | Not blocklisted | No sending domain has `blocklistVerdict` `listed` | FAIL | "{domain} is listed on a blocklist (since {listedSince})." `unknown` is a WARN: offer a fresh check. |
| 63 | Inboxes ready | Every sending inbox has no `sendBlock`, and `status` is `active`. Warmup is not a launch condition: a new inbox sends on the send ramp (a new Google or Outlook inbox starts at 5 emails a day and adds 2 per sending day, up to 30), so warmup days left are never a FAIL, and this check never recommends warmup | FAIL | "{inbox}: status {status}" / "{inbox}: send block {reason} until {until}." |
| 64 | Placement test | The newest placement test for this campaign has `inboxRate` >= 0.5. Under 0.5 blocks launch unless a person overrides it (record who and why). No test yet: WARN | FAIL / WARN | "Latest placement: {inboxRate} inbox, {spamRate} spam ({date})." A caller without Delivery view gets SKIP "not checked: placement tests need Delivery access". |
| 65 | Merge fields render | In 2-3 previews per segment, no subject or body shows a literal `{...}` / `{{...}}` token, an empty AI variable, or a broken greeting. `get-launch-readiness` warning `blank_ai_output_held` counts here | FAIL | "Segment '{name}' Email {N}: {token} renders empty/literal for contact {id}." |
| 66 | Tracking domain serves HTTPS | No `no_tracking_domain` warning; the sending domains' tracking DNS is `verified` and the certificate is valid (`domains` get-dns / get-health) | FAIL (`dead`) / WARN (`unchecked`) | "{domain}: tracking DNS {status}, certificate {state}." |
| 67 | Reply routing | Replies reach an inbox the workspace reads (`replyTo`, or the workspace default). `unsubscribeLink` is off by default and is not checked | WARN | "{code}: {message}." |
| 68 | Schedule and caps | Checks 12-16 pass, and `maxEmailsPerDay` fits the sending inboxes' daily capacity | FAIL | See 12-16. |
| 69 | Canary plan | The user agreed a first send of 50-200 of the best-verified leads, watched for 24-48 hours before the rest | WARN | "No canary plan agreed." Watch: hard bounces under 2% and no spam complaints. Pause the campaign when hard bounces pass 5% of sends (at least 100 sends); stop an inbox whose hard bounces pass 4% in 24 hours; below about 100 sends, judge by counts, not rates. |

### Deliverability Rules Checks

The deliverability rules are in the `deliverability-guard` skill's `rules.md` reference.

| # | Check | Pass Condition | Fail/Warn | Details |
|---|-------|---------------|-----------|---------|
| 75 | No open pixel | `trackOpens` is false (rule 1) | FAIL | "Open tracking is on. Campaign emails never carry an open-tracking pixel: turn it off." |
| 76 | Format by mail provider | The campaign is on provider tracks (`enabled` true, Phase A), which carry rule 3. When it is not, and it has Google recipients (`google_workspace` or `gmail` in `campaign_senders` `list-recipient-providers` or `get-mail-providers`), `sendAsPlainText` is true (`campaign-configuration` Step 2a). SKIP when neither count is readable, with the reason | WARN | "{n} of {total} leads are on Google and the campaign sends HTML. Turn on Send as plain text." |
| 77 | Email 1 to Google recipients | Each segment's Email 1 follows rule 4: one link, alone on its line, on the sender's own domain; the proof in the text; no bold, image, video, handwritten letter, Studio email or sender signature logo. Where it goes out as plain text (provider tracks, or Send as plain text on), the link is the real destination, never a click-tracking URL typed in the copy (amendment A1) | WARN | "Segment '{name}' Email 1: {what forces HTML or breaks the link rule}." |

### List Audit

Report counts and what would be dropped, never the contacts themselves. Counts from a sample say so.

| # | Check | Pass Condition | Fail/Warn | Details |
|---|-------|---------------|-----------|---------|
| 70 | Duplicates | INFO: report whether imports drop contacts already in other campaigns of this workspace, from `effectiveDuplicationScope` (`workspace` is on; `campaign`, `segment` and `off` are off). It can differ from `duplicationScope` (`workspace`, or `campaign` for this campaign only) when a workspace-level setting overrides it. Then report what the imports dropped, from `data.statistics.importSkips` (all imports together): `duplicateInCampaign`, `duplicateInOtherCampaign`, `duplicateInSource` (repeated inside one import), `alreadyContacted` (the recently-emailed window), `blocklist`. One import's counts are `skipped` on `jobs(operation="get", job_id=5501, job_type="contact_import")` | INFO | "Dedup against other campaigns: {on/off}. Imports dropped {duplicateInOtherCampaign} already in other campaigns, {duplicateInCampaign} already in this campaign, {blocklist} blocklisted." Counts are rows, not people. No tool checks a whole list against the workspace before an import; one person is `contacts(operation="list", email=...)`. |
| 71 | Blocklist | No audited contact's email or email domain is on the blocklist | WARN | "{n} of {audited} contacts match blocklist entries ({sources})." |
| 72 | Free-mail addresses | With `allowPersonalEmails` false, no audited contact has a free-mail address (gmail.com, yahoo.com, outlook.com, hotmail.com, icloud.com and the like) | WARN | "{n} of {audited} contacts use free-mail addresses." |
| 73 | Excluded countries | Every country the plan excludes is in the campaign's `excludedCountries` (imports drop those leads and the sequencer never sends to them), and no audited contact's `country` / `countryIso2` is one of them. A contact with no readable country is kept | WARN | "Campaign blocks {excludedCountries}; plan also excludes {missing}." / "{n} contacts in excluded countries: {countries} (skipped at send)." SKIP when the plan excludes none. |
| 74 | Email validity | Report the `verification` breakdown (`safe`, `verified`, `catch_all`, `risky`, `invalid`, `unknown`, `no_email`). Invalid and no-email never send. Safe + verified reaches `contactLimit` | WARN | "{safe+verified} sendable of {contactLimit} target; {risky} risky, {catchAll} catch-all, {unknown} unknown, {invalid} invalid." |

### Optional pipeline notes (not numbered core FAILs)

When useful, report from `data.pipeline` the stuck and failed counts and `stalledSince` on Qualification, Personalization, Export and Sending, and `sendingError` from `campaigns` get (it clears itself and never pauses the campaign). Informational unless the user asked about post-processing health.

## Output Format

Present results as one verification table: header (campaign name, ID, workspace ID, status `{Name} ({n})`, segment count, pipeline summary, prelaunch gate), then `| # | Category | Check | Status | Details |` rows for every executed check, then `Summary: {pass} passed, {fail} failed, {warn} warnings, {skip} not checked`, then **CRITICAL** and **WARNINGS** issue lists with the exact fix for each, ending with "Want me to apply the critical fixes?". Full template: `references/output-format.md`.

Name sources, enrichments and verifications by number and role ("email finder 8"), never by a provider's name: provider names never reach clients.

### Status Label Map

0=Draft (`draft`), 1=Building (`building`), 2=Ready (`ready`), 3=Sending (`active`), 4=Paused (`paused`), 5=Completed (`completed`), 6=Error (`error`), 7=Archived (`archived`). Display as `{Name} ({n})`, e.g. "Draft (0)".

> The lifecycle is `status` on `campaigns` get and in `data.campaign` of `analytics_campaign` status. Do NOT use `sourceStatus` (`in_progress`, `scraped`, `error`, `draft`), or the pseudo-state "To Do".

### Workflow Label Map

1=Qualification, 2=Personalization, 3=Rewriting, 4=Segmentation, 6=Scoring, 8=Line check. Every other value: `references/enums.md`.

## Proposed fixes

**Apply nothing without the user's yes:** always present the fix list and wait for confirmation. After it, the owning stage applies each fix, one at a time, then this stage runs again. Launching, starting workflows, scoring runs, test sends and exports are not fixes: hand them back to the user.

1. Qualification: `campaigns(operation="update-qualification-brief", campaign_id=X, changes={"audience": ..., "qualify_when": ..., "disqualify_when": ...}, confirm=False)`, for a missing brief and for a change. Send only the fields that change; at least two of the three must be set after it.
2. AI variables: one call per variable. New: `prompts(operation="create", campaign_id=X, segment_id=Y, flow="personalization", prompt_type="system", name="First Line", prompt=..., order=<n>, to_output=True, to_rewrite=0, confirm=False)`. Existing (same name): `prompts(operation="update", prompt_id=..., changes={"prompt": ...}, confirm=False)`. A variable you do not touch stays; remove one with `prompts(operation="delete", prompt_id=..., confirm=False)` only when the user asked. Saving variables does not attach workflow 2: see fix 5.
3. Rewriting: `prompts(operation="create", campaign_id=X, segment_id=<optional>, flow="rewriting", prompt_type="system", name="Rewriting", prompt=<instructions>, order=1, to_output=False, to_rewrite=0, confirm=False)`; change it with `prompts(operation="update", prompt_id=..., changes={"prompt": ...}, confirm=False)`; clear it with `prompts(operation="delete", prompt_id=..., confirm=False)`, which stops rewriting when no other rewriting prompt is left.
4. A brief or prompt write that would refresh AI results the campaign already produced answers 409 with the impact instead of writing. Show the impact to the user and ask which they want. `confirm` set to true clears the results and runs every lead again; on an update, `keep_existing_output=true` keeps what leads have and uses the new text from now on (a campaign's first brief takes only `confirm`). Never set either up front.
5. AI workflows: read with `campaign_processing(operation="list-ai-workflows", campaign_id=X)`, then `campaign_processing(operation="replace-ai-workflows", campaign_id=X, ai_workflow_ids=[...])` with every id the campaign should run (a full replace: an id left out is detached). While the campaign is scheduled, launching or sending, only adding 3 and changing 6 or 8 are allowed.
6. Segment descriptions / weights: `segments(operation="update", segment_id=X, description=..., ab_test_percentage=...)`.
7. Schedule and limits: `campaigns(operation="update", campaign_id=X, sending_days=[...], sending_start_time="10:00", sending_end_time="18:00", sending_timezone="America/New_York", max_emails_per_day=..., contact_limit=...)`. Absent fields stay unchanged; a schedule or daily-cap change takes effect in about 10 minutes. `status` is not a patch field. On a client's campaign that is sending, launching or scheduled, a schedule or volume change needs a yes that names that client, with its source ("Jane Doe (client) on the 2026-10-19 call"); a failed check is not a request, so ask the campaign owner first.
   `sending_days_requested_by` carries that source.
8. `campaigns(operation="update", campaign_id=X, ...)` also writes `duplication_scope=0 or 1` (it applies to imports started from then on) and `email_verifiers=[...]` (a full replace; names in `describe_tools(["campaigns.update"])`). Data sources, enrichments, email enrichments, website page selections, personal emails, and recently-emailed dedup have no MCP write: tell the user to fix them in the campaign's settings in the app, then re-verify.
9. Model override (only when the user asked for one; needs Campaigns edit): `models(operation="create", campaign_id=X, flow="personalization", model=...)`.
10. Tracking links: `tracking_links(operation="tracking-links-create", campaign_id=X, name="<segment-slug> url_<n>", domain_name="<destination url>", text_value="<display text>")`, one per destination URL per segment, reused by every email and variant that links to it. Never reuse a tracking link across segments.
11. Retrofitting tokens in an existing sequence (steps: `references/html-serializer.md`, Retrofitting tracking links): `email_sequences(operation="segment-email-sequences-replace", segment_id=Y, steps=[...], expected_modified_at=<modifiedAt of the read>)` with the changed `body` containing `<a href="{{tracking_link:ID}}">display</a>`. It is a full replace: send every step as you read it, with its `id` and every other field (`isActive`, `handwrittenEnabled`, `handwrittenBackground`, `handwrittenIntro` and `studioTemplateVersionId` included) unchanged; a step left out is deleted. On 409 `stale_write` nothing was saved: read again and redo the change on that copy. Omitting `handwrittenEnabled` turns the handwritten letter off, and omitting `studioTemplateVersionId` unpins the Studio template. The letter part of a handwritten step takes no links (the save fails with a 400 naming the step): leave its link out, or turn the letter off only after the user's yes. On a client's campaign that is already sending, this is a sequence change and needs a yes that names that client, with its source. Then `email_sequences(operation="save-version", segment_id=Y, name="<short label>")` once for the segment. Never add a variant row to hold a fix: variants are live A/B arms.
12. Domains and inboxes: a fresh DNS and blocklist snapshot is `domains(operation="domain-health-checks-create", domain_ids=[...])` (poll the job it returns with `jobs(operation="get", job_id=..., job_type="domain_health")`); a failing record is fixed at the domain's DNS host, then re-checked. Inboxes need no warmup before launch: a new one sends on the send ramp.
13. Placement test (a member with Delivery edit, never a client seat, after a yes): read `placement_tests(operation="placement-tests-availability")` first.
    - `enabled: true`: the test runs on the platform's seed network (paid plans only; Google Workspace only at launch). `placement_tests(operation="placement-tests-create", campaign_id=X)` sends the live copy from the campaign's senders, or add `domain_id=...` or `inbox_id=...` to send from one domain or inbox; `control=True` adds the copy check when `control.available` is true. Results come in about an hour: quote `verdict.summary` as is. Paid plans get 10 a day and 60 in 30 days (2 and 8 while trialing) and 3 a day per sending inbox. Where `testsPerDay` is 50, only the first 10 in any 24 hours are included and each one after is charged in credits (`billing(operation="credit-rate-card-get")` has the price): when `testsLeftToday` is 40 or less, say so before the yes. A 402 means the workspace needs a paid plan or credits, a 422 names the copy or sender problem to fix, and a 503 `seed_network_busy` means try again later.
    - `enabled: false` and a create answers 503 `placement_native_paused`: the platform's tests are paused, try again later.
    - Otherwise `enabled: false`: `placement_tests(operation="placement-tests-create", campaign_id=X, random_scope=True)`, or with `domain_id=...` or `inbox_id=...`. It sends the live copy to seed inboxes. A workspace gets 2 a day and 8 in 30 days: over that the call answers 429 naming the limit and when it resets, so tell the user and do not retry before then.
14. Excluded countries (check 73): `campaigns(operation="update", campaign_id=X, excluded_countries=["DE", "AT"])` with the full list (it replaces the old one).
    Leads already on the campaign from those countries are skipped from the sequencer's next pass and never count as sent. On a client's campaign that is already sending, this changes who gets mail: it needs a yes that names that client, with its source.
15. Canary: the user picks the first batch and the pace; `campaigns(operation="update", campaign_id=X, ramp_up_days=...)` or a first-days `max_emails_per_day` carries it.

## Recruiting campaigns

For a campaign with `kind` `recruiting`, add three rows under a Recruiting category:

- The campaign has a `roleId` (`campaigns` get); without the `recruiting` feature the role cannot be read, so SKIP with that reason.
- The channels match the plan: `campaign_senders(operation="get-linkedin-settings", campaign_id=X)` shows LinkedIn on for a LinkedIn-first or LinkedIn-only plan, and off for an email-only plan.
- No segment description, qualification field or step names or targets age, gender, race, religion, disability, family status or nationality. Any hit is a FAIL.

## Errors

| Error | Response |
|-------|----------|
| Campaign not found | "Campaign ID {X} not found in this workspace. Check the ID or provide a name to search." |
| MCP unavailable | "The tools are not responding. Check the connection with `health_check`." |
| 401 | "Authentication expired. Reconnect the MCP connection and re-authorize, then try again." |
| 403, or an operation not visible to this account | SKIP the dependent checks with "Not checked - not available to this account." Never retry a 404 as "not found". |
| Partial data (some calls fail) | Run available checks, mark failed sections as "Not checked - {error}" |
| plan_limit / billing errors on any tool | Surface `error.message` and recovery summary; do not retry blindly. |
