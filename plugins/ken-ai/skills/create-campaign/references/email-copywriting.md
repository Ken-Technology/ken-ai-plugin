# How to write copy

Write the cold email sequence for one campaign segment: 2-6 steps (default 3), following the segment's angle, each step's purpose and its wait days. The copy must pass the lint contract below and the email-review checklist. In a conversation, draft in chat, get approval, then push it as the segment's live sequence. When a caller hands you the plan and segment and saves the result itself, write the copy and return it.

Never send, test-send, launch, pause, resume, delete, restore or revert on your own: each runs only when the user asks for that exact action. A person approves every send and launch.

## Where this fits

Stage 5 of the `create-campaign` skill, run once per segment, Default included: after **campaign-strategy** (the blueprint and AI-variable names), before **email-review** and knowledge-setup's `prompt-writer` playbook (the AI-variable prompts). On an email-review fail, change nothing on the platform and rewrite with the review's instructions.

## Inputs

- **Workspace:** `data.workspaceId` of `analytics_campaign(operation="status", campaign_id=...)`, or `workspace(operation="list")` (ask when the user sees more than one).
- **Segment:** name, angle, step purposes and wait days, from the plan or strategy. Resolve ids with `segments(operation="list", campaign_id=...)`.
- **Offer, ICP, proof, voice:** `knowledge(operation="context", purpose="write cold email copy for <segment>")` returns the company files, instructions and writing style in its `stable` part; the `Company overview` file there says what the company does. When that file is not there, or the call is refused or answers 404 (Knowledge is off), read `companyContext` from `workspace(operation="get", workspace_id=...)` instead. Add any research the caller provides. Every claim must be checkable against it.
- **Strategy and Voice Card:** with Knowledge on, the campaign's notes file: `knowledge(operation="list", tag="campaign-<campaign id>")`, then `knowledge(operation="get", file_id=...)`, sections `## Strategy - <segment name>` and `## ICP Voice Card - <segment name>`. Without it, they are in this conversation. Older workspaces may hold research or notes as workspace files, which Knowledge view access can read with `files(operation="list")` and `files(operation="content", file_id=...)`: never write notes there.
- **AI-variable names:** if the segment already has personalization prompts, use their names exactly: `prompts(operation="list", campaign_id=..., segment_id=..., flow="personalization")`. Otherwise use the strategy's AI-variable list.
- **Priority:** feedback in this conversation > client notes > campaign strategy > the generic rules below.

## Lint contract (HARD - code checks every email)

Every email must pass this list before it is saved; fix a failing email first. email-review uses the same list as its checklist.

1. **Lead variables are single-brace `{name}` and must be one of these 38:**
   `firstName, lastName, fullName, name, company, companyName, companyDomain, title, role, location, city, state, country, headline, industry, linkedInUrl, linkedinUrl, profileUrl, website, email, summary, lastJobTitle, lastJobDescription, employmentType, employmentLocation, skills, education, companyLinkedInUrl, companyEmployeeCount, companyEmployeeCountRange, companySpecialities, companyLocation, companyDescription, companyCrunchbaseUrl, companyTechnologies, sender_signature, sender_first_name, sender_last_name`
   Anything else in single braces (`{first_name}`, `{company_name}`, `{job_title}`) fails. In copy, stick to `{firstName}`, `{lastName}`, `{company}`, `{companyDomain}` and `{title}`:
   several listed names, including the aliases (`{name}`, `{companyName}`, `{role}`, ...), fail the lint and the platform save, and others often render blank at send. Details: [`references/lead-variables.md`](references/lead-variables.md).
