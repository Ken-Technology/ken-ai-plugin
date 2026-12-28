# Qualification Skill

Turn a campaign plan's qualify/disqualify rules into the variables the platform's lead qualifier runs on every lead: an audience description, disqualification criteria, and (rarely) qualification criteria. They are saved as the campaign's qualification brief.

## Inputs

- The plan's broad ICP and its qualify/disqualify rules.
- The search filters already applied (the saved search, or the `## Search Filters` section of campaign file `plan.md`). They tell you what NOT to restate.
- Workspace research (`research.md`, company context) for competitors and ICP nuances.
- A sample of sourced leads, when available, to see real edge cases.

Use what the conversation already holds. Read only what is missing: `files(operation="list", campaign_id=...)` for `plan.md`, `files(operation="list")` for workspace `research.md`, then `files(operation="content", file_id=...)`.

When the workspace has Knowledge on, a workspace-wide qualification prompt from Knowledge > Prompts is added after this one for every lead it applies to. Write only this campaign's rules here and do not repeat the workspace's.

## What the qualifier can see

Write criteria on this data ONLY:
- LinkedIn profile: title, company, location, previous roles, education, skills, summary.
- Company data: industry, headcount, HQ, description.
- Website metadata: page title and meta description only.

Do NOT count on full site content, tech stack, news, funding, social posts, press, events, or any time-sensitive signal: a lead may carry none of them. Every criterion must be checkable against the data above. Rewrite or drop any rule that depends on something else.

## Core Principles

- **Write short, trust the AI** - Give it a short, plain-language brief and let it reason. A few high-signal lines beat an exhaustive rulebook. No long lists of titles, industries, or product names.
- **Never repeat the search filters** - The filters already bound the list (headcount, geography, titles, seniority, industries). Do not restate any of it, not in the audience description and not as a criterion. Qualification only catches what the filters can't see.
- **Don't over-qualify** - Qualification is a safety net, not a precision filter. When data is incomplete or ambiguous, qualify.
- **Disqualification over qualification** - Prefer audience description + a few disqualifiers. Add qualification criteria only for a real positive signal worth confirming.
- **Always exclude competitors** - The one disqualifier that is always worth including.

Details, examples, and a disqualifier menu: `load_skill(name="knowledge-setup", reference="references/qualification-guide.md")`.

## Write the Variables

**Audience description** (required): one plain sentence on who we target, 5-20 words. No headcount, geography, title lists, or industries.

**Disqualification criteria** (strongly preferred): binary deal-breakers the filters can't see, such as competitor or wrong business model. Usually 2-4 lines, never more than 6. Always include competitor exclusion. Don't pad.

**Qualification criteria** (optional, usually empty): only a genuine positive signal visible in the data above.

At least the audience description and the disqualification criteria must be non-empty. Fewer than two substantive sections is a hard stop: revise first.

## How the Platform Runs It

- The three fields plus the workspace company context make one yes/no question per lead. The answer is yes or no with a short reason, and every answer records a verdict.
- Segmentation and lead scoring reuse these fields, so clean copy improves them too.
- Saving the brief clears earlier verdicts; leads re-evaluate with the new copy.

## Save (MCP)

Show the three sections to the user and get approval. Then save them as the campaign's qualification brief. A campaign has one, and the same call writes the first or changes it:

```
campaigns(
  operation="update-qualification-brief",
  campaign_id=<campaign_id>,
  changes={
    "audience": <audience description>,
    "qualify_when": <qualification criteria, or null when there are none>,
    "disqualify_when": <disqualification criteria>
  },
  confirm=false
)
```

A field you leave out keeps its text and `null` clears it; at least two of the three must be set after the save. To read what is saved: `campaigns(operation="get-qualification-brief", campaign_id=<campaign_id>)`. An older campaign can hold one free text there instead (`legacyText`): saving the three fields replaces it.

A save that would clear existing AI results is refused with a 409 that says what it would clear. Show that to the user and ask which they want: `confirm` set to true clears it and processes every lead again; `keep_existing_output=true` instead keeps what leads have and applies the change from now on (it does not cover a campaign's first brief). Never set either up front.

Confirm: "Qualification brief saved to campaign {campaign_id}."

## Recruiting campaigns

A campaign with `kind` `recruiting` fills a role: `campaigns(operation="get", campaign_id=<campaign id>)` gives its `roleId`, and `roles(operation="get", role_id=<role id>)` gives the role. The leads are candidates, so the prompt decides who could take this job, not who would buy.

- Audience description: the role in one or two sentences (title, level, place or remote policy) and the kind of person who could do it.
- Qualification criteria: the role's must-haves, each written as something a profile shows (a current or past title, years of experience, a skill, a degree). Leave out what a profile never shows, such as notice period or salary expectations.
- Disqualification criteria: people who already work at the hiring company, people far more senior or junior than the role, and people whose profile shows none of the must-haves. A nice-to-have never disqualifies.
- Location: for an onsite or hybrid role, people outside the role's area do not qualify unless the role allows relocation. A remote role disqualifies no one on location.
- Never qualify or disqualify on age, gender, race, religion, disability, family status or nationality, or on a guess at any of them (a name, a photo, a graduation year). A language the job needs is a skill, and fine.

Save it exactly as above.

## Errors

On `error.category` `plan_limit` or `billing`, surface `error.message` and `error.recovery.summary`; never retry blindly.
