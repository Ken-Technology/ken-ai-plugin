# Writing a workflow in plain steps

A workflow can carry the words a person wrote: a When line and numbered steps, each mapped to the engine steps it became. You write those words with the user, turn each step into engine steps, and send the definition.

`workflows(operation="brief", client_id=...)` returns this guide (`authoring`) with what you need to use it: the step and trigger types this workspace can use (`stepTypes`, `triggers`), the plain block's JSON Schema (`plainSchema`), examples that validate (`examples`), and the workspace's Slack connection, campaigns with their segments, and secret names (`workspace`). Pass `types=["ai.qualify@1", "logic.filter@1"]` for the full schema of each type you will use, and `workflow_id=12` to change an existing workflow (`current` is its definition, `currentDraftVersion` its draft revision). Add `"format"` to `include` for the full definition format, or open `references/definition-format.md`.

## The plain block

The definition's `plain` key holds the words. The engine never runs them and the definition hash leaves them out, so rewording a step needs no new test.

```json
"plain": {
  "when": { "id": "when", "text": "Every Monday, find founders of US software companies in Kenso Search", "compiledTo": ["trigger"] },
  "steps": [
    { "id": "p1", "text": "Score each person on whether their company raised a Series A", "compiledTo": ["qualify"], "summary": "Fit score 0 to 100." },
    { "id": "p2", "text": "Keep only people scoring 70 or more", "compiledTo": ["fit"] }
  ]
}
```

- `id`: `p1`, `p2`, ... in the order written, never changed and never reused. The When line's id is `when`.
- `text`: the person's words. Edit them only when the person changes what they want.
- `compiledTo`: the engine ids the step became. The When line maps to `trigger` (and any `additionalTriggers` ids), a step to `steps[].id` values. An engine id belongs to at most one plain step. Empty or absent means not compiled yet.
- `summary`: one line on what the engine steps do, in your words.
- `pinned`: `true` when the step's config was written by hand (see Pinning).
- `mode`: `compiled` (the default) or `judgment` (see Judgment).
- `titles`, `description`, `whenSummary` (on `plain` itself): Kenso's record of which words it generated and from which settings. Leave them as they are; a definition without them saves the same.

`steps` order is the order the person reads; the engine order stays in `steps[].next`.

## The loop

1. Call `workflows(operation="brief", client_id=...)`. Read `authoring`, `examples` and `workspace`.
2. Write the plain steps with the user: one action per step, in order, in their words, with their numbers, countries and titles exactly as they gave them. Before any JSON, ask about what they did not say (what starts it, who qualifies, who to contact, what to send). Use only the `triggers` and `stepTypes` the brief lists. `SKILL.md` has the interview, the availability check and the requirement map.
3. Create the outline: `workflows(operation="create", client_id=..., definition=...)` with the trigger, the limits, the whole plain block and the engine steps of step 1 only. The When line and step 1 carry `compiledTo`; the other plain steps have none yet.
4. Fill one plain step per save: `workflows(operation="update", client_id=..., workflow_id=..., base_version=..., patch=[...])` adds its engine steps (ask for `types` details and copy each type's `example` input), links them through `next`, and sets the plain step's `compiledTo` and `summary`. A step's `title` says only what its settings do. Tell the user each step as it lands.
5. `workflows(operation="validate", client_id=..., workflow_id=...)`. Fix every error the issues name (path, code, fix) and validate again.
6. Test on one record that should pass every filter: `workflow_builder(operation="test", client_id=..., workflow_id=..., record_type="person", record_id=...)`. Without a record it uses the newest one of the trigger's type. A run that stops at a filter is not a pass: read it with `workflow_runs(operation="get", client_id=..., run_id=...)` and check that the last step ran. `pinned_outputs={"qualify": {"score": 85, "fit": true, "reasons": ["Series A in March"]}}` stands in for a step's output, so you can re-run the later steps for free while you fix them. Pinned steps count as untested: finish with one test without pins.
7. Publish on the user's yes, after they have seen which step enforces each thing they asked for, the estimate and the spend limit (`SKILL.md`, Publish): `workflows(operation="publish", client_id=..., workflow_id=...)`.

A step Kenso's types cannot express (or that the user wrote as code) stays a `code.run@1` step, pinned. A step the user asks Ken to decide each time is a judgment step.

## Canonical shapes

Validate and the app read these shapes back as the plain steps they came from.

- **A fit filter** ("keep only good fits", "only if they score 70 or more"): an `ai.qualify@1` step, then `logic.filter@1` with `"when": "{{qualify.score}} >= 70"`, where `qualify` is the qualify step's id. Use 70 when the person names no number.
- **Segments** ("split them into technical founders and everyone else"): one `logic.branch@1` whose `branches` are the segments in the order the person listed them, each with a `label` (the segment's name) and a `when`, and an `else` arm last for everyone else. Each arm's `next` lists that segment's steps. Never chain several branches or filters for one split.
- **Adding a person to a campaign** ("add the technical founders to the Q1 campaign"): what the run is about picks the step. Ask for that step with `types` before you write it, take `campaignId` from `workspace.campaigns`, and ask which campaign when the person did not name one.
  - A person or lead run: `person.add_to_campaign@1`, with `segment` a name from that campaign's `segments[].name` (left out, the default segment).
  - A run about no record (a schedule or webhook looping over what an earlier step fetched): `campaign.add_lead@1` for each one, never `person.add_to_campaign@1`.
  - `campaign.add_person@1` is only for the people `trigger.linkedin_post_engagement@2` finds.
- **Only run if** ("post to Slack only if they found an email"): the step's own `when`, for example `"{{find_email.email}} != null"`. A filter ends the run; a `when` skips one step.
- **One plain step, several engine steps**: list every id in `compiledTo` (a segment step maps to its branch and each arm's steps).

## Pinning

Set `"pinned": true` on a plain step whose engine config was written by hand: in the Advanced editor, through the MCP or the CLI, as raw JSON (an `http.request@1` to the customer's own API, a CRM field map), and always when it maps to a `code.run@1` step. Kenso never recompiles a pinned step; its text only describes it.

## Judgment

`"mode": "judgment"` is a step the agent decides on each run: one `ai.agent@1` step whose `instructions` are the step's text. Give it a `returns` JSON schema when a later step reads its answer (`{{judge.result.likely}}`), and only the `tools` it needs (reading web pages, Kenso Search companies or people: `types=["ai.agent@1"]` lists their names). It costs per run like any agent step (its tier), so use compiled steps when the rule is fixed.

## Secrets

Never put a secret value in a definition, in a step's text or in this chat. A definition names it: `{{secrets.NAME}}` in `http.request@1` headers, plain `NAME` in the `secrets` list of a `code.run@1` step (the code reads it as an environment variable). `workspace.secrets` lists the names the workspace has. When one is missing, ask the user to add it in the app (Settings > Integrations > Secrets) and give you only its name. The MCP cannot create, rotate or delete secrets, so a value never passes through the chat.

## Costs

The brief, writing the definition yourself, create, update and validate cost nothing. A test runs live steps (lookups, enrichment, AI) for real and charges them like any run; simulated steps (sends, CRM writes, Slack posts) and pinned outputs cost nothing. A live workflow charges its steps on each run, within its `limits`.
