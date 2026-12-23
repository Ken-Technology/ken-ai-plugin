---
name: campaign-diagnosis
description: Diagnose a campaign - how it is doing, why replies dropped, or how two campaigns compare. Checks reply classification first, then sending, bounces, human clicks, steps and segments, and proposes one change. Also reads experiment findings.
---

# Campaign diagnosis

Answer how a campaign is doing, why replies dropped, or how two campaigns compare. Follow the steps in order, and end with one change to try and the reason for it.

This skill only reads. Hand a copy change to `campaign-improvement`, and a sending, bounce or inbox problem to `deliverability-guard`. Both ask the user before they write anything.

Every call takes `client_id`, the workspace id. Send it when the user can see more than one workspace.
Dates are ISO-8601 instants (`2026-10-01T00:00:00Z`). Rates come back as fractions from 0 to 1.

## The rules for numbers

- A reply is a person, not a message: every count here is distinct contacts. Out-of-office is not a reply.
- Never report opens. Campaign emails carry no open-tracking pixel, so opens are not tracked.
- Put the counts next to every rate: "2.1% reply rate (21 of 1,004 contacted)". With fewer than about 100 contacted, give the counts and leave the rate out.
- Missing data is N/A, never 0. A metric that did not load is unknown, not zero.
- Clicks are human clicks: use `clickCount` and the returned `clickRate`. `botClickCount` counts scanners and never shows interest. An email sent as plain text counts no clicks: where `clicksTracked` is `false` the campaign sends as plain text, so say that is why clicks are not tracked, never judge it by them, and give any count there as partial.
- Say what the numbers show first. Then say what you think caused it, and mark that part as your read.

## Step 0 - Find the campaign and the window

1. `campaigns(operation="list", q="Acme")` finds the campaign by name. `campaigns(operation="get", campaign_id=42)` gives its status, schedule and launch date.
2. The default window is the last 30 days. For "why did replies drop", compare two windows of the same length: the last 14 days against the 14 days before.
3. When the user compares a Kenso number with another tool and names neither the dates nor the tool, ask both in one question before you read, such as "Which dates, and which CRM are you comparing with?". Then read both sides for those dates.

If an operation this skill names is not listed for you, or a campaign the user named answers 404, stop and say: "I can't read that campaign's analytics from here. You can see it in Kenso at https://app.ken.so/<workspace id>/campaigns/<id>." A 404 means the campaign is not in this workspace or the read is not on for you. Do not retry it, and do not tell the user the campaign does not exist.

## Step 1 - Check reply classification first

When replies are not being classified, the interested count reads near zero while real interest sits in the inbox. Check it before you blame copy or targeting.

`analytics(operation="get-reply-classifications", from_time="2026-10-01T00:00:00Z", to_time="2026-10-27T23:59:59Z", campaign_id=42, by_segment=True)`

`totalCount` is the people who replied, `interestedCount` the positive ones, and `counts` splits them by class (`interested`, `not_interested`, `out_of_office`, `automated`, `unclassified` and others). Each person counts once.

- Replies are `totalCount` minus the `out_of_office` count.
- Classification is behind when `unclassified` holds a large share of the replies, or when a campaign that had interested replies shows none for several days while replies keep arriving. Spot-check with `threads(operation="list", campaign_id=42, interest="unclassified", limit=20)` and read a few.
- If it is behind, stop the diagnosis there. Tell the user the positive-reply numbers for this window are not reliable, give the reply count, and say the Kenso team needs to look at classification. Do not explain a drop the classifier made.

## Step 2 - Did it send?

`analytics(operation="get-campaign-performance", from_time="2026-10-01T00:00:00Z", to_time="2026-10-27T23:59:59Z", campaign_id=42, group_by="day")`

Read `sentCount` and `contactedCount` by day. A reply drop that follows a send drop is a sending question, not a copy question.

This read is email only, so a LinkedIn-only campaign shows 0 sent here. For a campaign with LinkedIn on, make the same call with `channel="linkedin"` too before you judge its sends. Never restart a campaign because of its email stages.

- Status: a paused, completed or errored campaign stops sending.
- Holds: `analytics(operation="auto-pauses-list")` lists what Kenso paused on its own (inboxes, domains, campaigns), with the reason and the rate that tripped it. `isActive` true means the hold still blocks sending.
- Leads: a campaign with no leads left stops sending. `next` in `analytics(operation="get-weekly-report", campaign_id=42)` says how many are left and when the last one starts.

