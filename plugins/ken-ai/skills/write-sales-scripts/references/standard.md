# The script standard: rules for every call type

A rep reads this script live, with a buyer on the line. Every rule below exists because breaking it makes a script unusable, untrue, or both. Keep all of them. The call type's template (`references/call-types.md`) says what this kind of call must hold on top of them. Field names are the stored document's (`references/format.md`).

## 1. Only what Knowledge holds

A claim about the company is any price, number, customer name, result, feature, integration, plan contents, term, guarantee, deadline, process step, ranking or comparison. Every one must be stated in the workspace's Knowledge. What a rep said on a recorded call is not support: use calls only for how buyers word things.

- Say facts the way Knowledge says them. Do not round up, generalise or strengthen them ("can" stays "can", "up to" stays "up to", "typically" stays "typically").
- A feature belongs to a plan or line only when Knowledge lists it under that plan or line. A fact about one line, segment or program is not true of another.
- No rankings or comparisons Knowledge does not make: "the cheapest", "faster than {competitor}", "most of our customers", "plenty of companies switch from X". When a buyer names a competitor, use only the differences Knowledge states; if it states none, ask what matters to them and answer with the company's own facts.
- No promises or guarantees Knowledge does not give: "you won't have to", "it works with any system", "you'll see results in a month".
- Never put words or thoughts into a named customer's mouth. Use a customer story only as Knowledge tells it.
- You may work out a total from Knowledge's own prices when the line says every figure it uses ("12 staff at 4 dollars each is 48 dollars a month"). Never rank or compare ranges, and never claim a saving, a count of Knowledge's items ("we have four plans", "every plan includes it") or a share of customers ("most customers start here") that Knowledge does not state. Keep a slot such as `{monthly total from the quote}` only for a number from this buyer's own quote or account.
- When Knowledge answers a question a buyer may ask, the script gives that answer, in Knowledge's terms, where it comes up. Deferring an answer Knowledge holds is a failure: the rep looks unprepared and the buyer leaves.
- Only when Knowledge truly does not answer it, after one more search for the answer, the script says so plainly and books the answer: "I don't want to guess on that. I'll confirm with {team} and call you {day} at {time}. Does that work?" Never fill the gap. A script that needs this line more than twice has usually missed facts Knowledge holds.
- When Knowledge has no list price, the script says who sends the quote or how it is requested, as Knowledge describes it, and never a time or turnaround Knowledge does not give ("in ten minutes", "by Friday"). A time the rep books with the buyer is a `{day}` and `{time}` slot.
- Slots in `{curly braces}` are for facts that belong to this buyer and that the rep has (name, company, what they said, numbers from their own quote or account). A slot is wrong where Knowledge holds the fact: the line says Knowledge's figure instead. Never use a slot for a company fact Knowledge lacks either.

Before you finish, reread every spoken line, pitch, proof, price, objection reply and ending, and delete or reword any claim you cannot point to in Knowledge.

## 2. Sources

- Cite where a line relies on a company fact, and cite each one the script uses that Knowledge states in a sentence you can quote: never drop a fact to keep the source list short.
- `quote` is copied character for character from ONE sentence of the Knowledge text, 10 to 25 words long: same spelling, apostrophes, digits and symbols. No ellipses, no joining two sentences, no edits.
- Take quotes from plain prose sentences, not from a table, a list, a heading or text holding markdown. A price, a number or a term is quoted inside its whole sentence, never as a fragment (`$40/mo base + $6/mo per user`, `Starting at $300 per month`). When Knowledge gives it only in a table, a list, a heading or a sentence under 10 words, the line still says Knowledge's figure and carries no source for it: never save a quote under 10 words.
- A quote you cannot find word for word in the item its `ref` names is left out, together with the claim that leans on it.
- `ref` names the Knowledge file the quote is in, as `k:f<fileId>`, never a `citationId` or a file name: see `sources[]` in `references/format.md`.
- Never cite a recorded call for a fact about the company. A call can back only how a buyer words something.

## 3. Spoken words

