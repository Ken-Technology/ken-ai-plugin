---
name: sending-volume
description: Use when a workspace wants to send more cold email over SMTP, buy, raise, lower or cancel Sending volume (emails a month), follow its setup, or asks why a sending domain is capped, ramping or slowed. Spending needs a person's yes.
---

# Sending volume

Sending volume is how a workspace buys SMTP sending from Kenso: one number, emails a month, billed monthly. The daily limit is that number divided by 30. Kenso buys or connects the domains, adds the sending subdomains and their mailboxes, tests and ramps them, and keeps each inside its limits.

If the `sending_volume` tool is not among your tools, or `sending_volume(operation="get")` answers `not_found`, this workspace does not have Sending volume: say so and stop. Do not plan SMTP mailboxes another way.

## Rules

1. To send more, raise the number with `sending_volume set`. Never raise a mailbox or domain limit to get volume, and never add mailboxes or subdomains yourself.
2. The shape is the product. Mail goes out from sending subdomains (`go.example.com`), about 100 emails a day each, from mailboxes Kenso creates, at most 5 on one registered domain. Each has a ceiling, `dailyLimitMax` (100 for most, 200 for some), and Kenso refuses more.
3. This is 1:1 cold email, not a broadcast tool. One recipient per email, a real sender's name, written like a person wrote it. A newsletter or an announcement to subscribers belongs on a marketing sender: say so and stop.
4. Spending needs a person's yes, and raising the number is spending too. Call `quote`, show the emails a month, the daily limit, the monthly price, what is due today and the domain names, wait for the yes, then `set` with `confirm_charge: true`.
5. Plan from what is ready. New volume starts at half and is full on its sixth sending day. Size a campaign's daily limit from `readyEmailsPerDay`, not `emailsPerDay`.
6. A slowed domain is working as intended. Do not move its volume elsewhere by hand. Fix the list, then wait.
7. Never name what runs a mailbox. The customer bought Kenso sending.

## Buy or change the number

1. Ask for the number as emails a month, in steps of 1,000. For a person who thinks in emails a day, pass `emails_per_day` instead: the quote says what it became.
2. Quote it. A quote changes nothing and charges nothing.

```python
sending_volume(operation="quote", emails_per_month=30000)
```

   Leave `domains` out and Kenso suggests names from the workspace's website. To pick the names it buys, pass `domains={"buy": ["getpathline.com"]}`. A domain the person already owns goes in `domains={"own": [{"name": "pathlinegroup.com", "dns": "nameservers"}]}`: see Own domains below.
3. Show the quote with the monthly number first: "30,000 emails a month · about 1,000 a day". Then the monthly price (`price.monthlyUsd`), what is due today (`price.dueTodayUsd`, with each line of `price.dueToday`), the domain names (`domains[].name`) and how much sends on the first sending day (`ready.firstDayEmails`). Use the quote's numbers as they are; never work out a price yourself. When the quote carries `ready.notice` (a big order), say its `tell` as written between the number and the price.
4. Wait for the person's yes to this quote. A yes to another number is not a yes to this one.
5. Set it, with the same number and domains you quoted, and a key of your own for this purchase:

```python
sending_volume(operation="set", emails_per_month=30000, confirm_charge=True, idempotency_key="volume-30000-2026-12-09")
```

   If the call times out or errors, retry it with the same key and the same numbers: within 24 hours the same key answers the first result again and is never charged twice. A new number needs a new key; the same key with other numbers is refused with `idempotency_key_reused`.

6. Follow setup with `sending_volume(operation="get")`. Setup takes from minutes to a day, mostly DNS. Promise no time beyond that.

**The same number.** Setting the number the workspace already has changes nothing, so a repeated `set` is safe. Two entries in `get`'s `waiting` are the exceptions:

- `domain_refused`: that `set`, with another domain the person owns or a name Kenso buys, sets up the sending domains the refused domain was to carry and charges only a bought domain.
- `payment_needed` (a volume that is free until `price.freeUntil`): that `set` starts its monthly charge, so quote it and get the yes first. A raise waits until it is paid.

**Lower.** `set` a smaller number. It takes effect on the next charge date: `get` shows it as `nextEmailsPerMonth` and `nextChangeOn`, and until then the volume and its daily limit stay. On a volume with no monthly charge it applies at once.

**Cancel.** Call `cancel`; `set` refuses 0. Without `confirm_charge` it changes nothing and answers `charge_confirmation_required`: tell the person it is a cancel with no refund, that the volume ends at its next charge, or at once when it has no monthly charge or was never paid, and wait for the yes. Name no date before the cancel: `endsOn` in its answer is the day.

```python
sending_volume(operation="cancel", confirm_charge=True)
```

The volume and its daily limit stay until that day, which `get` shows as `endsOn` too: read a waiting cancel from it. A volume that is free until `price.freeUntil` has no monthly charge yet, so it ends at once. On a purchase still waiting for payment the payment link stops working. To withdraw a waiting cancel, quote and `set` the number the workspace has, after a yes.

Each sending domain a lower or a cancel parks carries `stopsOn`, and a domain Kenso registered that is left with none reads `renews: false`: it ends at its `renewsOn` instead of renewing. The person can also change or cancel the volume on the Sending tab of the Email Delivery page.

**Replace a domain.** A volume's domains change only through a change of the volume. When a sending domain stays `delayed` after its placement test and the registered domain is the cause, quote and `set` with `domains={"drop": ["pathlinehq.com"]}` (at most 20 names), at the number the workspace has or a raise.

