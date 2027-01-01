---
name: kenso
description: "Use for any outbound work in Kenso: leads, lists, campaigns, sequences, replies, accounts, signals, workflows, Studio, sending setup, reporting. Routes to the Kenso skill for the job and sets the rules for workspace, spend, sends and the final reply."
---

# Kenso: start here

This skill comes first for any work in Kenso. It sends you to the skill for the job and sets the rules every other Kenso skill follows. When another skill says "the spend rules", it means section 5 below.

**Rules that hold in every Kenso job:**

- Name the workspace before the first change: "I will work in <name> (<id>)."
- Before the real run of anything that can charge or send, `kenso workflows run` included and also when the dry run's `credits.needed` is 0: show the section 5 approval block with the dry run's numbers and wait for the person's yes. A request such as "run it on them", given before the person saw the estimate, is not that yes.
- End every job with the section 9 final reply, all five lines.

## 1. First

```bash
kenso doctor
kenso whoami
kenso workspace list
kenso credits balance
```

- `kenso doctor` checks the CLI, the key, the skills and the MCP. When a check fails, run its `next` before anything else.
- No key, or `key_valid` failed: hand the sign-in to the person. `kenso login --no-wait` prints a link and a code; give both to the person, and once they say they approved it, run `kenso auth wait`.
- `kenso whoami` shows the workspace this folder and key use (`activeWorkspace`, with its `id` and `name`) and where it comes from (`workspaceSource`); `kenso workspace list` lists every workspace the key reaches.
- `kenso credits balance` shows the credits `available`. Read it before you plan anything that charges.

## 2. The loop

```bash
kenso discover "find work emails for a list of people"
kenso describe email-finds create
```

1. `kenso discover` with the request in plain words finds the command, doc, skill or workflow step for it. Each hit has its `effect` (read, write, spend, send or destructive), its cost line and the `describe` command to run next.
2. `kenso describe <resource> <action>` prints the command's flags, body, `effect` and `cost` as JSON.
3. Run it with `--dry-run` and read the plan: what it would send and, for paid work, `credits` with `needed`, `available` and `sufficient`. A `null` `needed` means the CLI could not price it, never that it is free: ask before you run it.
4. Run it for real only as the rules below allow, with the plan's `next`.

Run `kenso` commands without a pipe, so the exit code and stderr stay visible. Trim the output with `-o json` and `--query <JMESPath>` instead of `head`, `cut` or `grep`.

While you only look around, set `KENSO_READ_ONLY=1`: any command that is not a read is then refused, and a `--dry-run` still prints its plan.

## 3. Which skill

Load a skill with `kenso skill show <name>`, or with `load_skill` through the Kenso MCP. `kenso skill list` shows the ones this workspace can use.

