# Inbox fields, values and errors

Reference for the reply-handling skill. Ids: threads are `thr_`, messages `msg_`, attachments `att_`.

## Tabs

`threads(operation="list", tab=...)` and `threads(operation="counts", tab=...)` take the tab the app shows:

| Tab | Holds |
|---|---|
| `to_reply` | human replies waiting for an answer, not archived |
| `other` | the rest of the inbox, not archived |
| `automated` | auto-replies, out-of-office and delivery notices, and `wrong_contact` email replies where `awayRepliesInAutomated` is true |
| `not_interested` | replies filed as not interested |
| `saved` | threads a person saved |
| `done` | archived threads |
| `sent` | threads you started or answered |
| `all` | the whole inbox |

`counts` also returns `toReplyCount` (the To Reply badge), `unreadCount`, `campaigns` (threads per campaign) and `inboxChangedAt`, which moves when a reply arrives or gets its label: poll it and list again when it changes.

`awayRepliesInAutomated` on `counts` is true where the workspace's Reply Agent is on:

- True: a `wrong_contact` email thread sits on `automated` with the `out_of_office` ones. It comes to `to_reply` only when a person set its reminder or Ken handed it to a person who must act. A recruiting campaign's replies keep the usual tabs.
- False: `wrong_contact` threads are on `to_reply`.

## Interest

`interested`, `not_interested`, `negative`, `automated`, `unclassified`, `unsubscribe`, `objection`, `wrong_contact`, `out_of_office`, `referral` and `question`. `question` is for email replies to a sales campaign: a 1:1 reply, a recruiting campaign reply or a workspace without that label answers 400, so leave the label as it is.

- `threads(operation="list", interest=...)` filters by it. With no tab, or `all`, it reads each thread's newest reply from the contact, so a thread you answered still lists. `not_interested` lists the `negative` ones too.
- `threads(operation="update", thread_id="thr_...", changes={"interest": "interested"})` changes it. `not_interested` is stored as `negative`, so the thread then reads `negative`. LinkedIn threads refuse `automated`.
- A label moves the thread between tabs and in or out of the reports' positive replies, so tell the user what you changed.
- A positive reply is a distinct contact filed `interested` or `question` (a factual question about us, where the workspace has Question replies on). If replies come in and nothing is ever filed `interested`, the classifier may not be running for this workspace: say that, and do not report a 0% positive rate.

## Thread fields worth reading

