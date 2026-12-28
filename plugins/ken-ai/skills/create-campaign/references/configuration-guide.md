# Campaign Configuration Guide

**Purpose:** Background for `campaign-configuration.md`: AI workflows, evaluation, import, cost and troubleshooting. The source of truth is **live platform state** read through MCP tools.

## Campaign settings

Writable through `campaigns(operation="update", ...)`: `name`, `contact_limit`, `sending_days`, `sending_start_time`, `sending_end_time`, `sending_timezone`, `auto_schedule`, `auto_schedule_window`, `max_emails_per_day`, `ramp_up_days`, `excluded_countries` (a full replace; `[]` clears it), `duplication_scope` (also on create; it applies to imports started from then on), `email_verifiers` (a full replace), and the campaign options in `describe_tools(["campaigns.update"])`.

On a client's live campaign, any schedule or volume change needs a yes that names that client, carried in `sending_days_requested_by` (who said it, where, and when: "Jane Doe (client) on the 2026-10-19 call"). A confirmation that does not name the client is not one: ask first, and leave the change undone until you have it.

Gap-fill picks up a schedule or daily-cap change on its next pass, about every 10 minutes.

| Setting | Convention | Notes |
|---------|-----------|-------|
| `status` | (never sent) | Create always births Draft. Lifecycle calls only (`campaign-status-enums.md`) |
| `contact_limit` | confirm | From plan intent / live campaign |
| `max_emails_per_day` | **50** | Operator convention; user override allowed |
| `sending_days` | Mon-Fri, `[1, 2, 3, 4, 5]` | Weekday ints, 0 = Sunday, 6 = Saturday; send the whole list. Adding 0 or 6 to a campaign that does not send that day now needs `confirm_weekend_sending=True`, set only after the campaign owner asked for weekend sending |
| `sending_start_time` / `sending_end_time` | `"09:00"` / `"17:00"` | A campaign created without a schedule sends every day, 08:00-17:00 in each lead's time zone |
| `sending_timezone` | `"America/New_York"` | Or `"prospect"` for a window local to each lead |
| Duplication scope | 1 (ThisCampaign) | A new campaign starts at 0 (Workspace) |
| A/B (percentage) mode | app setting | Turned on in the app, at create time or later; a later switch needs every active segment, Default included, already `ab_test` with weights summing to 100, and no manual filter criteria on any segment. Arms take no AI criteria: only the sequences differ |

Data sources, enrichments and the other settings only the app can change: `campaign-configuration.md`, Defaults checklist.

