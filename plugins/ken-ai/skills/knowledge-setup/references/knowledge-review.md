# Knowledge Review

Ken, members and agents propose changes to Knowledge as suggestions, and a person with edit rights accepts or dismisses each one in Review, except the facts Kenso's own rules settle (What waits in Review). Every change, proposed or live, lands in the change log, and most can be undone. All of these operations need the `knowledge` flag; the links to Review and the change log are in the knowledge-setup body.

## The rule: a person decides

You summarize and recommend. A person decides.

- Accept or dismiss only after an explicit yes for those suggestions. A yes to "the three pricing ones" covers those three, not the rest of the queue.
- Say which ones you would accept and why, and which look wrong (a fact without a source, a claim that contradicts a newer one, a guess about a person).
- Where facts settle by themselves (What waits in Review), Kenso's rules decide most facts without a person. Your own accept or dismiss still needs the yes.
- Change the review mode, the spot-check rate or the auto-approve pause only on a workspace admin's yes. The operations refuse anyone else with 403.

## What waits in Review

The workspace's review mode decides what goes live by itself. Read it with `knowledge_review(operation="settings-get")`: `reviewMode`, `spotCheckRate` (0 to 1), `autoApprovePaused` with `autoApprovePausedUntil` and `autoApprovePausedReason`, `retentionMonths` and `canEdit`.

| Mode | What waits for a person |
|---|---|
| `review_all` | Everything. |
| `exceptions` (the default) | Pricing and commercial terms, a person's own preferences, and company-wide facts and files. Facts from the workspace's own website, social posts or picked Notion pages go live, unless they are about its products, proof or competitors. The rest goes live once Kenso's checks pass, with undo. A skill Ken drafts is added too, private and off until its owner turns it on. |
| `auto` | Pricing. Company-wide changes and preferences go live too, except while the auto-approve pause holds. A share of them (the spot-check rate) comes back to Review as spot checks. |

Kenso is switching every workspace to facts that settle by themselves, without a person. There the table stays the rule for changes to files, and under `exceptions` and `auto` where a fact's text came from decides the fact:

- **The workspace's own words** go live as company-wide facts, prices, products, proof and competitors included: its website, its social posts, the text of its picked Notion pages, and files a person uploaded.
- **What someone else said** in a reply, a call, mail, a Notion comment or an imported transcript, or what research found, goes live only on that account, deal or person, with its source label, and never becomes a company-wide fact. A price in it is what they said, not the workspace's price: never quote it as the workspace's own, and never move it to a company file without a person's yes.
- **Still for a person:** file changes and preferences as the table says; a fact Kenso's checks could not run on; what is new in a call edited after someone decided on its facts; and a company-wide fact whose text may mix the workspace's words with someone else's, such as one from a file an agent uploaded (yours included) or from a Notion page with an AI meeting note in it. Under `auto`, the pause also holds company-wide prices, products, proof and competitors.
- A fact whose text names its end ("until 30 November 2026") stops holding on that day, and a newer value from the same source replaces the older one (`fact_replaced` in the change log).
- **Facts that already wait** settle in the nightly pass, which shows in the change log as Ken's. It accepts those the rule lets go live. It dismisses an outsider's words about the workspace itself, and a fact read from a version of a website page that Kenso has read past, and retires their facts. A fact from a changed page waits until Kenso has read the new version, a company-wide Notion fact that waited before the switch stays for a person, and so does a suggestion a person or an agent put back in Review.

No tool says which rule a workspace is on. A `fact_replaced` change shows that facts settle by themselves there; a price from the workspace's own website that waits in Review for days, under `exceptions` or `auto`, points to the old rule. When neither shows, report what waits now with each suggestion's `reason`.

Kenso pauses auto-approve by itself when people reject too many spot checks in Review. A dismissal through these tools does not count toward that.

To change the mode or rate (admins): `knowledge_review(operation="settings-update", review_mode="exceptions")`, or `spot_check_rate=0.1`. To lift the pause after an admin agreed: `knowledge_review(operation="settings-update", auto_approve_paused=false)`. Only `false` is accepted.

## Read the queue

