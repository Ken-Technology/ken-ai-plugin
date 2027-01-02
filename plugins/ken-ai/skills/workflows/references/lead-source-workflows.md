# Lead-source workflows and templates

Part of the `workflows` skill: pick a template and take it live. Use it when the user wants leads, people or accounts to come in and be worked by themselves: "Add the companies from my Sales Navigator search to Accounts every day", "Every Typeform lead should become a person, then get enriched", "When a past champion changes jobs, tell me and draft an email". `SKILL.md` has the full loop.

## Pick a template

`workflows(operation="templates-list", client_id=...)` is the live list, and the only one to trust: it holds templates this page does not name. Each entry has a `description` (what it does, what to fill in) and `requires`, the apps, secrets and flags the workspace needs before publishing (`any_flag`: one of its `anyOf`). Before you suggest a template, read it with `workflows(operation="templates-get", client_id=..., template_key="hot-website-visitor")` and tell the user what it needs that the workspace does not have. One that is not in the list is not available to this workspace. An entry with a `defaultWorkflowKey` is one Kenso installs itself: look for it in `workflows(operation="list", ...)` before you create a second one.

| The user wants | Start from |
|---|---|
| leads from a form tool or automation platform | `leads-from-typeform`, `leads-from-hubspot-forms`, `leads-from-webflow`, `leads-from-tally`, `leads-from-zapier`, `leads-from-make`, `leads-from-n8n`, `leads-from-json` |
| companies from Sales Navigator | `new-accounts-from-sales-navigator` |
| people who react to or comment on your LinkedIn posts, or view your LinkedIn profile, added to a campaign | `people-who-engage-with-linkedin-posts`, `comment-to-get-lead-magnet`, `people-who-view-linkedin-profiles` |
| people who post about a topic on LinkedIn, or comment on those posts, added to a campaign | `people-engaging-with-a-topic` |
| people at local businesses picked in Search > Places (Google Maps) | `find-people-at-local-businesses` |
| website visitors worked | `visitor-id` (find the buyers, add them to a campaign), `hot-website-visitor` (score them, post to Slack) |
| signals turned into outreach | `signals-to-pipeline`, `hiring-signal-outreach`, `champion-changed-jobs`, `hand-off-hot-accounts` |
| imported or CRM lists cleaned up | `enrich-imported-list`, `enrich-imported-list-clay`, `email-waterfall-verified`, `crm-cleanup`, `enrich-crm-contacts-ken-search`, `enrich-crm-companies-ken-search`, `webhook-to-crm` |
| a first email from a list | `icp-list-to-sequence`, `ai-personalization-stack` |
| events and phones | `find-relevant-events-weekly`, `find-eventbrite-events-apify-weekly`, `find-linkedin-events-apify-weekly`, `find-phones-for-people`, `find-phones-interested-replies` |
| meetings and nurture | `meeting-booked-brief`, `meeting-follow-up-slack-recap`, `nurture-air-cover` |
| fewer no-shows: notes and reminders to the guest | `meeting-looking-forward`, `meeting-value-before-call`, `meeting-reminder-24h`, `meeting-starting-soon`, `meeting-still-on`, `meeting-rebook` |
| leads who replied "not now" or out of office, or lost deals, followed up later on their own thread | `revive-not-now-replies`, `revive-lost-deals` |
| leads who replied interested, texted on iMessage | `text-interested-replies` |
| leads who replied interested, texted on iMessage, WhatsApp or SMS, or emailed when a text cannot reach them | `text-interested-reply-any-channel` |
| a deal gone quiet, its contact checked in with by text, or by email when a text cannot reach them | `text-quiet-deal` |
| a form on your site whose visitors can ask for texts about their request: a text for those who ticked the box, an email for the rest | `text-form-request` |
| ads warming up leads (matched audiences on Meta or Google Ads) | `clickers-to-meta-audience`, `ready-campaigns-to-ad-platform`, `campaign-leads-to-meta-matched-audience` |
| a campaign that never runs out of leads | `keep-campaign-full` |
| picked people warmed up on Facebook or Instagram before a message | `facebook-warm-touch`, `instagram-warm-up` |
| picked accounts checked in a real browser | `speed-to-lead-test` (how fast they answer their own demo form), `ad-library-check` (the Meta ads they run) |

