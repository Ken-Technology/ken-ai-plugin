---
name: individual-email
description: Send an email to one person, a new email outside any campaign, in one call. Kenso picks the inbox and signs it.
---

# Individual email

Send one email to one person in one call, with no campaign: a note after a call, an intro, a one-off follow-up. For a list of people or a sequence of steps, build a campaign (`load_skill("create-campaign")`). To answer an email someone sent, reply in its thread with `threads(operation="create-message", ...)`: a new email would start a second thread.

Only an Admin or Editor starts a new email. Any other seat does not see `threads-create` or gets `403 permission_denied`: say that a workspace admin can change their access, and do not try another way to send it. They can still reply in a thread that exists.

## The call

```
replies(operation="threads-create", to="ana@example.com", to_name="Ana Ruiz", subject="Pilot next steps", body="Hi Ana,\n\nThanks for the call today. As agreed, I will send the pilot plan by Friday.")
```

Kenso:

- **Picks the inbox.** Leave `sender_inbox_id` out: Kenso sends from the shared cold inbox that last emailed this person, else from one with room today, those whose placement tests reach the inbox first and those that land in spam last. The answer's `data.inbox` says which: `email`, `pickedBy`, `reason` and `sendsLeftToday`. Pass `sender_inbox_id` only when the person names an inbox.
- **Signs it.** The sending inbox's signature goes under the body. Do not write a sign-off name or a signature into the body. Pass `signature="none"` only when the person wants no signature.
- **Sends at once.** There is no draft and no approval step, and the send window does not hold it. An answer with `scheduled_message_id` has not gone yet (see Send later). Call it only once the email says what the person wants.

## Before you send

To see what the email would meet, with nothing sent, read `threads(operation="compose-context", email="ana@example.com")` (or `contact_id`): whether the address is valid, a suppression or Contact limits rule that would stop it, the campaigns the person is in (`campaigns[].sequenceState`), the last email the workspace sent them, the inbox Kenso would pick (or `inboxRefusal` with its fix) and `canPauseSequences`. `inbox.warnings` says what is wrong with that inbox: `lands_in_spam` (placement tests of its own domain, or of inboxes like it, mostly land in spam), `warmup_not_ready` or `replies_not_read` (Kenso is not reading new mail in it, so a reply may not show up). It still sends, so tell the person before you send.

**A customer's or a deal's company.** Those companies are often on the do-not-contact list so campaigns skip them. When `suppression.warning`, on the person or on a row of `copies`, has the code `company_on_do_not_contact_list`, this email still goes to someone there: pass its `fix` on before you send. It blocks nothing. A person who unsubscribed, or whose own address is on the list, is still suppressed, and so is anyone at a company somebody listed that is not a customer.

To pick the inbox yourself, `inboxes(operation="list", sendable_by="me")` lists the inboxes you can send from now, 20 a page, in the order Kenso picks by: for you, the workspace's shared inboxes. (A member's own mailbox comes first only in their own list in the app; an agent never sends from one.) Each row has `readiness` (`score` 0 to 3 and `ready`; an inbox that is not ready still sends) and `hasSignature` (false: an email from it goes out unsigned). It takes `q` but not `status`, `role` or `is_primary`. Pass the one you pick as `sender_inbox_id`. The list is empty in a read-only workspace (one with no plan), where the send answers `workspace_read_only`.

## The body

- **Format.** `body_format` is `markdown`, `text` or `html`. Left out, a body with a block tag (`<p>`, `<div>`, `<br>`, `<li>`, `<table>`, `<h1>` to `<h6>`, `<blockquote>`) goes as HTML and any other body as Markdown, so `<Ana Ruiz>` stays as written. Markdown is converted, and a raw tag inside it goes out as text: write a link as `[the deck](https://example.com/deck)`, never `<a href=...>`. With `sender_inbox_id`, always pass `body_format` for a body not written in HTML.
- **Real words only.** Kenso fills only `{sender_first_name}`, `{sender_last_name}` and, in the body, `{sender_signature}`, from the sending inbox. Any other `{word}` token, and spintax such as `{Hi|Hello}`, is refused as `unfilled_variable`: write the actual text.
- **One person.** `to` is one address. To have others see the email, copy them (below). To write to several people, send each their own email.

## Copy others (Cc and Bcc)

`cc` and `bcc` take lists of `{"address": "...", "name": "..."}` (`name` is optional), at most 10 addresses together:

```
replies(operation="threads-create", to="ana@example.com", subject="Pilot next steps", body="Hi Ana, ...", cc=[{"address": "tom@example.com"}], bcc=[{"address": "lee@example.com"}])
```

