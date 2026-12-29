---
name: create-campaign
description: Build a cold email campaign from plan to launch-ready - plan, audience, segments, strategy, copy, review, AI variable prompts, settings and prelaunch checks - with a person approving every gate.
---

# Create a campaign

This skill takes one campaign from "build a campaign for this ICP and offer" to a Draft campaign in Kenso that is ready to launch. It ends with a PASS or FAIL report and a link where the user launches the campaign themselves.

The work runs in stages. Each one ends at a gate where a person says yes, and has a reference with its full rules: open it when you reach the stage, and follow it.

## The rules

- **A person approves every gate.** Draft in the chat, show it, and write to the platform only after an explicit yes. Never launch, send, test-send, pause, resume, delete or restore anything on your own. Launch is the user's button, after verify passes.
- **A client's live campaign needs that client's yes.** Any schedule, volume, pause or sequence change on a client's campaign that is already sending needs a yes that names that client, with its source (who said it, where, when). Without it, leave the change undone and say what you need.
  Pass the source in `sending_days_requested_by` on `campaigns(operation="update", ...)`.
- **Never invent.** No prices, times, offers, pay, case studies, metrics or lead magnets that the company's own material, the research or the user do not show. Ask, or leave it out.
- **Replies, not opens.** Goals and results are replies, positive (interested) replies and clicks. Replies are distinct contacts; an out-of-office is not a reply; opens are never a goal or a reported number.
- **The deliverability rules decide tracking, format and inboxes.** Kenso's six rules are in the `deliverability-guard` skill's `rules.md` reference: quote them as written. Format follows the recipient's mail provider (rule 3, set in `campaign-configuration` Step 2a); step 1 to Google recipients follows rule 4 (`email-copywriting`). Amendment A1 wins where it differs: a plain text email never carries a click-tracking link, so copy for a plain text campaign types each address as text (`www.example.com/apply`).
- **No open tracking.** Asked to turn it on, decline and give rule 1 as written: "Campaign emails never carry an open-tracking pixel. Opens are not tracked and are never reported."
- **No vendor names to clients.** Never name the email-finding, verification or sending providers behind Kenso. Asked which company sends the mail, say Kenso names mailbox types, not the companies behind them, and give rule 6 as written: "Mailbox types a client can buy: Google, Outlook and SMTP." An inbox on a sending-provider account the workspace connected itself keeps the name the workspace gave it.
- **A structural copy change is a new version.** On a live campaign, improved copy replaces the live steps and is checkpointed as a version. Never add it as a Variant B: variants are live A/B arms that send.
- **A save over existing emails names the copy you read.** Send the read's `modifiedAt` as `expected_modified_at` with every `email_sequences(operation="segment-email-sequences-replace", ...)` and `email_sequences(operation="replace", ...)`. 409 `stale_write` means someone changed the emails after your read, and nothing was saved: read again, make the change on that copy, and send it with the new `modifiedAt`. When the text you are changing is no longer what the user approved, show the new before and after first. Never send the old steps again, and never leave the field out to get the save through. Leave it out only when the read says there is no email sequence yet.
- **Pass the user's request with every sequence save.** `email_sequences(operation="segment-email-sequences-replace", ...)`, `linkedin(operation="segment-linkedin-sequences-replace", ...)` and their campaign-level forms take `instruction`: the request behind the change, in the user's own words when you have them ("make step 2 shorter"). Kenso keeps it with the edit, marked as reported by you. Leave it out when no person asked; never invent one.
- **A funding round is not a buying event.** Write to the plan the money pays for, never "congrats on the raise".

## Step 0 - Preflight

1. **Workspace.** `workspace(operation="list")` once. When the user can see more than one workspace, ask which one and send its id as `client_id` on every call.
2. **Can this caller build campaigns?** If `campaigns(operation="create")` is missing, or a write answers 403 `permission`, the user's role cannot: stop with one sentence and send them to https://app.ken.so/<workspace id>/campaigns. A 404 on every id means a feature is off or hidden for this caller, not that the data is missing: stop that part and never retry it.
3. **What is on** depends on the workspace:

