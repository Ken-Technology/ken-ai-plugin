# Studio

Studio is Library > Studio in the app. You build a template once and the platform fills a copy of it for each account: a Studio page on the workspace's own link host, with one natural link per person (`https://{host}/{account-slug}/{page-slug}-for-{first-name}`), human-confirmed view tracking and account signals.

This guide is the loop from a brief to a link in a touch. Two guides go with it:

- For step 3, the bundle reference: `load_skill("studio-template", reference="references/studio-template-builder.md")`. It holds the bundle format, slot schema, Liquid, Kenso variables, kit snippets, CSP, recipe steps and every validation rule id. One playbook per template type sits next to it.
- For step 7, when you fill pages with your own model (executor `"agent"`), the fill guide: `load_skill("studio-asset", reference="references/studio-fill.md")`. The `studio-asset` skill also has one file per starter on where each field's data comes from.

Every call takes `client_id`, the workspace id. Send it on every call when the user can see more than one workspace.

Studio is in beta behind the `studio` flag. A 404 on every Studio call means this workspace does not have Studio yet: stop and tell the user.

## Where to start

Studio's "Build with your agent", "Edit with your agent" and "Fill with your agent" give the user one line to paste into you:

| The user's line starts with | Start at |
|---|---|
| "Build a new Studio template." | Step 1 |
| "Build Studio template 41." or "Edit Studio template 41." | `studio_templates(operation="get", template_id=41)` and `pull`, then Step 3. Ask what to change when the user has not said |
| "Fill the pages waiting for your agent on Studio template 41." | Step 7, the `"agent"` path |

Work through to the end of the user's ask without stopping between steps: a build ends with a pushed draft that validates and 3 previews (Step 5). Publish (Step 6) only when the user asked for it.

## Step 1 - Brief

Ask, or read from the conversation:

1. Who reads the page: role and kind of company.
2. What the reader should do after reading it: book a call, reply, save a seat, run the numbers.
3. Which accounts it runs on: named accounts in the app, a stage, or a campaign's companies.

Pick the type from the answers:

| `template_type` | Pick it when the page | Starter |
|---|---|---|
| `reverse_demo` | shows the account a campaign or result you already built for them | `rd-ken-native`, `rd-doc` (doc with PDF), `rd-your-product` (your own endpoint) |
| `audit` | lists what gets in a buyer's way on their own site, with fixes | `audit-rewrites` |
| `report` | puts the account next to its peers, from your data | `benchmark-report` |
| `landing_page` | retells your closest customer story for them | `case-study` |
| `event` | invites them to a dinner or webinar and saves the seat | `event-invite` |
| `calculator` | lets them run the numbers, then book | `roi-calculator` (in the library), see `calculator.md` |
| `recruiting` | pitches a role to one candidate, or shows them the open roles that fit; needs the `recruiting` flag (see "Recruiting pages") | `role-pitch`, `roles-for-you` |
| `other` | fits none of these | none, start blank |

`template_format` is `page` (web only) or `doc` (web plus a PDF download).

Done when you can say in one sentence who the page is for, what they do next, and which accounts it runs on.

## Step 2 - Start a template

Check what exists first: `studio_templates(operation="list", template_type="audit")`. Reuse a template that already fits.

To copy a starter from the table: `studio_templates(operation="create", starter_slug="audit-rewrites", name="Site notes")`. Except for `roi-calculator`, those starters are not in `starters-list`, and `starters-get` answers 404 for them: read their files after the copy.

The Kenso template library has more. Search it with `studio_templates(operation="starters-list", q="deal")` (filters `type`, `category`, `needs` and `featured`; `needs` says what a template cannot run without), read the closest one's sections and recipe with `studio_templates(operation="starters-get", slug="deal-room")`, and copy it with `starter_slug="deal-room"`.

A copied template's files become draft version 1. To start blank instead:

`studio_templates(operation="create", name="Pipeline teardown", template_type="audit", template_format="page")`

Then read the files: `studio_templates(operation="pull", template_id=41)`. Text files come back inline, binaries as a `downloadUrl` that works for 15 minutes. Write them into a working folder in your own environment. Keep the pull's `bundleSha256`: you send it as `expected` on your push.

## Step 3 - Build the bundle

Open the bundle reference with `load_skill("studio-template", reference="references/studio-template-builder.md")`, and the playbook for your type with `load_skill("studio-template", reference="references/<type>.md")` (`reverse-demo.md`, `audit.md`, `report.md`, `landing-page.md`, `event.md`, `calculator.md`, `recruiting.md`, `email.md`). Then edit the bundle in your working folder.

