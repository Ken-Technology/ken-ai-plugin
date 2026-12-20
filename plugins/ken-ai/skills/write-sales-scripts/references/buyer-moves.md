# Buyer moves and the mistakes to avoid

## Buyer moves that come up on almost every call

Buyers make these moves on every call type. Give each one that can happen on this call its own objection or branch, written from this company's Knowledge. The wording below is a pattern with `{slots}`, not facts.

1. **Someone new joins mid-call** (a partner, a manager, the person who would use it, the person who signs).
   - An objection or branch (`"buyerSays": ["My {role} just joined", "Let me grab our {role}"]`) whose reply welcomes them by name, gives a two-sentence recap of what was said so far, and asks what they most need to know or decide. Then `"goTo": "stay"`.
   - `"say": "Welcome, {name}. Quick recap: {buyer} said {their main problem}, and we were looking at {the option}.", "thenAsk": "What would you most want to know before we go on?"`
   - Have ready the answer Knowledge gives to what that role usually asks: a finance person asks about billing and terms, a user asks how it works day to day, an IT person asks about security or integrations.

2. **A request for something Knowledge does not say the company does** (a feature, a service, a market, an integration, a guarantee, a scope, a price below the floor).
   - Say plainly that it is not offered, or that the rep will confirm by a date. Never promise it, never invent an exception. If Knowledge names what the company does instead, offer that. If it rules the buyer out, end politely with no more selling.
   - `"say": "I don't want to promise that. It's not something we offer today.", "thenAsk": "Is that a must-have for you, or could {the closest thing Knowledge names} cover it?"`
   - Read Knowledge for its limits (minimums, plan contents, markets served, what a plan leaves out, contract terms) and write branches for the ones this audience is likely to hit.

3. **A cheaper alternative or quote** ("{competitor} is half the price", "a freelancer quoted less").
   - Acknowledge, ask what the other option includes before defending the price, name one difference Knowledge states, then ask a question. No discount, no running the other option down.
   - `"say": "That's worth comparing properly. Ours includes {what Knowledge says the price covers}.", "thenAsk": "What does their quote include, so we compare like for like?"`

4. **"Send me something", "Let me sleep on it", "I need to think about it".**
   - Agree, ask what the one open question is, and trade the email for a dated time to go through it together.
   - `"say": "Happy to. So it answers the right thing, what's the one question it needs to settle?", "thenAsk": "And can we hold {day} at {time} to go through it together?"`

5. **"I only have ten minutes."**
   - Thank them, cut to the two or three questions that decide fit, and book the rest. Stay on the call; do not jump to an ending.

6. **A price question before the script reaches price.**
   - When Knowledge states the price, give it plainly. When it gives none, say so, say what it depends on, and say who sends the quote or how it is requested, as Knowledge describes it, never a time Knowledge does not give.

7. **The buyer already bought from a competitor, is locked in a contract, or has no budget until a date.**
   - Accept it, learn the date, and end on a dated reason to talk again (a `not_now` ending), with no more selling.

## Mistakes scripts like this often make, and the fix

Each pair shows a bad line and a better one. The products in them are made up; only the pattern matters.

1. **An objection reply that opens with a fact or a rebuttal.**
   - Bad: `"say": "We work with businesses of every size."`
   - Bad: `"say": "Busy season is when the help matters most."` (argues with the buyer)
   - Good: `"say": "That's a fair worry, and plenty of owners ask it. The plans start at {the smallest size Knowledge names}.", "thenAsk": "How many people are on the team today?"`
   - Rule: every objection `say` starts by acknowledging the concern or with a question that finds out what is behind it. Then one fact Knowledge holds. Then `thenAsk` is a specific question.

2. **A claim Knowledge does not hold, added to make a reply sound stronger.**
   - Bad: "Plenty of shops come to us from {competitor}." (Knowledge only compares features; it names no switchers)
   - Bad: "{Customer} thought their old setup worked too." (adds a feeling the customer story does not state)
   - Bad: "You won't have to change your accounting software." (Knowledge lists some integrations; it does not promise all)
   - Bad: putting a feature in a plan whose list in Knowledge does not name it.
   - Good: say only what Knowledge says, in its own terms: "It connects with {the systems Knowledge lists}. Which one do you use?" When Knowledge is silent, say the rep will confirm, and give a date.

