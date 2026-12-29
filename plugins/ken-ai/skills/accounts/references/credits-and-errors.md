# Accounts: credits and errors

What each step of the Accounts loop costs, and what to do when a call fails.

## Credits

AI work counts toward the plan's AI limit, or costs credits on a plan without one. Web pages, web searches and emails found cost credits on every plan.

| What | Cost |
|---|---|
| Adding accounts | free; with research on, each new account starts a research run |
| A research run | its AI work, plus credits for each web page or search it reads |
| A committee mapping run | its AI work |
| A touch plan | the AI work of the step titles |
| Drafting or rewriting a touch (`draft`, `rewrite`) | its AI work |
| Grading a touch (`feedback`) | free |
| A signals scan | free; the news source is billed like any web search |
| An email find | each email found, at the rate card's price |
| A hand-off brief (`handoff-brief`) | free: nothing is sent or charged |

At the AI limit, or out of credits on a plan without one, a research or mapping run waits and resumes when there is room. On a plan with an AI limit, research goes on without credits and skips the web pages it can't pay for.

## Errors

| Symptom | Meaning | Do |
|---|---|---|
| An operation is missing, or 404 on every id | its flag is off for this workspace | skip that step and tell the user |
| `domain_taken` | another account owns the domain | use the `accountId` it names |
| `pinned_by_user` | a person set that field | ask the user before `overwrite_pinned=True` |
| 409 `account_merged` | the account was merged | use `error.details[].mergedIntoId` |
| `committee_run_active` | a mapping run is open | follow that run with run-get |
| `run_not_finding` | the run already moved on | do not resend candidates |
| `previously_removed` | a person removed that stakeholder | ask the user before `force=True` |
| `invalid_transition` | the touch is past that status | read it with get |
| 422 `guardrail_violation` | a Contact limits guardrail | move the due time to `nextAllowedAt` |
| `channel_unavailable` on a hand-off | Slack or the CRM is not connected for it | offer email instead |
| `duplicate_handoff` | the same hand-off just went out | do not retry |
| `delivery_failed` on a hand-off | nothing recorded, but it may have gone out | ask the user before retrying |
| 402 | not enough credits | tell the user to add credits |
| 503 `context_unavailable` on draft | the account could not be read yet | retry in a minute |
| a scan source `failed` | that one source did not answer | retry the account later; the other sources stored their signals |