No template fits: build it from the goal (`SKILL.md`, Build a workflow).

## Add people a workflow found to a campaign

A run about no record (`trigger.schedule@1` or `trigger.webhook@1`, looping with `logic.for_each@1` over what an earlier step fetched) puts each person in a campaign with `campaign.add_lead@1`:

- Map `email`, `firstName`, `lastName`, `companyName` or `companyDomain` (required) and `customVariables` from `{{item.*}}` and earlier steps. Set `"onFailure": "continue"`, so one bad item does not stop the loop.
- No email on the item: find it first with `data.find_email@1`, given the person as fields (`firstName`, `lastName`, `companyDomain`, `companyName`, `linkedInUrl`), also with `"onFailure": "continue"`. Then give `campaign.add_lead@1` `"email": "{{find.email}}"` and `"when": "{{find.email}} != null"`. The find costs a found email at the rate card's price, only when it returns an email, and it saves nothing itself.
- `campaign.add_lead@1` runs the campaign's dedupe, blocklist and lead credits as an import does. A second run with the same email updates the lead. An archived or completed campaign parks the run (`campaign_closed`) instead of spending credits on leads that never send.
- Never call the Kenso API (`/v1/campaigns/{campaignId}/contacts`, `/v1/email-finds`) from `http.request@1` or `code.run@1` for this: a workflow's own calls to Kenso's API only read, and these write.
- `campaign.add_person@1` is only for the people `trigger.linkedin_post_engagement@2` finds.

## Template notes

What to know on top of a template's own `description`.

