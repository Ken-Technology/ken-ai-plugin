# Fill guide: `rd-your-product`, Your product, run on their data

Type `reverse_demo`, format `page`. Page slug `what-we-found`. Sections: `hero`, `findings`, `meaning`, `cta`. The ask is a booking button, "Book 20 minutes".

Your own product runs on the account's data and the page shows the result: one headline metric, up to six findings, a chart, the scope of the check, a link to a full report, and what it means for them. Your endpoint does the work through a `webhook` step; the platform only explains the result.

Read the workspace copy's own `studio.json` first: it has its own endpoint and may have renamed slots, and where it differs from this guide, the file wins.

## Before you run it

- **A live endpoint.** The `run` step's `url` must be your product's https endpoint, not the starter's `https://api.your-product.example/ken/studio`: a template still on the example URL fills nothing, and every page shows `fallback.liquid`. Building the endpoint is template work, the `studio-template` skill.
  Its `references/reverse-demo.md` and the starter's `README.md` (pull the template) have the request, the answer and the signature.
- **The account's domain**, since most products check a domain. The endpoint gets `account` with `name`, `domain`, `industry`, `size_band` and `dossier`; any field but `name` can be null.
- **The signing secret** stays with the endpoint. Never ask for it in the chat, paste it there or put it in the bundle.
  Kenso gives it to a person only, never to an agent: the person reads it with their own API key (`GET /v1/asset-templates/<template id>/webhook-secret`) and sets it on the endpoint.

## What each field needs

| Slot | Required | Limits | Filled by | From |
|---|---|---|---|---|
| `metric` | yes | `label` 2 to 48, `value` 1 to 12 (text), `unit` 12, `status` `good`, `fair` or `poor`, `context` 160 | `run` (your endpoint) | the main result |
| `findings` | yes | 1 to 6: `title` 3 to 80, `severity` `high`, `medium` or `low` required; `detail` 280, `where` 80 | `run` | what it found, most important first. The first `high` one shows as "Where I would start" |
| `chart` | no | 2 to 8 `{label (28), value (a number)}` | `run` | the breakdown; hidden when missing |
| `chart_title` | no | 60 | `run` | falls back to "What we measured on {domain}" |
| `scope` | no | 200 | `run` | what was checked and when |
| `report_url` | no | an https URL | `run` | an "Open the full report" link. No shortener, no IP host, no port, and a domain older than 30 days |
| `headline` | no | 10 to 90 | `explain` | the main result in plain words with the number from `metric`. Fallback: "What we found on {domain}" |
| `meaning` | no | 900 | `explain` | 2 or 3 short paragraphs on what the result means for this account, every number from the result. Has a fallback |

## How it fills

1. `run` POSTs the account to your endpoint and takes the slots in its `to` list from the JSON answer. A good answer is cached 24 hours per template version, account and step; a timeout, 5xx or dropped connection is retried twice; a 4xx is final.
2. `explain` (prompt, requires `metric` and `findings`) writes `headline` and `meaning` from your result and the account's dossier.
3. `check` (grade, requires `headline` and `meaning`, pass at 7, 1 retry) fails any number or claim that is not in your result.

When the endpoint fails, `explain` and `check` do not run and the page ends `needs_review`, so `create-link` refuses it until a refill succeeds.

## Your own model (executor `"agent"`)

The loop is `references/studio-fill.md`. `prepare` calls your endpoint (free) and gives you `explain` and `check`. Write `headline` and `meaning` from the result only, grade them in a separate call, and submit.

## Check before the first link

The gate in Step 5 of the `studio-asset` skill comes first: the page is `ready`, its latest grade passed, it holds no email address or phone number but the sender's own, no vendor or tool name and no "demo", and someone read it once, top to bottom, on desktop and mobile. `create-link` refuses a page in review. Then:

- `metric` and `findings` are `filled`. On the fallback the page tells the reader results are on their way: never approve or link it, refill it.
- Every number in `headline` and `meaning` appears in the result.
- `report_url`, when present, opens and belongs to your product.

## When it goes wrong

| You see | Why | Do |
|---|---|---|
| Every page on the fallback | the endpoint is the example URL, unreachable, or answered 4xx | fix the endpoint in the template (the `studio-template` skill), publish, refill |
| A slot `failed` | the answer broke its schema: a number sent as text, a label over its limit, an unknown `severity` | fix the endpoint's answer; the template's README lists every limit |
| The same old result after a fix | the 24-hour cache | publish a new template version to force fresh calls |
