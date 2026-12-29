# Pangram AI check

Pangram is an outside AI-text detector. The check sends it one finished email or LinkedIn message and says how much of it reads as AI-written: `email_copy(operation="ai-check", ...)`. It is not the built-in reading (`email_copy(operation="detect", ...)`), which reads only against the platform's own writers and only reports.

## When to run it

1. **Can it run?** `email_copy(operation="ai-check-availability")` is free and says whether a check can run (`available`) and what one costs (`creditsPerCheck`; 0 means it counts toward the plan's AI limit). In a workspace the platform's team runs for its client, `creditsPerCheck` is left out: there, never mention credits or a price. When `available` is false, offer nothing: write "AI check unavailable" where the result would go.
2. **Count the words.** A text under `minWords` comes back `too_short` and costs nothing, so leave it out of the offer and the total. When every text is under it, offer nothing and report "too short to check".
3. **Offer it once.** Each check counts toward the plan's AI limit, or costs credits on a plan without one. Once the copy is final (the review's copy that passes, or the draft you hand over), offer it with the price and the total: "Check these 6 emails for AI writing with Pangram? <creditsPerCheck> credits each, <total> in total, and one more check for each email flagged as AI." When `creditsPerCheck` is 0, say the checks count toward the AI limit in place of the credits. With no `creditsPerCheck`, offer it with no price: "Check these 6 emails for AI writing with Pangram?" Run it only on a yes, and do not offer it again in this conversation. When the person already asked for it, run it without offering.

## What to send

Check the email one lead receives, never the template. Leave out the subject line. Use `channel="linkedin_message"` for a LinkedIn message.

- **A step saved on a campaign:** let the platform fill it for one of the campaign's leads: `email_copy(operation="ai-check", campaign_id=..., step_id=..., contact_id=..., channel="email")`. It fills the body for that lead as the sequence preview does, AI lines included.
- **Text you wrote and have not saved** (a proposal, a reply, a one-off email, a touch): fill it yourself, from the greeting to the PS, with every `{...}` lead variable and `{{...}}` AI variable filled in. Use a real lead's values and AI lines when you have them: `email_sequences(operation="segment-email-sequences-preview", segment_id=..., use_random=True)` renders a random lead's; `prompts(operation="test", ...)` shows what a prompt writes but spends model usage, so ask first. Otherwise use realistic values: a plausible name and company, and a line its prompt would write. Then `email_copy(operation="ai-check", text="<the filled body as plain text>", channel="email")`.

Check each text once: the same text returns its saved result for free, and a second check of unchanged copy says nothing new. A second check follows only a rewrite: when nothing was rewritten (every flagged sentence is an AI line or `low` confidence), there is none.

## What the verdict means

The answer's `verdict` is `ai`, `mixed`, `human` or `too_short`. `segments` splits the text the check read (`text`) into parts, each with a `label` (`ai_generated`, `ai_assisted`, `human`, or `unknown`, which is not a flag) and a `confidence` (`high`, `medium`, `low` or `unknown`).

- `too_short`: under 50 words, not checked and not charged. Report "too short to check". Never pad an email to get a reading.
- `human`: passes.
- `mixed`: report the share flagged as AI and its sentences. No rewrite.
- `ai`: a **FLAG**. Rewrite only the sentences of the segments labelled `ai_generated` or `ai_assisted` with `high` or `medium` confidence, with the sound-human rules ([`references/sound-human.md`](references/sound-human.md)), and keep every other word. Check the rewritten email once more, then report that second result, whatever it says. Never a third check of the same email. For a step you checked by id, send the second check by text: the first result's `text` with the flagged sentences replaced. The rewrite is a proposal: save it to the step only on the person's yes.

When a flagged sentence is an AI variable's output, the fix goes into that variable's prompt, not into the one lead's line: report it as a failing sample for prompt-writer and leave the line out of the rewrite.

An `ai` verdict after the rewrite is reported plainly. It is a FLAG, never a REJECT: it fails no review and holds nothing. Most AI-written copy still reads as AI to Pangram after a rewrite.

## Report

Per email: the verdict, the share flagged as AI (`shares.aiGenerated` plus `shares.aiAssisted`, as a whole percent), the flagged sentences, the model that answered (`model`), whose values filled it (the lead, or "sample values"), and the credits charged (`creditsCharged`; leave it out where you may not mention credits). When `shortText` is true, add "short text: less certain under 150 words". One lead's email is a sample: other leads get other AI lines.

## When it cannot run

`unavailable` (switched off, out of Pangram balance, busy), a quota error or a credit refusal: write "AI check unavailable" (or the credit message as it came) for those emails and carry on. Do not retry in a loop.
