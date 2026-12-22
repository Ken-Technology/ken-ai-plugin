# Check, repair and audit

Run these three passes over the whole script document, in order, before you save it or hand it over. Each pass fixes the document in place and leaves every id, `kind`, `next`, `goTo` and `src` it does not have to change as it was. Field names are the stored document's (`references/format.md`).

## Pass 1: the script checks

First read the script for what `check`, the server's own script checks, cannot judge. Then run `check` and fix what it finds.

### Read it yourself

Read the script as the rep and the buyer would, and repair each miss as "Repairs" below says:

- **Product lines.** When the user named lines, `productLines` holds exactly those names, one line each, spelled as Knowledge spells them, even where Knowledge calls them plans, and anything else the script pitches (another plan, tier, add-on, role or segment) is inside one of them; when they named none, every name is one of this company's own product lines from step 1, spelled exactly as Knowledge names it, and no plan, tier, add-on, role, package or segment version of a line is a line of its own. Either way none is another company's product (an account, prospect or competitor).
- **Quotes.** Every `sources[].quote` has 10 to 25 words from one sentence (`check` lets 8 pass). Copy each quote from the tool output, never retype it.
- **Limits.** The standard's limits are tighter than `check`'s: no spoken sentence over 20 words (18 on a cold call), at most 4 questions and 5 branches in a stage, and 35 to 55 spoken words a planned minute on the default path.
- **Links.** Every disqualifier `goTo` names a `not_fit` or `not_now` ending, every id in an answer's `src` names a source, and the document has no field `references/format.md` does not list.
- In each stage with two or more branches, look for one buyer answer that meets two `when`s. If there is one, they overlap.
- For each `fitsWhen` and `notFitWhen`, read the question it names: its words ask for that signal. No stage says every line in turn. No product line's `proof` is empty while Knowledge holds a fact or result about it.
- No `doneWhen` is something the rep said or showed ("The price was given", "Each feature was walked through").
- Every question's `listenFor` has a "Strong:" and a "Vague:" entry, a question that only confirms a detail included. At least three questions carry a `digDeeper`.
- Every objection `say` starts with an acknowledgement or a question and then states a Knowledge fact; none only asks questions.
- No spoken field is a stage direction, a marketing sentence read out as Knowledge words it, or a slot for a company fact.
- Every item the call type's template requires is present, and its own limits hold (`references/call-types.md`): on a cold call, at most three sentences about the company on any path to the ask, branch `say` included; on a discovery call, nothing about the company before the recap outside objections; on a cold call, inbound qualification, discovery or demo, an objection for a price question asked early.

### Run `check`

`call_scripts(operation="check", document={...}, call_type="discovery", minutes=20)`, with the call type you are writing and the minutes the person confirmed. It reads the document as you would save it, against the workspace's Knowledge and recorded calls, and saves nothing. It runs the publish rules in `references/format.md` (ids, references, order, reach, stage names, `doneWhen`, minutes, sizes), then the script writer's checks: every field there, typed and filled, with at least one product line, stage and ending; that every `next`, `goTo` and `src` names something that exists; that an ending can be reached from the first stage; the call type and its required stages; that every `sources[].quote` is found word for word in the item its `ref` names; the length of spoken sentences; the questions and branches in a stage; the spoken words on the default path for the call's minutes; and that one ending is `not_fit` or `not_now`.

Write each source's `ref` as `k:f<fileId>`, the id of the Knowledge file the quote is in (the `file_id` that `knowledge(operation="get", file_id=...)` takes, for a file the whole workspace sees), so a file cited as `kfl_812` or `kfl_812_l14` is `k:f812`; or as `call:<meetingId>` for a recorded call you can open (`mtg_812` is `call:812`), which backs only how a buyer words something. `check` reads a quote only there: a `ref` in any other form, a `citationId` or a file name included, is a `schema` fault, so quote a fact from the file that says it. While a `schema` fault is left, the other script writer checks do not run: fix it and check again.

It answers `passed` and `faults`. Each fault has a `code`, a `severity` (`hard` or `soft`), the `path` of the field it is about and a `message` that says what is wrong. `passed` is true when no fault is `hard`.

1. Fix every `hard` fault at its `path`, as its `message` and "Repairs" below say, and nothing else: the same ids, the same stages, the same words wherever a fault does not touch them.
2. Call `check` again on the fixed document. Fix and check again at most 3 rounds. When `hard` faults are still there after the third round, stop: save nothing, tell the person each one by its `message`, and offer to keep fixing them or to hand the script over as the two files of step 6.
3. A `soft` `quote` fault means `check` did not read that file (it reads 20 whole at most): look the quote up yourself in the text `knowledge(operation="get", file_id=...)` returns, and when it is not there word for word, repair it as a `hard` one. Never leave it for the person.
4. A `stale_quote` fault is soft too: the Knowledge file held the quote and changed since. Its `message` names the file and holds the old quote. Repair it as a quote that is not word for word: the file may say something else now.
5. Fix any other `soft` fault when the fix is plain, such as a long sentence or a long default path. Leave the rest for the person, in step 7.

When the `call_scripts` tool has no `check` operation, or `check` answers 404 (call scripts are off for this workspace, or you are not an Admin), you cannot save the script either, so it goes to the person as files. Read it once against the publish rules in `references/format.md`, the call type's required stages in `references/call-types.md` and the limits in `references/standard.md`, look up every quote word for word in the item its `ref` names, as the tool returned it, and tell the person it did not go through the server's script checks.

### Repairs

- **A quote that is not word for word:** replace it with the Knowledge item's own words: the longest run of the same words in that item (or, failing that, another Knowledge item), widened with the same sentence's next words to at least 10 and cut to at most 25 at a whole word, and set `ref` to the item it is in. When you still cannot find it word for word, delete the source, take its id out of every `src`, and take out the claim that leans on it.
- **A quote under 10 words** (a price, a number or a term cut from a table, a list, a heading or a short sentence): quote its whole sentence when that sentence has 10 to 25 words. When it has none, delete the source and take its id out of every `src`; the line keeps Knowledge's figure for pass 2 to check. Never save a quote under 10 words.
- **A sentence too long:** split it into two or three short spoken sentences with the same meaning and no new claim.
- **A default path too long:** shorten the lines and questions of its stages, and move rarely needed material into branches and objections.
- **A product line that is not a line:** fold it into the line it belongs to (its conditions into that line's `fitsWhen`, its pitch into a branch or an objection reply) and remove it; add each line the user named that is missing (split a line that merged them back into those names), with its `fitsWhen`, `notFitWhen` and a question that finds them.
- **A craft fault:** fix that field in place: make overlapping branches exclusive by one fact or say in the later one which wins, add the question a condition needs or drop the condition, put the buyer's answer or agreement in a `doneWhen`, add the missing "Vague:" entry, add the Knowledge fact to a reply that only asks.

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

Read the audited document once more for what `check` cannot judge, and split any sentence still over the limit at its semicolon or dash. Then call `check` once more. When an audit rewrite brought back a `hard` fault, put that field back as it was before the audit, fix its claim by hand, and check one more time; when a `hard` fault is still there, save nothing and tell the person, as in pass 1. Save only a document whose last `check` returned no `hard` fault, exactly as that check read it: when you change anything after it, check again. Without `check`, read the audited document once more against the same rules as in pass 1. Tell the person, in step 7, about every fault you could not fix and every `soft` fault the last `check` returned.
