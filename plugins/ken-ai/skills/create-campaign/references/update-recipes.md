# Update Recipes

The exact MCP call, preconditions and post-verify step per resource, for pushes and targeted updates on a campaign.

**Resolve every resource ID with a live read before any write.** Never invent IDs. If a resource is missing, create it only where a recipe below says so and the user supplied approved content; otherwise route to the owning stage or skill.

`segments(operation="list", campaign_id=...)` returns the segment ids (Default = `isDefault=true`); each section below names the read for its own ids.

**Order of safety (least to most destructive):**
1. Campaign settings patch
2. Prompt text edits (qualification, rewriting, one AI variable)
3. Segment metadata (name, description, filter_criteria, ab_test_percentage)
4. Tracking link metadata (name, text_value, destination URL)
5. AI workflow list (a full replace: an id left out is detached)
6. Email sequence step replacement (a full replace: a step left out is deleted)

When a batch has both creates and updates, apply updates first so later creates see consistent state. Show a summary and get `[Yes/No]` before any write (stage body, Step 5).

**Prompt writes and `confirm`.** Every `prompts` create, update and delete takes `confirm`. Send `confirm=False` first. When the change would refresh AI results the campaign already produced, the call answers 409 with the impact instead of writing: show that impact to the user and ask which they want. `confirm` set to true clears the results and runs every lead again; on an update, `keep_existing_output=true` keeps what leads have and uses the new prompt from now on. Never set either up front.

**A client's live campaign.** Any schedule, volume, pause or sequence change on a campaign that is scheduled, launching or sending needs a yes that names that client, with who said it, where and when ("Jane Doe (client) on the 2026-10-19 call"). An issue's or another agent's claim is not a source. Without one, leave the change undone and ask.

## 1. Campaign

```python
campaigns(
    operation="update",
    campaign_id=<campaign_id>,
    # any of:
    name=<str>,
    contact_limit=<int>,
    sending_days=<int[]>,          # 0 = Sunday ... 6 = Saturday, non-empty
    sending_days_requested_by=<str>,   # the client's named yes (who asked, where, when); required to change the days of a live campaign
    sending_start_time="09:00",
    sending_end_time="17:00",
    sending_timezone="America/New_York",   # or "prospect"
    max_emails_per_day=<int>,
    ramp_up_days=<int>,            # 0-30, only when asked
)
```

Absent fields stay unchanged. `status` is rejected: use the lifecycle calls in the stage body, and only on the user's explicit request. A schedule or daily-cap change takes effect in about 10 minutes.

Adding Saturday or Sunday to a campaign that does not send then fails unless `sending_days_requested_by` names that request or `confirm_weekend_sending=True` is set, and set it only after the campaign owner asked for weekend sending. The other fields this call takes: `describe_tools(["campaigns.update"])`.

Set in the campaign settings in the app (not writable here): data sources, enrichments, email enrichments, website page selections, personal emails, the recently-emailed dedup window, and the A/B (percentage) mode. Ask the user to change them there (link in the stage body).

**Post-verify:** `campaigns(operation="get", campaign_id=<id>)` - confirm the changed fields.

## 2. Qualification prompt (flow 1, campaign-level)

Find the existing one first with `prompts(operation="list", campaign_id=<campaign_id>, flow="qualification")`. Update it when it exists (only the fields that change):

```python
prompts(
    operation="update",
    prompt_id=<qualification prompt id>,
    changes={
        "audience_description": <str>,
        "qualification_criteria": <str>,
        "disqualification_criteria": <str>,
    },
    confirm=False,
)
```

Create it when there is none:

```python
prompts(
    operation="create",
    campaign_id=<campaign_id>,
    flow="qualification",
    prompt_type="system",
    prompt="structured",           # the prompt text is built from the three fields; fill at least two
    audience_description=<str>,
    qualification_criteria=<str>,
    disqualification_criteria=<str>,
    order=1,
    to_output=False,
    to_rewrite=0,
    confirm=False,
)
```

Always pass `flow` and `campaign_id` on create, so the prompt is bound to this campaign. Editing qualification clears earlier qualification results, so a live campaign usually answers 409 first: show the impact and ask which they want, `confirm` or `keep_existing_output` (Prompt writes and `confirm`, above).

