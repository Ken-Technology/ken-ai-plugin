---
name: infra-planning
description: Use when sizing and pricing sending domains and inboxes on a paid plan, in dollars or credits, or when the user asks how much infrastructure they need.
---

# Infra planning

Size sending infrastructure with the sending plan, the same calculation the Kenso app shows. Never invent domains or inboxes that are not already in Kenso. New domains and Kenso inboxes are paid, by card in dollars or in credits (section 1): never say either is free. To connect domains the user already owns, load `connect-domains`: by nameservers only, with no transfer.

Offer the mailbox types of deliverability rule 6, in the `deliverability-guard` skill's `rules.md` reference: Google, Outlook and SMTP. Plan and order Google and Outlook here. SMTP sending is bought as Sending volume, one number of emails a month, where the workspace has it: Kenso sets up the sending domains and mailboxes for that number (rule 5), so never size SMTP domains or inboxes by hand. Never propose new Azure domains; plan around the Azure inboxes a workspace already has.
For SMTP sending, load the `sending-volume` skill when the `sending_volume` tool is listed for you. When it is not, the workspace does not have Sending volume: plan Google and Outlook only.

## 1. Preflight

`billing(operation="billing-subscription", client_id=...)` for `planType`. If `managedByWorkspace` is set, this is a white-label child: record `caps.mailboxes` and `caps.domains`. Its plan and billing are run by the parent workspace, so send purchase and billing questions there.

Every plan but Free buys Kenso infrastructure, with billing Active or Trialing.

Who pays is not in the plan's name. Read it:

- **Domains:** `infraPaidBy` on `billing(operation="billing-entitlements-get", client_id=...)`. `card` (a card payer): in dollars on a Stripe page, never with credits. `credits` (a credit payer): in credits. `kenso`: Kenso pays, so quote no price.
- **New inboxes and Azure domains:** `addOns` on `billing(operation="billing-plans-list", client_id=...)`. When it lists `inbox`, a card pays them every month, whoever pays the domains. Without it, a credit payer's cost credits every month and a card payer's are on its plan. A white-label child never has it: its parent workspace pays.
- What a workspace already pays in credits every month stays on credits.

Free (or `PLAN_FEATURE_NOT_AVAILABLE`): **STOP** any request to add Kenso capacity. Free cannot buy Kenso domains or inboxes. It connects its own inboxes in the app, or picks a paid plan (Basic, Growth or Pro) at https://app.ken.so/<workspace id>/settings/billing (surface `error.recovery.summary` when present). You may still list what they have.

## 2. Read current state

`domains(operation="list", client_id=...)` and `inboxes(operation="list", client_id=...)`. Both page: follow `cursor` while `pagination.hasMore` is true. Summarize domain count and names, inbox count and limits. The plan already counts what the workspace has (`emailsPerDay.existing`), so this read is for the summary and for a white-label child's caps. Domains and inboxes page: https://app.ken.so/<workspace id>/delivery?tab=inboxes.

## 3. Size it with the plan

Ask for the goal in one of two terms: people to reach a month (and emails per person, default 3), or emails a day. Give people or emails a day, not both.

- `domain_orders(operation="sending-plans-create", people_per_month=1500, emails_per_person=3, mix={"google": 0.67, "microsoft": 0.33})`
- `domain_orders(operation="sending-plans-create", emails_per_day=500, mix={"google": 0.67, "microsoft": 0.33})`

Always pass that `mix` (Google and Outlook 2:1, as in rule 6) unless the user asks for other shares, which add up to 1. Without it the plan can add Azure lines, or SMTP lines where the workspace does not have Sending volume.

The plan adds only what the workspace's current inboxes do not cover (`emailsPerDay.toAdd`), and buys nothing. To change it, call it again with another goal or mix: never adjust its numbers by hand, and never size in prose. Optional: `inboxes_per_domain` (only when the user asks), `domains` (names already picked, with `provider`, `kind` `register` or `import`, and `quote_usd_cents` from the domain search) and `senders`.

White-label child only (`managedByWorkspace` set): the parent's caps count every inbox and domain in the workspace, connected ones included. Require `currentInboxes + cart inboxes <= caps.mailboxes` and `currentDomains + cart domains <= caps.domains`, with counts from step 2. When a plan goes over, call it again with a `mix` and `inboxes_per_domain` that fit.