| Need | Skill |
|---|---|
| Count my market, size it and build the list | `tam-builder` |
| People-search filters for a campaign | `ken-search` |
| Bring in a file, pasted rows or a link as accounts, people, opportunities, a list, an event or campaign leads | `bring-in` |
| A run across many records that costs credits (a Google Maps place pull, qualifying a whole search, finding emails or phones), with the quote first | `run-on-records` |
| Build a campaign from an ICP and an offer, to launch-ready | `create-campaign` |
| Why a campaign is up or down; my best and worst campaign | `campaign-diagnosis` |
| Fix the email that is not working in a live campaign | `campaign-improvement` |
| Go through replies, draft answers, offer meeting times | `reply-handling` |
| Send an email to one person, outside any campaign | `individual-email` |
| What needs my attention: what failed, stalled or came out wrong, and what to fix first | `kenso-triage` |
| My Today queue: the touches due today, to draft, snooze or skip | `today-review` |
| Bounces up or sends dropped | `deliverability-guard` |
| Sending setup: inboxes, domains, LinkedIn accounts, the link host | `delivery-setup` |
| Connect my own sending domains | `connect-domains` |
| Review or order sending domains | `domain-selection` |
| Inbox limits, display names, signatures, reply forwarding | `inbox-configuration` |
| How many domains and inboxes I need | `infra-planning` |
| Buy or change SMTP sending as emails a month, where the workspace has Sending volume | `sending-volume` through the MCP, `kenso-sending` with the CLI |
| Set up a new workspace | `setup-workspace` |
| Sign up from the agent, with no workspace yet | `onboarding-signup` |
| Company, offer and voice files in Knowledge | `knowledge-setup` |
| Edit the skills in Knowledge > Skills, import one from a link or pasted text, or save what this chat did as a skill | `skill-editor` |
| The reply agent's rules set up, or the CRM field map proposed, in one conversation | `guided-setup` |
| A new custom field or deal pipeline, and filling a field behind a quote | `shape-records` |
| Target accounts: add, research, map who buys, plan touches | `accounts` |
| A one-page brief on an account before a call | `account-brief` |
| Hiring, funding, job changes, website visits or replies that start outreach | `signals` |
| Outreach around a conference or trade show | `event-outbound` |
| Find candidates for a role: see a few, say yes or no, then build the list and the campaign | `source-candidates` |
| A job opening saved as a role | `role-intake` |
| What to write to candidates, on which channel and when | `candidate-outreach` |
| Companies that would hire one strong candidate | `place-candidate` |
| People from earlier roles who fit a new one | `second-chance` |
| People the team already knows who fit a role | `warm-candidates` |
| A report on the people, open jobs and pay for one job in one place | `talent-market-report` |
| Someone's social profiles and recent posts | `social-data` |
| Build, test and run a workflow, as a file or in the app | `workflows` |
| Build or edit a Studio template | `studio-template` |
| Fill a Studio page for an account or a candidate | `studio-asset` |
| Prep for a call, then follow it up | `meeting-prep-and-followup` |
| A MEDDIC summary of a call | `meddic-summary` |
| The objections raised on a call | `objection-log` |
| The next-steps email after a call | `next-step-email` |
| The handoff to the AE after a call | `handoff-to-ae` |
| A sales call script for the team (cold call, inbound qualification, discovery, demo, closing, follow-up, renewal and upsell), written from Knowledge and recorded calls | `write-sales-scripts` |
| The scorecard a team's recorded calls are reviewed against: drafted from its won and lost calls, or written from your own criteria | `call-scorecard` |
| A reply template or a WhatsApp message template, written from what it is for or from a reply you wrote | `write-templates` |
| A prompt the whole workspace reuses: who qualifies, how to score, what research must answer, how a line is written | `write-prompts` |
| Open deals by stage, and the stuck ones | `pipeline-review` |
| The deals Ken flagged for you, and why | `deal-watch` |
| A deal's room: created, drafted and shared with the buyer's people | `deal-room` |
| The weekly or monthly results report | `report` |
| The person asks for the start interview | `kenso-start` |

**CLI or MCP.** Use the CLI for work from a file, or on more than about 50 records: imports, updates, exports and workflow runs. The kenso-cli skill has those commands; `kenso agent setup` installs it beside this one. For one record or a question, the MCP is fine.

**What to offer.** Look first:

```bash
kenso campaigns list --limit 5
```

A workspace with campaigns: offer "Diagnose my best and worst campaign" (`campaign-diagnosis`) and "Triage today's replies" (`reply-handling`). A new workspace: offer the starter menu.

1. Count my market: how many companies and people match my ICP?
2. Check my sending setup and tell me what to fix before I launch.
3. Draft a campaign for my company from my website and show it to me before anything is sent.
4. Tell me what you want to get done.

They lead to `tam-builder`, `delivery-setup` and `create-campaign`; for the fourth, find the skill in the table or run `kenso discover` with the person's words.

## 4. Workspace

Name the workspace again whenever it changes. A yes that does not name the workspace is not a yes: ask again, with its name. Under a coding agent, every command that is not a read prints `workspace: <id> (<source>)` on stderr: stop when it is not the workspace the person approved. A `kenso.json` in a folder holds that folder's workspace.

## 5. Spend

- A bounded request ("find emails for these 200 people") covers that scope and nothing wider. An open one ("find me leads") needs a row count and a budget from the person first.
- Sample first. When a paid step covers more than 25 records, or the estimate's `credits.needed` is over 10, run 3 to 5 records first, show the result and the projected cost of the rest, and ask before the rest.
  - A workflow samples on the full ids file, never on a separate file of a few ids, which the full run would start again: `kenso workflows run` with a `--max-credits` that covers 3 to 5 records starts only those. After the yes, run the same command with only `--max-credits` changed: it stops with `already_started`, and its `next` runs only the records the sample did not start.
  - Any other paid batch: sample with a file of 3 to 5 rows, then run the rest from a file without them.
