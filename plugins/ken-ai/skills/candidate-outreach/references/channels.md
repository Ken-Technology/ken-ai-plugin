# Channels for writing to candidates

Use only channels the workspace has connected. When the user asks for one that is not, say so, name where it is connected (Delivery, in the app) and write for the ones that are.

| Channel | Read what the campaign sends from |
|---|---|
| LinkedIn | `campaign_senders(operation="list-linkedin-accounts", campaign_id=<campaign id>)` |
| Email | `campaign_senders(operation="list-inboxes", campaign_id=<campaign id>)` |
| WhatsApp | `whatsapp(operation="list")`: an account with status `connected` |
| iMessage | `imessage(operation="list")`: a line with status `active` |
| Instagram | `instagram(operation="list")`: an account with status `connected` |

An empty list means that channel sends nothing for this campaign. A tool you do not have, or one that answers 404, is a channel this workspace does not have.

One exception: the agent in the app has no `imessage` tool, whatever the workspace has connected. There a campaign build reads the iMessage lines itself and writes the step when a line is active. So never say that iMessage is not connected because you cannot read it: say that you cannot see the iMessage lines, and that the build adds the step when one is active. When you save text steps yourself there, write them for the WhatsApp and Instagram accounts you can read.

A save on a campaign that is sending changes what goes out next. Say so when you show the texts. A replace holds the whole sequence: read the current steps first and send back the ones that stay, with their `id`.

## LinkedIn

A connection request with a note on day 0, then a message. The message goes once they connect, three days after the request at the earliest. When they have not connected after 14 days, or the number the campaign is set to, the request is withdrawn and they get no message on LinkedIn. An InMail reaches them only when the sequence has a message step for people who did not connect, and it needs a subject. A campaign can also leave unanswered requests open instead of withdrawing them: there the first message goes to them as an InMail, unless that step is only for people who connected.

- The note takes no link. An account without LinkedIn Premium sends 200 characters, and a filled name makes the note longer.
- The message takes 1,900 characters, the InMail subject 200.
- A second or third message goes only to people who connected.
- LinkedIn texts fill `{firstName}`, `{lastName}` and `{companyName}`, each with a fallback if you want one, such as `{firstName|there}`.
- The message, not the note or the subject, also takes one AI line with a fallback, such as `{{Why You|You have built payment systems}}`.
- In a campaign with a role and a pinned page template, a message or an InMail also fills the merge tag `asset_link`, written in double curly braces, with the link to the candidate's page. The connection note does not take it.

Save it for one segment, with the segment's id from `segments(operation="list", campaign_id=<campaign id>)`:

`linkedin(operation="segment-linkedin-sequences-replace", segment_id=<segment id>, steps=[...])`

```json
[
  {"step_order": 1, "step_type": "connection_request", "note_mode": "template", "body": "<the note>", "wait_days": 0},
  {"step_order": 2, "step_type": "message", "subject": "<the InMail subject>", "body": "<the message>", "wait_days": 3}
]
```

The `wait_days` of a later message counts from the message before it.

For a campaign without email, these steps also reach the people who did not connect:

```json
[
  {"step_order": 1, "step_type": "connection_request", "note_mode": "template", "body": "<the note>", "wait_days": 0},
  {"step_order": 2, "step_type": "message", "condition_type": "accepted", "body": "<the message>", "wait_days": 3},
  {"step_order": 3, "step_type": "message", "condition_type": "not_accepted", "subject": "<the InMail subject>", "body": "<the message>", "wait_days": 0}
]
```

The third goes out as InMail once the request is withdrawn. It uses an InMail credit of a Recruiter or Sales Navigator account, and with none left it is skipped. With email on as well, those people would get both.

LinkedIn first, then email, is a setting of the campaign. Read it with `campaign_senders(operation="get-linkedin-settings", campaign_id=<campaign id>)`. To set it: `campaign_senders(operation="replace-linkedin-settings", campaign_id=<campaign id>, is_enabled=true, linkedin_start_rule="at_start", email_start_rule="after_linkedin_no_response", not_accepted_after_days=14, is_withdraw_enabled=true, stop_linkedin_on_email_reply=true, stop_email_on_linkedin_reply=true, stop_sequence_for_company_on_reply=false)`. With it, a reply on one of the two stops the other, and one candidate's reply never stops a colleague's sequence.

## Email

Work email. With LinkedIn first, it goes to people whose LinkedIn steps ended without a reply: they did not connect in time, or they got the messages and did not answer.