- Keep three samples in `samples/`: a full one, a shared one (`person` is null) and a partial one (some slots missing).
- Images, fonts and PDFs go in `assets/`. Reference them as `{{ asset_url | append: '/logo.png' }}`: a relative `assets/logo.png` does not load.
- With no shell or file access (Claude Desktop, claude.ai, ChatGPT), keep the bundle in the conversation and send every text file inline in `text_files`. Push a logo or image from a public URL with `files={"assets/logo.png": {"fromUrl": "https://example.com/logo.png"}}` (at most 5 MB).

### Brand kit

Style the page from the workspace brand kit: `brand.colors.primary`, `brand.colors.accent`, `brand.fonts.heading`, `brand.fonts.body`, `brand.logo_url` (the wide logo), `brand.icon_url` (the square logo) and `brand.name`.

- Any of them can be null (the kit does not set it, or the workspace's `brand_kit` flag is off). So assign each once at the top of `template.liquid` with a `| default:`, use the names below, and guard each logo with `{% if brand.logo_url %}`.

  ```liquid
  {%- assign brand_primary = brand.colors.primary | default: '#4f00d0' -%}
  {%- assign brand_accent = brand.colors.accent | default: brand_primary -%}
  {%- assign font_heading = brand.fonts.heading | default: 'Inter' -%}
  {%- assign font_body = brand.fonts.body | default: 'Inter' -%}
  ```

- Never hard-code a brand color or font the kit has.
- Read the kit with `workspace_brand(operation="brand-kit-get")`: `primaryColor` and `accentColor` (`#RRGGBB`), `headingFont` and `bodyFont` (Google Fonts families), `logoUrl`, `iconUrl` and `isEmpty`. It answers 404 while the `brand_kit` flag is off: build with the defaults and say the page uses them.
- When `isEmpty` is true, offer `workspace_brand(operation="brand-kit-suggest")`. It reads the workspace's website and saves nothing (10 a workspace an hour). Show the suggestion, and save only what the user agrees to: `workspace_brand(operation="brand-kit-update", primary_color="#4F00D0", heading_font="Space Grotesk", fill_empty_only=True)`. `fill_empty_only` keeps any field a person already set. Pass a suggested `logoUrl` as `logo_source_url`.

## Step 4 - Validate until it passes

Validate your files without storing them:

`studio_templates(operation="validate", template_id=41, text_files={"studio.json": "...", "template.liquid": "..."})`

The files are laid over the stored draft, as a push would. `delete_missing=True` validates exactly the files you send. With no files, validate checks the stored draft.

The result is `ok`, `errorCount`, `warningCount` and `issues`. Each issue has its place (`file` and `line`, or a data path such as `data.leads[2].linkedin_url`), the `rule` id, `severity` (`error` blocks publishing, `warning` never does), `message` and `fix`. Fix every error in one pass, using the rule table in the bundle reference, then validate again. Read each warning too: `liquid-unknown-variable` means something renders empty, and `asset-relative-url` means an image or file does not load.

Done when `ok` is true and you have read every warning. Then store the draft:

`studio_templates(operation="push", template_id=41, text_files={"studio.json": "...", "template.liquid": "..."}, message="Hero, shortlist and first emails", expected="<bundleSha256>")`

- Push returns the draft `version` and its `validation`. It stores the files even when they have errors; publish refuses them. When the latest version is already published, a push starts the next draft. Binary files (logos, fonts) go up through `create-upload-url`; the bundle reference shows how.
- `expected` is the `bundleSha256` from your pull without `version` (the draft); one from a `latest` or version-id pull works only while the template has no draft. Each push returns the next one in `version.bundleSha256`. Without `expected` the last write wins.
- A `409` with `concurrent_change` means a person or another agent saved the draft after your pull. Pull again, re-apply your change to the new files and push with the new `bundleSha256`. Never push your old copy over theirs.

## Step 5 - Preview on 3 accounts

Preview renders the stored draft on the workspace's own link host, so push first.

`studio_templates(operation="preview", template_id=41, account_ids=[3101, 3102, 3103])`

Pick 3 accounts from the brief with `accounts(operation="list", ...)`. Without `account_ids` it takes the 3 most recently touched accounts when one has a page on the template, else your `samples/`. A preview writes nothing, charges nothing, and takes up to a minute per account.

Preview in both modes before you call the build done:

- **Filled layout:** add `sample="samples/full.json"` to render that sample's `data` on each account with the account's own Kenso variables: how the page looks after the fill, before any page exists. Never push a throwaway draft with sample data baked in for this.
- **Fallback:** leave `sample` out. An account with no page on this template renders every slot on its `fallback`: what the reader sees before the fill. An account that already has a page renders its filled data.

Each entry in `previews` has:

| Field | What to do with it |
|---|---|
| `url` | the hosted page, signed for 24 hours. Give it to the user. When it is null, `reason` says why and the screenshots still come back: `no_workspace_host` (the workspace has no link host), `link_safety_flagged` (a blocked link) or `validation_failed` (a script, CSP or link error: fix what validate reports, push, preview again) |
| `screenshots.desktop`, `screenshots.mobile` | PNG URLs valid for 1 hour. Open both when your environment can show an image. Check that long names wrap, tables and charts fit, and the call to action is visible. With `reason` `screenshot_failed` they are missing and the `url` still works |
| `consoleErrors` | must be empty. A Liquid or script error shows here |

`linkIssues` lists links that block a publish (`link-domain-blocked`, `link-domain-new`). For a calculator or a form, add `interact` steps (`click`, `type`, `wait`) to drive the page, then read `interact.finalScreenshot`.

Fix what you see, then validate, push and preview again. A 429 means the workspace used its 200 previews for the day.

Done when the 3 previews in each mode have no console errors and no link issues, both screenshots look right, and you have given the user the 3 filled-layout preview URLs.

## Step 6 - Publish

`studio_templates(operation="publish", template_id=41)`

This publishes the draft (or `version_id=`). New pages use it, and pages that have no link yet move to it. Live pages (a link went out) stay where they are unless you pick them with `update_live`:

| `update_live` | What happens |
|---|---|
| `"none"` (default) | Live pages stay on their version. |
| `"all"` | Every live page is refilled on the new version, as a run (`updateRunId`). URLs and links stay. |
| `[812, 813]` | Only these live pages are refilled. |

Refilling live pages runs Kenso's executor: only the slots the new version added or changed are refilled, and their AI work counts toward the plan's AI limit, or costs credits on a plan without one. The page itself is not charged again. Ask the user before sending `"all"` or a list. One publish refills at most 500 live pages.

The response has `version`, `followedCount` (pages that moved with it), `liveCount` (live pages still on an older version), `updateRunId` and `skipped`: live pages whose own layout clashes with the new version (`layout_conflict`), which you settle one by one with `update-version` (Step 10).

Publish refuses with 409 `invalid_state`:

- Validation errors: each entry in the error details has `field` = `file:line` and `code` = the rule. Fix, push, validate, publish again.
- A flagged link (`link_safety_flagged`): each detail is a URL with its code (`link-domain-blocked`). Remove the link or point it at a domain you trust.
- `already_published`: push a change to start a new draft. `no_draft`: push a bundle first.

A workspace can publish 50 times a day (429 past that). A 503 means nothing changed: retry in a minute.

## Step 7 - Run on accounts

Find the account ids with `accounts(operation="list", q="Fernway")` (matches a name or domain) or `accounts(operation="list", stage="engaged")`.

Pick who writes the `prompt` and `grade` steps:

| `executor` | Who writes | Cost | Use it for |
|---|---|---|---|
| `"ken"` (default) | The platform's executor | its AI work, plus data steps | many accounts, unattended |
| `"agent"` | you, with your own model | no token charge for the steps you write; data steps still at rate card, and a `ken.copy` tool step still runs on the platform's model | a few accounts, on your own subscription |

When the user wants the fill to cost no tokens, build the template without `ken.copy`: write that copy in a `prompt` step, which your own model then writes.

With `"ken"`, always estimate first and show the user the number:

`studio_pages(operation="run-estimate", template_id=41, account_count=25, executor="ken")`

It returns `credits` and a per-account `breakdown` (`page_link`, `data_steps`, `model_tokens`). Run only after the user says yes:

`studio_pages(operation="run-create", template_id=41, account_ids=[3101, 3102], executor="ken")`

With `"agent"`, create the run the same way with `executor="agent"`, then open the fill guide and fill each page.

When the user asks you to "fill the pages waiting for your agent", the run already exists. Take the runs with `executor` `"agent"` from `studio_pages(operation="run-list", template_id=41)`, read each with `studio_pages(operation="run-get", run_id=77)` for its `assets`, then fill each page in `draft` with the fill guide.

A new run comes back with `assets` (`assetId`, `accountId`, `state` per page) and `skipped` (a page that is live or building, with the reason). One template has one page per account: a second run on the same account reuses its page. A run takes at most 500 ids.

Follow it with `studio_pages(operation="run-get", run_id=77)`: `state` (`queued`, `running`, `completed`, `failed`, `cancelled`), counts, and each page's state and steps. A fill takes minutes, so check back with gaps. List the results with `studio_pages(operation="list", template_id=41, state="ready,needs_review,failed")`.

A `needs_review` page had a grade fail after its retries, data that could not be validated, or a required slot with no value and no fallback of its own. Read it with `studio_pages(operation="get", asset_id=901)` (`data`, `slotStatus`), then refill it, or prepare and submit corrected data. A person can also review it on the page's Customize screen in Kenso, where Mark reviewed moves it to `ready`. An agent's `customize` edit leaves it in review.

## Step 8 - Create the link

`studio_pages(operation="create-link", asset_id=901, person_id=5521)` returns the person's link: `https://{host}/{account-slug}/{page-slug}-for-{first-name}`. Get person ids from the account's stakeholders: `accounts(operation="stakeholders-list", account_id=3101)`.

- `shared=True` makes the shared link, `https://{host}/{account-slug}/{page-slug}`, where `person.*` is null.
- `contact_id=` makes a link for a lead on a campaign page.

The first link publishes the page and is charged at the rate card's price. The page goes `live` and its URL freezes. More links on that page are free, and asking again for the same person returns the existing link. Say so before you create first links on many pages.

To change the `{page-slug}` part, do it before the first link: `studio_pages(operation="update", asset_id=901, page_slug="churn-plan")`.

A link whose `publishedAt` is null is still being published to the host: create the same link again to retry. The errors are under Troubleshooting.

A doc page (template format `doc`) can also go out as a file the prospect can comment on, when the workspace has the `rd_docs` flag. `studio_pages(operation="create-doc-export", asset_id=901, provider="google_drive")` (or `"onedrive"`) puts it in the calling member's own Google Drive or OneDrive and shares it by link. On a campaign page it also writes `rd_link` on that company's leads. If the account's admin blocks public sharing, you get the shared Studio link instead (`status: studio_page`). Read existing exports with `studio_pages(operation="list-doc-exports", asset_id=901)`.

## Step 9 - Use it in a touch

- **Accounts:** put the person's link in the next touch you draft for them, or use "Use in next touch" on the account's Assets tab in the app. That touch can be approved in Today only once the page is ready.
- **Campaigns:** a sequence step takes the merge tag `asset_link`, written in double curly braces. The platform builds the page one step ahead and the email always sends on schedule; slot fallbacks cover anything not filled yet. A step can use a template only when every required slot has a fallback or the bundle ships `fallback.liquid`.

Views, sections read, CTA clicks and form submissions show on the account in the app. For one page, read `studio_pages(operation="engagement", asset_id=901)`; for a campaign's pages, `studio_pages(operation="asset-engagement-get", campaign_id=55)` sums them per company.

- `views` has `human`, `scanner` and `pending` counts. Only human views are reads; scanners are mail-security bots that open links first.
- `people` lists each person or lead with a human view, with `likelyForwarded` when someone else opened their link.
- `attribution.meetings` counts meetings booked on the account after a booking CTA click or within 14 days of a human view.

## Recruiting pages

A recruiting page is for one candidate, not for an account. It needs the workspace's `recruiting` flag: without it, creating a `recruiting` template, blank or from a starter, answers 400 `validation_failed` with `feature_disabled`.

- **Who it belongs to.** One page per lead of a recruiting campaign (`contactId`), and a lead without a company still gets one. The link is `https://{host}/{first-last}/{page-slug}-{random}-for-{first-name}`, for example `https://go.acme.com/maya-chen/role-k7m2x9qd4t-for-maya`: the random part keeps the page from being opened by a name alone. When a lead is deleted, their page comes off the web within hours and answers as a missing page; when the lead is restored it comes back on the same link.
- **What it reads.** `person.*` is the candidate (their current title, company, skills and experience too), set while the page fills, so a `prompt` step can write from it. `role.*` is the campaign's role, and `roles` its primary role and open extra roles, primary first, at most 4. `account` is empty: never read it on a recruiting page. The bundle reference lists the fields.
- **Starters.** `role-pitch` pitches one role; `roles-for-you` shows the open roles that fit them. The `recruiting.md` playbook covers both.
- **How pages get made.** Pin the template on the recruiting campaign with `studio_pages(operation="asset-template-put", campaign_id=55, template_id=41)` and put the `asset_link` merge tag in a step. The platform builds each candidate's page one step ahead, in email steps and in LinkedIn messages and InMails alike.
- **Before the first send.** Run the template on the campaign's leads: `studio_pages(operation="run-create", template_id=41, campaign_id=55, contact_ids=[9001, 9002])`. Each page comes back with its `contactId`. Step 7's account runs do not apply.
- **A link by hand.** `studio_pages(operation="create-link", asset_id=901, contact_id=9001)`.
- **What counts.** A booking made from the page counts as a meeting with rule `page_booking` in `studio_pages(operation="engagement", asset_id=901)`. The candidate's views, CTA clicks and form submits show on their card in the role's pipeline.

## Step 10 - After it ships

- **Hand edits:** `studio_pages(operation="customize", asset_id=901, overrides={"headline": "Six people who should hear about Fernway first"})`. Overrides merge over the fill; a null value removes one. `studio_pages(operation="customize", asset_id=901, reset=True)` drops them all, with the page's own layout and Kenso-value overrides. A live page is republished with the edit. Errors: 400 `unknown_slot`, `link-domain-blocked`, or a value that breaks its slot schema.
- **Edit one page's layout** (its text, sections, styles or images, on this page only):
  1. Read: `studio_pages(operation="get", asset_id=901, include_source=True)`. `data.source.template` is the page's `template.liquid` (its own copy when `source.own` is true, else its version's), `source.sections` its sections list, `source.token` the save token.
  2. Edit `source.template` as text. Change only what the ask needs, so the next template update merges cleanly.
  3. Save: `studio_pages(operation="customize", asset_id=901, layout={"template": "<the whole edited template>"}, expected="<source.token>")`. Add `"sections": [{"id": "hero", "label": "Hero"}]` to `layout` when you add, remove or reorder `data-section` elements. Validation errors come back like a push's (`file:line` and the rule): fix and save again.
  4. A `409` with `concurrent_change` means the page was saved after your read: read it again and re-apply your edit to the new source. Never resend your old template.
  - A new image: `studio_pages(operation="create-upload-url", asset_id=901, path="assets/hero.png", content_type="image/png", size_bytes=48213)` returns `uploadId`, `url`, `headers` and `path`, the name the image got (`assets/hero-1a2b3c4d5e6f.png`). PUT the bytes to `url` with exactly the returned `headers`. Then save with `layout={"template": "<the edited template>", "files": {"assets/hero-1a2b3c4d5e6f.png": {"uploadId": "<uploadId>"}}}`, where the template shows it as `<img src="{{ asset_url | append: '/hero-1a2b3c4d5e6f.png' }}" alt="">`. Use the returned `path`, not the one you asked for: any other key for an upload is `invalid_path`. A null value removes an image. With no shell, `{"assets/hero.png": {"fromUrl": "https://example.com/hero.png"}}` fetches a public one, and the template shows it under the name you gave (`/hero.png`).
  - Kenso values on this page only: `ken_overrides={"account": {"name": "Fernway Health"}, "brand": {"colors": {"primary": "#0f766e"}}}` (account `name`, `domain`, `industry`, `size_band`; sender `name`, `first_name`, `last_name`, `title`; brand `logo_url`, `name`, `colors`, `fonts`). A null value removes one; a null group (`{"brand": null}`) drops that group. `person.*` stays per link.
  - Back to the template: `reset_layout=True` drops the page's layout, `reset_ken_overrides=True` its Kenso-value overrides.
  - A page with its own layout stays on its version when the template publishes. `studio_pages(operation="update-version", asset_id=901)` merges the new version into it. A `409` with `layout_conflict` lists the clashing lines and moved nothing. Ask the user, then call again with `layout="keep"` (stay on this version; returns `{"kept": true}`) or `layout="take"` (drop this page's layout for the new version; its slot overrides stay).
- **Refill:** `studio_pages(operation="refill", asset_id=901)` reruns the recipe with Kenso's executor on the page's pinned version, charged like a fill. A live page stays live and keeps its links. A page that follows the latest version and is not live or retired refills on the latest published version, so a filled page a publish left behind catches up.
- **Republish a retired page:** `studio_pages(operation="republish", asset_id=901)` brings back the same URLs, and is charged.
- **Change the template:** pull, edit, validate, push, then publish with the `update_live` you want.
- **Delete:** only when the user asks. `studio_templates(operation="delete", template_id=41)` fails while pages are live; `force=True` retires them first, so ask before sending it.

## Credits

| What | Cost |
|---|---|
| A Studio page, on its first link (shared or person) | free on a plan with an AI limit; on a plan without one, charged at the rate card's price |
| More person links on the same page | free |
| Republishing a retired page | free on a plan with an AI limit; on a plan without one, charged at the rate card's price |
| The platform writing the `prompt` and `grade` steps (executor `"ken"`, refill, `update_live`) | AI work: the plan's AI limit, or credits on a plan without one |
| Your own agent writing the `prompt` and `grade` steps over MCP (executor `"agent"`) | no token charge |
| A `ken.copy` tool step, on any path | AI work: the plan's AI limit, or credits on a plan without one |
| Data steps the platform runs | the rate card's prices (`billing(operation="credit-rate-card-get")`). Today's data steps (`bind`, Kenso Search, `chart.data`) cost nothing |
| Scraping (`scrape.page`) | charged for each page it reads, once per workspace, at the rate card's price; a saved copy the workspace already paid for is free |
| Emails (`enrich.email`) | charged for each email found on Kenso's key; one Kenso already held, or found on the workspace's own key, is free |
| `webhook` and `dataset` steps, PDF, hosting, previews | free |

## Who did what

Every write you make is recorded as the connected user through your client, for example "Maya via Claude Code".

- A version you push has `builtBy: "customer_agent"` and your client's name as `agentClient`, in `studio_templates(operation="list-versions", template_id=41)` and in Settings > API & MCP.
- A script that sends HTTP requests to the MCP endpoint itself sends the header `X-Ken-Mcp-Client` with your client's name on every request, for example `X-Ken-Mcp-Client: cursor`. Without it, the write is recorded under the API key's name.

## Page states

- `draft`: created, not filled yet. Agent runs leave pages here until you submit.
- `building`: the platform's executor is filling it.
- `ready`: filled; every required slot has a value or a fallback.
- `needs_review`: a grade failed after its retries, the data could not be validated, or a required slot stayed empty. `create-link` refuses it a first link. A campaign's email or LinkedIn step to a lead on this page waits until someone approves it, saves it in Customize, or a refill passes; the other leads keep sending. The campaign says how many leads wait: `studio_pages(operation="asset-template-get", campaign_id=55)` has `leadsWaitingForReview`, and `studio_pages(operation="list", campaign_id=55, holds_sends=true)` lists their pages.
- `failed`: a required slot has no value and no fallback.
- `live`: a link went out. The URL is frozen.
- `retired`: 30 days after the last activity on its account (a touch sent, a reply, a human view). Its link shows "This page has expired" with a "Request a fresh copy" button.

## Troubleshooting

| Symptom | Meaning | Do |
|---|---|---|
| 404 on one id | another workspace's id, or deleted | check `client_id` and the id |
| 402 | not enough credits; nothing was created | tell the user to add credits |
| 409 `studio_template_not_published` or `studio_version_not_published` | runs need a published version | publish first |
| 409 `studio_nothing_to_run` | every page is live or building | refill live pages, or publish with `update_live` |
| 409 `studio_page_building` | a fill is running | wait; follow it with `run-get` |
| 409 `studio_no_host` on a link | the workspace has no link host of its own | set up link tracking on a sending domain in the app, then retry |
| 409 `studio_page_not_ready` on a link | not filled and the template has no fallback, or the page needs review | wait for the fill, refill, or prepare and submit |
| 409 `studio_page_retired` on a link | the page retired | republish it first (charged) |
| 409 `studio_slug_frozen` | the page already has a link | keep the slug |
| 409 `studio_page_invalid_state` on prepare or submit | the page is building or retired | wait, or republish |
| 409 `studio_version_changed` on submit | the page moved to another template version after your prepare; nothing was saved | prepare again and submit with its `versionId` |
| 429 `quota_exceeded` | daily limit per workspace: 50 publishes, 2,000 link creates, 5,000 run pages | wait until tomorrow; do not retry in a loop |
| 503 | the page host, the link check, the Kenso template library or fills were unavailable; nothing changed | retry in a minute |