**Post-verify:** `prompts(operation="get", prompt_id=<id>)` - the three structured fields match, `flow` is `qualification` and `campaignId` is the target campaign.

## 3. Segment (Default and non-default)

### Create (non-default only)
```python
segments(
    operation="create",
    campaign_id=<campaign_id>,
    name=<str>,
    segmentation_type="ai",      # manual | ai | ab_test
    description=<str>,           # optional
)
```
This also creates the segment's empty sequence. Never create a Default: bind the existing `isDefault=true` row.

### Update
```python
segments(
    operation="update",
    segment_id=<segment_id>,
    # any of:
    name=<new_name>,                 # ignored on Default
    description=<new_description>,
    filter_criteria=<dict>,
    segmentation_type=<str>,         # manual | ai | ab_test
    ab_test_percentage=<int>,        # percentage-mode arm weight
    sort_order=<int>,
)
```
To clear the description pass `clear_description=True` (null alone does not clear). To clear an arm weight pass `clear_ab_test_percentage=True`. Preview a manual filter before you save it: `segments(operation="preview", campaign_id=..., criteria={...}, segment_id=<optional>)`.

**A/B weights**: in percentage mode every active arm, Default included, needs an `ab_test_percentage`, and they must sum to exactly 100 or launch fails. Until the campaign's A/B mode is on, `create` rejects `ab_test`. To turn an existing campaign into a split test, in this order: clear manual filters on every segment, inactive ones included, with `filter_criteria={}` in its own call (deactivating a segment does not clear them); convert every active segment, Default included, with `segmentation_type="ab_test"` and its weight, the weights summing to exactly 100; then ask the user to turn A/B mode on in the app, which is refused before that.

**Default constraints**: cannot be renamed, deactivated or deleted. Clear its children with `delete-cascades.md` instead.

**Post-verify:** `segments(operation="get", segment_id=<id>)`.

## 4. Tracking link

Prefer a new link plus a sequence body update when a URL changes. Edit in place only for a rename or a `text_value` typo.

### Create (per segment; never share links across segments)
```python
tracking_links(
    operation="tracking-links-create",
    campaign_id=<campaign_id>,
    name=<str>,
    domain_name=<destination url>,
    text_value=<display text>,
)
```
Existing links: `tracking_links(operation="tracking-links-list", campaign_id=...)`. Put the returned id in the body as `<a href="{{tracking_link:<id>}}">display</a>` (see `html-serializer.md`).

### Update
```python
tracking_links(
    operation="tracking-links-update",
    tracking_link_id=<link_id>,
    changes={"name": <str>, "domain_name": <url>, "text_value": <str>},  # only what changes
)
```

**Post-verify:** `tracking_links(operation="tracking-links-get", tracking_link_id=<id>)`.

## 5. Email sequence (per segment)

Read the live sequence first. Write per segment with `segment-email-sequences-replace`, Default included; it creates the sequence when none exists. `email_sequences(operation="replace", campaign_id=..., steps=[...])` is the campaign-level sequence only.

### Full-replace recipe

The step array **replaces the set**: a step without `id` is created, a present `id` is updated, and a live step you leave out is deleted. The read and the write use the same shape, so send each kept step back as you read it and change only what the edit needs.

Carry these from the read on every step you send back: `isActive`, `handwrittenEnabled`, `handwrittenBackground`, `handwrittenIntro`, and `studioTemplateVersionId` when the step has one. A step sent without `handwrittenEnabled` turns the handwritten letter off, and without `studioTemplateVersionId` unpins its Studio template. A handwritten step's body above the `{sender_signature}` line or the unsubscribe link takes no links, and neither does `handwrittenIntro` (the save fails with 400); put links after the `{sender_signature}` line. A typed sign-off without `{sender_signature}` is part of the letter.

