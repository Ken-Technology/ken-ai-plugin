---
name: ken-search
description: Create and validate people-search filters for the database of 240M+ profiles and persist them as a saved search bound to the campaign.
---

# Lead Search Skill

Build people-search filters for the Kenso contact database (240M+ profiles), check that the lead count fits the campaign, and save the filters as a saved search.

## Inputs

- Broad ICP, segments, and the lead target: the campaign's plan file in Knowledge (`knowledge(operation="list", tag="campaign-<campaign id>")`, then `knowledge(operation="get", file_id=...)`). Without Knowledge, the plan in the conversation.
- Workspace research for targeting details and any named target accounts.

## Core Principles

- **Breadth over perfection** - Capture the full addressable market. AI qualification handles edge cases.
- **Size to the target** - Tune to the lead target and count range the user or the calling agent set. Without one, aim for 3x-10x the desired contacts: about 5x covers enrichment (~30% email found), verification (~70% valid), and qualification (~60% pass).
- **Function + seniority over long title lists** for broad roles. Use `isDecisionMaker: true` instead of listing VP/CLevel/Director.
- **No keywords** - They shrink the search for no gain. Let qualification judge.
- **Six countries in Kenso's own data** - United Kingdom, United States, Canada, Ireland, New Zealand, Australia. A search on it for people or companies anywhere else finds next to nobody, so never author `countries` or `companyHeadquarters` outside them there. Elsewhere, use the extended data source when the workspace has it. When it does not, tell the user: a LinkedIn people search or Sales Navigator link can be imported into a campaign instead. Never report the near-empty count as the market.
- **Full-phrase title matching** - A title matches the whole phrase, not single words. Expand every role into 8-15 real variants (`"VP Marketing"`, `"VP of Marketing"`, `"Vice President Marketing"`, `"Head of Marketing"`, `"Director of Marketing"`), or the search silently misses people.
- **Trust normalization** - Pass places as written: full names, ISO codes, and abbreviations all work. Industry `&`/`and`/`+` variants match. For a fuzzy value, pass its most common natural-language label; resolve a company name with `search(operation="search-companies", body={"name": "..."})`.
- **Check the source first** - Call `search(operation="get-filters", summary=true)` once, before the first search: it names the workspace's search source (`data.source`) and its filter keys. `"extended"`: use the bodies in "Extended data source" below. `"kenso"` or none: use the keys in the table below. Call get-filters without `summary` only for one filter's accepted values: the whole catalog is 20-50k+ tokens. Ken's in-app search tools take the Kenso keys only, so Ken skips this check and that section.

## Filter Keys

`search(operation="search-people")`, `search(operation="get-people-facets")` and `saved_searches(operation="create")` take one filter object with these exact camelCase keys, not app form names such as `titles`, `geos`, or `headcount`. A snake_case or unknown key is rejected with 400 `unknown_filter_fields`, and the message names it.

| Key | Value |
|-----|-------|
| `currentTitles`, `excludeTitles`, `pastTitles` | string[] of full-phrase titles |
| `seniorityLevels`, `excludeSeniorityLevels` | `Training`, `Entry`, `Individual`, `Senior`, `Manager`, `Director`, `VP`, `CLevel`, `Owner`, `Partner` |
| `functions`, `excludeFunctions` | LinkedIn job functions: `Engineering`, `Sales`, `Marketing`, `Finance`, `Operations`, `Human Resources`, ... |
| `isDecisionMaker` | `true` (VP+ shortcut) |
| `industries`, `excludeIndustries` | lowercase LinkedIn industries: `"software development"`, `"financial services"` |
| `companyHeadcount` | `{"min": 51, "max": 500}` |
| `companyTypes` | `"Privately Held"`, `"Public Company"`, `"Non Profit"`, ... |
| `companyHeadquarters`, `excludeCompanyHeadquarters` | HQ locations (the six countries) |
| `currentCompanies`, `excludeCompanies`, `pastCompanies` | company names |
| `currentCompanyIds` | numeric index ids from `search(operation="search-companies")`, never invented |
| `companyWebTechAny`, `companyWebTechAll`, `companyWebTechExclude`, `companyWebTechCategories` | technology and category keys from `lookups(operation="list-web-technologies")`; only where the feature is on |
| `countries`, `states`, `cities`, `excludeCountries` | person location |
| `companyFundingAmount`, `companyFundedWithinDays` | `{"min", "max"}` whole USD; days 1-3650 |
| `yearsOfExperience`, `yearsInCurrentRole`, `yearsInCurrentCompany` | `{"min", "max"}` |
| `changedJobRecently`, `newInSeat`, `newInRole`, `tenureRipe`, `promoted` | `true` |
| `skills`, `excludeSkills`, `schools`, `degrees`, `fieldsOfStudy`, `languages` | string[] |
| `page`, `pageSize` | integers (`pageSize` max 100) |