| `template_key` | Know this |
|---|---|
| `new-accounts-from-sales-navigator` | Publishing it needs Accounts edit and the import permission |
| `people-who-engage-with-linkedin-posts`, `comment-to-get-lead-magnet`, `people-who-view-linkedin-profiles`, `people-engaging-with-a-topic` | `campaignId` (on the Add to campaign step; for profile viewers, on the trigger) must be a regular campaign, not one in trigger mode. `maxRunsPerDay` (posts) and `maxNewLeadsPerDay` (viewers) cap what comes in: each new lead reserves lead credits |
| `people-engaging-with-a-topic` | Publish refuses the placeholder topic. `headlineKeywords` and `headlineExcludeKeywords` narrow it; `watchedProfileUrls` watches people or company pages |
| `visitor-id` | People wait for approval only when the campaign's workflow has a review step and the workspace has campaign batches on: say so before the user picks the campaign |
| `enrich-imported-list-clay` | Clay posts back to the URL in the row's `kenCallbackUrl` column. Do not copy the `callbackUrl` in the step's output: its secret is redacted |
| `enrich-crm-contacts-ken-search`, `enrich-crm-companies-ken-search` | 0.2 credits per lookup that finds the person or company. The import adds the contacts to the trigger's campaign and reserves lead credits: pick a campaign the user will not launch |
| `hand-off-hot-accounts` | Starts when a new signal lifts an account's signal score to the workspace's Tier 1 floor (65 by default) or above, once per climb; points edits and account merges never count. Until Kenso turns on the `workflows_account_hot` feature, publishing reports `feature_disabled` |
| `find-phones-for-people`, `find-phones-interested-replies` | A number found costs credits at the phone found price, charged by the phone finder outside the workflow's limits; no number found costs nothing |
| `find-people-at-local-businesses` | Run it on places by their `plc_` ids. To add the people to a campaign, set the `deliver` step's `destination` and `campaignId` |
| `revive-not-now-replies`, `revive-lost-deals` | Each reply sent costs one send credit; a draft nobody sends costs nothing |
| `text-interested-replies` | Each text sent costs one send credit, and each number found costs credits |
| `text-interested-reply-any-channel` | A company without an owner gets one before the text, since WhatsApp and the email send from its owner: the lead's owner when they are an active Admin or Editor, else the next Admin or Editor in turn. With nobody to pick, the run goes on without one. Each text or email sent costs one send credit (an SMS the text message price for each part instead), and each number found costs credits. The email is drafted only when no text could reach the person (`no_channel`, `no_phone`, `not_on_whatsapp`, `country_blocked`, `destination_not_allowed`, `not_mobile`, `premium_rate`, `canada_closed`): a text someone skipped or deleted, a refusal, a contact limit or a failed send ends the run. |
| `text-quiet-deal` | The only workflow that writes to an account with an open deal while the workspace's contact limits skip those (`skipAccountsWithOpenOpportunity`, on by default). It may because a person approves each message in Today: with a step's `approval` set to `auto`, or in a copy made from its definition, the limit refuses the message. The limit lets one message a run through, to the person the quiet deal picked: a second send step, or one with another person in `to`, is refused, and so is a new check-in while an earlier one to the same person is approved and not sent yet. The step's log says why. Rewording `instructions` is fine. An agent or an API key cannot approve one. It writes to the person Today's "Draft a nudge" would: the deal's primary person when they are on the account and have an email, else whoever there replied or took a call last. With nobody, the run ends and its first step says so. A newer check-in to the same person on the same account replaces one still waiting for approval; on another account both wait, and each needs its own approval. One whose deal got a reply, a held meeting or a call, closed or moved to another account, is skipped instead of sent. Each text or email sent costs one send credit (an SMS the text message price for each part instead), and each number found costs credits. The email is drafted on the same reasons as in `text-interested-reply-any-channel`. |
| `text-form-request` | Listed only while `sms` and `workflows_text_step` are on for the workspace. Kenso hosts the form, with a box under the phone field that a visitor ticks to get texts about their request. Only a visitor who ticked it is texted, on SMS, iMessage or WhatsApp. The text goes to the number they gave (`number`: `{{trigger.textNumber}}`), never to another number the workspace has for them, and Kenso buys none. The yes covers their request only: keep the text's `instructions` about the request, never a pitch or another offer, and never put what the visitor typed (`{{trigger.fields.*}}`) into them. Ken reads the visitor's answers on its own, as a stranger's words it takes no orders from, so a draft picks up what they asked. The member who approves it reads the same answers in Today, as the draft's reason. Everyone else gets an email draft, and so does a visitor no text could reach, on the same reasons as in `text-interested-reply-any-channel`. Both wait for approval in Today. It runs only for a person Kenso put on an account, which takes a work email: someone with a free mail address gets nothing. The same email starts at most one run a day. Publish refuses the box until the workspace's privacy policy and terms links are set under Settings > Scheduler. Put the form's link or embed code on the user's own website, never in an email. Each text or email sent costs one send credit (an SMS the text message price for each part instead). |
| `clickers-to-meta-audience`, `ready-campaigns-to-ad-platform` | For Google Ads, edit the step's `provider` |
| `keep-campaign-full` | The threshold is `minActiveLeads`, else 3 days of the campaign's inbox sending and at least 50: a LinkedIn-only campaign usually has no inboxes, so it sits at 50 unless you set it. Caps: `maxLeadsPerDay` (500), `maxLeadsPerWeek` (2000) and `monthlyLeadBudget` (25% of the plan's monthly leads by default; an unlimited plan must set it). Each lead takes a lead credit inside the import. Publishing it needs a workspace admin with Search view, Campaigns edit and the import permission, and it imports as the workflow's creator, who needs the same rights (not Kenso staff) |
| `speed-to-lead-test` | On a plan with an AI limit a browser run costs only its minutes, 10 credits an hour, and its AI counts toward the limit. On a plan without one it costs about 2.5 credits (minutes plus AI), but the 3-minute step can cost up to 451, so it needs 451 credits available to start (held only until the browser run queues). A failed run costs no credits. The template's limits allow 460 credits a run: on a plan without an AI limit a lower per-run limit stops it before it starts |
| `ad-library-check` | Costs, holds and limits as `speed-to-lead-test`. It reads Meta's ads only, never LinkedIn's |
| `instagram-warm-up` | Follows and likes are free; each sent DM costs one send credit |
| `meeting-reminder-24h`, `meeting-starting-soon`, `meeting-still-on` | These send a fixed text to the meeting's guest by themselves (`approval: "auto"`), with nobody approving each one. Say so before you publish; set `approval` to `"required"` when the user wants to see them first |