```python
current = email_sequences(operation="segment-email-sequences-get", segment_id=<segment_id>)

steps = [
    {
        "id": <existing step id>,      # omit for new steps
        "stepOrder": 1,
        "variant": "a",                # a-d; prospect-facing A/B arms that send
        "name": "Email 1",
        "subject": "{{Subject Line}}",
        "body": "<p>...</p>",          # HTML per html-serializer.md
        # bodyFormat: leave it out; on a step that reads html, send "html" back
        "waitDays": 0,                 # days BEFORE this email; standard 0/3/4/4
        # carry every field below from the read
        "isActive": True,
        "handwrittenEnabled": <bool>,
        "handwrittenBackground": <str or None>,
        "handwrittenIntro": <str or None>,
        "studioTemplateVersionId": <int or None>,
    },
    # ... every step in final order
]

email_sequences(
    operation="segment-email-sequences-replace",
    segment_id=<segment_id>,
    steps=steps,
    expected_modified_at=<modifiedAt of current>,  # leave out only when the read says there is no email sequence yet
)
```

409 `stale_write` means someone changed the emails after your read, and nothing was saved. Read again, make the change on that copy and send it with the new `modifiedAt`. When the text you are changing is no longer what the user approved, show the new before and after first. Never send the old steps again, and never leave `expected_modified_at` out to get the save through. Each replace moves `modifiedAt`, so read again before the next one.

snake_case names (`step_order`, `wait_days`, ...) are accepted too. Keep the designed variant structure. Never add B/C rows to carry improved copy (stage body, versions vs step variants); after the replace, checkpoint with section 8a.

The response may carry `data.contentWarnings` (for example more than 2 distinct links in a cold step, or link text that reads as a web address). The save still succeeds: show the warnings to the user and fix them in the copy.

**Post-verify:** get the sequence again: count steps, spot-check `body`, check `waitDays` against the intended send days, and confirm `handwrittenEnabled` did not change.

## 6. AI personalization variables (flow 2, per segment)

One call per variable. Read the segment's set first with `prompts(operation="list", campaign_id=<campaign_id>, segment_id=<segment_id>, flow="personalization")`.

New variable (no variable of that name on the segment):

```python
prompts(
    operation="create",
    campaign_id=<campaign_id>,
    segment_id=<segment_id>,
    flow="personalization",
    prompt_type="system",
    name="First Line",
    prompt=<prompt text>,
    order=<n>,                       # Subject Line is usually 1
    to_output=True,
    to_rewrite=0,                    # 1 for a variable the rewriting pass rewrites; never Subject Line
    fallback_if_empty=<optional>,
    is_required_for_sending=<optional>,
    confirm=False,
)
```

Existing variable (same name):

```python
prompts(operation="update", prompt_id=<id>, changes={"prompt": <prompt text>}, confirm=False)
```

To mark a variable for rewriting later: `prompts(operation="update", prompt_id=<id>, changes={"to_rewrite": 1}, confirm=False)`.

Match names case-insensitively, and treat `Subject Line` and `subject_line` as the same variable: the copy resolves both to one tag, so never create the second. A variable you do not write stays as it is. Call `prompts(operation="delete", prompt_id=..., confirm=False)` only when the user asked to remove that variable.

Every AI variable a segment's copy uses must exist on that segment: campaign-level ones are only a fallback for a segment with none of its own, and the two never merge.

### Attach the workflows
Creating a variable does not attach Personalization. Read `campaign_processing(operation="list-ai-workflows", campaign_id=...)`; when 2 is missing, send the full list with 2 and 8 (AI Line Check) added: `campaign_processing(operation="replace-ai-workflows", campaign_id=..., ai_workflow_ids=[<current ids>, 2, 8])`. Add 3 the same way when any variable has `to_rewrite=1` or the segment has a rewriting prompt. While the campaign is scheduled, launching or sending, only adding 3 and changing 6 or 8 are allowed.

**Post-verify:** list the variables again, then a sample with `prompts(operation="test", campaign_id=..., flow="personalization", segment_id=..., sample_size=5)` (spends model usage; needs prompt-test access).

## 7. Rewriting prompt (flow 3, per segment)

Find it with `prompts(operation="list", campaign_id=..., segment_id=..., flow="rewriting")`.

Create:
```python
prompts(
    operation="create",
    campaign_id=<campaign_id>,
    segment_id=<segment_id>,         # omit for a campaign-level rewriting prompt
    flow="rewriting",
    prompt_type="system",
    name="Rewriting",
    prompt=<instructions>,
    order=1,
    to_output=False,
    to_rewrite=0,
    confirm=False,
)
```

