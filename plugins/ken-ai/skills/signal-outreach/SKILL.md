---
name: signal-outreach
description: Watch accounts or people for hiring, funding, job changes, website visits or replies and act on each finding.
---

# Signal outreach

"Email companies hiring SDRs." "Reach companies that just raised." A signal is a change at a company that makes now a better time to write: open roles, a funding round, a new sales leader, a past champion's new job, fast headcount growth. This skill picks the signal, gates it for free, finds one decision maker per company, writes copy about the plan behind the signal, and runs it once as a list or always on as a trigger.

A person launches the campaign. You build it and hand it over.

## Rules

- **A person approves every launch and send.** You may create a trigger on a Draft campaign. Launching, resuming or raising volume is the person's click, and on a client's campaign it needs a yes that names that client, with its source (who said it, where, when).
- **A funding round is not a buying event by itself.** In Kenso's own campaign data, people at funded companies reply no more than people at same-size companies with no funding (1.01x). The money pays for a plan, usually hiring first: write about that plan, to the person who runs it. Never open with "congrats on the raise".
- **Signals are noisy. Gate before you spend.** In Kenso's own hiring-signal runs, only about 1 in 4 matched job titles was the role the signal was meant to find. A free gate removed about 70% of signals, nearly all on the job title, before anything was charged.
- **Never invent** a round size, a job title, a date or a name. Quote the signal as the source states it, with its date. An amount the source leaves blank is "not stated", never 0.
- **Never name a data vendor** to a client. Signals come from Kenso.
- Skip companies already worked elsewhere: target accounts (the Accounts lane works them), live conversations and the blocklist.

## Step 0 - Check what is on

- Reading triggers needs Campaigns view. Creating, changing, pausing, previewing or test-firing one needs Campaigns edit (owners, admins and editors by default). Funding and job-posting searches need Search view. A 403 means the user lacks it: say so in one sentence and stop.
- Reading trigger capacity needs Campaigns view. Changing it needs Campaigns edit and the workspace settings permission (owners, admins and editors by default). Without them, skip the capacity step and tell the user the daily cap is set in the app by someone with that permission.
- Job postings or funding rounds that answer 503 `service_unavailable` are off or down. Tell the user and do not retry in a loop.
- Signals on target accounts (`account_signals`) need the Accounts and Accounts signals flags. Without them, use the searches below.
- If the workspace has no campaign to attach a trigger to, build one first (Step 5). If none of the operations here are in your tools, tell the user in one sentence and link `https://app.ken.so/<workspace id>`.

## Step 1 - Pick the signal and the plan it points to

Ask what the user sells and what change makes a company need it. Then pick the source:

| The user says | One-off list (Mode B) | Always on (Mode A trigger `signal_type`) |
|---|---|---|
| "companies hiring SDRs / AEs / RevOps" | `job_postings(operation="search")` on the titles | `open_roles` (open posts that match the titles) |
| "companies that just raised" | `triggers(operation="funding-rounds-search")` | `fundraising` |
| "new VP Sales / new CRO" | `search(operation="search-companies")` with `leadershipChange` | `new_in_seat` (people new in their seat) |
| "fast-growing companies" | `job_postings(operation="search")` with `postedWithin` 30 and `groupBy` `"company"`: the most new posts come first, so weigh `match_count` against the company's size. For headcount itself, the stored list in Step 2 | `open_roles` with `minOpenJobs` |
| "people who used us and changed jobs" | - | `job_change` (needs `audience_filter`, `'{"sourceCampaignIds": [12]}'`: the campaigns whose contacts it watches) |
| "our target accounts changed" | `account_signals(operation="list-workspace")` (then the `accounts` skill) | - |

The company search filter `hiringSurge` (team growth) finds nobody at the moment, and neither do the `hiring_surge` and `company_headcount_growth` triggers. `headcountGrew` and `minHeadcountGrowthPct` (company growth) find who grew in May 2026, the newest month on file. For growth today use the "fast-growing companies" row.