1. Count: `knowledge_review(operation="suggestion-counts")` returns `pendingCount`.
2. List: `knowledge_review(operation="suggestion-list", status="pending", limit=50)`. Filters: `kind` (`change`, `addition`, `new_file`, `fact`), `file_id`, `folder_id`, `account_id`, `source_type` with `source_ref` (one source), `is_spot_check`. Pass `pagination.nextCursor` back unchanged for the next page.
3. One suggestion in full: `knowledge_review(operation="suggestion-get", suggestion_id=...)`, with its old and new text, file name, facts, source and author.

Summarize per file and per source, oldest first: how many, what each says in one line, where it came from, and your recommendation. Where facts settle by themselves, name the waiting facts the nightly pass will settle and recommend on the rest. Never paste whole bodies back.

## Decide

- Accept one: `knowledge_review(operation="suggestion-accept", suggestion_id=...)`. 409 `invalid_state` means it was already decided, or (code `superseded`) its file changed so the text no longer applies: read the file again and propose the change fresh.
- Dismiss one: `knowledge_review(operation="suggestion-dismiss", suggestion_id=..., reason="Pricing changed in October")`. The reason goes to the change log. A fact suggestion that you or a person dismissed cannot be undone.
- Accept everything from one file or one source, after the person saw the summary and said yes to all of it: `knowledge_review(operation="suggestion-bulk-accept", file_id=...)`, or `source_type=` with `source_ref=`, not both. Up to 200 per call, oldest first. Call again while `hasMore` is true and report `accepted`, `superseded` and `failed`.
- A 403 on a decision means the person cannot edit that file or folder: ask a workspace admin. A new suggestion would not help.

## Propose a change yourself

When you may not change a file (`canEdit` is false, or a write answered 403 forbidden), propose it:

- A change: `knowledge(operation="suggestion-create", kind="change", file_id=..., base_version=..., anchor_heading="Pricing", old_text="...", new_text="...", reason="...")`.
- An addition: `kind="addition"` with `file_id` and `new_text`.
- A new file: `kind="new_file"` with `folder_id`, `new_file_name` and `new_text`.

Tell the person it is waiting in Review for someone with edit rights.

## The change log and undo

- List: `knowledge_review(operation="change-list", limit=50)`, filtered by `file_id`, `account_id` or `kind` (`fact_added`, `file_edited`, `file_created`, `suggestion_accepted`, `suggestion_dismissed`, `restored`, `undone`, `prompt_created`, `prompt_edited`, `prompt_deleted`, `prompt_restored`, `fact_replaced`). Each change has its summary, file name, actor and `undoable`.
- One change: `knowledge_review(operation="change-get", change_id=...)`.
- Undo, on a yes: `knowledge_review(operation="change-undo", change_id=...)`. 409 `invalid_state` with code `later_saves` means the file was saved again since: restore an older version from the file's History instead (`knowledge(operation="versions-list", file_id=...)`, then `knowledge(operation="versions-restore", file_id=..., version=..., base_version=...)`). `not_undoable` and `already_undone` mean there is nothing to undo.
- A fact that went live by itself has its own change: `fact_added`, or `suggestion_accepted` by Ken when it waited first. Undoing it retires the fact.
- Undoing a `fact_replaced` change brings the older fact back beside the newer one; undoing the newer fact's own change retires it and brings the older one back.
- Undoing a dismissal by Ken's nightly pass puts its facts back in Review, where they wait for a person.
- Where facts settle by themselves, a company-wide fact a person undid or dismissed stays out when its source is read again, in other words too, until the source is disconnected or the page removed.
- For a Knowledge prompt, only a delete can be undone, and the undo restores it.

## Export

`knowledge_review(operation="export-create")` (or `folder_id=` for one folder) starts a zip of markdown. `knowledge_review(operation="export-content", export_id=<its id>)` downloads it, for the member who asked only, for 24 hours. `status` `running` means read it again in a minute. A built zip up to 2 MiB comes back as `contentBase64`; a bigger one returns `downloadLink`: give it to the person who asked, who opens it without signing in until `downloadLinkExpiresAt` (15 minutes). Read the export again for a new link.
