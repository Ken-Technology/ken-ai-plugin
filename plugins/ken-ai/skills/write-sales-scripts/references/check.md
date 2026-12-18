# Check, repair and audit

Run these three passes over the whole script document, in order, before you save it or hand it over. Each pass fixes the document in place and leaves every id, `kind`, `next`, `goTo` and `src` it does not have to change as it was. Field names are the stored document's (`references/format.md`).

## Pass 1: the structural checks

Go through the document and list every fault. Checks 1 to 7 make a script unusable; checks 8 and 9 are the standard's craft limits.

1. **Shape.** Every field `references/format.md` lists is there with its type, and no other field. `formatVersion` is `1` and `callType` is the call type you are writing.
2. **Ids.** Every id is unique in the document, matches `^[a-z0-9_]{1,64}$` and starts with its prefix.
3. **Links.** Every stage `next` names a stage or an ending. Every stage branch `goTo` and objection `goTo` names a stage, an ending or `"stay"`. Every disqualifier `goTo` names a `not_fit` or `not_now` ending. Every `src` names a source in `sources`, or is `null`. Each stage's `order` lists each of its own lines and questions exactly once.
4. **Reach.** Every stage can be reached from the first stage by `next` and stage branch `goTo` alone. A stage reached only through an objection or a disqualifier `goTo` fails publish: point a reached stage's `next` or a branch `goTo` at it. An ending can be reached from the first stage by `next` and stage branches alone.
5. **What the call type needs.** The call type's required stage kinds (`references/call-types.md`) are there. Every product line the user asked for is in `productLines` under its exact Knowledge name. Every stage has a `name` and at least one `doneWhen` entry.
6. **Quotes.** Every `sources[].quote` has 10 to 25 words from one sentence and is found word for word, ignoring only case and runs of spaces, in the Knowledge item its `ref` names, starting and ending on whole words. Check it against the item's text (`knowledge(operation="get", file_id=...)`), not your memory of it.
7. **The publish rules** in `references/format.md`.
8. **Spoken length.** Split every spoken field at `.`, `!` and `?`: no sentence over the standard's limit (20 words, 18 on a cold call). At most 4 questions and 5 branches in a stage.
9. **Call length.** Count the spoken words of the lines and questions on the default path (from the first stage, following `next`) and divide by `minutes`: 35 to 55 a minute, never over 70. At least one ending is `not_fit` or `not_now`.

Then repair:

- **A quote that is not word for word:** replace it with the Knowledge item's own words: the longest run of the same words in that item (or, failing that, another Knowledge item), widened with the same sentence's next words to at least 10 and cut to at most 25 at a whole word, and set `ref` to the item it is in. When no run of 5 or more shared words exists, delete the source, set every `src` that named it to `null`, and leave the claim it backed for pass 2.
- **A sentence too long:** split it into two or three short spoken sentences with the same meaning and no new claim.
- **A default path too long:** shorten the lines and questions of its stages, and move rarely needed material into branches and objections.
- **Any fault in checks 1 to 7:** rewrite the whole document once with every fault fixed and everything else left as it was: the same ids, the same stages, the same words wherever a fault does not touch them. Then run checks 1 to 7 again.

## Pass 2: the fact audit

A separate pass, against Knowledge only. Where you can start a helper agent, give this pass to a fresh one: hand it the script document, the fact sheet from step 1 with each fact's Knowledge text and `citationId`, and this section, and nothing else (not the recorded calls, not your notes); then apply what it returns. With two helpers, give one the stages and the other everything outside them. Without a helper, run it yourself after a full reread, as if someone else wrote the script.

1. **List every statement about the company**, field by field: each product line's `pitch`, `proof`, `price`, `fitsWhen` and `notFitWhen`; every stage line, question, `digDeeper` follow-up and branch; every objection's `say` and `thenAsk`; every `answers` entry; every disqualifier and ending; and `title`, `audience` and `goal`. A statement about the company is: a price, fee, discount or number; a customer name, a result or a statistic; a feature, an integration, or which plan or product includes what; a term, a contract length, a cancellation or refund rule, a guarantee, a deadline or a timeline; a comparison with a competitor or between the company's own plans; a ranking ("the cheapest", "costs the most", "the only"); a statement about its customers in general ("most customers see"); a promise about what will or will not happen ("setup takes a day", "you won't have to change your accounting software").
2. **Write its source beside each one:** the fact sheet item that states it, in the same scope. Judge like a fact-checker who reads Knowledge word for word:
   - A reasonable inference that Knowledge does not state is unsupported. So is a softened or rounded version that changes what Knowledge says.
   - Scope matters. A feature listed for one plan or product is not true of another. A result one customer got is not a promise to everyone. A price range is not one figure, and is not ranked against a figure Knowledge does not compare. A rule stated for one country, segment or plan does not hold for the others.
   - A person or company Knowledge names gets no title, role, size, industry or result that Knowledge does not give them, and a quote is attributed only as Knowledge attributes it.
   - Check every proof list and every objection reply with the same care as the pitches: that is where unsupported claims hide.
   - What a rep said on a recorded call is no source, whoever said it.
   - Not claims, and fine: questions to the buyer, statements about the buyer's own situation, slots in `{curly braces}` the rep fills in, plain talk that says nothing about the company, and honest statements of what the rep will check or send.
3. **Rewrite each field that holds an unsupported statement** so it says only what Knowledge holds: narrow the claim to what is stated, use Knowledge's own figure or wording, or take the claim out and keep the rest of the field. When the buyer asks something Knowledge does not answer, the rep says plainly they will confirm it, and does not guess. Keep the field doing its job: an objection reply still answers the objection, a pitch still pitches. A spoken field stays plain words in short sentences.
4. **Change text only:** never an id, a `kind`, a `next`, a `goTo`, a `src` or a source. One rewrite per field; leave every field without a fault as it was.

## Pass 3: check again

Run pass 1 once more over the audited document. Split any sentence still over the limit at its semicolon or dash. When an audit rewrite broke one of checks 1 to 7, put that field back as it was before the audit and fix the claim by hand. Tell the person, in step 7, about any fault you could not fix.
