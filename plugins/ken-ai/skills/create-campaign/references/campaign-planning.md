# Campaign Plan Skill

Plan one campaign: **1 broad ICP** + **1 offer** + **multiple segments**, sub-ICP groups that each get more relevant messaging. After the user approves the plan in chat, create one Draft campaign and store the plan in the campaign's Knowledge file (or, without Knowledge, keep it in the conversation).

The plan keeps a single top-level `# {Campaign Name}` H1. That name is the campaign's name.

## Segmentation Modes

A plan uses exactly one mode:

| Mode | What it is | Use when |
|------|------------|----------|
| **`ai`** (default) | Segments are sub-ICP groups (industry, title, stage, signal), each with tailored messaging. AI assigns leads by segment description. | The broad ICP splits into groups that need judgment to tell apart |
| **`manual`** | Same idea, but leads are assigned by hard filters (industry, title, size, geo). Free. | The split is filterable. Prefer it over `ai`; use `ai` only when filters cannot express the split |
| **`percentage`** | A sequence A/B test: segments are random arms with weights, each running a totally different sequence. | Testing whole sequences, structures, or offers on one audience |

- In `percentage` mode the arms get weights, not criteria. All weights, Default included, are integers summing to exactly 100, and Default is the control arm.
- Testing one step (its subject, hook, CTA, or PS) needs no mode: campaign-strategy and email-copywriting add step variants inside any mode.

## Required Context

Load everything available before planning:

1. **Workspace** - resolve `client_id` with `workspace(operation="list")` once per conversation; on a multi-workspace error, retry with the explicit `client_id` the error lists.
2. **Company context** - `knowledge(operation="context", purpose="plan a cold email campaign")` returns the company files, instructions and writing style in its `stable` part; the `Company overview` file there says what the company does. When that file is not there, or the call is refused or answers 404 (Knowledge is off), read `companyContext` from `workspace(operation="get", workspace_id=...)` instead. Older workspaces may still hold research as workspace files (`research.md`, `notes.md`): anyone with Knowledge view can read them with `files(operation="list")` and `files(operation="content", file_id=...)`. Never save there.
3. **Offers** - the Knowledge file `Lead magnets` in the workspace's top folder, when it exists (`knowledge(operation="list", q="Lead magnets")`, match the exact name, then `knowledge(operation="get", file_id=...)`).
4. **Files the user provided** - briefs, transcripts, case studies.
5. **Past campaigns** - `campaigns(operation="list", client_id=...)`, and when relevant their plan files: `knowledge(operation="list", tag="campaign-<campaign id>")`, then `get`.

If there is no research and the user gave no context, offer to run client-research (part of knowledge-setup) first. When the client has no strong offer, run the lead-magnet stage first.

**When the offer or audience is unclear**, ask the user at most 3 questions, all in one message. Otherwise draft the plan with sensible defaults and state your assumptions.

## Planning Principles

### 1. Campaign Size
When the user or the calling agent sets a lead target, size the plan to it. Otherwise each campaign targets at least 5,000 contacts: combine small audiences or broaden targeting rather than creating tiny campaigns.

### 2. Segments Are Sub-ICP Groups, Not A/B Tests
Outside `percentage` mode, segments never test messaging angles against each other.

**Split by:** sub-industry ("Healthcare SaaS founders" vs "FinTech SaaS founders"), title ("CEOs" vs "VP Marketing"), company stage ("Seed" vs "Series A-B"), or behavior ("hiring SDRs" vs "using a competitor"). A funding round is not a buying event: plan to what the money pays for (hiring, a launch, a new market), never to the raise itself.

**Each segment gets** messaging tailored to its pains and language, proof that matches its context (a case study, similar companies), and CTAs that fit its buying process.

**Not segments:** "Guarantee hook", "Pain agitation", "Social proof". Test a hook with step variants inside a segment, a whole angle with `percentage` mode arms, so segment analytics stay clean (you learn which sub-ICP responds).

### 3. Separate Campaigns
- **A separate campaign**: a fundamentally different person (title, buying process), a different offer (another product or lead magnet), or a vertical that needs its own offer, value prop or buying process (Healthcare vs Insurance; DTC vs B2B SaaS; Enterprise vs SMB).
- **A segment**: the same type of person in a different context (B2B SaaS founders by vertical).

### 4. Default Segment
Every campaign is created with a Default segment. Plan it like any other segment: it catches every qualified lead that fits no numbered segment, and gets its own angle and sequence. Never leave it without a sequence: leads that fall through still need email. It later binds to the existing Default row (`isDefault=true`), never a new one.