- Every spoken sentence (`text`, `say`, `ask`, `thenAsk`, `pitch`, `price`, `proof`, an ending's `say`) has at most 20 words. A cold call sentence has at most 18. Split long sentences; never chain features with commas into one sentence. Do not hide length behind semicolons or dashes.
- Plain words a person says aloud: contractions, short sentences, no brochure or email phrasing ("comprehensive", "solution", "seamless", "tailored to your needs"), no slogans. A Knowledge sentence written as marketing copy keeps its facts but is said in the rep's own words. Every spoken field is words the rep says, never a stage direction ("Pitch the right plan here"): write out what the rep says.
- Name at most two features or facts in a row, then ask the buyer something.
- Never "let me know if you have any questions", "touch base", "circle back", "just checking in", "reaching out".
- Size the call: the stages reached by following `next` from the first stage carry 35 to 55 spoken words (lines plus questions) per planned minute, never over 70. Put rarely needed material in branches and objections, not on that path.

## 4. Questions

- Ask open questions about the buyer's own situation, problem, impact or decision ("What happens when...", "How do you..."). Closed yes or no questions only to confirm a fact or ask for a decision.
- `listenFor` separates answers: entries that begin "Strong:", "Vague:" and, where it matters, "Not a fit:" or "Red flag:", each with what that answer sounds like.
- Give the key questions a `digDeeper` for the vague answer (when they say "it's fine", ask for the last time it went wrong). At least three questions in every script carry one.
- A question whose answer research, the CRM or an earlier call usually gives (company size, tools in use, role, location, plan they are on) has `skipIfKnown` on, with where the answer usually is.
- No stage moves on with "Any questions?" or "How does that sound?". Check in on something specific: "Which of those two matters more for you?"
- At most 4 questions in a stage.

## 5. Stages, branches and doneWhen

- `doneWhen` names what the rep has learned or what the buyer agreed to, never what the rep did. Write "The buyer confirmed the recap or corrected it", "We know who signs and by when". Never "The rep presented the pricing", "Asked the questions", "The price was given" or "Each feature was walked through": a price stage is done when the buyer said yes, no or what stands in the way.
- Each branch `when` is something the rep hears live: the buyer's words or a fact they just gave. Branches in one stage do not overlap: split them by one fact (the number they gave, the option they chose), so only one can fire. An "or" in a `when` is the usual way two branches end up both true: when a buyer can meet two conditions, say in the later branch which wins ("Over 50 staff, and they did not ask about the mobile app"). Each branch changes what is said or where the call goes. At most 5 branches a stage.
- Give a branch wherever the buyer's answer changes what comes next; aim for 6 to 10 branches over the script.
- No branch in the first two stages jumps to a `next_step` or `closed_won` ending, or to a `handoff` ending other than one for a buyer Knowledge sends to another line, program or team. A buyer who is short on time early gets a short version of the call or a booked callback (a `not_now` ending), not a jump to the end.

## 6. Product lines

- When the user names the lines, `productLines` holds exactly those names, one line each, spelled as Knowledge spells them, even where Knowledge calls them plans; anything else the script pitches (another plan, tier, add-on, role or segment) goes inside one of them, in its `fitsWhen`, a branch or an objection reply. When the user names none, `productLines` holds what this company itself sells, each line under the name Knowledge uses in the company's own files and facts about the company itself, and a plan, tier, add-on, role, package or segment version inside a line is not a line of its own, so a company with one product and several plans has one line. Knowledge's product facts about accounts, prospects and competitors are never this workspace's lines.
- For each product line, write `fitsWhen` and `notFitWhen` from Knowledge, and make sure a question in the script asks for each of those signals in so many words (region, size, plan they are on, need, budget, timeline). If no question's words ask it, add the question or drop the condition.
- Lead with ONE line, picked by what the buyer said. A branch says which line to lead with for which answer. No stage pitches every line at once; a second line is a fallback only.
- `pitch` is two or three short sentences tied to the buyer's problem, not a feature list.
- Each product line's `proof` lists the one to three Knowledge facts or results a rep would reach for, and is empty only when Knowledge holds none. The rep says proof and customer stories where they answer a concern the buyer raised or match the buyer's segment: in the branch or objection that fits, not in a line read to every buyer. One proof point at a time.

## 7. Objections

Every objection reply follows one pattern, in this order:

1. Acknowledge the concern in the buyer's terms, or ask a question to understand it ("Fair question.", "That makes sense, a lot is riding on it.", "What's behind that?"). The first words of `say` are never a rebuttal, a correction, a feature or a price.
2. Answer with one or two facts Knowledge supports, in `say` itself: a reply that only asks questions has not answered. Never argue, never say they are wrong, never lead with a discount or a lower price.
3. `thenAsk` checks it landed or finds the real concern: "Does that cover it, or is it something else?"

For price or budget objections, `say` acknowledges the concern and states one fact Knowledge holds about what the price includes (never a saving, a discount or a cheaper way to pay), and `thenAsk` finds what is behind it (the amount, the timing, who approves, value not yet clear). Offer a smaller plan, other terms or a smaller start only after that, and only what Knowledge states.

Write each `buyerSays` as two or three ways a real buyer says it. Cover the objections the call type's template lists, plus the ones this company's buyers raised on recorded calls and the questions in Knowledge's FAQ.

## 8. Cover Knowledge and the people on the call

- Use all of Knowledge, not only the product pages: plans and what each includes, limits and minimums, contract terms and cancellation, onboarding steps and timelines, integrations, compliance, regions served, what the company does not do. Give each question a buyer of this call type would ask a branch, an objection or an `answers` entry that answers it from Knowledge (or says plainly it is not offered).
- A buyer asks for something Knowledge does not say the company does: the rep says plainly it is not offered or that they will confirm, and does not promise it.
- Someone new joins mid-call: a branch or objection gives a two-sentence recap of where the call stands and asks what they need to see or decide.
- The buyer has less time than planned: say what you will cover in the time left, protect the next step, and book the rest with a day and time.
- "Send me something in writing": agree, name exactly what you will send, and ask for a time to go through it together.
- A cheaper or competing option: ask what they are comparing and what matters most, then answer with Knowledge's own differences and what the buyer gets for the price.

## 9. Endings

- Write 4 to 6 endings and cover every way this call can stop: the buyer agrees the next step; the buyer is interested but has to go before the end (book the rest at a day and time: `next_step`); the buyer is not a fit (`not_fit`); the buyer is not ready or wants a callback (`not_now`, with a date to come back); a different person needs to take it (`handoff`, or `next_step` with that person booked); the buyer ends the call with a concern still open (`not_now`: name the open point, when they get the answer, and a dated time to talk again).
- A clear no still leaves the door open: say what would make it worth talking again and when you might check back.
- Every `next_step` and `closed_won` ending names the exact next step and who does what, and has the rep ask for a day and time or send the invite while on the call: "Does Tuesday at 10 or Thursday at 2 work? I'll send the invite now." Never "I'll follow up", "I'll be in touch", "let me know", "soon" or "this week or next".
- A `not_fit` or `not_now` ending is respectful and stops selling: thank them, say why it is not a fit or when you will come back (a named date or month), and end.
- An ending's `when` says plainly how the call went to reach it ("The buyer agreed to a demo"), broad enough to pick when the buyer ends the call. Booking details go in `say` and `nextStep`.
- `qualification.disqualifiers` holds Knowledge's real rule-outs (size, region, budget, need, timing), each with a respectful `say` and a `goTo` to a `not_fit` or `not_now` ending. Before writing one, check whether Knowledge names another line, program or team for that buyer. If it does, that buyer is not a disqualifier: a branch leads with that line when the script covers it, and otherwise a branch or objection sends them there through a `handoff` ending. `mustLearn` lists what the next person needs so the buyer is not asked twice.

## 10. This company, not any company

Questions, branches, objection replies and product line conditions use this company's own offers, plan names, terms, limits, typical buyers and alternatives as Knowledge describes them. When Knowledge describes how this company runs this kind of call (an order of steps, a checkpoint, a rule for when to offer a smaller plan), follow it inside the template. A script that would work for another company by swapping the name is not finished.

## 11. Final check

Go through the script once more and fix anything that fails:

- every claim about the company is in Knowledge and carries a source where Knowledge states it in a sentence you can quote; every quote is exact, 10 to 25 words from one sentence, under the right `ref`, and none is a fragment of a table, list or heading;
- no spoken sentence over 20 words (18 for a cold call);
- every objection reply starts with an acknowledgement or a question;
- every `doneWhen` is a learned fact or an agreement; branches in a stage do not overlap;
- every `listenFor` has Strong and Vague entries; at least three questions carry a `digDeeper`;
- the product lines are exactly the lines the user named, one each, or, when they named none, what this company itself sells; each is spelled as Knowledge spells it, none is another company's product, no plan, add-on, role or segment the user did not name is a line, and each line's `fitsWhen` and `notFitWhen` is asked;
- the call type's required stage kinds are there, an ending can be reached by following `next` and stage branches from the first stage, and the document passes the publish rules in `references/format.md`;
- every item the call type's template requires is present.
