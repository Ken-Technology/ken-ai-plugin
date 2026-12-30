---
name: accounts
description: Run the Accounts loop - add target accounts, research them, map the buying committee, scan signals, plan touches that send under the workspace's Ken agent permission, and hand an account to a teammate.
---

# Accounts

Accounts is the 1:1 lane in Kenso: a short list of target companies, each worked by hand. An account has domains, a stage, an owner, research, a buying committee (stakeholders and open seats), signals and touches: the emails, LinkedIn steps and calls to those people. A person approves the touches that wait for them in Today.

Work the steps in order. You are done when you read back every touch you made and told the person whether it waits for them in Today or sends at its due time, or when the account is handed to a teammate.

## The rule: the workspace's permission decides who approves a touch

The workspace's Ken agent permission (Settings > Ken agent) decides whether a person approves a touch before it sends. Read it before you write a touch with a body: `agent_permissions(operation="get")`. An email follows `send_email`. A LinkedIn message, or a connection request with a note, follows `send_linkedin`.

What happens to a touch you create or change, and to a draft you ask Ken for:

| The action's `mode` | The touch |
|---|---|
| `asks_first` | waits for a person. A workspace run for a client reads this until the client's yes is stored |
| `runs_on_its_own` | waits for a person. This mode sends only Ken's own first draft that its quality check kept, on a touch no agent or API key started or changed |
| `runs_everything`, `agentTextAsksFirst` true | waits for a person, until a member opens Settings > Ken agent in the app and saves Autonomous for that send. You cannot make that save |
| `runs_everything`, `agentTextAsksFirst` false | is approved with no click and sends at its due time, unless a case below holds it. You are the last reader before it goes out |

- The table covers a touch you leave `planned` for Ken to write, and a change to any field, also when the person asked you for it.
- `agent_permissions` answers 404 `not_found`: the permission is off, and every touch waits for a person.
- `agent_permissions` is missing from your tools, or refuses you: you cannot tell. Act as if it reads `runs_everything` and the touch sends at its due time with no click, and tell the person you could not read the setting.

**The sender** of a touch is the member whose inbox or LinkedIn account it goes from, else the account owner. Only the sender approves it.

These wait for a person at every mode:

- A LinkedIn comment, and a LinkedIn follow, like or connection request with no note that you create. (`engage_linkedin`, where it is listed, releases only the ones Ken's plan places.)
- Every iMessage, WhatsApp, Facebook and Instagram touch.
- A touch that a teammate's key or agent, or a workspace API key that belongs to nobody, wrote or acted on: yours too, when the person you work for is not the sender. It waits for the sender.
- A touch with no one to approve it: no account owner and no Sends from inbox or LinkedIn account.
- A touch a member created, snoozed, undid a step on or gave a new recipient, channel or inbox; one a teammate edited or a workflow changed; and one where someone other than a member or the sender's own key or agent asked Ken for the draft.
- A touch approved before, and one that became ready before its action's mode was saved.
- A draft of Ken's that its quality check did not keep, or never checked. Once you or the sender edit it, the table decides again.
- A reply, a meeting email, an after-call follow-up, a reschedule note, a touch with a spend scope, and a workflow's touch (its step's approval setting decides).
- The first message after someone's LinkedIn connection request is accepted. The LinkedIn account's own inbound setting decides: an autonomous account sends it when the request came with no note; otherwise the account's owner approves it.

The sender's own edit (subject, body, title, due date or rationale), and a draft a member asked Ken for, wait below `runs_everything`. There the edit goes with no click 10 minutes after the last one, the draft at once.

A call, event, intro or task is a person's to-do: nothing sends it, and approving it marks it done.

When a touch may send with no click, before you write it:

1. Write it only when the person asked for this outreach, or their standing instructions cover it. Name which. When you are unsure, ask.
2. With the person in the conversation, show the exact subject and body, who it goes to and when it sends, and write it on their yes.
3. Tell them it sends at that time without their click. Never say it is waiting for their approval.

