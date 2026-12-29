---
name: studio-asset
description: Fill one Studio template for an account, a prospect or a candidate - pick the template, check the data its fields need, run the fill with Ken or your own model, gate the page, create each person's link and put it in a touch. Includes the sample campaign for a prospect.
---

# Studio assets

A Studio asset is one template filled for one account (or, on a recruiting campaign, one candidate): a page on the workspace's own link host, with one link per person (`https://{host}/{account-slug}/{page-slug}-for-{first-name}`). Building or editing the template itself is the `studio-template` skill.

Send `client_id`, the workspace id, on every call when the user can see more than one workspace.

## The rules

- **Nothing here sends.** You fill pages, create links and write drafts. A touch that carries a link follows the `accounts` skill's rule on who approves it.
- **Never invent.** A field you cannot fill from real data falls back. No invented customers, numbers, prices, dates, times or offers, and every number on a page traces to its source.
- **Gate before the first link.** A page in review, on its fallbacks or failing the confidentiality check never gets a link.
- **Costs are said out loud.** Estimate before a `"ken"` run, and say before you create first links on many pages that each one is charged on a plan without an AI limit (`billing(operation="credit-rate-card-get")` has the price).
- **Vendor names never reach a reader**, and prospects never read "demo" or "reverse demo".
- Changing a template that live client campaigns use, or pinning one to a sending campaign, needs a yes that names that client: that is the `studio-template` skill's job.

## Step 0 - Check Studio is on

Studio is in beta behind the workspace's `studio` flag.

- If `studio_pages` is not in your tool list, or `studio_templates(operation="list")` answers 404, Studio is not on for this workspace. Say so in one sentence and point to https://app.ken.so/<workspace id>/studio. Do not retry or read the 404 as "not found".
- A 404 on one id while other calls work means another workspace's id or a deleted one.
- Recruiting pages need `recruiting`; Google Drive and OneDrive doc exports need `rd_docs`; research refreshes need `accounts_research`. Tell the user which part is off and carry on with the rest.

## Where to start

| The user says | Start at |
|---|---|
| "Fill the audit template for Northwind." | Step 1 |
| "Fill the pages waiting for your agent on Studio template 41." (or "on Kenso Studio template 41") | `studio_pages(operation="run-list", template_id=41)`, take the runs with `executor` `"agent"`, read each with `studio_pages(operation="run-get", run_id=77)` for its pages, then Step 4 |
| "They asked to see the work." / "Send each target a sample campaign." | "Sample campaign for a prospect" below |
| "Is anyone reading the page?" | Step 8 |

## Step 1 - Pick the template and open its fill guide

List the templates: `studio_templates(operation="list")` (filter with `template_type`). A run needs a published version; `studio_templates(operation="get", template_id=41)` shows it. With no template that fits, build one with the `studio-template` skill.

Read the template's files with `studio_templates(operation="pull", template_id=41)`, match its `studio.json` to a starter by slug and recipe steps, and open that starter's fill guide with `load_skill("studio-asset", reference="references/<file>")`:

| Starter | Page slug | Fill guide |
|---|---|---|
| `rd-doc`, sample outbound campaign doc | `outbound-campaign` | `rd-doc.md` |
| `rd-ken-native`, we built you a campaign | `campaign-preview` | `rd-ken-native.md` |
| `rd-your-product`, your product on their data | `what-we-found` | `rd-your-product.md` |
| `audit-rewrites`, website audit with rewrites | `site-notes` | `audit-rewrites.md` |
| `benchmark-report`, peer benchmark report | `peer-benchmark` | `benchmark-report.md` |
| `case-study`, built for you case study | `customer-story` | `case-study.md` |
| `event-invite`, dinner or webinar invite | `invite` | `event-invite.md` |
| `role-pitch`, role pitch for one candidate | `role` | `role-pitch.md` |
| `roles-for-you`, roles for you | `roles` | `roles-for-you.md` |

The workspace's own `studio.json` always wins over a guide: a copy may have changed slots or steps. For a template that matches no starter, build the same table yourself from `slots` (required, limits, fallback) and `recipe` (which step fills each slot, and from what). `studio_templates(operation="starters-list")` searches the Kenso template library, and `studio_templates(operation="starters-get", slug="deal-room")` reads one template's sections and recipe.

## Step 2 - Pick the accounts and check their data

Find the accounts with `accounts(operation="list", q="Northwind")`, `accounts(operation="list", stage="engaged")` or `accounts(operation="list", domain="northwind.com")`. A recruiting template runs on a campaign's leads instead (Step 3).

Then check what the fill guide says the fields read, before you spend anything:

