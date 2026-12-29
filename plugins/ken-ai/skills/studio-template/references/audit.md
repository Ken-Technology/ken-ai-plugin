# Audit playbook

An audit reads something the account already has, usually their website, quotes what gets in a buyer's way, and fixes part of it for free. The bundle format, the kit and the validation rules are in `studio-template-builder.md` (in this folder).

## What it is for

The buyer moment: the account has copy you can read from the outside, and they do not know what it costs them. The page lists the problems, worst first, each quoted word for word from their own site, then rewrites three lines they can paste in today.

Pick it over a reverse demo when your value is fixing what they have, not building something new. Pick a report when you have numbers to set them against instead of their own words.

`audit-rewrites` judges words only: the scraped markdown shows no design, images or load speed. If your audit needs those, the numbers must come from your own checker through a `webhook` step (see `rd-your-product` in `reverse-demo.md`).

## Sections that work

| `data-section` | What it holds | Reads |
|---|---|---|
| `hero` | Logo or sender, "Notes on {domain}", the headline (the biggest problem), greeting, summary, a tally such as "2 fix first, 1 fix soon" | `data.headline`, `data.summary`, `data.findings` (counted) |
| `findings` | Numbered notes: where, the exact line highlighted, what it costs with a buyer, a severity label (Fix first, Fix soon, Small) | `data.findings` |
| `rewrites` | Three before and after cards, why the new line works, "34 words down to 12" | `data.rewrites` |
| `next_steps` | Two or three small changes, the booking button, the sign-off | `data.next_steps` |

Quote first, then the cost: a finding without a verbatim quote reads like an opinion. A good finding and its rewrite, from the starter's sample (an HR and tip payout tool for restaurants):

```json
{ "where": "Homepage headline",
  "quote": "People-first HR for the modern workforce.",
  "cost": "A restaurant owner with 40 hourly staff can't tell this handles shifts and tip payouts. It sounds like software for an office.",
  "severity": "high" }
{ "where": "Homepage headline",
  "before": "People-first HR for the modern workforce.",
  "after": "HR, scheduling and tip payouts for restaurants with hourly teams.",
  "why": "A restaurant owner sees their own week in the first line." }
```

The cost names a buyer and what they do next, not a style opinion. The rewrite uses only facts from their own site and could not sit on a competitor's site unchanged.

## Required slots

| Slot | Type and limits | Filled by | Fallback |
|---|---|---|---|
| `headline` | string, 10 to 90 | `findings` (prompt) | Liquid: `"Notes on the {{ account.name }} website"` |
| `findings` | array, 4 to 6 items: `where` (3 to 40), `quote` (3 to 280), `cost` (20 to 240), `severity` (enum `high`, `medium`, `low`) | `findings` | none, `fallback.liquid` |
| `rewrites` | array, exactly 3 items (`minItems` and `maxItems` 3): `where` (3 to 40), `before` (max 400), `after` (max 300), `why` (10 to 140) | `rewrites` (prompt), checked by `grade` | none, `fallback.liquid` |

Optional: `summary` (max 600), `next_steps` (up to 3 strings of 10 to 160). Working slots: `site` and `pricing` (objects from `scrape.page`).

Findings and rewrites have no honest generic value. So the bundle ships `fallback.liquid`: the hero, what you look for on a site and why it costs calls, and the booking button. A page can stay on it for days, and for good when nothing was found, so it promises no notes and no time. The starter's says "Still marking it up" and "check back later today": replace both before you send a link, with a line that holds however long the page stays, such as "This link stays the same. If you'd rather talk it through, book a time below."

## The recipe that fills them

| id | kind | What it does | Writes |
|---|---|---|---|
| `site` | tool `scrape.page`, `fresh` | `https://{{ account.domain }}`, as the site reads now | `site` |
| `pricing` | tool `scrape.page`, `fresh` | `https://{{ account.domain }}/pricing`, as the site reads now, may be missing | `pricing` |
| `findings` | prompt | Reads both pages as a buyer, quotes 4 to 6 lines, says what each costs | `headline`, `summary`, `findings` |
| `rewrites` | prompt | Rewrites the three lines where a rewrite helps most, plus 2 or 3 next steps | `rewrites`, `next_steps` |
| `grade` | grade | Checks the rewrites against both pages: `before` word for word and no new number in `after` in code, then specific, clearer and plain by a judge; pass at 7, two retries | checks `rewrites` |

The key steps from the starter, prompts shortened:

```json
{ "id": "site", "kind": "tool", "tool": "scrape.page",
  "args": { "url": "https://{{ account.domain }}", "fresh": true }, "to": "data.site" },
{ "id": "findings", "kind": "prompt", "model": "cheap",
  "inputs": ["account.name", "account.domain", "account.industry", "account.dossier.summary", "data.site", "data.pricing"],
  "to": ["data.headline", "data.summary", "data.findings"],
  "prompt": "... quote: the exact line from data.site or data.pricing, copied character for character, at most 280 characters. Pick lines a buyer actually reads: the headline, the line under it, buttons, proof, pricing. If you cannot quote a line exactly, drop that finding. ... Only judge the words. The inputs do not show design, images or speed, so say nothing about them. ..." },
{ "id": "grade", "kind": "grade", "on": ["data.rewrites"], "inputs": ["data.site", "data.pricing"], "retries": 2, "pass_score": 7,
  "checks": { "quotes": ["before"], "numbers": ["after"] },
  "rubric": "... specific: after names what they do, who it is for, or what happens next, from facts in data.site or data.pricing. ... Automatic fail: a customer or result that is not in either. ... The overall score is the lowest rewrite's average. ..." }
```

The grade needs the pages it judges against in its own `inputs`: a judge that never gets them guesses, and sends good rewrites back. `checks.quotes` and `checks.numbers` settle the exact part in code, at no charge. A copy of the starter whose grade has no `inputs` is an older one: add both lines.

The grader scores the weakest rewrite, so one weak card cannot hide behind two good ones. Add `"requires": ["data.site"]` to the `findings` prompt: without the page it then skips instead of quoting lines nobody wrote.

Credits, in plain words: `scrape.page` is charged for each page it reads, once per workspace, at the rate card's price: a saved copy the workspace already paid for is free. The two prompts and the grade count toward the plan's AI limit, or cost credits on a plan without one, when Studio runs them (`executor="ken"`), and a failed grade reruns the `rewrites` prompt up to twice, which counts or costs again. Your own agent filling over prepare and submit pays nothing for them. The page's first link is free on a plan with an AI limit; on a plan without one it is charged at the rate card's price.

## The CTA

`{% render 'ken/cta', label: 'Book 20 minutes', kind: 'booking' %}` in `next_steps`, after "I have more notes than fit on one page. If you want them, grab 20 minutes and I'll go through the rest of the site with you, page by page." With no booking URL the button renders nothing, so the sentence before it has to work alone.

## Common failure modes

- **No domain on the account.** `scrape.page` falls back, the prompts have nothing to quote, and the link shows `fallback.liquid` for good. Run audits only on accounts with a domain; after one is added, `studio_pages(operation="refill", asset_id=...)`.
- **`/pricing` does not exist.** That scrape fails at once. Fine, because `pricing` is optional, as long as the prompt says the pricing page "may be empty or missing". Every extra page you scrape needs the same treatment.
- **"Your pricing page shows no prices", and it does.** The page was read from an old copy, or a script draws the prices. Keep `"fresh": true` on every page the audit quotes, and never ask the prompt to find what is missing: only a read with `whole: true` can show that. When a page has `captured_at`, give that date; without one, give no date. Never "today", and never a date a prompt wrote.
- **A paraphrased quote.** `checks.quotes` fails it before the judge runs, and the `rewrites` prompt runs again with the line named. Keep the "If you cannot quote a line exactly, drop that finding" instruction: four true findings beat six with an invented one.
- **"We read two pages and found three things" with nothing under it.** `fallback.liquid` shows when nothing was found, so it claims no page read and no count. In `template.liquid` that line goes inside the `{% if %}` of `data.findings`, and it names the pricing page only under `{% if data.pricing %}`.
- **Too few findings on a thin site.** 3 findings fail `data-items` and the page shows `fallback.liquid`. Lower `minItems` if you target small sites.
- **Two or four rewrites, or a severity such as "High".** They fail `data-items` and `data-enum`. Say "exactly 3" in the prompt, and name the three lowercase severities and when to use each.
- **Their own dashes.** The rubric fails any rewrite holding an em dash or en dash, and a verbatim `before` keeps the site's own. If your accounts write that way, limit the dash rule to `after` in the rubric.
- **The grade keeps failing.** After two retries the page goes `needs_review`: `create-link` refuses it, and a campaign's email to that lead waits until the page is approved or a refill passes. `studio_pages(operation="run-get", run_id=...)` shows the verdict: the rewrite by its `where`, the check, and the words to change. Fix the `rewrites` prompt, push, publish, refill.

## Starter

`studio_templates(operation="create", starter_slug="audit-rewrites")`

To audit more pages, add a `scrape.page` step per path with `"fresh": true` and its own optional slot (`data.features`), list it in the prompt's `inputs`, and tell the prompt it may be missing. Keep the slot names, the severity labels in the template and the prompt in step.