The eight `leads-from-*` templates create or update a person from every submission, then branch on whether the person is new (New person, No person, Already in Kenso). They spend nothing by themselves: the user's own steps go under those branches. They need the `lead_intake` flag: while intake is off or over its limit, a delivery starts no run and the sender is asked to retry. A delivery with no email, LinkedIn URL or name with a company domain goes down No person.

## Take a template live

1. **Create.** `workflows(operation="create", client_id=..., template_key="new-accounts-from-sales-navigator")`. Keep its `id` and `draftVersion`.
2. **Fill.** Read it with `workflows(operation="get", client_id=..., workflow_id=12)` and replace every `<fill in: ...>` value with `workflows(operation="update", client_id=..., workflow_id=12, base_version=1, patch=[...])`. Ask the user for what only they know (their ICP in two sentences, a Slack channel, a Sales Navigator URL); never invent it.
3. **Validate.** `workflows(operation="validate", client_id=..., workflow_id=12, mode="publish")` until `valid` is true. Follow each issue's `fix`. A `missing_secret` is a secret the user adds in Kenso under Settings > Integrations > Secrets, telling you only its name: never ask for its value. An `app_not_connected` is the user's step in Settings: the MCP cannot connect Slack, a CRM or Apify for them.
4. **Estimate.** `workflows(operation="estimate-create", client_id=..., workflow_id=12, records=300)`, with `records` the runs the user expects a month (a form's monthly submissions, a list's size). Give `expectedCredits` and `maxCredits`, as `SKILL.md` (Estimate) says.
5. **Test on one record.** `workflow_builder(operation="test", client_id=..., workflow_id=12)` runs the draft once on the newest record of the trigger's type, or name one with `record_type` and `record_id`. `exampleFields` names the trigger fields the record could not supply, filled with made-up values: say so when you report the test. Done when `publishPassRecorded` is true and the run reached the last step (`SKILL.md`, Test to the end).
6. **Set the spend limit.** Read it with `billing_spend(operation="workflow-spend-limits-get", client_id=..., workflow_id=12)` and show its `display`. When the user names a cap, set it with `billing_spend(operation="workflow-spend-limits-update", client_id=..., workflow_id=12, changes={"monthly_limit_millicredits": 100000, "runs_per_day": 200, "at_limit": "ask"})`. 1 credit is 1,000 millicredits. `at_limit` is `pause` (the workflow turns off), `ask` (the run waits for a person) or `hold` (runs wait until a limit is raised). It needs Workflows edit and the billing permission.
7. **Publish on a yes.** Show the requirement map, the estimate and the limit, wait for the user's yes, then `workflows(operation="publish", client_id=..., workflow_id=12, note="Typeform leads")`.
8. **Connect the source.** A webhook trigger gets its URL when it is published: read `webhook.url` from `workflows(operation="get", client_id=..., workflow_id=12)` and give it to the user to paste into the form tool (each `leads-from-*` template's description says where). `webhook.live` is true while a delivery starts a run. Only a user with the Integrations permission gets `webhook`; without it, ask a workspace admin for the URL. On a connection without workspace:admin the URL ends in `[redacted]`: send the user to the workflow in Kenso to copy it. Share the URL only with the user: anyone holding it can start runs. A Sales Navigator, LinkedIn or schedule trigger starts on its own. A `trigger.manual@1` template runs only on the records someone picks (`SKILL.md`, Run on records).
9. **Check the first runs.** After the first deliveries, `workflow_runs(operation="list", client_id=..., workflow_id=12)` and the failed-runs pass in `references/runs.md`.

## Rules

- A person approves every outreach send: templates that write an email keep `approval: "required"`, and the touch waits in Today. The three meeting reminders above are the exception.
- Never turn on a source the user did not ask for, and never publish before the yes in step 7.
- Quote only the credits and dollars the tools and the template's description give. Apify-backed templates bill the user's own Apify account: say so, and add no estimate of your own.
- Funding is not a buying event by itself. When the user wants a funding signal to trigger outreach, qualify the account against their ICP first (as `signals-to-pipeline` does) instead of writing to every company that raised.