Read `email_sequences(operation="segment-email-sequences-get", segment_id=<segment id>)`, then save with `email_sequences(operation="segment-email-sequences-replace", segment_id=<segment id>, steps=[...], expected_modified_at=<modifiedAt of the read>)`. Leave `expected_modified_at` out only when the read says there is no email sequence yet. 409 `stale_write` means someone changed the emails after your read, and nothing was saved: read again and make the change on that copy, never send the old steps again. With LinkedIn first, save a new Email 1 with `wait_days: 3`, the days they have to answer the last LinkedIn message, unless the user gave another number, 0 included; a saved Email 1 keeps its wait unless they ask. How a body, a subject and an AI line are written so the save takes them: `load_skill("create-campaign", reference="references/email-copywriting.md")`.

## WhatsApp, iMessage and Instagram

Steps in the sequence of a campaign that has a role. A campaign without a role takes none, and not every workspace has these steps yet.

- `text` goes out on iMessage or WhatsApp, whichever reaches the person. Use it when both are connected, so nobody gets the same message twice. `whatsapp`, `imessage` and `instagram` go out on that channel only.
- A step can be the first message, counted from the day the person starts in the campaign, or follow an email. With LinkedIn first, only people LinkedIn did not reach get the emails, so a step after an email skips everyone else: count from the start instead.
- `text` and `imessage` steps hold no link, email address, phone number or money amount. The save refuses the whole list for one of them. `whatsapp` and `instagram` steps take all four.
- Before a `text`, `whatsapp` or `imessage` step goes to someone with no mobile number, one is looked up, and a number that is found costs credits. Say so before you add the first of these steps. Someone with no number, or no Instagram handle, is then skipped on that step, and the rest of the sequence goes on.
- To someone who has not answered, WhatsApp takes two messages in a row, at least two days apart, and iMessage three. A step after that is skipped for them.
- A WhatsApp message to a number in the EU, the EEA or the UK is skipped until a workspace admin allows them in the WhatsApp settings. So is a `whatsapp` step for someone who lives there and has no number: none is looked up for them.
- An Instagram step waits for someone whose account could not be confirmed as theirs, until the user says whether it is.
- A person gets one of these messages at a time. When one goes out late, the next keeps the same number of days after it. A step that waits, for an account or a handle, does not hold up the next one. Once the next one went out to someone, the step that waited no longer goes to them.
- When a step ended with `outcome_unknown` for someone, the message may have arrived: WhatsApp, iMessage or Instagram never confirmed it, and it is not sent again. Say that it may have arrived, not that it was skipped.
- A reply on any channel stops all of them. With stop on reply off for the campaign, only an answer such as a no or a request to stop does.
- A segment with text steps of its own uses only those. Without any, its people get the campaign's text steps.
- The campaign's owner sends the steps. A step can name another teammate, such as the hiring manager for the last one.

Read the steps with `whatsapp(operation="segment-message-sequences-get", segment_id=<segment id>)`, or for the whole campaign with `whatsapp(operation="message-sequences-get", campaign_id=<campaign id>)`. Save with `whatsapp(operation="segment-message-sequences-replace", segment_id=<segment id>, steps=[...])` or `whatsapp(operation="message-sequences-replace", campaign_id=<campaign id>, steps=[...])`:

```json
[
  {"step_order": 1, "channel": "text", "wait_days": 0, "body": "<the first message>"},
  {"step_order": 2, "channel": "instagram", "wait_days": 5, "body": "<the second message>"},
  {"step_order": 3, "channel": "whatsapp", "after": {"channel": "email", "step_order": 2}, "wait_days": 2, "body": "<after email 2>", "sender_member_id": 42}
]
```

The people an Instagram step waits for are not in a step's `waiting`: read them with `instagram(operation="instagram-reviews-list", campaign_id=<campaign id>)`, as the skill's section on unsure Instagram accounts says.

When these operations are not in your tools, or answer 404 for a campaign you can read, the workspace has no text steps yet. Say so, and give the user the texts to send themselves, outside the sequence.

Leave `after` out to count `wait_days` from the day the person starts. A replace holds all text steps: a stored step you leave out is deleted, so send it back with its `id` to keep it. On a segment, `steps=[]` gives its people the campaign's text steps again. A step sent without its `id` is a new one. On a campaign that already runs, a new step goes at once to the people whose day for it has passed, so say that before you save. Left out are the people who had a later step or every step there was, and those who had the step at its place. `sender_member_id` is a member of the workspace; left out, the campaign's owner sends. Write a sender's name in a text only when that person sends the step.