- It sets that domain's sending domains aside at once and plans replacements: free places on the domains it keeps first, then `domains.own`, then `domains.buy` or suggested names. The quote and `get` list them in `dropped`.
- The same number with a drop still needs the person's yes and charges only a bought domain. A dropped domain Kenso bought is not refunded: it stays the workspace's and stops renewing.
- A lower that waits for the next charge takes no drop (`lower_waits`): drop first, then lower. A domain whose sending domains still send is refused: lower the volume instead.
- Nothing is placed on a dropped domain again unless a later change names it in `domains.own`.

## Reading `get`

- `status`: `none` (nothing bought), `awaiting_payment` (a checkout link is open), `setting_up`, `needs_person` (the person has a step; see `waiting`), `ready`, `unpaid` (the monthly payment failed; campaigns on the volume hold until it is paid).
- `waiting[]`: one entry per thing the person must do. Say its `tell` sentence as written. A `nameservers` entry lists the nameservers to set; a `dns_records` entry lists each record to add and whether it is live yet; a `domain_refused` entry is a domain the person owns that could not be connected after payment: quote and `set` the same number with another own domain or a bought one (The same number).
- `readyEmailsPerDay` is what can go out today; `leftToday` is what is left of it. Plan campaigns from these (rule 5).
- `domains[].yearlyUsd` is what a domain Kenso registered costs a year; it is null for a domain the person owns.
- A sending domain's `state`: `setting_up`, `needs_person`, `delayed` (Kenso is still working on it), `ramping`, `sending`, `slowed` (Kenso lowered it to protect it, rule 6), `parked` (outside a lowered volume).
- `next` is the next thing to do, when there is one. It says so when a campaign with a saved inbox list will not pick up the new mailboxes by itself.

Only campaign steps and one-off follow-ups count toward the volume. Replies, thread messages and test sends never wait for it. A campaign step over the day's volume waits and goes out the next UTC day. Volume sends use no credits. For each UTC day's limit and emails sent, call `sending_volume(operation="usage")`.

## Own domains

A domain the person owns holds up to 5 sending domains like any other, and costs nothing. Offer nameservers first (`"dns": "nameservers"`): the person points the domain's nameservers at Kenso and Kenso writes every record. A domain that already receives mail or runs a live website is refused for nameservers with `domain_in_use`: connect it with `"dns": "records"`, and the person adds the records under its sending domains only. Before either, tell the person that blocklists go by the registered domain: a sending subdomain that gets listed lists the main domain too.

## Answers that stop a call

Each error carries an `error.hint`: say it, and do what it names. These need more:

| Code | What to do |
|---|---|
| `charge_confirmation_required` | Nothing changed. Show `error.quote` as in step 3, and after the person's yes call `set` again with `confirm_charge=True`. After a `cancel`, say what the cancel does instead (Cancel) and call `cancel` again. |
| `card_required` | Give the person `error.checkoutUrl` to add a card and pay. Setup starts when the payment goes through; check with `get`. If `get` still shows `awaiting_payment` because the person closed the page, call `set` again with the same number and domains, `confirm_charge=True` and a new `idempotency_key` for a fresh link. With no `checkoutUrl`, the person adds a card at https://app.ken.so/<workspace id>/settings/billing, then you call `set` again with the same arguments. |
| `payment_failed` | Nothing was set up: the card was declined, or the volume has an unpaid invoice. The person updates the card at https://app.ken.so/<workspace id>/settings/billing and pays any open invoice there: a new card does not pay it by itself (it is also retried on its next attempt). Once it shows paid, call `set` again with the same arguments. |
| `conflict` | Read `error.message`. "still being confirmed": nothing was charged; wait a minute and make the same call again with the same arguments, no new yes needed. "being set up": nothing was charged, and calling again does not help; the person contacts Kenso support to change the volume. "set nothing up": the card was charged while the volume changed and Kenso refunds it; quote again and get a new yes. |
| `plan_limit_reached` | A Free or trial workspace needs a paid plan first: the person picks one at https://app.ken.so/<workspace id>/settings/billing. |
| `volume_step`, `volume_below_minimum` | Say `error.hint` and offer the number it suggests, in steps of 1,000. |
| `volume_above_self_serve_max` | More than 1,000,000 emails a month is set up with the Kenso team. Offer `error.max`, the most this workspace can set itself. |
| `domain_unavailable` | The name in `error.details[].domainName` cannot be bought. Pick another, or leave `domains.buy` out and Kenso suggests names. |
| `domain_in_use` | Connect that domain with `"dns": "records"` (Own domains). |
| `service_unavailable` | The domain search did not answer. Try the quote again in a few minutes. |
| `sending_volume_not_available` | This workspace cannot buy Sending volume. Stop. |
| `managed_by_kenso` | The Kenso team set up this workspace's volume for free, so a first purchase or a raise is theirs to make. Stop; a lower number or a cancel works as usual. |
| `domain_limit_above_ceiling`, `domain_still_ramping`, `domain_slowed` | A sending domain's limit cannot go there. Rules 1 and 6: raise the volume instead, or wait. |
| `use_sending_volume` | SMTP is bought as Sending volume in this workspace, not as an SMTP line in a domain order. Quote the volume instead. |

A workspace's own API key cannot buy: a purchase needs a person's key or the app.

## No Kenso account yet

These steps run on the Kenso MCP server, which signs in with a Kenso account. If the user has none, send them to https://app.ken.so/get-started to create one, then sign in when the agent asks.
