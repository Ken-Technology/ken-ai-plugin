# Enum Reference

The values behind campaign settings, prompts, segments and sequences, where each is read and how it is written. "App setting" means these tools cannot write it: the user changes it in the campaign settings in the app.

**Wire formats.** Reads use lowercase strings (`status`, `segmentationType`, `segmentationMode`, `duplicationScope`, `emailVerifiers`, `flow`, `type`, `variant`, `bodyFormat`), except the ids of AI workflows, data sources, data enrichments and email enrichments, which are numbers. Lifecycle status: [`campaign-status-enums.md`](campaign-status-enums.md).

## Campaign settings

"get" is `campaigns(operation="get")`, "status" is `analytics_campaign(operation="status")`: its `data.campaign` holds the get fields, its `data.configuration` the ones marked "status, configuration". "update" is `campaigns(operation="update")`. A schedule field that is unset is omitted.

| Read field | Read from | Values | Write |
|-------|------|-------|-------|
| `name` | get | string | update `name` |
| `contactLimit` | get, status | Caps qualified contacts with a safe email, not imports. A campaign accepts up to 10x this in profiles | update `contact_limit` |
| `sendingDays` | get | 0 = Sunday ... 6 = Saturday | update `sending_days`; on a live campaign also `sending_days_requested_by` (the client's named yes) |
| `sendingStartTime` / `sendingEndTime` | get | Local `HH:MM` | update `sending_start_time` / `sending_end_time` |
| `sendingTimezone` | get | IANA zone or `"prospect"` | update `sending_timezone` |
| `maxEmailsPerDay` | get | Greater than 0 | update `max_emails_per_day` |
| `status` | get, status | Lifecycle string | Lifecycle calls only, never update |
| `autoSchedule` / `autoScheduleWindow` | get | `true` with `auto` is the create default: every day 08:00-17:00 in each lead's time zone. Sending any sending field makes the window `custom` | update `auto_schedule` / `auto_schedule_window`; on a live campaign also `sending_days_requested_by` |
| AI workflows | `campaign_processing(operation="list-ai-workflows")` | Flow ids. `[1, 4]` at create; you attach 2 and 3, scoring attaches 6, 8 (AI Line Check) goes with 2: keep 8 when you attach 2 with a replace | `campaign_processing(operation="replace-ai-workflows", ai_workflow_ids=[...])`, a full replace |
| `duplicationScope` | get (with `effectiveDuplicationScope`), status | DuplicationScope | create or update `duplication_scope` |
| `recentlyEmailedDedupDays` | status, configuration | 1-3650, absent when off. Skips contacts emailed within the window when they are imported. For reactivation / winback | App setting |
| `segmentationMode` | status, configuration | SegmentationMode | App setting (at create or later) |
| `blockPersonalEmails` (`allowPersonalEmails` in the status configuration is the same setting the other way round) | get | bool, default true: never emails gmail / yahoo / etc. | create or update `block_personal_emails` |
| `dataSourceIds` | status, configuration | DataSource. `[17]` for search-sourced campaigns | App setting |
| `dataEnrichmentIds` | status, configuration | DataEnrichment. `[3, 4]` for website scraping (off at create) | App setting |
| `emailEnrichmentIds` | status, configuration | EmailEnrichment. Default `[3, 8]`, applied at create when omitted | App setting |
| `emailVerifiers` | get, status | Words, see Email Verification. Default: numbers 1, 5 and 7, applied at create when omitted | update `email_verifiers`, a full replace of at least one |
| `websitePages` | status, configuration | WebsitePageType words, one per page read, when enrichments 3/4 are on | App setting |
| Model overrides | `models(operation="list")` | Per flow; empty unless someone set one | The `models` configuration operations (Campaigns edit), or the campaign's AI settings in the app |

## Email Enrichment (`emailEnrichmentIds`)
- 3, 8 = the two email finders
- 5 = no longer a campaign finder: dropped when saved, and a stored 5 runs nothing
- 2, 4, 6, 7 = retired, not selectable for new campaigns

## Email Verification (`emailVerifiers`)
Reads and writes use words. The numbers below are the names to use with a client.
- 1 = the platform's own mailbox check (`kenso`)
- 5, 7 = catch-all checks
- 8, 9 = checks that run only when selected, on the workspace's own provider key and its credits
- 3, 4, 6 = retired, not selectable for new campaigns

The names `email_verifiers` takes are in `describe_tools(["campaigns.update"])`.
Never name a finding or verification provider to a client: say "email finding" and "email verification".

## DataSource
- 15 = LinkedIn company employees
- 16 = file upload
- **17 = KenSearch** (use for new search-sourced campaigns)
- 18 = leads added through the API
- 1, 14 = retired

## DataEnrichment
- 1 = LinkedIn profile, 2 = LinkedIn company
- **3 = website content, 4 = website metadata** (the website scraping pair), 5 = website screenshot
- 6 = technologies, 7 = LinkedIn posts, 8 = LinkedIn articles, 9 = LinkedIn recommendations
- 11 = LinkedIn URL discovery, 12 = company domain discovery
- 13 = profile enrichment, 14 = company enrichment

## WebsitePageType (for `websitePages`, which reads as snake_case words: `home`, `blog_articles`)
1 = Home, 2 = About, 3 = Pricing, 4 = Contact, 5 = Blog, 6 = BlogArticles, 7 = Services, 8 = Products, 9 = Testimonials, 10 = CaseStudies, 11 = Results, 12 = Portfolio, 13 = Gallery, 14 = Reviews, 15 = PrivacyPolicy, 16 = TermsOfService, 17 = Careers, 18 = Team

## CampaignListType
1 = CSV, 2 = KenSearch, 3 = CampaignImport, 4 = SavedList. `lists(operation="list")` returns them as `csv`, `ken_search`, `campaign_import` and `saved_list`.

## Flow (AI workflows and prompts)
- 1 = Qualification, 2 = Personalization, 3 = Rewriting, 4 = Segmentation, 5 = ToneOfVoice, 6 = Scoring, 8 = Line check (a workflow only, it takes no prompt)

Prompt calls take the lowercase name: `qualification`, `personalization`, `rewriting`, `segmentation`, `scoring`. `tone_of_voice` only reads back on old rows: no new prompt or workflow takes it. AI workflow writes take the ids 1, 2, 3, 4, 6 and 8.

## SegmentationType (`segments` `segmentation_type`)
- **1 = Manual**, `"manual"`: membership by filter criteria
- **2 = AI**, `"ai"`: assigned from the segment descriptions; normal sub-ICP segments
- **3 = AbTest**, `"ab_test"`: random percentage arm; pairs with `ab_test_percentage`

The Default segment (`isDefault=true`) has no type in AI mode. In A/B mode it is an AbTest arm with a percentage: the baseline.

## SegmentationMode (campaign-level)
- Same values, read as `manual`, `ai` or `ab_test` (absent when none is set). AbTest puts the whole campaign in sequence A/B mode, which only the user can turn on, in the app. Created in A/B mode, the campaign starts with the un-deletable Default as `AbTest@100`.
- `segments` create rejects `ab_test` until the mode is on, but `segments` update can convert an existing segment (Default included) before the switch.
- For a later switch, and again at launch, every active segment, Default included, must be AbTest with a 1-100 `ab_test_percentage`, summing to exactly 100. The switch also needs no manual filter criteria on any segment (steps: `error-recovery.md`, Partial failure recovery).

## DuplicationScope
- **0 = Workspace** (`workspace` on get; the app's "other campaigns" box checked): a contact already in another campaign of this workspace is a duplicate too. Never across workspaces. The default for a new campaign
- 1 = ThisCampaign (`campaign` on get; the box unchecked): dedup only inside this campaign, across all its segments. The operator convention (`configuration-guide.md`)
- Dedup inside the same campaign is on either way. A workspace-level duplicate setting overrides both values: `effectiveDuplicationScope` says what dedup actually does (`workspace`, `campaign`, `segment` or `off`).

## Wait days (confirmed)
- `waitDays` on Email N = days to wait **before** Email N sends, counted from the previous email. Email 1 is `0`, or `3` on a new campaign that goes LinkedIn first (the days they have to answer on LinkedIn).
- Follow-ups: 1-30 (a follow-up below 1 is rejected).
- Send days 0/3/7/11 are stored as **`0, 3, 4, 4`**. The sequencer reads them that way.
- The app shows each email's own stored wait above it, from Email 2 on: `0, 3, 4, 4` shows as 3, 4, 4. When the stored values are right, never shift them to match what a screen shows.
- After every push, re-read the sequence and compare the cumulative waits with the intended send days.

## Email sequence step
Read with `email_sequences(operation="segment-email-sequences-get", segment_id=...)` and write with `email_sequences(operation="segment-email-sequences-replace", segment_id=..., steps=[...])` in the same shape (snake_case or the camelCase the read returns). The write replaces the whole sequence, so carry every field from the read, and send its `modifiedAt` as `expected_modified_at`.

| Field | Notes |
|-------|-------|
| `id` | Keep it on every step you keep; a step without `id` is created, a live step left out is deleted |
| `stepOrder` | 1-based |
| `variant` | `a`-`d`; omitted is `a`. A/B arms that send to prospects: never use them as review-round versions |
| `name` | Internal label |
| `subject` | Every step carries `{{Subject Line}}` (Email 1 and follow-ups) - operator standard; do not blank follow-up subjects |
| `body` | HTML with `<p>` paragraphs; CTAs as `<a href="{{tracking_link:ID}}">display</a>` (see `html-serializer.md`) |
| `bodyFormat` | `plain` for copy you author, even with `<p>` and links; `markdown`; `html` only for full HTML emails (needs the workspace's `html_steps` feature). In numbers 1 = Plain, 2 = Markdown, 3 = Html |
| `waitDays` | See Wait days |
| `isActive` | An inactive variant does not send. Carry it from the read, so a paused variant stays paused |
| `handwrittenEnabled` | The body above the signature or unsubscribe line goes out as a handwritten letter image (needs the workspace flag `handwritten_letters`). Omitting it turns the letter off |
| `handwrittenBackground` | Letter paper: `walnut` (also null), `linen`, `kraft`, `marble`, `deckle` or `notepad` |
| `handwrittenIntro` | One-line intro above the letter, at most 200 characters, no links |
| `studioTemplateVersionId` | A pinned Studio email template; omitting it unpins the step |

## LinkedIn sequence step
Strings on the canonical calls, integers on the DTO.

| stepType | Integer | Notes |
|----------|--------|-------|
| `profile_visit` | 1 | No body, no versions |
| `connection_request` | 2 | Note at most the sequence's `connectionNoteMaxChars`: 200 when a sending account has no LinkedIn Premium, else 275 (also when Premium was never checked). Write it well under 200 with the names filled in |
| `message` | 3 | To someone not connected, the lane's first message step goes as an InMail; later message steps skip as `not_connected`. A connection request that is not accepted in time is withdrawn and ends the lane with no InMail, unless a later step has condition `not_accepted` or the campaign has `is_withdraw_enabled` false |
| `follow` | 5 | A body is never sent. No versions |
| `like_post` | 6 | Likes the newest original post from the last 30 days that takes reactions. A body is never sent. No versions |
| `endorse_skill` | 7 | 1st-degree only: place after the connection request with condition `accepted`. A body is never sent. No versions |
| `comment_post` | 8 | Ken writes the comment on the newest original post from the last 30 days. The body is optional guidance, not the comment, max 500 characters. A comment not written within 6 hours skips with `comment_unavailable`; a workspace out of credits skips with `insufficient_credits`. No versions |
| `voice_note` | 9 | Ken writes a line per lead and sends it as a LinkedIn voice note in the step's `voice`. The body is the required fallback text, sent when the voice note cannot go. Needs the workspace's `linkedin_voice_notes` flag |

The fields `voice` takes: `describe_tools(["linkedin.linkedin-sequences-replace"])`.

conditionType:
- `none` (0), `clicked` (1), `replied_positive` (2)
- `accepted` (3): the lead accepted the connection request. `not_accepted` (5): they did not within the campaign's `not_accepted_after_days`. Both need a connection request earlier.
- `engaged` (4): the prospect read or reacted to one of our LinkedIn messages. It needs a message step earlier.

`follow`, `like_post`, `endorse_skill`, `comment_post` and `engaged` need the workspace's `linkedin_engagement` flag: without it the save is rejected, and saved ones skip with `engagement_disabled` once it is off. A step with nothing to act on (no recent post, already following, not connected) skips and the lane continues.

## AI variables (`personalization` prompts)

Write one variable per call: create for a new name, update for an existing one (calls: `update-recipes.md` section 6). A variable you do not write stays; nothing is deleted unless you delete it.

- Keep names non-empty and unique per segment, case-insensitively and after lowercase snake_case normalization: "Subject Line" and "subject_line" are the same variable, and a create does not refuse the second one, so list first
- Prompts are non-empty
- Creating a variable does not attach workflow 2: check `campaign_processing(operation="list-ai-workflows")`

## Prompt writes per flow

`prompt_type` values: `system` (1: the prompts you write), `user` (2), `assistant` (3).

Every create takes `prompt_type="system"` and `confirm=False` (a 409 shows the impact; repeat with `confirm` set to true only after the user agrees), and needs `campaign_id` or `segment_id`. Full calls for `personalization` and `rewriting`: `update-recipes.md` sections 6 and 7.

Who a campaign qualifies and how it scores them is no prompt write: both are its qualification brief, `campaigns(operation="update-qualification-brief", ...)` (`update-recipes.md` section 2).

| Flow | Create fields | Scope | Notes |
|------|------|-------|-------|
| `personalization` | `name=<variable name>`, `prompt`, `order=<n>`, `to_output=True`, `to_rewrite=0` or 1, optional `fallback_if_empty`, `is_required_for_sending` | Segment | One per variable; attach workflow 2 |
| `rewriting` | `name="Rewriting"`, `prompt=<instructions>`, `order=1`, `to_output=False`, `to_rewrite=0` | Segment, or campaign | Runs only while workflow 3 is attached and a variable has `to_rewrite=1`. With no rewriting prompt left on the campaign, nothing is rewritten |
| `segmentation` | `name="Audience Description"`, `order=0` at campaign level; `name="Auto Segment"`, `order=1` with `segment_id` | Campaign or segment | Not used in the standard flow (segment descriptions drive AI segmentation) |

Update: `prompts(operation="update", prompt_id=..., changes={...}, confirm=False)` with snake_case or camelCase keys. Read: `prompts(operation="list", ...)` or `prompts(operation="get", prompt_id=...)`. Delete: `prompts(operation="delete", prompt_id=..., confirm=False)`, for every flow.

Reads are camelCase. `aiVariableKey` is set when the prompt is an AI variable, and null when it is not: `{{First Line}}` in a step matches the prompt whose key is `first_line`. `name` is then the variable's name. `toOutput` false = context only. `toRewrite` 1 = rewritten, 0 = not. `order` = execution order. `segmentId` links a prompt to a segment.

## Reply counts
Count replies as distinct contacts: people, not messages. An out-of-office (`interest` `out_of_office` on a thread) is not a reply. `interested` and `question` both count as positive. Opens are never a goal or a reported number.