Hand any sending, hold or inbox problem to `deliverability-guard`. For a campaign with LinkedIn on, read the next section before you call it stuck.

## LinkedIn campaigns

The processing stages and campaign batches describe email. LinkedIn sends from lanes, one per lead. A LinkedIn-only campaign skips its email stages and never gets a campaign batch, so `skipped` stages, a segmentation stage at `not_started` (it counts only leads with an email) and zero batches are what a healthy LinkedIn-only campaign looks like, not a platform bug. Tell the user that first when they call the campaign stuck or broken.

1. Read `campaigns(operation="get-processing-status", campaign_id=42)`. `notUsed` lists what a LinkedIn-only campaign does not use (its email stages, then `campaign_batches`): leave those out of the diagnosis. `linkedIn` is the lane funnel: `lanes` (count and `nextDueAt` per status), and each seat's `invitesToday` against its `dailyInviteCap`, with its `nextSendAt` and `notSendingReason`.
2. Read the sequence where it lives. A campaign with segments sends each segment its own LinkedIn sequence, so an empty campaign-level one is normal. The segmentation stage's `segments` list gives each `segmentId`; read each with `linkedin(operation="segment-linkedin-sequences-get", segment_id=301)`.
3. The lanes are moving when counts shift from `pending` and `resolving` toward `invite_sent`, `accepted` and `in_sequence`, when `nextDueAt` is today or soon, or when a seat's `invitesToday` is at or near its `dailyInviteCap`.
4. Explain slow sending by the seats before you suspect a bug.
   - `dailyInviteCap` is the number the seat uses today, and `invitesLeftToday` what it still sends in its own day. A new seat warms up: `rampStage` 0, 1 and 2 send about 5, 10 and 20 invites a day, and from stage 3 it sends its `configuredDailyInviteCap`. A seat with a low acceptance rate, or one that ramps again, can get a lower cap.
   - Many lanes behind one seat at its cap is a pace, not a fault: say how many days the queue takes at that cap, with the numbers.
   - A seat sends only in its working hours (default Monday to Friday 08:00-18:00 in its time zone), so 0 invites today is normal in the evening, before its first invite of a weekday and all weekend.
   - `notSendingReason` says why a seat sends no invite now; it is absent when the seat can send. `outside_working_hours` (closed now), `cap_reached` (today's cap is spent) and `seat_hold` (a LinkedIn safety hold, after a warning or refused invites) end on their own: the seat sends again at `nextSendAt`. `paused`, `unpaid` and `not_connected` send nothing until a person acts in Kenso: a member resumes the seat, its LinkedIn seat is paid, or it is reconnected.
5. `accountPlayHeld` counts leads that match an active account play now. Those lanes wait on purpose and are checked again a day later.

Never suggest restarting or resetting a LinkedIn-only campaign: a restart does not raise a seat's cap or open its working hours, so the lanes go no faster. Report a problem to the Kenso team, with the funnel's numbers, only when nothing moves: lanes whose `nextDueAt` is hours past on a seat with no `notSendingReason` (open, not held, invites left), and still past on a second read. A seat with a `nextSendAt` is waiting for that time, not stuck. When `linkedIn` is missing, read the processing status again; if it is still missing, judge by the `channel="linkedin"` sends from Step 2 and say you could not read the LinkedIn funnel.

## Step 3 - Bounces

The same performance read carries `bounceCount`, `bounceRate` and `bounceBreakdown` (hard, soft and the reasons). Hard bounces above 5% of sends (with at least 100 sends) are a list or domain problem that hurts every later send: pause the campaign. One inbox is stopped above 4%. `analytics(operation="get-deliverability", from_time="2026-10-01T00:00:00Z", to_time="2026-10-27T23:59:59Z", group_by="domain")` shows whether one domain carries the bounces.
Take a problem like that to `deliverability-guard` before you judge the copy.

## Step 4 - Human clicks

Many clicks with few replies points at the call to action or the page behind the link. No clicks on a campaign with links points at the opening or at tracking, except on a campaign that sends as plain text: from 15 Nov 2026 on its clicks are N/A, not a finding. Step rows carry raw click volume but no unique clickers, so compare clicks between steps only as volume.

## Step 5 - Steps and segments

- By step: the same performance call with `group_by="step"` shows which email gets the replies. A step with no replies after a few hundred sends is a candidate for `campaign-improvement`.
- By segment: `group_by="segment"`, and the classification read's `bySegment`, show which audience answers. Different segments are different people, so a gap between segments is a targeting finding, not a copy finding.
- By variant: `analytics_campaign(operation="get-variant-performance", campaign_id=42)` splits each step by variant, over the campaign to date unless you pass `from_date` and `to_date`. Each reply counts against the variant it answers. A row with `stillFilling` true is mostly sends under 7 days old, so its replies are still coming in: too early to judge. When the operation is not listed, the workspace does not have it yet. Before you call one variant the winner, test it (see "What proof means" below).

## Step 6 - What already changed

- The weekly report's `changed` lists the week's newest changes, with their dates: launches and pauses, sequence, prompt and segment edits, sending volume and schedule, inboxes added or removed, and leads imported or removed.
- When the workspace has experiments on, `analytics(operation="experiments-list", campaign_id=42)` lists findings, including the ones in the `not_working` bucket.

Never suggest an angle the record shows already failed. If the drop lines up with a change, name the change and its date, and keep it a read, not a proof: the leads and the weeks changed too.

## Step 7 - One change, with a hypothesis

Propose one change, so the next read can credit it: what to change, the numbers behind it, and the result that would prove it right ("If the step 2 rewrite works, step 2 gets at least 4 interested replies in the next 600 sends, against 1 in the last 600").

| Finding | Hand to |
|---|---|
| A weak step, opening or call to action | `campaign-improvement` |
| Sends, bounces, holds, inbox health | `deliverability-guard` |
| One audience answers and another does not | a new segment through `create-campaign` |

A pause, volume or schedule change on a client campaign needs a yes that names that client. Report the order you checked, each finding with its numbers, the change, and when to read the result again.

## Compare two campaigns

- Exactly two, with experiments on: `analytics(operation="experiments-compare", campaign_ids=[12, 9])`. It returns a readout in proof words. Quote it.
- Otherwise, or for three, read each one with `get-campaign-performance` over the same window and set them side by side.
- Their leads differ, so any gap is a hunch: say which campaign got more interested replies per person contacted, with the counts, and never say one won.

## Answer cards

When `answers_show` is listed for you, it shows the diagnosis as a card with charts. Otherwise answer in text from the reads above.

- `answers_show(playbook="health_check", campaign_id=42, window={"preset": "last_30_days"})`
- `answers_show(playbook="drop_investigation", campaign_id=42, window={"preset": "last_30_days"})`
- `answers_show(playbook="compare", campaign_ids=[12, 9])` with 2 or 3 ids, the first one the baseline.

Each also returns a text summary. Quote its figures as they are. Run Step 1 anyway: the card does not check classification for you.

## Experiments

Every night Kenso files each change in the workspace's campaigns, and what the numbers did after, as a finding with a proof level. When the user asks about tests, findings, a winning version or making a version the default, follow `load_skill("campaign-diagnosis", reference="references/experiments.md")`. When the experiment operations are not listed or answer not found, say Experiments are not on for this workspace yet.

The proof level sets your words: below `proven`, never say won, beat, proven or caused about a finding.

### What proof means

Test two arms before you call one the winner. It needs experiments on, and uses the same math as the Experiments page:

- One step's email variants against variant A: `analytics_campaign(operation="experiments-significance", campaign_id=42, step=2)`
- Two arms of counts: `analytics_campaign(operation="experiments-significance", control_contacted=1000, control_interested=12, variant_contacted=1000, variant_interested=25)`

It returns `proof`, `verdict` (about `headlineArm` against `controlArm`), `estimate` (the lift, 0.12 is +12%) and `interval`, the range of that lift at 80%.

- `proven`: the difference is real. Only now may you say the arm won or lost.
- `leaning`: more likely than not (80% or more), not proven. Say "leaning toward B", never "B won".
- `cant_tell`: not enough data yet, or no difference so far. Say so, with the counts.

It reads the counts once, as given, so a finding from the nightly run, when there is one, is the better read.

## What this skill cannot do yet

- Count held meetings where the workspace has meeting attribution off. Meetings booked are on the performance rows. Where it is on, `meeting_results(operation="get-meeting-attribution", campaign_id=42, group_by="step")` gives each step's `held`, `noShow` and `needsAnswer` next to `booked`. A not found answer means it is off: tell the user that held meetings cannot be counted here because meeting attribution is off for this workspace. Never report bookings as meetings held.

## No Kenso account yet

These steps run on the Kenso MCP server, which signs in with a Kenso account. If the user has none, send them to https://app.ken.so/get-started to create one, then sign in when the agent asks.
