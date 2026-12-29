# Reverse demo playbook

A reverse demo shows an account the work before they buy it: a campaign, a result or a sample built on their own company. Three starters cover it. The bundle format, the kit and the validation rules are in `studio-template-builder.md` (in this folder).

## What it is for

The buyer moment: a founder or sales lead at the account has seen your emails and not answered. Describing what you do has not worked, so you show it, built for their company, before the first call.

Pick the starter by where the work comes from:

| Starter | Format | Pick it when |
|---|---|---|
| `rd-doc` | `doc` | You sell outbound or pipeline and can show the whole plan: strategy, segments, funnel, sample leads, first emails. Reads top to bottom and downloads as a PDF. |
| `rd-ken-native` | `page` | Same idea on one screen: the buyers people search found for them and the first emails. Fewer slots, cheaper fill. |
| `rd-your-product` | `page` | Your own product does the work (a site checker, a data audit, a scoring model). A `webhook` step sends the account to your endpoint and your answer fills the page. |

Pick `audit.md` instead when your value is fixing what they already have, and `landing-page.md` when you cannot produce a sample of the work for each account.

- **Spend your effort on the recipe and its prompts, not the CSS**: the research, the segment plan, the people search, the copy and the grade.
- **Declare structured data as arrays of objects** (segments, leads, emails) with item properties and limits, loop over them in Liquid, and draw charts with `ken/chart`.
- **Write the fallback before the prompt**, so an unfilled variable never reaches a prospect.

## Sections that work

`rd-doc`, top to bottom. Each row is one element with `data-section`, and the ids match `sections` in `studio.json`.

| `data-section` | What it holds | Reads |
|---|---|---|
| `cover` | Logo or brand name, "An outbound campaign for {account}", who prepared it, the greeting, a "What's inside" list | Kenso variables only |
| `strategy` | The one bet, who it targets and skips, the offer, the channels, the goal | `data.strategy` |
| `segments` | Bar chart of sends per segment, one card per segment with its A vs B tests | `data.segments`, `data.segment_notes` |
| `funnel` | Funnel chart for 1,000 sends, the sequence in three steps | `data.funnel`, `data.funnel_notes` |
| `leads` | Table: name, title, company, why them, links | `data.leads`, `data.sampling_criteria` |
| `outreach` | Email 1 and a LinkedIn note for the top 3 leads | `data.emails` |
| `next_steps` | The offer line, the booking button, the sign-off | `data.offer` |

`rd-ken-native`: `hero`, `audience`, `people`, `emails`, `cta`. `rd-your-product`: `hero` (the headline metric), `findings`, `meaning`, `cta`.

Keep the cover free of `data.*`: it renders the same before and after the fill, and `fallback.liquid` reuses it.

## Required slots

`rd-doc`:

| Slot | Type and limits | Filled by | Fallback |
|---|---|---|---|
| `strategy` | object: `intro`, `audience`, `offer`, `channels`, `goal`, strings of 40 to 900 chars | `plan` (prompt) | none, `fallback.liquid` |
| `segments` | array, 2 to 4 items: `label` (2 to 28), `sub` (max 80), `value` (integer), `tests` (max 4 `{name (max 48), hypothesis (max 140)}`) | `plan` | none, `fallback.liquid` |
| `funnel` | array, 3 to 6 items: `label` (max 28), `value` (integer) | `plan` | static: People reached 1000, Opened or accepted 460, Replied 48, Positive replies 19, Meetings booked 9 |
| `leads` | array, 3 to 10 items: `name`, `title`, `company`, `linkedin_url` (uri), `website`, `why` (max 140) | `copy` (prompt over the search results) | none, `fallback.liquid` |
| `emails` | array, 1 to 3 items: `name`, `title`, `linkedin_url`, `subject` (max 60), `body` (2 to 5 strings, max 420 each), `ps` (max 240), `linkedin` (max 280) | `copy`, checked by `grade` | none, `fallback.liquid` |

Optional: `offer`, `segment_notes`, `funnel_notes` and `sampling_criteria` print when present. Working slots the template never prints: `site`, `dossier`, `why_now`, `search` and `candidates`. Every `to` must name a declared slot, so intermediate results get optional slots too.

Give a slot a fallback only when a generic value is still true for every account. The funnel's planning numbers are; a generic segment plan or a made-up lead list is worse than no page, so the bundle ships `fallback.liquid`: the cover, what the demo shows and for whom, and the booking button. A page can stay on it for days, and for good when nothing was found, so it promises nothing, and no time. The starters' says "check back later today": replace that line before you send a link, with one that holds however long the page stays, such as "This link stays the same."