| Part | Needs | When it is off |
|---|---|---|
| Campaign notes saved in Knowledge (plan, strategies, voice cards) | the `knowledge` feature | keep the notes in the chat and say they are not saved |
| A campaign for a role | the `recruiting` feature (`roles`) | a campaign without a role, or stop |
| LinkedIn steps | LinkedIn accounts connected | email-only campaign |
| Placement tests | Delivery view to read them, Delivery edit to start one (never a client seat). On Kenso's seed network paid plans only: 10 a day and 60 in 30 days (2 and 8 while trialing), 3 a day per sending inbox; elsewhere 2 a day and 8 in 30 days per workspace | the check reports "not checked" |
| HTML steps (never step 1 to Google recipients, deliverability rule 4) | the `html_steps` feature | plain steps (the default) |

4. **New or existing.** If the user names an existing campaign, read it with `campaigns(operation="get", campaign_id=...)`, then `segments(operation="list", campaign_id=...)`, and go to "Picking up a campaign" below.
5. **Credits.** Imports, enrichment and a campaign's AI work spend credits or the plan's AI limit. Before a step that spends on more than a handful of contacts, read the cost with `billing(operation="credit-estimates-create", kind="campaign", campaign_id=...)` (`kind="leads"` with `lead_count` before the campaign exists) and say it from the answer's `quote`. Never state a price you did not read from a tool in this conversation. On `plan_limit` or `billing` errors, show `error.message` and `error.recovery.summary` and stop that step; never retry blindly.
   How to word a quote, and any other cost question ("what will this cost", "where did my credits go"): `references/costs.md`.

## Opening a stage reference

`load_skill(name="create-campaign", reference="references/<stage>.md")`, where `<stage>` is the name in the table below (for example `campaign-planning`). A stage reference names its own supporting references (enums, copy rules, templates): open those from this skill the same way.

Search is the `ken-search` skill. Qualification and AI variable prompts are playbooks of the `knowledge-setup` skill: `load_skill(name="knowledge-setup", reference="references/qualification.md")`, and the same with `references/prompt-writer.md`. They load in every workspace, also one without the Knowledge feature, where `knowledge-setup` is not listed. For a workspace with no company research yet, its `references/client-research.md` builds it before stage 1.

## The stages

A stage is done when its output exists and its gate has passed.

| # | Stage | Open | Produces | Gate |
|---|---|---|---|---|
| 1 | Plan | `campaign-planning` | One ICP, one offer and CTA, the segment mode and segments; a Draft campaign | The user approves the plan before `campaigns(operation="create")` |
| 1a | Offer (optional) | `lead-magnet` | Lead magnet ideas when the offer is weak or missing | The user picks one, or keeps the offer |
| 2 | Audience | `ken-search` skill, then knowledge-setup's `qualification` | A saved search with its count, and the saved qualification brief | The user approves the filters and the count |
| 3 | Segments | `segmentation` | The Default description and every planned segment (AI, manual or A/B arms) | The user approves the descriptions before any write |
| 4 | Strategy, per segment | `campaign-strategy` | The sequence blueprint and the AI variable list | The user approves the strategy |
| 5 | Copy, per segment | `email-copywriting` | The segment's live sequence, as approved, with tracking links | The user approves the copy before the push |
| 6 | Review, per segment | `email-review` | A score of 1 to 5, and the fixes | 4.5 or more and the user's yes; after 3 rounds below 4.5, the user decides |
| 7 | AI variable prompts, per segment | knowledge-setup's `prompt-writer` | The personalization prompts, with sample outputs | The user approves the samples |
| 8 | Configuration | `campaign-configuration` | Settings, schedule, AI workflows, the import, inboxes | The user approves each setting change and the import |
| 9 | Verify | `verify-campaign` | A PASS or FAIL report in the chat | The user launches, or asks for fixes |

Run stages 4 to 7 for every segment, Default included: leads that fit no other segment land in Default and still get email.


### 1. Plan

Gather the context first. `knowledge(operation="context", purpose="plan a cold email campaign")` returns the company files, instructions and writing style in one call; the `Company overview` file there says what the company does. When that file is not there, or the call is refused or answers 404 (Knowledge is off), read `companyContext` from `workspace(operation="get", workspace_id=...)` instead.
Ask at most 3 questions, in one message, only when the offer or audience is unclear.

The plan is 1 broad ICP + 1 offer + segments. A different person (title, buying process) or a different offer is a different campaign. Segments are sub-ICP groups that get tailored messaging, never messaging tests; testing whole sequences is the A/B (percentage) mode. Every email asks for the real offer, Email 1 included.