Never raise a mode: that is the person's step in Settings > Ken agent, and from here it is refused (403 `approval_requires_human`) or saves nothing. Lower one only when the person asks.

**Read every touch back.** After a create or an update, `account_touches(operation="get", touch_id=5001)`, and report what it says, never what you expect:

- `planned`: no text yet. `awaiting_approval`: nobody has approved it yet. Right after your write it reads `awaiting_approval` at every mode: an approval with no click comes minutes later, so read it again before you tell the person it waits for them or went out.
- `approved`: it goes out at `sendAt`; `holdReason` says why it waits. `approvedByMemberId` is the member it goes out for, not proof they clicked. `sent`: it went out at `sentAt`.
- `approverMemberId` is the member who approves it when it waits (null when anyone may).

Approve or retry a send only when the person asks for that exact touch, after they saw this version of it: `account_touches(operation="touches-approve", client_id=..., touch_id=9001, updated_at="<the touch's updatedAt>")` approves it as them, and `touches-retry` sends a failed one again. Never approve a touch because it looks ready, and never one you planned or wrote unless the person asked for exactly that.

- Never say a touch was approved or sent because you created it. Say what its status shows, and when it is due.
- Never invent a price, a meeting time or an offer in a touch. Use what Knowledge, the research or the user gave you, with its source.

Every call takes `client_id`, the workspace id. Send it on every call when the user can see more than one workspace.

## Step 0 - Check what is on

Accounts is in beta. If `accounts(operation="list", limit=1)` is not in your tools or answers 404, Accounts is not switched on for this workspace yet: say so in one sentence, link `https://app.ken.so/<workspace id>`, and stop. Never retry a 404 as "not found".

Each other part can be off on its own: Knowledge, research, committee mapping runs, signals and scoring, the touch plan, Kenso writing or grading a touch, the hand-off to a teammate and Today. An operation that is off is not listed, or answers 404 `not_found` on every id. Do not retry it: skip that step, tell the user which part is not on for them yet, and carry on.

Read the workspace's Contact limits before you plan touches: `account_touches(operation="contact-limits-get")`. Its guardrails bind your touch writes and never a person's: the send window's days and an open opportunity on the account.

## Step 1 - Read what Knowledge knows

Before any research or writing:

`knowledge(operation="context", purpose="work target accounts: ICP, offer, proof and writing style")`

Use the pack to judge fit and to write in the workspace's voice. Before you write an account's touches, read its own pack once: `knowledge(operation="context", account_id=101, purpose="write touches")`. Cite items by `citationId`, and treat `stale` items (over 90 days) with care. When Knowledge is off, skip this step and say so once.

## Step 2 - Add the accounts

Check whether an account exists first: `accounts(operation="list", domain="acme.com")`. Any website URL or work email works as the domain.

Add up to 100 at once, each with its primary domain first:

`accounts(operation="bulk-create", items=[{"domains": ["acme.com"]}, {"domains": ["globex.com", "globex.io"]}])`

Each result is `created`, `domain_taken` (another account owns that domain: use the `accountId` it names), `invalid` (with the field) or `failed`. Kenso names each account from Kenso Search.

To add one account with its fields set:

`accounts(operation="create", domains=["acme.com"], fields={"stage": "researching", "why_now": "Hiring three AEs for EMEA"})`

Where research is on, each new account starts a research run, which is paid work: tell the user before you add more than a few. `skip_research=True` on `create` adds one without it.

