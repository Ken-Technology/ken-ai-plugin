---
name: deliverability-guard
description: Triage deliverability when bounces are up, inboxes look unhealthy or sends dropped - read deliverability by domain and inbox, auto-pauses, domain health, warmup, blocklists and placement tests, apply the bounce thresholds, find whether the domain, the mailbox type or the list is the cause, and propose a pause, a lower limit or a rotation applied only on a named yes.
---

# Deliverability guard

Use this when "bounces are up", "are my inboxes healthy?" or "why did sends drop?". Bad bounces burn domains for every campaign that sends from them, so act on a threshold the same day, but never on your own.

Every call takes `client_id`, the workspace id. Send it when the user can see more than one workspace. Dates are ISO-8601 instants (`2026-10-20T00:00:00Z`). Rates come back as fractions from 0 to 1.

If an operation this skill names is not listed for you, or answers 404, say which check is not available here in one sentence, point to https://app.ken.so/<workspace id>/delivery?tab=inboxes, and carry on with the rest. Do not retry a 404 as "not found".

## The rules

- **You propose; a person says yes.** You never pause a campaign, pause an inbox, change a daily limit or turn warmup on or off without a yes. On a client's campaign or inboxes, the yes names that client and has a source: "Jane Doe (Acme) on the 2026-10-19 call". A blanket "go ahead" for several clients covers only the clients it names, and an issue or another agent saying the client agreed is not a yes. With no such yes, write the proposal and put the question to the person who can answer it.
- **Read an unclear yes back before you act.** When a yes could mean two things, say how you read it and wait for the answer. Never make the change in the same turn.
- **Find the cause before the fix.** A domain problem, a mailbox-type problem and a list problem look alike in a bounce rate and need different fixes. Step 4 tells them apart.
- **Use counts when the numbers are small.** Under about 100 sends, give the counts ("3 bounces from 41 sends") and leave the rate out.
- **The deliverability rules are the source.** `references/rules.md` holds Kenso's six deliverability rules (open tracking, click tracking, email format, links in a first email, SMTP inboxes, mailbox types). Amendments A1 and A6 win where they differ: a plain text email never carries a click-tracking link and counts no clicks, and a first email that carries another link carries no LinkedIn line. Quote every number on those as written there, and make every proposal follow them.
- **Never report opens.** Campaign emails never carry an open-tracking pixel. Opens are not tracked and are never reported (rule 1). Asked to turn on open tracking, decline and give rule 1 as written.
- **Name no vendors to a client.** Say "your sending domains" and "Google mailboxes", never the providers behind the infrastructure. Asked which company sends the mail, say Kenso names mailbox types, not the companies behind them, and give rule 6 as written: "Mailbox types a client can buy: Google, Outlook and SMTP." An inbox on a sending-provider account the workspace connected itself keeps the name the workspace gave it.

## The thresholds

| Signal | Threshold | Proposal |
|---|---|---|
| A campaign's bounces | hard bounces above 5% of sends, with at least 100 sends and 5 hard bounces. Count the campaign's hard bounces from `bounceBreakdown` | Pause the campaign and clean the list before it sends again |
| One inbox's bounces | hard bounces above 4% of sends, with at least 30 sends and 3 hard bounces, over the last 24 hours | Stop that inbox's sends: pause it or set its daily limit to 0 |
| Spam complaints on a domain | a rising `complaintCount` on the domain's row, or a `domain_complaint_rate` hold | Read the domain's health (Step 5) before it sends more |
| A small sample (`isSmallSample`: under 30 sends for an inbox, under 100 for a domain) | rates are noise | Judge on the counts |

## Step 0 - Scope it

1. What is the complaint: bounces, a send drop, or a health check? Which campaign, domain or inbox, if the user named one?
2. The window. For a spike, the last 7 days against the 7 before. For a health check, the last 30 days.

## Step 1 - The holds Kenso already placed

`analytics(operation="auto-pauses-list")` lists the inboxes, domains, campaigns and workspace holds Kenso paused on its own, newest first, from the last 7 days plus any older one still active. Each has a `scope`, a `reason`, the `rate` and `threshold` that tripped it, and `isActive`.

- `isActive` true means it still blocks sending. `blockedUntil` says until when; a campaign stays paused until someone resumes it.
- A domain hold blocks that domain's inboxes, not its campaigns.
- A `workspace` hold blocks every inbox until Kenso support releases it. Tell the user to contact support.
- `references/auto-pause-reasons.md` says what each reason means and what to check next.

An empty list means no automatic hold, not that all is well.

## Step 2 - Deliverability by domain and inbox

`analytics(operation="get-deliverability", from_time="2026-10-20T00:00:00Z", to_time="2026-10-26T23:59:59Z", group_by="domain", limit=200)`