2. **Spintax is `{spin:a|b}`, and only that.** 2 to 20 options split by `|`, every brace closed, no nesting; an option may hold a lead variable or an AI variable. Use it only when the user wants wording to vary between leads, and keep options to a few words: the lint counts every option's words toward the word bands. Where the workspace's `spintax_send` is off (the default is on), launch refuses with `spintax_send_disabled`, so remove it. A bare `{a|b}` is not spintax: the sequence save reads it as a lead variable with a fallback and rejects it. The only legitimate `{x|y}` outside a spin block is a listed lead variable with a short plain fallback, such as `{firstName|there}`.
3. **No em-dashes** (and no en-dashes) anywhere in subject or body. Use the simple keyboard dash `-`.
4. **Subject is 1-60 characters** on every step, follow-ups included.
5. **Body is 40-180 words**, counted on the whole body (greeting through signature and PS). The word bands below (Email 1 50-80 static words, follow-ups 30-60) are stricter at the top; at the bottom, count the whole body: the greeting and the two-line signature add about 7 words, so a close under about 34 static words with no PS fails.
6. **At most 1 link per email**, counting raw URLs, markdown links, an address typed as text (count that one yourself: the lint does not) and the signature company link.
7. **No unresolved placeholders:** no square-bracket stand-ins (`[Company]`, `[Name]`, `[First Line]`), no `TODO` / `TBD`, and no double-brace token other than a declared `{{Title Case}}` AI variable or an existing `{{tracking_link:ID}}` in a live body. Never hand-write a new tracking token: the push inserts it.

## Variables