- `direction`: `inbound` (the contact wrote last) or `outbound` (you did).
- `campaignId`, `contactId`, `inboxId` (email: the workspace inbox the contact wrote to, or that sent our message; LinkedIn: the LinkedIn account), `accountId` and `accountName` (when the contact is on a target account).
- `tags`, `subject`, `preview`.
- On `threads(operation="get", ...)`: `scheduledMessages` (replies not sent yet: `scheduled`, `sending` or `awaiting_approval`; where the workspace has account conversations, also replies that `failed` in the last 24 hours, with `failure`), and `referral` on a recruiting reply filed `referral`.
- On `threads(operation="list-messages", ...)`: each message, oldest first. Inbound email messages carry `extractedText` (the contact's words only). Outbound messages carry open counts: never report them.
- `attachments` on a message list files with an `att_` id you can read with `threads(operation="get-content", attachment_id="att_...")`.

## Thread changes

`threads(operation="update", ...)` and `threads(operation="bulk-update", ...)` take `changes` with any of `is_read`, `is_archived`, `is_saved`, `interest`, `reminder_at` (ISO 8601 time). The bulk update takes up to 1,000 ids. `threads(operation="mark-all-read")` marks the whole workspace read with no undo: use it only when the user asks.

## Drafts

- `threads(operation="get-draft", thread_id="thr_...")`: 404 when there is none.
- `threads(operation="replace-draft", thread_id="thr_...", body="...")`: saves your draft. A person's draft is never replaced: the result then has `kept_person_draft: true`. An empty body deletes your draft.
- Pass `expected_updated_at` (the `updatedAt` of the draft you read, unchanged) to `replace-draft` and `delete-draft`, so a draft someone changed since is not replaced or deleted.
- `threads(operation="delete-draft", thread_id="thr_...")` deletes any draft, a person's too. Use it only when the user asks to discard the draft.
- `threads(operation="suggest", thread_id="thr_...", action="rewrite", draft="...")`: actions are `rewrite`, `simplify`, `shorten`, `lengthen`, `tone`, `custom`, `continue` and `draft_from_chip`. `tone` and `custom` read `tone_or_instruction`. It saves and sends nothing. It needs Inbox edit and the Ask feature.

## Sending

`threads(operation="create-message", thread_id="thr_...", body="...", sender_email_id=88, idempotency_key="...")`

- Email needs `sender_email_id`. LinkedIn sends plain text through the conversation's LinkedIn account and needs none.
- `archive_after_send`: archive the thread once the reply sends.
- `idempotency_key`: up to 200 characters, one per draft. The same key with another thread, inbox or body is 422 `idempotency_key_reused`.
- `confirm_suppressed`: only when a person asked for this exact reply to a contact who opted out or is blocked.

| Error | Meaning | Do |
|---|---|---|
| 202 `held_for_client_approval` | the workspace requires the client to approve replies | report it as waiting for the client |
| 202 `awaiting_approval` | the reply goes out from the member's own mailbox, or through a LinkedIn account another member connected | report it as waiting for that member (`approverMemberId`), who approves it in the app |
| 403 `forbidden` | the reply goes out from a member's own mailbox or LinkedIn account (another member's, or the user's own where Accounts is off) and cannot wait for approval | its owner sends it from the inbox |
| 409 `invalid_state` with `confirmSuppressed` | the contact opted out, is blocklisted or unsubscribed | do not send; tell the user |
| 409 `invalid_state` with `inbox_paused` | a member paused the inbox | another inbox, or wait until they resume it |
| 409 `invalid_state` with `inbox_send_blocked` | the inbox is blocked from sending until `nextAllowedAt` | another inbox, or wait |
| 409 `in_progress` | the same key is still being queued | wait until `nextAllowedAt`, then retry with the same key |
| 409 `outcome_unknown` | it is unclear whether the reply queued | read the thread; never resend |
| 409 `reply_not_sent` | the scheduled reply failed or was cancelled | send again with a new key, on the person's word |
| 404 `not_found` | wrong id, or the thread is not in this workspace | check the id; never retry blind |

A queued email reply waits 5 minutes before it sends. `threads(operation="cancel", scheduled_message_id=...)` with the send result's `scheduledMessageId` stops one that has not started sending; one already sending, sent, cancelled or failed is 409 `invalid_state`.

## Reply templates

- `replies(operation="reply-templates-list")` and `replies(operation="reply-templates-get", reply_template_id=12)`: `name`, `description`, `body`, `authorSource` (`user` or `agent`).
- `channel="email"` lists only email templates and `channel="imessage"` only iMessage ones; with no channel the list has the email templates only. An iMessage template carries `channel` `imessage` and `firstTextSafe`: true when its body has no link, email address, phone number or money amount, so it can start a conversation.
- Bodies keep raw tokens such as `{firstName}`. You fill them yourself: the app does it only when a person inserts a template.
- An edit or a delete works on a template a person wrote too, and an edit then reads `authorSource` `agent`. Do either only when the user asks, and once they say yes.

## Reply agent settings

`replies(operation="autonomous-reply-settings-get")` returns `defaultEnabled`, `linkedInEnabled`, `mode` (`draft`, `autonomous` or `approve_risky`), `extraInstructions` (up to 4,000 characters) and, where reply rules are on, `typeRules` and `autoSendPaused`.

- `autonomous` sends AI replies without a person.
- `approve_risky` sends the replies no check flagged without a person. It leaves the risky ones, meeting requests and scheduling turns as drafts for a person. Only a workspace that has it enabled can choose it.
