---
name: domain-selection
description: Use when reviewing sending domains or ordering new ones on a paid workspace, paid in credits or through Stripe checkout.
---

# Domain selection

Review live sending domains. On a paid plan, size the order with the sending plan, then search names and order them from the plan's cart. Never present names as ordered before the order is paid. To import domains the user already owns, load `connect-domains`.

## 1. Paid plan, who pays, and capacity

Every plan but Free buys Kenso domains, with billing Active or Trialing. Free stops here: it cannot buy Kenso domains or inboxes. It connects its own inboxes in the app, or picks Basic, Growth or Pro at https://app.ken.so/<workspace id>/settings/billing.

Before any search or order:

1. `billing(operation="billing-subscription", client_id=...)` for `planType`. On Free or `PLAN_FEATURE_NOT_AVAILABLE`, stop adds and show `error.recovery.summary` when present. If `managedByWorkspace` is set (white-label child), record `caps.mailboxes` and `caps.domains`; its billing is run by the parent workspace.
2. Who pays. Read it, never infer it from the plan's name.
   - Domains: `infraPaidBy` on `billing(operation="billing-entitlements-get", client_id=...)`. `card` (a card payer): in dollars on a Stripe page, never with credits. `credits` (a credit payer): in credits; read `display.available` from `billing(operation="credits-get", client_id=...)`. `kenso`: Kenso pays, so quote no price.
   - New inboxes: `addOns` on `billing(operation="billing-plans-list", client_id=...)`. When it lists `inbox`, a card pays each one every month at that price (`usdCents` / 100 in dollars), whoever pays the domains. Without it, a credit payer's inboxes cost credits every month and a card payer's are on its plan. A white-label child never has it: its parent workspace pays.
   - What a workspace already pays in credits every month stays on credits.
3. Capacity comes from the sending plan (section 2), which is a read and buys nothing. Make no separate capacity read, except on a hard cap:
   - `limits.planDailyEnforced` true, or missing: daily send is a hard cap, which the plan does not check. Read `remaining`, the daily send left, from `triggers(operation="sending-capacity-get", client_id=...)`. If it is 0, stop new orders and work with existing domains. If `emailsPerDay.toAdd` (what the goal still needs) is above it, plan again with `emails_per_day` at `emailsPerDay.existing` plus `remaining`.
   - False: daily send is a planning figure, not a cap.
4. When `limits.canBuy` is false, or `limits.refusal` has a code other than `INSUFFICIENT_CREDITS` or `FREE_CREDITS_NOT_ELIGIBLE`, relay `limits.refusal.message`, stop new orders and work with existing domains.

Never size by hand, and never clamp to `kenMailboxSlots`, which does not cap mailbox count. White-label child only: the caps count every inbox and domain in the workspace, connected ones included. Count them with `inboxes(operation="list", client_id=...)` and `domains(operation="list", client_id=...)` (follow `cursor` while `pagination.hasMore` is true), then require `current + cart` within `caps.mailboxes` and `caps.domains`. Otherwise there is no domain-count allowance.

## 2. Plan first