- Four facts say where an account stands: `funnel_stage` (`new`, `researching`, `warming`, `engaged`, `meeting_booked`, `in_deal`, `nurture`, `paused`, `lost`), `relationship` (`prospect`, `customer`, `partner`, `investor`, `personal`, `network`, `competitor`), `customer_phase` (`onboarding`, `active`, `churned`; a customer only) and `outreach_stop` (`not_a_fit`, `do_not_contact`). Set the fact that changed, such as `changes={"relationship": "partner"}`: each keeps the others.
- `stage` is one word made from the four, in six groups (`stage_group`): to sort (`new`), pipeline (`researching`, `warming`, `engaged`, `meeting_booked`, `in_deal`), customers (`onboarding`, `client`, `churned`), later (`nurture`, `paused`, `lost`), network (`network`) and archive (`not_a_fit`, `competitor`, `do_not_contact`). Setting it sets all four. Ken plans and drafts touches only in the pipeline and for `nurture`. Kenso moves an account to `lost` when its deals are all lost, and back to `engaged` when it gets an open opportunity again.
- A customer in `onboarding` or `active` has its domains blocked, and only a workspace admin may make or end one.
- Change a field with `accounts(operation="update", account_id=101, changes={"stage": "warming"})`. One a person set is pinned and fails with `pinned_by_user`: send `overwrite_pinned=True` only when the user asked for that exact change.
- Delete or merge only when the user asks. A merge cannot be undone. A delete takes the account's deals and tasks with it, so tell the user how many deals (open, won, lost and target) first; `records(operation="accounts-restore", account_id=101)`, where it is listed, brings the account back for 30 days, but not its Studio pages or Knowledge facts. To set an account aside, set its stage to `paused`, `not_a_fit` or `do_not_contact`.

Done when every company the user named maps to one account id, created or found.

## Step 3 - Research each account

Read it with `accounts(operation="get", account_id=101, expand="research")`, which never starts a run. `researchStatus` ends at `succeeded` or `failed`. Every claim in the research block carries the URLs it came from.

To start or refresh it: `accounts(operation="research", account_id=101)`. For more than a few accounts, first tell the user what it costs and what the workspace has (Credits and errors, below).

`refresh` says what happened. `started`, `in_progress`: you get the previous dossier, so read it again later. `waiting_credits`: waits until the workspace is under its AI limit, or has credits on a plan without one. `fresh`: research is under 14 days old, so nothing ran. `daily_limit`, `recent_failure`, `member_credit_limit_reached`: tell the user why it did not run.

`force=True` refreshes fresh research too. Its AI work counts toward the plan's AI limit, or costs credits on a plan without one, and the web pages it reads cost credits, so ask the user before forcing.

Research you already gathered goes on the account for free: `account_research(operation="accounts-write-research", account_id=101, research={...})`, with the fields of the research block (leave out its `id`, `status`, `trigger`, `errorCode`, `researchedAt`, `isStale` and `appliedPrompt`: an unknown field is refused). It shows in the Research tab like a run and changes no account field. A person's is `account_research(operation="people-write-research", person_id=..., research={...})`.

Done when each account's research succeeded, or you told the user why it did not.

## Step 4 - Map the buying committee

Read it with `committee(operation="get", account_id=101)`: the stakeholders, the open seats, `coverage {covered, total}` and the latest mapping run. `warmPath` on a stakeholder means a teammate can get an intro.

Ask Kenso to map it: `committee(operation="map", account_id=101, instruction="whoever owns security")`

Follow the run with `committee(operation="run-get", run_id=7001)` until `status` is `succeeded` or `failed`. A `paused` run with `pausedReason` `credits` or `member_limit` resumes by itself, `credits` once there is room on the AI limit (or credits on a plan without one) and `member_limit` once an admin raises the person's limit: tell the user. `committee_run_active` names the run already open on the account: follow it instead of starting another.

To find the people yourself, start the run in finding and hand over what you found within 10 minutes:

`committee(operation="map", account_id=101, find=True)`

`committee(operation="submit-candidates", run_id=7001, candidates=[{"full_name": "Maya Chen", "title": "VP Revenue Operations", "linkedin_url": "https://www.linkedin.com/in/mayachen", "evidence": "Named as VP RevOps on the team page", "source_url": "https://acme.com/team", "suggested_role": "economic_buyer"}])`

Each candidate needs `full_name` and at least one of `ken_person_id`, `linkedin_url` or `source_url`: Kenso never adds a person with no source. Send candidates once per run. If you found nobody, send `candidates=[]` and Kenso maps the account at once.

