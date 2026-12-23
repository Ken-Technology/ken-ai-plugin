---
name: write-prompts
description: Write a Knowledge prompt the workspace reuses - who qualifies, how to score, what account research must answer, how to write a line, how the reply agent answers, who is never contacted - from what it should decide, say where it applies, and save it.
---

# Knowledge prompts

A Knowledge prompt is an instruction the workspace writes once and Kenso follows wherever it applies. This skill picks its type, writes it, says where it will apply, and saves it. For one campaign's own qualification prompt or AI variables, use the playbooks of `knowledge-setup` instead (`references/qualification.md`, `references/prompt-writer.md`).

## 1. Which prompt

| The person wants to | Type | Who it is for |
|---|---|---|
| Decide who fits and who to drop | `qualification` | None, for a definition to reuse. Everyone only for a rule that holds in every campaign ("never qualify agencies") |
| Score a campaign's leads, by person or company | `scoring` | Everyone |
| Have every account brief answer a question | `research` | Everyone, or a tier |
| Have a line written a certain way | `personalization` | None: it runs where someone picks it for a line |
| Tell the reply agent how to answer | `replies` | Everyone |
| Say who belongs in each account tier | `tiers` | Everyone, with `tier_descriptions` |
| Say who is never contacted, and name competitors | `stop_rules` | Everyone |

You need two things: what the prompt should decide or write, and, when the table says Everyone, the person's word that it goes live for everyone. Choose the name and the model (`balanced`) yourself and say what you chose.

**An audience makes a prompt live.** With one, the prompt is used at once wherever it applies: a `qualification` prompt judges the leads of every campaign in that audience, a `personalization` prompt joins every line written for it. So the person chooses it, not you:

- **The request says where**, such as "in all our campaigns", "every account brief" or "never contact ...": use that and do not ask.
- **It does not, and the table says Everyone:** look first (step 2), then ask that one question before you show or save anything. Give two or three answers in plain words: use it everywhere from now on (in every campaign, every account brief or every reply, whichever the type reaches), or save it and not use it yet. Add an account tier or a campaign segment only when the request hints at one and the type takes it. A request that only says what to score, research or answer does not say where. When step 2 finds a prompt of the type that already applies to everyone, a second one would never run, so "use it everywhere" is not an answer: offer to change that one, or to save the new one and not use it yet.
- **What it should do is missing too**, as in "new prompt please": ask both in the same message, what it should do, and whether it is used everywhere from now on or saved and not used yet.
- **A `qualification` or `personalization` prompt, and it does not say:** save it with no audience, without asking.

**With no audience** (`applies_to=[]`) nothing uses the prompt on its own. It runs only where someone picks it: a `qualification` prompt in Search > Qualify with AI or a workflow's qualify step, a `research` prompt in a workflow's research step, a `personalization` prompt in a campaign's AI line or a workflow's AI step. A `scoring`, `replies`, `tiers` or `stop_rules` prompt works only through an audience, so until it has one it does nothing. Say that it is saved and not in use, and how to turn it on: set who it applies to on the prompt, or ask you to.

**Two types need more than an audience.** Say this about them instead of "used at once":

- A `tiers` prompt places accounts only with custom tiers on: `account_signals(operation="account-tiers-get")` then answers `placement` `prompt`. Each account moves at its next placement, not on the save. Make this call before step 2, since its first answer can write the default `tiers` prompt, which is then the one to change.
- A `stop_rules` prompt is read only by the why-not-now check, which stops work on an account that breaks a rule, in a workspace that has that check on. It is not a blocklist: it does not stop a campaign's emails.

**One prompt of a type runs per audience.** The most specific one wins (campaign segment, then account tier, then Everyone), and of two with the same audience only the older one runs. So a second `scoring` prompt for Everyone would be saved and never used. Give `research`, `replies`, `tiers` and `stop_rules` Everyone or a tier, never a segment.

## 2. Look first