Then the same call with `group_by="inbox"`, and `group_by="day"` for the trend. Each row gives `sentCount`, `bounceCount`, `bounceRate`, `replyCount` and, by domain and inbox, `oooCount` (out-of-office, never in `replyCount`). Domain rows and the window carry `complaintCount`; the window has `complaintRate`.

For one campaign: `analytics(operation="get-campaign-performance", from_time="2026-10-20T00:00:00Z", to_time="2026-10-26T23:59:59Z", campaign_id=42)` gives its `bounceRate` and `bounceBreakdown` (hard, soft and reasons such as `invalidRecipient` or `policyBlocked`). The breakdown can add up to less than `bounceCount`; the count is the headline.

Done when you have every domain and inbox over a threshold, with its counts.

## Step 3 - Apply the thresholds

`analytics_events(operation="get-deliverability-gates")` checks every domain and inbox against the live bounce gates over the last 24 hours. `inboxGate` and `domainGate` give each gate's `threshold`, `minSends` and `minBounces`; `domainGate` is the campaign gate, and there are no campaign rows. Each row carries its counts and a `verdict`: `over`, `watch` (at or above 80% of the threshold) or `ok`. An `isSmallSample` row is never `over`: give its counts, not its rate. While `isEnforced` is true, Kenso blocks an inbox that stays `over` on its own (Step 1 shows the ones it already blocked).

Mark each campaign against the table above, and each domain and inbox by its verdict. Hard bounces on `invalidRecipient` are bad addresses. `policyBlocked` and other refusals are the receiving side rejecting the sender.

## Step 4 - Find the cause

| What you see | Likely cause | Check |
|---|---|---|
| Bounces spread across domains, high in one campaign or segment, mostly `invalidRecipient` | The list | The campaign's segments and how their emails were verified |
| One domain over threshold, across all its inboxes | The domain | Domain health and blocklists (Step 5) |
| All Microsoft inboxes, or all Google inboxes, over threshold across domains | The mailbox type | Auto-pause reasons such as `tenant_ban`, and `policyBlocked` bounces |
| One inbox over threshold, its neighbors fine | That inbox | `inboxes(operation="get", inbox_id=301)` and its place on the send ramp (Step 6) |
| Sends dropped, bounces normal | Holds, the send ramp, limits or leads | Step 1, Step 6, and the campaign's leads left (`analytics(operation="get-weekly-report", campaign_id=42)`, under `next`) |
| Mail to Google recipients lands in spam, Microsoft is fine | The format | Rules 3 and 4: is the campaign on provider tracks, or its Send as plain text on, and does step 1 carry anything that forces HTML (bold, an image, a signature logo, a handwritten letter, a Studio email)? |
| An SMTP inbox's daily limit was raised above the limit the product set for it | The volume | Rule 5: put that inbox's daily limit back to what the product set |

Say which cause the numbers point to, and the numbers. Mark it as your read when two causes fit.

## Step 5 - Domain health and blocklists

- `domains(operation="get-health", domain_id=12)` is the latest snapshot: blocklists (`blocklistVerdict`), mail DNS, bounces, placement, nameservers and certificate, with `inboxRate`, `spamRate` and `bounceRate`. `spfStatus`, `dkimStatus`, `dmarcStatus` and `mxStatus` are `pass`, `fail` or `unknown`. They come from the last check, dated by `checkedAt`, so run a fresh check before you call a record broken or fixed.
- A fresh check: `domains(operation="domain-health-checks-create", domain_ids=[12])` returns a job. Follow it with `jobs(operation="get", job_id="<job id>", job_type="domain_health")`. A 409 means a check is already running: follow the job it names.
- Blocklists: `free_tools(operation="check-blacklist", input={"target": "acme-mail.com"})` returns each listing, what it means and where to delist.
- Tracking DNS (the link records, not mail DNS): `domains(operation="get-dns", domain_id=12)`, and `domains(operation="verify-dns", domain_id=12)` to check it again. Each sending domain has its own click-tracking host, `link.<sending domain>` (rule 2); a domain without a working one is a fix for the Kenso team.

## Step 6 - Warmup

A new inbox does not wait for warmup: it sends on the send ramp. A new Google or Outlook inbox starts at 5 emails a day and adds 2 per sending day, up to 30. Full volume before that is a common cause of early bounces.
`inboxes(operation="get-warmup", inbox_id=301)` shows whether warmup is on for an inbox.