- **Research.** Most starters read the account's dossier (`account.dossier.summary`, `why_now`): `accounts(operation="get", account_id=3101, expand="research")`. A refresh is `accounts(operation="research", account_id=3101)`: charged, so ask first.
- **The homepage** for starters that scrape it: the account needs a primary domain that loads without a login.
- **Datasets** for `benchmark-report` and `case-study`: `studio_templates(operation="datasets-list", template_id=41)`.
- **Template settings** such as the event details or a webhook endpoint: a template still holding a starter's example values is not ready to run.
- **Kenso Search** finds people only in the United States, the United Kingdom, Canada, Australia, Ireland and New Zealand.

## Step 3 - Choose who writes, estimate, run

| `executor` | Who writes the `prompt` and `grade` steps | Cost | Use it for |
|---|---|---|---|
| `"ken"` (default) | Kenso | its AI work, plus data steps | many accounts, unattended |
| `"agent"` | you, with your own model | no token charge for the steps you write; data steps at rate card; a `ken.copy` step still runs on Kenso and is charged | a few accounts, on your own subscription |

With `"ken"`, estimate first and show the user the number: `studio_pages(operation="run-estimate", template_id=41, account_count=25, executor="ken")` returns `credits` and a per-account `breakdown`. Run only after a yes:

`studio_pages(operation="run-create", template_id=41, account_ids=[3101, 3102], executor="ken")`

- One template has one page per account: a second run reuses it. A live or building page is left out with its reason in `skipped`.
- Refill existing pages with `asset_ids=[901, 902]`. A run takes at most 500 ids; a workspace fills 5,000 pages a day.
- A recruiting campaign builds one page per lead: `studio_pages(operation="run-create", template_id=41, campaign_id=55, contact_ids=[9001, 9002])`. The template must be the one pinned on that campaign.

## Step 4 - Fill with your own model (executor `"agent"`)

Create the run with `executor="agent"`; its pages wait in `draft`. Then open `load_skill("studio-asset", reference="references/studio-fill.md")` and fill one page at a time: `studio_pages(operation="prepare", asset_id=901)` runs the data steps and returns your instructions, you write the prompt slots from the inputs only, grade them yourself in a separate call, and `studio_pages(operation="submit", asset_id=901, data={...}, grade_results=[...], version_id=57)`. Report every grade verdict truthfully: a failed one sends the page to review.

