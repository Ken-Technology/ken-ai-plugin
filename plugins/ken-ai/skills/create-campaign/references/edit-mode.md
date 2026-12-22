# Edit Mode (Improvement Context)

When invoked with improvement context (`mode: "edit"`), edit or rewrite parts of a segment's existing strategy (the `## Strategy - <segment name>` section of the campaign plan file in Knowledge, or the strategy in the conversation without Knowledge) while preserving what works.

## Workflow

1. **Read the improvement context** - `trigger` is the source (`"analytics"` or `"feedback"`), and `improvement_instruction` holds the changes to make.
2. **Load the strategy** - `knowledge(operation="list", tag="campaign-<campaign id>")`, then `knowledge(operation="get", file_id=...)`, and take the `## Strategy - <segment name>` section. Keep the file's `version`.
3. **Set the zones** - what must not change (Preservation rules) and what to modify (Edit scopes).
4. **Apply scoped changes** - modify only those sections, in line with the client research.
5. **Show a diff** - before/after for each changed section, in the format below.
6. **Get approval** - wait for the user to confirm.
7. **Save** - `knowledge(operation="update", file_id=..., base_version=<version>, section={"heading": "Strategy - <segment name>", "body": <approved section>})`. A stale `base_version` answers `version_conflict`: get the file again and redo the edit. Without Knowledge, show the approved strategy and say it is not saved in the workspace.
8. **Cascade check** - tell the user which downstream stages to re-run.
9. **Log** - add a dated `###` entry to the plan file's `## Improvement log` (a section update replaces the whole section, so send the existing entries plus the new one).

## Edit scopes

| Scope | Action | What changes | Cascades to |
|-------|--------|--------------|-------------|
| "email sequence" | Rewrite email blueprints | Email Sequence section | email-copywriting for this segment, then email-review |
| "AI variables" | Update variable definitions | AI Personalization Variables | prompt-writer |
| "segment overview" | Update ICP, offer, goal, funnel type | Segment Overview | Consider the full per-segment loop (copy, review, prompt-writer) |
| "pivot angle" | Change the messaging angle | Several sections | email-copywriting and prompt-writer |
| "full rewrite" | Generate a new strategy | Everything | The full per-segment loop |

## Preservation rules

- **Always preserve (unless explicitly changing):** the ICP and segment definition (unless pivoting), available data sources and constraints, the funnel type (reply-based vs click-based), the core value proposition from the client research
- **Consider preserving:** the sequence structure when only the copy angle changes; AI variable names when their prompts already work
- **Safe to change:** email blueprints and goals, AI variable definitions, messaging angle and hooks, offer and CTA specifics

## Proposed-changes format

```markdown
## Proposed Changes to Strategy - <segment name>

### Email Sequence Section

**Before:**
Email 3:
- Goal: Re-engage with social proof
- Content: Share a case study relevant to their industry
- Delay: 3 days

**After:**
Email 3:
- Goal: Re-engage with a curiosity hook
- Content: Ask a thought-provoking question about their growth strategy, no case study yet
- Delay: 3 days

**Rationale:** Email 3 drew 40% fewer replies than Email 2 - the case study pitch may read as too salesy

### Cascade Impact
- email-copywriting: Email 3 needs rewriting - re-run it for this segment after approval
- prompt-writer: No changes needed (AI variable names unchanged)

---

Approve these changes? [Yes/No/Modify]
```

## Analytics-informed editing

When `analytics_context` is provided: `sequence_stats` shows which emails need strategic changes, `weak_spots` the specific areas to improve, and `sibling_comparison` what winning campaigns did.

Before you change the strategy, check the numbers: replies are distinct contacts and out-of-office is not a reply; read the reply classification before blaming copy or targeting; and check bounces (hard bounces above 5% of sends on the campaign mean delivery, not copy, is the problem). Below about 100 sends, compare absolute counts. Opens are never a signal.

- Few replies to Email 1 - strengthen the opening hook strategy.
- Replies stop after Email 2 - pivot the Email 3 strategy.
- Replies but few positive ones across all emails - a CTA or offer problem.
- A winning angle built on a funding round - a raise is not a buying event; find what really drove the replies.

## Feedback-informed editing

When `feedback_context` is provided:

- "Wrong angle" - pivot the messaging strategy.
- "Offer not resonating" - update the lead magnet and CTA strategy.
- "ICP mismatch" - update the Segment Overview.
- "Emails too long" - adjust the email blueprints.

## Cascade notifications

On a live campaign, the rewritten copy becomes a new version of the live steps (a full replace, then a saved version), never a new Variant B, and any sequence change on a client's live campaign needs a yes that names that client.

Tell the user: "Strategy updated in `## Strategy - <segment name>` of the campaign plan file. Downstream: [list]." Without Knowledge, say it is updated in the conversation only.