Which rate is which:

- **Planning rate, for sizing:** 25 emails a day per Google or Outlook inbox and 5 a day per Azure inbox.
- **Sending ceiling, for caps:** the most one inbox may send in a day is 50 for Google and Outlook and 30 for Azure and SMTP. An SMTP inbox a client buys follows rule 5 instead (at most 50 a day). Never set a daily limit above the ceiling, and never size from it. Kenso sets the limit of every SMTP inbox, Azure included: never raise it.

Google and Outlook domains take 3 inboxes by default (Google 1-5 allowed, Outlook 3-5: Microsoft 365 needs at least 3 on a domain). An Azure domain is filled to 50 (1-50 allowed, priced per domain).

Daily send, in emails a day, is the only plan limit on Kenso mailboxes. Never clamp to `kenMailboxSlots`, a display figure, and do not compute `emailLimit / 30`.

- `limits.planDailyEnforced` true, or missing: daily send is a hard cap, which the plan does not check. Read `remaining`, the daily send left, from `triggers(operation="sending-capacity-get", client_id=...)`. With `remaining` 0 add nothing, say so, and offer to work with the existing infrastructure. When `emailsPerDay.toAdd` is above `remaining`, plan again with `emails_per_day` at `emailsPerDay.existing` plus `remaining`: checkout refuses a cart over it.
- False: daily send is a planning figure, not a cap.

## 4. Quote the plan

Read these fields from the response. `cost` is in credits: quote from it only what credits pay, and the rest from the rows a card pays.

| Say | Field |
|---|---|
| Emails a day, now and after | `emailsPerDay` (`target`, `existing`, `toAdd`) |
| The lines | `lines`: domains, inboxes and emails a day per provider |
| Cost a month, by card | each `addOns` price (`usdCents` / 100 in dollars) times its number of inboxes or Azure domains, before any the plan includes |
| Cost a month, in credits | `cost.monthly` |
| Due today, by card | `checkoutTotal`, when the plan has it: all that the order's Stripe page charges (`amount` / 100 in dollars). Quote it as the total instead of `cost.dueToday` |
| Due today, in credits | `cost.dueToday`: the Kenso domains' first year (`cost.registration`) and their inboxes' first month (`cost.registration` alone when `addOns` prices the inboxes). When `dueTodayIsEstimate` is true the registrar quotes are estimated: say so, and give exact figures after the domain search |
| Due on connect, in credits | `cost.dueOnConnect`: the first month of the inboxes on domains the user owns. Nothing is charged at import, but the import is refused unless the balance covers it, and it is charged when each domain is set up |
| Credits short, only when `limits.refusal` is `INSUFFICIENT_CREDITS` or `FREE_CREDITS_NOT_ELIGIBLE` | `balance.shortfallCredits` (due today plus due on connect, less the paid credits); `balance.packsToBuy` packs at `balance.packsUsd` dollars |
| When | `timeline.startsSendingAt` and `timeline.fullVolumeAt`, never a fixed number of weeks |
| Cut by the limits | `capped`: when true the new-payer limits trimmed the plan; show `warnings` |
| Would checkout refuse it now | `limits.refusal` (`code`, `message`), and `limits.canBuy` |

Show a credit amount's `credits` and dollars (`usd`, `"44.00"` is $44) together. `usdCents` and `packsUsdCents` are US cents (`4400` is $44): never quote them as dollars.

Once domains are chosen, quote the order at `cartCost`, not `cost`: the same fields, but only for the domains in `cart` and `importCart`, where `cost` prices every domain the plan needs. With `unfilled_slots` in `warnings`, say the order covers fewer domains than the goal needs (`unfilledSlots` of `totals.domains`) and so sends less, and offer more names (plan again with them) before the order.

`canBuy` does not check the caller's seat, the member monthly credit limit, the hard daily cap or a white-label child's caps, so checkout can still refuse. A Viewer seat can read the plan but not buy. A Client seat never gets the plan: tell it a workspace admin sizes and buys the setup. `canBuy` true with refusal `INSUFFICIENT_CREDITS` or `FREE_CREDITS_NOT_ELIGIBLE`: a credit pack clears both.

Full volume is mailboxes ramping at 5 a day, plus 2 per sending day, up to 30: about 13 sending days after sending starts.

What each item is charged, in words (quote the plan, never a number from memory):

