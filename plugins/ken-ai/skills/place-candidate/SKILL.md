---
name: place-candidate
description: Find companies that would hire one strong candidate, the person there to write to and who on the team knows them, and draft the message. Use when a recruiter has a good candidate and no open role for them.
---

# Place a Strong Candidate

The user has a good candidate and wants a company to hire them. Find companies hiring for that job now, the person to write to, and a way in. Then draft the message. The user sends it.

## 1. The candidate

Ask in one message for what is missing: the job they do, their level and years, two or three things they have done, where they can work, and what they want to earn. With a contact id, read `contacts(operation="get", contact_id=<id>)` first and ask only for the rest.

Then ask two things, always:

- Which companies must not hear about them? Add their current employer yourself.
- Has the candidate agreed to be put forward by name?

## 2. Companies that are hiring

`job_postings(operation="job-post-searches-companies", job_filters={"titles": {"include": ["account executive"]}, "location": {"states": ["TX"]}, "postedWithin": 90})`

Use two or three ways to write the job title. Leave out agencies, the current employer and every company the user named. When few companies come back, widen one thing at a time (the place, then the days) and say what you changed.

Show up to ten, and more when the user asks: company, the open job with its link, how long it has been open, and how many similar jobs they have. A job open for over a month, or several of the same, is the best reason to write. Ask which ones to take further.

## 3. Who to write to

For the companies they picked:

`job_postings(operation="job-post-searches-people", company_ids=["123", "456"], per_company=3, job_filters={"titles": {"include": ["account executive"]}, "location": {"states": ["TX"]}, "postedWithin": 90}, people_filters={"currentTitles": ["VP Sales", "Head of Sales", "Sales Director"]})`

`company_ids` takes the `ken_search_id` of each company from step 2, never its `company_id`. Send the same `job_filters` as in step 2: the `jobPost` on each person is the newest job they match, so without the place it can be a job in another city.

The person the job reports to comes first. In a company of under about 50 people that is often the founder. A recruiter there comes second.

Then see who knows them:

`warm_paths(operation="warm-paths-lookup", people=[{"linkedinUrl": "https://www.linkedin.com/in/jane-doe"}])`

Show the `explanation` of the best path as it is, with the person's name where it says "the target". The path's `shape` says what to do first:

- `direct`: the teammate knows the person. Ask them for an introduction. When the teammate is the user, write to the person directly.
- `connector_intro`, `warm_ladder` or `connector_ladder`: the teammate knows someone in between, named in `connectors`, and not the person. Ask the teammate to ask that person.
- `cold_hook`, `cold_ladder` or no path: nobody on the team knows them. Write to the person directly.

"Check first" in an explanation means nobody confirmed that the two know each other: ask the teammate that before anything else. When the lookup is not on for this workspace, skip it and say nothing about it.

## 4. Draft the message

One message per person, under 100 words:

1. Their open job, by its title.
2. The candidate in one or two facts that match that job.
3. One question: "Worth a short call this week?"

When the first move is to ask a teammate, write the note to them instead: who, why, and one sentence they can forward.

Every fact about the candidate is one the user gave or the contact's record holds. Leave out what neither says. Never make up a number, an employer, a result, or what they know or are good at. Their years are for the whole job: never write how long they sold one product or served one kind of customer unless the user or the record says it.

Show the drafts in the chat. The user sends them. Do not add anyone to a campaign and do not send anything yourself.

## Keep them unnamed

Until the user says the candidate agreed, every draft leaves out the candidate's name, their current employer, their LinkedIn link and any detail only one person could match. Describe them as `<job title> in <place>, <years> years in the job. <Their work, as the user or the record puts it>.` Each slot takes a fact you have, and a slot without one goes. A former employer is fine when it is a big one.

When the user says the candidate agreed, you may use the name. The current employer stays out unless the user asks for it.

Describe their work only. Never mention or hint at age, sex, race, origin, religion, health or family.

## No Kenso account yet

These steps run on the Kenso MCP server, which signs in with a Kenso account. If the user has none, send them to https://app.ken.so/get-started to create one, then sign in when the agent asks.