The plan turns a goal into mailboxes at the planning rate of 25 emails a day per Google or Outlook inbox. Every domain ordered here takes Google or Outlook mailboxes (deliverability rule 6, in the `deliverability-guard` skill's `rules.md` reference). Domains for SMTP sending are picked by Sending volume, where the workspace has it, not here (rule 5). Azure is not offered for new orders.

Every order starts from the sending plan. Read `inboxes(operation="delivery-defaults-get")` first and use its values, saying where each came from: `senders` for the mailbox names, `redirectUrl` for the forwarding URL, `websiteMode` for the website answer. Ask only for what has none. Then:

1. `domain_orders(operation="sending-plans-create", people_per_month=1500, emails_per_person=3, mix={"google": 0.67, "microsoft": 0.33})` (or `emails_per_day=500`). The `mix` keeps SMTP and Azure lines out of the order. Quote it as `infra-planning` says: emails a day, lines, cost a month and due today in what the workspace pays with, timeline, `capped` and `limits.refusal`.
2. Search names (section 5), pick the ones the plan needs, and call the plan again with the same goal and `mix` plus `domains=[{"name": "tryacme.com", "provider": "google", "kind": "register", "quote_usd_cents": 1040}]` and `senders=[{"first_name": "Jane", "last_name": "Doe"}]`. It then returns `cart`, the exact body for `domain_orders(operation="domain-orders-create")`. With no domains it estimates each one and `cost.dueTodayIsEstimate` is true: say the registration part is an estimate until the search quotes are in.
3. A plan with the warning `senders_required` returns no `cart`: ask for sender names, save them with `inboxes(operation="delivery-defaults-update", senders=[...])` when the person wants them as the default, and plan again with `senders`.
4. Build the order from `cart` (section 6), never by hand.

## 3. Naming rules (advice only)

- Never use the bare brand (`acme.com`) or the primary company domain for cold sending, and never offer either as a name to buy.
- Build names from the brand in these patterns: `get{brand}`, `try{brand}`, `{brand}hq`, `use{brand}`, `join{brand}`, `meet{brand}`, `{brand}mail`, `{brand}team`, `go{brand}`, `{brand}app`. Short, pronounceable, no hyphens or numbers.
- Search offers `.com`, `.net`, `.org`, `.shop`; prefer `.com`.

Search before claiming a name is free.

## 4. Read existing domains

- `domains(operation="list", client_id=..., limit=...)` - inventory
- `domains(operation="get", domain_id=...)` - one domain. Its `tagIds` are the mailbox tags (`tags(operation="list")` names them)
- `domains(operation="verify-dns", domain_id=...)` - only when the user asks to recheck the domain's tracking DNS now. It checks the apex record, not the `link.{apex}` click host

Summarize names, status, tracking posture. Domains and inboxes page: https://app.ken.so/<workspace id>/delivery?tab=inboxes.

## 5. Search

Needs a paid plan, Delivery edit access (owners, admins and editors by default), a plan whose `limits.canBuy` is true, and `remaining` > 0 when daily send is a hard cap. Members can read the plan, capacity and orders.

`domain_orders(operation="domain-orders-search", client_id=..., keyword=..., tlds=[...], limit=...)`, or `domain=` for an exact FQDN.

Each hit has `price` and a registrar quote, both in minor units: each `amount` is US cents (`1200` is $12.00). Quote dollars as `amount` / 100, never the amount itself. The registrar quote goes into the plan's `quote_usd_cents` as its `amount`, or into checkout `registrar_price_usd` in dollars. Never send `price` as the registrar quote, or the name is priced too high. Banned names are omitted. Premium is allowed if they pay it.

What the user pays for the first year:

- Card payer: `price`, in dollars. `renewalPrice`, when present, is the yearly renewal, charged to the card. The order's total is the plan's `checkoutTotal`, which can also hold the first month of the inboxes.
- Credit payer: `priceMillicredits` (divide by 1,000 for credits), which a hit has for a card payer too: ignore it there. `renewalPriceMillicredits`, when present, is the yearly renewal.

Show name, the first-year price, and Google/Microsoft availability flags. Do not put Google inboxes on a name that is not Google-available.

## 6. Checkout

Requires Delivery edit access and the billing permission (admins by default). Order only after the user confirms names, platforms, mailbox identities, forwarding URL, and the total.

The plan already prices the cart; re-plan after any change. To check a credit payer's cart the plan does not hold, price it with `billing(operation="credit-estimates-create", client_id=..., kind="infra", items=[...])` with one `domain_registration` item per distinct registrar quote (`registrarPriceUsd`), `ken_inbox_monthly` for Google/Microsoft mailboxes, and `azure_domain_monthly` for Azure domains. The estimate holds only what credits pay, and the order needs that much in available credits. Show `display.summary`. If `sufficient` is false, show `display.availability` and shrink the cart or buy credits first.

**Website question (workspaces with domain pages).** Before you order domains, ask the person: "What should people see when they open these domains? A rebuild of your website (recommended) or a redirect to your website?" A rebuild shows a copy of their home page on every one of these domains; a redirect sends visitors to their website. Never choose for them. Pass the answer as `website_mode`: `page` for the rebuild, `redirect` for the redirect. Where domain pages are on (a workspace member then has the operation `outbound-site-get`), the order is refused without it; in any other workspace, do not ask and leave `website_mode` out. When `delivery-defaults-get` returns a `websiteMode` with `source` `stored`, do not ask again: state it ("your saved choice is a rebuild of your website") and use it unless the person changes it. Without a stored answer you ask.

Send the plan's `cart` as it is: `domain_orders(operation="domain-orders-create", client_id=..., idempotency_key="<a new uuid per order>", ...)` with the `cart` fields (platform values are lowercase: `google`, `microsoft`, `azure`), and, where the workspace has domain pages, `website_mode` from the person's answer or the plan's `savedWebsiteMode`. After a timeout or a 5xx, send the same request with the same key: it returns the first order and buys nothing twice.

With `paidWithCredits` true the order is already paid from credits. With `paidByKenso` true Kenso paid it: there is no link, and an item whose price rose above the quote is not bought and fails. Otherwise the order starts after the payment (`paymentStatus` says whether it is paid): give them `checkoutUrl`, a Stripe page, with `checkoutTotal` (`amount` / 100 in dollars) as what they pay there: the order's own `amount` is the domains alone, without the first month of the inboxes a first order can charge. Then poll `domain_orders(operation="get", order_id=<id>)` until every `items[].status` is `active`, `action_required` or `failed` (in flight: `pending`, `setting_up`, `awaiting_client_approval`). `awaiting_client_approval` is paid and waits for the client to approve in External approvals. `items[].progress.step` says where each domain is in its setup. `domain_orders(operation="domain-orders-list")` lists the workspace's orders.

Older path, only in a workspace without domain pages (`checkout` cannot carry the website answer and is refused there) and when you have no plan `cart`: `domain_orders(operation="checkout", client_id=..., forwarding_url=..., domains=[...])`, each domain with `name`, `platform` (`GOOGLE` or `MICROSOFT`), `registrar_price_usd` from the search registrar quote and `mailboxes`. It answers `orderId` and, unless paid with credits, a Stripe link as `url`. Poll `domain_orders(operation="orders-get", order_id=<orderId>)` until every `items[].userFacingStatus` is `active`, `actionRequired` or `failed`. `orders-list` lists those orders.

- One platform per domain: Google 1-5 mailboxes, Microsoft 3-5 (Microsoft 365 needs at least 3; fewer is refused with `microsoft_min_inboxes`).
- Each mailbox has a first name, last name, username and an optional profile picture (`first_name`, `last_name`, `username`, `profile_picture_url`). Usernames: real name, `first.last` first, no role names.
- Forwarding URL defaults to the workspace website (add `https://` if missing). A Kenso site is never a forwarding URL: one is stored as `https://ken.agency`.
- The workspace owner email is the catch-all; checkout fails without it.

## 7. Present live inventory

| Domain | Status | Notes |
|--------|--------|-------|
| send.example.com | Active | tags / tracking host |

## 8. Mutations on existing domains

Never call `domains(operation="update")` or `delete` until the user confirmed the exact domain_id and fields here. Site redirect: `changes={"redirect_url_404": "https://..."}`; leave MX/SPF/DKIM/DMARC alone. Turning on `click_rate_tracking_enabled` does not publish the click host.

Every sending domain gets its own click-tracking host, `link.<sending domain>` (deliverability rule 2): on Kenso's nameservers it is set up on its own, and for any other domain the Kenso team sets it up. A plain text email carries no click-tracking link (amendment A1, in the same `rules.md`).

## 9. Refusal handling

Surface the envelope `message` plus `refusal.code`, metrics, and `remedy`.

| Code | What to tell the user |
|------|------------------------|
| `PLAN_FEATURE_NOT_AVAILABLE` | Free cannot buy Kenso infrastructure. Connect your own inboxes in the app, or pick Basic, Growth or Pro at https://app.ken.so/<workspace id>/settings/billing. Show `error.recovery.summary` when present. |
| `INSUFFICIENT_CREDITS` | Not enough credits for the part of the order that credits pay. Show the message (it carries the credits needed and available). Shrink the cart, or buy credits at https://app.ken.so/<workspace id>/settings/billing and retry. Dfy: the Kenso team adds credits. White-label child: ask the parent workspace. |
| `FREE_CREDITS_NOT_ELIGIBLE` | Free and bonus credits can't pay for domains or inboxes, and the bought credits fall short. Show the message (it carries the credits needed, the credits that can pay, and the free part). Buy credits at https://app.ken.so/<workspace id>/settings/billing and retry. Dfy: the Kenso team adds credits. White-label child: ask the parent workspace. |
| `CARD_REQUIRED` | This needs a card, and credits don't replace it. With a `checkoutUrl`, give the person that link; without one, follow the message. White-label child: ask the parent workspace. |
| `INBOX_LIMIT_REACHED` | Show `used` / `limit` / `remaining`. Rebalance existing mailboxes, or upgrade. |
| "exceeds your daily send capacity" | The cart exceeds remaining daily send on a plan with a hard cap. It is not a mailbox-slot limit. Shrink the cart. |
| "workspace mailbox cap" / "workspace domain cap" | White-label child at its parent's cap. Shrink the cart or ask the parent workspace to raise it. |

On "exceeds your daily send capacity", show `remaining` from `triggers(operation="sending-capacity-get", client_id=...)`, plan again with `emails_per_day` at `emailsPerDay.existing` plus `remaining`, and order from the new `cart`.

## Boundaries

Inbox tuning belongs in `inbox-configuration`, sizing in `infra-planning`, importing owned domains in `connect-domains`.

## No Kenso account yet

These steps run on the Kenso MCP server, which signs in with a Kenso account. If the user has none, send them to https://app.ken.so/get-started to create one, then sign in when the agent asks.
