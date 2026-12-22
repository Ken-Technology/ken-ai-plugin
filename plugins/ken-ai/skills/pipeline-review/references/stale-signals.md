# Stale signals: how to read them

## Days in stage

Measured from `stageChangedAt` to today, against the thresholds in SKILL.md, Step 2.
`opportunities(operation="get-stage-history", opportunity_id=77)` shows how long the deal sat in each stage before (`durationSeconds` per entry), which tells a deal that keeps sliding back from one that is new to its stage.

## Close date passed

`closeDate` before today on an open deal. Always flag it, on its own: the forecast is wrong until someone moves the date or closes the deal.

## No recent activity

`lastActivityAt`, which `stale_days` reads, is the latest of `stageChangedAt`, `updatedAt` and the newest timeline entry on the deal or its account. It does not see touches, threads or meetings, so read those for the deals `stale_days` returns. Activity is any of:

- a touch sent, or a person's touch approved (`account_touches` list),
- an email or LinkedIn message either way (`threads` list, `direction` and the newest message time),
- a meeting held or booked (`meetings` list),
- an entry on the account's timeline (`accounts` activity).

Who wrote last matters. When the contact wrote last and nobody answered, the next action is a reply, not a nudge.

## Stage does not match what happened

| Stage | Mismatch |
|---|---|
| `meeting_booked` | no upcoming meeting on the account, or the meeting was cancelled |
| `meeting_held` | the only meeting was cancelled, or is still in the future |
| `qualified`, `proposal` | no meeting ever held on the account |
| any open stage | the contact asked not to be contacted, or the account is paused or not a fit |

## Late stage with no amount

`amount` empty at `proposal` or later, or on any stage the user treats as forecast. Never fill it in yourself: ask the owner, or let `fill-details` set it only if the context states it.

## Stale or watch

- **Stale**: the close date passed, or two or more signals.
- **Watch**: one signal.

Order the stale list by amount, largest first, then by days in stage.

- Report the deals with no activity since creation (often one old import) as their own line.
- Propose closing or re-engaging each nurture deal nobody touched for two months, never leaving it.
- Commitments made on calls that were never written down are the most common lost deal. A deal with a meeting held and no next step is the first to flag.
