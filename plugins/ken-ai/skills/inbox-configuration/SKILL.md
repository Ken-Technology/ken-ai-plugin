---
name: inbox-configuration
description: Use when tuning existing sending inboxes (daily limits, display names, signatures, reply forwarding, warmup pause/resume). New domains go through infra-planning and domain-selection.
---

# Inbox configuration

Tune existing sending inboxes with the `inboxes` facade. New domains and inboxes are sized in `infra-planning` and ordered in `domain-selection`.

Never call inbox create or disconnect. Restate any update / bulk-update / rename / warmup change as a short summary and get a yes before mutating. Writes need Delivery edit access (owners, admins and editors by default).

## 1. Read state

`inboxes(operation="list", client_id=...)` for the inventory (optional `status`), `inboxes(operation="get", inbox_id=...)` for one inbox.

Summarize per inbox: address, domain, daily limit, display name. The inboxes page is https://app.ken.so/<workspace id>/delivery?tab=inboxes.

## 2. Daily limits

- Healthy Google and Outlook inboxes past the send ramp: **30-50/day**.
- New Google and Outlook inboxes: the send ramp sets the pace, starting at **5/day** and adding 2 per sending day, up to 30. They do not need warmup first.
- SMTP inboxes, Azure inboxes included, send at the limit the product sets for them (deliverability rule 5 and its line under "What the product does today", in the `deliverability-guard` skill's `rules.md` reference): read it before you suggest a number, and never suggest more.
- Never suggest **more than an inbox's ceiling**: 50/day for Google and Outlook, 30/day for Azure and SMTP. A higher value is capped at the ceiling.
- `0` pauses that inbox. No explicit limit means the planning rate (Google and Outlook 25, Azure 5): that is what capacity is sized with, not the ceiling.

Leave create-time limits unless the user asks. Do not raise limits on a domain that is still setting up. On an inbox with warmup on, warmup sends share the same provider budget, so leave room for them. Give one sentence on why the limit protects deliverability.

After the user approves a number:
`inboxes(operation="update", inbox_id=..., changes={"daily_send_limit": 40})`. For many: `inboxes(operation="bulk-update", ids=[...], changes={"daily_send_limit": 40})`.

## 3. Display names

`inboxes(operation="update", inbox_id=..., changes={"first_name": ..., "last_name": ..., "display_name": ...})`, with only the names you change. Instant and safe. Bulk-update cannot set display names.

## 4. Signatures

`inboxes(operation="update", inbox_id=..., changes={"signature": ...})`, or `inboxes(operation="bulk-update", ids=[...], changes={"signature": ...})`.

The sender tokens `{sender_first_name}` and `{sender_last_name}` are filled at send time. Preview the HTML first. A signature is plain text, or HTML that is reduced on save to bold, italic, links and line breaks (at most 10,000 characters); a link to a Kenso domain is refused.

New mailboxes get the workspace signature default: read it with `domain_setup(operation="delivery-defaults-get")` (`signatureHtml`), change it with `domain_setup(operation="delivery-defaults-update", signature_html="...")`, or empty it with `clear=["signature_html"]` (a blank value is refused). Mailboxes that already exist keep their own signature until you update them here.

## 5. Usernames (rename)

`inboxes(operation="rename", inbox_id=..., local_part="jane.doe")` changes the part of the address before the `@` on an inbox Kenso bought, in place on the same mailbox, never a replacement purchase. The domain stays. It needs Delivery edit access and a yes: restate the old and the new address first. `local_part` is the username only (no `@`, no domain), lowercase, `first.last` first, no role names (`connect-domains` `references/usernames.md`).

`warnings` in the answer lists follow-up steps that did not finish after a rename that worked. A rename is refused with 409 `invalid_state` on an inbox Kenso did not buy, with 409 `conflict` (`address_in_use`) when another live inbox has the address, and with 400 `validation_failed` on `localPart` when the username is invalid or the mail provider rejected it (show the provider's message). On 503 the provider did not answer and nothing changed: retry later. Names and display names are `update`, not rename.

## 6. Reply forwarding and warmup

Forward to the client's own external email only:
`inboxes(operation="update", inbox_id=..., changes={"forwarding_destination": ...})`, or `bulk-update` with `ids`; `null` turns it off. Details, plus warmup status and pause/resume: `references/forwarding-and-warmup.md`.

Warmup is optional and off by default: new inboxes are not enrolled and rely on the send ramp (section 2). Kenso does not recommend warmup, so never suggest turning it on. Inboxes already warming keep warming. When the user asks to turn warmup on or resume it, first tell them in one or two sentences: there is no independent evidence that warmup networks improve inbox placement or replies with real prospects (every positive number comes from a warmup vendor), and Validity's Heatwave blocklist, used or evaluated by Proofpoint, Spamhaus, Comcast and SURBL, lists domains that trade automated warmup mail, with listings that never expire, while Google and Microsoft document a slow ramp of real sending instead. Turn it on only after they confirm.
`inboxes(operation="get-warmup", inbox_id=...)` reads it; `inboxes(operation="update-warmup", inbox_id=..., enabled=true)` turns it on or resumes it, `enabled=false` pauses it.

## 7. Boundaries

- **New inboxes / domains**: `infra-planning`, then `domain-selection`. Do not promise a free domain.
- **Connecting mailboxes**, a CSV import included: `delivery-setup`.

## Refusal handling

| Code | What to tell the user |
|------|------------------------|
| `PLAN_FEATURE_NOT_AVAILABLE` | Managed sending infrastructure is on paid plans - upgrade at https://app.ken.so/<workspace id>/settings/billing. Show `error.recovery.summary` when present. |
| `INBOX_LIMIT_REACHED` | Show `used` / `limit` / `remaining`. Offer: stay within remaining allocation (or rebalance limits), or upgrade. |

If they need more daily send than they have, load `infra-planning`. When headroom is zero, help them get more from existing inboxes instead of framing it as a system error.

## No Kenso account yet

These steps run on the Kenso MCP server, which signs in with a Kenso account. If the user has none, send them to https://app.ken.so/get-started to create one, then sign in when the agent asks.