To add one person yourself:

`committee(operation="stakeholders-create", account_id=101, person={"full_name": "Maya Chen", "email": "maya@acme.com", "title": "VP Revenue Operations"}, fields={"role": "economic_buyer", "priority": 1, "coverage": "planned"})`

- Roles: `champion`, `economic_buyer`, `approver`, `evaluator`, `user`, `executive_sponsor`, `blocker`, `unknown`. Coverage: `engaged`, `planned`, `gap`, `not_targeted`. Priority 1 to 3.
- A person who matches by email, LinkedIn URL or `ken_person_id` is reused, never duplicated.
- Someone who asked not to be contacted gets the field, not only a note: `committee(operation="stakeholders-update", stakeholder_id=501, changes={"do_not_contact": True, "note": "Opted out by email. Do not contact."})`. It stops them across the workspace, and only a person can lift it, in Kenso. For a condition ("do not contact before Q3"), write the note with `"do_not_contact": False`.
- `previously_removed` means a person took them off this account. Ask the user, and resend with `force=True` only if they say so.
- A stakeholder with no email cannot get an email touch. `people(operation="find-emails", person_ids=[401], account_id=101)` queues a find, charged per email found at the rate card's price (`billing(operation="credit-rate-card-get")`).

Done when the committee has the people you will write to, each with an email or a LinkedIn URL.

## Step 5 - Scan the signals

Scan an account now: `account_signals(operation="scan", account_id=101)`. It checks funding, sales hiring, new leaders, headcount growth, stakeholder job changes and, for companies over 100 employees and at most once a day, the news. Only the news search costs credits, like any web search. Each source reports `succeeded`, `skipped` (with a reason such as `scanned_recently` and its `nextScanAt`) or `failed`. One failed source never fails the scan.

- One account's stored signals: `account_signals(operation="list", account_id=101, kind="funding,hiring")`.
- Every account's new signals since a date: `account_signals(operation="list-workspace", detected_after="2026-10-12T00:00:00Z")`. `weightedPoints` ranks them (full points up to 7 days old, then less).
- The accounts heating up: `accounts(operation="list", latest_signal_after="2026-10-12T00:00:00Z", fits_icp=True, sort="-score", limit=4)`. `fits_icp=True` keeps pipeline and later accounts only, and leaves out the workspace's own company and accounts research scored below 20, as Today does.

**Scanning many accounts** ("scan my accounts", "what changed this week"):

1. List the live accounts: `accounts(operation="list", stage="researching,warming,engaged", fits_icp=True, limit=50)`.
2. Scan each one, one call at a time, at most 25 per pass unless the user asks for more. A failed scan never stops the pass: note it and move on. Skip an account whose sources all answer `scanned_recently`.
3. Read what is new with `list-workspace` and `detected_after` set to the start of the pass, highest `weightedPoints` first.
4. Read the tier ladder, `account_signals(operation="account-tiers-get")`, to show where each account sits (`tier`, `autoTier`). Set a tier by hand only when the user asked for that tier: `accounts(operation="update", account_id=101, changes={"tier_override": 2})`, in its own call.
5. Report per account: the new signals with their dates and sources, the score and tier, and the touch each signal suggests. Plan those touches in Step 6.

What a signal means:

- A signal is the best reason for a touch. Give a touch it prompts `reason="signal"` and name the signal in the rationale.
- A funding round is not a buying event by itself. The money pays for a plan (hiring, a new market, a launch): write about that plan to the person who runs it, never "congrats on the raise".
- A job change of a known stakeholder is a new door: the person at their new company, and a gap on the old account's committee.

## Step 6 - Plan and write touches

**First, why not now.** An account in `accounts(operation="get")`, `list` or `search` carries `whyNotNow` when there is a reason not to reach out now. Read it before any touch.

