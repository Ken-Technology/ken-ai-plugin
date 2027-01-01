---
name: talent-market-report
description: Make a talent market report for one job in one place - how many people do it, where they are, who employs them, how many jobs are open and what those jobs pay - as a page to share. Use when a recruiter wants to show a client or a hiring manager what the market looks like.
---

# Talent Market Report

A page that shows a client what hiring for one job in one place looks like, in numbers. Every number comes from a count you made in this conversation.

## 1. The job and the place

You need a job title and a place. Take them from the request or from the role (`roles(operation="get", role_id=<role id>)`). Ask only when one is missing. Write down two to four ways people write the title, and use the same ones in every count. Tell the user which ones.

## 2. The people

Two calls with the same titles and place:

- `search(operation="search-people", body={"currentTitles": ["Account Executive", "Senior Account Executive"], "states": ["New York"], "pageSize": 1})`: `totalResults` is the total and `dataAsOf` is the day the people data is from. Use nothing else from it.
- `search(operation="get-people-facets", body={"currentTitles": ["Account Executive", "Senior Account Executive"], "states": ["New York"], "extraFacets": ["titles", "companies"]})`

From the second, write down the top five cities, the top ten employers (`companies`, by their `label`), and the top five titles. The counts in these lists are approximate, and one can be a little low: say so in the report. Titles and places come in lower case: write them the usual way. An employer without a label is left out. A list that comes back empty or null is left out of the report: never fill it from memory.

Kenso's own people data covers the United States, Canada, the United Kingdom, Ireland, Australia and New Zealand only. For a place outside them, say that there is no report to make there.

These are people whose profile says they do this job now. Say that. They are not all looking for a job, and nobody knows how many are. A title in the call also finds longer ones, such as Enterprise Account Executive: say the total as people with a title like yours, never as people with one of those exact titles.

## 3. The open jobs

The same titles and place, open jobs only:

`job_postings(operation="search", body={"titles": {"include": ["account executive"]}, "location": {"states": ["NY"]}, "totalMode": "exact", "limit": 1, "includeDescription": false})`

Send one kind of place in `location`, the narrowest one: `cities`, `states` or `countries`. A post counts when any of them matches, so Austin sent with Texas counts all of Texas, and New York sent with the US counts the whole country. A city counts every place with that name: when there are two, say so in the report.

- **Open jobs**: `total`.
- **Who is hiring**: the same body with `"groupBy": "company"` and `"limit": 10`. Each row has `match_count`. The `total` of this answer counts companies, not jobs.
- **People per open job**: the total of step 2 divided by the open jobs, rounded to a whole number. Leave it out when there are no open jobs.

Job posts come from public job boards, so some jobs are missing, and a job posted on two boards counts twice. Say both in the report.

## 4. The pay

Count, always with `"totalMode": "exact"`:

1. How many posts state pay: add `"salary": {"min_usd": 0}`.
2. Each band: add `"salary": {"min_usd": 100000, "max_usd": 124999}`, then `"salary": {"min_usd": 125000, "max_usd": 149999}` and so on. End a band one dollar below the next one: a band that ends at 125000 also counts the posts that start there. Use four to six bands of the same width that fit the job.

Write the first number above the table: "38 of 214 open jobs say what they pay." Under the table: "A post with a wide range counts in every band it touches, so the rows can add up to more than 38."

- Only yearly pay in USD is counted. Say so under the table. Outside the US, say that there is no pay data and leave the section out.
- Fewer than ten posts with pay: give the count and no table.
- Never work out an average or a median from the bands.

## 5. Show it first

Show the whole report in the chat, in this order:

1. **In short**: three sentences a busy person can repeat. The first gives the number of people and of open jobs.
2. **The people**: total, places, titles.
3. **Who employs them**: a table.
4. **Open jobs**: how many, who is hiring, people per open job.
5. **Advertised pay**: the sentence and the table.
6. **Where the numbers come from**: "People: Kenso's own profile data, as of <the day in `dataAsOf`>. Jobs: public job boards, counted on <today's date>." Name the titles and the place you counted.

Rules for the text:

- No names of people, no profile links, no email addresses, no phone numbers.
- No sentence that a number does not support. No forecast, no "hot market", no average time in a job.
- Nothing about age, sex, race, origin, religion, health or family.
- Plain sentences. A table has at most ten rows, unless the user asks for more.

Ask: "Shall I make it a page you can share?" Say that anyone with the link can open it, and that the first link is free on a plan with an AI limit and costs credits on a plan without one.

## 6. Make the page

After a yes, read the text once more for names of people, email addresses and phone numbers and take them out: the page does not refuse them, and anyone with the link can read it.

`studio_pages(operation="create-doc", title="Account executives in New York: the talent market", markdown="...", provider="studio_page")`

Give the user the link from `data.share`, and say that the page has a Download PDF button and that a page nobody visits for 30 days goes offline.

- **400**: the text holds something the page refuses, such as a shortened link. The error names the rule. Take it out and try again.
- **The page was made and sharing failed**: the error names its `asset_id`. Fix the cause and call `studio_pages(operation="create-link", asset_id=<asset id>, shared=True)`. Do not make a second page.
- **Not allowed to make pages**: leave the report in the chat and say that an admin or editor can share it.

## No Kenso account yet

These steps run on the Kenso MCP server, which signs in with a Kenso account. If the user has none, send them to https://app.ken.so/get-started to create one, then sign in when the agent asks.
