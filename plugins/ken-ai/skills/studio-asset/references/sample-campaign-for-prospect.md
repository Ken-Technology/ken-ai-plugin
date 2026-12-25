# Sample campaign for a prospect

Someone answered your outbound asking to see the work: "send the sample", "show me", "sure, build it", "what would this look like". This recipe builds a real sample campaign for them, wraps it in a Studio page they can read and download, checks it, and leaves a draft reply with the link. The same recipe sends each target in a list a sample.

Two rules hold on every path:

- **Their campaign, their buyers.** The sample sells the prospect's own product to the prospect's own buyers. Never build a campaign that sells your product, and never pick people who work at the prospect.
- **Nothing sends.** The reply is a draft a person reads and sends. The sample has no senders and no schedule.


## 1. Find the reply and the person

Find the thread: `threads(operation="list", q="dana@acme.com")`, or by name. When a name matches more than one person, stop and ask which one, with company and campaign. Read the whole conversation with `threads(operation="list-messages", thread_id="thr_...")`.

Write down the thread id, the person (name, title, company, domain), the campaign it came from, and what your outreach promised, in its own words. The sample has to answer that promise.

## 2. Check it is a real ask

Go on only when they ask to see something, ask how it works, or say yes. Stop and say what it was on an out-of-office (it is not a reply), a bounce, an unsubscribe, a flat no, or a referral to a colleague (that is a new person and a new run: name them).

## 3. Make the prospect an account and research them

Find the account with `accounts(operation="list", domain="acme.com")`, else add it with `accounts(operation="create", domains=["acme.com"])`. When research is on, adding it starts research, which is charged: ask first, or add `skip_research=True`. The Accounts tools need the `accounts` flag; without it, use the separate-workspace path in step 5.

Read what research exists with `accounts(operation="get", account_id=3101, expand="research")`. When it is missing or stale, refresh it with `committee(operation="research", account_id=3101)` (flag `accounts_research`; charged, so ask first). You need three things from a real source, quoted:

1. **Their buyers**: who they sell to, in their own words from their site.
2. **How they sell**: demo-led, self-serve or content-led. It decides what the sample's ask is.
3. **Hooks**: specific, checkable facts about the person and the company.

If you cannot name their buyers from a real source, stop and say exactly what is missing. A funding round is not a buying event: never build the sample's angle on it alone.

## 4. Build the sample page

Use the `rd-doc` starter (strategy, segments, a planning funnel, 8 to 10 real leads from Kenso Search and the first emails, downloadable as a PDF), or `rd-ken-native` for a lighter one-page version. Open its fill guide first (`references/rd-doc.md` or `references/rd-ken-native.md`): it lists what the page needs and why a page falls back. When their buyers sit outside Kenso Search's countries (the United States, the United Kingdom, Canada, Australia, Ireland and New Zealand), the leads will be empty: say so before you run.

1. Find the workspace's template: `studio_templates(operation="list", template_type="reverse_demo")`. With none, building one from the starter is the `studio-template` skill.
2. Estimate and run it on the one account: `studio_pages(operation="run-estimate", template_id=41, account_count=1, executor="ken")`, then on a yes `studio_pages(operation="run-create", template_id=41, account_ids=[3101], executor="ken")`. With your own model, run with `executor="agent"` and follow `references/studio-fill.md`.
3. Follow it with `studio_pages(operation="run-get", run_id=77)` until the page is `ready`, `needs_review` or `failed`.

## 5. Optional: the full campaign in a separate workspace

When the prospect asked for the campaign itself, not a page, build it for real where it cannot send:

1. A separate workspace for the prospect, never the workspace that sends your own outbound: `workspace(operation="create", name="Acme (Sample)")`. These tools cannot set its plan. A person checks it is on the Free plan, with no inboxes and no sending, before anything else happens there.
2. Build the campaign with the `create-campaign` skill, aimed at the prospect's buyers. Never attach senders, set a schedule or launch.
3. Create an approval draft so they get an External approvals link to click through: `approvals(operation="approval-tests-create", campaign_id=55, source="savedSearch", saved_search_id="ss_...", contact_limit=30)`. Read it with `approvals(operation="get", approval_test_id=88)`; its link is ready when the draft is. While its queue is still draining it has not failed: record it and come back. Never write a reply that promises a sample that does not exist yet.

## 6. Gate the page before anyone sees it

Read it with `studio_pages(operation="get", asset_id=901)`. Every check must pass, and its fill guide's own checks too:

- **Grade:** the page is ready and its latest grade passed. A page in review never goes out.
- **Filled:** every slot the page shows holds real content, not its fallback. On `rd-doc` only `dossier`, `why_now` and `offer` may be empty.
- **Real numbers:** every number is real. The audience and lead counts come from what Kenso Search returned; the funnel is labeled as planning numbers; claims about the prospect's customers or results appear on their site word for word.
- **Confidentiality:** no email address or phone number of any lead (names and LinkedIn URLs prove the work; finding emails is the paid part), no other client's name, data or results, no vendor or tool names, and never "demo" or "reverse demo".
- **No poaching:** no lead works at the prospect itself, at your own company, or at one of your clients.
- **Read it** once, top to bottom, on desktop and mobile.

No tool checks confidentiality and poaching: read the page's data line by line yourself. A page that fails a check is refilled once or fixed by a person on its Customize screen, never linked as it is. When it still fails, stop: no link, and no draft that promises a sample.

## 7. Link it and draft the reply

1. Create the person's link: `studio_pages(operation="create-link", asset_id=901, person_id=5521)`. The first link publishes the page and is charged at the rate card's price. For a lead on a campaign page, use `contact_id=` instead. A doc page can also go out as a Google Drive or OneDrive file with the `rd_docs` flag: `studio_pages(operation="create-doc-export", asset_id=901, provider="google_drive")`.
2. Check the thread for a draft first: `thread_messages(operation="get-draft", thread_id="thr_...")`. A draft a person wrote is theirs: do not replace it, and hand over the links in your summary instead.
3. Otherwise write the reply as a draft: `threads(operation="replace-draft", thread_id="thr_...", body="...")`. Short: thank them in their own terms, one line on what is in the sample, the link (and the External approvals link from step 5 when there is one), and one easy next step. No invented prices, times or offers. A person reads and sends it.

## 8. Report

In under 12 lines: who replied and what they said (quoted), which campaign it came from, the research sources, the page and its state, the gate results (leads kept, anything refilled or unresolved), the links, and that the reply is a draft waiting for a person to send. Name anything the draft promises that is not true yet.