Then name the plan the signal points to, in one line: "They raised to build an EMEA sales team: three AE roles are open." That line drives the gate's titles, the person you write to and the copy.

## Step 2 - Gate it for free

Every search here is free.

**Hiring:**

`job_postings(operation="search", body={"titles": {"include": ["sales development representative", "business development representative"], "exclude": ["intern"]}, "location": {"countries": ["US", "GB"]}, "postedWithin": 30, "groupBy": "company", "includeDescription": false, "includeFacets": true, "limit": 50})`

Resolve partial names first with `job_postings(operation="resolve-filters", body={"titles": "sales devel"})`. Staffing agencies are hidden unless `includeAgencies` is true.

**Funding:**

`triggers(operation="funding-rounds-search", body={"reportedWithinDays": 30, "newRoundsOnly": true, "amountRaisedUsd": {"min": 2000000}, "hasDomain": true, "includeFacets": true, "groupBy": "company", "limit": 50})`

Funds, real estate and banks are hidden by default. `location.states` takes US state codes.

**Company changes** (the company search, six countries): `search(operation="search-companies", body={"leadershipChange": {"types": ["GainedLeader"], "seniorityLevels": ["VP", "CLevel"], "months": 12}, "companySizes": ["11-50", "51-200"], "countries": ["United States"], "page": 1, "pageSize": 25})`. Filter keys are in the `ken-search` skill's reference.

**Headcount growth** (a stored list whose newest month is May 2026): `search(operation="headcount-changes", min_growth_pct=20, page_size=100)`. Each row has the headcount before and after and its `detectedMonth`: tell the user how old it is. The largest jumps come first and some are wrong counts, so look each company up (Step 3, item 1), which also gives its size and country, and drop it when `employeesCount` is far from the row's `currentEmployeesCount`.

Then apply the gate, cheapest check first, and keep the count after each one:

1. **Titles**: keep only titles that match the plan; drop the families in `references/signal-gate.md` (recruiting for clients, IT implementation roles, incidental words, part-time and entry-level posts, roles that do not own pipeline). Read the real title, never the keyword that matched.
2. **Size and country**: the user's ICP. The people search covers six countries (United States, United Kingdom, Canada, Ireland, Australia, New Zealand). A company elsewhere passes the gate; say how many there are.
   Step 3 finds their decision makers by name with the email finder.
3. **Language**: drop postings not written in the campaign's language.
4. **Duplicates**: one row per company domain. Drop target accounts (`accounts(operation="list", domain="acme.com")` when Accounts is on) and companies already in the campaign.
5. **Fit** (optional, paid): score the companies that passed against the user's ICP with `models(operation="fit-classifications-create", fit_definition="...", rows=[{"companyId": 123456}, {"domain": "acme.com", "name": "Acme"}])`, up to 100 rows a call, each back with `fit` (yes or no; maybe only from the fallback model), a 0-100 `score` and a `reason`, counted toward the plan's AI limit on current pricing and charged in credits per classified row on old pricing (`estimate_only=True` prices it first). Keep the `yes` rows. Most rows come back with a `reason` that only names their fit probability, so write each kept company's one-line reason from its own data. When the call is not found, it is off for this workspace: judge fit from the company data yourself and keep a reason per company.

**Stop here for a yes.** Before it, search for no people, find no emails and import nobody. Show the user the funnel: "212 postings, 141 companies, 46 pass titles, 31 pass size and country, 29 new. Next: 29 companies, up to 29 people imported into a Draft campaign."

Price it with `triggers(operation="triggers-preview", signal_type="open_roles", parameters='{...}')`, with the keys the trigger stores (`triggers(operation="trigger-schemas-list")`). It runs only for `fundraising`, `open_roles` and `company_headcount_growth` (no companies at the moment), and saves, fires and charges nothing. Show its `steps` (pass counts per gate step) and `estimatedCredits.basis` (an upper bound for the page, charged per lead), say that each imported person is enriched, verified and qualified by the campaign, and wait for the yes to start Step 3.

## Step 3 - One decision maker per company