3. **A `doneWhen` that is an activity.**
   - Bad: `"doneWhen": ["Rep presented the pricing", "Asked the qualification questions"]`
   - Good: `"doneWhen": ["The buyer said which plan fits and how they will pay", "The buyer named who else signs off"]`

4. **Long written sentences.**
   - Bad: "One platform that combines scheduling, invoicing, payments, reporting and customer messaging, so your team spends less time on admin and more time growing the business." (one 27-word brochure sentence)
   - Good: "It puts scheduling, invoicing and payments in one place. Where does admin take you the most time?"
   - Rule: keep every spoken sentence at 20 words or fewer and end it with a period. A comma, colon or dash does not end a sentence. This holds for `pitch`, `say`, `thenAsk`, `digDeeper` asks and endings too.

5. **A source quote that is not copied exactly.**
   - Bad: `"quote": "Setup is free, no contract, cancel whenever you like"` (reordered and reworded)
   - Bad: a quote of 7 words, or one that joins two sentences from different places.
   - Good: 10 to 25 words copied from one sentence exactly as Knowledge writes it, punctuation and apostrophes included, with `ref` set to where it is. Unsure of the exact words, or the sentence has fewer than 10: quote another sentence of 10 or more words that states the fact, or drop the source and the claim with it. Never save a shorter quote.

6. **A price with no ask after it, or more selling after it.**
   - Bad: the price line, then "Any questions so far?" or two more feature lines.
   - Good: the price line, then "Shall we start on that plan today?", and the rep stops talking.

7. **Branches whose conditions overlap or cannot be heard.**
   - Bad: `"when": "The buyer seems interested"` and `"when": "The buyer is a good fit"`.
   - Good: `"when": "The buyer says they run hours through spreadsheets"`, and the next branch `"when": "Not spreadsheets, and they name another time tool"`.

8. **A product line pitched to everyone.**
   - Bad: one present stage that pitches every line in turn.
   - Good: `fitsWhen` and `notFitWhen` name what the script's own questions find out (with the question id), and a branch per line picks one to lead with.

9. **An open invitation as the way forward.**
   - Bad: "Do you have any questions?", "Let me know", "I'll follow up".
   - Good: a check-in on something specific ("Would that change the hours you spend each run?"), and a `next_step` ending with a day, a time and the invite sent on the call.

10. **An ending whose `when` is a checklist of booking details.**
    - Bad: `"when": "The demo day and time are set, every decision maker is on the invite, and the invite arrived"`. When the buyer says "Sounds good, let's do it" and has to go, no ending matches, so the call ends with no outcome.
    - Good: `"when": "The buyer agreed to a demo"`, and the ending's `say` sets the day and time and sends the invite on the call: "Let's lock it in: does {day} at {time} work? I'm sending the invite now."
    - Rule: an ending's `when` names the outcome the call reached, broad enough to pick when the buyer ends the call. Booking details go in `say` and `nextStep`.

11. **Jumping to an ending in the first exchanges.**
    - Bad: an opening branch `"when": "The buyer says they only have a few minutes", "goTo": "en_callback"`. Most buyers who say that would still talk for five minutes, and the call ends before it starts.
    - Good: `"say": "Then I'll keep it short: two quick questions and we'll book the rest.", "goTo": "st_qualify"` (the next stage, or a short-version stage).
    - Rule: no branch or objection in the first stage or two sends a buyer who may fit to an ending. An objection for "bad time" offers two minutes now or a set time later and goes back (`"goTo": "stay"`); the callback ending is there for the call to reach if the buyer still ends it.

12. **Too many branches in one stage.**
    - Rule: at most 5 branches a stage. Pushback that can come up anywhere goes in `objections`, not in one stage's branches.
