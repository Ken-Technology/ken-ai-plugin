# Email Review Skill

Review a segment's email sequence against the lint contract, the critical copy rules, the QA checklists and client preferences. Score it 1-5. **Pass = score >= 4.5 and zero HARD/REJECT violations.** On pass in a conversation, apply the fixes to the live sequence after approval. On fail, change nothing on the platform and hand revision instructions back to email-copywriting. When you review your own fresh draft (self-review before handing copy back), apply the same checklist and fix every violation before returning the copy.

Cap the copy-review loop at 3 rounds. Never send, test-send, launch, pause, resume, delete, restore, or revert anything.

## Inputs

- `campaign_id` and `segment_id` (resolve with `segments(operation="list", campaign_id=...)`).
- The copy: a draft you were given, or the live sequence from `email_sequences(operation="segment-email-sequences-get", segment_id=...)`. Keep every field of every step: the pass path sends them back.
- The offer and ICP to check claims against: `knowledge(operation="context", purpose="review the email copy for <segment>")` returns the company files and writing style in its `stable` part; the `Company overview` file there says what the company does. When that file is not there, or the call is refused or answers 404 (Knowledge is off), read `companyContext` from `workspace(operation="get", workspace_id=...)` (`data.workspaceId` of `analytics_campaign(operation="status", campaign_id=...)`) instead. Add any research the caller provides.
- Strategy, ICP Voice Card and client notes: from the caller, or with Knowledge on, the campaign's plan file (`knowledge(operation="list", tag="campaign-<campaign id>")`, then `knowledge(operation="get", file_id=...)`): its `## Strategy - <segment name>` and `## ICP Voice Card - <segment name>` sections. Without the workspace's `knowledge` feature these notes live in the conversation.
- The segment's AI variables: `prompts(operation="list", campaign_id=..., segment_id=..., flow="personalization")`.

Live bodies are HTML. Convert them to plain text before scoring and counting ([`references/html-serializer.md`](references/html-serializer.md)): `<p>` blocks are paragraphs, `<p><br /></p>` is a blank line, `<br />` a line break; drop formatting tags; keep `{...}`, `{{...}}` and `{{tracking_link:ID}}` verbatim. Each `<a>` / `{{tracking_link:ID}}` is one link. Keep the original HTML for the pass-path update.

## Reference material

- [`references/qa.md`](references/qa.md) - scoring criteria, self-review questions, first-line failure-to-fix pairs
- [`references/extra-info.md`](references/extra-info.md) - exercises, tips, common mistakes
- [`references/spam-words.md`](references/spam-words.md) - NEVER/HIGH/MEDIUM tiers, budget rule, safe alternatives
- [`references/sound-human.md`](references/sound-human.md) - AI-tell lexicon and structures, Voice Card spec
- [`references/copy-styles.md`](references/copy-styles.md) - the copy styles, when the strategy or a variant's name has one
- [`references/gold-standard.md`](references/gold-standard.md) - the 9/10 bar
- [`references/copy-craft.md`](references/copy-craft.md) - start-with-them, pain math, so-what chain, proof lines
- [`references/lead-variables.md`](references/lead-variables.md) - every lead variable, and which ones are safe in copy
- [`references/review-template.md`](references/review-template.md) - review layout for a conversation
- [`references/ai-check.md`](references/ai-check.md) - the Pangram AI check: when to run it, what to send, what a verdict means

## Copy style (read before the checklists)

An email in a copy style (`**Copy style:**` in the strategy, or a variant named after one, such as `Offer - iPhone`) is judged against that style in [`references/copy-styles.md`](references/copy-styles.md). The style's rules replace the ones below for the word bands, the 40-word floor, the greeting, the signature block, the PS (where, and on how many emails), contractions, paragraphs, bullets, staccato lines, imperfections, how the first line opens and how long it is, and the proof in a two-liner. Do not reject, flag, score down or "correct" what the style asks for. Everything else below holds in every style: truth, the offer and its ask, spam words, links, variables, events, and exact names, companies, numbers, prices and links. REJECT an email that is not in its style, a per-lead line that is not, and "Sent from my iPhone" without the client's yes in the strategy.