Write to the person who runs the plan, not the logo. At a company over 200 people, that is the VP who inherited the hiring plan, not the CEO.

1. Find each company's search id: `search(operation="search-companies", body={"website": "acme.com", "page": 1, "pageSize": 1})`.
2. Find the person: `search(operation="people-in-accounts", account_ids=[123456, 234567], current_titles=["VP Sales", "Head of Sales", "Director of Sales Development"], seniority_levels=["Director", "VP", "CLevel"])`. Keep one per company, two at most, with their search id.
3. Funding rounds name executives on the round (`people`, or `executives` when grouped by company); use them only when their role owns the plan.

The campaign finds and verifies emails after import.

**Outside the six countries, or when the people search finds nobody**, use the email finder. It works in any country:

1. Get the decision maker's name: the round's executives, the company's team or about page where `web` is in your tools (`web(operation="scrape", body={"url": "https://acme.fr/equipe", "formats": ["markdown"]})`), or the user.
2. Tell the user the count and the price before you start: each email found is charged at the rate card's price (`billing(operation="credit-rate-card-get")`), a miss costs nothing. Get a yes.
3. Find and verify the email, one call at a time: `lookups(operation="email-finds-create", full_name="Claire Martin", company_domain="acme.fr")`. Pass the company's website domain: with only `linkedin_url`, the find needs the company in the people search. The call waits up to 45 seconds; a find still running comes back with its id, read it with `lookups(operation="email-finds-get", email_find_id=...)`. The limit is 30 finds a minute per workspace, with no daily cap: credits are the limit.
4. Keep the `found` rows with their email and `verification.status`, and import them as a CSV (Step 5), one row per person with the email in its own column. List the `not_found` companies for the user.

If `email-finds-create` is not in your tools, the email finder is off for this workspace: list those companies for the user instead of importing them.

## Step 4 - Write the copy

The signal is the reason; the plan is the subject. The shape, examples per signal and the data behind the rule are in `references/signal-copy.md`:

1. Their plan, in their words: "Your careers page lists four SDR roles this month."
2. The problem that plan creates: "New SDRs usually spend their first month without a list to call."
3. What you do about it, with one proof point from Knowledge.

Each email quotes its own company's signal, so keep the facts per company (the job title, the posting date, the round's stated use). Never write "congrats", never guess a number, never claim they are "scaling" unless the source says so.

Bring those facts in as custom variables when you import (Step 5), or let the campaign's AI personalization write that line from the lead's company data; the `create-campaign` skill sets up either.

## Step 5 - Run it

**Mode B, one-off list.** Build or reuse a Draft campaign with the `create-campaign` skill, with the copy from Step 4. Import the people you picked:

`contact_imports(operation="import-to-campaign", campaign_id=8123, selected_person_ids=[90011, 90012], await_ready=True)`

To carry each company's signal facts as custom variables, import a CSV instead: `contact_imports(operation="contact-imports-create", source="csv", campaign_id=8123, csv_content="...", column_mappings=[...])`, one row per person with the job title or round use in its own column.

The import skips people already in the campaign. Then hand it over: the person reviews and launches it in Kenso. Repeat weekly for a fresh list.

**Mode A, always on.** A trigger watches for the signal and adds each new match to a Trigger campaign by itself. Try the filters with the searches in Step 2 first, then:

`triggers(operation="triggers-create", campaign_id=8123, signal_type="fundraising", parameters='{"raisedWithinDays": 30, "newRoundsOnly": true, "minRaisedUsd": 2000000, "titles": ["VP Sales", "Head of Sales"], "maxContactsPerCompany": 2}')`

- `parameters` is a JSON string with camelCase keys. Read the exact fields and defaults before you write one: `triggers(operation="trigger-schemas-list")`. Unknown keys are rejected. Funding-round search keys (`reportedWithinDays`, `amountRaisedUsd`) differ from the trigger's (`raisedWithinDays`, `minRaisedUsd`).
- The campaign must be in Trigger mode. `switch_campaign_to_trigger=True` switches a Batch campaign in the same call, and a Trigger campaign never goes back to Batch: pass it only when the user agreed to that.
- A new trigger is active at once. People it adds to a Draft campaign are not emailed until a person launches the campaign.

