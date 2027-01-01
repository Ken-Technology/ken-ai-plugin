# Kenso skills for coding agents

The skills Kenso's own agents run, for your Kenso workspace: build campaigns, handle replies, report results and keep sending healthy. The plugin connects the Kenso MCP server (`https://mcp.ken.so/mcp`); sign in with your Kenso account when your agent asks. Each skill runs on the Kenso tools your role can use, and asks before it sends, launches or changes a live campaign.

No Kenso account yet? Create one at https://app.ken.so/get-started. For cold email skills that need no account, see [Ken-Technology/cold-email-skills](https://github.com/Ken-Technology/cold-email-skills).

## Install

Claude Code:

```
/plugin marketplace add Ken-Technology/ken-ai-plugin
/plugin install ken-ai@ken-ai-plugin
```

Cursor, Codex, GitHub Copilot CLI, VS Code, Grok Build and any other agent it finds on your machine, skills and Kenso MCP server together:

```
npx plugins add Ken-Technology/ken-ai-plugin
```

Skills only, into any agent that reads Agent Skills:

```
npx skills add Ken-Technology/ken-ai-plugin
```

This copies the skills but not the server: also add the Kenso MCP server, `https://mcp.ken.so/mcp`, to your agent ([steps for each agent](https://ken.so/mcp)).

In Claude Code, for example:

```
claude mcp add --transport http kenso https://mcp.ken.so/mcp
```

The server URL has not changed. Configs that already name the server `ken` keep working.

## Skills

| Skill | What it does |
|---|---|
| `account-brief` | Get a cited one-page brief on an account before a call: why now, who is in the room, what they care about, what to open with. |
| `accounts` | Add target accounts, research them, map who buys, scan for signals and plan touches that send under your Ken agent settings. |
| `bring-in` | Bring in a file, a paste or a link as accounts, people, deals, a list, an event or campaign leads: read it, show it, then add it. |
| `call-scorecard` | Set up the call scorecard: draft it from won and lost calls, or write it from your own criteria, then check and save it. |
| `campaign-diagnosis` | Find out why a campaign is up or down, check the numbers are real first, and get one change to try next. |
| `campaign-improvement` | Fix the email that isn't working in a live campaign: a before and after, graded, saved as a version you can roll back. |
| `candidate-outreach` | Write to candidates about a role: messages, pay, follow-ups and timing, why a text did not arrive, and how to stop writing to one person. |
| `connect-domains` | Import your own sending domains and complete the nameserver cutover. |
| `create-campaign` | Build a campaign from an ICP and offer to launch-ready: plan, segments, copy, review, settings and prelaunch checks. |
| `deal-room` | Create a deal's room, draft it, and share it with the buyer only after you approve who gets access. |
| `deal-watch` | See the deals Ken flagged for you, why, and what to do next. Snooze or dismiss the ones that can wait. |
| `deliverability-guard` | Find out why bounces are up or sends dropped, and what to pause, slow down or rotate before it hurts your domains. |
| `delivery-setup` | Get your sending ready: inboxes, domains, LinkedIn accounts and the link host, one step at a time. |
| `domain-selection` | Review sending domains or order new ones on a paid workspace. |
| `event-outbound` | Plan outreach around a conference: build its list, match it to your accounts, find who is likely there, plan touches for Today. |
| `guided-setup` | Set up the reply agent's rules or the CRM field map: one proposal in a table, then one save, or the page where an Admin makes the change. |
| `handoff-to-ae` | Write the handoff to the AE for the call in focus: who, company, pain, what was promised, open questions, next meeting. |
| `inbox-configuration` | Tune sending inboxes: daily limits, display names, signatures, and reply forwarding. |
| `individual-email` | One email to one person, no campaign: Kenso picks the inbox and signs it, and a retry never sends it twice. |
| `infra-planning` | Size and price sending domains and inboxes on a paid plan, in dollars or credits. |
| `ken-search` | Build and save people-search filters against the contact database for a campaign. |
| `kenso` | Start here for any outbound job: it picks the right skill and sets the rules for workspace, credits, sends and the final reply. |
| `kenso-cli` | Bulk lead, CRM and Studio work from files with the Kenso CLI (`npx kenso`): imports, updates and cleanups with dry runs, resumable runs and a results file. Prefer it over the MCP past about 50 records. |
| `kenso-start` | A short interview, one question at a time, that finds the outbound job to do first and starts it with one yes. |
| `kenso-triage` | What needs attention: find the campaigns, imports and workflow runs that failed or stalled, and trace each cause with reads only. |
| `knowledge-setup` | Fill a workspace's Knowledge: company and offer files, website pages, calls, voice, tiers, Review and shared prompts. |
| `meddic-summary` | Summarize the call in focus as MEDDIC. Anything the call did not cover says Unknown. |
| `meeting-prep-and-followup` | Prep for a sales call, then follow it up: the brief before, and after it the commitments, deal updates and a follow-up draft you approve. |
| `next-step-email` | Draft a short email to the main guest on the call in focus with the agreed next steps. It drafts only and never sends. |
| `objection-log` | List the objections on the call in focus: who raised each, when, how it was answered, and what is still open. |
| `onboarding-signup` | Sign up from your agent: create the workspace, answer a few choice questions, and open your first account plans in the app. |
| `pipeline-review` | Review your pipeline: open deals by stage and age, which ones are stuck and why, the next action for each, and a weekly sales update. |
| `place-candidate` | Take one strong candidate to companies hiring for that job: who to write to, who knows them, and a drafted message. |
| `reply-handling` | Go through your replies: sort them by interest, draft answers from your templates and offer real meeting times. You approve every send. |
| `report` | Write the weekly or monthly results report for a client or your own team, with a short cover email. |
| `role-intake` | Turn a job link or a few answers into a saved role, then build a campaign that finds candidates for it. |
| `run-on-records` | Pull places, qualify a whole search or find emails and phones for many people: the quote first, then one start. |
| `second-chance` | Find people from earlier roles who fit this one, with what each of them told you last time. |
| `sending-volume` | Buy or change SMTP sending as emails a month, follow its setup, and plan campaigns from what is ready. |
| `setup-workspace` | Set up a workspace: company profile, logo, invites, blocklist and integrations links, then your first campaign. |
| `shape-records` | Add a custom field to accounts, people or deals, or set up a deal pipeline with its stages. Filling a field comes with a quote. |
| `signal-outreach` | Email companies when a signal fires (hiring, funding, new leaders), gated for free first, with copy about the plan behind it. |
| `skill-editor` | View, edit, switch on or off and restore the skills in Knowledge > Skills, Kenso's defaults included. |
| `social-data` | Find someone's social profiles, read their recent posts and job openings, and look up companies on Crunchbase, with the cost shown first. |
| `source-candidates` | Find candidates for a role, three at a time, then build the list and the campaign. |
| `studio-asset` | Fill a Studio template for an account or candidate, check the page, then create each person's link to use in a touch. |
| `studio-template` | Build or edit a Studio template: write the bundle, validate it, preview it on real accounts, publish it and manage its versions. |
| `talent-market-report` | Make a shareable report on one job in one place: the people, their employers, the open jobs and the advertised pay. |
| `tam-builder` | Size a market and build the list: every company that fits, why it fits, who to write to, saved with its stats. |
| `today-review` | See what needs you today, draft or fix the touches you flag, snooze or skip the rest. You approve what waits for you. |
| `warm-candidates` | Find people your team already knows who fit a role, who can introduce you, and ask teammates who they would hire again. |
| `workflows` | Build a workflow from a goal: ask for the gaps, map each requirement to a step, fill it step by step, test, publish, recover runs. |
| `write-prompts` | Write a shared prompt: who qualifies, how to score, what to research, how a line is written. Says where it applies, then saves. |
| `write-sales-scripts` | Write the workspace's script for one call type from Knowledge and recorded calls, audit every fact, and save a draft or hand over a file. |
| `write-templates` | Write a reply or WhatsApp template from what it is for, an example or a reply you wrote, and save it for the team. |

Generated from `mcp/src/ken_mcp/skills` in ken-backend by `mcp/scripts/build_skill_packages.py`; do not edit by hand.
