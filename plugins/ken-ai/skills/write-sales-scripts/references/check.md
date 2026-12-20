# Check, repair and audit

Run these three passes over the whole script document, in order, before you save it or hand it over. Each pass fixes the document in place and leaves every id, `kind`, `next`, `goTo` and `src` it does not have to change as it was. Field names are the stored document's (`references/format.md`).

## Pass 1: the structural checks

Go through the document and list every fault. Checks 1 to 7 make a script unusable; checks 8 to 10 are the standard's craft limits.

1. **Shape.** Every field `references/format.md` lists is there with its type, and no other field. `formatVersion` is `1` and `callType` is the call type you are writing.
2. **Ids.** Every id is unique in the document, matches `^[a-z0-9_]{1,64}$` and starts with its prefix.
3. **Links.** Every stage `next` names a stage or an ending. Every stage branch `goTo` and objection `goTo` names a stage, an ending or `"stay"`. Every disqualifier `goTo` names a `not_fit` or `not_now` ending. Every `src` is a list, and each id in it names a source in `sources`. Each stage's `order` lists each of its own lines and questions exactly once.
4. **Reach.** Every stage can be reached from the first stage by `next` and stage branch `goTo` alone. A stage reached only through an objection or a disqualifier `goTo` fails publish: point a reached stage's `next` or a branch `goTo` at it. An ending can be reached from the first stage by `next` and stage branches alone.
5. **What the call type needs.** The call type's required stage kinds (`references/call-types.md`) are there. **Product lines:** when the user named lines, `productLines` holds exactly those names, one line each, spelled as Knowledge spells them, even where Knowledge calls them plans, and anything else the script pitches (another plan, tier, add-on, role or segment) is inside one of them; when they named none, every name is one of this company's own product lines from step 1, spelled exactly as Knowledge names it, and no plan, tier, add-on, role, package or segment version of a line is a line of its own. Either way none is another company's product (an account, prospect or competitor). Every stage has a `name` and at least one `doneWhen` entry.
6. **Quotes.** Every `sources[].quote` has 10 to 25 words from one sentence and is found word for word, ignoring only case and runs of spaces, in the Knowledge item its `ref` names, starting and ending on whole words. Copy each quote from the tool output, never retype it. Where you can run code, save the text of each Knowledge item you quote as the tool returned it (`knowledge(operation="get", file_id=...)` for a file) and have a short script look up every quote in the item its `ref` names; without a shell, re-read each quote against that item's text as the tool returned it, not your memory of it. Run this check again after any change to `sources`, the audit's included.
7. **The publish rules** in `references/format.md`.
8. **Spoken length.** Split every spoken field at `.`, `!` and `?`: no sentence over the standard's limit (20 words, 18 on a cold call). At most 4 questions and 5 branches in a stage.
9. **Call length.** Count the spoken words of the lines and questions on the default path (from the first stage, following `next`) and divide by `minutes`: 35 to 55 a minute, never over 70. At least one ending is `not_fit` or `not_now`.
10. **Craft.** Read the script as the rep and the buyer would:
    - In each stage with two or more branches, look for one buyer answer that meets two `when`s. If there is one, they overlap.
    - For each `fitsWhen` and `notFitWhen`, read the question it names: its words ask for that signal. No stage says every line in turn. No product line's `proof` is empty while Knowledge holds a fact or result about it.
    - No `doneWhen` is something the rep said or showed ("The price was given", "Each feature was walked through").
    - Every question's `listenFor` has a "Strong:" and a "Vague:" entry, a question that only confirms a detail included.
    - Every objection `say` states a Knowledge fact after its acknowledgement; none only asks questions.
    - No spoken field is a stage direction, a marketing sentence read out as Knowledge words it, or a slot for a company fact.
    - The call type's own limits (`references/call-types.md`): on a cold call, at most three sentences about the company on any path to the ask, branch `say` included; on a discovery call, nothing about the company before the recap outside objections; on a cold call, inbound qualification, discovery or demo, an objection for a price question asked early.

Then repair:

- **A quote that is not word for word:** replace it with the Knowledge item's own words: the longest run of the same words in that item (or, failing that, another Knowledge item), widened with the same sentence's next words to at least 10 and cut to at most 25 at a whole word, and set `ref` to the item it is in. When you still cannot find it word for word, delete the source, take its id out of every `src`, and take out the claim that leans on it.
- **A quote under 10 words** (a price, a number or a term cut from a table, a list, a heading or a short sentence): quote its whole sentence when that sentence has 10 to 25 words. When it has none, delete the source and take its id out of every `src`; the line keeps Knowledge's figure for pass 2 to check. Never save a quote under 10 words.
- **A sentence too long:** split it into two or three short spoken sentences with the same meaning and no new claim.
- **A default path too long:** shorten the lines and questions of its stages, and move rarely needed material into branches and objections.
- **A product line that is not a line:** fold it into the line it belongs to (its conditions into that line's `fitsWhen`, its pitch into a branch or an objection reply) and remove it; add each line the user named that is missing (split a line that merged them back into those names), with its `fitsWhen`, `notFitWhen` and a question that finds them.
- **A craft fault (check 10):** fix that field in place: make overlapping branches exclusive by one fact or say in the later one which wins, add the question a condition needs or drop the condition, put the buyer's answer or agreement in a `doneWhen`, add the missing "Vague:" entry, add the Knowledge fact to a reply that only asks.
- **Any fault in checks 1 to 7:** rewrite the whole document once with every fault fixed and everything else left as it was: the same ids, the same stages, the same words wherever a fault does not touch them. Then run checks 1 to 7 again.

## Pass 2: the fact audit

A separate pass, against Knowledge only. Where you can start a helper agent, give this pass to a fresh one: hand it the script document, the fact sheet from step 1 with each fact's Knowledge text and `citationId`, and this section, and nothing else (not the recorded calls, not your notes); then apply what it returns. With two helpers, give one the stages and the other everything outside them. Without a helper, run it yourself after a full reread, as if someone else wrote the script.

1. **List every statement about the company**, field by field: each product line's `pitch`, `proof`, `price`, `fitsWhen` and `notFitWhen`; every stage line, question, `digDeeper` follow-up and branch; every objection's `say` and `thenAsk`; every `answers` entry; every disqualifier and ending; and `title`, `audience` and `goal`. A statement about the company is: a price, fee, discount or number; a customer name, a result or a statistic; a feature, an integration, or which plan or product includes what; a term, a contract length, a cancellation or refund rule, a guarantee, a deadline or a timeline; a comparison with a competitor or between the company's own plans; a ranking ("the cheapest", "costs the most", "the only"); a statement about its customers in general ("most customers see"); a count of its products, plans, programs or customers ("we have four plans"); a total, difference or saving worked out from its figures; a promise about what will or will not happen ("setup takes a day", "you won't have to change your accounting software").
2. **Write its source beside each one:** the fact sheet item that states it, in the same scope. Judge like a fact-checker who reads Knowledge word for word:
   - A reasonable inference that Knowledge does not state is unsupported. So is a softened or rounded version that changes what Knowledge says.
   - Scope matters. A feature listed for one plan or product is not true of another. A result one customer got is not a promise to everyone. A price range is not one figure, and is not ranked against a figure Knowledge does not compare. A rule stated for one country, segment or plan does not hold for the others.
   - A worked total stands only when every figure in it is said in the line, each price is Knowledge's own, and the sum is right. A saving, a difference between options, a ranking of ranges or a share of customers ("where most teams start") worked out or inferred from Knowledge's figures is unsupported unless Knowledge states it.
   - A count or an "all" stands only when Knowledge states it. The product lines and plans Knowledge lists do not prove there are no others, so "we have four plans" from four listed plans is unsupported.
   - A person or company Knowledge names gets no title, role, size, industry or result that Knowledge does not give them, and a quote is attributed only as Knowledge attributes it.
   - Check every proof list and every objection reply with the same care as the pitches: that is where unsupported claims hide.
   - What a rep said on a recorded call is no source, whoever said it.
   - Not claims, and fine: questions to the buyer, statements about the buyer's own situation, slots in `{curly braces}` the rep fills in, plain talk that says nothing about the company, and honest statements of what the rep will check or send.
3. **Rewrite each field that holds an unsupported statement** so it says only what Knowledge holds: narrow the claim to what is stated, use Knowledge's own figure or wording, or take the claim out and keep the rest of the field. When the buyer asks something Knowledge does not answer, the rep says plainly they will confirm it, and does not guess. Keep the field doing its job: an objection reply still answers the objection, a pitch still pitches. A spoken field stays plain words in short sentences.
4. **Change text only:** never an id, a `kind`, a `next`, a `goTo`, a `src` or a source. One rewrite per field; leave every field without a fault as it was.

## Pass 3: check again

Run pass 1 once more over the audited document. Split any sentence still over the limit at its semicolon or dash. When an audit rewrite broke one of checks 1 to 7, put that field back as it was before the audit and fix the claim by hand. Tell the person, in step 7, about any fault you could not fix.