- Prices come from a `--dry-run`, `kenso credits quote` or `kenso credits rate-card`, never from memory or from a skill.
- `Effect: write.` or `Effect: send.` in a command's help does not mean it is free: `kenso workflows run` is a send that charges for its steps. Trust the dry run or the quote.
- Ask once, with one approval block, and wait for the yes, also when `credits.needed` is 0:

```text
Plan: <what will run>
Records: <how many, and from where>
Estimate: <needed> of <available> available credits (from the dry run)
Cap: --max-credits <the cap you will set>
Reply yes to run it.
```

- On `kenso workflows run`, always set `--max-credits` to the cap in the approval block.
- Out of credits (`sufficient: false` in the plan, or a run that stops because the credits ran out): stop, show what finished, and give the billing link, https://app.ken.so/<workspace id>/settings/billing. Never retry in a loop.

```bash
kenso credits quote --kind leads --count 200
kenso credits rate-card --action email_found
```

## 6. Sends

Sends, launches, CRM writes and schedule changes need a yes that names the campaign or the record set ("launch campaign 812", "update these 40 deals in the CRM"). A yes to a plan is not a yes to send. A delete, archive or remove runs with `--yes` only after the person said yes to that delete.

## 7. Workflows, signals and tools

- A **workflow** is a saved set of steps that runs on each record (an account, a person, a lead), started by hand, on a schedule or by a signal. The `workflows` skill builds one; its file loop is `kenso skill show workflows --reference files.md`.
- A **signal** is an event that starts a workflow: hiring, funding, a job change, a website visit, a reply. `kenso signals types` lists them; the `signals` skill watches for them.
- A **tool** is one command you run yourself (`kenso discover` finds it) or one MCP operation.

The first run of a workflow template. Check the file after every edit, and dry-run the run before the paid one. `--expected-hash` takes the hash `test` printed:

```bash
kenso workflow-templates list
kenso workflows init qualify --template <templateKey>
kenso workflows push qualify.workflow.json
kenso workflows check qualify.workflow.json --mode publish
kenso workflows test qualify.workflow.json --record account:<accountId>
kenso workflows push qualify.workflow.json --publish --expected-hash <definitionHash>
kenso workflows run qualify.workflow.json --ids ids.txt --max-credits <cap> --dry-run
kenso workflows run qualify.workflow.json --ids ids.txt --max-credits <cap> --wait --out results.csv --yes
```

A queued AI step can wait up to 15 minutes, longer than many coding agents let one command run. So run the `--wait` command in the background with no pipe and read its result when it ends, or add `--timeout 5m` and run the same command again while the summary's `waiting` is above 0: a rerun starts nothing again and rewrites the `--out` file. A run still queued or running is not a failure: say so in the final reply, with that command to check it.

## 8. Your own agent plan: kenso work

Every workspace has `kenso work`: it runs Kenso AI steps, each lead's campaign image included, on your own Claude or Codex plan, at no Kenso cost. A member picks My agent per kind in Settings > AI work. When most of an estimate is AI steps, name this to the person as an option before they approve.

```bash
kenso work status
```

It lists what waits for your agent, and answers `not_found` only where agent work is turned off for the workspace.

A sales script write Kenso starts for your agent waits there too, as Background AI (`background_ai`) items for the member who started it, whatever that kind is set to. Once they are answered, the write ends `succeeded` with the script document in its job `result`:

- `result.scriptId` is set: the server saved the draft. Open it with `call_scripts get` and create nothing.
- Otherwise no script is saved yet. To keep it, use Open in editor in the app, or `kenso call-scripts create` with `result.document` (not the whole `result`) as the body's `document` and `source` `written`.

## 9. The final reply

End every job with this reply, in this order:

```text
Outcome: <what ran, on how many records, what it produced>
Misses: <count and reason for each kind of miss, or none>
Links: <the app page> and <the results file>
Credits spent: <from the run summary's creditsCharged, or kenso credits usage --run <runId>>
Next: <the one next step you recommend>
```

## No Kenso account yet

These steps run on the Kenso MCP server, which signs in with a Kenso account. If the user has none, send them to https://app.ken.so/get-started to create one, then sign in when the agent asks.
