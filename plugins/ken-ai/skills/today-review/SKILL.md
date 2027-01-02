---
name: today-review
description: Review a member's Today queue - what needs them now, grouped by kind and urgency - then draft, rewrite, grade, snooze or skip the touches they flag, clear rows they are done with, and hand every approval back to them.
---

# Today review

Today in Kenso is one member's queue for the day: touches waiting for approval or failed, tasks due, meetings, replies waiting, signals, new leads, paused account plans and setup steps. The member sees it at `https://app.ken.so/<workspace id>/today`.

Trigger on "what needs me today?", "clear my queue", "go through my Today", or the start of a member's day.

When `list_skills` lists `day`, the member's day plan is on: for "Plan my day.", "what first?" or the start of their day, use `load_skill("day")` instead, unless `day_plan` already answered 404 in this chat. This skill still covers a group of rows and the steps on one touch.

## The rule: the member approves what waits for them

You draft, rewrite, grade, snooze and skip. The member approves what waits for them. Approve a row only when the member asks you to approve that exact item, after they saw this version of it: `today(operation="approvals-decide", client_id=..., approval_id="touch_9001", action="approve", updated_at="<its updatedAt>")` decides it as them. Never approve a row because it looks ready, and never clear your own drafts or proposals unasked.

Today holds only what needs the member. Which touches wait there is the workspace's Ken agent permission: `agent_permissions(operation="get")`, the `mode` of `send_email` and `send_linkedin`. The `accounts` skill has the full rule.

| `mode` | Sends at its due time with no click, never reaching Today | Waits for a person |
|---|---|---|
| `asks_first`, or a 404 (the permission is off) | nothing | every touch |
| `runs_on_its_own` | Ken's own first draft that its quality check kept | every other touch |
| `runs_everything` | most email and LinkedIn messages | the cases below |

- When you cannot read the permission at all, assume `runs_everything`.
- At `runs_everything` the member's own edit goes 10 minutes after their last one, and a draft they asked Ken for at once. What waits: a draft of Ken's that its quality check did not keep or never checked, an edit of a teammate's send (it waits for that teammate), and a new recipient, channel or inbox.
- **Yours** is any touch you create or change in any field, and any draft you ask Ken for, also when the member asked you to. At `runs_everything` it goes with no click when the action's `agentTextAsksFirst` is false and you act for the sender: the member whose inbox or LinkedIn account it goes from, else the account owner. Then show the exact text and when it sends before you save, and tell the member it goes out at that time without their click.
- While `agentTextAsksFirst` is true, yours wait. Only the member can change that, by saving Autonomous for that send in Settings > Ken agent in the app. A touch that was ready before that save still waits.
- To keep their click on every touch, the member sets the action to `asks_first` there. `runs_on_its_own` keeps their click on yours, on their own edits and on drafts they ask Ken for, but Ken's own first draft that its quality check kept still sends with no click.
- A row missing from Today may have gone out. Before you tell the member something was not sent, read the touch (`account_touches(operation="get", client_id=..., touch_id=9001)`: `status`, `approvedAt`, `sentAt`) or the account's timeline (`accounts(operation="activity", client_id=..., account_id=101)`).
- Never say a touch was sent or approved because you wrote it. Read it back and say what its `status` shows, and when it is due.
- Retrying a failed send needs the member's ask too: `account_touches(operation="touches-retry", client_id=..., touch_id=9001, updated_at="<its updatedAt>")`.
- Every write in this skill happens only on the member's request, one row at a time unless they ask for a batch.

Every call takes `client_id`, the workspace id. Send it on every call when the user can see more than one workspace.

## Step 0 - Check what is on

Today and touches are in beta, on per workspace.

- `today` is not listed, or answers 404: Today is not on for this workspace. Stop, say so in one sentence, and link `https://app.ken.so/<workspace id>/today`. Do not retry, and do not read the 404 as "nothing to do".
- 403 `member_required`: this connection has no person behind it (a workspace API key). Ask the member to connect as themselves.
- `draft`, `rewrite` or `feedback` missing or 404: the member can still edit text with `update`; say Kenso drafting is not on for them.
- `ken_questions` missing or 404: skip step 5 without comment.

