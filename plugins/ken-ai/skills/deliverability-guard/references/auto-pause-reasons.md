# Auto-pause reasons

What each `reason` from `analytics(operation="auto-pauses-list")` means, and what to check next. New reasons can appear: say an unknown one in plain words from its `scope`, `metric`, `rate` and `threshold`.

| Reason | Scope | What it means | Check next |
|---|---|---|---|
| `mailbox_hard_bounce_rate` | inbox | The inbox's hard bounces passed the threshold | That inbox's rows in deliverability by inbox, then the campaigns it sends for: a list problem shows in one campaign, an inbox problem in all of them |
| `campaign_hard_bounce_rate` | campaign | The campaign's hard bounces passed the threshold | The campaign's `bounceBreakdown`. Mostly `invalidRecipient` is the list: clean it before resuming |
| `campaign_complaint_rate` | campaign | Too many of the campaign's leads marked its emails as spam: more than 0.3% of its sends over 7 days, with at least 200 sends and complaints from 2 different people. Only on a done-for-you workspace | The campaign's copy and targeting, and the list it sends to: fix them before resuming |
| `domain_complaint_rate` | domain | Too many spam complaints on the domain | Domain health, and the copy and targeting of the campaigns on that domain |
| `domain_gmail_spam_rate` | domain | Gmail reports too much of the domain's mail as spam | Domain health and a placement test |
| `domain_placement_spam` | domain | Placement tests found the mail of one sending host in spam: `sendingHost`, the part of the address after `@`. It pauses that host and every subdomain below it, so the root pauses them all and a subdomain pauses only itself | That host's test results, then domain health and blocklists. A workspace owner or admin can send anyway from the domain |
| `reply_ingest_dead` | inbox | Replies stopped arriving from the inbox, so its replies would be missed | The inbox's connection: it may need to be reconnected |
| `uri_blocklist_listed` | domain | History only: the domain was on a blocklist (Spamhaus DBL, SURBL). A listing is now tracked and never pauses | Domain health and blocklists. Delisting is requested; sending goes on |
| `domain_dns_unresolvable` | domain | Public DNS cannot resolve the domain | The domain's nameservers, and whether its registration is still active |
| `tenant_ban` | inbox | The mailbox's Microsoft 365 tenant refuses to send | The mailbox host. Other inboxes on the same tenant will fail too |
| `mailbox_sender_ndr_rate` | inbox | Too many of the inbox's sends came back as non-delivery reports | The inbox's settings and its sending host |
| `workspace_breaker` | workspace | A send hold on the whole workspace | Only support releases it: tell the user to contact them |
| `send_failures` | campaign | Repeated hard send failures paused the campaign. Rare: a campaign whose sends keep failing normally stays sending and shows its `sendingError` | The campaign's `sendingError`, then the connection of each inbox it names |

Rules for reading the list:

- `isActive` true means it still blocks. Inactive rows are history: use them to spot a pattern, such as the same inbox paused every week.
- A domain pause blocks that domain's inboxes, or only those under `sendingHost` when it is set. The campaigns keep sending from their other inboxes.
- A campaign pause stays until someone resumes it: fix the cause first, and on a client's campaign get a yes that names the client.
- `rate` and `threshold` are fractions. Say them as percentages with the counts when you have them.
