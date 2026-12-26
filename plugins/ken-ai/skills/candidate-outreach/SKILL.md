---
name: candidate-outreach
description: Write to candidates about a role on LinkedIn, by email or in a text message - the first message, its length, pay, the follow-ups, who signs them and when they go. Use when writing, improving or judging messages for a campaign with a role.
---

# Candidate Outreach

Write to candidates about one role in Kenso. Each reader has a job and did not ask to hear from you. They answer when the message shows that you read their work, names the role plainly and asks one small thing.

Read the role with `roles(operation="get", role_id=<role id>)`. A campaign's role id is in `campaigns(operation="get", campaign_id=<campaign id>)`. With no role yet, `load_skill("role-intake")` makes one first.

When `roles` is missing or answers 404 without naming a role id, recruiting is off in this workspace: take the role from the user (title, company, place, remote policy, pay and must-haves).

## The first message

Three parts, in this order:

1. **Their own work.** One thing they did that this role needs: a job, a project, a skill. It comes from their profile, or from what is true of everyone in the segment. Write it so that it is true for every person who gets it.
2. **The role.** Title, company, place and remote policy, and the pay (see Pay).
3. **One ask.** A reply, or a short call. One of the two.

Say who you are and where you found them: "I'm Jo, a recruiter at Acme. I found your profile on LinkedIn." Name the place the candidate would recognise, and only when it is true. In a LinkedIn message your own profile already says both.

Every fact comes from the role, the profile or the user. Leave out what nobody gave you, such as pay, perks or the size of the team, or ask for it. Write about their work and never about age, sex, race, origin, religion, health or family, and never say that they look open to work or unhappy where they are.

## Length

| Where | Words |
|---|---|
| LinkedIn message or InMail | under 50 |
| WhatsApp, iMessage or Instagram message | under 50 |
| LinkedIn connection note | one sentence, about 150 characters, no link |
| Email | 50 to 100. When the email rules in use give a narrower band, stay in that band |

The subject of an email or InMail names the company and the person, or the company and the role: "Acme and {firstName}: backend role".

## Pay

When the role has pay, put it in the first email or LinkedIn message as a range, with the currency and the period. Keep it out of the connection note, which has no room, and out of every text message until they reply (see Text messages). When the user wants pay left out, leave it out.

## Follow-ups

- **Three or four messages, four to five days apart.** Most of the replies that will come have come by the third.
- **Each one adds something new**: what the person would own, who they would work with, the pay, the answer to what candidates usually ask. It reads well alone, to someone who never saw the one before it.
- **The first message comes from the recruiter, the last follow-up from the hiring manager**: their name, and one thing they said about the job. Get the name and the words from the user. A campaign's emails and LinkedIn messages all go out from the campaign's own senders, so sign as the hiring manager only when the sender is theirs. Otherwise the recruiter passes the words on: "Dana leads the team and asked me to add one thing."

With LinkedIn and email together, LinkedIn goes first: the connection request on day 0, the message once they connect, three days later at the earliest, and email when LinkedIn ended without a reply. An email never refers to a LinkedIn message.

When the workspace has Studio and recruiting on, offer a page made for each candidate: why their work fits, the role, the pay range when the role has one, the hiring steps and a way to book a call. Its link goes in a follow-up email or LinkedIn message, not in the first message, and never in a text message.
How to fill and link it: `load_skill("studio-asset", reference="references/role-pitch.md")`.

## Text messages

A WhatsApp, iMessage or Instagram message lands between messages from friends. The sender's name is often not shown, so the first line says who you are, which company, and where you found them. Plain text, one question.

An iMessage to someone who has not replied yet is refused when it holds a link, an email address, a phone number or a money amount, a follow-up included. Keep all four out of every text message on any of these channels until they reply.

How well a cold text message works for hiring is opinion: nobody has published numbers. Say so when the user asks.

## Examples

The role: Senior Backend Engineer at Acme, Berlin or remote in the EU, EUR 85,000 to 100,000 a year. The segment: people who built payment systems.

LinkedIn message:

> Hi {firstName}, you have built payment systems, and that is the job here. Acme is hiring a Senior Backend Engineer to own its ledger, in Berlin or remote in the EU, EUR 85,000 to 100,000 a year. Would you like to hear more?

Email:

> Subject: Acme and {firstName}: backend role
>
> Hi {firstName},
>
> I found your profile on LinkedIn. You have built payment systems, and few people have.
>
> Acme is hiring a Senior Backend Engineer to own the ledger that every customer invoice runs through. The job is in Berlin or remote in the EU and pays EUR 85,000 to 100,000 a year. You would choose how the next version is built.
>
> Would you like to hear more? A reply is enough.
>
> Jo Meyer
> Recruiter, Acme

First text message:

> Hi {firstName}, Jo here, a recruiter at Acme. I found your profile on LinkedIn. We are hiring a Senior Backend Engineer for our payments team, in Berlin or remote, and your work looks close to it. Shall I send you the details?

## Before you show it

Read each message as the candidate. It is ready when all of these hold:

- The first message has their work, the role and one ask. An email or a text message also says who writes and where they found them.
- Pay is in the first email or LinkedIn message when the role has it.
- Each follow-up adds something the earlier ones did not have.
- Every fact is in the role, in the profile or in what the user said.
- Each text is within its length.

Then show the whole sequence, each message with its day, its channel and who it comes from.

- Before you save a sequence or promise a channel, read `load_skill("candidate-outreach", reference="references/channels.md")`: what is connected, how each channel is saved, what it refuses.
- Before you quote a number, or when the user doubts a rule, read `load_skill("candidate-outreach", reference="references/evidence.md")`: each study, what it covers, and what is only opinion.

## No Kenso account yet

These steps run on the Kenso MCP server, which signs in with a Kenso account. If the user has none, send them to https://app.ken.so/get-started to create one, then sign in when the agent asks.
