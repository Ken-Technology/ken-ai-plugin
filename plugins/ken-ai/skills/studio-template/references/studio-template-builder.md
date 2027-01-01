# Studio template builder

The reference for writing a Studio template bundle. A template is built once, and the platform fills a copy of it for each account: a Studio page on the workspace's own link host. `validate` checks the limits, keywords and rule ids below.

- The whole job (brief, preview, publish, versions) is the `studio-template` skill; its `references/studio.md` also covers runs, links and credits. Filling a page is the `studio-asset` skill, and filling one with your own model is its `references/studio-fill.md`.
- Every call takes `client_id` (the workspace id). A 404 on every Studio call means the workspace does not have Studio yet: stop and say so, and never retry it as a missing template.

The build loop:

1. Start from the Kenso template library: `studio_templates(operation="starters-list", q="deal room")`, read one with `studio_templates(operation="starters-get", slug="deal-room")`, then `studio_templates(operation="create", starter_slug="deal-room")`. Or start blank: `studio_templates(operation="create", name="Site notes", template_type="audit", template_format="page")`. The starters under "Type playbooks" are not in `starters-list`, and `starters-get` answers 404 for them: create from the slug, then pull.
2. Read the files: `studio_templates(operation="pull", template_id=41)`. Edit them in your own environment.
3. Check without storing: `studio_templates(operation="validate", template_id=41, text_files={"studio.json": "...", "template.liquid": "..."})`. It checks your files merged over the draft; `delete_missing=True` checks exactly what you sent. Fix by rule id until `errorCount` is 0, `manifest-json` and `liquid-parse` first: a file whose Liquid does not parse reports only parse and render errors, so more issues show up after.
4. Store: `studio_templates(operation="push", template_id=41, text_files={...}, message="Add funnel chart", expected="<bundleSha256 from your last pull, or version.bundleSha256 from your last push>")`.
5. Preview on 3 accounts with `studio_templates(operation="preview", ...)` in both modes: with `sample="samples/<name>.json"` for the filled layout, and without it for the fallback. Publish through the `studio-template` skill.

## The bundle

```
<slug>/
  studio.json        the manifest: what the template is, its data.* slots, the recipe that fills them, tracked sections
  template.liquid    the page, a full HTML document rendered per link with Kenso variables and the filled data
  fallback.liquid    optional: a page that reads only Kenso variables, for when the fill has nothing usable
  assets/            files the page loads from its own host: images, fonts, pdf, csv; folders allowed
  samples/           optional: <name>.json = {account, person, data} for preview; .json and .csv, no folders; never served
  README.md          optional notes for the next editor (a webhook contract, a CSV layout)
  brief.md           optional: the plan (who it is for, the one ask, sections, variables), shown in the builder
  ideas.md           optional: three ways to adapt the template, shown as idea cards next to brief.md
```

- Any other path is refused with 400 `invalid_path` and nothing is stored (`bundle-unknown-file`).
- Published `assets/` files are public: put nothing there that only some people should get.
- Name a sample after its account in lowercase letters, digits, `-` and `_` (`samples/acme.json`), never like a tool's config file (`package.json`).
- A sample `.json` is one JSON object with only the top-level keys `account`, `person`, `sender`, `brand`, `link`, `data`, `role` and `roles`. Anything else is refused (400 `content_mismatch`).

| Limit | Value |
|---|---|
| `template.liquid`, `fallback.liquid`, `studio.json` | 256 KB each |
| Any other file | 5 MB |
| Whole bundle | 20 MB |
| HTML start tags per file (or per HTML slot value) | 2000 |
| One push | 300 files, 20 `fromUrl` files, 20 MB |
| Paths | relative, `/`-separated, letters, digits, `.`, `_`, `-`; no `..`, no leading `/` |

Asset types: images (png, jpg, gif, webp, avif, ico, svg), fonts (woff, woff2, ttf, otf), pdf and csv. An SVG may not hold `<script>`, `<foreignObject>`, `on*=` attributes or `javascript:`. JavaScript and CSS files are not assets: write CSS inline in `<style>`.

`format` is one of three values:

- `page`: an HTML web page.
- `doc`: a document that reads top to bottom on the web and downloads as a PDF. It is still a full HTML document; no step renders Markdown. Add print CSS (for example `break-before: page` on each section).
- `email`: a cold email pinned to a sequence step, with its own rules (a `subject`, inline CSS, `{{unsubscribe_link}}`, fewer Liquid filters). Read the `studio-template` skill's `references/email.md` before writing one; the rest of this page is about pages and docs.

Pages and docs need `<meta name="viewport" content="width=device-width, initial-scale=1">` and a `</body>` (tracking is added right before it). Write mobile-first CSS: most people open these links on a phone.

## How files travel

- **Text files** (`studio.json`, `*.liquid`, SVG, `README.md`, samples) go inline: `studio_templates(operation="push", template_id=41, text_files={"studio.json": "{...}", "template.liquid": "<!doctype html>..."})`.
- **Binaries** take three steps:
  1. `studio_templates(operation="create-upload-url", template_id=41, path="assets/logo.png", content_type="image/png", size_bytes=18432)` returns `url`, `headers` and `uploadId`.
  2. PUT the bytes to `url` with exactly the returned `headers`, within 15 minutes.
  3. `studio_templates(operation="push", template_id=41, files={"assets/logo.png": {"uploadId": "<uploadId>"}})`.
- **A public file** the platform fetches for you (at most 5 MB, 10 seconds), the way to add a binary with no shell: `studio_templates(operation="push", template_id=41, files={"assets/hero.jpg": {"fromUrl": "https://example.com/hero.jpg"}})`.
- **In Liquid**, `{{ asset_url | append: '/hero.jpg' }}` serves `assets/hero.jpg`: `asset_url` already points at `assets/`. A relative `assets/hero.jpg` does not load.
- One push takes `files` and `text_files` together, each path once. Unlisted files stay in the draft; `delete_missing=True` makes the draft hold exactly the files you sent.
- `pull` reads the draft (else the latest published version): text inline, binaries as a `downloadUrl` valid for 15 minutes. `version` takes `"draft"`, `"latest"` or a version id.
- A push after the latest version is published starts the next draft. A push with validation errors is still stored; publish refuses it until they are gone.

## studio.json

| Field | Required | Value |
|---|---|---|
| `kenStudio` | yes | `"1"` (a string) |
| `name` | yes | Not blank. Shown in the library |
| `type` | yes | `reverse_demo`, `landing_page`, `audit`, `report`, `event`, `calculator`, `recruiting` or `other`. `recruiting` needs the workspace's `recruiting` flag |
| `format` | yes | `page`, `doc` or `email`, the same as the template's own format |
| `slug` | yes | `^[a-z0-9]+(-[a-z0-9]+)*$`, at most 60 characters. The `{page}` part of every link: `https://{host}/{account-slug}/{slug}` shared, `.../{slug}-for-{first-name}` per person |
| `slots` | yes | `{"type": "object", "properties": {...}, "required": [...]}` in the schema subset below. Describes `data.*` |
| `recipe` | yes | Ordered list of steps that fill `data.*` (see "Recipe steps") |
| `sections` | yes | `[{"id": "cover", "label": "Cover"}]`, one per `data-section` element in the template |
| `cta` | no | `{"primary": "booking", "label": "Book 30 minutes"}` (or `"form"`). Only describes the main ask: keep it in step with the button the template renders |

Any other top-level key is ignored with `manifest-unknown-key`.

An example, cut down from the `rd-doc` starter (a sample outbound campaign doc), with its `prompt` and `rubric` strings shortened:

```json
{
  "kenStudio": "1",
  "name": "Sample outbound campaign doc",
  "type": "reverse_demo",
  "format": "doc",
  "slug": "outbound-campaign",
  "slots": {
    "type": "object",
    "properties": {
      "site": {"type": "object"},
      "why_now": {"type": "string", "maxLength": 1000},
      "segments": {
        "type": "array", "minItems": 2, "maxItems": 4,
        "items": {
          "type": "object",
          "properties": {
            "label": {"type": "string", "minLength": 2, "maxLength": 28},
            "sub": {"type": "string", "maxLength": 80},
            "value": {"type": "integer"}
          },
          "required": ["label", "sub", "value"]
        }
      },
      "funnel": {
        "type": "array", "minItems": 3, "maxItems": 6,
        "items": {"type": "object", "properties": {"label": {"type": "string", "maxLength": 28}, "value": {"type": "integer"}}, "required": ["label", "value"]},
        "fallback": [
          {"label": "People reached", "value": 1000},
          {"label": "Replied", "value": 48},
          {"label": "Meetings booked", "value": 9}
        ]
      },
      "search": {"type": "object"},
      "candidates": {"type": "array", "maxItems": 30, "items": {"type": "object"}},
      "emails": {
        "type": "array", "minItems": 1, "maxItems": 3,
        "items": {
          "type": "object",
          "properties": {
            "name": {"type": "string", "maxLength": 80},
            "linkedin_url": {"type": "string", "format": "uri"},
            "subject": {"type": "string", "maxLength": 60},
            "body": {"type": "array", "minItems": 2, "maxItems": 5, "items": {"type": "string", "maxLength": 420}},
            "ps": {"type": "string", "maxLength": 240}
          },
          "required": ["name", "subject", "body"]
        }
      }
    },
    "required": ["segments", "funnel", "emails"]
  },
  "recipe": [
    {"id": "site", "kind": "tool", "tool": "scrape.page", "args": {"url": "https://{{ account.domain }}", "maxChars": 12000, "mode": "markdown"}, "to": "data.site"},
    {"id": "why_now", "kind": "bind", "from": "account.dossier.why_now", "to": "data.why_now"},
    {
      "id": "plan", "kind": "prompt", "model": "cheap",
      "requires": ["data.site"],
      "inputs": ["account.name", "account.domain", "account.industry", "data.site", "data.why_now"],
      "to": ["data.segments", "data.funnel", "data.search"],
      "prompt": "You are planning a sample outbound campaign for {{ account.name }} ({{ account.domain }}). ... Return JSON with these keys: segments, funnel, search. ..."
    },
    {"id": "leads", "kind": "tool", "tool": "ken_search.people", "requires": ["data.search"], "args": {"company": "any", "filters": "{{ data.search }}", "limit": 30}, "to": "data.candidates"},
    {
      "id": "copy", "kind": "prompt", "model": "cheap",
      "requires": ["data.candidates"],
      "inputs": ["account.name", "data.candidates", "data.segments", "data.site"],
      "to": ["data.emails"],
      "prompt": "Write the sample outreach for {{ account.name }}'s campaign. ... Write only to people in data.candidates ..."
    },
    {
      "id": "grade", "kind": "grade", "on": ["data.emails"], "retries": 2, "pass_score": 7.5,
      "checks": {"banned": ["demo", "I noticed"], "no_placeholders": true, "no_dashes": true, "skip": ["name", "linkedin_url"]},
      "rubric": "Grade each email the way its recipient reads it: subject, body, then PS. ..."
    }
  ],
  "sections": [
    {"id": "cover", "label": "Cover"},
    {"id": "segments", "label": "Segments"},
    {"id": "funnel", "label": "Funnel"},
    {"id": "outreach", "label": "Outreach"}
  ],
  "cta": {"primary": "booking", "label": "Book 30 minutes"}
}
```

