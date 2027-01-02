# The kenWorkflow format

A workflow definition is one JSON object in the `kenWorkflow: "1"` format. `workflows(operation="create")`, `workflows(operation="update")` and `workflows(operation="validate")` take it as `definition`. This page is every rule the parser and the validator check. The loop (validate, test, publish, run, recover) and the app links are in `SKILL.md`. Three complete workflows are in `examples.md`.

## Shape

```json
{
  "kenWorkflow": "1",
  "name": "Qualify new signups",
  "description": "Scores each new account against the ICP.",
  "trigger": { "type": "trigger.manual@1", "with": { "recordType": "account" } },
  "steps": [
    { "id": "qualify", "type": "ai.qualify@1", "with": { "criteria": "B2B SaaS, 50+ people", "tier": "cheap" } }
  ],
  "limits": { "creditsPerMonth": 100, "creditsPerRun": 5, "runsPerDay": 50, "atLimit": "ask" }
}
```

| Property | Required | Rule |
|---|---|---|
| `kenWorkflow` | yes | the string `"1"` (`unsupported_format` otherwise) |
| `name` | yes | a title of up to 120 characters (`invalid_name`) |
| `description` | no | what the workflow does, one or two sentences |
| `trigger` | yes | `{type, with}`: one trigger type (`missing_trigger`) |
| `steps` | yes | at least one step to test or publish (`no_steps`); a draft may save with `[]` |
| `limits` | to publish | see Limits (`limits_required`) |
| `plain` | no | the workflow in plain steps: see Plain steps |
| `type`, `additionalTriggers` | no | several data sources: see Trigger, Several sources |
| `interface` | no | what a called workflow takes and gives back: see Power features |

Property names are camelCase and case-sensitive: `kenWorkflow`, `onFailure`, `with`. Anything else is ignored with an `unknown_property` warning, whose `fix` names the closest known property.

At most 256 KB, 200 steps (for-each bodies counted), 1,000 `next` links (branch arms counted) and 50 arms on one branch (`too_large`).

## Plain steps

`plain` is the workflow as a person reads it: a When line and numbered steps, each mapped to the engine ids it became. It is optional words: the engine runs `trigger` and `steps`, never `plain`. Rewording a step keeps the last passing test, and on a published workflow a save that changes only `plain` also updates the published words, with no new test and no unpublished change.

```json
"plain": {
  "when": { "id": "when", "text": "Every day at 9am", "compiledTo": ["trigger"] },
  "steps": [
    { "id": "p1", "text": "Find Series A SaaS companies in the US", "compiledTo": ["trigger"], "summary": "Ken Search, Series A, US" },
    { "id": "p2", "text": "Keep fits scoring 70 or more", "compiledTo": ["qualify", "keep_fits"] },
    { "id": "p3", "text": "Normalize titles with our script", "compiledTo": ["norm"], "pinned": true }
  ]
}
```

| Property | Rule |
|---|---|
| `id` | required, unique among the plain steps and the When line (`plain_duplicate_id`; a blank one is `invalid_id`). Steps are `p1`, `p2`, ... and an id is never reused; the When line's is `when`. |
| `text` | required, not blank (`plain_empty_text`). What the person wrote. |
| `compiledTo` | the engine ids the step became: a data source's id for a source or When step (`trigger` names the first source, whatever its own id), otherwise step ids, for-each body steps included. Each must exist (`plain_unknown_ref`). An engine step belongs to at most one plain step; a source to the When line plus at most one other plain step (`plain_duplicate_owner`). Absent or empty: not compiled yet. |
| `summary` | optional one-line reading of what the step does. |
| `pinned` | optional. `true` when the config was written by hand (JSON, a `code.run@1` step): Ken never recompiles it, and its text only describes it. |
| `mode` | optional. `compiled` (the default; leave it out) or `judgment` (one `ai.agent@1` step follows the text each run). Anything else is `plain_invalid_mode`. |

`plain.steps` is in display order; the run order stays in `next`. Once `plain` has a When line or a plain step, an engine step no plain step owns is a `plain_uncovered_step` warning: add its id to a step's `compiledTo`, or add a step that describes it. A for-each counts as owned when it or one of its body steps is.

## Trigger

`type` is a trigger type written `key@version`, and `with` holds its settings:

- Records and events: `trigger.manual@1`, `trigger.new_leads@1`, `trigger.reply@1`, `trigger.signal@1`, `trigger.website_visit@1`, `trigger.hot_page@1`, `trigger.account_hot@1`, `trigger.account_stage@1`, `trigger.opportunity_stage@1`, `trigger.opportunity_went_quiet@1`, `trigger.person_mapped@1`, `trigger.person_research_finished@1`, `trigger.champion_moved@1`, `trigger.task_changed@1`, `trigger.linkedin_request_received@1`, `trigger.linkedin_request_accepted@1`, `trigger.crm_record_changed@1`, `trigger.event_date@1`, `trigger.meeting_notes_ready@1`, `trigger.run_failed@1`.
- Time and other systems: `trigger.schedule@1`, `trigger.webhook@1`, `trigger.mailbox_label@1`.
- Meetings, sources with their own cadence and Bulk import sources: the sections below name each.
- With `workflows_power` (`references/power-features.md`): `trigger.engagement@1`, `trigger.lead_changed@1`, `trigger.person_changed@1`, `trigger.account_changed@1`, `trigger.deal_changed@1`, `trigger.form@1`, `trigger.studio_form@1`.

`workflows(operation="step-types-list", client_id=..., kind="trigger")` lists them with their input schema, example and example output.

The trigger decides what one run is about: an account, a person, a lead, a Google Maps place, or no record. Its description says which. `trigger.manual@1` takes `with.recordType` (`account`, `person`, `lead` or `place`) and is what a run on records starts. A place run is sent by its `plc_` id (`{"type": "place", "id": "plc_7"}`). A schedule run has no record. A `trigger.webhook@1` run is about the person `createPerson` creates or matches, and has no record without `createPerson` or when intake takes no one from the body.

### Several sources

