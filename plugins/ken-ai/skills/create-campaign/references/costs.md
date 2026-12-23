# Costs: what will this cost, and where did the credits go

Answer every cost question from a tool. The platform computes one quote per piece of work from this workspace's own prices and history; you hold no prices and never add one up.

## What will this cost me

Ask the estimate that matches the work. Each call charges nothing.

| The user asks about | Call |
|---|---|
| A campaign that exists | `billing(operation="credit-estimates-create", client_id=..., kind="campaign", campaign_id=318)`; add `target_leads=500` to price another lead count |
| Leads with no campaign yet | `billing(operation="credit-estimates-create", client_id=..., kind="leads", lead_count=500)` |
| Adding target accounts | `billing(operation="credit-estimates-create", client_id=..., kind="accounts", account_count=50)` |
| Mapping the buying committee of accounts | `billing(operation="credit-estimates-create", client_id=..., kind="committee_mapping", account_count=50)` |
| Refreshing research on accounts | `billing(operation="credit-estimates-create", client_id=..., kind="account_research", account_count=50)` |
| What the plan covers in a month | `billing(operation="credit-estimates-create", client_id=..., kind="capacity", leads_per_month=3000)`; leave out `leads_per_month` to ask how many leads a month the plan covers |
| Other work the estimate prices | `describe_tools(["billing.credit-estimates-create"])` lists every `kind` and what each takes; call the estimate with the one that matches |
| A workflow, for a number of records | `workflows(operation="estimate-create", client_id=..., workflow_id=12, records=500)` |
| A run on records the user picked | `workflow_runs(operation="run-on-records", client_id=..., workflow_id=12, records=[{"type": "account", "id": 812}], estimate_only=True)` |

Read `quote` in the answer and say it as one line, credits first, with each part filled from the quote:

`About <credits> credits · $<dollars> · usually <low> to <high> · <percent>% of your AI limit`

- `<credits>`: `quote.credits.expectedMillicredits` divided by 1,000. `<dollars>`: `expectedUsdCents` divided by 100. `<low>` to `<high>`: `lowMillicredits` to `highMillicredits`, in credits.
- `<percent>`: `quote.aiLimit.expectedPercent`. Work the AI limit pays in full reads `About <percent>% of your AI limit · no credits`. Work that is not charged and uses none of the AI limit reads `Included`. Leave the percent out when `quote.aiLimit.applies` is not true (or `aiLimit` is null): that workspace pays AI work in credits, already in the credits figure.
- Round as the app does, so your line matches the screen: whole credits, whole dollars from one dollar up and cents under that, whole percents. Under half a credit say less than one credit, written with the digit 1 as the app writes it, and under one percent say "less than 1% of your AI limit".
- AI work is a percent of the AI limit, never a dollar amount. Never name a provider or a model.
- Say what the number is for from `quote.per` ("for 500 leads", "per 1,000 records"). On a campaign, say `quote.per.count` as "for about 500 leads ready to send" at a calibrated basis (the leads expected to finish with a valid email), and as "for 500 leads" at a `preset` basis (the campaign's target, or the list's lead count when it has no limit).
- `quote.stages` shows where the cost goes. Stage percents are rounded one by one and need not add up to `quote.aiLimit.expectedPercent`: say the AI limit share from `aiLimit`, never from a sum of the stages.
- Say what is left after only when asked, or when `quote.balance.sufficient` is false: then say how many credits are short (`shortMillicredits`) before anything else. When `quote.aiLimit.fits` is false, say the work does not fit the AI limit.
- `quote.basis.source` says what it rests on: `workspace` this workspace's own history, `kenso` typical usage on the platform, `pilot` this campaign's or workflow's own first runs, `preset` a typical figure, not yet measured on enough runs.
- `run` on a campaign estimate: `rewrite` quotes writing copy again for every lead that reaches writing, replacing the copy it has; `write_new` quotes copy only for the leads without it. Say which you quoted, from `display.summary`.
- `quote.savings` are ways to spend less: name at most three, largest first, each in one line with its `title` and what it saves, rounded as above, in credits ("about <n> credits"), a percent of the AI limit ("about 2% of your AI limit"), or both joined with "and". On an empty list, suggest no saving of your own with an amount.

**Capacity** answers are about the plan, not the balance: say `display.summary`. When `capacity.exempt` is true the workspace is not limited by credits: never say its plan covers 0 leads. Without `leads_per_month`, say only `coveredLeadsPerMonth` and `limitedBy`: its `quote` and `capacity.aiLimitPercent` are for a reference of 1,000 leads, not for the leads the plan covers. With no `capacity` in the answer, say the plan check is not available right now.

**Notes on a stage:**

| `note` | Say |
|---|---|
| `price_unknown` | Its price is not known yet. Never that it is free or included. |
| `already_done_free` | It is done, and is not done or charged again. Never as part of the cost. |
| `only_when_found` | "only when found": it is charged only for what it finds. |
| `list_below_limit` | The list yields about `quote.per.count` of the `targetLeads` asked for, and adding leads to the list raises the cost. |

When `quote` is null or missing, this work is not quoted yet, or the AI limit pays for it and could not be read: give the totals the tool returned (its `display` text, or `expectedCredits` and `maxCredits`) and say it is an estimate. When the estimate call fails, say you cannot read the cost right now. Never use a price you remember, and never multiply a rate card price yourself.

## Where did my credits go

1. `billing_spend(operation="credit-spend-get", client_id=..., period="billing_month")` gives the totals, split by category, by kind of work and by campaign. `period` is `billing_month`, `last_30_days` or `all_time`. It needs a workspace admin: on 403, say so and stop.
2. To explain one campaign, workflow or day, list its lines: `billing(operation="credit-ledger-list", client_id=..., campaign_id=318)`, or `workflow_id=12`, or `from_time` and `to_time`.
3. For the AI limit, `billing(operation="credits-get", client_id=...)` returns `aiLimit.percentUsed` and its `state` (`ok`, `warning` or `reached`). It is absent on a plan that pays AI work in credits.
4. To compare one campaign with what it was quoted, `billing_spend(operation="campaign-cost-get", client_id=..., campaign_id=318)` returns the quote stored at launch, `spent` (credits and the campaign's percent of the AI limit), `progress` (leads done of the leads the quote expects to finish), `projection` and `status` (`on_track`, `above`, `below` or `no_quote`). Say `spent` and the `projection` against the quote's usual range, credits first, and the `status`. Never turn a percent into dollars. `no_quote` means the campaign has not launched with a quote: use the ledger lines of step 2.
5. For where the AI limit went, `billing_spend(operation="ai-limit-usage-get", client_id=...)` gives `percentUsed`, `byKind` and `byCampaign`, each a percent of the AI limit. `byCampaign` lists the 50 largest campaigns and the work tied to no campaign, so with more campaigns its rows add up to less than `percentUsed`: call the rest other campaigns. It needs a workspace admin, as step 1 does.

Lead with the biggest line and say what it bought (`Email finding on Q4 Logistics VPs: <credits> credits for <count> emails`).

## Rules

- Every amount you state is one a tool returned in this conversation. No quote, no number.
- Say the cost before work that spends: an import, starting a campaign's AI work, a run on records, publishing a workflow.
- Never promise a cost. A quote is what the platform expects, and the range is where it usually lands.
- `quote.credits.maxMillicredits` is the most the work is priced at, not a limit: on committee mapping and account research nothing stops a run there. Never call it a cap, never lead with it.