### 5. Designing Segments for AI Assignment
Assignment is one choice question per lead over the segment descriptions. Make it easy:
- 1-5 audience segments plus Default, with mutually exclusive, self-contained descriptions. Each names its own observable signals (titles, company type, industry cues, size, geo) and never refers to another segment.
- Default is a genuine catch-all: a lead that only partly fits a named segment, or has too little data to tell, lands there too.
- Keep the broad-ICP wording consistent across qualification, segments, and scoring: one evaluation reads all three.

### 6. Multi-list Targeting and Manual Segments
A campaign can hold several search imports (campaign lists). When the broad ICP spans groups that should stay separable (e.g. SaaS founders + agency founders):
1. Plan separate filters per group in ken-search, not one OR of every industry, unless the user wants one blended list.
2. Import each list separately into the same campaign; split volume half/half by default or by the user's weights.
3. Qualification still covers the union (SaaS **or** agency); it does not replace the list split.
4. Record in the plan: `Import mode: multi_list`, the list shares, and the segmentation mode.

### 7. Campaign Goals
Every plan names an **Email Goal** (positive replies, clicks, or both) and an **End Goal** (meetings, trials, sign-ups, demos). E.g. positive replies -> meetings booked; clicks -> free-trial sign-ups. Opens are never a goal or a metric.

### 8. Copy & CTA Conventions (carry into every segment)
State these in the plan so they flow to campaign-strategy, email-copywriting, and email-review:
- **The offer drives every email.** Every email closes by asking for the actual offer (demo, walkthrough, call, sample), **including Email 1**. Never open with a soft diagnostic question as a fake CTA.
- **Short and punchy.** Email 1 is 50-80 static words, follow-ups 30-60 (one value-stack email may reach about 100), and the whole body 40-180 words.
- **No salesy follow-up endings.** The final email never announces itself ("Last note from me", "just following up").
- **Variable + signature format.** AI variables use double braces around a Title Case name. Every email signs off `{sender_first_name} {sender_last_name} - [linked client company]`. When the person who sends has a stated job title, put it in the plan as one sentence, "The sender signs as <title>.": without it the copy signs with no title. `{sender_signature}` is deprecated.

## Plan Contents

The plan covers: campaign name, date, executive summary, client context, Email and End goals, the offer and the exact CTA, the broad ICP, the audience (key search filters, estimated lead count, import mode), qualify and disqualify rules (short; never restating filters), the copy conventions, the segmentation mode, and the segments. Each segment (Default first) has a sub-ICP, an angle, relevant proof, and a 2-6 step sequence outline. Percentage-mode arms carry a weight and a sequence hypothesis instead.

Every offer, price, guarantee, case study and metric in the plan comes from the research or the user. Never invent one; a lead magnet goes in the plan only when it exists or the client agreed to build it.

Full templates (AI mode, percentage mode, improvement-driven) and the plan file's layout: `references/plan-template.md`.

## Workflow

1. **Gather context** (above).
2. **Identify opportunities** - what hasn't been tested, what might work better.
3. **Size the market** - count the audience: `search(operation="search-people", body={<filters>, "page": 1, "pageSize": 1})`, reading `totalResults` (filter keys in the ken-search skill). Adjust the ICP until it fits the target.
4. **Draft the plan in chat**, with segments (or arms) for the mode.
5. **Get explicit approval** before any platform write.
6. **Create the Draft campaign and store the plan** (below).
7. **Hand off** with the `campaign_id` (Handoff below).

## Create the Draft Campaign (MCP)

Campaigns are always born Draft; never set a status.

```
campaigns(
  operation="create",
  name=<plan H1 campaign name>,
  contact_limit=<desired contacts>,
  client_id=<client_id>
)
```

Report the `campaign_id` and where the plan is stored. Workflows and data sources are set later, by the campaign-configuration stage. The Default segment already exists; segmentation updates its description later. For a percentage-mode plan, the user turns on A/B test segments in the app: these tools cannot switch the mode. The app accepts it only once every active segment, Default included, is an `ab_test` arm and the weights sum to 100, so the segmentation stage prepares the arms on the Draft first and then asks the user to turn the mode on.

## Store the Plan

