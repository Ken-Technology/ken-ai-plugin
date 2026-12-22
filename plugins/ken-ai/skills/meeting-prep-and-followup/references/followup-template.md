# After the call: extraction and follow-up

## From the transcript to the follow-up

- A price or upgrade question deferred to "another discussion" is a buying signal that bounces. If the contact asked about price or terms and the call did not answer, the follow-up answers it (from Knowledge or the person) or books the call that does, with a date.
- Concessions made on the call (discounts, payment terms, extra months) go into the recap exactly as said, so the person can see them. Never add one.
- A verbal yes with nothing written down is not a deal. Make sure the commitment, the deal update and the follow-up all exist before you finish.

## Follow-up layout

```text
Subject: <topic> - next steps

Hi <first name>,

Thanks for the time today.

<one line: what we agreed, in their terms>

- <recap point 1>
- <recap point 2>
- <recap point 3>

<Answers to any question left open, one line each.>

Next steps:
- <Owner>: <action> by <date>
- <Owner>: <action> by <date>

<The one next step to say yes to, with a day and time, or the booking link.>

<Sign-off in the sender's style>
```

## Checks before you hand it over

- Every question they asked is answered or has a dated owner.
- No price, discount, term, number or result that the call or Knowledge did not state.
- No "I hope this finds you well", no "just circling back", no flattery about the call.
- No em dashes, a blank line between paragraphs, and the sender's voice from the writing style when Knowledge has one.
- A reader finishes it in under a minute.

## CRM change preview: how to show it

`meetings(operation="get-crm-changes", meeting_id="mtg_...")` returns up to 50 rows. Show them grouped:

- **New contacts**: people on the call the CRM does not have (name, email).
- **Company notes**: one per pain, objection or priority fact.
- **Deal**: the open deal's next step (`opportunity.next_step`), current value and proposed value.
- **Tasks**: one per other next step or commitment.
- **Activity**: the call's log entry.

Each row has `before` and `beforeSource` (`crm` or `ken`) and `after`. `data.crm` names the connected CRM, absent when none is connected. Tell the person which rows to copy into their CRM.
