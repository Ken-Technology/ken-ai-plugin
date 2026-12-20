# Templates: what each call type must hold

One section per call type. Each comes on top of the rules in `references/standard.md`. "Required kinds" are the `kind` values the script's stages must include; a script without them is not finished.

## Cold call and appointment setting (`cold_call`)

Job: earn a short meeting. Sell the meeting, not the product. The buyer did not expect this call.

Stage order (required kinds: open, ask): open (who you are, why this buyer, permission) -> a short reason and one or two questions (kind `qualify` or `discover`) -> ask (the meeting) -> confirm (kind `next_step`: slot and email). Keep the default path short: a cold call often lasts 3 to 5 minutes. Spoken sentences at most 18 words, at most 4 questions in a stage.

Must have:
- Open: in the first two lines, the rep's name and company, and a reason for calling this buyer that is specific to their segment, role or a trigger the user named. Not a list of what the product does. A permission check such as "Can I take 30 seconds to say why I called, and you tell me if it's worth a meeting?"
- What the company does is said in at most three sentences before the ask, tied to a problem this kind of buyer has. Count every sentence about the company on the way to the ask, the `say` of the branch that leads there included: a lead branch that adds a pitch to two lines is over.
- One or two short questions that check the problem and qualify (who handles it, what they use today with skipIfKnown), with Strong/Vague listenFor.
- The ask is for a short meeting (say how many minutes) with two specific slots: "Would Tuesday at 10 or Wednesday at 2 work?" Then the rep confirms the buyer's email and sends the invite before hanging up.
- Gatekeeper: a branch for whoever answers who is not the buyer. The rep gives name and company and asks for the person by role, honestly. Never claim a relationship, a referral or that the call is expected.
- Voicemail: a branch or line with a voicemail of under 25 words: name, company, the one-line reason, a callback number slot. No claimed relationship.
- A buyer who says it is a bad time gets a one-line reason for the call and is asked for a specific callback time (a `not_now` ending with that time).
- A buyer who asks the price: give Knowledge's price plainly, or say honestly Knowledge has no list price and how they get a quote, as Knowledge describes it, then return to the meeting ask.

