# Knowledge prompts

A Knowledge prompt is one workspace prompt of a type, written once and used by every campaign it applies to. All operations are on the `knowledge_prompts` facade and need the `knowledge` flag; writes need Knowledge edit.

Use one for a rule that holds across campaigns ("never qualify agencies", "our replies never quote a price"). A rule for one campaign goes in that campaign's own prompt: the qualification and prompt writer playbooks of this skill (the playbook table in the knowledge-setup body).

## Who it applies to

`applies_to` lists up to 50 audiences: `{"kind": "everyone"}`, `{"kind": "tier", "tier": 2}` (an account tier, 1 to 10) or `{"kind": "segment", "segment_id": 55}` (a live segment of a live campaign). With no audience, the prompt runs only where an AI variable or a workflow step links it, which makes it a template.

For each lead the most specific prompt of a type wins: segment, then tier, then everyone. Ties go to the oldest.

## How each type reaches the work

| Type | Where it runs |
|---|---|
| `qualification` | Added after the campaign's own Qualification prompt. It adds rules; it never replaces the campaign's. |
| `scoring` | Added the same way to the lead-score question. |
| `personalization` | Added to the campaign's personalization prompt for every line written for that audience. An AI variable can also link one, which copies the body into the variable. |
| `replies` | Added to the reply agent's instructions, by the tier of the lead's account when a replies prompt applies to that tier, else Everyone. A segment replies prompt never runs. |
| `tiers` | Places accounts in the custom account tiers (see below). An account is placed by the tiers prompt applied to the tier it is in now, else by the Everyone one. Everyone or tiers only: a segment is refused. |
| `research` | Added to account research and to a workflow research step, by the account's tier, else Everyone. A segment research prompt never runs. |
| `stop_rules` | The hard limits and named competitors the why-not-now check reads. Everyone or tiers only. |

To see what a campaign actually resolves to, per segment and for leads with no segment: `knowledge_prompts(operation="campaign-resolution-list", campaign_id=...)`. `match` is `segment`, `everyone` or `none`, and `tierPrompts` names the tier prompt that beats the Everyone prompt for each tier.

## Read

- All: `knowledge_prompts(operation="list")`, or `type="qualification"` for one type. Each has `appliesTo`, `tierDescriptions` (tiers prompts) and `usedIn`: the linked AI variables (`ai_variable`) and workflow steps (`workflow_step`), each `synced` (its text equals the body) or `edited` (changed where it lives).
- One: `knowledge_prompts(operation="get", knowledge_prompt_id=...)`.

## Change one

1. Read it with `get` and look at `usedIn`.
2. Tell the person what the change reaches before you save: the campaigns and segments it applies to, and every synced AI variable and draft workflow step it will rewrite. Edited uses keep their own text. Published workflow versions never change.
3. When a synced variable belongs to a live client campaign, the change alters what that campaign sends: it needs a yes that names that client, with where and when they said it.
4. Save: `knowledge_prompts(operation="update", knowledge_prompt_id=..., body="...")`. Any of `name`, `type`, `body`, `model` (`cheap`, `balanced`, `smart`), `applies_to` (replaces the list; `[]` clears it) and `tier_descriptions`. Report the `syncedRows` and `syncedSteps` it rewrote.
5. Clearing the body is refused while synced uses run it.

Create: `knowledge_prompts(operation="create", name="Agency exclusion", type="qualification", body="...", applies_to=[{"kind": "everyone"}])`. Body up to 20,000 characters: short, plain rules a model can check against the lead's data (the qualification guide's data limits apply).

Delete only when the person asked: `knowledge_prompts(operation="delete", knowledge_prompt_id=...)`. The prompt stops running everywhere, and linked AI variables keep their text and read as unlinked. `knowledge_prompts(operation="restore", knowledge_prompt_id=...)` brings it and its links back.

## Link an AI variable

- Link: `prompts(operation="link-knowledge-prompt", prompt_id=<AI variable id>, knowledge_prompt_id=...)`. The variable is a personalization prompt of a campaign (`prompts(operation="list", campaign_id=..., segment_id=...)` finds it). Linking copies the body into it, so it starts synced, and linking an edited variable again reverts it to the body. The Knowledge prompt must have text. Needs campaign edit.
- Unlink: `prompts(operation="unlink-knowledge-prompt", prompt_id=...)`. The variable keeps its current text.

Linking changes the variable's text, so the same yes rule as step 3 applies on a live client campaign.

## Account tiers with a tiers prompt

With custom tiers on (`account_signals(operation="account-tiers-get")` shows `placement` `prompt`), a tiers prompt puts each account in the tier whose description fits it best, with the body as instructions. `tierPromptId` on the ladder names the Everyone tiers prompt.

- Tier descriptions: `tier_descriptions=[{"tier": 1, "text": "Who belongs in Tier 1"}, ...]`, each tier once, up to 1,000 characters. Only a tiers prompt takes them; an update replaces the list.
- Describe who belongs with what the account data shows (industry, size, signals Kenso records). Funding alone is not a buying event: do not make a recent round the reason an account is Tier 1.
- Saving the ladder or the prompt never moves an account by itself; the tiers apply at each account's next move.

## Errors

- 404 on every call: Knowledge is off for the workspace (the knowledge-setup body, Step 0).
- 400 on `applies_to`: a segment that is not live, a tier outside 1 to 10, or a segment on a tiers or stop_rules prompt.
- 403: the person lacks Knowledge edit (or campaign edit for a link). Ask a workspace admin.