With the `workflow_sources` feature a workflow takes up to 10 sources (`too_large` past that): `trigger` is the first, and `additionalTriggers` lists the others as `{id, type, with, schedule}`. Each additional one needs an `id` of its own, by the step id rules. The root `type` is `signal` or `bulk_import` (`invalid_workflow_type`; left out, the first source's), and every source must be of that type (`workflow_type_mismatch`). These are `bulk_import`: every trigger under Bulk import sources, `trigger.manual@1`, `trigger.schedule@1`, `trigger.crm_list@1`, `trigger.sales_navigator@1`, `trigger.places@1` and `trigger.linkedin_connection_accounts@1`. All others are `signal`. The same source twice, a second webhook or a second form is `duplicate_source`.

A trigger under Bulk import sources needs a `schedule` beside its `type`: `{"every": "once"}` (read once, when the workflow is published), or `hour`, `day` or `week`. It takes the settings of `trigger.schedule@1`: `at` (`HH:mm`, 09:00 by default), `weekday` (`monday` by default) and `timezone` (UTC by default), and with `workflows_power` `weekdays` or `every: "cron"`. It reads at publish, then on that cadence. A `schedule` on any other trigger is `invalid_schedule`, and so is a cadence the source does not take.

### Meetings

The meeting triggers need the `meeting_emails` feature and run on the meeting's account, with the guest in `{{trigger.personId}}` and `{{trigger.guestEmail}}`. A meeting whose guest is not a person on an account starts no run, except that `trigger.meeting_changed@1` starts one with no record where the `meeting_rebook_chase` feature is on and the guest has an email.

- `trigger.meeting_booked@2`: a meeting is booked, from any booking tool. Filters: `with.sources`, `with.meetingTypeIds`, `with.campaignIds` and `with.tags`. A tag is `key=value` with a key from `utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term`, such as `utm_campaign=dune`: tags with the same key are alternatives, different keys must all match, values match ignoring case, and a meeting not booked on a Kenso booking page never matches.
- `trigger.meeting_starts@1`: a set time before the start. Set `with.offsetMinutes` (5 to 20160), or `with.localTime` as `HH:mm` in the guest's time zone, not both. `with.minLeadMinutes` is how long before the start the meeting must have been booked (left out: `offsetMinutes`, or 60 with `localTime`). It takes the source, meeting type and campaign filters.
- `trigger.meeting_changed@1`: `with.changes` from `cancelled`, `no_show`, `rescheduled`.
- `trigger.meeting_booked@1` is the older trigger for the reply agent's bookings on a lead.

The first three give the booking link's tags as `{{trigger.utm.source}}`, `{{trigger.utm.medium}}`, `{{trigger.utm.campaign}}`, `{{trigger.utm.term}}` and `{{trigger.utm.content}}`: an empty string when the link had none, or when the meeting was not booked on a Kenso booking page. A `logic.branch@1` or `logic.filter@1` step can read where the booking came from.

Waiting for the guest, with `logic.wait_for_event@1`:

- `event: "meeting.guest_replied"`: the guest replies to a meeting email. Give no `match`: it is compared as written, so a `{{trigger.meetingId}}` in it never matches, and the wait already only hears replies on its own account.
- `event: "meeting.guest_returned"` (needs the `meeting_rebook_chase` feature): a new booking on the account from any tool, or a reply to a meeting email, with `reason` `rebooked` or `replied`. A reply also carries `messageId` and `text`, the guest's own words with the quoted history cut (at most 2,000 characters, null when the email holds none), so a later `ai.prompt@1` step can read the answer.

In a workflow whose triggers are all meeting triggers, `send.email@1` with `cancelMeeting: true` (needs the `meeting_email_cancel` flag, goes to the meeting's guest) also cancels the run's Kenso booking as its host once the email is sent; Today shows that approving it cancels the meeting. Rejecting or never approving the draft leaves the booking alone, and a meeting that was already cancelled, moved or has started skips the email and cancels nothing. When the cancel still fails 3 minutes after the send, the approver gets an email.

### Sources with their own cadence

**`trigger.crm_list@1`** (`with.listId`, `with.campaignId`, optional `with.keepInSync`) starts one lead run per contact the CRM list import adds to the campaign.

- Publishing registers the list as a list source in the workspace's CRM settings and the import runs every 15 minutes, so publishing on an existing list starts a run for every current member not yet in the campaign. Leads already in the campaign are not backfilled, and a lead added by another path (CSV, API) also starts a run.
- It needs a connected CRM with list sync on in the CRM settings and the `ingestion` feature; a Salesforce list is a Campaign. While the CRM needs a reconnect, is paused for the plan, or has list sync or a feature flag off, it waits and starts no run until that recovers.
- Starting runs costs nothing, but each new contact the import adds reserves lead credits from the plan, like any CRM list import.
- Unpublishing the workflow leaves the list source in the CRM settings, so the import keeps adding members until the user removes the list source there.

**`trigger.sales_navigator@1`** (`with.linkedinAccountId`, `with.url`, optional `with.maxCompanies`, 100 by default, at most 1000) reads a Sales Navigator account search or account list once a day, adds the companies that are not in Accounts yet (matched by website domain, like the Accounts import) and starts one account run per account it added, with `{{trigger.created}}` true. A company already in Accounts starts no run.

- The seat is a connected LinkedIn seat with Sales Navigator that the person who last saves the workflow connected. A seat that is disconnected or has no Sales Navigator makes the registration wait; a removed seat, a seat someone else connected, or a URL LinkedIn cannot open fails it.
- Copy the URL from the browser's address bar in Sales Navigator; a lead search or lead list is refused.
- It needs the `sales_navigator` and `accounts` features, and publishing it needs Accounts edit and the import permission (403 `permission_denied` otherwise).
- New accounts are added without research, so the trigger spends no credits; add an `ai.research@1` step to research them within the workflow's limits. The template `new-accounts-from-sales-navigator` starts from it.

**`trigger.linkedin_post_engagement@2`** reads once a day who reacted to, commented on or replied under the recent posts of the sources, labels each comment's intent with AI, and starts one **person** run per engager with their strongest engagement: keyword comment, then comment, then reply, then reaction. Each person starts the workflow once. It has no `campaignId`: add the person to a campaign with `campaign.add_person@1`.

| `with` (all optional) | Rule |
|---|---|
| `linkedinAccountIds` | the seats whose posts are read (none listed: every connected seat) |
| `companyPageUrls`, `postUrls` | up to 3 company pages; up to 10 LinkedIn post URLs, yours or anyone's |
| `postReaderLinkedinAccountId` | the seat that reads the pages and pasted posts |
| `kinds` | `reaction`, `comment` and `reply`: all three by default. With `topics` or `watchedProfileUrls` the default is `comment` and `reply`, plus `author` (who wrote the post) with `topics` |
| `reactionTypes` | `like`, `celebrate`, `support`, `love`, `insightful`, `funny` |
| `commentKeywords` | whole words, not case-sensitive |
| `postMaxAgeDays`, `maxRunsPerDay` | 14 by default, at most 30; 100 by default, at most 500 |
| `topics`, `watchedProfileUrls`, `headlineKeywords`, `headlineExcludeKeywords` | need the `linkedin_topic_signals` feature. New posts about up to 5 topics, or by up to 10 profiles or company pages, are found and their engagers read, in place of the seats, pages and pasted posts. The two headline lists filter those people. |

- `{{trigger.kind}}` is the engagement; `{{trigger.intent}}` is `positive`, `requesting`, `question`, `neutral` or `negative` (empty for a reaction) with `{{trigger.intentReason}}`. `{{trigger.keywordMatched}}`, `{{trigger.isReply}}`, `{{trigger.reactionType}}`, `{{trigger.ownPost}}` (false for a pasted post by someone outside the workspace), `{{trigger.profileUrl}}`, `{{trigger.name}}`, `{{trigger.headline}}`, `{{trigger.postUrl}}`, `{{trigger.postText}}`, `{{trigger.commentText}}` and `{{trigger.linkedinAccountId}}` describe it.
- It needs the `linkedin_signals` feature. The templates `people-who-engage-with-linkedin-posts` (branches on intent) and `comment-to-get-lead-magnet` (the keyword GUIDE) start from it.

**`trigger.linkedin_post_engagement@1`** is the earlier version, kept for published workflows. It takes `with.campaignId` and optional `linkedinAccountIds`, `kinds`, `commentKeywords`, `companyPageUrls` and `postMaxAgeDays` as above, plus `maxNewLeadsPerDay` (100 by default, at most 500). It adds up to that many new people a day to the campaign as leads, like a LinkedIn import (the campaign's dedupe and do-not-contact apply, the workspace's own seats are never added, each new lead reserves lead credits), and starts one lead run per person the read placed in the campaign, new or already a lead there. `{{trigger.kind}}`, `{{trigger.profileUrl}}`, `{{trigger.name}}`, `{{trigger.headline}}`, `{{trigger.postUrl}}`, `{{trigger.commentText}}` and `{{trigger.linkedinAccountId}}` describe the engagement.

**`trigger.linkedin_profile_viewers@1`** (`with.campaignId`, optional `with.linkedinAccountIds` and `with.maxNewLeadsPerDay`) does the same for the people who viewed the Premium seats' profiles in the last 14 days, with `{{trigger.kind}}` `profile_view`. The template `people-who-view-linkedin-profiles` starts from it. For it and `trigger.linkedin_post_engagement@1`: both need the `linkedin_signals` feature; a deleted or trigger-mode campaign, or a listed seat that is not in the workspace, fails the registration; a disconnected or non-Premium seat is skipped until it recovers.

**`trigger.places@1`** reads a Google Maps places search once a day, 200 places a page and at most 5 pages a read, and starts one place run for each place the workspace has not processed yet. It takes `with.query`, `with.location` or `with.area` (`{lat, lng, zoom}`, zoom 3 to 21), and optional `with.country`, `with.lang`, `with.maxPlaces` (100 by default, at most 1000) and `with.filters` (the Search > Places filters; places with a website only, unless `filters.hasWebsite` is false). A place any workflow delivered counts as processed, and a place this workflow already ran on never starts it again.

- Each page costs 1 credit and counts against the workflow's monthly credit limit; a read stops before a page the limit or the credit balance cannot pay for, and the next read continues there. When the search has no more pages it waits 30 days, then reads it from the top.
- It needs the Places search feature, and publishing it needs Search view (403 `permission_denied` otherwise).
- The template `find-people-at-local-businesses` runs on places picked in Search; put this trigger in its place to run it on a saved search every day.

**`trigger.linkedin_connection_accounts@1`** runs the accounts the LinkedIn connections enrich job picks for a seat (the companies of its tier 1 buyers and its warm paths): the job starts the runs with `{{trigger.level}}` and `{{trigger.reason}}` (`tier1` or `warm_path`), and the source takes no schedule. `with.linkedInAccountId` limits it to one seat's job. It needs the `workflow_sources` and `linkedin_connections_enrich` features.

### Bulk import sources

These read on a `schedule` and need the `workflow_sources` feature. "Matched or added" people are matched in the workspace's people by the keys named, else added with source workflow, on no account, with custom `company_domain` and `company_name` filled where blank. An account run's steps read `{{account.*}}`, a person run's `{{person.*}}`, a lead run's `{{lead.*}}`.

**`trigger.saved_list@1`** (`with.savedListId`) reads one of the workspace's saved company lists. Each read starts one account run per member again. Each member with a website domain becomes an account, matched by domain like the Accounts import and added without research when new; a member without a domain starts nothing. A people list, a deleted list, another workspace's list or a private list of someone other than the person who published fails the registration. It also needs the `accounts` feature, and publishing it needs Accounts edit and the import permission.

**`trigger.ken_search@1`** (`with.filters`, the `searchFilters` of `POST /v1/search/imports`, or `with.savedSearchId`, exactly one; `with.limit`, 1 to 1000, 100 by default; `with.skipKnown`, true by default) reads a Kenso Search people search.

- Each read starts from the top of the search and takes up to `limit` people, matched or added by LinkedIn URL or Kenso Search id, and starts one person run each.
- With `skipKnown`, people the workspace already had are skipped and do not count toward the limit, so a weekly read finds new people only; with it false every read runs the same people again.
- Reading the search and adding people cost no credits; the steps charge as usual.
- A saved search is read as the person who published the workflow: if they left the workspace or can no longer see it, the registration fails with `saved_search_not_found`. Filters Kenso Search rejects fail it with `ken_search_rejected`.
- It also needs the `accounts` feature, and publishing it needs Search view, Accounts edit and the import permission.

**`trigger.campaign_leads@1`** (`with.campaignId`) collects the leads added to a campaign, from anywhere (the Leads tab, the API, Ask Ken, an import).

- It needs a repeating `schedule` (`hour`, `day` or `week`), usually `{"every": "hour"}`. Its first read, when the workflow is published, only marks where to start, after the leads the campaign already has (no backfill), so `once` would never collect a lead and is `invalid_schedule`.
- Each later read starts one lead run for each lead added since the last read, and republishing carries on where the last version stopped. A lead runs once: a lead the workflow already ran on, or one its own steps added to a campaign (`account.add_to_campaign@1`, `person.add_to_campaign@1`, `place.deliver@1`, a `campaign.refill@1` import), starts nothing.
- A Bulk import campaign workflow (root `type: "bulk_import"`) always holds one for its own campaign: validate and publish report `campaign_leads_required` without it, and Kenso adds it, hourly, when it builds one.
- In a campaign workflow its `campaignId` is the workflow's own campaign (Kenso sets it); elsewhere it must be a campaign of the workspace (`invalid_source_campaign` otherwise).

**`trigger.csv@1`** (`with.savedListId`) runs each row of an uploaded CSV through the workflow once, as a person. Upload the file into a people list first (`POST /v1/saved-lists` with kind `people`, then `POST /v1/saved-lists/{savedListId}/uploads`).

- Its `schedule` must be `{"every": "once"}`. It reads the list when the workflow is published, after the upload has been processed (while an upload of the list is pending or running it waits).
- Each row is matched or added by email, LinkedIn URL or Kenso person id, with its name, title and phone and the CSV's custom columns filled where blank, and starts one person run. A row with none of the three keys is skipped, as are rows that opted out. A person runs once per workflow from its CSV sources, so publishing again starts no row twice.
- Reading the list and adding people cost no credits; the steps charge as usual.
- A company list fails the registration with `csv_list_not_people`; a deleted list, another workspace's list or a private list of someone other than the person who published it fails it with `csv_list_not_found`.
- It also needs the `accounts` feature, and publishing it needs Search view and Accounts edit.

**`trigger.event_attendees@1`** (`with.eventId`, an outbound event of the workspace from `GET /v1/outbound-events`; `with.roles`, any of `attendee`, `exhibitor`, `speaker` and `sponsor`, all four by default) reads the event's attendee list, with a `schedule` of `once`, `day` or `week`. Each read takes the rows added since the last one. Each person listed starts one person run, once for the workflow: a person listed twice, or read again after a republish, runs once.

| The row has | What happens |
|---|---|
| an email, a LinkedIn URL or a Kenso Search id | the person is matched or added |
| only a name and a company domain | matched by name on the workspace's account for that domain, or added to it. With no account there yet, the row waits and runs once the account exists: every read checks again (a `once` source every day, reading nothing added to the event after its read), until 30 days after the event ends. At most 2,000 rows wait; a row past that is skipped. |
| a company domain and no person's name (a company-only sponsor or exhibitor) | skipped, unless company landing is on for the workspace (off by default). Then the company becomes an account (the one on that domain, or a new one, source `outbound_event`), unless the workspace turned off the accounts Kenso creates or a user removed that domain's account. It starts no run itself; people waiting on that company then run. |
| only a name, or neither a name nor a domain | nothing; it is not read again until the workflow is published again |

- Reading the list and adding people and accounts cost no credits; a new account is scored and scanned like the workspace's other accounts, and the steps charge as usual.
- A deleted event or another workspace's fails the registration with `event_not_found`.
- It also needs the `accounts` and `event_outbound` features, and publishing it needs Accounts edit.

**`trigger.apollo@1`** (`with.listId`) runs the contacts of one of the workspace's Apollo lists through the workflow, as people. It reads Apollo on the workspace's own Apollo key, saved in Settings > Integrations; Kenso has no Apollo key. `workflow_builder(operation="apollo-lists-list", client_id=...)` lists the workspace's Apollo contacts lists with their `id` (the `listId`, at most 64 characters), `name` and `count`.

- Its `schedule` is `once`, `day` or `week` (`hour` is `invalid_schedule`: each read pages the whole list within Apollo's rate limits). Each read pages the list from the contact created last in Apollo, up to Apollo's 50,000 (on a bigger list, an older contact added to it lately can sort past that cap and is not read).
- Each contact is matched or added by email or LinkedIn URL, with its name, title and phone, and starts one person run. A contact with no name, or with neither an email Apollo has unlocked nor a LinkedIn URL, is skipped. A person runs once per workflow from its Apollo sources, so a daily or weekly read runs only the contacts added since, and publishing again starts no one twice.
- Reading the list costs no Kenso credits and no Apollo credits (Apollo's rate limits apply to the key); the steps charge as usual.
- The registration fails with `apollo_list_not_found` when the list is not one of the workspace's Apollo contacts lists, `apollo_not_connected` without a usable Apollo key, and `apollo_key_rejected` when Apollo refuses the key (401 or 403).
- Save a master Apollo key: the same key runs Kenso's Apollo email finder (`people/match`), so a key limited to the list endpoints stops working for both.
- It also needs the `accounts` feature, and publishing it needs Accounts edit.

**`trigger.job_posts@1`** runs the companies hiring for the roles you name through the workflow, as accounts.

- `with.filters` are the `jobFilters` of `POST /v1/job-post-searches/companies`: `titles` (`include`, `exclude`), `location` (`countries`, `regions`, `states`, `cities`), `seniority`, `hasRemote`, `sources`, `includeAgencies`, `companies`, `tags`, `languages` and `salary`, with at least one besides `includeAgencies`. The source reads open posts in its own window, so `postedWithin`, `postedAfter`, `postedBefore`, `status` and `cursor` in `filters` are refused. That route with the same filters returns `hiringSet.total`, the number of companies they match, before you publish. Filters the index refuses fail the registration with `job_posts_rejected`.
- Its `schedule` is `once`, `day` or `week`. `with.backfillDays` (0 to 30, 0 by default) is how far back the first check reads: 0 takes only posts that go up after publish, so `once` needs 1 to 30 (`once` with 0 is `invalid_schedule`: its one check would find nothing). Later checks read what was posted since the last check, and look back 7 days for posts found late.
- Each check reads the newest posts first and starts one account run per company new to the workflow, at most `with.limit` (1 to 1000, 100 by default) per day or week of the schedule; the next check takes the rest. Publishing again in that period takes only what its earlier checks left; `once` reads in full at each publish.
- A company runs once per workflow, a republish included; `with.rerunAfterDays` (1 to 365) lets it run again that many days after its last run. Two Kenso Search companies on one domain count as one.
- A company with no unique match in Kenso Search (never by a name alone, since another company can share it), or with no website domain, is skipped and counted in the log. `with.includeUnmatched` (false by default) runs the unmatched ones too: each becomes an account named after the company on its best-known domain, and one with no known domain is still skipped. One that ran unmatched does not run again once Kenso Search matches it. `POST /v1/job-post-searches/companies` with `includeUnmatched: true` counts them in `hiringSet.unmatched`.
- Each company is matched in Accounts by its domain, or added (source workflow, no owner, without research). The run also carries `{{trigger.kenSearchCompanyId}}` (null on an unmatched company), `{{trigger.matchStatus}}` (`matched` or `unmatched`), `{{trigger.jobsCompanyId}}`, `{{trigger.companyName}}`, `{{trigger.companyDomain}}`, `{{trigger.companyDomainSource}}` (where an unmatched company's domain came from: `website`, `agent`, `job_post` or `clearbit`), `{{trigger.postCount}}` and `{{trigger.posts}}`, its matching posts newest first (at most 10), each with `id`, `title`, `location`, `country`, `workplaceType`, `salaryMinUsd`, `salaryMaxUsd`, `applicationUrl` and `postedAt`.
- Reading the posts and adding accounts cost no credits; the steps charge as usual.
- It also needs the `accounts` feature, and publishing it needs Search view and Accounts edit.

**`trigger.linkedin_connections@1`** runs a LinkedIn seat's imported connections (the imported rows of `GET /v1/linkedin-connections`, matched to a person) through the workflow as people. `with.linkedInAccountId` is the seat, `with.level` is `emails` (the default) or `full` and `with.stage` is `sort` (the default) or `work`; each run carries them as `{{trigger.level}}` and `{{trigger.stage}}`, with `{{trigger.connectionId}}` (the connection row) and `{{trigger.linkedInAccountId}}`. Its `schedule` is `once` (the seat's connections at publish) or `hour`, `day` or `week` (also the connections imported since the last read). A connection runs once per stage and level per workflow, a republish included. Free; the steps charge as usual. It also needs the `linkedin_connections_enrich` feature.

### A Gmail label

**`trigger.mailbox_label@1`** starts one run for each new message that gets the label in that inbox: mail that arrives with it, and mail a filter or a person labels later. Gmail only for now; Microsoft and IMAP inboxes come later.

| `with` | Rule |
|---|---|
| `inboxId` | a Google inbox connected in Kenso |
| `label` | a Gmail label's name as Gmail shows it, nested labels with `/`, or its id, as `inboxes(operation="list-labels", inbox_id=...)` lists them for the inbox's owner |
| `excludeFromDomains` | optional, up to 50 sender domains, subdomains included |
| `createPerson` | optional, true by default: the sender is matched or added as a person (source `inbound_email`, on their domain's account, as `trigger.webhook@1` adds one; a new person is a new lead in Today while lead intake is on) and the run is about that person. With it false the run has no record. To make only some senders people (for example only real pitches, after an AI check), set it false and add `person.intake@1` after the check. |

- Only the inbox's owner can publish it (403 `mailbox_not_owned` for anyone else, staff included). An inbox that is not a connected Kenso Google inbox, a label Gmail does not have, or a Gmail system label such as `INBOX` or `UNREAD` is `invalid_definition` naming `with.inboxId` or `with.label`.
- No backfill: mail already under the label at publish, and mail that arrived more than a day before publish and is labelled later (a filter applied to old conversations, a whole thread labelled at once), start nothing. A message starts at most one run per workflow, ever. Sent mail, drafts, spam, trash, mail from the inbox's own address, auto-replies and delivery reports start nothing.
- A reply to mail sent through Kenso stays a reply in To Reply, and its run starts once the reply is stored. Other mail is stored in the Unibox with the `Workflow label` tag and is never counted as a reply.
- `{{trigger.messageId}}` (`msg_`) and `{{trigger.threadId}}` (`thr_`) name the message, so a later step can reply in its thread; `{{trigger.from}}`, `{{trigger.fromName}}`, `{{trigger.fromDomain}}`, `{{trigger.subject}}`, `{{trigger.text}}` (the plain body, at most 10,000 characters), `{{trigger.receivedAt}}`, `{{trigger.labels}}`, `{{trigger.personId}}` and `{{trigger.accountId}}` describe it.
- Its runs count toward the workspace's hourly cap on event-started runs. A disconnected inbox makes the registration wait; an inbox that is removed or changes owner, or a label deleted in Gmail, fails it.
- It needs the `mailbox_label_trigger` feature: turning it off stops the trigger and the runs it has not started yet, and turning it back on takes only mail labelled after that.

### Place runs and people

On a place run:

- `data.find_people@1` needs no titles (owners and managers first) and returns each person's `personId`.
- `ai.website_people@1` reads the place's website and returns `people` (with `personId` and the email the site printed), `businessEmails` and `phones`.
- `data.find_email@1`, `data.find_phone@1` and `data.find_address@1` take `personId` to run on one of those people inside `logic.for_each@1` (`"personId": "{{item.personId}}"`).
- `place.deliver@1` adds the place to Accounts (`destination: "accounts"`), its people to a campaign (`"campaign"` with `campaignId`) or both, with an optional business mailbox contact (`businessContactFallback`).

A place run, `ai.website_people@1` and `place.deliver@1` need the Places search feature.

On an account run, `data.find_people@1` with `"addToAccount": true` adds the people it finds to the account and returns their `personId` too, so the same `logic.for_each@1` over `{{people.people}}` and an `account.add_to_campaign@1` after it work on them.

## Steps

```json
{
  "id": "research",
  "type": "ai.research@1",
  "title": "Research why now",
  "with": { "focus": "why now: {{trigger.signal}} signal", "tier": "balanced" },
  "when": "{{qualify.score}} >= 70",
  "next": ["email"],
  "save": [{ "from": "summary", "to": "account.whyNow" }],
  "onFailure": "continue",
  "retry": { "maxAttempts": 3 }
}
```

| Property | Rule |
|---|---|
| `id` | required. `^[a-z][a-z0-9_]{0,39}$`, unique in the workflow, never a reference root (`trigger`, `secrets`, `account`, `person`, `lead`, `place`, `record`, `item`, `run`, `vars`). Codes `invalid_id`, `reserved_id`, `duplicate_id`. References use the id, never the title. |
| `type` | required. A step type `key@version` such as `ai.qualify@1` (`invalid_step_type` when malformed, `unknown_step_type` when not registered). |
| `title` | optional. What the editor shows. `titlePinned: true` keeps your title when the settings change. `plain.titles` lists the titles Kenso generated; never write it. |
| `with` | the step's input; it must match the type's `inputSchema` (`invalid_input`). |
| `when` | optional "only run if": a boolean formula. When it is false the step is skipped. |
| `next` | the step ids that follow (`unknown_target` for an id that does not exist). A step with several parents waits for all of them. Steps no other step points at follow the trigger directly. |
| `save` | optional list of `{from, to}`: `from` is a path in this step's output (`score`, `company.size`), `to` a record field (see Save to field). |
| `saveOutputs` | optional `true` on `ai.qualify@1`, `ai.prompt@1`, `ai.research@1` and `ai.condition@1`: save every output of the step onto the run's record (see Save to field). On any other type it is `save_outputs_unsupported`. |
| `onFailure` | `stop` (default: end the run), `continue` (the step is `failed_safely` and later steps see empty values) or `branch:<step id>` (go to that step). `invalid_on_failure` otherwise. |
| `retry` | optional `{maxAttempts, initialDelaySeconds, maxDelaySeconds}` within the type's bounds. |

### Branch, filter, for each

- `logic.branch@1` routes the run down one arm. `with.branches` is a list of arms `{label, when, next}`, checked in order; the first arm whose `when` is true runs its `next`. At most one arm has `"else": true` and no `when`. Every arm has `next`, and `[]` ends the run. The branch step has no `next` of its own (`ignored_next`). Its output is `{"taken": "<label>", "matched": ["<label>", ...]}`: `taken` is the arm that ran, `matched` every arm whose `when` is true, in arm order (`[]` when none was; the else arm is never in it).
- `logic.filter@1` continues only when `with.when` is true. When it is false, the run ends `succeeded` and nothing after it spends credits or sends. Put it early.
- `logic.for_each@1` runs body steps once per item: `with.items` is a reference or a formula that gives a list, `with.steps` the body (written like top-level steps), `with.concurrency` 1 to 50 (default 5). Inside the body the current item is `{{item.email}}` and the like. Body edges stay inside the body (`cross_scope_edge`). With `workflows_power` a body may hold one more for each, with `maxItems` on both (`references/power-features.md`, A loop inside a loop); a third level is `nested_for_each`.
- `logic.formula@1` computes values: `with.outputs` maps each output name to a formula.

The graph must have no loop (`cycle`), and every step must be reachable from the trigger (`unreachable`, a warning).

## References

A reference is `{{root.path}}` inside a string in `with` or in a formula.

| Root | What it is |
|---|---|
| `trigger` | the trigger's output, e.g. `{{trigger.signal}}`, `{{trigger.payload.round}}` |
| `account`, `person`, `lead`, `place` | the run's record. An account run sees `account`; a person run sees `person` and its `account`; a lead run sees `lead`; a place run sees `place`. |
| `record` | the run's record, whatever its type |
| `run` | `{{run.id}}`, `{{run.createdAt}}`, `{{run.workflowId}}`, `{{run.isTest}}`, `{{run.workspaceId}}` (for links into the app), `{{run.appBaseUrl}}` (the workspace's own app address, without a trailing slash; it can be absent, so a link takes `coalesce({{run.appBaseUrl}}, 'https://app.ken.so')` in a formula) |
| `item` | the current item, only inside a `logic.for_each@1` body (`item_outside_for_each` elsewhere) |
| a step id | that step's output, e.g. `{{qualify.score}}`, `{{research.summary}}`. The step must run before this one (`reference_not_upstream`). |
| `secrets` | `{{secrets.CRM_TOKEN}}`, only in the `headers` of `http.request@1`, the `secret` of `webhook.send@1` and the `webhookUrl` and `authToken` of `clay.enrich@1`, never in a formula (`secrets_not_allowed`). `code.run@1` gets secrets through its `secrets` list instead: names only (`["CRM_TOKEN"]`). The secret must exist in the workspace to publish (`missing_secret`). |

The first field after a record root should be one the record has (`unknown_record_field`, a warning: the reference renders empty). A field with no value on one record is left out of it.

| Record | Fields |
|---|---|
| `account` | `id`, `name`, `stage`, `stageChangedAt`, `ownerMemberId`, `fitScore`, `tier` (1 to 10, a hand-set tier first; absent until the account is placed; after the workspace cuts its tier count it can be past the last tier), `signalScore` (0 to 99), `whyNow`, `angle`, `cadenceDays`, `nextTouchAt`, `lastTouchAt`, `source`, `industry`, `fundingRound`, `employeeCount`, `revenueRange`, `hqLocation`, `hqCity`, `hqCountry`, `foundedYear`, `linkedinUrl`, `primaryDomain`, `domains` (both empty on an account `person.intake@1`'s `createFreeMailAccount` made), `kenCompanyId`, `createdAt`, `updatedAt`, `custom.<key>` |
| `person` | `id`, `fullName`, `firstName`, `lastName`, `title`, `email`, `linkedinUrl`, `kenPersonId`, `createdAt`, `updatedAt`, `ownerMemberId` (absent without an owner), `custom.<key>` |
| `lead` | `id`, `firstName`, `lastName`, `fullName`, `title`, `email`, `linkedinUrl`, `location`, `city`, `country`, `companyName`, `companyDomain`, `companyLinkedinUrl`, `campaignId`, `doNotContact`, `segmentId`, `phone` (its best live phone), `score` (its lead score, 1 to 10; absent until scored), `ownerMemberId` (absent without an owner), `custom.<key>` |
| `place` | `id`, `name`, `website`, `domain`, `phone`, `address`, `city`, `state`, `country`, `rating`, `review_count`, `categories`, `maps_url`. Read-only: no step saves to a place. |

The account's domain is `{{account.primaryDomain}}`, not `account.domain`; a lead's is `{{lead.companyDomain}}`.

- **The path must exist** in that type's output (`unknown_reference`): read `exampleOutput` from `workflows(operation="step-types-get", client_id=..., type="ai.research@1")`. `data.enrich@1`'s `company` and `person` hold Kenso Search's record, so a reference may name only one of its fields (`{{enrich.company.employeesCount}}`, never `employeeCount`), and with `fields` set only one the step keeps.
- **A string that is exactly one reference** becomes the referenced value with its type, so it can fill an input that takes a list, true/false or a number (`"acceptCatchAll": "{{qualify.fit}}"`, `"memberId": "{{owner.first.member_id}}"`). Validate checks the referenced output's type there (`invalid_input`), and a run whose value does not fit fails the step with `invalid_input`. A record field that holds text, a date or a list (`{{lead.email}}`) cannot fill a number or id input; a numeric one (`{{lead.campaignId}}`) or a `custom.<key>` can.
- **A `logic.*` step** reads its number inputs as written, so give it a number, not a reference.
- **Other strings interpolate**: empty for null, compact JSON for objects and lists. Strings in `with` resolve references only, never expressions; compute a value with `logic.formula@1` first.
- **`slack.message@1`** escapes the text references give it (`&`, `<`, `>`, and special mentions such as `<!channel>` dropped), so only the literal template can mention or link. Inside your own `<target|label>`, a reference that starts the target must give an http, https or mailto link, or a bare host such as `acme.com`, which gets `https://` (else it is dropped), and a `|` in it cannot add a label. A reference there cannot give an object or a list (`structured_value_not_allowed`): write blocks as literal JSON and reference single values inside them.

## Formulas

`when`, branch arm `when`, `logic.filter@1` `when`, `logic.formula@1` outputs and `logic.for_each@1` `items` are formulas.

- Operators: `== != > >= < <= + - * / %`, `and`, `or`, `not` (lowercase), parentheses.
- Literals: numbers, `'text'` or `"text"`, `true`, `false`, `null`.
- Functions (case-sensitive): `lower`, `upper`, `trim`, `contains`, `startsWith`, `endsWith`, `split`, `len`, `now`, `daysSince`, `addDays`, `addBusinessDays`, `count`, `first`, `any`, `all`, `in`, `coalesce`, `if`, `round`, `number`, `text`.
- `addBusinessDays(date, days, timeZone)` counts Monday to Friday (no holidays) on the calendar of an IANA time zone, keeps the time of day and returns ISO 8601 UTC text, for example for a `logic.wait_for_event@1` `timeoutUntil`, computed in a `logic.formula@1` step before it: `addBusinessDays(now(), 3, 'America/New_York')`. The zone is optional; blank or unknown counts in UTC. `days` is whole, at most 3,650 either way.
- At most 4,000 characters and 256 nesting levels. A string or list a formula builds is capped at 64 KB (`formula_too_large`). `contains` finds a phrase in text of any length, where `lower` on text over 64 KB is `formula_too_large`; `references/power-features.md` has the any-case search.
- A condition must give a boolean (`condition_not_boolean`): `{{qualify.score}} >= 70`, `contains(lower({{account.industry}}), 'software')`.

A formula issue's message starts with its own code (`syntax_error`, `unknown_function`, `argument_count`, `type_mismatch`, `invalid_reference`, `formula_too_long`, `formula_too_deep`), and validate reports it as `invalid_formula`.

To turn one plain-words condition into a formula: `workflow_builder(operation="compile-condition", client_id=..., text="the company has more than 50 people", workflow_id=12)`. It returns `formula`, the `references` it uses and `issues`; paste the formula into `when`.

## Code steps

`code.run@1` runs your JavaScript or Python on each record in an isolated sandbox, for logic a formula cannot express. It needs the `workflows_code` feature, which is off until Kenso turns it on for the workspace: while it is off, drafts still validate, but publish mode reports `feature_disabled`, a test answers `feature_disabled` unless the step's output is pinned, and the in-app builder does not offer the step. `examples.md` has a complete workflow.

- `language` is `javascript` or `python`. `code` is at most 65,536 characters.
- JavaScript: `export default function run(inputs, ctx) { ... return { ... }; }` (it may be `async`). Python: `def run(inputs, ctx): ... return { ... }`.
- `code` is never rendered: `{{...}}` inside it stays plain text and is not checked. Put every reference in `inputs`; the code receives that object with each reference already resolved.
- Return a JSON object. `outputSchema` (a JSON schema of type `object`) states the shape each returned object must match. Later steps read its properties like any output (`{{transform.tld}}`), but validate does not check those paths: spell them as the code returns them. A `pattern` in `outputSchema` cannot use lookaround, backreferences, atomic groups, conditionals or very large repetition counts such as `{0,50000}` (`invalid_input`).
- `ctx.skip("reason")` ends the run as skipped.
- `console.log` and `print` lines land in the step log: 50 lines and 8 KB per record, secret values masked.
- Packages: lodash, date-fns and zod (JavaScript); requests and python-dateutil (Python). Nothing else, no installs.
- No network unless `allowedHosts` lists hostnames, at most 20: `api.example.com`, or `*.example.com` for its subdomains. HTTPS only. IP addresses and other entries that are not hostnames are `invalid_input`; `.local`, `.internal` and `.localhost` names, Kenso's own domains and a wildcard over a public suffix, where anyone can register a name (`*.vercel.app`, `*.co.uk`, `*.amazonaws.com`), are `host_not_allowed`: list the exact host (`myapp.vercel.app`) or a wildcard under a domain you own.
- `secrets` lists workspace secret names, at most 10: `["CRM_TOKEN"]`, read as `process.env.CRM_TOKEN` or `os.environ["CRM_TOKEN"]`. Each must exist to publish (`missing_secret`). A `{{secrets.X}}` reference in `inputs` is `secrets_not_allowed`. A header-only secret (one with a `header` in `workflow_connections(operation="workflow-secrets-list", client_id=...)`) is not an environment variable: it is added as its header on requests to its host, so the code calls that host without setting the header, and `allowedHosts` must list the host or a `*.` wildcard one label above it (`secret_host_not_listed`).
- Limits per record: 30 s, 256 MB, 256 KB of output. A record that breaks one fails on its own; the other records go on.
- A record whose code may have run is never run again: it fails `code_unknown_outcome`. Check the target before you retry it by hand.
- Free in credits. With `workflows_code` on, a test runs code without `allowedHosts` for real on the test records. Code with `allowedHosts` is simulated (output `{}`) unless the test names the step in `live_steps`.

## Limits

| Field | Meaning |
|---|---|
| `creditsPerMonth` | required to publish: the monthly credit limit the workflow starts with. The first publish writes this, `creditsPerRun`, `runsPerDay` and `atLimit` to the workflow's spend limits when it has none: at most the workspace's default numbers when the publisher lacks the billing permission, and nothing in a workspace under a done-for-you maximum. From then on the spend limits apply, and changing these fields does not change them |
| `creditsPerRun` | credits one run may spend |
| `runsPerDay` | runs a day |
| `atLimit` | what happens at a limit: `pause` (the workflow turns `off`), `ask` (the run waits in Needs attention) or `hold` (runs wait until the window resets). Left out, the workflow's spend limits start from the workspace's at-limit rule (`pause` unless the workspace changed it) |
| `maxConcurrentRuns` | how many runs of the workflow go at the same time, 1 to 100; publishing it needs `workflows_power`. A run counts from its first step until it ends or parks on a wait. One with no free slot waits its turn before its first step (its run reads show `hold: {"reason": "concurrency", "since": ...}`). A run whose wait ends always goes on and counts again, so the count can pass the cap for a moment. Test runs are not counted. Left out, no cap |
| `concurrencyScope` | what the cap counts: `workflow` (the default: all the workflow's runs) or `record` (each lead, person or account's runs on their own; a run about no record counts with the workflow's). Does nothing without `maxConcurrentRuns` |

Credits are whole credits. Every number must be more than 0, and an unknown `atLimit` is refused (both `invalid_limits`); `maxConcurrentRuns` outside 1 to 100 or another `concurrencyScope` is `invalid_concurrency`. A workflow with an `account.research@1` node needs `creditsPerRun` and `creditsPerMonth`, when set, of at least 20: outside the LinkedIn connections enrich job each research run the step opens counts 20 credits against them (`invalid_limits` at publish). `limits` has no other fields.

To start at most one run per record in N days, set `oncePerRecordDays` in the trigger's `with`. These take it: `trigger.signal@1`, `trigger.website_visit@1`, `trigger.account_hot@1`, `trigger.opportunity_stage@1`, `trigger.hot_page@1`, `trigger.reply@1`, and with `workflows_power` `trigger.engagement@1`, `trigger.studio_form@1` and the four record change triggers.

## Save to field

`save` writes a step output onto the run's record. Standard targets:

- Account: `account.name`, `account.stage`, `account.ownerMemberId`, `account.fitScore`, `account.whyNow`, `account.angle`, `account.cadenceDays`, `account.industry`, `account.fundingRound`, `account.employeeCount`, `account.revenueRange`, `account.hqLocation`, `account.hqCity`, `account.hqCountry`, `account.foundedYear`, `account.linkedinUrl`, `account.kenCompanyId`.
- Person: `person.fullName`, `person.firstName`, `person.lastName`, `person.title`, `person.email`, `person.linkedinUrl`, `person.kenPersonId`, `person.ownerMemberId`.
- Lead: `lead.ownerMemberId`, its one standard field.

`account.*` targets work on account and person runs, `person.*` only on person runs, and `lead.*` on lead runs (`invalid_save_target` or `save_target_record_mismatch` otherwise). A save never overwrites an account or person field that a person set by hand, custom fields and `ownerMemberId` included, but a save to `lead.ownerMemberId` always replaces the lead's owner.

`account.custom.<key>`, `person.custom.<key>` and `lead.custom.<key>` need a custom field in the workspace:

- See the targets, custom fields included: `workflow_data(operation="workflow-fields-list", client_id=..., object="account")`.
- Create a missing one: `workflow_data(operation="workflow-fields-create", client_id=..., object="account", key="icp_tier", type="text")`, then use `account.custom.icp_tier`.
- `workflow-fields-update` changes a custom field's label, never its key or type.
- `workflow-fields-delete` removes one no published workflow saves to or reads. An account or person field is archived and keeps its key where the workspace has Settings > Fields (`custom_fields` on); a lead field, or any field where it is off, is deleted and its key is free again. A save to an archived field fails with `archived field` until someone restores it in Settings > Fields.

`"saveOutputs": true` on an AI step (`ai.qualify@1`, `ai.prompt@1`, `ai.research@1`, `ai.condition@1`) saves each top-level output that has a value as a custom field, with no `save` list and no field to create first: `<root>.custom.<stepId>_<output>` (`account.custom.qualify_score` on an account run), or `<root>.custom.<output>` for `ai.prompt@1`.

- A missing field is created on the first write (type from the value, label from the step title and the output), and an existing one keeps its type. Numbers and true/false keep their type, lists of plain values are joined with `; `, and objects are saved as JSON text. An explicit `save` on the same step that names the same field wins.
- `ai.prompt@1` saves only the outputs its `outputSchema` declares under `properties` (only `text` without one).
- Skipped, with a warning in the step's log: an undeclared `ai.prompt@1` output, and one whose key a custom field cannot have (no letters, over 64 characters, a standard field's name, or on a lead a variable Kenso reserves such as `tracking_link_1` or `unsubscribe_link`).
- Place runs, and runs about no record, save nothing.
- A deleted auto-created field comes back on the next run; an archived one does not, and its output is skipped with `archived field` in the log until the field is restored.
- An account or a person holds at most 500 live custom fields: past that a new output's field is not created and its value is not saved.

## Knowledge prompt links

An AI step's text can come from a Knowledge prompt: the `instructions` of `ai.agent@1` and `ai.qualify@1`, the `prompt` of `ai.prompt@1` and the `focus` of `ai.research@1`. `with.knowledgePromptId` names the prompt and sits next to that text. The step always runs its own text; nothing reads the prompt at run time. Leave `knowledgePromptId` out unless the text came from a Knowledge prompt.

- Link, or revert to the prompt: read it with `knowledge_prompts(operation="get", knowledge_prompt_id=...)`, then in one `workflows(operation="update", ...)` set `knowledgePromptId` and copy its `body` into the text. The step is synced while its text equals the body, and edited once it differs.
- Unlink: remove `knowledgePromptId`. The text stays.
- Save a step's text as a template: `knowledge_prompts(operation="create", name=..., type=..., body=<the text>, applies_to=[])`, then link the new id.
- A body change (`knowledge_prompts(operation="update", ...)`) rewrites the text of linked steps still equal to the old body in each workflow's draft, and bumps that draft's version. Published versions never change; publish the draft to ship it. Edited steps keep their text. `usedIn` on the prompt lists every linked step of each draft and published version.
- The id must be a Knowledge prompt of this workspace (`knowledge_prompt_not_found`). A deleted prompt keeps its link and the step its text. The prompt's type need not match the step.
- Write the id as a whole number above 0, as `12` or `"12"`. Any other form (`"012"`, `"+12"`, `" 12"`, `0`, `12.0`) is `invalid_knowledge_prompt_id`. The draft save refuses both codes too.

## Authoring rules

Write every definition to these, whether you build it, fill a template or write it by hand:

1. `kenWorkflow: "1"`, a `name` of up to 120 characters, property names exactly as above.
2. Step ids are slugs that never equal a reference root.
3. A `logic.branch@1` step has no `next`; every arm has `next` (`[]` to end the run), and at most one arm is `else`.
4. Every reference names the trigger, a record root, `run`, `item` inside a for-each body, or an upstream step id, and its path exists in that type's output.
5. Every `when` is a boolean formula.
6. `limits` is present with `creditsPerMonth`, `creditsPerRun`, `runsPerDay` and `atLimit` (use `"ask"`), so publish mode reports no `limits_required`.
7. `save` targets are standard fields (or existing custom fields) that match the trigger's record type (a place workflow has none: use `place.deliver@1`).
8. `{{secrets.NAME}}` appears only in the `headers` of an `http.request@1` step, the `secret` of a `webhook.send@1` step and the `webhookUrl` and `authToken` of a `clay.enrich@1` step; a `code.run@1` step lists the names in `secrets`, no braces. A step that sends a secret writes out its url's scheme, host and port (`https://api.example.com/...`), or takes the whole url from one secret (`{{secrets.CLAY_WEBHOOK_URL}}`): references may fill only the path and query. Publishing a step that sends or lists a secret, or running it live in a test (also when you replay, restart or retry that test run), needs the Integrations permission.
9. On a lead trigger, `campaign.promote@1` runs before any `send.*`, `account.*` or `data.find_people@1` step. Promoting a lead stops every campaign sequence at its company, so say so when you describe the workflow.
10. Every `send.*` and `reply.draft_in_thread@1` step, and every `browser.run@1` step with `canSubmit: true`, has `"approval": "required"`, unless the user asks for automatic sends on `send.linkedin@1`, `send.whatsapp@1`, `send.imessage@1` or `send.text@1` and the workspace has `workflows_auto_send`. Without that flag those four stay `"required"` too, whatever the user asks: publish refuses `"auto"` with `approval_required`. Never set `"auto"` yourself on `send.email@1`, a reply or a submitting browser step: where the workspace allows it, that goes out with no person reading it. `send.facebook@1`, `send.instagram@1` and `send.sms@1` always wait for a person in Today, whatever their `approval`.
11. A send, Slack or `crm.*` step that has steps after it carries `"onFailure": "continue"`.
12. After a `trigger.webhook@1` that creates no person (no record): no `campaign.promote@1`, no `ai.research@1`, no `account`, `person` or `lead` references and no `save`. AI steps read the delivery from `{{trigger.fields.email}}` and the like in their `instructions`.
13. `crm.*` steps need a connected CRM (`requires` `{"kind": "app", "key": "crm"}`) and the `ingestion` flag (and `crm_sync` for steps that write). `fields` keys are Kenso catalog keys the workspace mapped Kenso-to-CRM (`person.first_name`, `person.last_name`, `person.email`, `person.title`, `person.phone`, `person.linkedin_url` (HubSpot only), `account.name`, `account.domain` by default) or raw CRM api names. A value that renders null or blank is skipped, never written as a clear, and listed in the step's `fieldsSkipped` output; give the step a `when` (for example `{{verify.email}} != null`) when it has nothing to write without that value. `crm.create_opportunity@1` is not retried and needs a `stage` id from the CRM pipeline.

## Step types

`workflows(operation="step-types-list", client_id=...)` is the catalog: every type with `inputSchema`, `outputSchema`, `example`, `exampleOutput`, `cost`, `requires`, `test` (`live`, `simulate` or `sample`) and `sideEffects`. Filter with `kind` (`trigger`, `source`, `data`, `ai`, `action`, `logic`, `human`, `code`). `workflows(operation="step-types-get", client_id=..., type="send.email@1")` reads one. Copy `example` as the starting `with` and read `exampleOutput` for the paths later steps can reference. In a test run a `simulate` or `sample` step returns its `exampleOutput` unchanged, so check its rendered `input` in the run instead. Each `requires` entry is `{"kind": "app" | "secret" | "flag", "key": ...}`, all of which must hold, or `{"kind": "any_flag", "key": <first flag>, "anyOf": [<flags>]}`, which holds when any one of the listed flags is on (`data.find_phone@1` runs with `calls` or `whatsapp`).

### Scoring and segments

**`ai.qualify@1`** scores a record from 0 to 100 and says whether it fits. Describe the fit in plain words with any of `audienceDescription` (who the audience is), `qualificationCriteria` (what a record must have to qualify), `disqualificationCriteria` (what rules one out) and `scoringCriteria` (how to score), each at most 4,000 characters, or the older single `criteria`; with none of them it scores against the workspace's ideal customer profile. It returns `score`, `fit` and `reasons`. `fit` is the yes or no answer when an audience, a qualification or a disqualification is given, else a score of 70 or more. Filter or branch on `{{qualify.fit}}` or `{{qualify.score}}`. The step has no segments of its own: to put a campaign's lead in one of that campaign's segments, use `campaign.segment@1`.

**`campaign.segment@1`** (campaign workflows; optional `overwriteExisting`, false by default) puts the lead in one of its campaign's segments the way the campaign's Settings do: the first rule segment whose rules match, top to bottom; else, when the campaign has AI segments, the one whose description fits best (the default segment included); else the default segment.

- A lead already in a non-default segment keeps it unless `overwriteExisting` is true; then it is placed again, and goes to the default segment when nothing takes it.
- It returns `segmentId`, `segmentName`, `assignedBy` (`rules`, `ai`, `kept`, or `none` when no rule matched and the campaign has no AI segment besides the default) and `reason` (the AI's, else empty). Leads are collected for up to 15 minutes and run in batches of up to 250.
- It is free for a lead placed by rules, kept, or assigned without a model call (a campaign with one AI segment candidate), and charged like `campaign.ai_segments@1` for a lead the AI places. The estimate prices it like `campaign.ai_segments@1`; estimated by `workflow_id`, a campaign whose segments never need the model (rule segments, or at most one AI segment candidate) shows it free.
- Use it in place of `campaign.manual_segments@1` and `campaign.ai_segments@1`, which still run for workflows that have them.

### AI agent

**`ai.agent@1`** works toward `with.instructions` in tool rounds and calls only the tools named in `with.tools` (none by default; an unknown name fails the step):

| Tool | What it does |
|---|---|
| `web_fetch` | reads one public web page |
| `ken_search_companies`, `ken_search_people` | Kenso Search |
| `email_copy_grade` | Kenso's copy grade of one email, the same grade the app gives: score 1-10, band `keep`, `rewrite` or `start_over`, alarm questions and a score per question; each call takes one unit of the workspace's copy grade limit, 20 a minute and 500 a day, and no credits |
| `email_copy_lint` | Kenso's email-review rules: `passed`, the reject and flag counts and each failed rule; free |
| `email_copy_sameness` | how samey 2 to 500 texts one prompt wrote are: the share that open with the same first words and the share that nearly copy each other, with `flag` or `reject` findings from 15 texts; a leading PS label is ignored; free |
| `email_copy_ai_check` | how one text reads to Pangram, an AI-text detector: verdict `ai`, `mixed`, `human` or `too_short`, the AI, AI-assisted and human shares, and the passages it flagged; at least 50 words; each new check is charged to the workspace, a repeat of the same text is free, 25 a day and fewer on the Free plan. Report it as it is and never rewrite a text to change the verdict. |
| `domain_auth_check` | SPF, DMARC with its policy and MX as public DNS shows them, and DKIM for the common selectors `google`, `selector1`, `selector2`, `default`, `k1` and `s1` only; free. DKIM not found there is not a failure: the domain may sign with another selector. It looks up a subdomain as written only when `with.instructions` or the record names it (`dana@mail.acme.com` in the record's email field); any other is checked at its registrable domain. |
| `domain_blocklist_check` | Spamhaus DBL, SURBL and URIBL, each `listed`, `not_listed`, `unchecked` or `error`; free |

The domain tools take any public domain, an email address or a URL and refuse IP addresses, private names and Kenso's own hosts. A tool that fails answers the agent with an error and the step goes on. To review an email someone sent, name `email_copy_grade`, `email_copy_lint` and the two domain tools, and ask for the findings in `returns`.

### CRM

The `crm.*` steps act on the workspace's connected CRM and cost nothing.

- **`crm.lookup@1`** finds a company, contact or deal and returns `found`, `externalId`, `externalUrl`, `fields`, `accountId` and `personId`.
- **`crm.upsert@1`** creates or updates a company (keyed by `domain`) or a contact (keyed by `email`), so a re-run is safe, and returns `externalId`, `externalUrl` and `created`.
- **`crm.update@1`** changes fields on a record the CRM already has, named by `externalId`, `email` or `domain`, or by the run's record when it has a CRM link, and returns `externalId`, `externalUrl`, `changed`, `fieldsSkipped` and `fieldsKept`. `onlyWhenBlank` lists `fields` keys to write only where the CRM record has no value yet (a value it keeps is in `fieldsKept`). `skipUnmapped: true` leaves out a Kenso key the workspace has not mapped Kenso-to-CRM instead of failing with `field_not_mapped`, so one workflow runs on every CRM.
- **`crm.create_opportunity@1`** opens a deal at a `stage` and returns `externalId`, `externalUrl`, `created` and `opportunityId`. With Kenso's deal sync on and the deal in its pipeline (a blank `pipelineId` takes the settings pipeline), it keeps one deal per opportunity: when the run's account's open opportunity already has a CRM deal, it returns that deal with `created` false and writes nothing; otherwise it links the new deal to that opportunity. Without an open opportunity, or with deal sync off, every run creates a deal.

Kenso's own contact fields `ken.seniority`, `ken.department` and `ken.location` (and `person.company_name`: HubSpot `company`, a Salesforce lead's `Company`) take Kenso Search's values; a `ken.*` field is skipped until contact sync is on, because Kenso creates its fields in the CRM then. Put `"onFailure": "continue"` on a CRM step that has steps after it: a CRM outage must not stop the email.

### Ad audiences

The `ads.*` steps build matched audiences on the workspace's connected ad platform (`provider` `google_ads`, `meta_ads` or `linkedin_ads`), cost nothing and need the `ad_audiences` feature. Kenso's audience sync (every 6 hours) then creates the audience, uploads hashed emails and removes anyone who unsubscribes, bounces, is blocklisted or deleted.

- **`ads.add_to_audience@1`** (`audienceName`, optional `removeAfterDays` and `leadId`) puts the run's lead (a person run's newest lead) into the workflow's own audience, one per platform, and returns `adAudienceId`, `added` and `reason` (`already_in`, `no_email`, `no_lead` or `library_contact`) when not added. With `removeAfterDays` a person leaves that many days after the last run that added them.
- **`ads.sync_campaign_audience@1`** takes `campaignId` (a campaign workflow defaults to its own campaign) or `campaignStatuses` (`active`, `draft`, `building`, `ready`, `paused`, `completed`, `error`, `archived`). It gives each campaign without one the same audience Settings > Integrations > Ad platforms creates, at most 50 a run, resumes a paused one, makes again one a member deleted (the workflow owns those audiences; use `campaignId` to keep a campaign out) and never deletes. It returns `created`, `alreadyPresent` and `skipped`. `enhancedMatching: true` (`meta_ads` and `linkedin_ads` only) also uploads the hashed personal emails, and on `meta_ads` phone numbers, Kenso's licensed people data holds for the leads.

Both fail with a setup error (`ad_not_connected`, `ad_needs_reconnect`, `ad_account_required`, `feature_disabled`) until the platform is connected with an ad account picked. A provider Kenso cannot connect yet (`linkedin_ads` before LinkedIn Ads ships) fails the run with `invalid_input`. A workflow's audience keeps syncing after the workflow stops, until each member's window ends. The templates `clickers-to-meta-audience` and `ready-campaigns-to-ad-platform` use them.

### Adding people and leads

| To add | Use |
|---|---|
| the person of a `trigger.linkedin_post_engagement@2` run | `campaign.add_person@1` |
| the person of any other person or lead run | `person.add_to_campaign@1` |
| anyone else, by fields, from any run | `campaign.add_lead@1` |
| a sender by email address, as a person on an account | `person.intake@1` |

In the three campaign steps a carried key new to the campaign joins its catalog only while the campaign has room under its 50 variables.

**`campaign.add_person@1`** (`campaignId`) adds the person to a regular campaign as a lead, through the LinkedIn import rules (dedupe and do-not-contact apply, each new lead reserves lead credits). It writes the engagement to the lead's variables `linkedin_source`, `linkedin_source_url`, `linkedin_headline`, `linkedin_comment` and `linkedin_post_text` (the last two only when `{{trigger.ownPost}}` is true). A new lead also gets the person's saved custom fields as custom variables (the `linkedin_*` ones win a clash). It returns `leadId`, `created` and `reason` (`already_in_campaign`, `not_imported`, `simulated`). It fails with `no_linkedin_engager` on a run another trigger started, `campaign_not_found`, `campaign_trigger_mode` or `campaign_closed` (archived or completed) for the campaign, `feature_disabled` without `linkedin_signals`, and parks the run on `lead_limit`. Free.

**`person.add_to_campaign@1`** (`campaignId`; optional `segment`, a segment name or id, the default segment when left out; `skipIfInCampaign`, true by default) adds the person to a campaign of the workspace as a lead, the way a lead upload of one person does: dedup, the blocklist, lead credits and the contact allowance apply as for an upload, and it adds no workflow credits.

- The segment you name sticks: only that segment's own filter rules can still move the lead out.
- Everything the workflow saved on the person or lead (its custom fields, such as a score or an opener a step saved) travels with the lead as custom variables the campaign's emails can use.
- It returns `added`, `campaignId`, `contactId`, `segment`, `reason` (`already_in_campaign`, `blocklisted`, `duplicate`, `excluded_country` or `invalid` when nothing was added; `limit` when the lead was added but the contact allowance is used up) and `detail`.
- Validate and publish report `campaign_not_found` or `segment_not_found` for a literal campaign or segment that is not the workspace's; out of lead credits, the run waits in Needs attention. It needs the `workflows_plain` feature and never sends. Free.

**`campaign.add_lead@1`** adds one lead to a regular campaign from any run, one about no record included, the way `POST /v1/campaigns/{campaignId}/contacts` does.

- `with`: `campaignId`, and the lead fields `email`, `firstName`, `lastName`, `title`, `linkedInUrl`, `companyName`, `companyDomain`, optional `emailValidity` (`safe` for an email you already verified) and `customVariables`, an object of up to 50 keys. Every field takes a reference, so it works inside `logic.for_each@1` with `{{item.*}}`. It never reads the run's own person.
- The campaign's dedupe, the blocklist and do-not-contact apply, and a new lead reserves lead credits. Custom variables merge into the lead's: a new key joins the catalog with AI context off (the AI lines read it, and a prompt may name it as `{key}`; qualification reads it only when its prompt names it), a null or empty value clears it, a number or true/false is written as text. On a run about a record, the record's saved custom fields go along too; the step's own `customVariables` win a clash.
- It returns `leadId`, `status` (`created`, `updated` for an email or profile the campaign already has, `skipped` or `failed`), `sendable`, and `reason` and `message` when skipped or failed (`duplicate`, `blocklisted`, `already_contacted`, `invalid_email`, `excluded`, `validation`, `other`, or `simulated` in a test).
- It parks the run in Needs attention with `campaign_not_found`, `campaign_trigger_mode` or `campaign_closed` (archived or completed) for the campaign and on `lead_limit`, and fails with `invalid_input` for a bad `emailValidity`, an object or list custom variable, or no lead field set.
- Free.

**`person.intake@1`** creates or matches a person from an email address through lead intake: the workspace's person with that email, else a new one on their company's account (created when the workspace's intake settings allow it; a free-mail sender gets none), a new lead in Today while lead intake is on.

- `with`: `email` (usually `{{trigger.from}}`), optional `name` (e.g. `{{trigger.fromName}}`), `source` (a person source, `inbound_email` by default), `sourceDetail` (e.g. the Gmail label name) and `createFreeMailAccount` (false by default). Without an account `send.email@1` cannot reach the person, so set `createFreeMailAccount: true` to give a free-mail sender (gmail.com and the like) who has no account one named after them, with no domain (not while the workspace's intake settings create no accounts); a sender on a company domain or with an account is untouched.
- Put it after a check with `when`, so only the senders that pass become people, for example `trigger.mailbox_label@1` with `createPerson: false`, then `ai.agent@1`, then `person.intake@1` with `"when": "{{write.result.skip}} == false"`, then `send.email@1` with `inReplyTo: "{{trigger.messageId}}"`.
- A run about no record becomes about that person, so `send.email@1`, `account.*` and `person.*` steps after it act on them and later steps read `{{person.*}}`; a run that already has a record keeps it and only gets the ids. It returns `personId`, `accountId`, `created` and `runRecord` (true when the run became about the person).
- It needs the `lead_intake` feature (publish reports `feature_disabled` without it): while that is off a run waits in Needs attention and goes on once it is on. A spent people intake quota delays the step; an address intake refuses skips the step and the steps after it (`intake_refused`). Running it again matches the same person. A test run creates nobody and returns the example output. Free.

### Finding an email

**`data.find_email@1`** finds the work email of the run's person or lead. To find someone else, on any run (one about no record included), give the person as fields: `firstName`, `lastName`, `companyDomain`, `companyName` and `linkedInUrl`, usually references to `{{item.*}}` or an earlier step inside `logic.for_each@1`.

- It needs `firstName` and `lastName` with `companyDomain` (or `companyName`, which fewer finders search by), or `linkedInUrl` alone (Kenso Search fills in the name and domain it knows). A blank field counts as not given, and fields too few to search fail with `invalid_input`, as do the fields with `personId`.
- Setting any of them, even to a reference that comes out empty, makes the step read only them: it never touches the run's own person or lead and saves the email nowhere, so pass `{{<id>.email}}` on, usually to `campaign.add_lead@1`'s `email`.
- The waterfall, `providers`, `acceptCatchAll` and `acceptUnverified` work as for a record, and so does the cost: a found email at the rate card's price, charged only when it returns an email it found.
- It returns `email` (null when none was found), `status` (`verified`, `catch_all`, `unverified` or `not_found`), `source`, `tried` and `customerKey`. In a loop give it `"onFailure": "continue"`, and the next step `"when": "{{<id>.email}} != null"`.

### Finding a mailing address

**`data.find_address@1`** ("Find mailing address") finds the business address to mail the run's person at. The person's own saved Google Maps place comes first when they have one, ahead of the company's offices. When they have none, or the map check does not confirm it, the step works out the company the person works at and collects that company's offices: Kenso's company data, then the company website, then a web search when no office was found. The website is read also when Kenso's company data already holds an office in the person's city: an office the website prints comes before one it does not. It picks an office in the person's city, else one in the person's country (the nearest, else the headquarters), else one abroad, and checks the best picks on a map. It never returns a home address. An address a gift cannot be delivered to is set aside, whichever source names it: a PO box, a private mailbox (`PMB`), and the known addresses of registered agents, virtual offices and mail forwarders (such as 251 Little Falls Drive in Wilmington, or a numbered mailbox at 2261 Market Street in San Francisco). An office that prints a PO box after its street is kept, without the box. One that prints the box before the street is set aside: the box is read as its address. A company with no other address ends `held` with `no_office_found`, and the step's log says how many addresses were set aside. Only the person's own Google Maps place is not screened.

- `with`: `personId` (optional). Without it the step works on the run's own person, or on the person linked to the run's lead.
- It returns `status`, `ready` or `held`. When held, `reason` says why (`no_person`, `no_company`, `no_office_found` or `not_confirmed`) and `reasonText` says it in plain words.
- The address is `addressLine1`, `addressLine2`, `city`, `region`, `postalCode`, `country` (a two-letter code) and `formatted` (all of it on one line, in the order its country writes it), with `personId` (the person it is for) and `companyName` (the company the step worked out). A result held with `not_confirmed` still carries the address it found, so a person can judge it.
- The evidence is `kind` (`office`, `headquarters` or `place`), `match` (how the office was picked: `same_city`, `nearest`, `headquarters` or `first_listed`), `confidence` (`high`: the person's own place, or an office in their city that the company website prints; `medium`: an office in their city that the website does not print, or one elsewhere in their country that it does, where every office counts as in their country when it is not known; `low`: everything else, such as an office abroad), `source` (`place`, the person's Google Maps place; `ken_search`, Kenso's company data; `website`, the company website; `research`, a web search) and `sourceUrl` (the page the address was read on: set only for `website` and `research`, null for `place` and `ken_search`).
- `held` is a finished step, not a failure: the step succeeds and the run goes on, so `onFailure` never sees it. Branch on `status` instead: give the step that needs the address `"when": "{{address.status}} == 'ready'"`, or route both outcomes with a `logic.branch@1` arm on the same formula.
- A `ready` address is saved on the person as the custom fields `mailing_address`, `mailing_street`, `mailing_city`, `mailing_region`, `mailing_postal_code` and `mailing_country`. `mailing_address_source` is saved only when the address came from a page (the website or the web search); otherwise an old saved source is cleared. A held result and a test run save nothing.
- It needs the features `workflows_power` and `workflows_find_address` on the workspace: publish refuses the workflow without them (`feature_disabled`).
- It is charged for what it reads, whether or not an address is found: per page read on Kenso's key and per web search, plus one unit when a model read the website and one unit for the web research, however many rounds it took. A `held` result that read pages is charged for them. The run estimate counts every person at what a typical person costs, well under the most one person can cost, which is what a run holds before the step runs. A company Kenso already looked up costs 0: its offices are kept for 30 days and a company with no office found for 7 days, or 6 hours when a page could not be read. Pages read on the workspace's own key are free, and so is a step that fails.
- The step fails, so `onFailure` runs, when the address check stays unavailable through its retries. When the feature is turned off for the workspace after publish, the run waits in Needs attention instead and goes on once it is on.

Inside `logic.for_each@1`, over the people an earlier step found:

```json
{ "id": "each_person", "type": "logic.for_each@1", "with": { "items": "{{people.people}}", "steps": [{ "id": "address", "type": "data.find_address@1", "with": { "personId": "{{item.personId}}" } }] } }
```

As one step on a person run:

```json
{ "id": "address", "type": "data.find_address@1", "with": {} }
```

### Kenso's own API

**`http.request@1`** reads Kenso's own API with no key and no secret: write the `url` as a `/v1/` path (`/v1/campaigns/{{trigger.campaignId}}`) or as `https://api.ken.so/v1/...`, and set no `Authorization` header (one you set is sent as written instead). Never ask the user for a Kenso API key or a secret for this.

- The step calls it as the run's workspace (it sets `X-Ken-Workspace-Id` and, unless you set one, `Ken-Version: 1.1`), with the Viewer access of the person who last saved the workflow. In a test run it calls as the person who tests it instead.
- Read-only: `GET`, `HEAD`, or `POST` to a search (`/v1/search/people`, `/v1/search/companies`, `/v1/search/companies/people`, the two `facets` routes, `/v1/job-postings/search`) or to the job posting filter lookup (`/v1/job-postings/filters/resolve`). The API answers 403 to any other write; a `PUT`, `PATCH`, `DELETE` or `OPTIONS`, or an `X-Ken-Workspace-Id` that names another workspace, fails before it is sent. So never use it to add a lead (`campaign.add_lead@1`) or find an email (`POST /v1/email-finds`: use `data.find_email@1`).
- Write Kenso's server in the url yourself: a url whose server or `/v1/` prefix comes from a reference gets no key.

### Studio page

**`studio.page@1`** (`templateId`, optional `to`, `slots`, `executor`, `waitMinutes`) fills one Studio page for the run's account and returns the person's tracked link. One page per account and template: a later run refills the same page (a live page stays live and keeps its links).

- `templateId` is a published page or doc template of the workspace (not an email or recruiting template). `to` is `record` (the run's person, the default), a committee role (its top priority stakeholder) or a person id; the person must be a live stakeholder of the account. `executor` is `ken` (the only one a workflow runs).
- `slots` maps slot names to values the fill starts with, usually references such as `{"intro": "{{grade.body}}"}`. Each is checked against the slot's schema (a bad value fails that slot, which shows its fallback), unknown slots are dropped with a warning, a recipe step whose every slot is given is skipped, and later prompts read the given values.
- The run waits for the fill up to `waitMinutes` (default 30, at most 120); past it the step fails.
- A page that is ready (every grade passed) gets the person's link: the output has `status` `ready`, `assetId`, `state`, `url`, `previewUrl`, `slotStatus` and `charged` (true when this link was the page's first and published it). A page that needs review or failed gets no link: the step fails with `page_needs_review` (`status` `needs_review` with `message` stays in its output), so put `"onFailure": "continue"` and a branch on `{{<id>.status}}` before a send that needs `{{<id>.url}}`.
- Studio charges it, not the run: the fill's data in credits, its AI work on the plan's AI limit (or in credits on a plan without one), and the page's first link (free on a plan with an AI limit, else 1 credit), which the estimate shows as a `chargedBy: "studio"` line. A test run returns `exampleOutput` and fills nothing. It needs the `studio` and `accounts` features.

### Events, podcasts and social

**`data.find_events@1`** (optional `with.monthsAhead`, 1-12, 6 by default; `with.maxSuggestions`, 1-50, 25 by default; `with.minRelevance`, 0-100, 50 by default) runs on a schedule trigger with no record. It searches the free public listings of Luma, dev.events, AllEvents and Meetup for in-person, hybrid and online events in the window, and skips events the workspace already has as an event or a suggestion. It scores the rest against the workspace's ICP, Knowledge and live target accounts (one named as speaker, sponsor or exhibitor raises the score) and writes the best as Suggested events on Accounts > Events. It never creates an event, a touch or an import. It costs no credits. Its output is `candidates`, `scored`, `suggested`, `skippedKnown`, `sources` (`source`, `reads`, `candidates`, `error`), `inputTokens` and `outputTokens`; a source that fails reports its `error` and the step still succeeds. It needs the `accounts` and `event_outbound` features. The template `find-relevant-events-weekly` runs it every Monday.

**`data.podcasts@1`** (optional `with.subject`, `auto` by default, `person` or `company`; `with.includeTranscript`, true by default; `with.maxAppearances`, 1-5, 3 by default; `with.publishedWithinMonths`, 1-60, 24 by default) finds podcast appearances and what was said on them.

- On a person or lead run it finds the person by LinkedIn URL, else by name checked against their company, so a namesake at another company comes back `not_found` and is never attached, and lists the episodes they were a guest on and, with `includeTranscript`, their own lines from their best recent episode. On an account run (or `subject: "company"`) it reads podcast mentions of the company, only when the podcast index knows it, and up to 3 of its most senior people who were guests, with one transcript.
- Its output is `status` (`found`, `no_appearances`, `not_found`, `not_identified` or `failed`), `found`, `guestName`, `appearanceCount`, `latestShow`, `latestEpisodeTitle`, `latestEpisodeDate`, `latestEpisodeUrl`, `appearances`, `quotes`, `guests`, `aiContext` (a block for Ken's writer), `firecrawlCredits` and `reused`.
- On a lead run a found person result (not `subject: "company"`) is also saved as the lead's `ken_podcast` custom value, which Ken's writer reads for emails, LinkedIn notes and voice notes and `{{lead.custom.ken_podcast}}` renders. The key is reserved: an upload cannot set it. A test run keeps it in the output only, and a miss never clears an older value.
- It is priced by what the lookup used on Kenso's key (nothing on the workspace's own Firecrawl key): about 3.47 credits for a person found with a transcript, 0.5 for a person not found, at most 10.4 for a company. A result for the same person or company and the same options from the last 30 days is reused at no charge. It needs the `podcast_enrichment` feature.

**`data.social_lookup@1`** (optional `with.urls`, up to 10 social links as text or references such as `{{lead.linkedinUrl}}`, the run's person or lead LinkedIn URL (an account's LinkedIn page on an account run) when left out; `with.posts`, true by default; `with.postsLimit`, 1-10, 5 by default; `with.postsSinceDays`, 1-365, 90 by default) reads LinkedIn, Facebook, Instagram, X, TikTok, YouTube and Crunchbase links and, with `posts`, the LinkedIn profile's most recent posts.

- Its output is `status` (`found`, `no_records` or `running`), `records`, `profileUrl`, `summary` (name, headline, location, followers and the posts as `- yyyy-MM-dd: text`, at most 1,500 characters) and `keySource` (`kenso`, `workspace` or `cache`). A read social data answers later parks the step and it runs again on its own.
- On a lead run the summary is also saved as the lead's `ken_social` custom value, which Ken's writer, segmentation and qualification always read (the key is reserved: an upload cannot set it); a test run keeps it in the output only, and a lead with nothing found keeps its old value. A lead with no link, or only links social data cannot read, is skipped.
- It costs 0.15 credits per record read on Kenso's key (a profile and 5 posts: 0.9 credits), nothing on the workspace's own social data key, and nothing for a profile read in the last 7 days or posts read in the last 24 hours. It needs the `social_data` feature.

**`data.social_search@1`** (`with.platform`; `with.type`, the search; the fields it reads: `url`, `keyword`, `location`, `country` (two letters), `company`, `firstName`, `lastName`; optional `with.sinceDays`, 1-365; `with.limit`, 1-100, 10 by default) runs one social search:

| `platform` | `type` (fields it reads) |
|---|---|
| `linkedin` | `posts_by_profile`, `posts_by_company` (`url`); `jobs_by_keyword` (`keyword`, `location`); `jobs_by_company` (`company`); `people_by_name` (`firstName`, `lastName`) |
| `facebook` | `posts_by_page`, `posts_by_group` (`url`); `ads_by_keyword` (`keyword`) |
| `instagram`, `x` | `profile_by_username` (`keyword`, the username); `posts_by_profile` (`url`) |
| `tiktok` | `posts_by_keyword`, `profiles_by_search` (`keyword`); `posts_by_profile` (`url`) |
| `youtube` | `channels_by_keyword`, `videos_by_keyword`, `videos_by_hashtag` (`keyword`); `videos_by_channel` (`url`) |
| `crunchbase` | `companies_by_keyword` (`keyword`) |

Its output is `status` (`found`, `no_records` or `running`), `count`, `records` (each `url`, `platform`, `kind`, `name`, `text` clipped to 1,000 characters, `postedAt` and `metrics` with `followers`, `likes`, `comments` and `views`) and `keySource`; a `logic.for_each@1` over `{{search.records}}` (with the step's id `search`) works on each record. It writes nothing on the run's record. It costs 0.15 credits per record on Kenso's key, nothing on the workspace's own social data key, and nothing for the same search within 24 hours. It needs the `social_data` feature.

### Steps you cannot use

- `data.save_email@1`, `system.send_plan@1` and the trigger `trigger.system_contacts@1` belong to Kenso's own workflows: validate reports `system_only_step` for them in any other.
- `account.map_committee@1`, `person.research@1` and `account.plan@1` run only inside Kenso's LinkedIn connections enrich job. In any other workflow, your own install of the job's templates (`linkedin_connections_enrich`, `linkedin_connections_enrich_accounts`) included, validate reports `enrich_job_only_step` (a warning in draft, where a run stops with `no_spend_scope`; an error in publish). Remove the step, and start a connections enrich job on the LinkedIn seat to run it. `account.research@1` runs in any workflow.

### Sends

Every `send.*` step needs the `accounts` feature and acts on a person of the run's account. `to` is a committee role, `"record"` (the run's person) or a person id. Approval, the Contact limits and `unsourced_claim` apply to each. A test run simulates the send and creates no touch.

**`send.email@1`** answers an email inside its thread with `with.inReplyTo`, the `msg_` id of a stored email of the workspace (a message's `id` from the `threads` facade; `{{trigger.messageId}}` of `trigger.reply@1` is the stored id, not a `msg_` id).

- The touch goes out as the `Re:` of that email in its thread, and the thread's subject replaces `subject` (the step log says so). A thread with a newer send still threads on the named email.
- Without `to` it goes to the person who sent that email, who must be on the run's account. A reply quotes the email it answers, so it goes only to someone on that email (its sender, a To or a Cc). An unknown id, an email of another workspace, or a `to` who is not on the email fails the step `message_not_found`.
- `with.fromInbox` names the inbox to send from, by id or address. Without it the touch sends from the account's Sends from inbox, else its owner's primary inbox, and with `inReplyTo` from the inbox that received that email. An unknown or deleted inbox fails it `inbox_not_found`. The inbox owner approves the touch in Today.
- A member's own mailbox sends, and its mail is answered, only for the person who published the workflow: publish refuses a literal `fromInbox` naming another member's mailbox with 403 `inbox_not_owned`, and a run fails the step `inbox_not_owned` when the mailbox changed hands since.

### Voice notes

**`ai.voice_note@1`** writes and speaks one voice note to a person and returns `voiceNoteId`, `status` (`ready` or `failed`), `text` (the words spoken), `durationMs`, `language` and `failureReason`.

- `voice` is the object of a LinkedIn `voice_note` sequence step: `provider` (`deepgram` or `elevenlabs`), `voiceId` (a voice of the workspace's voice list), optional `speed` (0.5 to 1.5), `wordsMode` (`ken_writes` with `instructions`, or `script` with `script`), `model` (`haiku` or `sonnet`; leave it out or null for `haiku`, never `""`) and `matchLeadLanguage`. References inside it are filled in first: `"wordsMode": "script", "script": "{{writer.text}}"` speaks the text an earlier step wrote (single-brace `{firstName}` variables are filled for the person).
- The person is the run's person, the one `send.linkedin@1` sends to with `"to": "record"`, unless `contactId` names one; on an account run `contactId` is required. Ken writes from the person's profile and the workspace's Knowledge. `campaignId` (default: the run's campaign) files the note and its credit charge under that campaign; it must be one of the workspace's campaigns, otherwise the step fails for that record.
- **Send it whole.** `"voiceNote": "{{note}}"`, for a voice note step with id `note`, on `send.linkedin@1` (`kind` `message`, to the same person), `send.whatsapp@1`, `send.imessage@1`, `send.facebook@1` or `send.instagram@1`. A bare `{{note.voiceNoteId}}`, or `{"voiceNoteId": "{{note.voiceNoteId}}"}`, is refused when the workflow is validated or saved.
- For Instagram set `"channel": "instagram"` on the voice note step (an m4a). Only `send.instagram@1` steps may send such a note: publishing a workflow where another send step carries it is refused with `voice_note_channel_mismatch` on the note's `channel`.
- A ready note is charged once, for the parts Kenso's keys paid (nothing when the workspace's own keys paid): in `imessage_voice_note` credits when only `send.imessage@1` steps send it (a `logic.for_each` body's included) or `imessage` is the workspace's only voice note feature, otherwise in `linkedin_voice_note` credits at the same price; where the workspace's AI limit pays for AI it counts on that limit instead. A failed one costs nothing and the step still succeeds with `status` `failed`, so branch on `{{note.status}}`. A retry of the same step returns the same note and never charges twice.
- A missing or bad `voice`, a voice not in the workspace's voice list, or voice notes switched off fail the step with a setup error. A `script` or `instructions` that is blank, or over 900 characters (`script`) or 1,000 (`instructions`), once its references are filled in fails the step for that record, and a missing one is a setup error. One exception: `ken_writes` with blank `instructions` on a note only `send.imessage@1` steps send makes a short note that continues the conversation from its newest message and asks if they are open to a short call.
- It needs the `linkedin_voice_notes`, the `whatsapp` or the `imessage` feature (any one). A note a `send.linkedin@1`, `send.whatsapp@1` or `send.facebook@1` step sends needs `linkedin_voice_notes` or `whatsapp`, and one a `send.instagram@1` step sends needs `instagram` and `linkedin_voice_notes`: with only `imessage` on, publishing such a workflow is refused with `voice_notes_off` on that step's `voiceNote`.

A note only `send.imessage@1` steps send (or any note while `imessage` is the workspace's only voice note feature) goes only once the person has replied on an iMessage thread. Otherwise it fails at once, unwritten and uncharged, whatever the send step's approval, and the text goes alone. `failureReason` says why:

| `failureReason` | Meaning |
|---|---|
| `phone_opt_out` | the number texted STOP, or the person opted out of texts |
| `do_not_call` | a provider the workspace's own key asked flagged the person do not call |
| `suppressed:<reason>` | the person is on the blocklist (`suppressed:blocklisted`), on do-not-contact or unsubscribed, or a domain of the run's account is on the blocklist |
| `recipient_must_reply` | no iMessage thread of their own, or no reply on it |
| `sms_thread` | their thread is SMS |
| `imessage_line_owner_left` | the line's owner can't send from it (an admin gives the line a new owner in Delivery) |
| `imessage_line_gone` | the thread's line can no longer send |
| `person_refused` | the person said no and nothing since takes it back, on a retry of the step too |

The first three are checked first, once the person has a number to text. A reply on the thread is refused for those three and for `imessage_line_gone` too, except that a member may still answer a person who wrote in the thread when only a provider flagged them do not call.

### Text (SMS, WhatsApp or iMessage)

**`send.text@1`** texts the person on SMS, WhatsApp or iMessage, whichever can reach them, picked once: the one they last wrote on in the last 90 days, else SMS, else iMessage, else WhatsApp, each only when it has a sender for that account that can text them. SMS is tried only in a workspace with the `sms` and `workflows_text_step_sms` features, for a person with a mobile number on file, and only when Kenso's text message rules allow a text to them: they agreed to texts, they texted the workspace in the last 90 days, or they are warm and the workspace texts anyone warm. A form's yes to texts counts in the run that form started. A reply or a booking alone is not a yes. A number they agreed to texts on counts for SMS, on file or not. The text goes from the account owner's WhatsApp or iMessage line, or the one chosen on the account: a company with no owner usually ends `no_channel`, so set the owner first with `record.set_owner@1`. An SMS goes from the workspace's Kenso phone number. A channel their number on file works on goes before one Ken would have to pay to find a number for. It never tries a second one. In a run a form with the text box started, the text goes only to the number the visitor typed and said yes for: pass it as `number`, `"{{trigger.textNumber}}"`. Without that yes the step ends `skipped` with `no_phone`. In any other run leave `number` out, or the step fails. It needs the `workflows_text_step` feature, and the channel's own (`whatsapp`, `imessage`, or the two for SMS). Use it when the user says to text someone and names no channel.

- `to` and exactly one of `text` or `instructions`; `findNumber` (default true; false never pays to find a number).
- `approval` is `"required"`, or `"auto"` (publishing needs `workflows_auto_send`). With `"auto"` these still wait for a person in Today:
  - on WhatsApp, a text to someone who has ever written to the workspace on WhatsApp, to any of its accounts, a disconnected one included, or to a number that has. Of an account removed from Kenso, only the chats already matched to the person count;
  - on iMessage, a text to someone who has texted the line it goes from, and a first text with a link, email address, phone number or money amount;
  - by SMS, every text Ken writes from `instructions`, and every text of a workflow an agent or an API key wrote or started, so also one you wrote. An agent or an API key can approve no SMS. SMS is picked before iMessage and WhatsApp, so an `"auto"` step with `instructions` waits for each person SMS can text, also one the other two could reach;
  - on every channel, a text to a person who said no on any channel, and one that would answer the person in a conversation: they sent an unclear reply on any channel in the last 7 days (one Kenso could not class, or any WhatsApp, Facebook or Instagram message). A reply classed as interested or as an objection does not hold it, and an objection is not a no. A no counts for the person, whichever record Kenso filed it on: one on a call logged as not interested or on a record merged into theirs is their own, and so is a later reply there that takes it back. One known only from another record with the same phone number holds the text for a person until the person on this record takes it back, and never skips the step, since two people can share a number.
- Until the person has replied, keep links, email addresses, phone numbers and money amounts out of `text`: the step may pick iMessage, where such a first text cannot go with either approval.
- While a new reply of the person has no class yet, an approved text waits, and approving any text of the step is refused with `imessage_reply_unclassified`: try again in a few minutes.
- With either `approval`, only a person can approve or retry a text to someone who said no, in Kenso. You get `approval_requires_human` every time, so tell the user the person said no and leave the text to them. Their own first try is refused once with `person_refused` when the text does not show the no yet; it shows it from then on, and approving that version sends it. An SMS to someone who said no never goes, whoever approves it.
- An approved WhatsApp text still stops for what reaches Kenso after the approval and before it goes: another no (an earlier one that came in late too), a WhatsApp message from the person or a message that puts them in a conversation sends it back to Today. A LinkedIn message written before the approval and imported after it may not, unless it is a no. Approved again with nothing new, it goes; after a no, only a person can approve it.
- It waits on `touch.settled` and succeeds when the touch is sent, skipped, deleted or failed, with `status` (one of those four), `reason` and `channel`, so a later step can branch on `{{text.reason}}` or `{{text.status}}` (for a step with id `text`) and email them instead. A person who retries a failed text in Today still sends it after the step has moved on: when a later step emailed on `failed`, the recipient gets both.
- Outside 8:00 to 20:00 in the person's time zone an SMS waits for the next opening. It holds at most 1,578 characters, and Ken aims at one or two parts: a longer fixed `text` goes by iMessage or WhatsApp when one of them can reach the person, else the step ends `skipped` with `no_channel`. An edit in Today that makes an SMS longer is refused with `sms_text_too_long`.
- A sent text costs one send credit. One that went by SMS costs the text message price for each part instead (`billing(operation="credit-rate-card-get")` has it), and no send credit.
- `channel` is the one the touch ended on: `sms`, `whatsapp` or `imessage`, or `email` or `linkedin` when a member moved it in Today. While the step waits it is the channel picked.
- It fails with `wait timed out: touch.settled` when nobody settles the touch in 14 days, so set `onFailure` if the run should go on.
- For a person on the do-not-contact list the step is skipped with no output, so `{{text.reason}}` and `{{text.status}}` are empty.
- With no touch, no `channel` and no charge, `status` is `skipped` and `reason` is `refused` (the person said no by email, LinkedIn, iMessage, WhatsApp, Facebook or Instagram or on a call logged as not interested, or asked on WhatsApp to stop; any other WhatsApp message does not end the step), `phone_opt_out` (they opted out of phone contact, or their number texted STOP), `no_phone` (no number, and `findNumber` is false) or `no_channel` (no channel can text them for this account). Any other reason is the channel's own, listed below; for an SMS it is the text message rule that refused it at send, such as `no_consent`, `opted_out` or `registration_pending`.

### iMessage

**`send.imessage@1`** texts the person from the workspace's iMessage line for that account. It needs the `imessage` feature.

| `with` | Rule |
|---|---|
| `to` | `economic_buyer` by default |
| `approval` | `"required"`, or `"auto"` (publishing needs `workflows_auto_send`): Ken approves the text once it is final and passed review, its voice note (if any) is ready and the person's number is found. A text that would answer the person in a conversation or go to a person who said no on any channel, or a first text with a link, email address, phone number or money amount, still waits for a person. |
| `text` or `instructions` | your words (a fixed `text` is at most 4,096 characters, `imessage_text_too_long`), or what Ken's writer drafts from. A first text to someone who has not replied is plain words only: no links, email addresses, phone numbers or money amounts. |
| `voiceNote` | the whole `ai.voice_note@1` step, `"{{note}}"`. A voice note goes only once the person has replied on an iMessage (not SMS) thread: for anyone else the voice note step fails at once, unwritten and uncharged, with `failureReason` `recipient_must_reply` or `sms_thread` (branch on `{{note.status}}`), and the text goes alone, with either approval. Voice notes above has the other reasons. |
| `images` | up to 10 https image links or ids of images uploaded to Kenso; they go once the person has replied. Never with a voice note. |

A step with both images and a voice note, or a fixed text that is too long, is an error when the workflow is validated, test-run or published; a draft save keeps it. A text with a `{{...}}` reference is checked when it is sent.

**The number.** The text goes to the person's mobile number. For a person with none on file, Ken looks for one (each number found costs credits). A touch is skipped with reason `no_phone` once a search ends with no number that can take a text, or once 3 searches failed on the providers' side within 30 days. A failed search is tried again 6 hours after it ended, and one that failed on the workspace's or Kenso's own setup never skips the touch.

**Who gets no text:**

| The person | Result |
|---|---|
| opted out of phone contact (a STOP reply, a member's opt-out, or a do-not-call they asked for on a call) | the step succeeds at once with `status` `skipped`, `reason` `phone_opt_out` and no `touchId`, looks for no number and charges nothing |
| has a contact marked do-not-contact or unsubscribed, or their own email or its domain is on the blocklist | the step itself is skipped (`do_not_contact` or `contact_blocked`) with no output |
| is suppressed another way, mostly an account domain on the blocklist | no touch: `status` `skipped`, `reason` `suppressed:<reason>` (`suppressed:blocklisted`, `suppressed:do_not_contact` or `suppressed:unsubscribed`); found only at the send, `failed` with that reason |

**The outcome.** Unlike the email and LinkedIn sends, the step waits on `touch.settled` and ends on every outcome, succeeding with `status` `sent`, `skipped`, `deleted` or `failed` and a `reason`: `no_phone`, `phone_opt_out`, `do_not_call`, `suppressed:<reason>` (`suppressed:phone_opt_out`, status `failed`: a written text to a person who opted out of texts), `recipient_must_reply`, `contact_limit`, `provider_rejected:IMESSAGE_SEND_REFUSED`, `provider_unavailable`, `imessage_line_gone`, ... So branch on `{{text.status}}` to reach the person by email or LinkedIn instead. After `provider_unavailable` or `imessage_line_gone` the text may still have reached the person, and a member who retries a failed text in Today still sends it after the step moved on.

A send window refusal defers the text (`deferredUntil`). The line's own daily cap, ramp-up and new-conversation limit are not Contact limits: a text over one is held at send time until the line has room (`imessage_line_limit`), and the step keeps waiting.

### Text message (SMS)

**`send.sms@1`** texts the person from one of the workspace's Kenso phone numbers. It needs the `sms` feature. A member approves every text: `approval: "auto"` still waits in Today. It reaches only a person who agreed to texts or is already in a conversation with the workspace; anyone else ends the step with status `skipped` and the reason, so branch on `{{step.status}}`. In a run a form with the text box started, it texts only the number the visitor typed and said yes for. It is refused (`sms_cold_trigger`) in a workflow that a new-lead, list-import or signal trigger starts. Each part of a sent text costs 2 credits.

Give `text`: Ken does not write the text of this step (`send.text@1` with `instructions` has one Ken writes), so without it a person writes the text on the account while the run waits. A fixed `text` is at most 1,578 characters (`sms_text_too_long`).

### WhatsApp

**`send.whatsapp@1`** queues a WhatsApp message, like `send.linkedin@1`. It needs the `whatsapp` feature.

- `to` and exactly one of `text`, `instructions` (Ken writes it in the person's language) or `templateId` (with `templateMode` `as_is` or `personalize`).
- Optional `images` (up to 6 uploaded image media ids), or `voiceNote` (a whole `ai.voice_note@1` step, `"{{note}}"`), or `voiceId` (Ken reads the text aloud): one of the three. `findNumber` (default true; false uses only free numbers) and `from` (a WhatsApp account id).
- When it is not sent, its output's `reason` says why: `no_phone`, `not_on_whatsapp`, `opted_out`, `country_blocked`, `unanswered_limit` or `contact_limit`. Give it `"onFailure": "continue"` and branch after it, for example `{{whatsapp.reason}} == 'not_on_whatsapp'` to an email for a step with id `whatsapp`.

**`data.check_whatsapp@1`** checks whether the run's person (or `personId`) is on WhatsApp before you send, for free: `onWhatsApp` is `"true"`, `"false"` or `"unknown"`, with `reason` (`cached` or `checked`, else `no_person`, `no_phone`, `opted_out`, `no_sender`, `held` or `failed`) and the `phone` that is on WhatsApp. Put `data.find_phone@1` before it when the person may have no number yet. It needs the `whatsapp` feature.

### Facebook and Instagram

**`find.facebook_profile@1`** finds the run's person's Facebook profile (`person`: `record` or a person id; `onWeakMatch`: `wait`, the default, waits up to 14 days for the "Is this them?" answer in Today, or `continue`) and returns `found`, `confidence` (`strong`, `weak` or `none`) and `profileUrl`. When discovery cannot run it fails as temporary (`facebook_discovery_skipped`) instead of answering `none`.

**`send.facebook@1`** queues a Facebook touch like `send.linkedin@1`: `kind` is `message`, `friend_request`, `follow`, `like` or `comment`. Only a `message` takes `text`, `images` (at most 4 `att_` ids from `POST /v1/touch-images`, sent after the text, each its own message; an unknown id fails the step `image_not_found`) and `voiceNote` (`"{{note}}"`, which Facebook sends only into a chat Kenso already has with the person, without the text). A person with no confirmed Facebook profile is skipped (`no_facebook_profile`). Friend request, follow, like and comment need Ken's writer (`accounts_writer`).

Both need the `accounts` and `facebook_outreach` features. `logic.wait_for_event@1` takes `facebook.reply_received` and `facebook.friend_accepted` in a person run.

**`send.instagram@1`** queues an Instagram touch like `send.linkedin@1`. It needs the `instagram` feature.

- `to`, `approval` and `kind` (`dm`, `follow`, `like` or `comment`) are required. Its `"auto"` still waits for a person.
- Only a `dm` takes `text` (leave it out and give `instructions` for Ken to write it), `images` (up to 3 `att_` ids of images uploaded for Instagram) and `voiceNote` (`"{{note}}"`). Ken writes a `comment` from `instructions` once it picks the post. `instagramAccountId` picks the sending account (default: the account's Instagram account, else the one its owner connected).
- A person without an accepted Instagram handle fails the step; put `data.find_instagram@1` and a filter on `{{find.status}} == 'already_accepted' or {{find.status}} == 'verified'` before it.
- A follow or a like is free; a sent DM or comment charges one workflow send.
- `logic.wait_for_event@1` takes `instagram.replied` in a person run: a reply from the person in an allowed Instagram chat (`personId`, `threadId`, `messageId` and `instagramAccountId`; no message text, so read the thread by `threadId` when a step needs the words).

## Power features

With the `workflows_power` feature a definition can use what follows. Without it each is a `feature_disabled` issue: an error at publish, nothing in a draft. The operations, limits and examples are in `references/power-features.md`, and calls to Apollo, Instantly, Smartlead, Attio and Close in `references/api-recipes.md`.

| Addition | Format |
|---|---|
| workspace variables | the `vars` reference root: `{{vars.MIN_SCORE}}` in a `with` value or a formula. Publish refuses an unknown name (`unknown_variable`). |
| computed values | a `with` value written `{"$formula": "<formula>"}` keeps its JSON type. In every step that is not a `logic.*` or `flow.*` step or a trigger, and in the `inputs` of `flow.subworkflow@1`. Never in a send step's `subject`, `body`, `text` or `voiceNote`, `campaign.refill@1`'s `filters` or `code.run@1`'s `code` (`invalid_formula_value` there and elsewhere, `formula_type_mismatch` for a result of the wrong type). |
| interface | a top-level `interface` of `{inputs, outputs}` says what a called workflow takes and gives back. An input is `{type, required, description}` with the type `text`, `number`, `boolean`, `list` or `object`, and reads as `{{trigger.<name>}}`. An output is a formula. Code `invalid_interface`. |
| calling a workflow | `flow.subworkflow@1` takes `workflowId` (`subworkflow_id_required`), `inputs` (checked against the interface: `subworkflow_input_missing`, `subworkflow_input_unknown`, `subworkflow_input_type`), `wait` (true by default) and an optional `record` of `{type, id}`, and returns `outputs` when it waits. Every called workflow, with an interface or not, starts at most five levels deep (`subworkflow_too_deep`). |
| workflows as an agent's tools | `ai.agent@1` takes `workflowTools`, up to 5 of `{workflowId, name, description}`, each a published workflow with an `interface` |
| tables | `table.upsert@1`, `table.find@1`, `table.delete@1` on a workspace table (`unknown_table`, `unknown_table_column`) |
| lists | `list.map@1` and `list.merge@1` |
| connections | `http.request@1` takes `connection` (a workspace connection's name; `url` may then be a path), `query`, `form`, `neverError` and `pagination`, and returns `ok` with `neverError`, and `items`, `pages` and `stopReason` when paginated. Codes `unknown_connection`, `connection_host_not_allowed`, `invalid_pagination`. |
| ready-made app calls | `integration.call@1` takes `operation`, `connection` and `inputs` |
| approvals | `human.approve@1` waits for a person and returns `decision` (`approved` or `rejected`). Codes `unknown_assignee`, `invalid_notify_target`. |
| outside waits | `webhook.wait@1` waits for one POST to `{{run.resumeUrl}}` and returns `body` |
| engagement | `trigger.engagement@1` starts a lead run on `email_opened`, `link_clicked`, `linkedin_invite_accepted` or `unsubscribed` (`invalid_engagement_trigger` for a `minCount` the event cannot reach) |
| record changes and forms | `trigger.lead_changed@1`, `trigger.person_changed@1`, `trigger.account_changed@1`, `trigger.deal_changed@1` (`invalid_record_trigger`); `trigger.form@1` (also needs `workflows_forms`; `invalid_form`), `trigger.studio_form@1` |
| answering a webhook | `trigger.webhook@1` takes `respond` of `{waitSeconds, body}` and answers the sender with the interface outputs |
| schedules | `trigger.schedule@1` takes `weekdays` with `every: "day"`, or `every: "cron"` with a five-field `cron` (`invalid_weekdays`, `invalid_cron`, `cron_too_frequent`) |
| for each | `logic.for_each@1` takes `collect` (adds `items` to its output) and `maxItems` (`for_each_max_items_out_of_range`). Without `maxItems` a list of more than 5,000 items fails the loop at run time (`for_each_too_many_items`) |
| failures | `{{run.errors.<step id>.class}}`, `.message` and `.attempts` after a step failed under `onFailure: continue` or `branch:<step id>` (`unknown_error_step` for an id that is not a step) |
| reports, team and owners | `report.query@1`, `team.pick_member@1`, `notify.email@1` (`unknown_member` for a member id in either that is not an active member), `record.set_owner@1` |
| assumptions | `plain.assumptions`: a list of `{id, text, stepIds, status, why}` with the status `open` or `confirmed`. Every workspace has it: no `feature_disabled` issue. Ids are `a1`, `a2`, ... and never reused: `plain.assumptionsIssued` keeps the highest number given, so leave it as it is (`plain_assumption_duplicate_id` for an id used twice: an error, so publish refuses it). |

The feature also adds these formula functions, and with it off publish refuses a formula that calls one (`feature_disabled`): `replace`, `substring`, `join`, `matches`, `extract`, `titleCase`, `emailDomain`, `urlDomain`, `get`, `keys`, `merge`, `pick`, `object`, `toJson`, `parseJson`, `hash`, `abs`, `floor`, `ceil`, `pluck`, `where`, `sum`, `min`, `max`, `avg`, `sort`, `unique`, `slice`, `concat`, `last`, `flatten`, `formatDate`, `parseDate`, `dateDiff`, `addHours`, `addMinutes`, `startOfDay`, `weekday`, `htmlEscape`. Their arguments are in `references/power-features.md`.

## Issue codes

What validate reports beyond the table in the skill body and the codes named above. Each issue carries a `fix`: follow it.

| Code | Meaning |
|---|---|
| `invalid_json`, `invalid_type`, `missing_property` | the JSON does not parse, or a value has the wrong JSON type or is missing |
| `not_a_trigger`, `trigger_as_step` | a step type used as the trigger, or a trigger used as a step |
| `host_not_allowed` | a `code.run@1` `allowedHosts` entry the sandbox refuses (see Code steps), or a hostname label that is too long or starts or ends with `-` |
| `malformed_reference` | a reference that does not read |
| `invalid_secret_name`, `secrets_not_allowed` | a bad secret name (in a reference or a `code.run@1` `secrets` list); a `{{secrets.X}}` reference outside `http.request` headers, the `webhook.send` secret and the `clay.enrich` `webhookUrl` and `authToken`; or a secret-sending step whose url takes its host from a reference |
| `branch_arm_target_missing`, `branch_multiple_else`, `branch_duplicate_label` | a branch arm points at no step, has two else arms or repeats a label |
| `for_each_concurrency_out_of_range` | `concurrency` outside 1 to 50 |
| `system_child_from_customer` | `flow.subworkflow@1` starts one of Kenso's own system workflows, which only a system workflow may start |
| `run_record_required` | a step that acts on the run's person or account under a trigger, or an additional source, that starts runs about no record: a warning in draft, an error in publish. The steps: `send.email@1`, `send.linkedin@1`, `send.whatsapp@1`, `send.imessage@1`, `send.text@1`, `send.sms@1`, `send.facebook@1`, `send.instagram@1`, `find.facebook_profile@1`, `studio.page@1`, `opportunity.upsert@1`, `account.set_stage@1`, `account.classify_tier@1`, `account.research@1`, `account.plan@1`, `account.map_committee@1`, `connection.group@1`. The triggers: `trigger.webhook@1` with `createPerson` false, or left out with a `mapping` or no `preset`; `trigger.mailbox_label@1` with `createPerson` false; `trigger.form@1` that creates no person. Set `createPerson` to true (the run is then about the person it creates) or put `person.intake@1` before the step. A `trigger.webhook@1` with a `preset` that leaves `createPerson` out only warns, in publish too: a webhook source made before `createPerson` existed does not create the person |
| `campaign_lead_required` | a step that runs only on a lead in a campaign (`campaign.segment@1`, `campaign.ai_segments@1`, `campaign.manual_segments@1`, `campaign.ab_test@1`, the inbox placement test step, `campaign.protect@1`, `campaign.skip_gateways@1`, `campaign.enroll@1`, `campaign.sequence@1`, `campaign.review@1`, `campaign.send_step@1`) under a trigger, or an additional source, whose runs are about a person, an account or a place (`trigger.manual@1` by its `recordType`): a warning in draft, an error in publish. In a workflow that is not a campaign's, a lead run takes its lead's own campaign. Start from a trigger whose runs are about leads, or add the records to a campaign and put the step in that campaign's workflow |
| `account_run_only_input` | an input that works only on account runs (`data.find_people@1` `addToAccount: true`) in a workflow a person or lead trigger, or an additional source, starts: those runs ignore it, so the people found carry no `personId` and a send to `{{item.personId}}` after it fails. Remove it, or start from an account trigger |
| `placeholder_not_filled` | a template's `<fill in: ...>` value still in the trigger's or a step's `with`, or an `account.add_to_campaign@1` step with no campaign picked (`campaignId` 0, or none outside a campaign workflow): a warning in draft, an error in publish |