- `site`, `why_now`, `search` and `candidates` are working slots: later steps read them and the page never shows them. Every `to` names a declared slot, so declare them too and leave them out of `required`.
- `required` holds the slots the page cannot do without. `funnel` has its own `fallback`; the others are covered because the bundle ships `fallback.liquid`.
- `maxLength` limits match the layout: 28 for chart labels (the chart kit's limit), 60 for subjects.
- `"{{ data.search }}"` passes the filters `plan` wrote on as an object. `copy` requires the search results, so with none the page falls back instead of naming people the search never found.

## Slot schema subset

`slots` is a subset of JSON Schema. It takes these keywords and nothing else:

- `type` on every node: `string`, `number`, `integer` (a whole number), `boolean`, `array` or `object`.
- Objects: `properties`, and `required` with names that exist in it. Arrays: `items` (one schema for every item), `minItems`, `maxItems`.
- Strings: `minLength` and `maxLength`, counted in characters (an emoji is one), and `format`, only `"uri"` (an absolute https URL).
- Any node: `enum`, a non-empty list of allowed values; `title` and `description`, notes for people and for the model that fills the slot.
- Any slot: `fallback` (below).

Another keyword (`pattern`, `oneOf`, `anyOf`, `$ref`, `additionalProperties`, `minimum`, `default`) fails `slot-schema-keyword`; a type like `date` or `null`, or another `format`, fails `slot-schema-invalid`. Use `enum` for a short list of values, a length limit for text, and the prompt of the step that fills the slot for the rest, such as a number range.

### Fallbacks

- Every required slot needs a `fallback`, unless the bundle ships `fallback.liquid` (`slot-fallback-missing`).
- A static fallback is plain JSON that matches the slot's own schema (`slot-fallback-invalid`).
- A Liquid fallback is a string with `{{ }}`, only on `string` slots. It reads only Kenso variables, never `data.*` (`slot-fallback-data-ref`), and uses no `{% render %}`. Example: `"host": {"type": "string", "minLength": 2, "maxLength": 80, "fallback": "{{ sender.name | default: 'Our team' }}"}`.
- An unfilled optional slot without a fallback is absent at render: wrap its markup in `{% if data.x %}`.
- Only a slot's own `fallback` renders. One on a property inside the slot, or on an array's `items`, never does: guard that field in the template.
- No fallback or link holds a stand-in: `example.com` and the other reserved domains get a `placeholder-address` warning, and "Not recorded" or "Not available" tells a buyer the page is broken. Leave the field out instead.

### When nothing was found

Some accounts have no domain, no pricing page or nothing worth quoting. Decide what the page shows then, in `fallback.liquid` or an `{% if %}`, and render it before you finish:

- The page claims only what it holds. A count ("three findings"), "we read your pricing page" and a heading over a list go inside the `{% if %}` of the data they speak about.
- `fallback.liquid` has two readers: one who opens the link while the page is being filled, and one whose page found nothing and never will. Write what is true for both: who is writing, what you look at on any site and why, and the one ask. Say nothing about this reader's own pages or notes: not that you read them, how many findings there are, that the notes are not written yet, or that they come later, by hand or in a message. A count reads as a count of theirs even when it is about websites in general ("Three lines that cost you calls"): name what you look at with no number. For the second reader nothing comes.
- The day a page was read comes from the tool: `{% if data.site.captured_at %}Read on {{ data.site.captured_at | date: '%-d %B %Y' }}{% endif %}`. A page read live has no `captured_at`, so the page then gives no date. No prompt step can know it, and `'now' | date` is the day the reader opens the page.

### What renders when

The same URL always serves the best version available, and upgrades in place when the fill finishes:

1. **Personalized**: the page is `ready` or `live` and every required slot is filled. `template.liquid` renders with the filled `data`.
2. **Partial**: some slots have no value, an empty string, or a value that broke a data rule. `template.liquid` renders with each of them replaced by its `fallback`.
3. **Fallback page**: the bundle ships `fallback.liquid` and no slot is filled yet, or a required slot has neither a value nor a fallback. `fallback.liquid` renders with empty `data`.
4. **Safety net**: when `template.liquid` throws, runs past the render limits, or its output still contains `{{` or `{%`, the page serves `fallback.liquid`. If that fails too, a plain page with the account name, the sender and a booking button.

Emails go out on schedule with the link, whatever is filled.

## Liquid

Pages render with LiquidJS 10; the validator allows only the tags below.

- **Tags**: `if`, `elsif`, `else`, `unless`, `case`, `when`, `for` (with `limit`, `offset`, `reversed`, `break`, `continue`), `tablerow`, `assign`, `capture`, `increment`, `decrement`, `cycle`, `echo`, `comment`, `raw`, and `render` for the kit snippets only. No `include`, `layout`, `block` or `{% liquid %}`. Nesting stays under 250 levels.
- **Filters**: strict. An unknown filter fails the whole render, so the reader gets the fallback, and `validate` does not report it. Use the standard ones: `default`, `escape`, `append`, `prepend`, `replace`, `remove`, `split`, `join`, `first`, `last`, `size`, `map`, `where`, `sort`, `uniq`, `slice`, `truncate`, `truncatewords`, `upcase`, `downcase`, `capitalize`, `strip`, `strip_html`, `newline_to_br`, `strip_newlines`, `url_encode`, `date`, `plus`, `minus`, `times`, `divided_by`, `modulo`, `round`, `floor`, `ceil`, `abs`, `at_least`, `at_most`, `json`, `raw`, and `js_string` (below).
- **Variables**: not strict. An unknown one renders empty, with the warning `liquid-unknown-variable`. Roots: `account`, `person`, `sender`, `brand`, `link`, `data`, `asset_url`, `role` and `roles` (recruiting pages), plus whatever the template assigns.
- **Defaults**: give every Kenso variable that can be null a `| default:` or an `{% if %}` guard.
- **Dates** render in UTC with the `en-US` locale. A `date` format holds at most 64 characters (`liquid-date-format`).
- **Limits**: 2 MB of output and 50,000 render steps per page. A step is a node, a loop iteration, a kit call or a filter; a filter costs one more per 100 characters of its input, and a `date` filter 100 more per `%` directive. Past either limit, the fallback serves.
- **Truthiness**: an empty string is truthy. `{% if data.x %}` still works for a top-level slot, because an empty one is replaced by its fallback or removed. Test nested strings with `{% if e.ps and e.ps != '' %}`.
- **Literal braces**: never print `{{` or `{%`, not even through `{% raw %}`: the page counts as a failed render.

Printing values safely (`liquid-output-context`):

- Every `{{ }}` output is HTML-escaped once; an explicit `| escape` is harmless.
- **HTML from a slot**: print the slot itself with `| raw` and nothing between, in an element's text: `<div>{{ data.summary_html | raw }}</div>`. Never inside an attribute or a `<title>`, `<textarea>`, `<script>` or `<style>`.
- **Prose with line breaks**: `{{ data.intro | escape | newline_to_br | strip_newlines | raw }}`. Without the `raw`, the reader sees `<br />` as text.
- `| raw` takes nothing else but `sender.signature_html`: never a capture, a decoded or reshaped value, a string or tag Liquid writes, or an `account`, `person` or `role` value.
- **In CSS or an Alpine directive** (`<style>`, a `style` attribute, `x-*`, `:attr`, `@event`), a value from `data`, `account`, `person`, `sender` or `role` passes only through a number filter (`{{ data.score | plus: 0 }}`) or, in a directive, as text through `| js_string` with no quotes around it (`x-data="{ name: {{ data.name | js_string }} }"`). `brand` values may go into CSS. No such value goes into an iframe's `srcdoc`.

Plain markup (`liquid-output-context`, `html-parse`):

- Write each tag name as plain HTML, never through Liquid. To choose between elements, put each whole element in its own `{% if %}` branch.
- Inside a start tag, put Liquid only in a quoted value, or as a block with a space before what it adds (`<input{% if on %} checked{% endif %}>`). Write an attribute such as `href` or `src` once and choose its value inside the quotes.
- Keep Liquid out of HTML comments and end tags (`<!-- {{ data.note }} -->`, `</{{ data.tag }}>`): hide template text with `{% comment %}...{% endcomment %}`.
- Close `<script>`, `<style>`, `<textarea>`, `<title>`, `<iframe>` and `<noscript>` with a plain end tag (never `</style/>` or `<iframe ... />`), and keep their end tag out of their values.
- Put styles before the first inline `<svg>` or `<math>`: after one, a `<` in a `<style>`, `<title>`, `<script>` or `<textarea>` fails. Or show the drawing as an `assets/` file with `<img>`.
- End each tag with `>` before the next one starts, write a `<` that is not a tag as `&lt;`, start tag names with an ASCII letter, and keep `<style>` and `<title>` out of a `<select>` and `<!--` out of a `<script>`.

Example:

```liquid
{%- assign font_head = brand.fonts.heading | default: 'Newsreader' -%}
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family={{ font_head | replace: ' ', '+' }}:wght@400;600;700&display=swap">
<style>.page{--accent:{{ brand.colors.primary | default: '#4f00d0' }};font-family:'{{ font_head | escape }}',system-ui,sans-serif}</style>

<p>Hi {{ person.first_name | default: 'there' }},</p>
<p>Prepared by {{ sender.name | default: 'our team' }}{% if sender.title %}, {{ sender.title }}{% endif %}.</p>
{%- if brand.logo_url %}<img src="{{ brand.logo_url | escape }}" alt="{{ brand.name | default: 'Logo' | escape }}">{%- endif %}

{%- for e in data.emails limit: 3 %}
<h3>{{ e.subject }}</h3>
{%- for line in e.body %}<p>{{ line | strip }}</p>{%- endfor %}
{%- if e.ps and e.ps != '' %}<p>{{ e.ps }}</p>{%- endif %}
{%- endfor %}

<div class="calc" x-data="{ reps: {{ data.reps | default: 6 | plus: 0 }} }"></div>
```

## Kenso variables

Supplied at render, never filled by the recipe. `fallback.liquid` and Liquid slot fallbacks see the same variables, with empty `data`.

| Variable | Fields | Notes |
|---|---|---|
| `account` | `name`, `domain`, `industry`, `size_band`, `employee_count`, `hq_location`, `linkedin_url`, `why_now`, `angle`, `fit_score`, `dossier.summary`, `dossier.why_now`, `dossier.angle`, `dossier.fit_score`, `logo_url`, `brand.colors.primary`, `brand.colors.secondary` | Any field can be null. `size_band` is `1-10`, `11-50`, `51-200`, `201-500`, `501-1000`, `1001-5000`, `5001-10000` or `10001+`. `dossier` also carries the keys of the latest research run. See below for the logo, colors, campaign pages and signals |
| `person` | `first_name`, `last_name`, `title`; on a recruiting page also `current_title`, `current_company`, `location`, `skills` (a list of strings), `experience_summary`, `linkedin_url` | Per-person links only. **Null on the shared link and during the fill**, so every use needs `\| default:`. A recruiting page is filled per candidate, so there `person` is set during its fill too |
| `sender` | `name`, `first_name`, `last_name`, `title`, `signature_html` | `title` is null today. The sender's email is never a variable |
| `brand` | `name`, `logo_url`, `icon_url`, `colors.primary`, `colors.accent`, `colors.secondary` (the same as `accent`), `fonts.heading`, `fonts.body` | From the workspace brand kit. What the kit does not set is null, and every color and font is while the `brand_kit` flag is off, so every use needs `\| default:` |
| `link` | `page_url`, `booking_url`, `refresh_url` | `page_url` is this page's URL. `booking_url` is the sender's booking link, or null |
| `asset_url` | | Base URL of `assets/`, no trailing slash |
| `role` | `title`, `company`, `location`, `remote_policy` (`onsite`, `hybrid`, `remote` or null), `pay_range` (text like "$150k-$180k a year", empty text when the role has no pay), `description` (at most 4000 characters), `highlights` (the must-haves, at most 10), `job_url`, `booking_url` | Recruiting pages only, during the fill and on the page. `booking_url` is null during the fill and equals `link.booking_url` on the page |
| `roles` | A list shaped like `role`: the campaign's primary role first, then its open extra roles, at most 4 | Recruiting pages only, during the fill and on the page |

- `account.logo_url` is the prospect's logo, on the one image host a page may load: show it inside `{% if account.logo_url %}`.
- `account.brand.colors.*` are the prospect's `#RRGGBB` colors, which most pages do not have. Pass one as a kit snippet's `color` (`color: account.brand.colors.primary` falls back to your brand color); in CSS it is refused.
- A page built for a campaign lead's company also has `account.description`, and an empty `account.dossier`.
- `account.signals` is read by the recipe and email templates (see `bind`). To show it on a page, bind it into a slot.

A template cannot print these three: only the recipe reads them (prompt text, `inputs`, tool `args`, bind `from`, grade `rubric`). To show one on the page, write it into a slot (a `bind` for one value) and print `data.<slot>`:

- **`defaults.<slot>`**: the slot's `fallback` as the page would render it. Use it in prompts for details the owner sets, such as an event's name, date and agenda. A Liquid fallback that needs a `{% %}` tag or a filter outside the recipe list has no key here, and the validator refuses a step that reads it. No step writes `defaults`. A template keeps reading `data.<slot>`, which shows the fallback when no step filled it.
- **`lead.custom.<key>`**: campaign pages for a company only. The custom variables of the company's earliest live lead in that campaign, as text. Only variables the campaign marks **Use as AI context** (`useAsAiContext`) appear. Keys are the campaign's variable keys in lowercase snake case (`ph_url`, not `PH URL`). A blank value, or any other kind of page, has no key, which reads like any missing value. `lead.custom` is the whole map; no other `lead.` path exists. A template does not see `lead`: `{{ lead.custom.ph_url }}` in `template.liquid` prints nothing, so bind the value into a slot to show it.
- **`knowledge`**: `knowledge.stable` holds the workspace-wide items (instructions, company files) and `knowledge.scoped` the account's files, signals and facts; each item has `citationId`, `kind`, `title` and `text`. There is no flat `knowledge.offer`: a bind to it falls back. With the `knowledge` flag off it is empty and its binds fall back.

## Kit snippets

Five snippets, called with `{% render 'ken/<name>', key: value, ... %}`. Values are quoted strings, numbers or variables. Your template's CSS can style what they render. `color` takes `#rgb` or `#rrggbb` and defaults to `brand.colors.primary`. They do not render in emails.

**`ken/cta`**: a link button.

```liquid
{% render 'ken/cta', label: 'Book 20 minutes', kind: 'booking' %}
{% render 'ken/cta', label: 'Read the full report', href: 'https://brightwave.example/report', id: 'report', variant: 'link' %}
```

| Arg | Meaning |
|---|---|
| `label` | Button text. Default "Book a time" (booking) or "Learn more" |
| `kind` | Only `'booking'`: the button goes to `link.booking_url` |
| `href` | Destination when `kind` is not set: https, mailto, tel, a relative path or `#` |
| `id` | Name for click tracking (`data-ken-cta`). Default `booking` or `primary` |
| `variant` | `'link'` drops the button styling |
| `color` | Else `#111827` |

Markup: `<a class="ken-cta" data-ken-cta="...">` with inline button styles (override them with `!important`, or use `variant: 'link'`). External links open in a new tab. On a live page it renders nothing without a safe destination, for example `kind: 'booking'` while the sender has no booking link; a preview keeps the button. When the page needs a visible ask either way, use `{% if link.booking_url %}` with an `{% else %}`.

**`ken/chart`**: an inline SVG chart, no JavaScript.

```liquid
{% render 'ken/chart', type: 'funnel', data: data.funnel, title: 'What 1,000 sends should turn into' %}
```

| Arg | Meaning |
|---|---|
| `type` | `'bar'` (default), `'funnel'`, `'line'` or `'pie'` |
| `data` | A list of `{label, value}`. Labels are cut to 28 characters, at most 50 points, negative values count as 0. Other item keys are ignored, so `data.segments` with `{label, sub, value}` works |
| `title` | The SVG `aria-label` and a `<figcaption>` |
| `color` | Else `#2563eb` |

Markup: `<figure class="ken-chart" data-ken-chart="bar"><svg ...></svg><figcaption>...</figcaption></figure>`. Empty data renders nothing, and so does a pie whose values add up to 0. `chart.data` (a recipe tool) shapes any list into `{label, value}`.

**`ken/booking`**: the sender's booking page inline.

```liquid
{% render 'ken/booking', height: 760 %}
```

Args: `title` (the iframe title, default "Book a time"), `height` (pixels, 320 to 1200, default 700), `color` (the fallback button). Markup: `<div class="ken-booking" data-ken-booking="embed"><iframe ...></iframe></div>` when `link.booking_url` is a Kenso booking link or on the booking frame list. Otherwise a `ken/cta` booking button, or nothing when there is no booking link (a preview shows a placeholder).

**`ken/form`**: a form that posts only to the platform. Each submission becomes a signal on the account.

```liquid
{% render 'ken/form', id: 'rsvp', fields: 'name*, email*, company, dietary', submit: 'Save my seat' %}
```

| Arg | Meaning |
|---|---|
| `id` | Form name, `[a-z0-9-]`. Default `form` |
| `fields` | Comma-separated field names; a trailing `*` makes a field required. Default `'name*, email*'`. Or a variable holding a list of `{name, label, type, required, options, placeholder}` |
| `submit`, `color` | Button text (default "Submit") and button color |
| `after` | `'calendar'`: after a submit, the scheduler shows under the thank-you line. Only in a workspace with the flag `form_to_calendar`; leave it out everywhere else |

- At most 12 fields. A field name is lowercase, starts with a letter, at most 40 characters. The type follows the name: `email`; `phone`, `tel` or `mobile` give tel; `website`, `url` or `site` give url; `message`, `note`, `notes`, `comment` or `question` give a textarea; anything else is text. A list item may set `type` to `text`, `email`, `tel`, `url`, `number`, `date`, `textarea`, `select` (needs `options`) or `checkbox`.
- Password, sign-in code, card and ID-number names never render.
- Markup: `<form class="ken-form">`, one `<label class="ken-form-field">` per field (a `<span>` with the label, then the `input`, `textarea` or `select`), `<label class="ken-form-field ken-form-check">` for checkboxes, and `<button class="ken-form-submit">` with inline styles.
- The kit styles only the button. Give the fields a look in your own CSS, or they show as the browser's bare boxes (`form-unstyled`): `.ken-form-field` and its `span`, then `.ken-form input, .ken-form textarea, .ken-form select` with a width, padding, a border and `font: inherit`. A rule for the page's other inputs (`.field input`) does not reach them.
- A preview shows the fields with the button disabled and "Preview: not saved". After a submit on a live page, the form is replaced by "Thanks, your response was sent."
- `after: 'calendar'` needs the workspace flag `form_to_calendar`. Without it the validator refuses the template (`liquid-render-arg`: "Showing the calendar after a form is not on for this workspace."), so write it only when the brief asks for the calendar after the form and that workspace has the flag. With it, the sent form shows its thank-you line and under it the scheduler `ken/booking` renders, for the page's Kenso booking link. Write `'calendar'` out, never a variable. On a page that also renders `ken/booking`, the sent form links to that scheduler ("Pick a time below") and no second one renders. A page with no Kenso booking link shows only the thank-you line.

**`ken/video`**: the lead's own video, from `person.video`.

```liquid
{% render 'ken/video', title: 'A 60-second walkthrough' %}
```

Args: `title` (the iframe title and poster alt text, default "Video"). Markup: a 16:9 `<div class="ken-video" data-ken-video="embed">` with the provider's player (Loom, YouTube, Vimeo, Wistia, Vidyard, HeyGen, Sendspark or Cloudflare Stream), else `data-ken-video="poster"` (the poster image linking to the watch page). A lead without a video gets nothing (a preview shows a placeholder).

## Tracked sections

- Put `data-section="<id>"` on exactly one element per section (usually a `<section>` or `<header>`).
- The ids in `template.liquid` equal `studio.json` `sections[].id`, both ways. Ids match `^[a-z0-9_-]+$`, and each section has a `label`. `fallback.liquid` may use only declared ids, not necessarily all.
- Time spent per section, CTA clicks (`data-ken-cta`) and form submits become engagement and signals on the account. Pick sections a seller would want to know were read: pricing, the leads table, the result.

## What HTML can do (CSP and allow-lists)

The Content Security Policy every page is served with, which the validator checks too:

| What | Allowed |
|---|---|
| Scripts | `https://cdn.jsdelivr.net/npm/chart.js@4` and files under `.../chart.js@4/`; files under `https://cdn.jsdelivr.net/npm/@alpinejs/csp@3/`; `https://cdn.jsdelivr.net/npm/motion@11` and files under `.../motion@11/` |
| Styles | Inline `<style>` and `https://fonts.googleapis.com` |
| Fonts | `https://fonts.gstatic.com`, or font files in `assets/` through `@font-face` with `asset_url` |
| Images (`img`, `srcset`, `poster`, icons, CSS `url()`) | `assets/` through `asset_url`, `data:` images, `https://api.ken.so/media/` |
| Booking frames | `calendly.com`, `cal.com`, `app.cal.com`, `meetings.hubspot.com`, `meetings-eu1.hubspot.com`, `*.chilipiper.com`, `savvycal.com` |
| Video frames | `www.loom.com`, `www.youtube.com`, `www.youtube-nocookie.com`, `player.vimeo.com`, `fast.wistia.net`, `play.vidyard.com`, `app.heygen.com`, `sendspark.com`, `www.sendspark.com`, `*.cloudflarestream.com`, `iframe.videodelivery.net` |
| `fetch` and XHR | The page's own host only: no third-party APIs, analytics or pixels. Studio tracks views itself |
| Forms | The page's own host only |

- **Scripts**: a template has no script of its own: no inline `<script>` and no `on*` handler attributes (`csp-inline-script`). A JSON data block (`application/ld+json`, `application/json`) is allowed. Use the kit for charts, forms, booking and CTAs, and CSS for animation: Chart.js and Motion need a script of the page's own to call them.
- **Alpine**: only the CSP build, loaded with `defer`: `https://cdn.jsdelivr.net/npm/@alpinejs/csp@3/dist/cdn.min.js`. Standard Alpine evaluates expressions with `new Function`, which the policy blocks, so it fails. Keep state in `x-data` object literals (`x-data="{ open: false }"`).
  - Directives run object and array literals, arithmetic, comparisons, ternaries, `!` and `&&`, assignments (`count = 0`, `count++`) and method calls on the component's data.
  - `Alpine.data` components, globals (`Math`, `window`, `document`, `parseInt`), arrow functions, template literals, spread, `x-html`, `eval` and `new Function` do not run.
  - Never bind an input's `type`, `name` or `autocomplete` (`:type`, `x-bind:type`): it fails `csp-input-type`.
- **Frames**: no `<object>`, `<embed>` or `<applet>`. For one fixed video on every page (a shared sales video), write a plain `<iframe>` from the video list. For Cloudflare Stream that is `https://customer-<code>.cloudflarestream.com/<uid>/iframe?defaultTextTrack=en`, which turns the English captions on.
- **Forms**: use `ken/form`: a form the template writes itself stores nothing. A page never asks for a password, a sign-in code, a card or an ID number, in a field (`csp-input-type`) or in its copy (`form-sign-in-copy`).

## Links

Every URL in the templates (`href`, `src`, `srcset`, `action`, `formaction`, `poster`, a literal `window.open`) and in filled data passes the link rules in the validation table: https (or mailto, tel, relative, `#`), a real domain, no `user@`, port, shortener or punycode, link text that names the real destination, and no scripted redirects. A URL that holds Liquid (`https://{{ account.domain }}/pricing`) is checked at push only up to the Liquid; the rest is checked on the filled data and at render.

At publish, at fill and on Customize, every external link host also gets a reputation check:

| Rule | Severity | Meaning and fix |
|---|---|---|
| `link-domain-blocked` | error | A malware-blocking DNS service blocks the domain. Remove the link |
| `link-domain-new` | error | The domain was registered less than 30 days ago. Remove it, unless it is one of the workspace's DNS-verified domains, which pass: a sending domain Kenso bought, an imported one moved to Kenso's nameservers, or its Ready hosting hostname. The email domain, the website and the account's domains are typed in, so they get the age rule too |
| `link-check-unavailable` | warning | The check could not run. Nothing to fix; publishing goes ahead |

Results are cached 24 hours per domain. Publishing is refused (409) while a link is flagged. Live pages are re-checked daily, and a page whose link host turns bad is taken down.

## Recipe steps

The recipe fills `data.*` for one account, in order. Every step is `{"id", "kind", ...fields, "to"}`.

- `id`: unique in the recipe. `to`: `"data.<slot>"` or a list of them; every slot is declared in `slots`.
- A step reads Kenso variables, `defaults.<slot>`, `lead.custom`, `knowledge.*` and any `data.<slot>` an earlier step fills. Put writers before readers.
- **Recipe text** (a `prompt`, a `rubric`, every string in a tool's `args` and a dataset's `where`) takes output tags only: `{{ account.name }}`, `{{ data.leads[0].name }}`, `{{ data.why_now | default: 'no news' }}`. Filters: `default`, `upcase`, `downcase`, `capitalize`, `strip`, `size`, `join`, `truncate`, `json`. A `{% %}` tag (`if`, `for`, `assign`) fails validation (`recipe-liquid-tag`), because the runner refuses it on every fill and every page would fall back. Put a condition in words instead ("skip the industry line when it is blank"); `template.liquid` and `fallback.liquid` keep the full tag set.
- **`requires`** (optional, every kind but `bind`): the `data.<slot>` paths the step cannot work without, each written by an earlier step, such as `["data.candidates"]`. When one is empty (null, blank text, an empty list or object) or its step failed, the step does not run: no model or tool call, no charge, it is recorded `skipped`, and its slots fall back. A step that requires those slots skips in turn. Put it on every prompt that writes from search or tool results, so a failed search never turns into invented people.
- `person` is null while the recipe runs (pages fill once per account; person fields bind per link). Read `person.*` in the template, not in the recipe. Recruiting pages are the exception: they fill once per candidate, so `person.*`, `role.*` and `roles` are set while the recipe runs, and a `prompt` reads them in `inputs`.

Credits:

- When the platform runs the recipe (executor `ken`), `prompt`, `grade` and `ken.copy` count toward the plan's AI limit, or cost credits on a plan without one. Each retry is AI work again: an answer that breaks its slot schema, or a failed grade.
- When your own agent fills the page (executor `agent`, the `studio-asset` skill's `references/studio-fill.md`), `prompt` and `grade` have no token charge; the platform still runs `ken.copy`, on the AI limit or for credits.
- `bind`, Kenso Search, `chart.data`, `webhook` and `dataset` are free.
- `scrape.page` is charged for each page it reads, once per workspace, at the rate card's price: a saved copy the workspace already paid for is free.
- `enrich.email` has its own rules below.

### bind

Copies one value into one slot. Fields: `from` (starts with `account.`, `person.`, `role.`, `knowledge.` or `defaults.`, or is `lead.custom` or `lead.custom.<key>`), `to` (one slot). When the source is missing or empty, the slot falls back.

`account.signals` is a list of `{type, title, date, source_url}`, newest first, at most 10. `date` is `YYYY-MM-DD`, and `source_url` is there only when the signal has a web address. On a campaign page the signals are those of the workspace's account at the company's domain. When the list can be empty, fall back to `account.dossier.why_now`.

### tool

Fields: `tool`, `args`, `to`. `ken.copy` also takes a step-level `model`. Args are recipe text. An arg that is exactly one output tag, like `"{{ data.search }}"`, passes the typed JSON value through instead of a string. The result is fitted to the target slot's schema, and the slot must have the type the tool returns: `object` for `scrape.page`, `array` for every other tool but `ken.copy` (`recipe-slot-type`).

| Tool | Args | Result |
|---|---|---|
| `ken_search.people` | `company`: `"account"` (default, the account's domain), a domain, or `"any"` to search across companies (needs at least one filter). `filters`: a camelCase Kenso Search people filter object (`currentTitles`, `seniorityLevels` from Entry, Individual, Senior, Manager, Director, VP, CLevel, Owner; `industries` as lowercase LinkedIn industries; `companyHeadcount {min, max}`; `countries`, where people exist only in United States, United Kingdom, Canada, Australia, Ireland and New Zealand, so any other country finds no one). `titles`, `seniorities`, `departments`, `locations`: lists that override those filters. `limit` 1 to 30, default 10 | People records (`name`, `title`, `company`, `website`, `linkedin_url`, ..., and `kenId`), never an email address or phone number. Each also carries `hasKenEmail` (true when Kenso holds a verified email for them) and `kenEmailStatus` (`verified`, `risky`, `catch_all` or `none`) |
| `ken_search.companies` | `filters`: a camelCase Kenso Search account filter object (`industries`, `employeesCount`, `raisedFundingRecently`, `newlyFounded`, ...), at least one. `hiringSurge` finds nobody at the moment: build no slot on it. `headcountGrew` finds who grew in May 2026, the newest month on file. Without `filters` it finds lookalikes of `company` (`"account"` default, or a domain). With the workspace's lookalikes flag on, `company` may also hold up to 100 seed domains separated by commas; with it off, you get the companies the seed's record lists as similar. `mode`: `filters` or `lookalikes`, inferred. `limit` 1 to 50, default 10 | Company records (`name`, `domain`, `industry`, `size`, ..., and `kenId`), never the account itself. `raisedFundingRecently` and `headcountGrew` are there when known, and a lookalike search with the flag on adds `lookalike {score, grade}` (score 0 to 100, grade 1 to 5, 5 the closest) |
| `ken_search.count` | `kind`: `companies` or `people`. `segments`: 1 to 8 `{label, filters}`, `label` at most 28 characters, `filters` as above (companies also take `employeesCount {min, max}` and `countries`). Every filter key must be known, and each segment must narrow the search | `[{label, value}]` in segment order, `value` the exact Kenso Search total, ready for `ken/chart`. Use it for market counts; never invent numbers. The step writes an array slot, and one failed segment fails it |
| `scrape.page` | `url` (default `https://{{ account.domain }}`; a bare host gets `https://`), `maxChars` 200 to 20,000 (default 12,000), `mode` `markdown` (default) or `metadata`, `fresh` `true` or `false` (default). Set `"fresh": true` on every page the template quotes or judges: it reads the site as it is now and takes a saved copy only when that copy is at most 30 days old or nothing else can be read. Without it a saved copy up to 18 months old answers first, which is enough to learn what a company does | `{url, source, title, description, markdown, captured_at, whole}`, emails and phone numbers removed. `captured_at` is there only on a saved copy: show its date instead of "today". `whole` is `true` only when the full page was read: without it, never write that the page lacks something. Kenso's own prompt steps are told both. An account with no domain falls back |
| `ken.copy` | `brief` (required: what to write, for whom, which facts), `kind` `email`, `headline` or `paragraph` (default), `tone`, `maxWords` (at most 400; default 120 for `email`, 14 for `headline`, 80 for `paragraph`) | A string, or a list of paragraphs when the slot is an array |
| `chart.data` | `from` (`"data.segments"` or `"{{ data.segments }}"`), `label` and `value` (item fields, default `label` and `value`, dotted paths work), `top` 1 to 50, `sort` `none` (default), `desc` or `asc` | `[{label, value}]` for `ken/chart`, labels cut to 28 characters |
| `enrich.email` | `people` (required): the person records an earlier step wrote, whole (`"{{ data.candidates }}"`) or as a path (`"data.candidates"`). Each needs a name (`name`, or `first_name` and `last_name`) and the company's domain (`domain` or `website`, which `ken_search.people` writes); `linkedin_url` and `company` help the match. At most 50 people: more fails the step | The same list in the same order, each record with `email_status` (`verified`, `risky`, `catch_all` or `none`) and, only when verified, `email`. A person without a name or a domain is `none`. The slot must be a list whose items declare `email` (and `email_status`), or declare no properties; otherwise the step fails. Only the first `maxItems` people are looked up |

```json
{"id": "market", "kind": "tool", "tool": "ken_search.count", "args": {"kind": "companies", "segments": [{"label": "Software 50-200", "filters": {"industries": ["software development"], "employeesCount": {"min": 50, "max": 200}}}, {"label": "Software 201-1000", "filters": {"industries": ["software development"], "employeesCount": {"min": 201, "max": 1000}}}]}, "to": "data.market"}
{"id": "contacts", "kind": "tool", "tool": "enrich.email", "args": {"people": "{{ data.candidates }}"}, "requires": ["data.candidates"], "to": "data.contacts"}
```

`enrich.email`:

- It takes the address Kenso already holds first, which is free. Then it asks Kenso's email finders, on Kenso's key or the workspace's own, and verifies each answer.
- Each email found on Kenso's key is charged once the page shows it, charged once per page and person, so a refill never charges the same person twice. An email Kenso already held, or one found on the workspace's own key, is free. When the platform fills the page, the run estimate counts the most each `enrich.email` step can charge per page.
- Its slot falls back, with nothing charged, when there are no credits left, past the member's monthly credit limit, and while your own agent prepares the page: it runs only when the platform fills it (a run, a refill, a campaign page).
- 50 people can take a few minutes. The step stops after 3 minutes, and the people it did not reach are `none`.

### prompt

A model writes one or more slots. Fields:

- `prompt`: recipe text.
- `inputs`: the paths the model reads.
- `to`: the slots it writes. The model answers JSON with exactly those slot names as keys, and each value is checked against its slot schema. A bad answer is retried with the reason.
- `model`: `cheap` (default) or an allow-listed model name. An unknown name fails validation (`recipe-model`), and the issue lists the valid names.

Repeat the slot limits in the prompt text ("label at most 28 characters"). Tell the model to use facts from its inputs only, and never invent news, numbers, customers or people.

### grade

A judge scores slots against a rubric. Fields: `rubric` (recipe text), `on` (slots an earlier step fills), `inputs` (what they are checked against, paths as in a prompt), `retries` (rewrites allowed, default 2, at most 5), `pass_score` (0 to 10, default 7), `model` (as in a prompt), `checks` (optional, below). The judge answers `{score, pass, reasons, fix}`. On a fail, the steps that wrote those slots run again with the judge's `fix`. Still failing after `retries`, the page is marked needs_review. A grade with none of its slots filled is skipped.

The judge reads the rubric, the `on` slots, the account's name, domain and industry, and what `inputs` names. Nothing else: name in `inputs` every `data.*` slot the rubric asks about, or the judge guesses, fails good copy and passes invented facts (`recipe-grade-source`). Each source is read again on every grade, so list only what the rubric needs. Over 40,000 characters the longest are cut.

`checks` are string rules the platform runs on the graded slots before the judge. A hit fails the grade with no model call and no charge, and the writers rerun with the rule and the phrase, counting against `retries`. Each check is off unless the step turns it on (`true` for a `no_*` check, field names for `quotes` and `numbers`):

| Check | Fails on |
|---|---|
| `banned` | each listed word or phrase (at most 100, each at most 80 characters) on word edges, with its -s, -es, -ed, -d or -ing forms: `demo` fails `demos`, not `demonstrate` |
| `no_placeholders` | `{{`, `{%`, `[[` or `${` left in the text, and `Your name` |
| `no_dashes` | em and en dashes and their entities; the simple hyphen `-` passes |
| `no_prices` | `$`, `€` or `£` before a number, or a number next to USD, EUR or GBP; `40%` passes |
| `no_test_noun` | "test" as a noun (`a quick test`, `test campaign`); the verb passes |
| `no_real_emphasis` | the word "real"; `real estate`, `real time` and `really` pass |
| `no_signoff` | a `body` field whose last paragraph is a sign-off (Best, Thanks, Cheers, ...) or a bare name |
| `quotes` | text in the named fields (`["before"]`) that is not word for word in one of the step's `inputs`. Case, spacing, punctuation and markdown do not count, a changed word does |
| `numbers` | a number in digits in the named fields (`["after"]`) that none of the step's `inputs` hold; "1,500", "1.5k" and "1500" are one number |

- Use `quotes` wherever copy quotes a source, and `numbers` where it may only repeat one's numbers, never where it may work one out. Both read only `inputs` that no prompt wrote, and need at least one. Leave the judge what needs reading.
- One check is always on: copy that names an event about the prospect (funding, a hire or new role, a launch, an award, an acquisition, an expansion, news) which none of the page's facts state fails the grade (`unsourced_claim`).
- The other checks read every string in the graded slots, nested ones included, except under the field names in `skip` (at most 50): values copied from search results that a rewrite cannot change.
- Keep `banned` to words no account or product name would hold: a name the copy must quote fails on every rewrite and sends the page to review.
- Any other key, or a value of the wrong type, fails validation (`recipe-grade-checks`), so a misspelled check never silently skips.
- Your own agent's fill (executor `agent`) gets `checks` with the grade instruction, and submit refuses copy that fails them, unless the agent reports that grade with `pass: false`, which sends the page to needs_review.

### webhook

Your own endpoint fills slots. Fields: `url` (absolute https), `headers` (optional, static strings), `to`, `timeout_s` (above 0, at most 30).

- The platform POSTs `{account, person, data, template: {id, versionId}, assetId}` (`person` is null at fill time).
- The answer is a JSON object whose top-level keys are the `to` slot names. Each value is checked against its slot schema; a missing or invalid slot falls back.
- Every call is signed Standard Webhooks style (`webhook-id`, `webhook-timestamp`, `webhook-signature`), so any Standard Webhooks or Svix library can verify it. Checking is up to you.
- Redirects are not followed. Timeouts, 408, 429 and 5xx are retried; other 4xx answers are final.

```json
{"id": "run", "kind": "webhook", "url": "https://api.your-product.example/ken/studio", "to": ["data.metric", "data.findings", "data.chart", "data.chart_title", "data.scope", "data.report_url"], "timeout_s": 20}
```

### dataset

Picks rows from a CSV uploaded to the template. Fields: `dataset` (its name), `where`, `limit` (default 10, at most 100 and the slot's `maxItems`), `to`.

- `where` is a list of `{column, op, value}`. `op` is `eq` (numbers as numbers, text case-insensitive), `in` (a list) or `between` (`[min, max]` or `{min, max}`, inclusive, numeric, a null bound is open).
- `value` is a literal, a variable path (`account.industry`, `data.segment`) or a `{{ }}` tag. A variable the account does not have matches no row.
- Rows become the items of an array slot (columns map to the item's properties by name and convert to their types), or the first match fills an object slot. No match: the slot falls back.
- Upload the CSV (header row first, at most 5 MB and 50,000 rows): `studio_templates(operation="create-upload-url", template_id=41, path="peers.csv", content_type="text/csv", size_bytes=48210)`, PUT the bytes to `url` with exactly the returned `headers`, within 15 minutes, then `studio_templates(operation="datasets-create", template_id=41, name="peers", upload_id="<uploadId>")`. List them with `studio_templates(operation="datasets-list", template_id=41)`.

```json
{"id": "peers", "kind": "dataset", "dataset": "peers", "where": [{"column": "industry", "op": "eq", "value": "account.industry"}, {"column": "size_band", "op": "eq", "value": "account.size_band"}], "limit": 12, "to": "data.benchmarks"}
```

## Filled data rules

Whatever fills `data.*` (the recipe, your agent through `submit`, a person's Customize edit) is checked against the slot schema and these rules. A value that breaks one fails that slot, and the slot shows its fallback. `validate` on the bundle does not run them, so check your samples by hand.

- No unresolved `{{`, `{%`, `[[` or `${` in any string (`data-unresolved`).
- Email addresses and phone numbers are allowed, so a page can list people with their contact details. Only `enrich.email` puts a verified address in the data; tell prompts never to write one.
- HTML values are formatting only (`data-active-content`): `p`, `br`, `hr`, `span`, `div`, inline text tags, headings, `blockquote`, `pre`, `code`, lists, tables, `a`, `img`, `picture`, `source`, `figure`. No scripts, styles, `style` attributes, forms, frames, media, SVG, `on*` handlers or Alpine attributes (`x-*`, `@*`, `:*`), and no malformed tags (`</1 ...>`, a `<` inside a tag). A value closes every tag, quote and comment it opens and ends only elements it started. It counts as HTML as soon as `<` is followed by a letter or `/`.
- Every URL and HTML string passes the link rules, and `img` sources pass the image rule.

To keep words out of generated copy, put them in a grade step's `checks.banned`.

## Validation: read the result and fix it

`validate` returns, and `push` returns as `validation`, `ok`, `errorCount`, `warningCount` and `issues`. Each issue has `file`, `line`, `column`, `rule`, `severity`, `message` and `fix`.

- `ok` is true when no issue is an error. Errors block publishing; warnings never do, but read them.
- For data issues, `file` is the data path (`data.leads[2].linkedin_url`) and `line` is empty.
- Publish answers 409 `invalid_state` while errors remain, with each detail naming `file:line` and the rule.

Follow the issue's own `fix`; this table adds what you need beyond it. Every rule is an error unless marked (warning).

| Rule | Fix |
|---|---|
| **Bundle** | |
| `bundle-missing-file`, `bundle-path`, `bundle-encoding`, `bundle-unknown-file`, `asset-type` | Follow "The bundle"; save text files as UTF-8. A push with an unknown file is refused until it moves under `assets/` or `samples/` or goes |
| `size-template`, `size-asset`, `size-bundle`, `size-elements` | Get under the limits table: move inline SVG and images into `assets/`, trim CSS, compress or resize files, loop over data instead of repeating markup |
| `asset-relative-url` (warning) | The file does not load as written, so fix it before you push: `{{ asset_url \| append: '/logo.png' }}`, with no `assets/` in the path, and a `<style>` element for a linked stylesheet |
| **studio.json** | |
| `manifest-json`, `manifest-shape`, `manifest-field-type`, `manifest-required`, `manifest-version`, `manifest-type`, `manifest-format`, `manifest-slug`, `manifest-unknown-key` (warning) | One object in strict JSON (double quotes, no comments, no trailing commas) that follows the studio.json table |
| `manifest-size` | At most 256 KB: shorten prompts, or move reference text into a dataset |
| `slot-schema-root`, `slot-schema-keyword`, `slot-schema-invalid` | Follow the schema subset: a supported `type` on every node, `required` names that exist, no min above its max |
| `slot-fallback-missing`, `slot-fallback-data-ref`, `slot-fallback-invalid` | Follow "Fallbacks". `fallback.liquid` reads no `data.*` either |
| `section-invalid`, `section-duplicate`, `section-mismatch` | Follow "Tracked sections" |
| **Recipe** | |
| `recipe-kind`, `recipe-tool`, `recipe-id-missing`, `recipe-id-duplicate`, `recipe-to`, `recipe-requires`, `recipe-grade-on`, `recipe-grade-checks`, `recipe-webhook-url`, `recipe-webhook-timeout`, `recipe-liquid-tag`, `recipe-model`, `recipe-slot-type` | Follow "Recipe steps" and the step's own section |
| `recipe-grade-source` (warning) | The rubric asks about a slot its judge never gets. Add the slot to the grade's `inputs` |
| `recipe-page-address` (warning when the host only looks like a name, or a tag names a variable Kenso does not have) | The step reads a made-up site, or no address at all. Write `https://{{ account.domain }}/pricing`: the account's site is `account.domain`, and there is no `account.website` |
| `recipe-page-field` (warning) | Declare a `scrape.page` slot as `{"type": "object"}` with no `properties`: the page's text is `data.<slot>.markdown` |
| `recipe-page-repeat` (warning) | Two steps read one page. Give the second its own address, or remove it and read the first step's slot |
| `placeholder-address` (an error only for a page a step reads) | Use the real address or a Kenso variable, or leave it out of the step, the fallback or the link |
| `recipe-field-missing` | Add the kind's required fields: bind `from`, `to`; tool `tool`, `to`; prompt `prompt`, `to`; grade `rubric`, `on`; webhook `url`, `to`; dataset `dataset`, `to` |
| `recipe-field-unknown` (warning) | Remove the field; for a tool step, tool arguments go inside `args` |
| `recipe-input`, `recipe-bind-from` | Read only what a step may read (`role` and `roles` only on a recruiting page). A `defaults.<slot>` needs a `fallback` that renders as recipe text; a `lead.custom.<key>` is lowercase snake case. Move the step that writes a `data.<slot>` earlier. A template reads `data.*` directly, no bind needed |
| `recipe-value` | Fix the value's shape: `args` an object, `inputs` strings, `headers` static strings, `where` entries `{column, op: eq/in/between, value}`, `limit` a whole number above 0, `retries` a whole number 0 or more, `pass_score` 0 to 10, a `ken_search.count` step a `kind` and 1 to 8 `{label, filters}` segments into an array slot |
| **Liquid** | |
| `liquid-parse` | Fix the Liquid at `file:line`: close every block, use only the supported tags, nest under 250 deep |
| `liquid-unknown-render`, `liquid-render-syntax` | `{% render 'ken/x', key: value %}`: a kit snippet's quoted name, values that are quoted strings, numbers or variables, no filter, no trailing comma. Write other markup inline |
| `liquid-render-arg` | Error: chart `type` outside `bar`, `funnel`, `line`, `pie`. Warning: drop an argument the snippet does not read; use `href` instead of a cta `kind` other than `booking` |
| `liquid-unknown-variable` (warning), `liquid-undeclared-slot` | Use a root variable or `assign` it first; declare the slot in `studio.json`, or fix the name |
| `liquid-private-slot` | No template reads a slot marked `"private": true`: print a public slot that a prompt step writes from it |
| `liquid-output-context` | Follow "Printing values safely" and "Plain markup": end the value with a number filter, use `\| js_string` in a directive, or move it into quoted attribute text or the element's text. Reading it as `['data']` or through a `group_by` or `where_exp` string counts too |
| `html-parse` | A browser would read an element differently from the checks: follow "Plain markup" |
| `liquid-date-format` | At most 64 characters; write other text outside the filter |
| **Content Security Policy** | |
| `csp-script-src`, `csp-style-src`, `csp-iframe-src`, `csp-img-src` | Load only from the table under "What HTML can do"; preload fonts only from `assets/` or `fonts.gstatic.com`. `csp-img-src` also applies to `img` and `srcset` in slot HTML |
| `csp-inline-script`, `csp-inline-handler-url` | Remove the inline `<script>`, the `on*` handler or the `javascript:` URL (also encoded or split); use a real link, the kit, CSS, or an Alpine directive |
| `csp-form-action` | Use `ken/form`; never post to another host |
| `csp-input-type` | Remove password inputs, `cc-*`, password or `one-time-code` autocomplete, and fields named like a password, a one-time or sign-in code or token (`otp`, `mfa`, `2fa`, `verification_code`, `login_code`, `sms_code`, `access_code`, `recovery_code`, `secret`), a card, a bank account or an ID number; plain `code` and `token` pass. Do not bind an input's `type`, `name` or `autocomplete` |
| `form-unstyled` (warning) | The page's CSS gives the fields of `ken/form` no border, background or padding. Style `.ken-form input, .ken-form textarea, .ken-form select` and `.ken-form-field` |
| `form-sign-in-copy` | A page with a form shows no sign-in or verification wording ("sign in", "log in", "verify your account", "verification code", "enter the code", "code we sent", "reset your password"), in any attribute or Liquid branch. Reword: "sign up", "register", "subscribe" and "contact us" pass. It also refuses, on such a page, markup or CSS it cannot read (letters written by CSS `content`, `popover`, `dialog`, MathML, `x-html`, unknown elements or properties): remove what the message names |
| **Links** | |
| `link-scheme` | Use `https:`, `mailto:`, `tel:`, a relative path or `#`; `data:` only for images; no `http:`. A schemeless link with `&`, `:` or a control character before its first `/`, `?` or `#` also fails |
| `link-ip-host`, `link-userinfo`, `link-port` | Link to a plain domain: no IP address, no `user@` before the host, no port |
| `link-shortener` | Link to the final destination, not a shortener (`bit.ly`, `tinyurl.com`, `t.co`, `lnkd.in`, `rebrand.ly`, `dub.sh` and the like) |
| `link-punycode` | Use the plain ASCII domain; `xn--` hosts pass only for the workspace's DNS-verified domains (see `link-domain-new` under Links) |
| `link-text-mismatch` | Make link text that looks like a domain or URL name the domain the link goes to, or use plain words |
| `nav-redirect` | Remove `<meta http-equiv="refresh">` and any `location` assignment, `location.assign` or `location.replace`; use a link or `ken/cta`; `window.open` only with a literal https URL |
| **Filled data** | |
| `data-type`, `data-length`, `data-items`, `data-enum`, `data-uri` | Fit the slot's schema (`integer` means a whole number; lengths count characters) |
| `data-required` | Fill the required property. A missing required slot is a warning when it has a fallback, an error when it has none |
| `data-unknown-slot` (warning) | Drop the key, or declare the slot; it is ignored |
| `data-unresolved`, `data-active-content` | Follow "Filled data rules" |
| `data-banned-phrase` | Rewrite without the phrase |

After a fill, each slot reports a status: `filled` (a value with no errors), `fallback` (no value, and it has a fallback or is optional) or `failed` (its value broke a rule, or it is required with no value and no fallback).

## Samples for local preview

`samples/<name>.json` holds `{account, person, data}` (the starters add `sender` and `brand` too), shaped like the Kenso variables. A recruiting sample also carries `role` and `roles` and sets `"account": null`, since a recruiting page has no company. A sample may add `"link": {"booking_url": "https://..."}`, a made-up booking address, so the preview shows the booking button. Ship at least three:

- a full sample (every slot filled),
- a **partial** sample (some slots missing, so fallbacks and `{% if %}` guards show),
- a **shared** sample (`"person": null`, the shared link, so every `person.*` default shows).

A partial sample, where only `why_now` is filled:

```json
{
  "account": { "name": "Quarry Health", "domain": "quarryhealth.example", "industry": "hospitals and health care", "size_band": "11-50",
    "dossier": { "summary": "Quarry Health sells patient intake software to physical therapy clinics.", "why_now": "Raised a seed round in July." } },
  "person": { "first_name": "Elena", "last_name": "Ruiz", "title": "Head of Growth" },
  "sender": { "name": "Maya Brennan", "title": null, "signature_html": null },
  "brand": { "name": null, "logo_url": null, "colors": null, "fonts": null },
  "data": { "why_now": "Raised a seed round in July." }
}
```

The hosted preview (step 5 of the build loop) is the main check. With `sample="samples/<name>.json"`, each account renders that sample's `data` with its own Kenso variables. Without it, an account with no page renders the fallback, and with no `account_ids` these samples render on their own when no recently touched account has a page (or there is none).

To check before a push, render `template.liquid` yourself with LiquidJS, set up as the page renderer is:

- `strictFilters: true`, `strictVariables: false`, `ownPropertyOnly: true`, and every output escaped unless it ends in `| raw`.
- The scope is one sample file: `{account, person, sender, brand, data}`, plus `role` and `roles` on a recruiting page.
- The kit snippets and `js_string` exist only inside Studio: register placeholder partials with those names and a stand-in filter.
- A local render does not apply fallbacks. For the partial sample, merge each missing slot's `fallback` into `data` first (render Liquid fallbacks over the sample's Kenso variables). When a required slot has no fallback and the bundle ships `fallback.liquid`, render that file instead.
- Open each result at 375 px and 1280 px wide.

## Type playbooks

One playbook per page type. Open the one that matches `type` with `load_skill("studio-template", reference="references/<file>")` before you write the slots and recipe. What each starter's fields need at fill time is in the `studio-asset` skill's references, one file per starter.

More templates of a type: `studio_templates(operation="starters-list", type="audit")`.

- `reverse-demo.md`: show an account what your product or service produces for them (starters `rd-doc`, `rd-ken-native`, `rd-your-product`).
- `audit.md`: review the account's site or setup and show fixes (starter `audit-rewrites`).
- `report.md`: put the account next to its peers from a dataset (starter `benchmark-report`).
- `landing-page.md`: a page built for one account, such as the closest customer story (starter `case-study`).
- `event.md`: a personal invite to a dinner or webinar with an RSVP form (starter `event-invite`).
- `calculator.md`: an interactive calculator prefilled with the account's numbers (`roi-calculator` in the library).
- `recruiting.md`: a page for one candidate about a role, or the open roles that fit them (starters `role-pitch`, `roles-for-you`). Needs the `recruiting` flag.
- `email.md`: the `email` format, for any type: a cold email pinned to a sequence step. No email template is in the Kenso template library yet, so start blank with `template_format="email"`. Needs the `studio_email` flag.