Objections (at least 5, each with the acknowledge-answer-ask pattern): not interested; send me information; bad time or too busy; we already have a provider or tool for this (name Knowledge's alternatives where it lists them); you've reached the wrong person (ask who handles it); what does it cost.

Endings: meeting booked (next_step), callback at a set time (not_now), not a fit (not_fit), referred to the right person (next_step or handoff with that person named), voicemail left (not_now).

## Inbound qualification (`inbound_qualification`)

Job: a lead raised a hand (form, trial, demo request, download, reply). Decide fit and urgency quickly and book the one right next step on the call.

Stage order (required kinds: open, qualify, next_step): open -> qualify -> (a short recommendation, kind `present`) -> next_step.

Must have:
- Open: rep name and company, names exactly what the lead did (from the CRM or what the user said), checks that now still works, and asks what prompted it, all in the open stage: "What made you {fill in the form} this week?"
- Qualification is 3 to 6 questions in total, no more, that decide fit and urgency for this company: the need, who decides and who else is involved, timing, and Knowledge's own rule-ins and rule-outs (size, region, plan, use case). Questions about company size, tools in use or role carry skipIfKnown (the form often holds them).
- `mustLearn` lists what the person taking the next call needs, so the buyer is not asked twice.
- Which product line fits is decided by the answers: a branch per answer that sends to one line.
- The rep recommends ONE next step that fits what the lead said (demo, trial, specialist call, self-serve start) and books it on the call with a specific day and time, and who will be on it.
- A lead who asks the price before qualification: say Knowledge's price plainly, or why two or three answers are needed first, or that Knowledge has no list price and how they get a quote, as Knowledge describes it.

Objections or branches (at least 4): just send me the pricing or information; I was only looking / filled it in by mistake; I'm not the one who decides (book the decider in); now is a bad time (book a specific time); we already use a competitor or the current tool works.

Endings: next step booked with a date (next_step), handed to a specialist or sales with a booked time (handoff), not a fit (not_fit, with a kind pointer if Knowledge has one), not ready (not_now, with a date).

## Discovery (`discovery`)

Job: understand the buyer's situation, problem, impact and decision before anything is pitched. The buyer talks most.

Stage order (required kinds: open, agenda, discover, recap, next_step): open -> agenda -> discover (situation, then one problem in depth) -> quantify or a second discover stage (impact, what if nothing changes, good outcome, decision process) -> recap -> (a short fit, kind `present`, under two minutes) -> next_step.

Must have:
- Agenda: says how long the call takes, what will happen (I'll ask about X, share what's relevant, agree whether a next step makes sense), says plainly that a no is a fine outcome too, and asks the buyer to agree or add to it.
- Problem in depth: for a problem the buyer names, ask for a recent example, how long it has gone on or what they tried, and what it costs in money, time or people, before moving to another problem. digDeeper on at least three questions.
- Ask what happens if nothing changes, and what a good outcome would look like in their own words.
- Decision: who else is involved, how and by when they decide, and whether money is set aside or how it gets approved.
- Questions about size, tools in use and role carry skipIfKnown.
- Nothing about the product is pitched before the recap: no line, question or branch `say` before it names a product line, plan, price, result or what the company does. Only an objection the buyer raises ("just tell me what you do", "what does it cost") answers that early. The recap plays back situation, problem and impact with slots for the buyer's own words ("You said {problem}, it costs {impact}, and you want {outcome} by {date}") and asks them to confirm or correct it.
- After the recap, present only the one line or part that answers what they named, under two minutes, chosen by a branch on their answers.
- A buyer who asks the price early: give it plainly if Knowledge states it, or say honestly why two or three answers are needed first, or that Knowledge has none and how they get a quote, as Knowledge describes it.

Objections or branches (at least 4): just show me the product / tell me what you do (give one or two sentences, then ask permission for two questions so the demo fits); what does it cost; we already use {an alternative Knowledge names}; the buyer has less time than planned (cover the decision questions and book the rest); not a fit.

Endings: next step booked with date and attendees (next_step), not a fit (not_fit), not now with a date (not_now), time ran out with a follow-up booked (next_step).

## Demo (`demo`)

Job: show only what answers this buyer's priorities, in their order, and agree a dated next step tied to how they decide.

Stage order (required kinds: open, recap, demo, next_step): open -> recap (what we know, has anything changed, priorities ranked) -> one demo stage per priority, most important first -> price (when asked or when fitting) -> next_step.

Must have:
- Open: rep name and company, the time available, the plan for the call.
- Recap: plays back what the company already knows of the buyer's problem and priorities (slots from earlier calls), asks whether anything changed, and asks which matters most. A branch for a buyer about whom little is known: two or three quick questions or a choice of two or three topics before anything is shown.
- Each demo stage: names the problem it answers in the buyer's words, shows the outcome (not a tour of screens), stays under a minute of rep speech (at most 4 short lines) before a specific check-in question such as "Would that replace {their current step}?".
- Order follows the buyer's priorities: a branch in the recap sends the rep to the stage for their top priority first.
- Say what to leave out: parts the buyer did not raise are skipped or offered as a choice ("We can also look at X, or skip it. Your call."), not toured.
- A buyer asks for something Knowledge does not say the company does: say plainly it is not offered or that you will confirm by a day, and do not promise it.
- Price: when the buyer asks, give Knowledge's price for the line that fits, plainly, then ask a question; or say honestly Knowledge has no list price and how they get a quote, as Knowledge describes it.
- Next step: time is kept for it. Propose one specific step tied to how this buyer decides (a trial, a proposal review with the decider, a technical call) with a date and who attends.

Objections or branches (at least 5): how are you different from {an alternative Knowledge names}; what does it cost, asked before the script reaches price (Knowledge's price for the line that fits, or why one answer is needed first, or who sends the quote or how it is requested, as Knowledge describes it, never a time Knowledge does not give); the price is more than they expected; I need to show this to someone else (book them in); a second person joins who was not in earlier calls (two-sentence recap, ask what they need to see); we don't have time for this now; does it do X (not in Knowledge).

Endings: dated next step (next_step), not a fit (not_fit), not now with a date (not_now), handoff to a specialist with a booked time (handoff).

## Closing (`closing`)

Job: confirm the problem and outcome, give one recommended offer with its price, ask for the decision, and handle what stands in the way by lowering risk, not by pushing.

Stage order (required kinds: open, recap, price, ask): open -> recap (problem, outcome, what was agreed, buyer confirms; anything changed? who signs?) -> recommendation (kind `present`, one option) -> price -> ask -> (next_step).

Must have:
- Open: rep name and company, why we are here (the decision), the time.
- Recap: restates the buyer's problem, the outcome they want and what was agreed so far, with slots, and has the buyer confirm it before any offer or price. Ask whether the person who signs is on the call.
- Offer: ONE recommended option matched to what they need and why, a second only as a fallback in a branch. When the buyer already holds a proposal or quote, that is the offer: walk it line by line, with slots for its figures, and do not re-run the plan choice.
- Price: said plainly with Knowledge's own figures and terms (or a slot for the proposal's figure; or deferred honestly when Knowledge has none). Then the very next spoken thing is a direct ask for the decision ("Shall we go ahead?", "Are you ready to sign today?"). The price stage has no more selling lines after the price and no "any questions". The price stage and the ask stage are short, and each is done when the buyer answered (yes, no, or what stands in the way), never when they heard the price.
- After anything other than yes, the first move is a question that finds the real concern ("What's giving you pause?"). A hesitant or fearful buyer gets risk lowered with something Knowledge supports (a term, a trial, a smaller start, a guarantee Knowledge states, a named onboarding step), never the problem re-argued, never pressure or urgency.
- No discount unless Knowledge offers one; never lead with it.
- closed_won ending: how the buyer signs or pays as far as Knowledge describes it, the first onboarding step, and who contacts whom by when (a day).

Objections (at least 6): I need to think about it (ask what part); it costs too much / the budget is not there (acknowledge, one fact on what the price includes, then ask what is behind it); I need to ask someone else (book them in, with a date); the timing is wrong (ask what changes then, book that date); we are also looking at or already have {an alternative}; can we start smaller or get a trial (only what Knowledge states); what if it doesn't work (Knowledge's terms).