## Step 1 - Read Today

`today(operation="get", client_id=..., timezone="Europe/Bucharest")`

- `timezone` sets the day for a member with no app time zone; the member's own app time zone wins. Pass the zone the member told you, or leave it out and say the day is UTC. Never guess a zone from a name or a company.
- `scope` is `mine` by default (the member's accounts and accounts with no owner). Pass `scope="everyone"` only when a manager asks for the team's queue.

What comes back:

- `data.brief.text` sums up the replies waiting and the next meeting, and `needsYou` counts what needs the member.
- `data.items` holds the open rows, already in order. When `data.order` is `ranked`, each row's `whyNow.text` says why it is there now. A row whose touch the judge scored can carry `judgeScore` (0 to 100) and `judgeBand` (`keep`, `rewrite`, `start_over`): the judge's read of the stored text, not a decision. `data.hasMore` says more exist. `data.done` holds the rows the member cleared today, each with `doneAs` (`approved`, `done`, `snoozed`, `skipped`).
- `data.calls` holds call counts while calls are on (`open`, `callableNow`, `dueToday`), else null.
- `data.batches` holds the campaign batches waiting for approval, oldest first, whatever the scope.

A touch row (`touch_<id>`) carries `approval` (`canDecide`, `note`) and, when something holds its send, `notice`: the sender must reconnect (`reconnect_inbox`, `reconnect_linkedin`), the account has no Sends from inbox (`connect_inbox`), no inbox of the workspace's Accounts sender pool can send (`accounts_sender_pool_unavailable`), or an iMessage line holds it (`connect_imessage`, `imessage_line_paused`, `imessage_line_unpaid`, `imessage_line_down`, `imessage_low_reply_rate`). The member can still approve the touch, but it sends only once the notice is fixed. The exception is `imessage_line_owner_left`: nobody approves that text until an admin gives the line to another member.

## Step 2 - Group and present

Open with `data.brief.text`, then the groups that have rows, most urgent first:

| Group | Rows | What the member does |
|---|---|---|
| Blocked | touch rows with a `notice`; failed sends | reconnect the inbox or LinkedIn account, or retry the send in Today |
| To approve | touch rows `awaiting_approval`; `meeting_follow_up`; `weekly_fix`; `data.batches` | approve, edit, snooze or skip |
| Replies waiting | `reply` rows (`reply_email_<n>`, `reply_linkedin_<n>`, `reply_imessage_<n>`, `reply_sms_<n>`) | answer them (the `reply-handling` skill) |
| Meetings | `meeting` (today) and `meeting_notes` (ended, no notes) | prep (the `meeting-prep-and-followup` skill), or add notes |
| Tasks and calls | task rows due today, `call`, `call_disposition` | do them, or log the call outcome |
| Pipeline | `opportunity_suggestion`, `opportunity_no_show`, `opportunity_quiet`, `opportunity_missing_fields` | create the opportunity, move the deal, check in, or fill in the fields |
| People | `new_lead`, `merge_suggestion` | look at the lead; merge or dismiss the pair |
| Accounts | `plan_paused_<id>`, `plan_ended_<id>`, `plan_thin_<id>`, `signal` | resume or end the plan, map more people, read the signal (the `accounts` skill) |
| Setup | `hosting_setup`, `knowledge_review_all`, `knowledge_daily`, `imessage_order_credits`, `imessage_order_credits_unknown` | finish the step in the app. `imessage_order_credits`: iMessage line orders wait until the member adds paid credits (free credits count only where Kenso allowed them). `imessage_order_credits_unknown`: Kenso could not tell, so check the lines in Delivery |

Put a row of any other kind in the group its `title` and `detail` fit.

- An `invoice_mail` row (`invoice_mail_<mailId>`) is an invoice mail that waits for the member to approve it or to send it, and belongs under To approve: `title` says which mail and invoice, `detail` the buyer and why it waits, and `invoiceMail` carries `mailId`, `invoiceId` (or `paymentLinkId` on a payment link's mail), `opportunityId`, `kind` and `waitingReason`. Open the mail through the invoice mail tools (`deal_invoice_mails`) when your tool list has them, else the member opens the invoice in the app. A payment link's mail (`kind` `payment_link`) has `paymentLinkId` and no `invoiceId`: the member sends it from the deal's Payments tab. Approving or sending it follows the workspace's agent mode like every other invoice mail action, and Today is never a shortcut: `today(operation="update")` only hides the row, and the mail still waits.
- Give each group a count and its top 3 rows with title, person or account, and due time. Ask which ones to work; do not walk the whole list unasked.
- A reply row whose `interest` is `out_of_office` is not a reply and nobody is waiting on it: list it apart, and never count it in "replies waiting". Count replies by distinct person.
- Never report opens.
- When `data.done` has rows, mention the member's progress in one line.
- For the touches waiting across the workspace, not only the member's Today: `account_touches(operation="list", client_id=..., status="awaiting_approval,failed")`. Each item's `approverMemberId` is who must approve it (null when anyone may). To count them without paging, pass `limit=1` with `include_total=true` (the total) or `include_counts=true` (by status and channel). A `call`, `event`, `intro` or `task` touch in `awaiting_approval` is a to-do the person marks done, not an approval: count it with the tasks, never in "to approve".

## Step 3 - Work the touches the member flags

Touch row `touch_9001` is touch id `9001`. Read it first: `account_touches(operation="get", client_id=..., touch_id=9001)` (full body, the first draft, the account, `holdReason`, `failureReason`).

| The member wants | Call | Note |
|---|---|---|
| Kenso to write it | `account_touches(operation="draft", client_id=..., touch_id=9001)` | a planned touch with no body, on email, LinkedIn connect or message, or call. Charged. It lands `awaiting_approval` with a rationale and its sources, and may send with no click (The rule) |
| it shorter, warmer, more specific, or in their voice | `account_touches(operation="rewrite", client_id=..., touch_id=9001, instruction="shorter")` | or `warmer`, `more_specific`, `in_my_voice`. Charged. Stores nothing: show the result, then save it on a yes |
| a grade | `account_touches(operation="feedback", client_id=..., touch_id=9001)` | free: a score 0 to 10, a band (`keep`, `rewrite`, `start_over`, `write_first`) and five bars with notes |
| their own edit saved | `account_touches(operation="update", client_id=..., touch_id=9001, changes={"body": "Hi Maya, ..."})` | from `planned`, `drafted`, `awaiting_approval` or `failed`; a body puts it up for approval, and it may send with no click (The rule) |

- Show the full text before you save it, and save only what the member accepts.
- Never invent a price, a meeting time, a discount or an offer. When the touch needs one the member has not given, leave it out and ask.
- A subject or body that names an event (funding, a hire, a launch) that no signal or research on the account states fails with 400 `unsourced_claim`. Name only what the account's signals or research say.
- Funding is not a buying event by itself. Do not make a round the reason for the message unless the account's research ties it to a need the member's offer meets.
- A structural change to the message (new angle, new offer, new call to action) is a new draft the member reviews from scratch, not a small edit.
- 402 `INSUFFICIENT_CREDITS`: tell the member to add credits. 503 `context_unavailable`: retry once in a minute. 409 `concurrent_change`: read the touch again and redo the step. `invalid_transition`: the touch moved past that status, so read it with `get`.
- On `draft`, `already_written` means the touch has a body: rewrite or edit it instead. `not_draftable` means Kenso does not draft that channel or step: the member writes it, or skips it.
- When you wrote or rewrote an email or LinkedIn message, offer the Pangram AI check once for those touches, with its price, as `load_skill(name="create-campaign", reference="references/ai-check.md")` says.

## Step 4 - Snooze, skip and clear

| The member says | Call |
|---|---|
| "push this touch out" | `account_touches(operation="snooze", client_id=..., touch_id=9001, days=3)` (1 to 90 days, 7 by default) |
| "skip it" | `account_touches(operation="skip", client_id=..., touch_id=9001, reason="Maya left Acme")` |
| "undo that" (right after a snooze or skip) | `account_touches(operation="undo", client_id=..., touch_id=9001, action="skip", updated_at="<updatedAt from the skip response>")` |
| "I've done this one", "hide it until Monday", "show it again" (any row) | `today(operation="update", client_id=..., today_item_id="meeting_notes_42", state="done")`, `state="snoozed"` with `snoozed_until="2026-11-02T09:00:00Z"` (at most 90 days out), or `state="open"` |

- A snooze that breaks a Contact limits rule fails with 422 `guardrail_violation`: offer the member `nextAllowedAt`, the first due time that passes.
- 404 on one `today_item_id`: the row went (merged or deleted). Read Today again.
- `today(operation="update")` on a touch row hides the row for the member only; the touch and its due date stay. To move the touch, snooze it.
- Some rows change more than the queue. Say so and wait for a yes before you clear them:
  - `done` on a reply row archives the thread, marks it read and clears its reminder: it leaves To Reply.
  - `done` on a `merge_suggestion` row means "not a duplicate" for the whole workspace, and needs Accounts edit.
  - `done` on an opportunity, new lead, merge suggestion, meeting notes or signal row dismisses it for good.
- Undo works only for the member's own snooze or skip, and only while nothing else changed the touch (else 409 `nothing_to_undo` or `concurrent_change`: read it and tell the member). Undoing an approval is the person's own button in the app.

## Step 5 - Questions waiting for an answer

`ken_questions(operation="list", client_id=...)` lists the open questions asked to the member, newest first (`status="open,expired"` for more). Read one with `ken_questions(operation="get", client_id=..., question_id="kq_9001")`.

Step 1's `data.items` may already hold some of them as rows of kind `ken_question` (`kenQuestion` holds the question, its options and when it expires), but not all: Today caps these rows and leaves some questions out. Show each question once: a row's `kenQuestion.id` is the list's `id`. Do not repeat those rows in a group of step 2.

Show each question with its options. No tool answers one: the member answers in the app or in Slack, with a button or a reply. Do not pick an option for them, and do not tell an agent the answer before `get` shows `status` `answered`.

## Step 6 - Hand the approvals back

- `today(operation="approvals-list", client_id=...)` lists everything that waits on the member, soonest `dueAt` first: touches, replies, calendar changes and LinkedIn notes. `type` narrows it (`touch`, `reply`, `campaign.linkedin_note`), `limit` is 1 to 50, and `pagination.hasMore` says more wait. It only reads: `approvals-decide` decides one item, and only when the member asked (The rule). An empty `data` with `available: false` means approvals are not on for the workspace.
- If your client shows MCP Apps, call `approvals_review` with the touch row ids (`ids=["touch_9001", "touch_9002"]`) to show the approval card with Approve, Edit, Snooze and Skip. Only the member's click approves.
- Otherwise link Today: `https://app.ken.so/<workspace id>/today`. Campaign batches in `data.batches` are approved there too, or by you when the member asks after seeing the batch's samples: `campaign_approvals(operation="campaign-batches-approve", client_id=..., campaign_batch_id=812, count=40, updated_at="<its updatedAt>")` with the batch's `count` and `updatedAt` from what they saw.

Report back: what waits for the member (by group, with counts), what you changed (each draft, edit, snooze, skip and cleared row), and the questions that wait for their answer.

## No Kenso account yet

These steps run on the Kenso MCP server, which signs in with a Kenso account. If the user has none, send them to https://app.ken.so/get-started to create one, then sign in when the agent asks.
