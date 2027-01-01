---
name: place-candidate
description: Find companies that would hire one strong candidate, the person there to write to and who on the team knows them, and draft the message. Use when a recruiter has a good candidate and no open role for them.
---

# Place a Strong Candidate

The user has a good candidate and wants a company to hire them. Find companies hiring for that job now, the person to write to, and a way in. Then draft the message. The user sends it.

## 1. The candidate

Ask in one message for what is missing: the job they do, their level and years, two or three things they have done, where they can work, and what they want to earn. With a contact id, read `contacts(operation="get", contact_id=<id>)` first and ask only for the rest.

The record holds no pronoun, and a first name is no source. Call them "the candidate" and "they", in your own words in the chat as in every draft that leaves them unnamed, unless the user gave a pronoun.

Then ask two things, always:

- Which companies must not hear about them? Add their current employer yourself.
- Has the candidate agreed to be put forward by name?

## 2. Companies that are hiring

`job_postings(operation="job-post-searches-companies", job_filters={"titles": {"include": ["account executive"]}, "location": {"cities": ["Austin"]}, "postedWithin": 90})`

Use two or three ways to write the job title. Search the cities the candidate can work in, with no `states` beside them: a job counts when any of its places matches. When they can work remotely, search once more with `"location": {"states": ["TX"]}, "hasRemote": true` in place of the cities. Leave out agencies, the current employer, every company the user named and every job in a place the candidate cannot work: read each job's `location`. When few companies come back, widen one thing at a time (the place, then the days) and say what you changed.

Show up to ten, and more when the user asks: company, the open job with its link, how long it has been open, and how many similar jobs they have. A job open for over a month, or several of the same, is the best reason to write. Ask which ones to take further.

## 3. Who to write to

For the companies they picked:

`job_postings(operation="job-post-searches-people", company_ids=["123", "456"], per_company=3, job_filters={"titles": {"include": ["account executive"]}, "location": {"cities": ["Austin"]}, "postedWithin": 90}, people_filters={"currentTitles": ["VP Sales", "Head of Sales", "Sales Director"]})`

`company_ids` takes the `ken_search_id` of each company from step 2, never its `company_id`. Send the `job_filters` that found the company in step 2. The `jobPost` on each person is only the newest job they match: write about the job you picked in step 2.

The person the job reports to comes first. In a company of under about 50 people that is often the founder. A recruiter there comes second. A first name is no source here either: that person, and everyone on the way to them, is their name or "they", in the drafts and in your own words, as in "nobody on the team knows <name>" and "could you forward this to <name>".

Then see who knows them:

`warm_paths(operation="warm-paths-lookup", people=[{"linkedinUrl": "https://www.linkedin.com/in/jane-doe"}])`

Show the `explanation` of the best path as it is, with the person's name where it says "the target". The path's `shape` says what to do first:

- `direct`: the teammate knows the person. Ask them for an introduction. When the teammate is the user, write to the person directly.
- `connector_intro`, `warm_ladder` or `connector_ladder`: the teammate knows someone in between, named in `connectors`, and not the person. Ask the teammate to ask that person.
- `cold_hook`, `cold_ladder` or no path: nobody on the team knows them. Write to the person directly.

"Check first" in an explanation means nobody confirmed that the two know each other: ask the teammate that before anything else. When the lookup is not on for this workspace, skip it and say nothing about it.

## 4. The fact sheet

Start the reply that holds the drafts with the fact sheet, before any other word: every fact about the candidate you may use, one per line, each followed by its source: `(you)` for what the user typed, else the record's field, as in `<title> (experiencesJson)`. Its first line is the pronoun: `they (no pronoun given)`, or the one the user gave. A draft, and a sentence to forward, says about the candidate only what a line of the fact sheet says.

What a contact's record gives:

- `title` and `location`.
- Each job in `experiencesJson`: its title and, only once the candidate agreed to be named, its years and its employer unless that is the current one. What they sold there, to whom or in which field is a fact only when that job's title or description says it: an employer's name is no source, and neither is what you know about a company.
- How long they have done one kind of work: the first year of their earliest job of that kind, written as `in <kind of work> since <year> (<that job's title>)`. When the kind of work is one job, only a title that holds that job's name counts, whatever stands before or behind it. When it is a whole field, like sales, every job in that field counts, the junior ones too. Go through the jobs from the oldest up and stop at the first that counts. Until the candidate agreed, write this line only when two jobs or more count: for one job it is that job's years. `yearsOfExperience` counts every job they ever had, so it is `<years> years of work in all`, never their years in sales or in the job.
- Their name, once the user says the candidate agreed. A draft that names them writes the name again wherever a pronoun would stand.
- Their current employer, once the candidate agreed and the user asks for it.

What the candidate wants, why they would move and when they could start come from the user alone. When the user said none of it, the fact sheet and the drafts say none of it.

## 5. Draft the message

One message per person, under 100 words:

1. Their open job, by its title.
2. The candidate in one or two lines of the fact sheet that match that job.
3. One question: "Worth a short call this week?"

When the first move is to ask a teammate, write the note to them instead: who, why, and one sentence they can forward. That sentence is the candidate as the fact sheet has them, then the question.

Show the drafts in the chat. The user sends them. Do not add anyone to a campaign and do not send anything yourself.

## 6. Check before you show

Before your reply goes out, read all of it once more, your own words and the drafts, and rewrite what fails:

- Each thing a draft or a sentence to forward says about the candidate is a line of the fact sheet, with the same years and numbers, and nothing that "Keep them unnamed" leaves out.
- No draft and no sentence to forward says the candidate is interested in, looking at, exploring or open to a job, unless a `(you)` line says it.
- Nobody in the reply is "he" or "she", "him", "his" or "her", the person to write to and the teammate included, unless the user gave that pronoun. A draft that names the candidate has the name there again.

## Keep them unnamed

Until the user says the candidate agreed, every draft and every sentence to forward leaves out the candidate's name, their LinkedIn link, every employer by name, now or before, the years of a single job and any other detail only one person could match. Describe them as `<job title> in <place>, <how long, as the fact sheet has it>. <Their work and the job titles before this one, as the fact sheet has them>.` Each slot takes a line of the fact sheet, and a slot without one goes.

When the user says the candidate agreed, you may use the name. The current employer stays out unless the user asks for it.

Describe their work only. Never mention or hint at age, sex, race, origin, religion, health or family.

## No Kenso account yet

These steps run on the Kenso MCP server, which signs in with a Kenso account. If the user has none, send them to https://app.ken.so/get-started to create one, then sign in when the agent asks.
