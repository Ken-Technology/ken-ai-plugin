---
name: delivery-setup
description: Set up a workspace's sending - read its inboxes, domains and capacity, size it with the sending plan, then pick a path (buy from Kenso, connect a domain you own by nameservers, or connect mailboxes you already have), set the link host and connect LinkedIn accounts, routing each step to the infra skills.
---

# Delivery setup

This is the front door for sending setup: "set up my sending", "I need inboxes", "connect my Google mailboxes", "add my LinkedIn". Run each step here, or load the skill it names:

| Step | Skill |
|---|---|
| How many domains and inboxes for a daily volume (the sending plan) | `infra-planning` |
| Build and place the order from the plan's cart | `domain-selection` |
| Connect domains the user already owns, by nameservers | `connect-domains` |
| Daily limits, display names, signatures, forwarding, warmup on existing inboxes | `inbox-configuration` |

Every call takes `client_id`, the workspace id. Send it when the user can see more than one workspace.

If an operation this skill names is not listed for you, or answers 404, that part is not on for this workspace or this caller. Say which part in one sentence, point to https://app.ken.so/<workspace id>/delivery?tab=inboxes, and carry on with the rest. Do not retry it.

## The rules

- **Paid steps need a yes with the price the tool gives.** New domains, warmed inboxes and Kenso mailboxes cost dollars on a card or credits, by workspace; `infra-planning` says how to read which. Quote the price from the tool, in that unit: the plan, the domain search result, the credit estimate or the claim's quote. Never quote a price from memory, and never call a paid step free.
- **A connect link is for the owner to open.** A mailbox or LinkedIn connect link goes to the person who owns that mailbox or account, and the connect finishes in Kenso under the member who started it. Never open it for them or pass it to someone else.
- **Secrets pass through once.** Take a mailbox password or a provider key only to make the call that needs it. Never repeat it, store it in a note or put it in a summary.
- **Setup is not sending.** Nothing here launches a campaign. Launches, and limit or pause changes on a client's campaign or inboxes, need a person's yes, and on a client's workspace that yes names the client.

## Step 0 - Read what the workspace has

1. `inboxes(operation="list")` - each inbox's email, status, daily limit and warmup state.
2. `domains(operation="list")` - the sending domains and their status.
3. `linkedin(operation="list")` - the LinkedIn accounts.
4. `billing(operation="credits-get")` - credits, for what the workspace pays in credits.
5. `inboxes(operation="delivery-defaults-get")` - the saved setup choices: `redirectUrl`, `websiteMode`, `senders`, `profilePhotoUrl`, `replyForwardingEmail` and `signatureHtml`, each `{value, source}` with `source` `stored`, `derived` or `none`. Use these values for every order, import and mailbox below, and never ask again for a field that has one. Say where a value came from: "your saved choice" for `stored`, "from your workspace" for `derived`.

New domains and warmed inboxes need a paid plan. On a Free workspace, say so and point to https://app.ken.so/<workspace id>/settings/billing.

Tell the user what they have in one short block: active inboxes and domains, inboxes with warmup on, the daily capacity (the daily limits of active inboxes added up), LinkedIn accounts, and credits.

## Step 1 - Size it, then pick the path

Ask what the user wants in one of two terms: people to reach a month (and emails per person, default 3), or emails a day. When they name a daily volume ("2,000 a day"), size it before anything else.

Call `domain_orders(operation="sending-plans-create", people_per_month=1500, emails_per_person=3, mix={"google": 0.67, "microsoft": 0.33})` (or `emails_per_day=500`). It buys nothing; `infra-planning` says how to read it. Never size in prose. Pass `senders` from Step 0 (convert each `{firstName, lastName, nickname}` to `first_name`, `last_name`, `nickname`). A plan with the warning `senders_required` returns no `cart` or `importCart`: ask for sender names, save them with `inboxes(operation="delivery-defaults-update", senders=[...])`, then plan again.

A saved value changes with `delivery-defaults-update`, after the user says so. It changes only the fields you pass; `clear=["senders"]` (a list of field names) empties one, and a blank value is refused.

Quote the plan, then offer the three paths:

| Path | When | What runs |
|---|---|---|
| 1. Buy from Kenso (recommended) | The user wants it done for them, on new domains | The plan's `cart` goes to `domain-selection`, which orders it. Pass the plan `domains` and `senders` so `cart` is the exact order body |
| 2. Connect a domain you own | The user owns domains and can change their nameservers | The plan's `importCart` goes to `connect-domains`. No transfer: the domain stays at its registrar and only its nameservers change |
| 3. Connect mailboxes you already have | Google Workspace or Microsoft 365 mailboxes (Step 3), or SMTP and IMAP mailboxes at any host (Step 4) | Steps 3 and 4 below. The mailboxes stay where they are |

Two more cases: a user with nothing yet who wants inboxes that are ready soon claims warmed inboxes (Step 2) when that is on, else path 1; an account with a sending provider is Step 5.

Kenso sells the mailbox types of deliverability rule 6, in the `deliverability-guard` skill's `rules.md` reference: Google, Outlook and SMTP. Path 1 buys Google and Outlook inboxes. SMTP sending is bought as Sending volume, one number of emails a month, where the workspace has it: Kenso buys or connects the domains and creates the mailboxes for that number (rule 5).
For SMTP sending, load the `sending-volume` skill when the `sending_volume` tool is listed for you. When it is not, the workspace does not have Sending volume: offer Google and Outlook.

## Step 2 - Claim warmed inboxes

Kenso keeps pre-warmed domains ready to claim. These operations are for workspace members.

