# How to write companyContext

Every AI personalization flow for this workspace reads this text to know *who
it is writing as* and *who it is writing to*, across ALL current and future
campaigns. Write it campaign-agnostic: general enough for any ICP or angle
tested later.

When Knowledge is on, read the linked `Company overview` (the file whose
`systemKey` is `company_overview`) before you ask for approval, and show its
text beside the draft: this save replaces it.

After the user approves the draft, save it with the workspace id from Step 1 of
setup-workspace:

```
workspace(
  operation="update",
  workspace_id=<client_id from Step 1>,
  company_context=<approved draft>
)
```

The same confirmed write can carry a changed `name`, `website` or
`linkedin_company_url`, nothing else.

## Structure (use these exact section headers in the output)

**Company**
One sentence: what they do and for whom. Plain-English, no buzzwords.

**What we do**
2-3 sentences on the product or service: how it actually works, the mechanism,
the delivery model (SaaS, agency, marketplace, etc.). Be specific about the
"how" - not "AI-powered platform" but "ingests X, runs Y, returns Z".

**Who we serve**
2-3 sentences describing the kinds of companies and roles that typically buy.
Keep it GENERAL - describe the archetype, not a filter. Say "mid-market B2B
SaaS companies with a sales team" not "50-500 employees, ARR > $5M, has SDRs".
Avoid numbers, exclusions, or disqualifiers - those belong in qualification and
segmentation prompts, not here. The AI should be able to use this context for
any segment we might target.

**Value prop & differentiation**
2-4 sentences on the core pains this solves and why the company wins vs.
alternatives (in-house, competitors, status quo). Lead with the pain in the
buyer's language, then the mechanism that resolves it. Include 1-2 genuine
differentiators (proprietary data, unique methodology, team background) the
sources support.

**Voice & tone**
2-3 sentences, prescriptive: "Write in [adjectives]. Use [style cues]. Sound
like [persona]." Derive this from how the company talks about itself on its
website, with 1-2 phrasing cues if the voice is distinctive (e.g., "Uses direct
second-person, avoids corporate hedging, occasional dry humor"). If the sources
don't establish a voice, write a conservative default ("Professional,
plain-English, no jargon") rather than guessing.

**Don'ts** (omit this section when there are none)
Bullet list. Include only compliance constraints ("no ROI claims - regulated industry"),
explicit aversions the user mentioned ("we hate the word 'leverage'"), or
factual guardrails ("never claim we integrate with Salesforce - we don't").

## Writing rules

- Extract from sources only (the website research and what the user says). A
  section with no source material gets shorter, never invented. Expand a short
  research summary with facts from the site, never with filler.
- No proof points, metrics, case studies, or customer names (those live in
  campaign strategy).
- No campaign-specific angles, offers, or CTAs, and no segmentation criteria,
  filters, or disqualifiers.
- First-person plural ("we do X"): the company's own voice.
- Target 400-700 tokens total. Under 300 words is probably too vague; over 600
  probably carries campaign specifics.

## After a successful save

Tell the user it is saved, show the saved text in the chat so they can review
it, and ask: "Want any edits to the voice and tone or anything else?"