In a copy style test, REJECT a Variant B that says, promises or asks for something Variant A does not. A short style may leave things out.

## Checklist 1: Lint contract (HARD - must match the code's lint exactly)

Run the lint first on every email: `email_copy(operation="lint", subject="<subject>", body="<body>", step_order=<n>, variables=[<AI variable names with a prompt>], custom_variable_keys=[<registered keys>], is_finance_vertical=<bool>)`. It checks this list, the word bands, the Email 1 first-line checks and bridge, the wording rules and the merge fields in code, with no model call and no quota, and returns pass, fail or skipped per rule with the matched text. A failed rule at `reject` is a REJECT and at `flag` is a FLAG, each with its matches. It cannot judge truth, events, the offer, the CTA or the voice: read those yourself.
For an email in a copy style, add `style="<style>"`, so the lint uses that style's limits.

Any failure is a REJECT. Check each email:
- [ ] **Variables:** every single-brace `{name}` is one of the 38 lead variables in email-copywriting's lint contract (`firstName`, `company`, `title`, ... `sender_first_name`, `sender_last_name`). `{first_name}`, `{company_name}`, `{job_title}` fail. Safe in copy: `{firstName}`, `{lastName}`, `{company}`, `{companyDomain}`, `{title}`. FLAG names that often render blank at send (`{fullName}`, `{industry}`, `{location}`, `{headline}`, ...).
  REJECT listed names the platform save refuses (`{companyName}`, `{role}`, `{name}`, `{website}`, `{city}`, `{state}`, `{lastJobTitle}`, `{skills}`, `{education}`, ...); the full split is in `lead-variables.md`.