`knowledge_prompts(operation="list", type="scoring")`, with your type. When one already does this job, or already applies to the audience you would give yours, offer to change it instead: keep the rules it holds and add the new one. Kenso may have written a first `tiers` or `stop_rules` prompt itself: change that one.

Before a change, read the prompt with `get` and say what the change reaches: its audience (`appliesTo`) and each place in `usedIn`. An empty `usedIn` does not mean unused: a prompt with an audience runs without being linked (`tiers` and `stop_rules` as step 1 says). A `qualification` prompt for Everyone judges the leads of every campaign, except where a more specific one wins; a `research` one is added to account briefs and to the AI research steps of workflows. A new body is copied to every synced AI variable and draft workflow step. A change that reaches a live client campaign needs that client named in the person's yes.

Take company facts from the request or `knowledge(operation="search", q="...")`. Never invent a customer, a number or a competitor.

## 3. Write it

Short, plain rules a model can check against what it can see. Write the rules the person gave, each with the condition they gave, and what to do when a fact is missing. Add no rule of your own (`scoring` signs aside), and never swap theirs for one that is easier to see. `load_skill(name="knowledge-setup", reference="references/knowledge-prompts.md")` says how each type reaches the work; load it when you are unsure where a prompt will run.

- **qualification:** who to keep in one sentence, then what drops a lead. Prefer reasons to drop over reasons to keep, and only clear ones. Judge on the profile, the company's industry, size, location and description, and the website's title: news, funding, tech stack and social posts are not there. Do not repeat what the search already filters. Under 1,500 characters. More: `references/qualification-guide.md` of `knowledge-setup`.
- **scoring:** what a high and a low score mean, with two or three signs for each, from the same facts as qualification. When the person gave no signs, choose them and say which you chose. Say what to do when a sign is missing. Scores run from 1 (no fit) to 10 (perfect fit): when the person gives another scale, turn it into this one and tell them.
- **research:** each question on its own line, answerable from public sources. A brief answers them under "Your questions".
- **personalization:** what to write, from which facts, the length and tone, and what to write when the fact is missing. No example sentences and no variable tokens such as `{firstName}`. More: `references/prompt-writer.md` of `knowledge-setup`.
- **replies:** how to answer one kind of reply, what never to promise, when to leave it to a person.
- **tiers:** who belongs in each tier goes in `tier_descriptions`, at most 1,000 characters a tier. The body says how to weigh them.
- **stop_rules:** one line per rule, named companies written out.

Pasted text: keep the person's words. Fix only what the rules above need, and say what you changed or left out.

## 4. Say where it applies, then save

Show the person the name and the whole text, and say in one or two sentences the type in plain words, where it will be used, and that it is used there as soon as it is saved (for `tiers` and `stop_rules`, what step 1 says), or that it is saved and not in use yet. Save once they say yes. This holds for a new prompt and for a change to an existing one. Save it one time only: every create adds another prompt.

- **New:** `knowledge_prompts(operation="create", name="B2B software founders", type="qualification", body="...", applies_to=[])`. For Everyone, `applies_to=[{"kind": "everyone"}]`; for a tier, `applies_to=[{"kind": "tier", "tier": 2}]`; for a campaign segment, `applies_to=[{"kind": "segment", "segment_id": 55}]`. Left out, it means no audience. A `tiers` prompt also takes `tier_descriptions=[{"tier": 1, "text": "..."}]`.
- **A change:** `knowledge_prompts(operation="update", knowledge_prompt_id=..., body="...")` with only the fields that change. A new `body` replaces the whole text, and `applies_to` and `tier_descriptions` the whole list.
- **The person cannot save prompts** when the create is not listed for you, or it answers 403: give them the text and say an Admin or Editor can save it.

Then say in two or three lines what it is called and where it is used from now on, or that it is not in use yet and how to turn it on.

## No Kenso account yet

These steps run on the Kenso MCP server, which signs in with a Kenso account. If the user has none, send them to https://app.ken.so/get-started to create one, then sign in when the agent asks.