**Settings-only pass:** read the campaign, show the diff against the conventions or the requested values, get the yes (the client's named yes on a live client campaign), then `campaigns(operation="update", campaign_id=..., ...)` with only the changed fields.

## AI workflows

Read: `campaign_processing(operation="list-ai-workflows", campaign_id=...)`. Write: `campaign_processing(operation="replace-ai-workflows", campaign_id=..., ai_workflow_ids=[...])`, a full replace: read first, then send every id the campaign should run. While the campaign is scheduled, launching or sending, only adding 3 and changing 6 or 8 are allowed; anything else answers 409 until it is paused. Pause only when the user asks for it, with the client's yes on a client's campaign.

| Flow | ID | Purpose | Attached by |
|------|----|---------|-----------|
| Qualification | 1 | Qualify / disqualify contacts | Campaign baseline `[1, 4]` |
| Personalization | 2 | Generate personalized content | **You**, with `replace-ai-workflows`, once the segments have AI variables (creating a variable does not attach it) |
| Rewriting | 3 | Rewrite AI-generated content | **You**, when the campaign has a rewriting prompt and `to_rewrite=1` variables; without the prompt nothing is rewritten |
| Segmentation | 4 | Sort contacts into segments | Campaign baseline `[1, 4]`; detach for Manual segments |
| Scoring | 6 | 1-10 lead fit score | `campaign_processing(operation="replace-scoring")`, opt-in |
| Line check | 8 | Grade each AI line before it is saved | **You**, together with 2; keep it unless the user asked to turn it off |

AI variables are **per segment**. Campaign-level variables are a fallback only for a segment with none of its own; they never merge. Every AI variable a segment's copy references must exist on that segment, or it is never generated for those contacts.

### Models: auto-selected by default

Do not create per-flow model configurations unless the user asks for an override on a specific flow ("use model X for qualification"). Without one, the platform picks a tuned default per flow. Changing one needs Campaigns edit; the campaign's AI settings in the app do the same.
Read the live catalog and default with `models(operation="ai-supported-models", flow=<n>)`; never hardcode model ids. Write with `models(operation="create"|"update"|"delete", ...)`.

## Evaluation and lead scoring

Qualification, segmentation and lead scoring share one evaluation call per contact: the first qualification or segmentation pass to reach a contact answers for every one the campaign has on. A manual scoring run asks only the score, and the segment when segmentation is on: a contact with no verdict still waits for the qualification pass.

- **Qualification** (workflow 1 on): one yes/no question built from the audience, qualification, and disqualification fields. The answer is yes or no with a short reason; yes stores qualified.
- **Segmentation** (workflow 4 on, at least two buildable segments): one choice over the segment descriptions, with Default listed last. A contact gets a named segment only when it clearly fits that description, else Default. An answer that names none of the segments is not stored, and the contact is tried again later.
- **Lead score**: included whenever either of the two runs, and always in manual scoring runs. Scores are 1-10 (10 = perfect fit) and do not change qualification.

**Scoring is opt-in per campaign:**
- Enable: `campaign_processing(operation="replace-scoring", campaign_id=..., is_enabled=True)`.
- Run (manual only, no automatic pass): `campaign_processing(operation="run-scoring", campaign_id=..., contact_ids=..., limit=...)`. Only qualified contacts; default limit 100, max 1000; ineligible ids count as skipped.
- Read: `campaign_processing(operation="get-scoring", campaign_id=...)` returns whether scoring is on. Scores are on each contact as `qualityScore`.
- The score uses the qualification fields plus company context. Optional `scoring_criteria` in the campaign's qualification brief add tuning ("what makes a lead good or bad"): `update-recipes.md` section 2.

Editing who qualifies in the qualification brief clears prior qualification results, so contacts are evaluated again. On a campaign that already has results, that write answers 409 with the impact first: show it and ask which they want. `confirm` set to true clears the results and runs every lead again; `keep_existing_output=true` keeps what leads have and uses the new brief from now on (it does not cover a campaign's first brief). Never set either up front.

## Search import

Every search built for a campaign is saved (the ken-search skill makes that mandatory). Load filters with `saved_searches(operation="list")`, then `saved_searches(operation="get", search_id=...)`.

- **Single list**: use the campaign's people search as `people_filters_json`.
- **Multi-list**: import each list's own people search separately, with its share of the import limit (`5 * contact_limit` in total by default, split equally unless the plan weights the lists). Never merge them into one import.
- **Never** pass an account search (`search_type="account"`) as `people_filters_json`: it resolves companies, and seeds `search(operation="people-in-accounts", account_ids=...)` instead.
- No saved search for this campaign is a gap: run the ken-search skill or ask for a saved-search id.
- A receipt (202) or a timeout is not a finished import: poll `contact_imports(operation="export-status", job_id=...)` until it ends, then report each list's counts. The import call: `campaign-configuration.md`, Step 8.

Get multi-list right the first time: `lists(operation="delete", list_id=...)` fails while a list still has contacts, and there is no bulk contact wipe. To fix a mixed import, convert segments to Manual filters on the existing contacts instead of planning a clean re-import.

## Cost optimization

Say the cost before you run a step on more than a handful of contacts. Never state a price you did not read from the workspace's own billing in this conversation.

| Step | Spends |
|------|--------|
| Search import, then enrichment (email finding and verification) | Credits |
| `campaigns(operation="resume")` on a Draft campaign and the AI workflows it starts | AI work: the plan's AI limit, or credits on a plan without one |
| `prompts(operation="test", ...)` | AI work per sample |
| `campaign_processing(operation="run-scoring", ...)` | AI work per contact |

**Quote the campaign before it spends.** `billing(operation="credit-estimates-create", client_id=..., kind="campaign", campaign_id=318)` prices the campaign as it is configured; add `target_leads=500` to price another lead count, and use `kind="leads"` with `lead_count=500` before the campaign exists. It charges nothing. Never work a price out yourself.

Say the answer's `quote` as one line, credits first: `About <credits> credits · $<dollars> · usually <low> to <high> · <percent>% of your AI limit`. `quote.balance.sufficient` says whether the workspace has the credits. AI work that the plan's AI limit pays is a percent of that limit, never dollars. When `quote` is null or missing, give the estimate's `display` text and say it is an estimate. How to fill each part: `references/costs.md`.

Ways to spend less:

- **Right-size the import.** Not every imported contact becomes a lead: some do not qualify and some have no email to find. Plan for 2-3x more raw imports than the valid emails you need; the default limit, `5 * contact_limit`, leaves room for that. Trust an estimate's own numbers over this rule when you have them.
- **Keep the default email finding (`[3, 8]`) and verification (`[1, 5, 7]`).** Change them only when the user asks. Never name the providers behind these ids to a client.
- **Prefer Manual segments when industry, title or geo filters are enough.** They cost nothing; AI segmentation is AI work on every contact.
- **Limit segments.** 2-4 is typical; each adds a sequence and a variable set to maintain.

## Troubleshooting

- **A Search import fails**: confirm the filters come from `saved_searches(operation="get")` (a people search, not an accounts search) and that the campaign id exists, then read the job with `contact_imports(operation="export-status", job_id=...)`. A 400 `unknown_filter_fields` means the saved search holds a key Search does not take, and the message names it: surface it and ask before rebuilding without it; never strip and retry silently. More: `error-recovery.md`, Import retry notes.
- **Low qualification rate (under 25%)**: review the criteria with knowledge-setup's `qualification` playbook (they may be too strict), broaden the search filters with the ken-search skill, or sample-test on imported contacts (`prompts(operation="test", campaign_id=..., flow="qualification")`, which spends AI work).
- **Segment writes fail**: names must be unique, and Default is never renamed or deleted. Percentage weights sum to 100. An AI segment saves without a description but is then matched on its name alone, so always write one.
- **A prompt write fails**: the prompt text cannot be empty, and every create takes `flow` and `campaign_id` or `segment_id` (pass both for a per-segment prompt). A 409 with an impact preview means the write would refresh AI results: show it and ask which they want. `confirm` set to true clears the results and runs every lead again; on an update, `keep_existing_output=true` keeps what leads have and uses the new prompt from now on. Never set either up front.
- **Variables exist but nothing generates**: workflow 2 is not attached (`campaign_processing(operation="list-ai-workflows")`). Attach it as in AI workflows above.
- **Workflows do not start**: read `checks` from `campaign_processing(operation="get-workflow-readiness", campaign_id=...)`. Every AI variable the copy uses needs a prompt, `{{Subject Line}}` included (knowledge-setup `prompt-writer`).
- **Wait days look wrong in the dashboard**: check the stored `waitDays` first (`0, 3, 4, 4` for send days 0/3/7/11). Never shift stored values to match the UI (`enums.md`, Wait days).

Lifecycle calls (launch, pause, resume, archive) run only on the user's explicit request, and launch is the user's decision after verify passes. Never set `status` through `campaigns(operation="update")`.