- [ ] **Spintax:** only `{spin:a|b}` blocks: 2 to 20 options, every brace closed, no nesting (the lint's `merge_fields` rule rejects a malformed one). REJECT a bare `{a|b}`: the sequence save reads it as a lead variable with a fallback and rejects it. Outside a spin block, only a listed lead variable with a plain fallback (`{firstName|there}`) may use `|`. Where the workspace's `spintax_send` is off (the default is on), launch refuses a spin block with `spintax_send_disabled`.
- [ ] **No em-dashes** (and no en-dashes) in subject or body (simple `-` only).
- [ ] **Subject 1-60 characters** on every step, follow-ups included (`{{Subject Line}}` is fine).
- [ ] **Body 40-180 words**, counted on the whole body (greeting through signature and PS).
- [ ] **At most 1 link per email**, counting raw URLs, markdown links, `<a>` tags, tracking tokens, an address typed as text and the signature company link.
- [ ] **No unresolved placeholders:** no `[Company]` / `[Name]` / `[First Line]` square brackets, no `TODO` / `TBD`, no double-brace token other than a declared `{{Title Case}}` AI variable or an existing `{{tracking_link:ID}}` in a live body.
- [ ] **No unsourced events:** the static copy names no event about the prospect (a raise, a hire, a launch, a promotion) unless the segment itself is defined by it; a per-lead event belongs in an AI variable. A funding round is not a buying event: write to what the money pays for, never "congrats on the raise".

## Checklist 2: Critical copy rules

#### First lines and the bridge (CRITICAL - top failure mode)
Run the four checks on every static opener and on 3-5 filled `{{First Line}}` samples: `email_sequences(operation="segment-email-sequences-preview", segment_id=..., use_random=True)` renders one lead's copy per call. Before personalization has run, `prompts(operation="test", campaign_id=..., flow="personalization", segment_id=..., sample_size=5)` makes samples; it spends model usage, so ask first.
- [ ] **(a) Specific, checkable fact:** named people or customers, years, counts, places, product mechanisms. A stranger could verify it on the company site or LinkedIn in ten seconds.
- [ ] **(b) No first person:** no I, me, my, we, our, us; no "aligns with my interest" or "aligns with our expertise".
- [ ] **(c) No praise or reaction:** no impressive, unique, innovative, beautiful, remarkable, game-changer, "caught my attention", "came across", "impressed me".
- [ ] **(d) Certainty:** no hedging (appears to, seems, likely, apparently, suggests).
- [ ] **Length:** 8-20 words, aim for 12-16.
- [ ] **Bridge:** the first static sentence continues the opener's thought, and the opener gives the offer a reason to exist. FLAG any jump to a generic statement ("Scaling a SaaS company...") and any true fact the offer ignores (a complete booking site pitched a booking page).

A static opener that fails (a)-(d) is a REJECT. A failing sample is fixed in its variable's prompt (prompt-writer), not in the copy: report it as a failure-to-fix pair (subtract the opinion, keep the fact) and say how many samples passed. A blank sample is right when the source had no specific detail. Separate a wrong buyer (qualification) from a wrong bridge (copy).

#### Language to avoid (REJECT)
- [ ] No "Quick followup", "quick question", "touching base", "Quick insight:", apologetic lines ("No worries if timing isn't right"), cold-email cliches.
- [ ] **Final email (REJECT):** never announces itself - "Last note from me", "Last email", "Last one", "Just following up", "Following up", "Circling back", "Checking in", "Wanted to follow up", "Bumping this", "One last try". Check the final email every time.

#### Spam words (budgeted - count and report per email - HARD)
- [ ] Report every spam word as `word (tier)`, with its safe alternative.
- [ ] **Tiers:** the lint's `spam_never`, `spam_high`, `spam_medium` and `spam_subject` rules decide each REJECT and FLAG. The lint does not read clusters: FLAG two MEDIUM words from one cluster in a sentence.
- [ ] **Structural:** ALL CAPS, more than one `!`, URL shorteners, attachments = REJECT.
- [ ] **No false or unverifiable claims:** cross-check every offer claim, price, time, case study and metric against the company context; nothing invented. FLAG what you cannot verify.

#### Value-prop compression (the 9/10 bar - HARD)
- [ ] **One-breath test:** Email 1 has one plain sentence carrying the whole offer (deliverable + who + what they get). REJECT a smeared offer, with the compressed rewrite.
- [ ] **Repeatability:** could the prospect repeat the deal to a colleague after one skim?
- [ ] **Dead sentences:** FLAG every sentence whose removal changes nothing.
- [ ] **Concrete over abstract:** FLAG hype adjectives and abstract benefits; numbers must be real.
- [ ] **Shown, not claimed:** a specific consequence beats "guarantee"; a true reason beats "limited spots".

#### One-on-one favor framing (HARD)
- [ ] **List test:** REJECT an email that would read the same sent to 500 people.
- [ ] **Favor test:** delete every sentence about the sender's product; if nothing is left for the reader, REJECT.
- [ ] REJECT feature lists and "we offer / our platform provides" framing. FLAG sender-heavy emails.
- [ ] **Sentence starts:** REJECT "I wanted", "I think", "I was reaching out". The offer line may start with "I" or "we" once. FLAG a body where most sentences start with "I".

#### Sound human / AI-tells (REJECT)
- [ ] No AI-tell vocabulary (delve, leverage, streamline, seamless, robust, unlock, elevate, empower, transform, journey, landscape, game-changer, tailored solution, actionable insights...).
- [ ] No AI-tell structures: "not just X, it's Y", tidy triads, three same-length sentences in a row, "serves as"/"boasts", hedge chains, compliment-then-pitch seams.
- [ ] No dead phrases ("I hope this email finds you well", "I came across", "I couldn't help but notice", "I was impressed by", formulaic funding congratulations, "As a [title], you know...", "In today's fast-paced world", "Let's dive in").
- [ ] Read-aloud test; contractions and varied rhythm present; one personality flourish per email max.
- [ ] **Do not flag deliberate small imperfections** (a lowercase start, "btw", up to ~2 per sequence) and do not "correct" them in fixes. DO reject any imperfection in names, companies, links, numbers or claims; FLAG fake typos ("teh").

#### ICP voice match
- [ ] A Voice Card exists for the segment (REJECT if missing) and comes from client context.
- [ ] The copy uses the ICP's daily vocabulary, none of the card's outsider phrases, and their peer formality.
- [ ] FLAG copy that differs from a sibling segment only by an industry-noun swap.
- [ ] The proof type is the kind this reader believes.

#### Greetings (every email)
- [ ] Every email opens with a greeting and an empty line. Email 1 `Hey {firstName},`; follow-ups `Hey {firstName},` or the bare `{firstName},` (both valid). FLAG a follow-up with no greeting.

#### Variables and signature (REJECT)
- [ ] AI variables are double-brace `{{Title Case}}` names declared for this segment. REJECT square-bracket or lowercase spellings.
- [ ] **Every AI variable has a prompt:** each AI variable in a subject or body (other than `{{tracking_link:ID}}`) matches by name a personalization prompt of this segment from the `prompts(operation="list", ..., flow="personalization")` read. REJECT a variable with no prompt: it sends blank or holds the lead.
- [ ] **One value per lead:** REJECT the same body AI variable in several emails (the identical sentence sends each time). Each email's opener has its own name. `{{Subject Line}}` on every subject is correct. In External approvals, a variable filled on Email 1 but blank later means reused, not missing.
- [ ] Default layout respected: openers and PS lines not on every email.
- [ ] **Signature:** every email ends with a signoff, then `{sender_first_name} {sender_last_name} - <Client Company>`, with the sender's job title before the company (`- <their title> at <Client Company>`) only when the plan, the sender's own profile or approved company context states it for the person who sends. REJECT `{sender_signature}` (deprecated), a hard-coded sender name, a title nothing states, or a missing block. The company name is a link to the client site, except where it stays plain: an email whose one link is the CTA link, a campaign that sends as plain text, or a handwritten step.
- [ ] A PS variable sits on its own line after the signature.
- [ ] **Follow-up references:** REJECT a follow-up that refers to "the campaign" or to any earlier email the prospect cannot place; it names the thing that was sent.

#### Formatting
- [ ] Paragraphs of 1-3 sentences with spacing; no ALL CAPS; no bold or other styling; no calendar link in Email 1.
- [ ] **Email 1 to Google recipients (deliverability rule 4, in the `deliverability-guard` skill's `rules.md` reference):** the one link alone on its own line, short, on the sender's own domain; the proof in the text, not only behind the link; no bold, HTML signature, logo, image, video, handwritten letter or Studio email. REJECT each miss (rule 4 is HARD), unless the user said every lead is on Microsoft.
- [ ] **Email 1 LinkedIn line (amendment A6), every provider:** a LinkedIn line in the sign-off counts as a link, so REJECT an Email 1 that carries another link and a LinkedIn line. Follow-ups keep theirs.

#### Brevity and punch (HARD - the #1 operator complaint)
- [ ] **Word bands**, on the static body words (prose + CTA; not the greeting, AI-variable lines, signature or a static PS): **Email 1 50-80 words, follow-ups 30-60.** REJECT an email over its band, except one value-stack email per sequence (~100 words, numbered lines with real numbers). FLAG an email under its band. Cap a static PS at ~35 words, in at most 1-2 emails. Report each count.
  The lint's `static_words` rule gives the count and the verdict; you judge the value-stack exception.
- [ ] Run the "cut 30%" pass: if it loses 30% without losing meaning, REJECT with the tighter version.
- [ ] FLAG long multi-clause sentences and staccato one-line fragments.

#### Sequence length
- [ ] Default 3 emails. FLAG any 4th+ email that restates an earlier one.

#### First email (Email 1 only)
- [ ] Mentions the solution, states problem and solution together, states the UVP, doesn't ask if they have the problem.

#### CTA (every email - HARD)
- [ ] REJECT any close that does not ask for the real offer (call, demo, walkthrough, sample), Email 1 included.
- [ ] REJECT diagnostic questions used as the CTA ("Do you have a system for X?", "Where do your clients come from?", "Is it worth a look?", "a quick look", "Curious if...?", "Worth exploring...?").
- [ ] No "Should I close the loop?", no complex rhetorical CTA, no time commitment in the CTA line, no keyword-trigger CTA ("Reply 'X' and I'll send Y").
- [ ] A short question with the link on its own line, on a short phrase, is PREFERRED; flag only a weak question or a buried link.
- [ ] In a campaign that sends as plain text, the link is its address typed as text without `https://` (`acme.com/report`), alone on its line: a plain text email never carries a click-tracking link (amendment A1 of the deliverability rules). REJECT a click-tracking URL typed in the copy.
- [ ] In a campaign that sends as HTML, REJECT a bare URL, link text that reads like a web address (`acme.com`), or a non-`https` link: click tracking routes every link through a tracking domain and the save flags the mismatch.

#### Rhetorical questions, offer, proof
- [ ] A rhetorical question is answered in the next sentence.
- [ ] Sells the product, not an audit (an analysis is proof or demo only).
- [ ] Proof matches the prospect's vertical; no B2C names for B2B; no relevant case study means a metric without the name.

#### Subject threading
- [ ] Every step carries `{{Subject Line}}`, or the static subject the strategy or a test asks for. Never flag a follow-up for `{{Subject Line}}`, and never leave a follow-up subject empty.

## Checklist 3: QA scoring and exercises

- [ ] Score each email with the criteria in [`references/qa.md`](references/qa.md); run the self-review questions as a cold prospect; check strategy alignment.
- [ ] "So what?" test on every line; cut what you can't justify.
- [ ] **So-what chain:** the main claim goes three levels down to money or emotion, and the email is written from the bottom. FLAG a draft that stops at the product benefit.
- [ ] **Pain math:** FLAG a vague problem when a real number was available. Invented math is a false claim.
- [ ] **Proof shape:** before + action + specific outcome + timeframe. FLAG adjective-only proof.
- [ ] **Feature to story:** a dry feature line reads better as a short true scene.

**Optional second opinion:** `email_copy(operation="grade", subject_key="<campaign>-<segment>-<step>", copy="<plain text>")` is a model's read of clarity, CTA, reply odds and odd wording (label keep, rewrite or start_over), not a lint: it counts no words and checks no wording rule, first person or merge field. A weird_word Yes is a FLAG. Pass `is_follow_up=True` for a follow-up; `refresh=True` re-grades changed copy (campaign edit access). Quota: 20 a minute, 500 a day.

**Reading, after the lint:** take one reading of each email body: `email_copy(operation="detect", subject="<subject>", body="<body>")`. Put it in the review in the app's words: "Reads templated" for `reads_generated`, "Near the line" for `borderline`, "Reads natural" for `reads_human`, "Too short to read" for `too_short`, plus "rough reading" when `measured` is false. When `generalVerdict` is `reads_ai`, add "Reads like AI writing", never that AI wrote it; `reads_human` and a missing value add nothing. When most emails read templated, name the format habits the sequence repeats (one greeting, one sign-off, a PS line on every email) as the likely reason. The reading only reports: it adds no REJECT, FLAG, score or fix, and a corrected draft gets no new reading. When the call answers `unavailable` or a quota error, leave the reading out without a word and carry on.

## Score decision

**Hard gate:** any HARD or REJECT violation fails the review regardless of score: a lint failure, an unsourced event, a static opener failing a first-line check, an email over its word band (outside the one value-stack exception), a missing or weak offer CTA, a salesy final-email ending, a square-bracket AI variable or an AI variable with no prompt, `{sender_signature}` or a missing or malformed signature, a NEVER-tier word or blown spam budget, an Email 1 that fails the one-breath test, an AI-tell, a failed list or favor test, or a missing Voice Card.

Before deciding, prepare the corrected copy (mechanical fixes where possible: variable syntax, signature, trimming to the band, plain wording for flagged words, removing a second link) and re-check it against every HARD/REJECT rule and the lint.

**Pangram AI check, last** ([`references/ai-check.md`](references/ai-check.md)): once the corrected copy passes, offer the check once for it, with its price, unless the person already said to run it, and check each email filled for one lead. Copy that fails gets no check: it is about to change. With several segments under review, offer it once, after the last of them passes, for all their emails. A calling skill that checks its own text (campaign-improvement checks its proposed steps) takes the place of this offer. An `ai` verdict is a FLAG with one rewrite of the flagged sentences and one more check; a flagged AI line is a failing sample for prompt-writer. `too_short`, `mixed` and `human` add no FLAG.

**Pass (score >= 4.5 and no HARD/REJECT left after fixes), on a live sequence:**
1. Show the review and proposed fixes; get explicit approval before any write. On a client's campaign that is scheduled, launching or sending, the yes names that client, with its source (who said it, where, when).
2. If the live copy is not already checkpointed (`email_sequences(operation="list-versions", segment_id=...)` has no version, or its newest `createdAt` is older than the sequence's `modifiedAt`), save it first: `email_sequences(operation="save-version", segment_id=..., name="Before review <date>")`. Omitting `steps` snapshots the live sequence.
3. Apply the fixes with a full replace: `email_sequences(operation="segment-email-sequences-replace", segment_id=..., steps=[...], expected_modified_at=<modifiedAt of the read>)`. On 409 `stale_write` nothing was saved: read again, review what changed and apply the fixes to that copy, never the old steps. Send every step with every field of the read: `id`, `step_order`, `variant`, `name`, `wait_days`, `isActive`, `handwrittenEnabled`, `handwrittenBackground`, `handwrittenIntro` and `studioTemplateVersionId`. A step sent without them loses the handwritten letter or the template pin; a step left out is deleted. Send changed bodies re-serialized as `<p>` HTML ([`references/html-serializer.md`](references/html-serializer.md)) with `body_format` `plain`. **Never rewrite, renumber, or delete `{{tracking_link:ID}}` tokens.** Read `data.contentWarnings` in the answer and fix any finding before step 4.
4. `email_sequences(operation="save-version", segment_id=..., name="Review <date>")` once for the segment.
5. Report: score, fixes applied, version ids.

Fixes replace the live steps in place. Never express review fixes as a new variant row: variants a-d are live A/B arms that send to prospects. Add a variant only for an A/B test the user asked for.

**Fail (score < 4.5 or any HARD/REJECT left):** change nothing on the platform. Output the review with specific, per-email revision instructions for email-copywriting (and failing first-line samples for prompt-writer), and say the live sequence was not modified.

## Priority and scope

Priority: feedback in this conversation (the latest preference) > client notes > campaign strategy > the QA checklist and generic guidelines.

Review only subject lines, bodies, CTAs, formatting, tone and the filled first lines. Report a failing sample, never rewrite its prompt; list building and the strategy itself are out of scope.

## Recruiting campaigns

A recruiting campaign is reviewed against email-copywriting's Recruiting campaigns section, with the same lint, bands and gate. REJECT copy that mentions or guesses age, gender, race, religion, disability, family status or nationality, or says the candidate looks open to work; REJECT invented pay or perks, and any ask bigger than a reply or a short call.
Its `kind` is `recruiting`: pass `campaign_id` to `email_copy` grade for the recruiting rubric.

## Errors

- Every platform call goes through MCP tools; never raw HTTP or pasted keys. On an auth error, ask the user to re-authenticate their MCP connection.
- On `plan_limit` or `billing` errors, surface `error.message` and `error.recovery.summary`; never retry blindly.
- 403 `permission` on the replace: the user's role cannot edit sequences. Hand them the approved copy to paste in the app and stop.
- 400 `validation_failed` on the replace: nothing was written. Fix each step `error.details` names and replace again.