- Copy only the people the user named. Everyone on the email sees who is in `cc`. The other recipients never see who is in `bcc`, but every member who can read the thread in Kenso does.
- One address that must not be emailed refuses the whole email, now or when a queued one goes out: `field` says `cc` or `bcc`, and `fix` names the address. Tell the person, and send without that address only when they say so.
- To check first, pass the same `cc` and `bcc` to `compose-context`: `copies` lists each address with `isValid` and `suppression`.
- A reply from a copied person lands in the same thread and stops the automatic follow-up. The follow-up copies the `cc` again, never the `bcc`.
- The email still uses one included send and one of the inbox's daily sends.

## Send later

Where the workspace has send later on, `send_at` sends the email at the time you give: ISO-8601 with its offset (`2026-12-22T09:00:00Z`), in the future and at most 30 days out.

```
replies(operation="threads-create", to="ana@example.com", subject="Pilot next steps", body="Hi Ana, ...", send_at="2026-12-22T09:00:00Z")
```

The answer is the queued email, not a thread: `scheduled_message_id`, `send_at` and `data.status` (`scheduled`). With no `sender_inbox_id`, Kenso picks the inbox when it sends. To stop it before it goes, `threads(operation="cancel", scheduled_message_id=41)`. Where send later is off, the tool refuses `send_at` and sends nothing: tell the person, and send it now only if they say so.

The same call again answers that queued email as it is now. `data.status` `cancelled` or `failed` means nothing goes out: to queue it again, pass a new `idempotency_key`.

**Queued without `send_at`.** A call without `send_at` can answer with a queued email too: `scheduled_message_id`, `send_at` and `data.status` (`scheduled`). It goes without a card because the person you work for turned on "Let these go alone". It has not been sent: it waits 15 minutes in Needs you, where they can cancel it. Tell them that, with the time it goes, and do not send it again. Cancelling it, there or with `threads(operation="cancel", ...)`, also turns "Let these go alone" off, so cancel one only when they ask.

**When they write first.** A queued email is not sent when the person writes to the workspace by email before it goes: a new email to an inbox Kenso reads, or a reply to a campaign or to another email. An out-of-office does not count. The email fails with `failure.code` `replied` and keeps its draft. Read their message and tell the person you work for. Then answer it in its thread, or, if they still want this email sent, queue it again with a new `idempotency_key`: only a message that comes after the new queueing stops it.

**List, then cancel.** Without the id, `threads(operation="scheduled-messages-list")` lists the emails and automatic follow-ups still to go, soonest first: `id`, `status`, `sendAt`, `to`, `subject`, `inbox` and `kind` (`new_thread`, or `follow_up` for an automatic follow-up). Narrow it with `contact_id` or `kind`. Match the row by `to` and `subject`, then cancel with its `id` as `scheduled_message_id`. `status="failed"` lists the ones that failed in the last 7 days, each with its `failure`.

## Remind me if no reply

`remind_after_days` (1 to 60) brings the thread back on To Reply when the person has not replied that many days after the email went out. Their reply clears it; an out-of-office does not. The answer's `reminder_at` says when. To move it, `threads(operation="update", thread_id="thr_...", changes={"reminder_at": "2026-12-30T09:00:00Z"})`; to clear it, `changes={"reminder_at": null}`.

## Automatic follow-up

Where send later is on, `follow_up_after_days` (1 to 14) with `follow_up_body` sends one follow-up in the same thread, from the same inbox, that many days after the email when nobody answered. It goes on a weekend too. A reply from the person or someone copied, a bounce, an unsubscribe or another message in the thread cancels it. Its subject is the first email's with `Re:`, so write only the body: a short nudge that reads well on its own. `body_format` covers both bodies; left out, each one's format is read from it.

The answer's `follow_up` holds its `scheduled_message_id` and `send_at`. To stop it, `threads(operation="cancel", scheduled_message_id=...)`. When `follow_up` is `null`, the email went out but its follow-up was not queued: make exactly the same call again, which sends nothing and queues it. With `send_at`, the follow-up and the reminder start when the email goes, so the answer has no `follow_up` or `reminder_at` yet: cancelling the queued email stops all of it.

## Pause their sequence

When the person is in a live campaign (`compose-context` shows a campaign with `sequenceState` `active`), the email changes nothing there: tell the person, and ask whether to pause their sequence. Pass `pause_sequences=true` only when they say yes, and only where `canPauseSequences` is true: without Campaigns edit, the launch permission and lead pausing, the send is refused with `403 forbidden` and nothing is sent. The answer's `paused_contact_ids` lists the campaign contacts paused (empty when the person is in no live campaign).