After the yes: `campaigns(operation="create", name=..., contact_limit=...)`. A campaign is always born Draft, with a Default segment. With Knowledge on, save the plan as the campaign's Knowledge file, `Campaign plan - <campaign name>`.

### 1a. Offer (optional)

Open `lead-magnet` when the user has no clear offer, or the offer is a demo nobody asked for. It proposes lead magnets the client can actually deliver.
Copy names a lead magnet only once it exists.

### 2. Audience

Load the `ken-search` skill to build the filters, check the count against the plan's size (5,000+ contacts unless the user set a target) and save the search.
Then open knowledge-setup's `qualification` playbook to write who qualifies and who does not; it never restates a search filter. The import itself happens in configuration (stage 8), after the copy is ready.

### 3. Segments

Open `segmentation`. Prefer manual segments when the split is a hard filter (free); AI segments when it needs judgment; A/B arms only for a whole-sequence test. Update the existing Default, never create one. The user turns on A/B mode in the app; the reference says when.

### 4. Strategy (per segment)

Open `campaign-strategy`.
The blueprint gives each email its goal, wait days, hook, proof and CTA, and each AI variable its name, source, length and fallback. Wait days are the days before an email sends: send days 0/3/7/11 are wait days 0/3/4/4.
AI variables may use only the company website's main page, the LinkedIn company page and the LinkedIn profile.

### 5. Copy (per segment)

Open `email-copywriting`. Draft in the chat, against the reference's lint contract and its supporting references (gold standard, spam words, sound human).
After the yes, create the tracking links (none for an address typed as text in a plain text campaign) and write the live sequence with `email_sequences(operation="segment-email-sequences-replace", segment_id=..., steps=[...])`, plus `expected_modified_at` when the segment already has emails.

### 6. Review (per segment)

Open `email-review`.
It scores the copy 1 to 5 against the rubric: word bands, four first-line checks, the bridge rule, spam-word tiers, merge fields and a prompt for every AI variable. List each failure with its fix.
Below 4.5, rewrite with stage 5 and review again, at most 3 rounds, then the user decides.
Fixes on a live sequence are a full replace of the live steps, then one `email_sequences(operation="save-version", segment_id=..., name=...)` per segment.
The app's version history lists segment versions: when the user wants the round to show there, also call `segments(operation="save-version", segment_id=...)`, which queues a sequencer refresh on a live campaign (the configuration stage's `update-recipes.md`, section 8a).

### 7. AI variable prompts (per segment)

Open knowledge-setup's `prompt-writer` playbook. Every AI variable in the copy (`{{Subject Line}}`, `{{First Line}}`, `{{PS Line}}` and the rest) needs its own personalization prompt, saved one call per variable, and tested on sample leads with `prompts(operation="test", campaign_id=..., flow="personalization", segment_id=...)`.
A variable you do not touch stays as it is: nothing is removed unless the user asks to remove it.

### 8. Configuration

Open `campaign-configuration`. Apply the settings the plan needs (contact limit, schedule, daily cap, AI workflows), run the search import into the campaign, keep open tracking off and set plain text by the deliverability rules once the leads' mail providers are known (Step 2a). Give the user the list of what can only be set in the app. Starting the AI workflows (`campaigns(operation="resume", ...)` on the Draft campaign) starts paid AI work (the plan's AI limit, or credits on a plan without one): run it only on the user's yes.

A campaign created from here has no sending inboxes, and launch refuses it until it has some. Ask which inboxes to use, then set them with `campaign_senders(operation="replace-inboxes", campaign_id=..., inbox_ids=[...])` (Step 2b), or the user assigns them at https://app.ken.so/<workspace id>/campaigns/<campaign id>.

### 9. Verify

Open `verify-campaign`. It is read-only: `campaigns(operation="get-launch-readiness", campaign_id=...)`, the full checklist (segments, sequences, prompts, workflows, settings, tracking links), the prelaunch gate (domain authentication, inbox status, placement, schedule and caps, merge fields render, a 50 to 200 lead canary) and a list audit (duplicates, blocklist, free mail, unverified emails). Each check reports PASS, FAIL, WARN, INFO or "not checked" with the reason. Fixes go back to the stage that owns them, after a yes. Then hand the user the campaign at https://app.ken.so/<workspace id>/campaigns/<campaign id> to launch it themselves.