| Item | Price |
|------|-------|
| Google / Outlook inbox | monthly, per inbox |
| Azure domain already in the workspace (up to 50 inboxes) | monthly, per domain |
| Domain registration | each name's first-year price, as the domain search shows it, upfront. By card, the order starts after the payment |
| Credit pack, only for what credits pay | the pack the app's Billing page sells; at most 10 packs per checkout (fewer while the new-payer checkout cap applies, see section 5) |

`balance.creditsExempt` true and `limits.buysFor.mode` not `parent`: the inboxes are on the plan, and `cost` carries no monthly or first-month figure: name none. Quote only what the order charges today: `checkoutTotal`, or without it the registrations (`cost.registration`, or `cartCost.registration` once domains are chosen).

## 5. Limits for new payers

State these when the plan is `capped`, when `limits.refusal` is a new-payer code, or when the user asks how much they can order:

- Until a workspace has 14 days of paid history, it can have at most **3 domains and 10 inboxes**, and Azure inboxes count toward the 10.
- Until it has 30 days of paid history, it can order at most **$2,400 a week**, and a checkout is capped (quote `limits.maxCreditsPerCheckout` and the refusal message from the plan).
- The rest is never ordered automatically. The plan shows what fits today; the user orders the next part once the limit lifts, or asks the Kenso team.

Do not move, waive or work around these limits.

## 6. Hand off

- Build the order from the plan's `cart`, or inspect names and search: `domain-selection`.
- Connect domains the user already owns, with the plan's `importCart`: `connect-domains`.
- Connect mailboxes the user already has: `delivery-setup`.
- Limits, display names, signatures on existing inboxes: `inbox-configuration`.
- In a workspace with domain pages, `domain-selection` and `connect-domains` ask the person first what people should see when they open the domains. The answer is the person's, never yours.

Changing or removing a domain needs explicit user approval and Delivery edit access.

## Refusal handling

Show the refusal's message and the figures it carries.

| Code | What to tell the user |
|------|------------------------|
| `PLAN_FEATURE_NOT_AVAILABLE` / `UPGRADE_REQUIRED` / `PAID_PLAN_REQUIRED` | Free cannot buy Kenso infrastructure. Connect your own inboxes in the app, or pick Basic, Growth or Pro at https://app.ken.so/<workspace id>/settings/billing. Show `error.recovery.summary` when present. |
| `INSUFFICIENT_CREDITS` | Not enough credits for the part of the order that credits pay. Show the message (it carries the credits needed and available). Shrink the cart, or buy credits at https://app.ken.so/<workspace id>/settings/billing and retry. Dfy: the Kenso team adds credits. White-label child: ask the parent workspace. |
| `FREE_CREDITS_NOT_ELIGIBLE` | Free and bonus credits can't pay for domains or inboxes, and the bought credits fall short. Show the message (it carries the credits needed, the credits that can pay, and the free part). Buy credits at https://app.ken.so/<workspace id>/settings/billing and retry. Dfy: the Kenso team adds credits. White-label child: ask the parent workspace. |
| `CARD_REQUIRED` | This needs a card, and credits don't replace it. With a `checkoutUrl`, give the person that link; without one, follow the message. White-label child: ask the parent workspace. |
| `NEW_PAYER_DOMAIN_LIMIT` / `NEW_PAYER_MAILBOX_LIMIT` | The new-payer limit (3 domains and 10 inboxes until 14 days of paid history). Show the message, order what fits and leave the rest for later. |
| `DISPUTE_HOLD` | The workspace has a payment dispute on hold. Do not order: the Kenso team resolves it. |
| `FIRST_PAYMENT_PENDING` | The first payment has not cleared yet. Wait for it to clear, then plan again. |
| `INBOX_LIMIT_REACHED` | Offer an upgrade, or rebalance limits on existing inboxes. |
| "exceeds your daily send capacity" | The cart exceeds remaining daily send on a plan with a hard cap. Shrink it. It is not a mailbox-slot limit. |
| "workspace mailbox cap" / "workspace domain cap" | White-label child at its parent's cap. Shrink the cart or ask the parent workspace to raise it. |

## No Kenso account yet

These steps run on the Kenso MCP server, which signs in with a Kenso account. If the user has none, send them to https://app.ken.so/get-started to create one, then sign in when the agent asks.
