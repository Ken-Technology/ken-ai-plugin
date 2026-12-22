# Improvement Context

How to plan a new campaign from a prior campaign's learnings. It applies when the conversation carries `mode: "create"` with `prior_learnings`, `trigger: "analytics"`, or `analytics_context` (performance data from previous campaigns).

## Context object

```json
{
  "mode": "create",
  "trigger": "analytics",
  "source_skill": "manual",
  "prior_learnings": {
    "winning_angle": "Guarantee messaging with a case study proof point",
    "winning_metrics": {
      "reply_rate": 4.1,
      "positive_reply_rate": 1.6,
      "click_rate": 12.3
    },
    "failed_angles": ["ROI focus", "Cost savings"],
    "weak_spots": ["Email 3 replies", "Email 4 positive replies"],
    "successful_icp": "CEO, Founder, VP Marketing at B2B SaaS 51-500 employees",
    "recommendation": "Test guarantee angle with new ICPs or variations"
  },
  "source_plan": {
    "source_campaign_id": 12345,
    "test_variable": "Messaging Angle",
    "hypothesis": "Guarantee messaging reduces perceived risk"
  }
}
```

## Before you trust the numbers

Read the source campaign's results with these rules, or the plan learns the wrong lesson:

- **Replies are distinct contacts.** Count people who replied, not messages. Out-of-office is not a reply. Opens are never reported or used as a goal or a metric.
- **Check reply classification before blaming copy or targeting.** A campaign that looks dead may have interested replies filed as not interested, or out-of-office counted as replies. Read the replies before calling an angle a failure.
- **Check delivery before blaming copy.** Hard bounces above 5% of sends on a campaign mean a list or infrastructure problem: copy did not get a fair test. An inbox whose hard bounces pass 4% in 24 hours is stopped. Below about 100 sends, compare absolute counts, not rates.
- **A funding round is not a buying event.** If a "won" angle congratulated a raise, the win came from something else. Plan to what the money pays for (hiring, a launch, a new market).
- **Never invent a metric.** Every number in the new plan comes from the campaign's analytics or the user.

## Using the learnings

1. **Executive Summary** - lead with them: "Building on the guarantee test, where guarantee messaging outperformed ROI focus (4.1% vs 2.3% reply rate, 1.6% vs 0.5% positive reply rate), this plan tests the winning angle with new segments."
2. **Client Context** - list them under Past Learnings, one line each: "Email 3 drew almost no replies; its angle needs rework".
3. **Segments that build on winners** - split a winning sub-ICP into more granular segments; exclude an underperforming one or adjust its messaging. Apply winning messaging patterns across segments while tailoring proof points.

## Planning modes

- **Mode A: Refine sub-ICP segments** - keep the offer; add, remove, or adjust segments by which groups responded best. Goal: better targeting.
- **Mode B: Expand to new sub-ICPs** - keep the offer; add segments not yet targeted (new industries, titles, company stages). Goal: new responsive audiences.
- **Mode C: New offer or variable** - keep the winning segments; test a new offer, lead magnet, or campaign element, which may need a new campaign. Goal: better conversion with proven audiences.

## Failed angles

Do not repeat a messaging angle in `failed_angles` unless it is significantly modified. When you revisit similar territory, say why the approach differs and set a clear hypothesis for why this iteration will work.

## Workflow

1. Load the improvement context.
2. Read the source campaign's plan file: `knowledge(operation="list", tag="campaign-<source id>")`, then `knowledge(operation="get", file_id=...)`.
3. Check the numbers (Before you trust the numbers), then analyze winning and failed patterns.
4. Design the new plan with segments that build on them, and name the source in its metadata (`**Based On**`, `**Source Learnings**`).
5. Get approval, create the Draft campaign, store its plan.
6. Log the link on the source campaign (below).
7. Hand off to ken-search with the new campaign id.

## Logging the link

Add an entry to the `## Improvement log` section of the SOURCE campaign's plan file; its `file_id` and `version` are in the read from Workflow step 2. A section update replaces that heading's whole content, so send the existing entries plus the new one: `knowledge(operation="update", file_id=..., base_version=<version>, section={"heading": "Improvement log", "body": <all entries>})`. A stale `base_version` answers `version_conflict`: get the file again and redo it. Each entry is a `###` heading, since a `##` heading would end the section. Without Knowledge, show the entry in the conversation and say it is not saved:

```markdown
### {date}: New Plan Created Based on Learnings

**Trigger**: Performance analysis showed clear winner
**Decision**: Iterate on winning angle with new segment variations
**New Campaign**: {new_campaign_id} - {new campaign name}
**Test Variable**: Messaging refinement
```