1. `inboxes(operation="inbox-stock-get", quote_mailboxes=3)` returns `claimableDomains`, a count per mailbox type (`gmail`, `outlook`), and `claimCharge` when a claim of that many mailboxes charges the workspace's card right away.
2. Propose one claim per domain: the mailbox type and 1 to 5 mailboxes, each with a username, first name and last name. Give the total for all the mailboxes and wait for the yes. With `claimCharge`, the total is `chargedNow` now and `monthly` a month (amounts are in cents); with a `refusal` in it, show the message and do not offer the claim. Without it, work the total out from the price per inbox in the claim operation's own description (its full docs in `describe_tools`): credits, or dollars a month when a card pays for the workspace's inboxes. With `paidByManagingWorkspace` there are no amounts: say the inboxes bill to the parent workspace's plan. When the quote call itself fails (503, or 403 without the billing permission), do not offer the claim: the price is not known.
3. `inboxes(operation="inbox-stock-create-claim", mailbox_type="gmail", mailboxes=[{"username": "maya", "first_name": "Maya", "last_name": "Chen"}], idempotency_key="acme-claim-2026-10-27-1")`. Reuse the same `idempotency_key` to retry the same claim; a new key is a new claim. A claim takes up to a few minutes, and its mailboxes read `warmup` until Kenso activates them.
4. Refusals: 402 with `UPGRADE_REQUIRED` (Free plan), 402 with `INSUFFICIENT_CREDITS` (add credits at https://app.ken.so/<workspace id>/settings/billing, then claim again), 402 `card_required` with `checkoutUrl` (a card pays for this workspace's inboxes and that monthly billing does not run yet). For the last one nothing was claimed: give the user `checkoutUrl` to pay the inboxes' first month, and once they say it is paid send the same claim with the same `idempotency_key`. Do not retry on 403 `billing_managed_by_parent`, and never offer a payment there: the workspace that manages the billing has to start or fix it. Do not retry at the new-payer limit (402), for daily capacity (400) or a declined card (403): tell the user what the message says. On 500 `claim_incomplete` do not retry under any key, since a retry can buy a second domain: list the workspace's domains and contact support.

## Step 3 - Connect Google or Microsoft mailboxes

On a Lifetime (AppSumo) plan with unlimited inboxes, each member connects one Google or Microsoft mailbox with sign-in; reconnecting it is always allowed. More Google Workspace mailboxes connect with an app password on the Email Delivery page (https://app.ken.so/<workspace id>/delivery?tab=inboxes), and other providers' mailboxes over SMTP (Step 4). A member cannot add a second Microsoft mailbox. To sign in with a different mailbox, the member first removes the one they connected.

`inboxes(operation="inboxes-create-connect-session", provider="google", purpose="campaign")` (or `provider="microsoft"`) returns `authorizationUrl` and `expiresAt`.

- The mailbox owner opens `authorizationUrl` before `expiresAt` and signs in. The connect finishes in Kenso, where the member who started the session must be signed in, in this workspace.
- When the company blocks new apps, a Google Workspace or Entra admin trusts the app first through `adminUrl` (or `adminConsentUrl` on Microsoft).
- `purpose="primary"` connects a member's own work mailbox for 1:1 outreach. It is never used by campaigns or warmup.
- Repeat per mailbox, then check `inboxes(operation="list")`.

## Step 4 - Import SMTP and IMAP mailboxes

`inboxes(operation="inbox-imports-create", rows=[{"email": "maya@acme-mail.com", "password": "<password>", "smtp_host": "smtp.example.com", "smtp_port": 587, "imap_host": "imap.example.com", "imap_port": 993}])`

- Up to 500 rows. A row can carry `first_name`, `last_name` and `daily_send_limit` (a limit above the provider ceiling is stored at the ceiling, with the warning `daily_limit_clamped`); new mailboxes get the workspace signature default.
- It returns a job: follow it with `jobs(operation="get", job_id="<the job's ref>")`. `rowErrors` names the field of each row that was not sent. On the warning `settings_not_applied`, set the mailbox's names and limit with `inbox-configuration`.

## Step 5 - Connect a sending provider

`sending_providers(operation="providers-list")` lists the providers that can be connected. A workspace member gets an empty list, because Kenso sets those up itself: stop here and use the SMTP path in Step 4, or ask Kenso support for a Kenso-managed sending connection. When the list has rows:

1. When `termsForbidOutreach` is true, tell the user that provider's terms forbid cold outreach on their own account, and suggest another path.
2. `sending_providers(operation="create", provider="<slug>")` with the provider key the user pastes (the tool's key field), then `sending_providers(operation="verify", connection_id=12)`.
3. `sending_providers(operation="create-identity", connection_id=12, email="maya@acme.com", display_name="Maya Chen")` per sending address. When `sendsFromProviderInboxes` is true, the address must already exist in the provider account. `sending_providers(operation="list")` shows the connections and their state.

## Step 6 - Domain orders already open

These operations are for workspace members. See where the orders are: `domain_orders(operation="domain-orders-list", active_only=True)` and `domain_orders(operation="get", order_id=301)`. An order waiting on payment continues with `domain_orders(operation="resume-checkout", order_id=301)`; send the user the checkout link it returns. The answer can be another order: when the order of an onboarding inbox choice expired or was replaced, a payable one takes its place. Read `id` in the answer, use it from then on, and tell the user its amount. In the in-app support chat `resume-checkout` is not available: send the user to https://app.ken.so/<workspace id>/delivery, where View order on the Inboxes tab shows the order. To pay it they place the same order again there, or contact support. Cancel an order only when the user asks. New searches and orders go through `domain-selection`.

An order item with `actionNeeded.kind` `verify_forwarding_ownership` waits on the user: its inboxes are created, and the domain finishes setup only after the user shows they own the website it forwards to (`actionNeeded.host`). Nothing fails while it waits.

1. Read the record: `domain_ownership(operation="list", order_id=301)`. Each check has `host` and `record` (`type`, `name`, `value`).
2. Have the user add that TXT record, exactly as returned, where the DNS of `host` is managed (the website's own DNS, not the new sending domains'). Where the DNS provider adds the domain itself, they enter only the part of the name before `.<host>`.
3. After a few minutes to an hour, `domain_ownership(operation="verify", order_id=301)` looks the record up now (without it, the user presses Check now in the order's progress on the Inboxes tab at https://app.ken.so/<workspace id>/delivery). Kenso also looks on its own, every 15 minutes on the first day and less often after.
4. `verified`: the waiting domains finish within a few minutes. `not_found`: not visible yet, so check the name and value with the user and try again later.

**Website question (workspaces with domain pages).** Ordering and importing domains asks the person: "What should people see when they open these domains? A rebuild of your website (recommended) or a redirect to your website?" A rebuild shows a copy of their home page on every one of these domains; a redirect sends visitors to their website. The answer is the person's, never yours.
Ask before you order or import, and pass the answer as `website_mode`: `page` for the rebuild, `redirect` for the redirect. Where domain pages are on, an order or import is refused without it; in any other workspace, do not ask and leave `website_mode` out. When `delivery-defaults-get` returns a `websiteMode` with `source` `stored`, do not ask again: state it ("your saved choice is a rebuild of your website") and use it unless the person changes it. Without a stored answer you ask. For domains that already exist, `website(operation="outbound-site-domain-get", domain_id=...)` shows a domain's mode; an `unset` domain gets the same question, and the answer goes through `domains(operation="update", domain_id=..., changes={"website_mode": ...})`.

## Step 7 - The link host

The link host (for example `go.acme.com`) serves Studio pages from the workspace's own domain. It exists only when the workspace has Studio or account sending on (404 otherwise: skip this step).

1. `domains(operation="hosting-hostname-get")` returns the hostname, its status and the DNS record to add.
2. To set one: `domains(operation="hosting-hostname-set", subdomain="go")`. Needs Delivery edit.
3. The user adds the DNS record it returns at their DNS host. Then `domains(operation="hosting-hostname-verify")` until the status is ready.

Click tracking is separate: every sending domain has its own click-tracking host, `link.<sending domain>` (deliverability rule 2), and `domain-selection` says how it is set up. A plain text email carries no click-tracking link (amendment A1).

## Step 8 - LinkedIn accounts

1. A new account costs a monthly price, charged when it connects (credits, or an add-on on the plan): tell the user and get a yes before you create the link. A reconnect keeps the account it has. `linkedin(operation="create-connect-session")` returns a link for the account owner to open and sign in. To reconnect an account that dropped, pass its `linkedin_account_id`.
2. `linkedin(operation="list")` shows the accounts and their state afterwards. In the app: https://app.ken.so/<workspace id>/delivery?tab=linkedin.
3. To put accounts on a campaign: read `campaign_senders(operation="list-linkedin-accounts", campaign_id=42)`, show the change, and after a yes `campaign_senders(operation="replace-linkedin-accounts", campaign_id=42, linkedin_account_ids=[5, 6])`. It replaces the whole list, so send every account the campaign keeps.

## Step 9 - Check and hand over

- Each new inbox sends on the send ramp, not after warmup: read `timeline` from the sending plan and quote both dates, when sending starts (`startsSendingAt`) and when full volume arrives (`fullVolumeAt`), never a fixed number of weeks. Google and Outlook mailboxes start at 5 a day and add 2 per sending day, up to 30: about 13 sending days after sending starts. An SMTP inbox sends at the daily limit the product sets for it (rule 5 holds the numbers): never raise it.
- Warmup is optional, off by default for new inboxes, and Kenso does not recommend it: never suggest it. If the user asks for it, `inbox-configuration` holds the warning to give before it goes on.
- Each new domain, once its DNS is in: `domains(operation="verify-dns", domain_id=12)`, then `domains(operation="get-health", domain_id=12)`. Its `spfStatus`, `dkimStatus`, `dmarcStatus` and `mxStatus` (`pass`, `fail` or `unknown`) come from the last check, dated by `checkedAt`: run `domains(operation="domain-health-checks-create", domain_ids=[12])` after the records change, then read it again.
- Placement auto-pause, a workspace setting, on by default: a Kenso placement test that finds a sending host's mail in spam (the part of the address after `@`) pauses sending from that host and every subdomain below it, so a failing subdomain never stops the root or another subdomain. `inboxes(operation="delivery-settings-update", placement_auto_pause=False)` turns it off and `True` back on (Delivery edit, after a yes; 404 where the workspace's tests do not run on Kenso's seed network). For one paused domain, a workspace owner or admin can send anyway with a reason: `domains(operation="set-placement-override", domain_id=..., reason=...)`, only on their own yes. Only a newer failed test pauses it again.
- Report: what is connected, where each new inbox is on the send ramp, what the user still has to do (DNS records, sign-ins, admin consent, payments), and the daily capacity now and at full volume.
- Next: `inbox-configuration` for names, signatures, forwarding and limits; `deliverability-guard` once mail is flowing.

## No Kenso account yet

These steps run on the Kenso MCP server, which signs in with a Kenso account. If the user has none, send them to https://app.ken.so/get-started to create one, then sign in when the agent asks.
