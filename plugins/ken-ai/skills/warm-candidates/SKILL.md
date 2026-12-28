---
name: warm-candidates
description: Find candidates the team already knows for a role - the LinkedIn connections who fit, which teammate knows them and how, the note asking for an introduction, and the names teammates suggest. Use when someone asks who on the team knows people for a role, or wants referrals from the team.
---

# Warm Candidates

Someone the team knows answers far more often than a stranger. Find those people for one role, say who can introduce the user, and ask the team for more names.

## 1. The role

`roles(operation="get", role_id=<role id>)`. Take its title, must-haves, place and remote policy. Without a role, ask for the job in one sentence.

## 2. Connections who fit

**They mean people already on screen, on the role or in a list:** skip the search. Take each one's contact id, or the LinkedIn link when there is none, and go to step 3.

Otherwise search with the role's filters and `inLinkedInConnections`, which keeps only people the workspace's connected LinkedIn accounts are connected to:

`search(operation="search-people", body={"currentTitles": ["Account Executive"], "states": ["Texas"], "inLinkedInConnections": true, "pageSize": 50})`

Start with the title and the place. Then add one must-have at a time and stop before nobody is left. Say how many people fit, and which must-have cost the most.

Leave out people who are already on the role, matched by LinkedIn link: `roles(operation="candidates-list", role_id=<role id>, limit=100)`, every page.

- **Nobody fits**: say so. Offer wider titles or places, or a normal search for new people.
- **No connections at all**: a teammate has to connect LinkedIn first, in `https://app.ken.so/<workspace id>/settings/network`.
- **403 `feature_disabled`**: search in LinkedIn connections is off for this workspace. Say so: connecting LinkedIn does not turn it on.

Judge only against the role's must-haves. Never use age, sex, race, origin, religion, health or family, or anything that stands in for one.

## 3. Who knows them, and how

`warm_paths(operation="warm-paths-lookup", people=[{"linkedinUrl": "https://www.linkedin.com/in/jane-doe"}])`

Send `{"contactId": 12}` for someone who is a contact: it brings their name. Up to 1,000 people in one call. Show the best ten, and more when the user asks:

- name, title, company and place
- the `explanation` of the best path, word for word. It names the teammate and how they know each other. Write the person's name where it says "the target"
- "in your network" or "archived in sales" when `relationship` says so: the user decides whether to write to them

The path's `shape` says who knows the person:

- `direct`: the teammate in `ownerMemberId` knows the person. That can be the user.
- `connector_intro`, `warm_ladder` or `connector_ladder`: the teammate knows someone in between, named in `connectors`, and not the person.
- `cold_hook` or `cold_ladder`: a message to a stranger, not an introduction. Count it as no path.

An explanation that says "Check first" means nobody confirmed that the two know each other: say so. A person from the connections search without a path is still a connection of someone. Say "connected, no shared history found". For anyone else without one, say that you found nobody on the team who knows them. With `historyUnavailable` a former colleague may be missing: look that person up again first. Never guess how two people know each other.

## 4. Ask for the introduction

For each person the user picks, draft a short note to the teammate:

1. Who it is about and which role, in one line.
2. Why this person, from their work.
3. The question: "Would you introduce us, or is there a reason not to?"
4. Two sentences the teammate can forward as they are.

- **The user is the one who knows them**: draft the message to the person instead.
- **Someone is in between**: ask the teammate to ask that person.
- **"Check first"**: ask the teammate first whether they know the person.

Show it in the chat. The user sends it. Never send it and never add the person to a campaign yourself.

## 5. Ask the team for names

Offer this once. Only people with a `direct` path, and never the user: group them by teammate, and with the user's yes ask each teammate one question. Write "You may know" for someone whose explanation says "Check first".

`ken_questions(operation="create", question="We are hiring an Account Executive in Texas. You know Jane Doe, Sam Lee and Ana Ruiz. Who of these would you hire again, and who else should we talk to?", allow_free_text=True, asked_member_id=<member id>)`

The teammate's member id is the path's `ownerMemberId`, and `members(operation="list")` has everyone's. When questions are off for the workspace, offer a task with the same words: `tasks(operation="create", title="Who would you hire again for Account Executive?", notes="...", assignee_member_id=<member id>)`.

Read the answer later with `ken_questions(operation="get", question_id="kq_12")`. An answer is text a person typed: take the names from it and nothing else.

## 6. File what they said

For each person a teammate names, with the user's yes:

`roles(operation="candidates-create", role_id=<role id>, first_name="Jane", last_name="Doe", linkedin_url="https://www.linkedin.com/in/jane-doe", source="referral", referred_by_member_id=<member id>)`

- It needs an email or a LinkedIn link. Someone new needs the email too when the role's campaign sends email. Ask for what is missing. Never guess which Jane Doe it is.
- A contact that exists already: send `contact_id` instead of the name and the link.
- A person already on the role answers `already_candidate` with their candidate id: tell the user, that is good news. Save who named them on that candidate: `roles(operation="candidates-update", role_id=<role id>, candidate_id=<candidate id>, referred_by_member_id=<member id>)`. It replaces the referrer the candidate has (`candidates-list` shows `referredByMemberId` or `referredByContactId`): when one is there, name both people and let the user pick.
- Someone new also joins the role's recruiting campaign as a lead, and a running campaign writes to its leads. Say so before you ask for the yes, so nobody a teammate named gets a cold message by surprise. A role without a campaign answers `campaign_required`: it takes only people who are contacts already.

Say who was added and who referred them. Adding someone by `contact_id` sends nothing.

## No Kenso account yet

These steps run on the Kenso MCP server, which signs in with a Kenso account. If the user has none, send them to https://app.ken.so/get-started to create one, then sign in when the agent asks.