More keys (names, job-change windows, sort), the full function list, common industries, and account (company) search keys: `references/ken-search-filters.md`.

## Validate Before Every Count

1. Drop any key that is not in the table or the reference, and any location outside the six countries.
2. Lists are string arrays, ranges are `{"min", "max"}` objects with min <= max, booleans are `true` or omitted, ids are numbers. Omit empty arrays and nulls.
3. Don't combine `currentTitles` AND `seniorityLevels` AND `functions` unless the ICP truly needs all three.

## Extended data source

When the summary says `data.source` `"extended"`, `search-people` and `search-companies` take `"source": "extended"`, the filters under `company` and `people` with the camelCase keys the summary lists for its `profiles` and `companies` tabs, `pageSize` (1 to 25) and `searchAfter`. The Kenso keys above, `page` and `sortBy` are refused there with 400 `validation_failed`. The six-country rule is for the Kenso keys: it does not hold here. A filter of kind `includeExclude` takes `{"include": [...], "exclude": [...]}`, a range is `{"min", "max"}`, and a title in brackets (`"[CEO]"`) matches exactly.

- People: `search(operation="search-people", body={"source": "extended", "people": {"jobTitle": {"include": ["[CEO]"]}}, "company": {"employeeRanges": ["51-200"], "hq": {"countryCodes": ["US"]}}, "pageSize": 25})`
- Companies: `search(operation="search-companies", body={"source": "extended", "company": {"industry": {"include": ["Software Development"]}, "employeeRanges": ["11-50", "51-200"]}, "pageSize": 25})`. With a `people` object too, each company comes back once with `matchedPeople`, how many matching people it employs; `"minPerCompany": 5` inside `people` keeps companies with at least 5 (up to 25). `totalResults` is then null: page while `hasMore` is true.
- People at chosen companies, best titles first: `search(operation="people-in-accounts", source="extended", company_linkedin_urls=["https://www.linkedin.com/company/acme"], title_tiers=[["[CMO]"], ["VP Marketing"], ["[CEO]"]], per_company=3)`, up to 25 companies a call. Each row carries `icpTier` (1 is the first list) and `ranking` inside its company. Without `title_tiers` the workspace's saved tiers are used.

Reading the results:

- **Cost**: each row returned counts as extended-data use. Count with `"pageSize": 1`, and page only as far as the user needs: send each page's `searchAfter` back unchanged while `hasMore` is true.
- `totalIsApproximate` true means `totalResults` is an estimate: say so when you give the number.
- There are no facets on this source: skip the Facets step.
- A row with `kenId` 0 is only in this source: `get-person` cannot open it. Import it with `contact_imports(operation="contact-imports-create", source="search", campaign_id=..., contacts=[...])`, carrying its `linkedInUrl`, `searchToken`, `fullName`, `companyName` (its `currentCompanyName`), `companyDomain` or `companyLinkedInUrl`, `rowKey`, and `rowSource` set to its `source`. The import drops a row without a name and a company.
- `data.fallback` on a page whose rows have `source` `"kenso"`: Kenso Search answered in place of the extended data, without the filters in `droppedFilters`. Say so in one line.
- `data.fallback` on a page of `"extended"` or `"both"` rows, or none, with `hasMore` true: the list paused partway. Say that it paused, not that these are Kenso Search's rows. To go on, send the `searchAfter` this page returned, after `resetAt` when it is set, or in about a minute when `reason` is `unavailable` and `resetAt` is null.

## Workflow

These steps build a campaign's audience. A one-off search the person spelled out (named titles, industries, sizes, places) is one call with those values, `search(operation="search-people", body={...})` or `search(operation="search-companies", body={...})`, with no expand or facets first. For the exact values a filter accepts (industry names, with counts), use `search(operation="get-people-facets", body={...})`, not expand.