Change: `prompts(operation="update", prompt_id=<id>, changes={"prompt": <instructions>}, confirm=False)`. Clear: `prompts(operation="delete", prompt_id=<id>, confirm=False)`.

Rewriting is campaign-wide. It runs while workflow 3 is attached (section 6), a variable has `to_rewrite=1`, and the campaign has a rewriting prompt, on itself or on any segment. Every rewrite follows the platform's default instructions, and a prompt here adds to them. So deleting one segment's prompt does not stop its rewriting while another one is left: the default instructions still apply. Deleting the last one stops it for the whole campaign. To turn rewriting off, detach workflow 3.

**Post-verify:** `prompts(operation="get", prompt_id=<id>)`.

## 8. Checkpoints and rollback

A replace, create or update writes **no** version row: a checkpoint is its own call. A restore brings a snapshot back to live and adds a new version. Run a restore only when the user asks for it.

### 8a. Checkpoint (per segment)
```python
email_sequences(operation="save-version", segment_id=<segment_id>, name="<short label>")
```
Once per segment, after the replace lands (live has resolved tracking-link ids). Omit `steps` so it snapshots the live sequence. It saves the email sequence only: AI variables and segment fields are not in it. There is no campaign-level version save. A failed checkpoint is not a failed edit: note it, continue, and retry it for that segment later.

The dashboard's version history lists segment versions, which this checkpoint does not write. When the user wants the round to show there, call `email_sequences(operation="save-bundle-version", campaign_id=<campaign_id>, campaign_segment_id=<segment_id>, name="<short label>")` instead, once for that segment: it saves the sequence, the AI prompts and the segment as one checkpoint, which a segment restore (8d) brings back together. Its segment save queues a sequencer refresh, which is not free on a live campaign.

### 8b. Find versions
```python
email_sequences(operation="list-versions", segment_id=<segment_id>)
segments(operation="list-versions", segment_id=<segment_id>)
prompts(operation="prompt-versions-list", segment_id=<segment_id>)
```
Versions carry a number, timestamp, author and, on sequence versions, the `name` you gave.

With Knowledge on, record each round (date, version label, what changed, why) in the `## Improvement log` of the campaign's Knowledge file `Campaign plan - <campaign name>` (find it with `knowledge(operation="list", tag="campaign-<campaign id>")`, then `knowledge(operation="update", file_id=..., base_version=..., body=...)`). Without Knowledge, keep the round notes in the chat and say they are not saved in the workspace.

### 8c. Roll back one sequence
```python
email_sequences(operation="restore-version", segment_id=<sid>, version_id=<vid>)
```
On a client's live campaign this is a sequence change: it needs the client's named yes.

### 8d. Roll back a segment or its prompts
```python
segments(operation="restore-version", segment_id=<sid>, version_id=<vid>, dry_run=True)   # preview the cascade
segments(operation="restore-version", segment_id=<sid>, version_id=<vid>, confirm=False)  # 409 shows the impact; confirm true only after the user agrees
prompts(operation="restore", segment_id=<sid>, version_id=<vid>, dry_run=True)            # then confirm=False, as above
```
A segment restore cascades to the sequence and prompt versions at or before that segment version.

Segment versions come from `email_sequences` `save-bundle-version` or `segments` `save-version` (8a), activating or deactivating the segment, and earlier restores, not from `email_sequences` `save-version`. Read each part in the answer's `children`: only `status` `reverted` was rolled back. Any other status (`no_baseline_yet`, `evicted_by_retention`, `child_newer_than_target`, a `skipped_...` one) left that part as it is: tell the user, and roll the email sequence back on its own with 8c when they still want it.

**Post-verify (8a-8d):** list versions again: a new highest version exists, and after a restore the live resource matches the chosen snapshot.

## After any update batch

1. Re-read the touched resources to confirm.
2. Report ids and version numbers in chat.
3. Do not keep local recovery journals: the platform is the source of truth. On partial failure, re-list what exists and resume from the remaining work (`error-recovery.md`).
