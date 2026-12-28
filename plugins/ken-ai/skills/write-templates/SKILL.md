---
name: write-templates
description: Write a template people send again and again - an email or iMessage reply template, or a WhatsApp message template - from what it is for, from an example, or from a reply already written, with the right variables, and save it to the workspace.
---

# Templates

A template is text a person sends many times, with variables where the reader's details go. This skill writes one and saves it for the whole workspace. It does not answer a reply in the inbox (`load_skill("reply-handling")`), write a campaign's emails, or write instructions a model follows.

| Kind | Where it is used | Save with | Variables |
|---|---|---|---|
| Reply template, email | A person inserts it in a reply | `replies(operation="reply-templates-create")` | `{{first_name}}`, `{{company}}`, `{{sender_name}}` |
| Reply template, iMessage | The same, plain text | the same, with `channel="imessage"` | `{{first_name}}`, `{{company}}`, `{{sender_first_name}}`, `{{sender_name}}` |
| WhatsApp message template | A person or a workflow sends it | `whatsapp(operation="message-templates-create")` | `{{person.first_name}}`, `{{person.last_name}}`, `{{person.full_name}}`, `{{person.title}}`, `{{account.name}}`, `{{sender.first_name}}`, `{{sender.full_name}}`, `{{sender.company}}` |

Use only the variables of that kind, spelled exactly so. A name from the other kind is never filled in: WhatsApp refuses the save, and a reply template keeps it as typed until the person replaces it by hand.

`{{sender_name}}` is the sender's first name in email and their full name in iMessage, where the first name is `{{sender_first_name}}`. Sign an iMessage off with `{{sender_first_name}}`.

When neither the request nor the example names a channel, write an email reply template.

## 1. Know what it is for

The one thing you need is what the template answers or does ("they ask for pricing", "two days after a demo"). Take it from the request, the example, or the reply you were given. Only when none of them says, ask that one question. Do not ask for a name, a tone or a length: choose them.

## 2. Look before you write

List the templates of that kind first: `reply-templates-list` (with `channel="imessage"` for iMessage) or `message-templates-list`. When one already does this job, say so and offer to change it instead of adding a second. Read the one or two nearest: the new one should sound like them.

A fact about the company (a price, a customer, a number, a feature, a link) comes from the request, an existing template, or Knowledge: `knowledge(operation="search", q="...")` for one fact, `knowledge(operation="context", purpose="...")` for several. When none has it, write a clear gap such as `[price - confirm]` and tell the person. Never invent one.

## 3. Write it

- Say one thing and ask for one thing. Email: 40 to 90 words. WhatsApp and iMessage: 1 to 3 short sentences.
- Start the way a person would. No "I hope this finds you well", no praise nobody asked for, no signature: the sender's own is added.
- Leave out anything true only today: a date, a time slot, one person's detail.
- Email and iMessage bodies are plain paragraphs with a blank line between them. Write no HTML tags, even when a template you read has them.
- The name says when to use it ("Pricing question"), at most 60 characters, not "Template 3". For a reply template the description says the same in one sentence.

**From a reply that is already written.** Keep the person's words. Change only what ties the text to one reader: their first name becomes `{{first_name}}`, their company `{{company}}`, the sender's name `{{sender_name}}` (in an iMessage template, the sender's first name `{{sender_first_name}}`; in a WhatsApp template, `{{person.first_name}}`, `{{account.name}}` and `{{sender.first_name}}`). A figure, a date or a name that belongs to one deal becomes a gap the sender fills, in square brackets: the price, discount or number of seats quoted to this buyer (`[price]`), a day or a time slot (`[day and time]`), a person, a customer or a product named only for them (`[name]`). A price in a reply is that deal's price: it becomes a gap even when it reads like a list price, unless the person says it holds for every buyer. Never drop a sentence without saying which one. When you tell the person, list each thing you replaced.

## 4. Save it

Show the person the name and the whole text, and save once they say yes. This holds for a new template and for a change to an existing one: a template is live for the team as soon as it is saved, and there is no draft. Save it one time only: every create adds another template.

Create with the name, the body and, for a reply template, the description. To change one, `reply-templates-update` or `message-templates-update` with only the fields that change.

- **A WhatsApp template with a gap is not saved**, new or changed: a workflow sends the text as it stands, `[price - confirm]` included. Give the person the text with the gap in it, name what is missing, and save it once they fill it and say yes.
- **The person's role cannot save templates** when the create is not listed for you, or the save is refused with `permission_denied` for `workspace_settings`: give them the text and say an Admin or Editor can save it.
- **The channel is off for this workspace** when the `whatsapp` tool is not there, or an iMessage save is refused with `not_enabled`: give them the text and say so.

Then say in two or three lines what it is called, what it is for, and each gap left to fill. For a new template, add one sentence: the whole team can see and use it from now on.

## No Kenso account yet

These steps run on the Kenso MCP server, which signs in with a Kenso account. If the user has none, send them to https://app.ken.so/get-started to create one, then sign in when the agent asks.