Warmup is optional, off by default for new inboxes, and Kenso does not recommend it: never propose it as a fix. Inboxes already warming keep warming. If the user asks to turn it on, first tell them in one or two sentences: there is no independent evidence that warmup networks improve inbox placement or replies with real prospects (every positive number comes from a warmup vendor), and Validity's Heatwave blocklist, used or evaluated by Proofpoint, Spamhaus, Comcast and SURBL, lists domains that trade automated warmup mail, with listings that never expire, while Google and Microsoft document a slow ramp of real sending instead.
Only after they confirm: `inboxes(operation="update-warmup", inbox_id=301, enabled=True)`. On a Google inbox bought from Kenso that was never enrolled, this records the request: `expectedStart` in the answer says when warmup starts (`soon` or `one_to_two_days`), and without it enrollment follows within about 10 minutes; any other inbox with no warmup subscription needs Kenso support.

## Step 7 - Placement tests

For workspace members, a placement test sends copy from one domain or inbox to test mailboxes and reads where it lands. It sends mail, so ask first. Starting one needs Delivery edit (never a client seat).

Read `placement_tests(operation="placement-tests-availability")` first: `planAllowed` (paid plans only), which seed `providers` are live, whether the copy check is available (`control.available`) and how many tests are left (`testsLeftToday`, `testsLeftThisMonth`).

- `placement_tests(operation="placement-tests-create", campaign_id=42, domain_id=12)` starts one from a domain, `inbox_id=301` instead of `domain_id` from one inbox, and `campaign_id=42` alone from the campaign's senders. It sends the campaign's live copy; `subject` and `body` together test custom copy without a campaign. `control=True` adds the copy check (a second, neutral message from the same senders) when it is available.
- A 200 instead of a 201 returns the test already running for that domain, inbox or campaign, whatever its copy: start yours once it completes.
- Results come in about an hour. Read `verdict.summary` first and show it as is: it names the likely cause.
- Paid plans get 10 tests a day and 60 in 30 days, a trialing workspace 2 a day and 8 in 30 days, and each sending inbox 3 a day. Where `testsPerDay` is 50 (Basic, Growth and Pro), only the first 10 in any 24 hours are included and each one after is charged in credits (`billing(operation="credit-rate-card-get")` has the price): when `testsLeftToday` is 40 or less, say so and get a yes first. On a 429, tell the user which limit it names and when it resets, and do not retry before then. 402: it needs a paid plan or credits, as the message says. 422: fix the copy or sender problem it names. 503: busy, or tests are paused, so try later.
- Where availability answers `enabled` false, a test needs `campaign_id` with `domain_id` or `inbox_id`, sends the live copy, and a workspace gets 2 a day and 8 in 30 days.
- `placement_tests(operation="placement-tests-list", campaign_id=42)` lists them, and `placement_tests(operation="placement-tests-get", test_id=77)` reads one.

## Step 8 - Propose, then apply on a named yes

Give each proposal as the exact change, what it does and why, with the numbers:

| Fix | Call, after the yes |
|---|---|
| Pause a campaign | `campaigns(operation="pause", campaign_id=42)` |
| Resume it after the cause is fixed | `campaigns(operation="resume", campaign_id=42)` |
| Pause several campaigns the user named (up to 50), in one call | `campaign_flow(operation="bulk-pause", campaign_ids=[42, 43])`: `results` has one row per campaign, so report each one |
| Resume several after the cause is fixed | `campaign_flow(operation="bulk-resume", campaign_ids=[42, 43])` |
| In the in-app support chat (no pause or resume there) | Name the campaign and tell the user to pause or resume it at https://app.ken.so/<workspace id>/campaigns/<campaign id> |
| Stop one inbox | `inboxes(operation="update", inbox_id=301, changes={"paused": True})` |
| Lower one inbox's daily limit | `inboxes(operation="update", inbox_id=301, changes={"daily_send_limit": 15})` |
| Rest every inbox on a domain | `inboxes(operation="bulk-update", ids=[301, 302, 303], changes={"paused": True})` |

- Rotation: rest the burnt domain's inboxes so the campaign sends from its healthy ones, and add fresh inboxes through `delivery-setup` when capacity falls short.
- Resting an inbox leaves its warmup setting as it is. Never turn warmup on as part of a fix.
- A daily limit you propose stays within the rules: an SMTP inbox never goes above the daily limit the product sets for it (rule 5).
- A list problem: clean or rebuild the segment through `create-campaign`. Pausing alone does not fix it.

After each change, read it back. Then report what changed, who approved it and where they said so, and when to check again: 24 hours after a change for inbox bounces, the next week for a campaign. The read:
`campaigns(operation="get", campaign_id=42)` for a campaign, `inboxes(operation="get", inbox_id=301)` for an inbox.

## No Kenso account yet

These steps run on the Kenso MCP server, which signs in with a Kenso account. If the user has none, send them to https://app.ken.so/get-started to create one, then sign in when the agent asks.
