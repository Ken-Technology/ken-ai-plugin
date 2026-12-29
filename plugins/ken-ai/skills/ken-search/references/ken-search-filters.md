# Lead Search Filter Reference

`search(operation="search-people")`, `search(operation="search-companies")`, `search(operation="get-people-facets")` and `search(operation="get-company-facets")` take these camelCase keys in one `body` object and ignore any other filter argument. `search(operation="expand")` and `search(operation="people-in-accounts")` take flat snake_case arguments instead. A key the API does not know (including snake_case inside `body`) is rejected with 400 `unknown_filter_fields` naming it.

## Context-Efficient Usage

This page lists the Kenso Search keys. Call `search(operation="get-filters", summary=true)` first: when its `data.source` is `"extended"`, the body takes the keys that summary lists instead (SKILL.md, "Extended data source"), and this page does not apply. Call get-filters without `summary` only for one filter's accepted values: the whole catalog is 20-50k+ tokens.

For a value with no list here (an obscure industry, a school, a city), pass its most common natural-language name.

## People Filters (`search(operation="search-people")`)

Keys with no note take an array of strings. A range is `{ "min": N, "max": N }`.

### Names and direct lookup
- `name` (fuzzy match), `firstName`, `lastName` - One string each
- `nameList` - Full names for batch matching
- `exactMatch` - Boolean, exact name match
- `linkedInUrl` - One LinkedIn profile URL; matches exactly that person (an unparseable URL matches nothing)
- `excludeLinkedInProfileUrls` - LinkedIn profile URLs to leave out
- `inLinkedInConnections` - Boolean. `true` keeps only people the workspace's connected LinkedIn accounts are connected to. Needs the LinkedIn network features (403 `feature_disabled` without them)

### Current role
- `currentTitles`, `excludeTitles`, `pastTitles` - Full-phrase job titles

### Seniority and function
- `seniorityLevels`, `excludeSeniorityLevels` - **All 10 values:** `"Training"`, `"Entry"`, `"Individual"`, `"Senior"`, `"Manager"`, `"Director"`, `"VP"`, `"CLevel"`, `"Owner"`, `"Partner"` (Partner covers agency, law, and consulting partners)
- `functions`, `excludeFunctions` - LinkedIn standard job functions: `Accounting`, `Administrative`, `Arts and Design`, `Business Development`, `Community and Social Services`, `Consulting`, `Education`, `Engineering`, `Entrepreneurship`, `Finance`, `Healthcare Services`, `Human Resources`, `Information Technology`, `Legal`, `Marketing`, `Media and Communication`, `Military and Protective Services`, `Operations`, `Product Management`, `Program and Project Management`, `Purchasing`, `Quality Assurance`, `Real Estate`, `Research`, `Sales`, `Support`. For a function not listed, pass the natural-language name.
- `isDecisionMaker` - Boolean. Shortcut for VP+ seniority

### Companies
- `currentCompanies`, `excludeCompanies` - Company names
- `currentCompanyIds` - Numeric company index ids (from `search(operation="search-companies")` results; never invented)
- `pastCompanies` - Any past employer in the experience history
- `previousCompanies` - The immediately prior employer only (people who recently left a company)
- `excludePastCompanies` - Drop people with an earlier job at one of these, an earlier role where they still work included. Someone in a first role there stays: add `excludeCompanies` to drop who works there now
- `companyHeadcount` - Range on the current company's counted employees (the `employeesCount` each row shows). A company with no count matches only when its whole size band ("2-10 employees") lies inside the range
- `foundedYear` - Range
- `companyFundingAmount` - Range on the total funding raised by the current company, in whole USD (each bound optional)
- `companyFundedWithinDays` - Integer 1-3650: the current company last raised within this many days
- `companyWebTechAny` / `companyWebTechAll` / `companyWebTechExclude` - The current company runs any, all or none of these technology keys, from `lookups(operation="list-web-technologies")` (a 400 means the technology filters are not launched yet). Exclude only matches companies with at least one detected technology
- `companyWebTechCategories` - Category keys from `lookups(operation="list-web-technologies", kind="category")`: the company runs any technology in one of them
- `companyTypes` - `"Public Company"`, `"Privately Held"`, `"Non Profit"`, `"Government Agency"`, `"Sole Proprietorship"`, `"Partnership"`, `"Educational Institution"`, `"Self Employed"`
- `companyHeadquarters`, `excludeCompanyHeadquarters` - HQ locations, in the supported countries below

### Industries
- `industries`, `excludeIndustries` - LinkedIn canonical industry strings, lowercase. `&`/`and`/`+` variants match.
- **Common examples**: `"software development"`, `"it services and it consulting"`, `"financial services"`, `"hospital and health care"`, `"marketing and advertising"`, `"retail"`, `"e-learning"`, `"real estate"`, `"insurance"`, `"manufacturing"`, `"construction"`, `"legal services"`, `"computer and network security"`, `"staffing and recruiting"`, `"management consulting"`, `"banking"`, `"venture capital and private equity"`.

### Location (the person's location)
- `countries`, `states`, `cities`, `excludeCountries` - Full names, ISO codes and abbreviations all work (`"United States"` or `"US"`, `"California"` or `"CA"`)

A metro area goes in `cities` and covers the city and the towns around it: `"New York City Metropolitan Area"`, `"Greater Boston"`, `"San Francisco Bay Area"`, `"Greater London"`. Leave `states` out next to one: it would cut the metro to that state.

Supported countries: United Kingdom, United States, Canada, Ireland, New Zealand, Australia.