- It pauses at once, also with `send_at`: the sequence stops when the email is queued, and stays paused if the email is cancelled or fails. Tell the person.
- `warnings` with `pause_sequences_failed`: the email stands, but a sequence may still run. Do not send again. Pause them with `contacts(operation="contacts-bulk-pause", ids=[...])`, using the `contactId` of each campaign `compose-context` lists.
- A replay's answer carries no `paused_contact_ids`: the first call paused them, and the replay pauses nothing.

## Retries

Leave `idempotency_key` out. After a timeout or a dropped connection, call again with exactly the same inputs: it returns the first send and never sends twice. An answer with `replayed: true` sent nothing now: tell the person it was already sent. To send the very same email to the same person again on purpose, pass a new `idempotency_key`.

Another `send_at`, follow-up, `cc` or `bcc` makes it another email, and both go out: to move a queued email, cancel it first. With only `remind_after_days` or `pause_sequences` changed, the call is refused as `idempotency_key_reused` and sends nothing: change a sent email's reminder with `threads(operation="update", ...)`.

## Refusals

Nothing is sent on a refusal. `details[0].fix` says what to do and `nextAllowedAt` when a retry can work.

- **Individual email is not turned on for this workspace:** pass `sender_inbox_id` (list the shared cold inboxes with `inboxes(operation="list", role="sending", status="active")` and pick one with no `ownerMemberId`), write the body as HTML and leave `body_format`, `signature` and the inputs above out. If the call had `send_at` or a follow-up, ask the person first: without them the email goes at once. Ask Kenso to turn individual email on if the person wants it.
- **Send later and the automatic follow-up are not turned on for this workspace:** tell the person. Only if they want it sent now, leave `send_at` and the follow-up out: the email then goes at once.
- **`send_at_invalid`:** `send_at` is in the past or more than 30 days out. Pick another time.
- **`unfilled_variable`:** the subject, the body or the inbox's signature holds a variable Kenso cannot fill. Write the text in its place. When it is in the signature, send with `signature="none"` or name another inbox.
- **`no_inbox_available`:** no inbox can send this email now. Retry after `nextAllowedAt`, or name an inbox in `sender_inbox_id`. With `reason` `no_signed_inbox`, no inbox that could send it has a signature: a workspace member sets one on an inbox, or you send with `signature="none"` and the person's name in the body.
- **`inbox_day_cap`, `inbox_outreach_gap`:** when Kenso picked the inbox, retry now with the same call: nothing was sent, and Kenso picks another inbox. When you named the inbox, retry after `nextAllowedAt` or name another.
- **`suppressed` or `recipient_invalid` on `cc` or `bcc`:** a copied person must not be emailed, or their address does not work. See Copy others.
- **`inbox_one_recipient`:** the inbox you named cannot send copies. Leave `sender_inbox_id` out, or name another inbox.
- **`suppressed`, `contact_limit`:** do not retry. Tell the person why, and give them the email to send themselves when they still want it sent.
- **`client_approval_required`:** do not retry. The workspace holds replies or campaign copy for client approval, so only an email a member sends in person from their own connected mailbox gets through: a shared inbox is refused even when a person sends from it. Tell the person, and give them the email to send from their own connected mailbox when they still want it sent.
- **`outcome_unknown`:** the email may have gone out. Read the person's threads before anything else, and send under a new key only if nothing went out.
- Every other code: follow its `fix`. `describe_tools(["replies.threads-create"])` lists them all.

## Cost

Each email uses one of the plan's included sends, then send credits once those run out, the same as a campaign email. Replies to it are free.

## After the send

Tell the person who it went to and who was copied, from which inbox (`data.inbox.email`), and the thread id (`data.threadId`), and what else you set: the reminder (`reminder_at`), the follow-up (`follow_up.send_at`) and the paused sequences (`paused_contact_ids`). Pass on every `warnings` entry: a pause that failed, `warmup_not_ready`, an inbox still warming up, or `lands_in_spam`, an inbox whose email mostly lands in spam, or `replies_not_read`, an inbox whose replies Kenso cannot see until it is reconnected (with any of these three the email was sent), or `company_on_do_not_contact_list`, a company campaigns skip (the email still goes, a queued one too). For a queued email, say when it goes (`send_at`) and that it can still be cancelled. Their reply comes back in that thread: read it with `threads(operation="get", thread_id="thr_...")`.

## No Kenso account yet

These steps run on the Kenso MCP server, which signs in with a Kenso account. If the user has none, send them to https://app.ken.so/get-started to create one, then sign in when the agent asks.