**Capacity.** Read `triggers(operation="trigger-capacity-get", campaign_id=8123)`. A daily cap is volume: set it with `triggers(operation="trigger-capacity-update", campaign_id=8123, daily_cap=25)` only when the user gave the number, and on a client's campaign only with a yes that names that client.

## Step 6 - Watch the firings

- `triggers(operation="get-stats", trigger_id=77, days=7)`: firings by outcome.
- `triggers(operation="trigger-firings-list", trigger_id=77, status="suppressed")`: why firings were held back (cooldown, frequency cap, do not contact, blocklist, an active conversation, already in a trigger campaign, expired).
- Too many suppressed or off-target firings: tighten `parameters` with `triggers(operation="triggers-update", trigger_id=77, changes={"parameters": "..."})`. Too few: widen the window or the titles.
- To check that a saved trigger would fire, test-fire it on a sample signal: `triggers(operation="triggers-test-fire", trigger_id=77, contact_id=..., payload={...})`. It reports `shouldFire`, `rejectedBy` and each check, and queues, sends and charges nothing. `payload` is the signal's JSON object. Signals that only a scheduled sweep fires (such as `click_dormancy`, `company_icp_timing`, `linkedin_post_engagement`) answer `test_fire_not_supported`.
- `triggers(operation="triggers-update", trigger_id=77, changes={"status": "paused"})` and `changes={"status": "active"}` stop and restart it. On a client's campaign both need a yes that names that client.

Report the signal, the gate funnel, who you picked and why, the campaign and trigger ids, and what the person has to click.

## Signals that start a workflow

A campaign trigger (Mode A) adds each match to one campaign. A workflow trigger starts a run on each finding instead, and the run can research, score, route or write before anything is sent. Build one with the `workflows` skill (`load_skill("workflows")`). The signal triggers today:

| Signal | Trigger | Runs on | Narrowed by | Template |
|---|---|---|---|---|
| Funding, headcount growth or decline (neither fires at the moment), a job change, ICP timing, tenure, new in seat, a promotion, a reply, a click or open, a dormant lead | `trigger.signal@1` | lead | `signals`, `oncePerRecordDays` | `signals-to-pipeline`, `champion-changed-jobs` |
| Hiring: open job posts that match your filters, read on a schedule | `trigger.job_posts@1` | account | `filters`, `backfillDays`, `limit`, `rerunAfterDays`, `includeUnmatched` | `hiring-signal-outreach` |
| A visit to your website | `trigger.website_visit@1` | account | `who`, `pages`, `minVisits`, `withinDays`, `oncePerRecordDays` | `hot-website-visitor`, `visitor-id` |
| A past champion moved to a new company | `trigger.champion_moved@1` | person | `leadersOnly`, `reachableOnly` | none yet |
| An account heats up | `trigger.account_hot@1` | account | `minScore`, `oncePerRecordDays` | `hand-off-hot-accounts` |
| A reply | `trigger.reply@1` | lead | `classes`, `campaignId`, `channels`, `oncePerRecordDays` | `revive-not-now-replies`, `find-phones-interested-replies`, `text-interested-replies`, `text-interested-reply-any-channel` |

From a terminal, the CLI lists every trigger with its scope, the flags it needs and its cost, with no sign-in (hiring is under `bulk_import`), and the templates the workspace can start from:

```bash
kenso signals types
kenso signals types --workflow-type bulk_import
kenso workflow-templates list
```

`kenso signals create` queues up to 100 test signals for this workspace, to check that a test campaign's triggers fire on them. Run it only on a test campaign, with a yes from the person: it is not a way to add real signals.

## No Kenso account yet

These steps run on the Kenso MCP server, which signs in with a Kenso account. If the user has none, send them to https://app.ken.so/get-started to create one, then sign in when the agent asks.