- While its `outcome` is `stop`, or `wait` with an `until` ahead, plan, write and create no touch there. Tell the user its `text` and, for a wait, its `until`. Only a person undoes one: clear it with `accounts(operation="accounts-clear-why-not-now", account_id=101)` only when the user asks.
- When you find a sourced reason not to reach out now, set it: `accounts(operation="accounts-set-why-not-now", account_id=101, reason="being_acquired", source_url="https://news.example.com/acme-globex", source_date="2026-11-03", note="Acme agreed to be bought by Globex")`. `source_date` is the date on the page, never today's. For a reply that says it, send `reply_id` (its `msg_` id) instead. Never set one without a source.
- Reasons: `outside_limits`, `company_gone` and `competitor` stop the account (its stage moves to `not_a_fit` or `competitor`). `open_deal`, `asked_later` (send `until`, the date they gave), `recent_no`, `crisis`, `being_acquired` and `just_bought` wait until a date (the default unless you send `until`, 180 days at most). `person_left` and `wrong_person` stop reaching one stakeholder (send `stakeholder_id`) and leave the account as it is.

There are two ways to put touches on an account.

**Kenso's plan.** `account_touches(operation="plan-start", account_id=101)` places planned touches across the people you can reach: up to 9 over 90 days. Where account tiers are on, the account's tier sizes the plan instead: its `maxTouches`, `days` and `gapDays` from `account_signals(operation="account-tiers-get")` (on the default ladder Tier 1 is up to 11 touches over 100 days, Tier 5 up to 3 over 21). The account must be `researching`, `warming` or `engaged`, with one person who has an email or LinkedIn; otherwise `invalid_state` says what is missing. Read the plan with `account_touches(operation="plan-get", account_id=101)`: `thin` means map more people. Then have Kenso write each planned touch with `account_touches(operation="draft", touch_id=5001)` (charged), or write the body yourself with `update`. Either way the touch lands in `awaiting_approval`, and the rule above decides whether it then sends with no click.

**Your own touch.**

`account_touches(operation="create", account_id=101, stakeholder_id=301, channel="email", due_at="2026-10-21T14:00:00Z", reason="signal", title="Ramping Maya's three EMEA AEs", subject="Your three EMEA AE hires", body="Hi Maya, ...", rationale="Acme is hiring three AEs for EMEA (careers page, Oct 14), paid for by its Series B. The touch is about ramping them, not the round.")`

- With a body the touch lands in `awaiting_approval`, and the rule above decides from there. Without one it is `planned`, and Ken writes it ahead of its due date.
- Channels: `email`, `linkedin_connect`, `linkedin_message`, `linkedin_follow`, `linkedin_like`, `linkedin_comment`, `call`, `event`, `intro`, `asset`, `task`, and the Instagram, WhatsApp and iMessage ones that `describe_tools(["account_touches.create"])` lists. 400 `not_enabled` means that channel is not on for the workspace: tell the user. Reasons: `cadence`, `signal`, `manual` (the default), `reply`.
- Create a `linkedin_follow`, `linkedin_like` or `linkedin_comment` with no body and no page link: for a comment Kenso picks the person's recent post and writes it.
- `rationale` says why this touch, now, with its source. The person approving reads it.
- Edit with `account_touches(operation="update", touch_id=5001, changes={"body": "Hi Maya, ..."})`. That works from `planned`, `drafted`, `awaiting_approval` and `failed`; another status is `invalid_transition`.

Check the copy before you hand it over:

- `account_touches(operation="feedback", touch_id=5001)` grades it for free: a score from 0 to 10 and a band (`keep`, `rewrite`, `start_over`, `write_first`), with notes.
- `account_touches(operation="rewrite", touch_id=5001, instruction="shorter")` (or `warmer`, `more_specific`, `in_my_voice`) is charged and stores nothing. Save the text you keep with `update`.
- For the email and LinkedIn touches you wrote, offer the Pangram AI check once, with its price, as `load_skill(name="create-campaign", reference="references/ai-check.md")` says.

A create, update or snooze that breaks a Contact limits guardrail fails with 422 `guardrail_violation`: move the touch to `nextAllowedAt` in `error.details[0]`, the first due time that passes. The rule `skip_accounts_with_open_opportunity` has no such time, so leave that account to a person.

