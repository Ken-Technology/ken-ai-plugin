# Live Prompt Test Reference

Details for Task 5 of the prompt writer playbook (`references/prompt-writer.md`): testing saved prompts on real contacts, reading the response, judging outputs and revising.

## When it runs

All of these hold:
- the segment's AI variables are saved, with at least one `to_output: true` prompt;
- the segment has contacts the test can sample;
- the user did not ask to skip testing.

Otherwise skip it, say why, and tell the user to re-test once contacts are imported.

## The call

```
prompts(operation="test", campaign_id=..., flow="personalization", sample_size=5, segment_id=...)
```

- `sample_size` 5 per round (1-100 allowed). Maximum 3 rounds. Each call runs the AI on real contacts, which counts toward the plan's AI limit; without one it is free, except on Free past 20 samples a day.
- The test needs the Ask permission. A refusal for that reason means the user lacks it: say so and stop testing.
- Without `segment_id` the default segment is tested.
- Each call draws contacts of the segment at random, the ones ready for personalization first. When the segment has fewer than `sample_size`, it draws from the default segment instead. To keep a contact out of the next round, pass its id in `exclude_contact_ids`.
- With the Rewriting workflow (3) on, the same call rewrites the lines, even with no rewriting prompt saved and no variable marked `to_rewrite`. Real leads need both, so save them before you test.
- To compare a model, pass `model_overrides={"personalization": {"model": "<name>"}}` with a name from `models(operation="ai-supported-models", flow="Personalization")`. The override applies to this test only.

## Response

```
successCount, failureCount, returnedSampleSize
usageSummary: averageInputTokens, averageOutputTokens, totalEstimatedCostUsd, averageEstimatedCostUsd
samples[]: contactId, fullName, title, companyName, segmentName, success, errorMessage,
           personalizationOutputs[] {name, value},
           rewritingOutputs[] {name, value} (when rewriting ran),
           finalOutputs[] {name, value} (what reaches the contact),
           isQualified, qualificationResponse (qualification tests),
           matchedSegmentName, segmentationReasoning (segmentation tests)
```

- Judge each sample's **`finalOutputs`**, mapped to variables by `name`. Only `to_output: true` prompts appear. When rewriting did not run, they equal the sample's `personalizationOutputs`.
- A sample with `success: false` is a transport or model failure, not a prompt verdict (`errorMessage` says which). If every sample failed, do not claim success; surface the failures.
- The response also names the provider and model each sample ran on. Vendor names never reach clients: keep them out of anything a client reads.

## Judging outputs

| Criterion | Question | Check |
|-----------|----------|-------|
| Natural | Does it sound like a human wrote it? | No robotic patterns |
| Contextual | Does it fit the email sequence flow? | Matches tone and style |
| Relevant | Does it use the contact's real data? | References their LinkedIn or company |
| Constrained | Does it follow length and format rules? | Word counts, no emojis, `PS: ` |
| Fallback | Did missing data degrade gracefully? | No blank or error output |

**Scoring:** Pass = 5/5 samples acceptable. Minor = 3-4/5. Major = fewer than 3/5, or a systemic problem.

### Quality thresholds

| Variable | Max length | Required elements |
|----------|------------|-------------------|
| Subject Line | 6 words (ideally 3-4) | Specific detail, no emojis |
| First Line | 20 words | Hook, personalization, no greeting |
| PS Line | 2 sentences | Personal detail, starts with `PS: ` |
| Body variable | Varies | Relevant to context |

### Issue patterns

| Issue | Detection | Severity | Fix |
|-------|-----------|----------|-----|
| Generic output | "I noticed you work at a company" pattern | Major | Name the LinkedIn or website fields to use: "Reference a specific detail from their LinkedIn profile, such as their current role, past experience, or listed skills" |
| Wrong data source | References news, funding, events | Major | Remove it; substitute a valid source |
| Too long | Subject over 6 words, first line over 20 | Minor | "MUST be under X words. Count your words before outputting." |
| Forced connection | "We went to the same school" | Major | "Never assume shared schools, connections or history" |
| Missing fallback | Blank or error output | Major | Add an explicit fallback line, and consider `fallback_if_empty` on the variable |
| Repetitive | Same phrase for 3+ contacts | Minor | "Vary your approach for each contact. Don't reuse the same structure or phrases." |
| Off-tone | Clashes with the sequence style | Minor | Point the prompt at the sequence's tone explicitly |
| "I noticed / I saw" opener | Starts with "I noticed you" or "I saw that" | Minor | "Never start with 'I noticed' or 'I saw' - state the observation directly" |

Five samples cannot show repetition across a campaign. Once a prompt has 15 or more outputs for one campaign (a bigger test run, or the first lines it generated for the segment), pass them all to `email_copy(operation="check-sameness", texts=[...])`. A `reject` finding (half the lines on one two-word opener, a third on one three-word opener, or 30% near or exact copies) is a Major issue in the prompt, a `flag` is Minor: fix the prompt and regenerate, never edit single lines.

## Revision loop (max 3 rounds)

1. All pass: done. Minor: a targeted fix in the prompt causing it. Major: find the pattern across failures and rewrite the affected prompts.
2. Re-save only the prompts you changed: `prompts(operation="update", prompt_id=..., changes={"prompt": "..."}, confirm=false)`; the other fields keep their values. A new variable is a create, and a 409 is handled as in playbook Task 4a.
3. Re-run the test with `sample_size=5`.
4. After round 3 still failing: leave the best version saved, warn the user, and recommend a manual review.

Minor fixes (length limits, small wording) need no new approval. Changing data sources or restructuring variables does.

## Other flows

The same call tests two other flows. Both are campaign-wide: the contacts come from any segment, and a `segment_id` is refused, so leave it out.
- **Qualification** (`flow="qualification"`): judge each sample yourself, `isQualified` against that contact's data. Qualification is assistive, not definitive. If accuracy is weak, sharpen the qualification and disqualification criteria.
- **Segmentation** (`flow="segmentation"`): check each `matchedSegmentName` against the contact's attributes and the edge cases between segments.

Both run on a platform-fixed model, so a model change does nothing there.

## Round summary (chat)

```markdown
## Prompt test - Round N

**Status**: PASS / MINOR / MAJOR
**Contacts**: 5 | Pass rate: X/5

| Contact | Variable | finalOutput (short) | Eval |
|---------|----------|---------------------|------|
| ... | Subject Line | "..." | pass/fail |

**Issues / fixes applied**: ...
**Next**: re-test | done | need your call
```

## Errors

| Error | Action |
|-------|--------|
| Too few contacts to sample | Lower `sample_size` to the number the error names. With none, skip the test (the prompts stay saved) and ask the user to import contacts, then re-test |
| Every sample failed | Do not claim success; surface the failures; ask for review |
| Rate limit | Wait about 30 seconds, retry once, then stop with a warning |
| Timeout | Retry once with a smaller `sample_size` (5 to 3), then stop with a warning |
| Auth, permission, `plan_limit` or `billing` | Surface `error.message` and `error.recovery.summary`; never retry blindly |