- **Workspace with Knowledge** (`knowledge` feature on): ONE Knowledge file per campaign, named `Campaign plan - <campaign name>`, in the workspace's top folder (the folder named after the workspace: `knowledge(operation="folders-list")`), tagged `campaign-plan` and `campaign-<campaign id>`.
  1. Look for it first: `knowledge(operation="list", tag="campaign-<campaign id>")`. Never create a second one.
  2. None: `knowledge(operation="create", folder_id=<top folder id>, name="Campaign plan - <campaign name>", body=<plan markdown>, tags=["campaign-plan", "campaign-<campaign id>"])`.
  3. Found: `knowledge(operation="get", file_id=...)` for its `version`, then `knowledge(operation="update", file_id=..., base_version=<version>, body=<plan markdown>)`. To change one section only, send `section={"heading": "<heading text>", "body": ...}` instead of `body`: it replaces that heading's content and keeps the rest. A stale `base_version` answers `version_conflict`: get the file again and redo the edit.
- **No Knowledge** (the `knowledge` operations are missing): show the plan in the conversation and say plainly it is not saved in the workspace. Do not save it anywhere else. Do the same when the top folder's `canEdit` is false or create answers 403, and add that a workspace admin can save it in Knowledge.

The same file holds the later stages' notes, each under its own `##` heading: `## Search Filters`, `## Strategy - <segment name>` per segment, `## ICP Voice Card - <segment name>`, and `## Improvement log`. The parts that run (segments, sequences, prompts, settings) are always saved on the campaign itself.

## Handoff

The stages of `create-campaign` build the campaign in this order, each on the same `campaign_id`. ken-search is a skill of its own; qualification and prompt-writer are playbooks of `knowledge-setup` (`load_skill(name="knowledge-setup", reference="references/<playbook>.md")`, which loads in every workspace); every other stage is `load_skill(name="create-campaign", reference="references/<stage>.md")`:

1. **ken-search** - build and save filters; adds `## Search Filters` to the plan
2. **qualification** - save the qualification prompt
3. **segmentation** - update Default and create segments (AI, manual, or percentage arms)
4. **Per segment, Default included**: campaign-strategy (writes `## Strategy - <segment name>`) -> email-copywriting -> email-review -> prompt-writer (the AI variable prompts)
5. **campaign-configuration**, then **verify-campaign**

A person approves the launch. No stage sends, test-sends or launches on its own.

## Improvement Context

When the conversation carries prior campaign learnings (`prior_learnings`, `trigger: "analytics"`, or `analytics_context`), build the new plan on them: lead the summary with what worked and failed, refine or expand sub-ICP segments or test a new offer, never repeat a failed angle unmodified, and log the link in the `## Improvement log` of the source campaign's plan. Check reply classification and bounces before you call an angle a failure. Detection, the context object, planning modes, and the log format: `references/improvement-context.md`.

## Recruiting campaigns

A recruiting campaign (`kind` `recruiting`, with a `roleId`) fills one role. Read the role with `roles(operation="get", role_id=<role id>)` (staff, or a workspace with the `recruiting` feature; anyone else reads the role on its page in the app). The plan has the same shape, with these changes:

- Offer: the role pitch. The title, the hiring company, the place and remote policy, the pay range when the role has one, and one concrete reason the job is good (scope, team, stack). Never invent pay or perks.
- Call to action: a reply, or a short call with the recruiter. Never a demo, a trial or a meeting about buying.
- Audience: the people who could do the job, described by what a profile shows. Search for them with the ken-search skill's Recruiting campaigns section.
- Qualification: the role's must-haves, as in the Recruiting campaigns section of knowledge-setup's `qualification` playbook. Nice-to-haves never disqualify.
- Segments: angles for why someone would move, as in the segmentation stage's Recruiting campaigns section.
- Channels: by default LinkedIn first (a connection request with a short note, then a message once they connect), then work email only when LinkedIn did not reach them. Plan the email steps as that fallback: every email must make sense to someone who never saw the LinkedIn messages. When the user asks for one channel, plan that channel only: email only means work email steps and no LinkedIn steps, LinkedIn only means the LinkedIn steps and no email.
- Size: a candidate count the user gives ("up to 25 candidates") is the campaign's `contact_limit`. It caps what is sourced, so an audience larger than the count is fine: never narrow the audience, or a place the user named, to fit it.
- Never plan on age, gender, race, religion, disability, family status or nationality.
- Never plan a product pitch for a role.

A draft gets its role from `role_id`: on the create call above, or later on `campaigns(operation="update", campaign_id=..., role_id=...)`. Send no `kind`: the role sets it. The builder link the role-intake skill shares gives the draft its role too.

## Errors

On an `error.category` of `plan_limit` or `billing`, show `error.message` and `error.recovery.summary`; never retry blindly. An operation that is not listed for you, or answers `not_found` on every id, is off for this workspace: say so in one sentence, carry on without it, and never retry it.