## Picking up a campaign

Start at the first stage whose output is missing:

| What you find | Start at |
|---|---|
| No campaign, or no approved plan | 1. Plan |
| A Draft with only Default, no saved search | 2. Audience |
| Search and qualification done, segments missing | 3. Segments |
| A segment with no sequence | 4. Strategy for that segment |
| A sequence never reviewed | 6. Review |
| AI variables in the copy without a personalization prompt (`prompts(operation="list", campaign_id=..., segment_id=..., flow="personalization")`) | 7. AI variable prompts |
| Everything written, never verified | 9. Verify |

A campaign that is already sending is not a build: copy changes there are a new version of the live steps (stage 6 rules), and any schedule, volume or pause change needs the client's named yes.

## Change a segment's filters

To narrow who a campaign targets (only the US, only some titles), change its manual segment's `filter_criteria`. Nothing else in the build runs again.

Only a manual segment (`segmentationType` `manual`) holds filters: `update` refuses `filter_criteria` on an `ai` or `ab_test` segment, and an AI campaign's Default is `ai`. To narrow such a campaign, create a manual segment, `segments(operation="create", campaign_id=..., name=..., segmentation_type="manual", filter_criteria={...})`, give it an email sequence, then run step 5. The leads it does not match stay in Default and keep sending while Default is active.

1. Read the segment: `segments(operation="get", segment_id=...)`, or `segments(operation="list", campaign_id=...)` to find it. On a manual segment, `filterCriteria` `{}` or missing means no filters yet: a valid start, not a failed read.
2. Build the whole object, since an update replaces every filter and clears a key you leave out: copy every current key, then add or change yours. CEOs in the United States, on a segment that already filters on headcount: `{"companyHeadcount": {"min": 11, "max": 200}, "titles": ["CEO", "Chief Executive"], "profileCountries": ["United States"]}`. `describe_tools(["segments.create"])` lists the keys, all camelCase.
3. `titles` keeps a contact whose job title contains any of its values, ignoring case. `profileCountries` (the person's country) and `companyHqCountries` (the company's headquarters) match the stored text exactly, case included: `"US"` matches nothing where contacts store `United States`, and one campaign can hold a long and a short spelling. Read a few contacts with `contacts(operation="list", campaign_id=..., fields=["country", "headquartersCountry"])` and list every spelling they use.
4. Check the count with `segments(operation="preview", campaign_id=..., segment_id=..., criteria={...})`, then send the same object with `segments(operation="update", segment_id=..., filter_criteria={...})`.
5. The segment reassigns its leads only after `segments(operation="process-filters", campaign_id=..., segment_id=...)`.

## Recruiting campaigns

There is one kind of campaign to create. A campaign with a role writes to candidates for that role, and its `kind` reads `recruiting`; one without works as it always has, and its `kind` reads `sales`. Give a campaign its role with `role_id` on the create call, or later with `campaigns(operation="update", campaign_id=..., role_id=...)`, and send no `kind`: the role sets it. A role needs the `recruiting` feature. When you cannot tell whether the user is hiring, ask "Is this for a role you are hiring for?", and never ask which kind of campaign they want. The plan, segments, copy, review, configuration and verify stage references each have a Recruiting campaigns section: follow it at that stage.
The offer is the role, the ask is a reply or a short call, LinkedIn goes first unless the user names one channel, and nothing is ever planned, segmented or written on age, gender, race, religion, disability, family status or nationality.

## What this skill cannot do yet

- Domain authentication is read from the last stored DNS snapshot (`domains(operation="get-health", domain_id=...)`, one domain per call), not checked per message.
- No tool answers "do we already hold these people" for a whole list across the workspace, only for one email at a time. Verify reports the overlap as "not checked".

## Report back

After each gate, one short status: the stage, what was written (ids), what waits on the user. At the end: the campaign id and name, each segment with its sequence and review score, the AI variables per segment, the settings applied and the ones left for the app, the verify report, and the link to launch.

## No Kenso account yet

These steps run on the Kenso MCP server, which signs in with a Kenso account. If the user has none, send them to https://app.ken.so/get-started to create one, then sign in when the agent asks.
