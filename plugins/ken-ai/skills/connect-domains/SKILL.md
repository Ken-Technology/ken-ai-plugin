---
name: connect-domains
description: Connect customer-owned sending domains by changing their nameservers at the registrar (no transfer). Plan, paste names, preview with the registrar and its steps, MX/site confirm, import, registrar NS change, then nameserver check.
---

# Connect domains

Connect domains the user already owns to Kenso by changing their nameservers at the registrar, and nothing else: no transfer, no new registrar, and renewal stays where it is. Kenso creates and owns the DNS zone and returns **Kenso Cloudflare nameservers**. Never ask for a customer's Cloudflare API token: tokens are not supported. A domain registered at Cloudflare Registrar cannot change its nameservers, so it cannot be connected: recommend a new domain from Kenso instead. `domain-selection` holds buying (search, checkout).

Preview and import need Delivery edit access (owners, admins and editors by default); the plan, capacity and import-list reads need Delivery view.

Imported domains get Kenso inboxes, so import is paid like any Kenso inbox. There is no registration charge.

Read who pays the inboxes, never infer it from the plan's name: `addOns` on `billing(operation="billing-plans-list", client_id=...)`. When it lists `inbox`, a card pays each inbox every month at that price (`usdCents` / 100 in dollars), never credits. Without it, they are on the plan when the sending plan has `balance.creditsExempt` true, and cost credits every month otherwise. A white-label child never has it: its parent workspace pays.