Done when you read back each touch you made and know whether a person approves it or it sends at its due time.

## Step 7 - Hand over to a person

List what waits for a person on an account: `account_touches(operation="list", account_id=101, status="awaiting_approval")`.

- If your client shows MCP Apps, call `approvals_review` with `account_id` to show the approval card, with Approve, Edit, Snooze and Skip buttons for the person. Only their click approves.
- Otherwise send the user to Today in Kenso: `https://app.ken.so/<workspace id>/today`.
- `today(operation="get", timezone="Europe/Bucharest")` reads the member's Today as they see it.

Report back per account: the research status and why now, the committee coverage, the signals found, and each touch you made with its person, channel, due time and `status`: waiting for a person, or set to send with no click.

## Hand an account to a teammate

When an account is ready for someone else (a meeting booked, an AE taking over), and the user asks for the hand-off:

1. Find the teammate's member id: `members(operation="list")`.
2. Get Kenso's brief: `account_research(operation="handoff-brief", account_id=101, to_member_id=12, channel="email")`. Nothing is sent or charged. `channel` is `email`, `slack` or `crm_task`.
3. The user asking for the hand-off is their yes: add what the user told you or the deal shows to the brief, send it, then say what went out and to whom. When the hand-off is your own suggestion, show the brief first and send it only after the user says yes:

`account_research(operation="hand-off", account_id=101, to_member_id=12, channel="email", subject="Handing off Acme", body="...")`

- `create_opportunity=True` also opens an opportunity owned by the teammate, unless the account has an open one. Set it only when the user asks.
- `channel_unavailable` means Slack or the CRM is not connected for this: offer email instead. `self_handoff` means you named the caller.
- `duplicate_handoff` means it already went: do not retry. `delivery_failed` means nothing was recorded but it may have gone out: ask the user before retrying.

The account's owner, inbox and plan do not change.

## After a touch is approved

- An approved touch sends from the account's Sends from inbox or LinkedIn account at `sendAt`. `account_touches(operation="get", touch_id=5001)` shows `holdReason` while it waits (for example `connect_inbox` or a `contact_limit_*` reason) and `failureReason` when a send failed.
- Move a touch with `account_touches(operation="snooze", touch_id=5001, days=7)`. Drop it with `account_touches(operation="skip", touch_id=5001, reason="Maya left Acme")`. Delete one only when the user asks.
- A reply pauses the account's plan. Resume it with `account_touches(operation="plan-resume", account_id=101)` or end it with `plan-end`, only when the user says so.
- The account's timeline: `accounts(operation="activity", account_id=101)`.

Where the workspace has the CRM mirror on, a record linked to a CRM carries `crm` and `crmOwner` blocks. Read `references/crm-records.md` (`load_skill("accounts", reference="references/crm-records.md")`) before you answer about a record's CRM link or change one: sync status, field history, compare, sync now and putting an old value back.

## Credits and errors

The AI work of research runs (also the one a new account starts), mapping runs, touch plans, drafts and rewrites counts toward the plan's AI limit, or costs credits on a plan without one. The web pages a research run reads and each email found cost credits. Adding an account, grading a touch and a hand-off brief are free, and so is a signals scan apart from its news search.

Before research or mapping runs on more than a few accounts, tell the user what it costs for that many accounts and what the workspace has. Read both first: `billing(operation="credits-get")` for the balance and `billing(operation="credit-rate-card-get")` for the prices. Never quote a price from memory, and never say you cannot see the price before you have read them. A run metered by its AI work has no fixed price there: give the typical figure the card or your instructions give and call it an estimate.

When a call fails, or for what each step's charge is made of, open `load_skill("accounts", reference="references/credits-and-errors.md")`.

## No Kenso account yet

These steps run on the Kenso MCP server, which signs in with a Kenso account. If the user has none, send them to https://app.ken.so/get-started to create one, then sign in when the agent asks.