Endings: signed / yes (closed_won), decider meeting booked (next_step), not now with a dated callback (not_now), not a fit (not_fit), time ran out with a booked time to finish (next_step).

## Follow-up after no decision (`follow_up`)

Job: the buyer went quiet or said they need to think. Find what changed and what gives them pause, then help them decide: yes to a dated next step, or a clean no.

Stage order (required kinds: open, discover, next_step): open -> discover (what changed, what gives pause) -> resolve (kind `present` or `other`: one branch per reason) -> next_step.

Must have:
- Open: rep name and company, refers to the last conversation or what was sent (with slots: date, what was sent), and brings one specific question or one new thing. Never "just checking in" or "following up". Give an easy no early: "If it's moved on, a no is a perfectly good answer."
- Ask what changed since the last contact, and what is giving them pause. listenFor tells apart three buyers: one who cannot choose between options ("Can't choose: ..."), one who wants more information ("Wants more info: ..."), one who fears the result or a wrong decision ("Fears the result: ...").
- A branch for each of the three: recommend ONE option and say why it fits what they said; stop adding material and name the one open question, then answer that only; lower the risk with something Knowledge supports (trial, term, smaller start, onboarding help).
- Do not re-sell the problem, add fear of missing out or urgency, or offer a discount to restart the deal.
- Every ending is a next step with a date, a clear no, or a named blocker with a date to come back to it.

Objections or branches (at least 4): still thinking about it (ask which of the three it is); we went with or are leaning to another option (ask what decided it; close out gracefully if decided); the budget or priority changed (ask when it is reviewed; book that); the decider has not looked at it (offer a short call with them at a set time); now is a bad time (book a time).

Endings: next step booked with a date (next_step), clear no and closed out politely (not_fit or not_now), blocker named with a date to come back (not_now), decider call booked (next_step).

## Renewal and upsell (`renewal_upsell`)

Job: an existing customer. Start from their own results, check health, learn what changed, and renew (and expand only where a confirmed need exists).

Stage order (required kinds: open, recap, discover, next_step): open -> recap (their results and goals from the account, health check) -> discover (what changed, who decides, when budget is set) -> recommendation (kind `present`, one option, only when there is a confirmed need) -> (price or ask) -> next_step.

Must have:
- Open on the customer's own results and goals with slots the rep fills from the account ("Since {start date} you've {result from the account}"), before anything is asked for. Do not open with a product update, the renewal date or a price.
- Health check: ask how it is going against their goals. A branch: when the customer has an open problem or does not yet see the value, deal with that first (name the fix and who owns it, with a date). Hold the renewal or expansion ask, and route to a dated follow-up ending, while a problem stays open that this call cannot settle. When the user defines a won call as a renewal agreed on the call, settle what the call can and still ask.
- Ask what changed in their business and goals, who is involved in the renewal decision, and when their budget is set.
- Any expansion or upgrade is ONE option drawn from Knowledge's product lines, tied to a need the customer confirmed in this call. No tour of what is new.
- When the customer pushes on price or budget, ask a question to find the real cause first; only then offer terms, a smaller scope or a different plan that Knowledge states.
- The ending names the next step with a date: the renewal paperwork or order as far as Knowledge describes it, or a follow-up with the named people.

Objections (at least 4): we need to cut costs (ask what is driving it); we are looking at a competitor (ask what they are comparing; answer with Knowledge's differences and what switching involves); we are not using it enough (ask what gets in the way; offer onboarding or a smaller plan Knowledge states); the decision has to go to someone else (book them in); send me something in writing (agree, name it, book a time to go through it).

Endings: renewed or expanded with paperwork and date (closed_won or next_step), open problem fixed first with a dated follow-up (next_step), decider meeting booked (next_step), not renewing / not now with a date (not_now).