`rd-ken-native` requires `shortlist` (3 to 6 people) and `emails` (1 to 3); `headline` and `intro` have Liquid fallbacks such as `"We built {{ account.name }} a campaign"`. `rd-your-product` requires `metric` (`label`, and `value` as a 1 to 12 character string so "8.4 MB" fits) and `findings` (1 to 6, `severity` one of `high`, `medium`, `low`); `headline`, `meaning` and `chart_title` have Liquid fallbacks over `account.domain`.

## The recipe that fills them

`rd-doc`:

| id | kind | What it does | Writes |
|---|---|---|---|
| `site` | tool `scrape.page` | Their homepage as markdown, 12,000 chars | `site` |
| `dossier`, `why_now` | bind | `account.dossier.summary`, `account.dossier.why_now` | `dossier`, `why_now` |
| `offer` | bind | `knowledge.offer`, which does not exist: it always falls back (see Starter) | `offer` |
| `plan` | prompt, requires `site` | Strategy, 4 segments that add up to 1,000 sends, the funnel, search filters for segment 1 | 7 slots |
| `leads` | tool `ken_search.people`, requires `search` | 30 people across the market that match `data.search` | `candidates` |
| `copy` | prompt, requires `candidates` | Picks the best 8 to 10 leads, writes Email 1 and a LinkedIn note for the top 3 | `leads`, `emails` |
| `grade` | grade | The outbound email rubric plus string `checks`, pass at 7.5, two retries | checks `emails` |

The key steps, prompts shortened:

```json
{ "id": "plan", "kind": "prompt", "model": "cheap", "requires": ["data.site"],
  "inputs": ["account.name", "account.domain", "account.industry", "data.site", "data.dossier", "data.why_now"],
  "to": ["data.strategy", "data.segments", "data.segment_notes", "data.funnel", "data.funnel_notes", "data.search", "data.sampling_criteria"],
  "prompt": "... search: people search filters in camelCase that find the first segment: currentTitles, seniorityLevels, industries, companyHeadcount {min, max} and countries. Aim for a few thousand matches. ..." },
{ "id": "leads", "kind": "tool", "tool": "ken_search.people", "requires": ["data.search"],
  "args": { "company": "any", "filters": "{{ data.search }}", "limit": 30 },
  "to": "data.candidates" },
{ "id": "grade", "kind": "grade", "on": ["data.emails"], "retries": 2, "pass_score": 7.5,
  "checks": { "banned": ["reverse demo", "demo", "I noticed", "your profile"], "no_placeholders": true, "no_dashes": true, "no_prices": true, "no_test_noun": true, "no_real_emphasis": true, "no_signoff": true, "skip": ["name", "title", "linkedin_url"] },
  "rubric": "... Score quick_read, makes_sense, cta, ps from 0 to 10. Answer easy, would_reply, weird_word yes or no. Automatic fail: an em dash or en dash, the word demo, an email address or phone number, a price, a subject of 6 words or more ..." }
```

`"filters": "{{ data.search }}"` is exactly one output tag, so the filter object the `plan` prompt wrote passes through with its type. That is how a prompt steers the search. Search results carry `{name, title, company, linkedin_url}` and never an email or phone number. An `enrich.email` step after `leads` adds each person's verified email, charged per email found on Kenso's key.

`rd-ken-native` writes the email core once with a `ken.copy` tool step (`"kind": "email"`, `"maxWords": 90`), then a `pick` prompt chooses the people and adds a first line per person.

`rd-your-product` starts with your endpoint:

```json
{ "id": "run", "kind": "webhook", "url": "https://api.your-product.example/ken/studio",
  "to": ["data.metric", "data.findings", "data.chart", "data.chart_title", "data.scope", "data.report_url"],
  "timeout_s": 20 }
```

- The webhook gets a POST of `{account, person, data, template: {id, versionId}, assetId}`. Your endpoint answers 200 with a JSON object (max 256 KB) whose top-level keys are the `to` slot names; other keys are ignored. Pages fill once per account, so the answer must not depend on `person`.
- A timeout, a dropped connection, a 408, a 429 or a 5xx is retried twice (after 1 s, then 4 s); any other 4xx is final.
- A complete answer is cached 24 hours per template version, account and step: publish a new version to force fresh calls.
- Every call carries Standard Webhooks signature headers. Checking them is optional; the starter's `README.md` has the code.
- An `explain` prompt then writes `headline` and `meaning` from your result, and a `check` grade fails any claim that is not in it. That grade needs the result too: `"inputs": ["data.metric", "data.findings", "data.chart", "data.scope"]`.

Credits, in plain words:

- A page's first link is free on a plan with an AI limit; on a plan without one it is charged. More person links on that page are free.
- `bind`, `ken_search.people`, `webhook` and `dataset` cost nothing today.
- `scrape.page` is charged for each page it reads, once per workspace, at the rate card's price: a saved copy the workspace already paid for is free.
- `prompt`, `grade` and the `ken.copy` tool are model calls. When Studio runs them (`executor="ken"`), they count toward the plan's AI limit, or cost credits on a plan without one, and each retry counts or costs again.
- When your own agent fills the page (`executor="agent"`, then prepare and submit), its `prompt` and `grade` steps cost nothing. `ken.copy` is a tool step, so Studio runs it on both paths, on the AI limit or for credits: a page from `rd-ken-native` is not free even when your agent fills it.

Filling pages from the published template is the `studio-asset` skill: `studio_pages(operation="run-estimate", template_id=41, account_count=25, executor="ken")` first, show the user the number, and only on their yes `studio_pages(operation="run-create", template_id=41, account_ids=[...], executor="ken")`.

## The CTA

All three ask for a short call: `{% render 'ken/cta', label: 'Book 30 minutes', kind: 'booking' %}` in `rd-doc`, `Book 20 minutes` on the two pages. `kind: 'booking'` links to the sender's booking page (`link.booking_url`). With no booking URL the button renders nothing, so keep a plain ask in the text beside it ("Worth half an hour this week?"). `rd-doc` asks in `next_steps` and again in `fallback.liquid`, so an unfinished page still offers the call.

## Common failure modes

- **The page shows the "still finishing" version.** A required slot with no fallback of its own stayed empty. A page with no link yet then ends `needs_review`. `ready` alone does not prove a page is filled, since a slot with its own fallback can fail and leave it `ready`: before every `create-link`, read `slotStatus` in `studio_pages(operation="get", asset_id=...)`. `studio_pages(operation="run-get", run_id=...)` shows the step error. Fix the cause, then `studio_pages(operation="refill", asset_id=...)`.
- **Invented people after an empty search.** The `copy` step has no `"requires": ["data.candidates"]`. Add it: when the search fails or finds nobody, `copy` does not run or charge, `leads` and `emails` stay empty, and the page shows `fallback.liquid`.
- **Fewer leads than `minItems`.** Narrow filters return 2 candidates and `data-items` fails `leads` (minimum 3). `company: "any"` also needs at least one filter. Ask the `plan` prompt for filters that match a few thousand people, keep `limit` at 30, and pick the best 8 to 10.
- **A label over its limit.** `data-length` fails `segments` or `funnel` when a `label` is over 28 characters. Put the limit in the prompt in words ("write them short instead of cutting them") as well as in the schema.
- **One `http://` LinkedIn URL fails the whole list.** `link-scheme` runs on every URL in filled data, and one bad item fails the top-level slot. The starter template also links `linkedin_url` only when it starts with `https://` and contains `linkedin.com/`.
- **"Demo" on the page.** Prospects should never read "reverse demo" or "demo". `rd-doc` bans both in its grade step's `checks`: keep that, and add it to any recipe that writes outreach.
- **The grade keeps failing.** After `retries` rewrites the page goes `needs_review` and `create-link` answers 409 `studio_page_not_ready`; a campaign's email to that lead waits until the page is approved or a refill passes. Calling `create-link` again changes nothing. Read the grade's verdict in `run-get` (it names the check and quotes the phrase), tighten the `copy` prompt, push, publish, then refill. Or fill the page yourself with `prepare` and `submit`.
- **The webhook breaks.** `timeout_s` above 30 fails `recipe-webhook-timeout`; an `http://` URL fails `recipe-webhook-url`. A number sent as a string where the slot says `number` fails `data-type`. When every attempt fails, the link shows `fallback.liquid`.
- **"Hi ," on the shared link.** `person` is null on the shared copy. Assign once at the top, `{%- assign first = person.first_name | default: 'there' -%}`, and print `first`.

## Starter

Copy one into the workspace as draft version 1:

- `studio_templates(operation="create", starter_slug="rd-doc")`
- `studio_templates(operation="create", starter_slug="rd-ken-native")`
- `studio_templates(operation="create", starter_slug="rd-your-product")`

In `rd-doc`, `next_steps` skips the offer line until you fix the `offer` bind: remove it, add `knowledge.stable` to the `plan` prompt's `inputs` and `data.offer` to its `to`, and ask for the offer in at most 300 characters (`offer` is text, so a bind of the `knowledge.stable` list does not fit it). For `rd-your-product`, replace the endpoint URL in the `run` step and the copy that describes the check before you publish.