- **Lead variables** are single-brace `{camelCase}` names from the list above.
- **AI variables** are double-brace Title Case names (max 30 characters), exactly as declared: `{{Subject Line}}`, `{{First Line}}`, `{{PS Line}}`, `{{Final PS Line}}`. No square brackets, no lowercase or snake_case spellings, no alternate spellings (`{{Subject line}}`).
- **Links** depend on how the campaign sends. Unless the user says the leads are all on Microsoft, some or all of them get plain text, and a plain text email never carries a click-tracking link (rule 3 and amendment A1 of the deliverability rules, in the `deliverability-guard` skill's `rules.md` reference). There, type the address as text, without `https://`, starting at the host as written (`www.linkedin.com/in/jane-doe/`, `acme.com/pilot`): the real destination, never a click host, short, alone on its own line. Keep to one yourself: the lint and the save do not count an address typed without `https://` as a link. The email counts no clicks. When configuration leaves Send as plain text off, rewrite each address as a markdown link before the sequence is saved again (`campaign-configuration` Step 2a).
- In a campaign that sends as HTML (every lead on Microsoft), a link is a markdown link on a few plain words, `https` only (`[Acme](https://acme.com)`, `[grab a spot](https://acme.com/pilot)`), never a bare URL and never link text that reads like a web address: click tracking sends it through a tracking domain, and the save flags a visible host that does not match.
- **One AI variable = one value per LEAD, not per email.** Each prompt writes one value per lead; the same token in Emails 1-3 sends the identical sentence three times. An email that needs its own opener gets its own name (`{{First Line}}`, `{{Bump First Line}}`, `{{Nudge First Line}}`). Reuse is intentional only for `{{Subject Line}}` on every step.
- **Default AI-variable layout:** Email 1 carries `{{First Line}}` and `{{PS Line}}`; the last email may carry `{{Final PS Line}}`; middle emails carry no AI-variable lines unless the strategy asks. Never an opener and a PS on every email: over-personalization is the top operator complaint.
- **Every AI variable in the copy needs a matching prompt** on the platform, `{{Subject Line}}` included (knowledge-setup's `prompt-writer` playbook writes them, one per variable).

## Execution tasks

### Task 1: Load context
- [ ] The inputs above
- [ ] Read [`references/gold-standard.md`](references/gold-standard.md) - the 9/10 bar, exemplar campaigns and 12 patterns
- [ ] Skim [`references/spam-words.md`](references/spam-words.md), [`references/sound-human.md`](references/sound-human.md) and [`references/copy-craft.md`](references/copy-craft.md)
- [ ] While drafting: [`references/email-copywriting-tactics.md`](references/email-copywriting-tactics.md) (hooks, body, CTAs, signatures, PS lines) and [`references/copywriting-guide.md`](references/copywriting-guide.md) (funnel types with word ranges and tone)

- [ ] When the user or the strategy names a copy style (all lowercase, iPhone, two-liner, questions and answers, TL;DR, receipts, voice note, offer in the PS, formal letter): [`references/copy-styles.md`](references/copy-styles.md)

### Task 2: Check for A/B tests
- [ ] Look for `### Sequence Tests` in the segment's strategy (`## Strategy - <segment name>`): which emails get variants and what varies. When the caller asks for one body per step, write no variants.

### Task 3: Draft
- [ ] Write the offer as ONE plain sentence (deliverable + who + what they get): the spine of Email 1. If you can't write it, go back to the research.
- [ ] Write the 6-line ICP Voice Card ([`references/sound-human.md`](references/sound-human.md))
- [ ] Draft the sequence in the Voice Card's language, following the blueprint; insert AI variables where specified
- [ ] Run the list test + favor test on every email; reject your own draft if it reads like a marketing email
- [ ] Run the so-what chain on the main claim and quantify the pain with real numbers when you have them ([`references/copy-craft.md`](references/copy-craft.md))
- [ ] Go line by line (**Start with them**, below)
- [ ] Run the compression test, the spam-word budget count, the AI-tell scan, the event-claim check, then the lint contract on every email

### Task 4: Approval (conversation only)
- [ ] Show the full sequence in chat, each email with its static word count; revise until the user explicitly approves. No platform write before approval.

### Task 5: Push (after approval) - see Push below

## Principles

### The one-on-one favor mindset (read first)
Write each email as a note to one person, sent because you found something that helps them.
- **Do them a favor, don't ask for one.** Show up with the thing; don't ask for their time.
- A marketing email talks about the sender ("we do X"). A one-on-one note talks about the reader: their situation, what they get, what happens next. If most sentences start with "we", rewrite.
- **The list test:** if the email could go to 500 people unchanged and read the same, it's a marketing email.

### What matters
- **What you say** matters more than how you say it: the ICP, the value prop or pain, the offer and the CTA. Don't fixate on wording.
- Write like you talk, like an excited teammate explaining a cool idea to a smart, skeptical friend. No sales patterns.
- Long interesting > short interesting > short boring > long boring.
- Write for the 90% reader: one idea and one CTA per email, easy to act on.

## Critical copy rules

### The 9/10 standard (read first)
The default AI draft is a 6-7/10. Compression closes the gap, not polish: **lay out the best value proposition and use case in as few words as possible.**
- **The offer fits in one breath** ("We'll send 3,000 personalized emails to your ideal clients on us").
- **Concrete nouns and numbers do the selling.** Adjectives must carry information ("qualified", "personalized"); zero hype.
- **Mechanism in verbs:** "We write the copy, build the list, handle everything", never "end-to-end done-for-you solution".
- **Compression test:** could the prospect repeat the offer to a colleague after one skim? Delete each sentence; if nothing breaks, it was dead weight.
- **Show, don't claim.** Risk reversal is a specific consequence, not the word "guarantee". Scarcity is a plain true reason, not "limited spots".

### Transitions (CRITICAL)
- When an email opens with `{{First Line}}`, the first static sentence **must continue that thought**. Jumping from a personalized line to a generic statement ("Scaling a SaaS company...") reads like two emails stitched together.
- Design the `{{First Line}}` prompt to end on a bridge the static body completes.
- **A follow-up that refers to an earlier email names what was sent** ("the outbound doc I put together for Acme", "the 3 emails I drafted for your RevOps list"), never "the campaign" or "my last email": prospects answer "what campaign?".

### Greetings (every email)
- Every email, follow-ups included, opens with a greeting and an empty line. Email 1: `Hey {firstName},`. Follow-ups: `Hey {firstName},` or the bare `{firstName},`.

### Spam words and false claims (budgeted - HARD)
Full tiers, structural triggers and safe alternatives: [`references/spam-words.md`](references/spam-words.md). Apply while drafting.
- **NEVER tier = zero:** "free", "credit card", phishing vocabulary, fake `Re:`/`Fwd:`, the scam cluster (winner, no obligation, risk-free, 100% guaranteed...).
- **HIGH tier = aim for zero** (guarantee, discount, limited time, act now, click here...): one spends the email's whole budget.
- **MEDIUM tier = max 1-2 per email** (cost, price, offer, deal, opportunity, ROI...); never two from one cluster in a sentence.
- **Subjects: zero spam words, no `$` / `%` / stacked numbers.**
- **Never make an offer claim that is not true.** No "no card needed" when a card is required; no implied unlimited trial. Never invent a price, a time, an offer, a case study or a metric: each one comes from the client's own material (company context, research, notes), or it stays out.

### Copy style (only when the user or the strategy names one)
[`references/copy-styles.md`](references/copy-styles.md) has the rules and an example for each style. A style replaces the word bands, the 40-word floor, the greeting, the signature block, the PS (where, and on how many emails), contractions, the paragraph rules, the limit on imperfections and the first line's form with its own. Every other rule here holds in every style, and so do exact names, numbers and links. Write the per-lead lines in the style too. Never pick a style by yourself: without one, write the usual style.

### Voice: the ICP's language (MANDATORY)
- Write a **6-line ICP Voice Card** before drafting: who reads it, 5-8 terms they use daily, 3-5 outsider phrases, peer formality, sender persona, the proof they believe. A founder voice profile in client notes overrides the generic persona.
- Re-voice per segment: if two segments differ only by an industry-noun swap, the card wasn't used.

### Sound human (HARD)
Lexicon, structures and techniques: [`references/sound-human.md`](references/sound-human.md).
- **Zero AI-tell vocabulary** (delve, leverage, streamline, seamless, robust, unlock, elevate, journey, landscape, game-changer, tailored solution...) and **zero dead phrases** ("I hope this email finds you well", "I came across", "I couldn't help but notice", "As a [title], you know...", "Let's dive in").
- **No AI-tell structures:** "It's not just X, it's Y", tidy triads, same-length sentences, "serves as"/"boasts", hedge chains.
- **Do the human things:** contractions, jagged rhythm, plain first-person verbs, one personality flourish per email max, the read-aloud test.
- **Imperfection is allowed:** 1-2 small deliberate ones per sequence (a lowercase start, "btw") - never in names, companies, links, numbers or claims.

### Start with them
Rewrite any sentence that cannot start with them, their team, their initiative, or a specific observation. "I wanted to", "I think" and "I was reaching out" are autobiography: rewrite them into an observation about the reader. The offer line may start with "I" or "we" once, when it names what you will do for them.

### Brevity and punch (HARD - the #1 recurring failure)
- **The first draft is always too long.** Run a mandatory "cut 30%" pass, cutting harder than feels natural, then count. AI variables add 1-2 sentences per lead on top, so the rendered email is longer than what you count.
- **Word bands** (static body = prose + CTA; not the greeting, AI-variable lines, or signature): **Email 1 50-80 words** (gold standard ~72); **follow-ups 30-60 words**.
- **Value-stack exception:** ONE email per sequence may reach ~100 words if the overage is a numbered stack where every line carries a real number. No other email goes past its band.
- A static PS is excluded from the count but capped at ~35 words, in at most 1-2 emails.
- **Punchy, not staccato:** full thoughts grouped into one or two short paragraphs plus the CTA, never one-sentence-per-line fragments, which read jittery and AI-generated.

### Event claims (HARD)
- Static copy never names an event about the prospect (raised a round, hiring, a new role, a launch, an acquisition) unless the segment's filters source that event for every lead. Otherwise the event belongs in an AI variable that checks it per lead.
- **A funding round is not a buying event.** Write to the plan the money pays for (the hires, the market, the launch), never "congrats on the raise".

### Signature (sender variables - HARD)
- Every email signs off with a two-line block using sender variables, never a hard-coded name:
  ```
  Best,
  {sender_first_name} {sender_last_name} - [Client Company](https://client-site.example)
  ```
  Signoff by reader: `Best regards,` for enterprise, finance and legal; `Best,` or `Cheers,` for SaaS and technical buyers; `Cheers,` for startups and creative teams (`Regards,` also works). The company name and URL are literal client values from context; the sender variables resolve to the sending mailbox at launch.
- **No title unless it is stated:** a campaign sends from many people's inboxes, so the signature names no job title. Put one before the company (`- <their title> at [Client Company](...)`) only when the plan, the sender's own profile or approved company context states it for the person who sends. A title the context gives someone else, the founder included, is not the sender's. In copy for one named person who sends it all, use that person's own stated title.
- `{sender_signature}` is deprecated: never write it in new copy.
- **Company name as a link (default):** link the client company to its root domain (deep link when it fits better). That link is the email's one link, so write the name plain in an email whose CTA needs a link. In a campaign that sends as plain text, write the name plain and, when this is the email's one link, its address as text on the next line (`client-site.example`).
- Placement: after the CTA. A PS variable goes on its own line after the signature. No taglines, phone numbers, proof lines, or extra sender variables.
- **Handwritten steps:** the typed sign-off is part of the letter, and a letter takes no links (one fails the save): write the company name plain.

### Sequence length
Default to 3 emails. Go beyond 3 only when each extra email carries a distinct, worth-sending idea.

### Subject lines
- Put `{{Subject Line}}` on **every step**, follow-ups included: one value per lead threads the sequence.
- Static subjects only when the strategy specifies them or you test a static alternative: under 6 words, ideally 3-4.

### Language to avoid
- "Quick followup", "quick question", "touching base", "Quick insight:"
- "No worries if timing isn't right" or any apologetic language
- Sales cliches
- Keyword-trigger CTAs ("Reply 'X' and I'll send Y")
- **Final-email endings (HARD):** the last email never announces itself. Banned: "Last note from me", "Last email", "Just following up", "Following up", "Circling back", "Checking in", "Wanted to follow up", "Bumping this", "One last try". It earns its open with a real idea and closes on the offer CTA.

### Formatting
- Plain prose: short paragraphs (1-3 sentences) with spacing; no bold or other styling; never ALL CAPS.
- Bullets as simple dashes, numbered items typed as 1, 2, 3. No markdown except links.
- No calendar link in Email 1.

### First email
- State the problem, the solution and the UVP together. Don't ask if they have the problem.

### First email to Google recipients (deliverability rule 4, HARD)
Recipients on Google (Google Workspace or gmail.com) get plain text. Write every Email 1 this way unless the user says the campaign's leads are all on Microsoft (Microsoft 365 or outlook.com), who get the email as written:
- The one link is its address typed as text, alone on its own line, without `https://` and starting at the host as written: `acme.com/report`. A plain text email never carries a click-tracking link (amendment A1): the reader sees the real destination, never a click host, and the email counts no clicks.
- One link only, short, on the sender's own domain.
- The proof is in the text: one or two specific findings before the link, not only behind it.
- No bold, HTML signature, logo, image, video, handwritten letter or Studio email in Email 1: each forces the step back to HTML. A sender signature with a logo counts. Put that content on the page the link opens.

Every Email 1, whatever the provider: a LinkedIn line in the sign-off counts as a link (amendment A6), so an Email 1 with another link carries no LinkedIn line. Follow-ups keep theirs, and the unsubscribe line does not count.

### Pain point testing
- The first pain you reach for is rarely the winner. Propose several candidates and test them as Email 1 variants; note which pain each variant leads with.

### CTA requirements (HARD)
- **Every email's CTA asks for the actual offer**, including Email 1, which carries the strongest version.
- **Diagnostic questions are not CTAs:** "Do you have a system for X?", "Where do your clients come from?", "Is it worth a look?", "a quick look", "Curious if...?", "Worth exploring...?".
- Direct and specific: "Want me to walk you through how it works?", "Open to a quick walkthrough?". For SaaS calls, a "strategy call".
- Yes/no or either/or only. No time commitments ("15 min") in the CTA line; when the length matters, say it in the body before the CTA. Never "Should I close the loop?"; use "Reply if you'd like me to stop emailing".
- Preferred pattern: a short question with the link on its own line, on a short phrase ("Do you want to apply?" then `[Apply here](https://...)`). That link is the email's one link. In an email sent as plain text, that line is the address typed as text (`acme.com/apply`).

### Rhetorical questions
Answer a rhetorical question in the very next sentence.

### Offer strategy (mid-market)
Sell the product, not audits or "friction analysis". An analysis can be proof or a demo, never the primary offer.

### Case study relevance
Match proof to the prospect's vertical (no consumer brands for B2B SaaS). If no relevant case study exists, use a metric without the company name.

## Variants and step names

- Each email has a short descriptive title; it becomes the step `name`: `Offer`, `Bump`, `Case Study`, `Final Nudge` - never `Step 1`.
- Variant labels: `Variant A (With PS)`, `Variant B (No PS)` - always the word `Variant`, never `Version`. Step name = `{title}` or `{title} - {variant desc}`, **25 characters max** (`Offer - With PS`, `Bump - Short`).
- Variants A-D are the step's `variant` `a`-`d` and share one `step_order`.
- Every variant is a prospect-facing arm that sends, so write variants only when the strategy defines a test. Test the offer variable (metric, angle, guarantee, pain), not wording. Variants are fine on follow-ups too; unaffected emails stay single-variant. Add short test notes: metric, hypothesis, difference.
- A copy style test is the one exception: it tests only how the email looks, on every email (Copy style tests in [`references/sequence-tests-guide.md`](references/sequence-tests-guide.md)).
- Chat draft layout: `## Email N: {title}`, `### Variant A (desc)` when testing, then `**Subject**:`, body, signature, optional PS.

## Push (after approval)

Platform writes go through MCP tools only. Never hand-rolled HTTP or pasted keys.

**(a) Tracking links.** For each unique markdown link URL in the approved copy (including the signature company link), look in `tracking_links(operation="tracking-links-list", campaign_id=...)` and reuse a link whose name starts with `{segment-slug} url_` and points to the same destination; otherwise create one:
`tracking_links(operation="tracking-links-create", campaign_id=..., name="{segment-slug} url_{n}", domain_name="<full destination URL>", text_value="<link text>")`.
Slug: lowercase segment name, non-alphanumerics to `-`; the Default segment is `default`. Never share links across segments; the name prefix is the segment scope. An address typed as text gets no tracking link: it stays text.

**(b) Serialize.** Convert each body to the stored HTML per [`references/html-serializer.md`](references/html-serializer.md) (also the step shape and how to read a stored body back): each tracked URL becomes `<a href="{{tracking_link:<id>}}">link text</a>`; `{leadVars}` and `{{AI Vars}}` stay verbatim; `body_format` `plain`.

**(c) Read, then replace.** `email_sequences(operation="segment-email-sequences-get", segment_id=...)` returns the live sequence with its `modifiedAt`; its steps carry `id`, `stepOrder`, `variant`, `name`, `subject`, `body`, `bodyFormat`, `waitDays`, `isActive`, `handwrittenEnabled`, `handwrittenBackground`, `handwrittenIntro`. Then write the whole sequence:
`email_sequences(operation="segment-email-sequences-replace", segment_id=..., steps=[...], expected_modified_at=<modifiedAt of the read>)`
- `expected_modified_at` names the copy you read. Leave it out only when the read says there is no email sequence yet. On 409 `stale_write` someone changed the emails after your read and nothing was saved: read again, make the change on that copy, and show the user the new before and after when the text they approved a change to is different now. Never send the old steps again.
- Replace creates the sequence when none exists. It is a full replace: send every step; keep `id` on steps you keep; a step without `id` is created; a step you leave out is deleted.
- Each new step: `step_order`, `variant` (`a` unless the step is tested), `name` (25 chars max), `subject`, `body` (the serialized HTML), `wait_days`, `is_active: true`. Email 1 `wait_days: 0`, except on a campaign that goes LinkedIn first, where email is only for people LinkedIn did not reach (the recruiting default): there Email 1 `wait_days: 3`, the days they have to answer the last LinkedIn message. A number the user gave for Email 1, 0 included, wins over both, and a saved Email 1 keeps its `waitDays` unless the user asks for another. Each follow-up's `wait_days` is the days before it sends.
- Each existing step carries `isActive`, `handwrittenEnabled`, `handwrittenBackground` and `handwrittenIntro` from the read, with the values you read (and `studioTemplateVersionId` when it has one): a paused variant stays paused, and a step sent without them loses the handwritten letter or the Studio template. Field rules: [`references/html-serializer.md`](references/html-serializer.md) (Step shape).
- Report any `contentWarnings` in the response. On a 400 `Unsupported lead variables`, fix the named tokens with [`references/lead-variables.md`](references/lead-variables.md) and replace again.

**(d) Checkpoint.** After the replace, save one version per segment: `email_sequences(operation="save-version", segment_id=..., name="<short label>")` (omit `steps` to snapshot the live sequence). Improved copy always **replaces** the live step bodies: never carry it as new variant rows, which are live A/B arms that send. Restore an older version with `email_sequences(operation="restore-version", segment_id=..., version_id=...)` only when the user asks (`email_sequences(operation="list-versions", segment_id=...)` lists them).

**(e) Notes.** With Knowledge on, write the Voice Card under `## ICP Voice Card - <segment name>` in the campaign's notes file (`Campaign plan - <campaign name>`, found with `knowledge(operation="list", tag="campaign-<campaign id>")`): read it with `knowledge(operation="get", file_id=...)`, then `knowledge(operation="update", file_id=..., base_version=<version from the read>, section={"heading": "ICP Voice Card - <segment name>", "body": <the card>})`, which changes that one section and leaves the plan and the other segments' sections as they are. On `version_conflict`, read again and redo the edit. Without Knowledge, show the card in your reply and say plainly it is not saved in the workspace; email-review reads it from the conversation.

**(f) Confirm.** Report campaign id, segment id, step count, tracking link ids, the version saved, and that the sequence is ready for email-review.

## Edit mode

When asked to improve an existing sequence (`mode: "edit"`, analytics or feedback):
1. On a client's campaign that is already sending, a sequence change needs a yes that names that client, with its source (who said it, where, when). Without it, draft the change and stop there.
2. Read the live sequence with `segment-email-sequences-get`; de-serialize bodies to text ([`references/html-serializer.md`](references/html-serializer.md)), keeping `{...}`, `{{...}}` and `{{tracking_link:ID}}` tokens intact.
3. Change only the scope asked (one subject, one body, all subjects, all CTAs, tone, full rewrite). Keep AI-variable names, `waitDays`, `stepOrder`, `variant` and existing tracking tokens unless the instruction changes them.
4. Show a before/after diff with a one-line rationale per change and wait for approval.
5. Re-serialize changed bodies (new links only for new URLs), then `segment-email-sequences-replace` with the full step list (every `id`, plus `isActive` and the handwritten fields carried over from the read) and the read's `modifiedAt` as `expected_modified_at`, as in Push (c), and save one version as in Push (d). With Knowledge on, add a dated line to `## Improvement log` in the campaign's notes file: what changed and why.
- Analytics context: use the `sequence_stats`, `weak_spots` and `sibling_comparison` fields of the caller's improvement context, judged on replies and positive replies (never opens). Check reply classification before blaming the copy. Feedback context: match the fix to the complaint ("too pushy" means softer).

## Recruiting campaigns

A campaign with `kind` `recruiting` writes to candidates about one role: `roles(operation="get", role_id=<role id>)` with the workspace's `recruiting` feature on, otherwise take the role from the user.
Load `load_skill("candidate-outreach")` before you write: it holds what to say to candidates, how long, the follow-ups and the evidence. This section holds what the save checks.
The lint contract, the variables and the principles above all hold, with these changes:

- You write as a recruiter to one person about one job. Open with why people like them fit (the segment's angle) and say the role in plain words: title, company, place and remote policy, and the pay range when the role gives one. Never invent pay, perks or a team size.
- The ask is small: a reply, or a short call. Never a demo, a trial or pricing. The call's length goes in the body, never in the CTA line, as for any campaign.
- Never mention or guess age, gender, race, religion, disability, family status or nationality, and never say they look open to work or unhappy where they are.
- Name an event about the candidate (a promotion, a new job) only when the segment sources it, like any event claim.
- LinkedIn goes first, email second, unless the plan names one channel. The candidate gets a connection request with a note, then a message once they connect, and email only when LinkedIn did not reach them. Someone who does not connect gets no InMail, unless the sequence has a message step for people who did not connect. Every email must read well to someone who never saw the LinkedIn messages: never write "as I said on LinkedIn".
- An email-only plan writes the emails and no LinkedIn texts or steps, and turns LinkedIn off (`is_enabled=false`); a LinkedIn-only plan leaves both start rules at `at_start` and adds `channel_policy="linkedin_only"`.
- LinkedIn texts: the note has no link and stays well under 200 characters with the names filled in, about 150 as written. A LinkedIn account without Premium takes 200, `{firstName}` and `{companyName}` can make the note longer once filled, and a filled note over its account's limit goes out cut, or without the note. Write up to 275 characters only when you know every LinkedIn account sending for the campaign has Premium: the save also takes 275 for an account whose Premium was never checked. The message is at most 1,900 characters; the InMail subject is 1 to 200 characters. Use only `{firstName}`, `{lastName}` and `{companyName}`, each with an optional fallback such as `{firstName|there}`.
- The message may hold one AI line about the candidate's own work, always with a fallback that is true for everyone in the segment: `{{Why You|You have built payment systems}}`. The note and the InMail subject take none.
- Save each segment's LinkedIn steps with `linkedin(operation="segment-linkedin-sequences-replace", segment_id=<segment id>, steps=[...])`: step 1 is a `connection_request` with the note (`note_mode` `template`), step 2 a `message` three days later with the InMail subject. Then put the campaign on LinkedIn first with `campaign_senders(operation="replace-linkedin-settings", campaign_id=<campaign id>, is_enabled=true, linkedin_start_rule="at_start", email_start_rule="after_linkedin_no_response", not_accepted_after_days=14, is_withdraw_enabled=true, stop_linkedin_on_email_reply=true, stop_email_on_linkedin_reply=true, stop_sequence_for_company_on_reply=false)`. With email on, each new segment's Email 1 waits `wait_days: 3` for a LinkedIn reply, as Push (c) says. Both need Campaigns edit access, which owners, admins and editors have by default. With these steps and settings, a request not accepted in 14 days is withdrawn and LinkedIn ends there. To send those people an InMail, give step 2 `condition_type` `accepted` and add step 3, a `message` with `condition_type` `not_accepted` and the InMail subject. It uses an InMail credit of a Recruiter or Sales Navigator account. With email on, those people get the emails as well, and these do not wait for the InMail.

## Errors

- Auth error: ask the user to re-authenticate their MCP connection, then retry.
- `plan_limit` or `billing`: surface `error.message` and `error.recovery.summary`; never retry blindly.
- 403 `permission` on the replace: the user's role cannot edit sequences. Hand them the approved copy to paste in the app and stop.
- 400 `validation_failed` on the replace: nothing was written. Fix each step `error.details` names and replace again.
- A 404 from `knowledge` or `roles`: the feature is off for this caller. Keep the notes in the conversation (or take the role from the user); never retry it as "not found".