When the workspace's client approves its copy, a save goes to the client for approval, and a campaign that is sending is paused until they approve. Say that before you save.

When the save answers `role_required`, the campaign has no role. `not_enabled` names a channel this workspace does not have. `first_message_content` names the `text` or `imessage` step that holds a link, an address, a number or an amount. A `warnings` entry `unfilled_token:Name` on a saved step means nothing fills the variable `Name`, so nobody gets that step until you correct the name or add a fallback. `not_supported` names a step with `{{asset_link}}`: a text has no Studio page, so put the page in an email or a LinkedIn message.

## Why a text message did not reach someone

When the user asks why nobody, or one person, got a WhatsApp, iMessage or Instagram message, look in this order. The first two explain "nobody":

1. **The steps.** `whatsapp(operation="message-sequences-get", campaign_id=<campaign id>)`, and a segment's own with `whatsapp(operation="segment-message-sequences-get", segment_id=<segment id>)`. A 404 for a campaign you can read: the workspace has no text steps yet. No step on that channel: none was planned, so none was skipped.
2. **What a step waits for.** `waiting` on a step says who it does not reach now. `noAccount`: the teammate who sends it has no connected account for that channel, so they connect one (Delivery, in the app) or the step gets another sender. `handlesToAccept`: Instagram handles a teammate still has to accept. `numbersInSkippedCountries`: people the WhatsApp settings leave out, for the country of their number or, with no number, of where they live. A step that waits, or whose day has not come, is in nobody's events.
3. **One person.** `contacts(operation="events", contact_id=<contact id>, event_type="message_step_skipped")`. Each event has the `channel` and a `reason`; `event_type="message_step_sent"` lists what went out. There is no count for a whole campaign: read the people the user names, or a few of them, and say that it is a sample.

Someone whose day has passed and who has no event at all was stopped or held before the step, and that leaves no event: marked do not contact, on the blocklist, unsubscribed, already answered, rejected for the role, or written to as another record of the same person. `contacts(operation="get", contact_id=<contact id>)` shows `doNotContact` and `sequenceStopReason`.

Say the reason in plain words, never by its code name:

| Reason | Say |
|---|---|
| `no_number` | No mobile number was found for them |
| `no_handle` | No Instagram handle was found for them |
| `no_person` | They could not be matched to a person, so there was no number or handle to look up |
| `not_on_whatsapp` | Their number is not on WhatsApp |
| `opted_out` | They asked not to be messaged |
| `do_not_call` | Their number is marked do not call |
| `country_blocked` | Their number is in the EU, the EEA or the UK, or they have no number and live there, and WhatsApp messages there are off in the WhatsApp settings, or the country of their number could not be read |
| `unanswered_limit` | They already had as many messages in a row without an answer as the channel takes |
| `first_message_content` | The iMessage holds a link, an email address, a phone number or an amount, which is refused until they have answered |
| `text_not_filled` | A variable in the text had no value for them and no fallback |
| `later_step_sent` | The step waited, and a later step went out to them first |
| `outcome_unknown` | It may have arrived: the channel never confirmed it, and it is not sent again |
| `provider_rejected` | WhatsApp, iMessage or Instagram refused the message |
| `retry_exhausted` | The channel did not take the message after several tries |

For any other reason, say that the step was skipped and that you cannot tell why.

## Rules outside the app

Facts to know, not legal advice. Say them once when the user plans to text candidates or writes to people in the EU, then do as they decide.

- WhatsApp's [business policy](https://whatsappbusiness.com/policy/) lets a business write only to people who gave it their number and agreed to be contacted. WhatsApp can limit or remove an account that does not follow it.
- WhatsApp's [terms for its normal app](https://www.whatsapp.com/legal/terms-of-service) forbid bulk and automatic messages, so a number can be banned. The EU and the UK have their own version.
- [GDPR Article 14](https://gdpr-info.eu/art-14-gdpr/): whoever holds data about a person that did not come from that person tells them who they are and where the data came from, at the latest in the first message. "I'm Jo, a recruiter at Acme. I found your profile on LinkedIn." covers those two. The article asks for more, such as what the data is used for: a link to the company's privacy notice for candidates, in an email, is the usual place.
- Someone who asks you to stop is not written to again, on any channel.
