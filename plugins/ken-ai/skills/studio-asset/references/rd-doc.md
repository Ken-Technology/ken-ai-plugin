# Fill guide: `rd-doc`, Sample outbound campaign doc

Type `reverse_demo`, format `doc`: a web page that also downloads as a PDF. Page slug `outbound-campaign`. Sections: `cover`, `strategy`, `segments`, `funnel`, `leads`, `outreach`, `next_steps`. The ask is a booking button, "Book 30 minutes".

A free sample campaign built for one account: their strategy, four segments, a planning funnel, 8 to 10 real people from Kenso Search who would buy from them, and the first emails and LinkedIn notes to three of them. It sells the account's own product to the account's buyers, never anything to the account.

Read the workspace copy's own `studio.json` first: it may have changed slots or steps, and where it differs from this guide, the file wins.

## Before you run it

- **A domain the scraper can read.** `site` scrapes `https://<account domain>`, and `plan` requires it: no readable homepage, no plan, no leads, no emails, and the page shows `fallback.liquid`. Check the account has a primary domain that answers.
- **Research on the account.** `dossier` and `why_now` come from the account's latest research. The plan is sharper with one, but the page works from the site without it. Refreshing it needs the `accounts_research` flag and is charged, so ask first. A campaign page built for a lead's company has no dossier at all.
- **Buyers in Kenso Search's countries.** People search covers the United States, the United Kingdom, Canada, Australia, Ireland and New Zealand only. An account that sells elsewhere finds no one: the leads and emails fall back, any link already out shows the fallback page, and the page ends `needs_review`, so a first link is refused until the leads and emails have a value.
- **The sender's booking link.** Without one the button renders nothing.
- **The offer.** `offer` binds `knowledge.offer`, which does not exist, so the offer paragraph stays hidden. To show one, change the template so `plan` writes `offer` (the `studio-template` skill).

## What each field needs

Slots without a static fallback are covered by `fallback.liquid`.

| Slot | Required | Limits | Filled by | From |
|---|---|---|---|---|
| `site` | no | object | `site` (scrape) | their homepage, markdown, up to 12,000 characters. Never shown |
| `dossier`, `why_now` | no | 4,000 and 1,000 characters | binds | the research dossier. Never shown |
| `offer` | no | 300 | bind | falls back (see above) |
| `strategy` | yes | `intro`, `audience`, `offer`, `channels`, `goal`, each 40 to 900 characters | `plan` | the site, the dossier and why now. `intro` is the one bet; `audience` is who is in and who is out; `offer` is the low-effort next step the emails ask for; `channels` is Email 1 plus a LinkedIn connect on day 0, then email follow-ups; `goal` is what a good first two weeks look like |
| `segments` | yes | 2 to 4 items: `label` at most 28, `sub` at most 80, `value` a whole number, `tests` up to 4 `{name, hypothesis}` | `plan` | four cuts of their market. The first is the one sampled and the largest. The values are how many of the first 1,000 sends go to each and add up to 1,000. A test is `"<choice>: <A> vs <B>"` over a pain, offer, angle or ask, never a subject line |
| `segment_notes` | no | 600 | `plan` | why the first segment goes first |
| `funnel` | yes | 3 to 6 `{label, value}`, labels at most 28 | `plan` | five stages for 1,000 people: reached, opened or accepted, replied, positive replies, meetings. Planning numbers (35 to 55 percent opened, 3 to 7 replied, 1 to 3 positive, 0.5 to 1.5 meetings), not results. Static fallback: 1,000, 460, 48, 19, 9 |
| `funnel_notes` | no | 400 | `plan` | what would move the numbers |
| `search` | no | object | `plan` | Kenso Search people filters in camelCase for the first segment, aiming at a few thousand matches |
| `sampling_criteria` | no | 500 | `plan` | who is in the sample |
| `candidates` | no | up to 30 people | `leads` (Kenso Search) | people matching `search`, from any company. Never an email address or phone number |
| `leads` | yes | 3 to 10: `name`, `title`, `company`, `why` (140) required, `linkedin_url`, `website` | `copy` | the 8 to 10 candidates who best fit, best first, copied as given. Never a person outside `candidates`, never someone at the account itself |
| `emails` | yes | 1 to 3: `name`, `subject` (60), `body` (2 to 5 paragraphs of at most 420), `linkedin` (280) required; `ps` (240) optional | `copy` | Email 1 and a LinkedIn connect note for the first 3 leads |

The grade fails an email that breaks one of these:

- A subject of 2 to 4 words built on the fact the first line uses.
- "Hey <first name>," then a first line under 20 words that ties one fact about the lead's company, never their title or headline, to the problem the account solves. Never "I noticed", "I saw" or "I came across".
- One or two paragraphs on what the account does, in plain words, with only claims the site makes. A counter on the site that reads 0, 0% or 0+ did not load: it is never a fact.
- One soft yes-or-no ask, never a meeting or a number of minutes. No sign-off (the page adds the signature).
- A PS only when it adds something new for that lead, never repeated across leads.

## How it fills

1. `site` scrapes the homepage. `dossier`, `why_now` and `offer` bind.
2. `plan` (prompt, requires `site`) writes `strategy`, `segments`, `segment_notes`, `funnel`, `funnel_notes`, `search` and `sampling_criteria`.
3. `leads` (Kenso Search people, requires `search`, up to 30) fills `candidates`.
4. `copy` (prompt, requires `candidates`) writes `leads` and `emails`. With no candidates the page falls back instead of naming people the search never found.
5. `grade` judges `emails` (pass at 7.5, 2 retries) after its checks: banned "reverse demo", "demo", "I noticed", "I saw", "I came across", "caught my attention", "your headline", "your profile" and "why I am writing"; no dashes, prices, placeholders, "test" as a noun, "real" as emphasis or sign-off. It also fails any claim about the account that the site text does not support, and any fact about a lead their search record does not hold.

## Your own model (executor `"agent"`)

The loop is `references/studio-fill.md`. The first `prepare` runs the scrape and the binds and gives you `plan` and `grade`. Write `plan`'s seven keys from the site, the dossier and why now only, then prepare again with them: the platform runs the search and hands you `copy` with `candidates`. Write `leads` and `emails` from `candidates` and the site only, grade the emails in a separate call against the rubric and checks, and submit.

## Check before the first link

The gate in Step 5 of the `studio-asset` skill comes first: the page is `ready`, its latest grade passed, it holds no email address or phone number but the sender's own, no vendor or tool name and no "demo", and someone read it once, top to bottom, on desktop and mobile. `create-link` refuses a page in review. Then:

- `strategy`, `segments`, `funnel`, `leads` and `emails` are `filled`. Only `dossier`, `why_now` and `offer` may be empty.
- 8 to 10 leads, all from `candidates`, none at the account itself. Fewer than 30 candidates means a narrow search: say so.
- Every number in the emails appears on the account's site. The funnel is labeled as planning numbers, never as the account's results.

## When it goes wrong

| You see | Why | Do |
|---|---|---|
| Whole page on the fallback | the homepage could not be read, so `plan` skipped | check the domain; a site behind a login or a bot wall cannot be sampled |
| `leads` and `emails` on fallback, strategy filled | the search found no one | the buyers are outside the six countries people search covers (listed above), or the filters were too narrow: refill once, then tell the user which it is |
| `needs_review` with every slot filled | the emails failed the grade after 2 rewrites | read `data.emails` and the grade's reasons; refill, or have a person edit it on Customize |
| A lead who works at the account | the copy step picked a colleague | refill; never link a page that pitches the account its own staff |
