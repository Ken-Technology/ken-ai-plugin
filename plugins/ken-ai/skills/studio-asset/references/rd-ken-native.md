# Fill guide: `rd-ken-native`, We built you a campaign

Type `reverse_demo`, format `page`. Page slug `campaign-preview`. Sections: `hero`, `audience`, `people`, `emails`, `cta`. The ask is a booking button, "Book 20 minutes".

A one-page campaign preview for an account: who they should email first, six real people from Kenso Search, and the first emails to two or three of them. Lighter than `rd-doc`: no strategy, segments, funnel or PDF. It sells the account's own product to the account's buyers, never anything to the account.

Read the workspace copy's own `studio.json` first: it may have changed slots or steps, and where it differs from this guide, the file wins.

## Before you run it

- **Research on the account.** This starter reads no website. All it knows is the account's dossier, why now, `industry` and `size_band`. With no dossier the targeting is a guess from industry and size: refresh the research first (flag `accounts_research`, charged, so ask), or pick `rd-doc`, which reads the site. A campaign page built for a lead's company has no dossier.
- **Buyers in Kenso Search's countries**: the United States, the United Kingdom, Canada, Australia, Ireland and New Zealand.
- **The sender's booking link** for the button.

## What each field needs

| Slot | Required | Limits | Filled by | From |
|---|---|---|---|---|
| `dossier`, `why_now` | no | 4,000 and 1,000 characters | binds | the research dossier |
| `search` | no | object | `target` | Kenso Search people filters in camelCase: the 3 to 6 roles that own the problem, aiming at a few thousand matches |
| `brief` | no | 400 | `target` | one sentence for the copy step: what the account sells, who buys it, and the one fact the first email leans on |
| `audience` | no | `summary` 40 to 480 (required inside), `chips` up to 8 | `target` | who we go after, why they feel the problem, who we left out; chips say the filters in plain words, at most 36 characters each |
| `people` | no | up to 12 | `find` (Kenso Search) | buyers matching `search`, from any company |
| `draft` | no | 1,500 | `write` (`ken.copy`) | the core of the first email: what the account does for them, one proof point from the brief, one soft ask. No greeting, no first line, no signature |
| `headline` | no | 10 to 80 | `pick` | what is on the page, plainly. Fallback: "We built {account} a campaign" |
| `intro` | no | 420 | `pick` | 2 or 3 sentences from the sender: who you looked for, what is below, and what they would change. Uses why now when there is one. Has a fallback |
| `shortlist` | yes | 3 to 6: `name`, `title`, `company`, `why` (120) required, `linkedin_url` | `pick` | the 6 people in `people` who best fit the audience, copied as given |
| `emails` | yes | 1 to 3: `name`, `subject` (2 to 60), `body` (2 to 5 paragraphs) required; `title`, `company`, `linkedin_url`, `ps` (240) optional | `pick` | the first email to the top 2 or 3 on the shortlist: "Hi <first name>,", a first line under 20 words with one fact about their role or company from `people`, then the paragraphs of `draft`. Subject under 6 words, built on that fact |

## How it fills

1. `dossier` and `why_now` bind.
2. `target` (prompt) writes `search`, `brief` and `audience`.
3. `find` (Kenso Search people, requires `search`, 12) fills `people`.
4. `write` (the `ken.copy` tool, requires `brief` and `audience`) writes `draft`. The platform runs it on every path, so it is charged even when your own agent fills the page. For a token-free fill, edit the template so a `prompt` step writes `draft` instead.
5. `pick` (prompt, requires `people` and `draft`) writes `headline`, `intro`, `shortlist` and `emails`.
6. `grade` judges `emails` (pass at 7.5, 1 retry). Automatic fails: a dash, "reverse demo" or "demo", an email address, phone number or price, a subject of 6 words or more, or a first line that opens with "I noticed", "I saw" or "I came across".

## Your own model (executor `"agent"`)

`references/studio-fill.md` has the loop and a worked example of exactly this starter. The first `prepare` runs the two binds and gives you `target` and `grade`. Write `search`, `brief` and `audience`, then prepare again with them: the platform runs the search and the copy step and gives you `pick` with `people` and `draft`. Write its four slots, grade the emails in a separate call, and submit.

## Check before the first link

The gate in Step 5 of the `studio-asset` skill comes first: the page is `ready`, its latest grade passed, it holds no email address or phone number but the sender's own, no vendor or tool name and no "demo", and someone read it once, top to bottom, on desktop and mobile. `create-link` refuses a page in review. Then:

- `shortlist` and `emails` are `filled`. `headline` and `intro` may show their fallbacks; read them and say so.
- Every person on the shortlist came from `people`; none works at the account.
- No price anywhere.

## When it goes wrong

| You see | Why | Do |
|---|---|---|
| `shortlist` and `emails` on fallback | the search found no one, or `target` had nothing to go on | check the dossier and the account's market; refill once, then tell the user |
| Generic targeting | no dossier on the account | refresh the research (ask first), then refill |
| `needs_review` with both filled | the emails failed the grade after the retry | read the reasons; refill, or a person edits it on Customize |
