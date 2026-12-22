# Reply forwarding and warmup

## Reply forwarding

Forwards replies from a sending mailbox to the client's own external inbox. Off by default when a mailbox is provisioned, unless the workspace has saved a reply forwarding default.

- One inbox: `inboxes(operation="update", inbox_id=..., changes={"forwarding_destination": "founder@acme.com"})`
- Many inboxes: `inboxes(operation="bulk-update", ids=[...], changes={"forwarding_destination": ...})`
- Turn it off: `changes={"forwarding_destination": null}`

Only an external destination is accepted: a destination on a platform-hosted address or on one of the workspace's managed sending domains is rejected. Google, Outlook, and Azure mailboxes all accept it. The provider queues the change, so it can take a few minutes to apply.

This is not the domain website redirect, a domain setting (`domains` update with `redirect_url_404`), handled in `domain-selection`.

## Warmup

Warmup is optional and off by default: new mailboxes are not enrolled. They rely on the send ramp instead: a new Google or Outlook mailbox starts at 5 emails a day and adds 2 per sending day, up to 30. Do not recommend warmup, and never suggest turning it on. A mailbox that is already warming keeps warming: leave it alone unless the user asks. Warmup sends share the mailbox's provider budget with cold sends, so do not set a cold limit that leaves no room for them.

When the user asks to turn warmup on (or resume it), first give them this warning in one or two sentences, and act only after they confirm:

> There is no independent evidence that warmup networks improve inbox placement or replies with real prospects: every positive number comes from a warmup vendor. Validity's Heatwave blocklist, used or evaluated by Proofpoint, Spamhaus, Comcast and SURBL, lists domains that trade automated warmup mail, and its listings never expire; Google and Microsoft document a slow ramp of real sending instead, which is what the send ramp does.

Turning warmup on or off needs Delivery edit access (owners, admins and editors by default) and a yes from the user.

Read one inbox with `inboxes(operation="get-warmup", inbox_id=...)`. Resume or turn on, after the warning and their yes, with `inboxes(operation="update-warmup", inbox_id=..., enabled=true)`; pause with `enabled=false`. Act on `status`:

| `status` | What to do |
|----------|------------|
| `in_progress` | Already warming. Nothing to do |
| `pending` | Bought or turned on, and waiting to activate. Leave it alone |
| `paused` | Leave it paused. Resume only if the user asks, after the warning above and their yes |
| `failed` | The provider cannot warm it. Re-enabling does not fix it. If the user wants it warming, it needs the support team |
| `not_started` | Not enrolled, the default for a new inbox. Leave it off. Turn it on only if the user asks, after the warning above and their yes |
| `completed`, `maintenance`, `degraded` | An older warmup record, shown when no warmup provider tracks the inbox now. Nothing to resume from this skill; if the user asks for warmup, give the warning above, and on their yes it needs the support team |

Turned on from `not_started`, a Google inbox the workspace ordered or claimed in the app reads `pending`: `expectedStart` says when warmup starts (`soon` or `one_to_two_days`), and without it enrollment follows within about 10 minutes. Any other inbox with no warmup subscription (Outlook, or one the workspace connected itself) needs the support team.

`readiness` is the warmup evidence for the inbox, not a condition for sending: a new inbox sends on the send ramp whether or not it warms. If `readiness.isHeld` is true, say so, and do not raise limits or turn warmup on to get around it.