**Brand kit.** A page takes its colors, fonts, logo and name (the template's `brand.*` values) from the workspace brand kit. Never hard-code a brand color or font in `data` or `customize` when the kit has one. Read it with `workspace_brand(operation="brand-kit-get")` (flag `brand_kit`). When it is empty, offer `workspace_brand(operation="brand-kit-suggest")` (reads the website, saves nothing) and save only what the user agrees to with `workspace_brand(operation="brand-kit-update", fill_empty_only=True, ...)`. A page follows the live kit until its first link goes out, then keeps that brand: a later kit change, refill or version update never restyles a page that was sent.

## Step 5 - Follow the run and gate each page

Follow the run with `studio_pages(operation="run-get", run_id=77)`: `state` (`queued`, `running`, `completed`, `failed`, `cancelled`), counts, and each page's state. A fill takes minutes: check back with gaps, not in a loop. List the results with `studio_pages(operation="list", template_id=41, state="ready,needs_review,failed")`.

Read each page with `studio_pages(operation="get", asset_id=901)`: `data`, `slotStatus` (`filled`, `fallback` or `failed` per slot) and `previewUrl` (a private preview that counts no view). A page passes only when:

1. Its `state` is `ready` and its latest grade passed.
2. Every slot the page shows is `filled`, except the ones its fill guide says may fall back.
3. Every number traces to its source (site, dataset, endpoint, search result), and the guide's own checks hold.
4. Confidentiality: no email address or phone number except the sender's own, no other client's names or data, no vendor or tool names, no "demo".
5. You read it once through `previewUrl`, on desktop and mobile.

A `needs_review` page failed a grade after its retries, holds data that broke a rule, or has a required slot left empty. You may approve it yourself once you have read it:

1. Read the page with `studio_pages(operation="get", asset_id=901)` and its `previewUrl`, and check it against the five points above. The grade that failed is the one thing you overrule, so judge that part yourself.
2. Fix what falls short with `studio_pages(operation="customize", asset_id=901, overrides={...})`, then read the page again. An edit alone leaves it in review.
3. Approve it with `studio_pages(operation="page-approve", asset_id=901, expected="<updatedAt from your last get>")`. It moves to `ready` and records you as the approver. The page's schema, data rules, link check and required slots still run: each problem comes back in `error.details` and the page stays in review. `409 concurrent_change` means it changed since you read it: read it again first.

Approve only what you would send under your own name. When the page reads wrong and you cannot fix it, refill it once (`studio_pages(operation="refill", asset_id=901)`, charged like a fill) or ask a person to review it on its Customize screen (https://app.ken.so/<workspace id>/studio/pages/901/customize).

## Step 6 - Create the links

`studio_pages(operation="create-link", asset_id=901, person_id=5521)` returns the person's link. Get person ids from `accounts(operation="stakeholders-list", account_id=3101)`. `shared=True` makes the shared link (`person.*` is null there); `contact_id=` links a lead of a campaign.

- The first link publishes the page, charges it at the rate card's price, sets it `live` and freezes its URL. More links are free; asking again for the same person returns the existing link.
- Change the `{page-slug}` part only before the first link: `studio_pages(operation="update", asset_id=901, page_slug="churn-plan")`.
- List a page's links with `studio_pages(operation="list-links", asset_id=901)`. A `publishedAt` of null is still publishing: create the same link again to retry.
- A doc page can also go out as a file in the member's Google Drive or OneDrive (flag `rd_docs`): `studio_pages(operation="create-doc-export", asset_id=901, provider="google_drive")`.

When a link is refused:

| Error | Do |
|---|---|
| 402 | not enough credits; nothing was created: tell the user |
| 409 `studio_no_host` | the workspace has no link host: set up link tracking on a sending domain, then retry |
| 409 `studio_page_not_ready` | not filled with no fallback, or in review: Step 5 |
| 409 `studio_page_retired` | `studio_pages(operation="republish", asset_id=901)` first (charged) |
| 429 | 2,000 link creates a day: wait until tomorrow |

## Step 7 - Use it in a touch

- **Accounts:** put the person's link in the next touch you draft for them (the `accounts` skill), or use "Use in next touch" on the account's Assets tab. Whether the touch then waits for a person is the `accounts` skill's rule, and it can be approved only once the page is ready.
- **Campaigns:** a step carries the merge tag `asset_link`, written in double curly braces, and Kenso builds each company's page one step ahead from the campaign's pinned template; slot fallbacks cover anything not filled yet. An email to a lead whose page is in review waits, and the other leads keep sending: approve the page (Step 5), fix it or refill it, and the email goes out in the campaign's normal schedule. Pinning is the `studio-template` skill.
- **Workflows:** a `studio.page@1` step fills the template for the run's account and returns the person's link as its `url`, for a later `send.email@1` step to carry; a page that needs review gets no link and fails the step. Its inputs and outputs are in the `workflows` skill's `references/definition-format.md`.

## Step 8 - Read engagement

`studio_pages(operation="engagement", asset_id=901)` has the views, who viewed, time per section, clicks and meetings. For a campaign's pages, `studio_pages(operation="asset-engagement-get", campaign_id=55)` sums them per company.

- Only `human` views are reads. `scanner` views are mail-security bots: never report scanner or pending views as reads.
- `attribution.meetings` counts meetings booked after a booking click or within 14 days of a human view.

## After it ships

- **Hand edits:** `studio_pages(operation="customize", asset_id=901, overrides={"headline": "Six people who should hear about Fernway first"})`. Overrides merge over the fill; a null value removes one. `studio_pages(operation="customize", asset_id=901, reset=True)` drops them all, with the page's own layout and Kenso-value overrides. A live page is republished with the edit.
- **Edit one page's layout** (its text, sections, styles or images, on this page only; the template and the other pages stay as they are):
  1. Read: `studio_pages(operation="get", asset_id=901, include_source=True)`. `data.source.template` is the page's `template.liquid`, `source.sections` its sections list, `source.token` the save token.
  2. Edit `source.template` as text. Change only what the ask needs, so the next template update merges cleanly.
  3. Save: `studio_pages(operation="customize", asset_id=901, layout={"template": "<the whole edited template>"}, expected="<source.token>")`. Add `"sections": [{"id": "hero", "label": "Hero"}]` when you add, remove or reorder `data-section` elements. Validation errors come back like a push's (`file:line` and the rule): fix and save again.
  4. A `409` with `concurrent_change` means the page was saved after your read: read it again and re-apply your edit to the new source. Never resend your old template.
  - **A new image:** `studio_pages(operation="create-upload-url", asset_id=901, path="assets/hero.png", content_type="image/png", size_bytes=48213)` returns `uploadId`, `url`, `headers` and `path`, the name the API gave the image (`assets/hero-1a2b3c4d5e6f.png`). PUT the bytes to `url` with exactly the returned `headers` within 15 minutes, then save as in step 3 with `layout={"template": "<the whole edited template>", "files": {"assets/hero-1a2b3c4d5e6f.png": {"uploadId": "<uploadId>"}}}`, where the template shows it as `<img src="{{ asset_url | append: '/hero-1a2b3c4d5e6f.png' }}" alt="">`. Use the returned `path`, not the one you asked for: any other key is `invalid_path`. `{"assets/hero-1a2b3c4d5e6f.png": null}` removes one.
  - **An image already on the web:** `"files": {"assets/hero.png": {"fromUrl": "https://..."}}` makes Kenso fetch it (png, jpg, gif, webp or avif, at most 5 MB, 20 a save). Write the template with the name you asked for (`<img src="{{ asset_url | append: '/hero.png' }}" alt="">`): the same save stores it under a new name and rewrites that reference, and the answer's `data.layout.renamed` maps each requested path to its stored one.
  - **Kenso values on this page only:** `ken_overrides={"account": {"name": "Fernway Health"}, "brand": {"colors": {"primary": "#0f766e"}}}` (account `name`, `domain`, `industry`, `size_band`; sender `name`, `first_name`, `last_name`, `title`; brand `logo_url`, `name`, `colors`, `fonts`). `logo_url` must be under `https://api.ken.so/media/`: the page blocks images from other hosts. A null value removes one. `person.*` stays per link.
  - **Back to the template:** `reset_layout=True` drops the page's layout, `reset_ken_overrides=True` its Kenso-value overrides.
- **Refill:** `studio_pages(operation="refill", asset_id=901)` reruns the recipe with Kenso's executor, charged like a fill. A live page keeps its links.
- **New template version:** `studio_pages(operation="update-version", asset_id=901)` moves one page to the latest published version and refills only what changed. Ask first: it is charged.
  - A page with its own layout stays on its version when the template publishes; this call merges the new version into it (`layoutMerge` `clean` or `identical`). The run merges again when it finishes, so read the page after it and check `layoutConflict`.
  - A `409` with `layout_conflict` lists the clashing lines and moved nothing: ask the user, then call again with `layout="keep"` (stay on this version; returns `{"kept": true}`, no run and no charge) or `layout="take"` (drop this page's layout and move to the new version, charged; its slot overrides stay). `studio_page_building` means a run is filling the page: wait for the run and read the page first.
- **Retired** pages (30 days after the account's last activity) come back with `republish`, which is charged.

## Sample campaign for a prospect

When a prospect asks to see the work, build them a real sample: their campaign, aimed at their buyers, never a campaign that sells your product. Open `references/sample-campaign-for-prospect.md` and follow it. In short:

1. Find the reply (`threads(operation="list", q="dana@acme.com")`) and check it is a real ask, not an out-of-office, a referral or a no.
2. Make the prospect an account and research their buyers from a real source. Stop when you cannot name them.
3. Fill the `rd-doc` (or `rd-ken-native`) template on that one account, as in Steps 3 to 5.
4. Gate the page: grade passed, every shown slot filled, every number real, no lead email addresses, no other client's data, no lead at the prospect itself.
5. Create their link and leave a draft reply on the thread. Nothing sends: a person reads and sends it. The reply never says "demo".

## Credits

| What | Cost |
|---|---|
| A page, on its first link (shared or person) | free on a plan with an AI limit; on a plan without one, charged at the rate card's price |
| More links on the same page | free |
| Republishing a retired page | free on a plan with an AI limit; on a plan without one, charged at the rate card's price |
| Kenso writing `prompt` and `grade` steps (executor `"ken"`, refill, update-version) | AI work: the plan's AI limit, or credits on a plan without one |
| Your own agent writing them (executor `"agent"`) | no token charge |
| A `ken.copy` step, on any path | AI work: the plan's AI limit, or credits on a plan without one |
| An `enrich.email` step (only when Kenso fills the page) | each email found on Kenso's key, at the rate card's price; an email Kenso already holds, or one found on the workspace's own key, is free |
| Data steps | rate card; today's (`bind`, Kenso Search, `chart.data`, `webhook`, `dataset`) cost nothing |
| Scraping (`scrape.page`) | charged for each page it reads, once per workspace, at the rate card's price; a saved copy the workspace already paid for is free |
| Previews, hosting, PDFs | free |

## What this skill cannot do yet

- No tool checks a page for leaked data or poached leads: you read the page's `data` yourself (Step 5).
- No tool sets a new workspace's plan, so a separate sample workspace needs a person to confirm it is on the Free plan.

## No Kenso account yet

These steps run on the Kenso MCP server, which signs in with a Kenso account. If the user has none, send them to https://app.ken.so/get-started to create one, then sign in when the agent asks.
