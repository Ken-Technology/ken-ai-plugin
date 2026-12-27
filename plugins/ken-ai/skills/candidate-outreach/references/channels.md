# Channels for writing to candidates

Use only channels the workspace has connected. When the user asks for one that is not, say so, name where it is connected (Delivery, in the app) and write for the ones that are.

| Channel | Read what the campaign sends from |
|---|---|
| LinkedIn | `campaign_senders(operation="list-linkedin-accounts", campaign_id=<campaign id>)` |
| Email | `campaign_senders(operation="list-inboxes", campaign_id=<campaign id>)` |

An empty list means that channel sends nothing for this campaign.

A save on a campaign that is sending changes what goes out next. Say so when you show the texts. A replace holds the whole sequence: read the current steps first and send back the ones that stay, with their `id`.

## LinkedIn

A connection request with a note on day 0, then a message. The message goes once they connect, three days after the request at the earliest. When they have not connected after 14 days, or the number the campaign is set to, the request is withdrawn and they get no message on LinkedIn. An InMail reaches them only when the sequence has a message step for people who did not connect, and it needs a subject. A campaign can also leave unanswered requests open instead of withdrawing them: there the first message goes to them as an InMail, unless that step is only for people who connected.

- The note takes no link. An account without LinkedIn Premium sends 200 characters, and a filled name makes the note longer.
- The message takes 1,900 characters, the InMail subject 200.
- A second or third message goes only to people who connected.
- LinkedIn texts fill `{firstName}`, `{lastName}` and `{companyName}`, each with a fallback if you want one, such as `{firstName|there}`.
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

LinkedIn first, then email, is a setting of the campaign. Read it with `campaign_senders(operation="get-linkedin-settings", campaign_id=<campaign id>)`. To set it: `campaign_senders(operation="replace-linkedin-settings", campaign_id=<campaign id>, is_enabled=true, channel_policy="linkedin_first_email_fallback", not_accepted_after_days=14, is_withdraw_enabled=true, stop_linkedin_on_email_reply=true, stop_email_on_linkedin_reply=true, stop_sequence_for_company_on_reply=false)`. With it, a reply on one of the two stops the other, and one candidate's reply never stops a colleague's sequence.

## Email

Work email. With LinkedIn first, it goes to people whose LinkedIn steps ended without a reply: they did not connect in time, or they got the messages and did not answer.

Read `email_sequences(operation="segment-email-sequences-get", segment_id=<segment id>)`, then save with `email_sequences(operation="segment-email-sequences-replace", segment_id=<segment id>, steps=[...], expected_modified_at=<modifiedAt of the read>)`. Leave `expected_modified_at` out only when the read says there is no email sequence yet. 409 `stale_write` means someone changed the emails after your read, and nothing was saved: read again and make the change on that copy, never send the old steps again. How a body, a subject and an AI line are written so the save takes them: `load_skill("create-campaign", reference="references/email-copywriting.md")`.

## WhatsApp, iMessage and Instagram

A campaign's sequence holds LinkedIn and email steps. Write a text message as text the user can send themselves, and say that it is not part of the sequence.

## Rules outside the app

Facts to know, not legal advice. Say them once when the user plans to text candidates or writes to people in the EU, then do as they decide.

- WhatsApp's [business policy](https://whatsappbusiness.com/policy/) lets a business write only to people who gave it their number and agreed to be contacted. WhatsApp can limit or remove an account that does not follow it.
- WhatsApp's [terms for its normal app](https://www.whatsapp.com/legal/terms-of-service) forbid bulk and automatic messages, so a number can be banned. The EU and the UK have their own version.
- [GDPR Article 14](https://gdpr-info.eu/art-14-gdpr/): whoever holds data about a person that did not come from that person tells them who they are and where the data came from, at the latest in the first message. "I'm Jo, a recruiter at Acme. I found your profile on LinkedIn." covers those two. The article asks for more, such as what the data is used for: a link to the company's privacy notice for candidates, in an email, is the usual place.
- Someone who asks you to stop is not written to again, on any channel.