An import takes Google or Outlook mailboxes (deliverability rule 6, in the `deliverability-guard` skill's `rules.md` reference). Azure is not offered for new inboxes. SMTP sending is bought as Sending volume, which connects the person's own domain itself, where the workspace has it (rule 5).
For that, load the `sending-volume` skill when the `sending_volume` tool is listed for you.

## 1. Plan and capacity

The plan, not you, turns the goal into inboxes and domains per provider. Do not work out counts by hand. Its facts: Google takes 1-5 inboxes per domain and Outlook 3-5 (Microsoft 365 needs at least 3), Azure 1-50, every imported domain gets at least one mailbox, and an import takes at most 50 domains. Planning rate: Google and Outlook 25 emails a day each, Azure 5 (a mailbox's own sending ceiling is higher: 50 for Google and Outlook, 30 for Azure and SMTP). New payers are limited to 3 domains and 10 inboxes (Azure inboxes count) until 14 days of paid history.

1. Read `inboxes(operation="delivery-defaults-get")` for the senders, forwarding URL and website answer.
2. Size the import as `infra-planning` says: `domain_orders(operation="sending-plans-create", emails_per_day=500, mix={"google": 0.67, "microsoft": 0.33}, domains=[{"name": "acme.io", "provider": "google", "kind": "import"}], senders=[...])`. Quote its numbers, and use its `importCart` as the import body in step 5.
   - Credits pay the inboxes: `cost.dueOnConnect` is their first month. Nothing is charged at import, but the import is refused unless the credits cover it, and it is charged as each domain is set up. `balance.shortfallCredits` is the credits to buy before the import.
   - A card or the plan pays them: quote no credits and ask for no packs.
3. Read `limits.planDailyEnforced` from the plan. `false`: daily send is a planning figure, and you make no other capacity read. `true`, or the field is missing: daily send is a hard cap, and the plan does not check what is left of it. Read `remaining` from `triggers(operation="sending-capacity-get", client_id=...)`, then:
   - With `remaining` 0, import nothing.
   - If `emailsPerDay.toAdd` (what the goal still needs) is above `remaining`, plan again with `emails_per_day` at `emailsPerDay.existing` (what the workspace's inboxes send now) plus `remaining`: the call of step 2, `domains` and `senders` included. Import only from the new `importCart`. The first cart is over capacity, even when the user already said yes to it.
4. When credits pay the inboxes: `billing(operation="credits-get", client_id=...)` for `display.available`.
5. `billing(operation="billing-subscription", client_id=...)`: `managedByWorkspace` set is a white-label child, whose parent workspace runs its billing. Its `caps.mailboxes` and `caps.domains` count every inbox and domain in the workspace, connected ones included. Count them with `inboxes(operation="list", client_id=...)` and `domains(operation="list", client_id=...)` (follow `cursor` while `pagination.hasMore` is true). When `current + cart` would exceed a cap, shrink the goal and plan again before preview.

Daily send is emails a day: do not compute `emailLimit / 30`, and never clamp to `kenMailboxSlots`, which does not cap mailbox count.

Do not submit an over-capacity cart. Preview counts only one mailbox of daily per domain, so a cart that previews clean can still fail OverCapacity on import.

## 2. Paste names

Collect apex names into platform pools (Google, Outlook): lowercase, no subdomains, enough in each pool for the inbox counts from step 1.

## 3. Preview

`domain_orders(operation="domain-imports-preview", client_id=..., domains=[{"name": "acme.io", "platform": "GOOGLE"}])`, with `MICROSOFT` for Outlook.

Each row also names the `registrar` (its `guide` is the key of that registrar's nameserver steps) and `nameserversChangeable`. False is Cloudflare Registrar: tell the user that domain cannot connect and recommend a new domain from Kenso, never a transfer. Both are null when the lookup failed: carry on and ask the user which registrar the domain is with.

| `eligibility` | What to do |
|-------|------------|
| Eligible | Include. `risk_confirmed=false` |
| InUseMx (the domain already receives mail) | `requiresConfirm`: a warning, not a hard fail. Ask the user to Continue on that name. If yes, `risk_confirmed=true`. If no, drop it |
| LiveWebsite (the domain serves a live site) | Same as InUseMx |
| LookupFailed | Cannot submit. Check it again later. Keep it off the cart |

- A name that cannot take its platform (`platformAllowed` false or `PlatformUnavailable`: Google needs Google Workspace availability, Outlook needs Microsoft 365): drop it or move it to the other of Google and Outlook.
- A name on Spamhaus DBL or SURBL still imports: Kenso tracks the listing and never refuses or pauses for it. A fresh name stays cleaner, so say it is listed and let the user choose. `DomainBlocklisted` comes back only while Kenso refuses listed names: drop the name and pick another, since neither a retry nor confirming (`risk_confirmed`) lifts it.
- If a pool falls below packing minimum after drops, go back to step 1 or 2.
- Paid-plan errors and over-capacity are hard stops (see Errors). Import needs billing Active or Trialing on any plan but Free.

Done when every warning is confirmed or dropped, packing holds, and `canSubmit` is true (or the only failures are names you dropped).

## 4. Identities and forwarding

Forwarding URL is required (`http://` or `https://`). Prefill from the workspace website; otherwise ask. A Kenso site is never a forwarding URL: one is stored as `https://ken.agency`. The workspace owner email becomes the catch-all; import fails without it.

Per mailbox: `first_name`, `last_name`, `username` (local-part only), optional `profile_picture_url` for Google/Outlook (omit for Azure). Usernames: lowercase, unique per domain, from the sender's real name, `first.last` first, no role names. More in `references/usernames.md`.

When credits pay the inboxes, price the cart: `billing(operation="credit-estimates-create", client_id=..., kind="infra", items=[{"action": "ken_inbox_monthly", "quantity": <Google + Outlook mailboxes>}, {"action": "azure_domain_monthly", "quantity": <Azure domains>}])` (drop a zero item). Import needs the first month in available credits. If `sufficient` is false, show `display.availability` and shrink the cart or buy credits first.

**Website question (workspaces with domain pages).** Before you import domains, ask the person: "What should people see when they open these domains? A rebuild of your website (recommended) or a redirect to your website?" A rebuild shows a copy of their home page on every one of these domains; a redirect sends visitors to their website. Never choose for them. Pass the answer as `website_mode`: `page` for the rebuild, `redirect` for the redirect. Where domain pages are on (a workspace member then has the operation `outbound-site-get`), the import is refused without it; in any other workspace, do not ask and leave `website_mode` out. When `delivery-defaults-get` returns a `websiteMode` with `source` `stored`, do not ask again: state it ("your saved choice is a rebuild of your website") and use it unless the person changes it. Without a stored answer you ask.

Show the cart (names, platform, mailbox count, monthly price: `display.summary` in credits, or the `addOns` price times the inboxes in dollars, forwarding URL, website mode; nameservers come back after import). Get a yes.

## 5. Import

```
domain_orders(
  operation="domain-imports-create",
  client_id=...,
  forwarding_url="https://acme.com",
  website_mode=...,  # the person's answer: "page" or "redirect"
  domains=[{
    "name": "acme.io",
    "platform": "GOOGLE",
    "risk_confirmed": false,
    "mailboxes": [{"first_name": "Ada", "last_name": "Lovelace", "username": "ada.lovelace"}]
  }]
)
```

Partial success is normal. For each `accepted` row, show the **Kenso Cloudflare nameservers** from `nameservers` and record `domainId`. They differ per domain: copy them, never invent them. For a rejected row, show `errorReason` and continue.

`domain_orders(operation="domain-imports-list", client_id=...)` then lists the imports: `id` (same value as `domainId`), `status` (`setting_up` after import) and `expectedNameservers`.

## 6. Registrar nameservers

Load `references/registrar-steps.md` and give only the section for the row's `registrar.guide` key.

For a registrar with no guide, or a lookup that failed, ask which registrar it is and use the general steps:

1. Open the domain at their registrar.
2. Replace the current nameservers with the pair shown for that domain.
3. Save. DNS can take minutes to hours.

If the domain sits on someone else's Cloudflare account, they still point NS at the Kenso pair and leave the old account.

Done when the user says they updated nameservers, or they want to wait.

## 7. Check nameservers

After they confirm, call `domains(operation="check-nameservers", domain_id=..., client_id=...)` once per imported domain still setting up. Show `status`, `zoneStatus`, `activated` and `waitingForCredits`. Do not loop it on a timer: one shot on user request, then `domain-imports-list` if they want a table. `domains(operation="get", domain_id=...)` shows the last result under `nameservers` (`expected`, `current` and `status`: `active`, `action_required` or `pending`).

Kenso checks the nameservers every 15 minutes on its own. After 24 hours without an active zone the status becomes action required (still waiting: nameservers do not expire, so fix them at the registrar and it clears). After 14 more days the import is given up (`failed`).

`waitingForCredits` true: the nameservers already point at Kenso, but setup waits until the first month of the domain's inboxes, and of any inboxes bought but not charged yet, can be paid. `waitingReason` says how, and setup continues on the next check:

- `credits`, or no `waitingReason`: show `requiredMillicredits` and `availableMillicredits` as credits (divide by 1,000) and send them to buy credits at https://app.ken.so/<workspace id>/settings/billing.
- `card_billing_not_started`: a card pays for their inboxes, and that monthly billing has not started. Give them the `checkoutUrl` from `domains(operation="check-nameservers", domain_id=...)`: it saves the card, and setup then continues by itself. No `checkoutUrl`: someone who manages the workspace's billing has to ask for it. Never offer credits.
- `invoice_unpaid`: an invoice of that billing is unpaid. Send them to update the card at https://app.ken.so/<workspace id>/settings/billing, never to buy credits.
- `billing_managed_by_parent`: the workspace that manages their billing pays for the inboxes by card, and has to start that billing or pay its invoice. Tell them to ask that workspace; they cannot pay here.

## Errors

| Signal | What to tell the user |
|--------|------------------------|
| Paid-plan / Forbidden / `PLAN_FEATURE_NOT_AVAILABLE` | Free cannot import onto Kenso inboxes. Connect your own inboxes in the app, or pick Basic, Growth or Pro at https://app.ken.so/<workspace id>/settings/billing. Show the message, and `error.recovery.summary` when present |
| `CARD_REQUIRED` | This needs a card, and credits don't replace it. With a `checkoutUrl`, give the person that link; without one, follow the message. White-label child: ask the parent workspace |
| `INSUFFICIENT_CREDITS` | Not enough credits for the first month of the imported inboxes. Show the message (it carries the credits needed and available). Shrink the cart, or buy credits at https://app.ken.so/<workspace id>/settings/billing and retry. Dfy: the Kenso team adds credits. White-label child: ask the parent workspace |
| `FREE_CREDITS_NOT_ELIGIBLE` | Free and bonus credits can't pay for domains or inboxes, and the bought credits fall short. Show the message (it carries the credits needed, the credits that can pay, and the free part). Buy credits at https://app.ken.so/<workspace id>/settings/billing and retry. Dfy: the Kenso team adds credits. White-label child: ask the parent workspace |
| OverCapacity / remaining too small | Hard cap only; not a mailbox-slot limit. Show `remaining` from `triggers(operation="sending-capacity-get", client_id=...)`, plan again with `emails_per_day` at `emailsPerDay.existing` plus `remaining`, and import from the new `importCart` |
| "workspace mailbox cap" / "workspace domain cap" | White-label child at its parent's cap. Shrink the cart or ask the parent workspace to raise it |
| DomainPendingElsewhere | Another workspace started importing the name (its import is still pending, lapsed or was deleted) and never moved its nameservers. Say so, then show `claim.recordName` and `claim.recordValue`. When you do not have the import answer any more, `domain_orders(operation="claim", domain=..., client_id=...)` returns the same record. The user adds that TXT record at the domain's own DNS (where they edit its records today), waits for DNS to update (minutes, sometimes longer), then you retry the import. Only a workspace that controls the DNS can add it |
| ClaimLookupFailed | The TXT record could not be read right now. Retry later. Not the same as LookupFailed |
| ConfirmRequired | MX or live site. Continue or drop that name |
| Owner email missing | Set the workspace owner email, then retry |

Existing domains are read and changed with the `domains` operations or on the Inboxes tab, https://app.ken.so/<workspace id>/delivery?tab=inboxes, not in this cart. Inbox tuning after the domain is active belongs in `inbox-configuration`.

## No Kenso account yet

These steps run on the Kenso MCP server, which signs in with a Kenso account. If the user has none, send them to https://app.ken.so/get-started to create one, then sign in when the agent asks.