### Experience
- `yearsOfExperience`, `yearsInCurrentRole`, `yearsInCurrentCompany` - Ranges
- `yearsOfExperienceOrUnknown` - Boolean, next to `yearsOfExperience`: `true` also keeps people whose years are not known

### Education
- `schools` - Full school names, e.g. `"University of Texas at Austin"`. A short form like `"UT"` finds little
- `degrees` - `"Bachelor's Degree"`, `"Master's Degree"`, `"MBA"`, `"PhD"`, `"Doctorate"`, `"Associate's Degree"`, `"High School Diploma"`, `"Certificate"`
- `fieldsOfStudy` - e.g. `"Computer Science"`, `"Business Administration"`

### Skills and languages
- `skills` - A person matches when they have ANY listed skill (OR)
- `skillsAll` - A person matches when they have EVERY listed skill
- `excludeSkills` - Drop people with any listed skill
- `languages` - Many people list none
- `certifications` - e.g. `"CPA"`. A certification matches when its name is the value or starts with it. Few people list any, so prefer it as proof over a must-have

### Job-change signals
- `changedJobRecently` - Boolean
- `changedJobWithinMonths` - Integer; employer change detected within the last N months (more precise). Combine with `currentCompanies` for people who just started at a target company.
- `newInSeat` + `newInSeatWindowDays`, `newInRole` + `newInRoleWindowDays` - Boolean (new at the company, new in the role) + 30, 60 or 90 days (default 90)
- `tenureRipe` + `tenureRipeThresholdYears` - Boolean + years in the role
- `titleChangedRecently`, `seniorityIncreased` - Booleans. (`promoted` is accepted and finds nobody today.)

### Other
- `keywords` - One string of free text, matched on headline, summary, current title and skills. Avoid for campaign searches: it shrinks the audience.
- `booleanSearch` - Advanced field-targeted query (e.g. `title:engineer AND company:"Google"`)
- `behaviorTags` (any-match), `behaviorTagsExclude` (none-match) - The person's behavior tags, e.g. `cold_responder`, `reply_likelihood:high`, `new_in_role`. Both need the `behavior_signals` feature (`left_company` and `address_status:confirmed`, `address_status:bounced` or `address_status:gone` also `behavior_signals_network`) and filter each returned page after the search: pages can be short, and `totalResults` still counts the people they drop, so say that with any count. `last_emailed` buckets are cumulative (`7d`, `30d` and `90d` each mean emailed within that many days): "not emailed in the last 90 days" is `behaviorTagsExclude` `["last_emailed:90d"]`: your workspace's own email always, and Kenso-wide only for people at least three customers emailed

### Pagination and sort
- `page` - Default 1
- `pageSize` - Default 25, max 100. Use `1` for a count (read `totalResults`).
- `searchAfter` - Cursor for deep pagination (from the previous response)
- `sortBy` - `"relevance"` (default), `"name"`, `"connections"`, `"last_updated"`
- `sortOrder` - `"asc"` or `"desc"` (default `"desc"`)

## Account Filters (`search(operation="search-companies")`)

- `name` - Company name (fuzzy match)
- `website` - Website domain
- `industries` / `excludeIndustries`
- `countries` / `states` / `cities` / `excludeCountries` - HQ location only
- `geographyCountries` / `geographyStates` / `geographyCities` - Any office location, not just HQ
- `companyTypes` / `excludeCompanyTypes`
- `companySizes` - Size bands (e.g. `["11-50", "51-200"]`)
- `employeesCount`, `foundedYear` - Ranges
- `fundingRoundTypes` / `excludeFundingRoundTypes` - e.g. `["Series A", "Seed"]`
- `fundingAmount` - Range in USD
- `raisedFundingRecently` + `raisedFundingWithinDays` (default 180, max 3650)
- `webTechAny` / `webTechAll` / `webTechExclude` / `webTechCategories` - The technology filters above, for the company itself
- `headcountGrew` + `minHeadcountGrowthPct`, `headcountDeclined` + `minHeadcountDeclinePct`, `crossedSizeBandUp`, `enteredSizeBands`
- `newlyFounded` + `newlyFoundedWithinYears`
- `leadershipChange` - `{ "types": ["GainedLeader", "LostLeader"], "seniorityLevels": ["CLevel", "VP", "Director"], "months": N }`: those are all the values; `months` is at most 24
- `hiringSurge` - `{ "functions": [...], "windowMonths": N, "minNetAdds": N, "minGrowthPercent": N }`: at least one function, and `minNetAdds` or `minGrowthPercent`; `windowMonths` is 1-12 (default 1)
- `headcountGrew` and `minHeadcountGrowthPct` find companies that grew in May 2026, the newest month on file; `search(operation="headcount-changes")` lists them with their numbers. `hiringSurge`, `headcountDeclined`, `crossedSizeBandUp` and `enteredSizeBands` find nobody at the moment: the company data holds no values for them
- `specialties` - Company specialty keywords
- `keywords`, `booleanSearch`
- `sortBy` - `"relevance"` (default), `"name"`, `"employees"`, `"founded"`, `"headcount_growth"`

## Tool Workflow

The steps, and how to save a search, are in SKILL.md. Beside them:

- `search(operation="search-people", body=...)` / `search(operation="search-companies", body=...)` - Run the search. Put `"page": 1, "pageSize": 1` in `body` for a count.
- `search(operation="get-company-facets", body=...)` - How a company search's results distribute.
- `search(operation="lookup-company", linked_in_url=...)` - Check an example company from the research.
- `saved_searches(operation="run", search_id=...)` - Run a saved search again for fresh results; `saved_searches(operation="get", search_id=...)` reads its filters.