1. **Target** - segments x contacts per segment = desired contacts (default ~1,000-2,000 per segment unless the plan or caller sets a target). The campaign's contact limit wins when present.
2. **People-first or account-first** - Default is people-first (role + company attributes). Account-first when research names target accounts or the plan says ABM: resolve names with `search(operation="search-companies", body={"name": "..."})`, then `search(operation="people-in-accounts", account_ids=[...], current_titles=[...])` (flat arguments).
3. **Expand** - `search(operation="expand", kind="titles", titles=[...])` and `search(operation="expand", kind="industries", industries=[...])`; merge the variants. If expand errors, keep the values you have.
4. **Build and validate** the filter object.
5. **Facets** - `search(operation="get-people-facets", body=<filters>)`. If one bucket holds over 60% of results, the other dimensions are probably too narrow: loosen them. Add `"extraFacets": ["titles", "companies"]` to also see the top titles and employers.
6. **Count** - `search(operation="search-people", body={<filters>, "page": 1, "pageSize": 1})` and read `totalResults`. Too few: broaden titles, add industries, widen geography, drop a seniority constraint. Too many: narrow titles or geography, add seniority or company size. Up to 3 retunes, then go with the best and note the gap.
7. **Sanity check (optional)** - `search(operation="lookup-person", linked_in_url=...)` on 1-2 example prospects from the research.

## Save the Search

Save every search built for a campaign: the saved search is the source of truth, and the user can open it in People Search.

`saved_searches(operation="create", name="{campaign name} - filters", search_type="people", filters_json=<filter object>, is_shared=true, client_id="<workspace id>")`

- Pass the object itself (not double-encoded). `client_id` is a string, and create fails without it.
- Re-runs: `saved_searches(operation="list", client_id=...)` first; update a same-named search with `saved_searches(operation="update", search_id=..., filters_json=...)`. Never leave two for one campaign.
- On the extended data source, `filters_json` is the whole body, `"source": "extended"` included. If the save is refused, say so and keep the body in the `## Search Filters` summary below.
- Account-first: also save the account filter set with `search_type="account"`, named `"{campaign name} - accounts"`.
- Multi-list: one saved search per list, named `"{campaign name} - {list name}"`.

Then record the saved search id, filter summary, result count and desired contacts as the `## Search Filters` section of the campaign's plan file: `knowledge(operation="get", file_id=...)` for its `version`, then `knowledge(operation="update", file_id=..., base_version=<version>, section={"heading": "Search Filters", "body": <summary>})`. Without Knowledge, or with no plan file, put the summary in the conversation.
Report every saved search id, the count-to-target ratio, and any save that failed with its error. The campaign build's configuration stage imports the people, not this skill.

## Multi-list Campaigns

When the plan mixes distinct ICPs (e.g. SaaS founders + agency founders), build, validate, and save one filter set per list instead of one OR'd mega-search. Each list has its own import limit, split half/half by default or by the user's weights. A campaign list that still has contacts cannot be deleted, so get the split right first; fix a bad combined import with manual segments.

## Recruiting campaigns

For a campaign with `kind` `recruiting`, search for people who could take the role. `roles(operation="get", role_id=<role id>)` gives the title, the must-haves, the location and the remote policy.

- Titles: `currentTitles` with the role's title and its close variants; add `pastTitles` for people who did the job before and moved up or sideways.
- Experience: `yearsOfExperience` from the must-haves (`{"min": 5}` for "5+ years"). `yearsInCurrentRole` or `tenureRipe` favours people ready to move. `promoted` and `changedJobRecently` usually mean someone just settled in: use them only when the role asks for it.
- Skills and education: `skills` for the must-have tools and languages; `schools`, `degrees` and `fieldsOfStudy` only when the role requires them.
- Place: a place the user names ("in the US"), else the role's location, as person location (`cities`, `states` or `countries`), never `companyHeadquarters`. A remote role uses `countries` only. A role outside the six countries: see Six countries above. Never narrow a place the user named to fit a candidate count: the campaign's contact limit already caps what is sourced.
- Employer: an industry the user names goes in `industries`. LinkedIn industries have no AI or developer-tools industry, so for "AI startups" or "developer-tool companies" keep the closest industry (`software development`) and put the words in `keywords` (`"AI devtools"`), the one case for `keywords` here: they match the person's headline, summary, title and skills. "Startup" is a headcount (`companyHeadcount` `{"max": 200}`). Say once that the employer type is matched on profile words, not a company label.
- Exclude the hiring company (`excludeCompanies`), so the campaign never reaches its own staff. `pastCompanies` finds alumni of companies whose people fit.
- Never filter on age, gender, race, religion, disability, family status or nationality, or on a stand-in for one (a graduation year for age).

Validate and count as for any search. A candidate audience is smaller than a buyer one: a few hundred to 2,000 people for one role is normal.

## Errors

If a step errors, continue when possible and note it. On `plan_limit` or `billing`, show the user `error.message` and `error.recovery.summary`; never retry blindly.

## No Kenso account yet

These steps run on the Kenso MCP server, which signs in with a Kenso account. If the user has none, send them to https://app.ken.so/get-started to create one, then sign in when the agent asks.
