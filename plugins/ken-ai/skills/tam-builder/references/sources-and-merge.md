# TAM builder: sources, splitting and merging

How to pull a market from several sources so the list is close to complete, and how to merge it into one row per company.

## What to expect

On one worldwide agency market of about 16,000 fits:

- The company-search keyword grid found 48% of the fits first, Search in its six countries 23%, lookalikes 16%, and directories, web lists and people first about 4-5% each. Plan at least three sources.
- People first catches freelancers and one-person shops whose company page is thin or missing.
- Company sites (home, about and team pages) named a founder on about 30% of the sites that could be read, and most of those gave a verified email. About a quarter did not answer.
- Only 46% of fits had a verified founder email. Plan the campaign size from emails found, not from fits.

## Splitting a search that is too big

Deep pages of a search with thousands of results are slow or capped. Split it until each part is small enough to read in full:

1. By size band: `["1-10"]`, `["11-50"]`.
2. Then by industry.
3. Then by founding year (`foundedYear` `{"min": 2015, "max": 2019}`).

Stop splitting a part once it returns only domains you already have.

## The keyword grid

One company search per keyword ("outbound", "lead generation", "appointment setting"), per country in scope, per size band.

Take the keywords from the fit rubric's target phrases. `ken-search` says to avoid keywords in a people search; in a company grid they are the point.

## Web sources

- Directories and partner pages: find them with `web` search ("<category> partner directory", "best <category> agencies 2026"), then read each with `web` scrape. Many pages with the same layout: one `create-extraction` job with a prompt naming the fields (name, website). The job reserves credits for every page before it runs, with a minimum per job: tell the user the count and the cost from its docs, and get a yes first.
- Where `web` has no search or extraction, ask the user for the directories they trust, and read many pages with `web(operation="create-batch-scrape", urls=[...], formats=["markdown"])`. It holds credits for every URL, more for social sites: tell the user the count and what it costs (the price is in the `web` tool's description) and get a yes before a large batch, then read the job until it is done.
- Listicles carry names more often than websites: resolve each name to a domain with a company search by `name`, and drop names that match more than one company.
- A page that does not answer is skipped, not retried in a loop.

## Merging

1. Normalize each domain: lowercase, strip `http://`, `https://`, `www.` and any path or query.
2. One row per domain. Keep the first source that found it and add later sources to a `sources` column: it tells you which sources to run again next time.
3. Drop rows with no domain, or resolve them by name, and drop domains already held (SKILL.md Step 3).

## Contacts

- Only the company's own domain counts for a person's email. A generic inbox (info@, hello@) is a separate, lower list: its copy has no first name.
- Never privacy, legal, careers, billing or no-reply inboxes.
- Search covers six countries for people. Fits elsewhere get their names from their own site or the user, then the email finder (SKILL.md Step 5); the ones still without an email go to a separate list for the user.
