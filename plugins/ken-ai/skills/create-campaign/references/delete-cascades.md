# Delete Cascades

Run a delete only on the user's explicit request.

## Confirmation gates (required, non-skippable)

| Scope | Gate |
|-------|------|
| Single resource (one prompt, one tracking link) | `[Yes/No]` on a summary row. |
| Segment and its resources (cascade) | `[Yes/No]` on the full cascade preview. Show every child ID that will be deleted. |
| **Entire campaign** | The user must **type the campaign name exactly**. No shortcut, no force bypass, no bare "yes". |
| Anything on a client's live campaign (scheduled, launching or sending) | Also a yes that names that client, with who said it, where and when. Deleting a sequence there stops sends: it is a sequence change. |

Print the full summary table first, then ask: the user must see what will be deleted before choosing.

## Resolve IDs from the live platform (always)

```
campaigns(operation="get", campaign_id=...)
segments(operation="list", campaign_id=...)
prompts(operation="list", campaign_id=...)
tracking_links(operation="tracking-links-list", campaign_id=...)
# per segment:
email_sequences(operation="segment-email-sequences-get", segment_id=...)
prompts(operation="list", campaign_id=..., segment_id=..., flow="personalization")
prompts(operation="list", campaign_id=..., segment_id=..., flow="rewriting")
```

The Default segment is the row with `isDefault=true`. The qualification brief sits at campaign level and goes only in a full-campaign cascade.

## Before you delete

- Treat every delete here as final.
- To keep a segment but stop using it, prefer `segments(operation="deactivate", segment_id=...)`.
- `email_sequences(operation="segment-email-sequences-delete", segment_id=...)` deletes a segment's sequence. `email_sequences(operation="delete", campaign_id=...)` is the campaign-level sequence only.
- A 409 with an impact preview on `prompts(operation="delete", prompt_id=..., confirm=False)` means the delete would refresh cached AI results: show it and re-send with `confirm` set to true only after the user agrees.

AI variables are deleted one at a time, and only the ones the user asked to remove.

## Order of cascades (locked)

Delete children before parents, so analytics never see orphans mid-flight.

### Single segment cascade (non-default)

1. **Email sequence** (stops in-flight sends first): `email_sequences(operation="segment-email-sequences-delete", segment_id=<segment_id>)`
2. **AI variables**: `prompts(operation="delete", prompt_id=<id>, confirm=False)` for each `personalization` prompt with this `segmentId`
3. **Rewriting prompt** with this `segmentId`, when there is one: `prompts(operation="delete", prompt_id=<id>, confirm=False)`
4. **Tracking links** used only by this segment's sequence: `tracking_links(operation="tracking-links-delete", tracking_link_id=<id>)` for each
5. **Segment**: `segments(operation="delete", segment_id=<segment_id>)`
6. **Confirm** with a re-list: the segment, its prompts, and its links are gone.

### Default segment cascade (`isDefault=true`)

Steps 1-4 above (sequence, AI variables, rewriting prompt, tracking links), only when the user explicitly asks. **Never delete the Default row**: the platform refuses it. After its children are gone, Default has no sequence until new approved copy is written with `email_sequences(operation="segment-email-sequences-replace", segment_id=..., steps=[...])`.

### Full campaign cascade

Requires the typed-campaign-name gate (the exact current name from `campaigns(operation="get")`), and on a campaign that is scheduled, launching or sending the client's named yes too. Then:

1. Run the single segment cascade (steps 1-5) for every non-default segment.
2. Run the Default cascade (steps 1-4, no segment delete).
3. **Qualification brief**, scoring criteria included: `campaigns(operation="delete-qualification-brief", campaign_id=<campaign_id>, confirm=False)`
4. **Campaign**: `campaigns(operation="delete", campaign_id=<campaign_id>)`
5. **Confirm** with list/get, and list the deleted ids in chat.

With Knowledge on, the campaign's Knowledge file (`Campaign plan - <campaign name>`) stays: it is the record of what the campaign was. Delete it only when the user asks, in the app.

## Parallel ordering

Inside one cascade, steps 1-4 can run in parallel; the segment delete waits for its sequence delete. Across segments, cascades can run in parallel, each keeping its internal order.

If a step fails, stop that cascade, re-list the remaining resources, and report which step failed so the user can retry from a clean partial state (`error-recovery.md`).

## Refuse list

| Scenario | Response |
|----------|----------|
| Campaign delete without the typed name | Refuse. "Type the campaign name exactly to confirm." |
| Delete targeting the Default segment row | Refuse. "The Default segment cannot be deleted; clear its children instead." |
| Required ID missing from live reads | Refuse. "No live ID for <resource>. Look it up first, then retry." |
| Delete on a client's live campaign without a yes that names the client | Refuse. Ask for the client's yes and its source. |
| A prior run left partial deletes | Warn. Show the remaining live inventory and ask before continuing. |
