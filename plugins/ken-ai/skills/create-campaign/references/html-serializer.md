# HTML Serializer Reference

Read this before pushing any email sequence, and when reading a live one back. Copy you author is a `plain` step (`body_format` `plain`), but its body is stored as simple HTML: `<p>` paragraphs and `<a href="{{tracking_link:ID}}">` links. You convert the approved plain-text copy yourself; no tool does it for you. `body_format` `html` is for full HTML emails, needs the workspace's `html_steps` feature, and is never used for copy written here.

**Send as plain text.** A `plain` step still goes out with an HTML part, except to a lead who gets plain text: a Google recipient on a campaign with provider tracks, or everyone when the campaign's Send as plain text is on, which deliverability rule 3 asks for when the campaign has Google recipients and no provider tracks (`campaign-configuration` Step 2a). A plain text email never carries a click-tracking link (amendment A1 of the deliverability rules): each link shows its real address without `https://`. When the campaign's Send as plain text is on, copy types each address as text (`www.acme.com/report`), and it stays text: no `<a>`, no tracking link. When it is off, provider tracks included, write each link as a markdown link: leads who get HTML get the tracked link, and a Google lead sees its real address.

## Authoring vs stored form

- Lead variables (`{firstName}`, single-brace camelCase) and AI variables (`{{First Line}}`, double braces, Title Case) are written the same in the draft and in the stored body. Never use square brackets; the lint rejects `[First Line]` as an unresolved placeholder.
- In the draft, links are markdown links on plain words; in a plain text campaign, the address typed as text (`acme.com/report`).
- In the stored body, a tracked link is `<a href="{{tracking_link:ID}}">link text</a>`, where `ID` is the tracking link's numeric id. Never write a bare token or any other token spelling, and never hand-write a token in draft copy: the push inserts it.

## Conversion rules

| Authoring text | Stored HTML |
|----------------|-------------|
| Paragraph | `<p>text</p>` |
| Blank line between paragraphs | `<p><br /></p>` between blocks: `<p>A</p><p><br /></p><p>B</p>`. Keep every blank line in this form: with no separator the email is a wall of text, and bare `<p></p>` gaps can collapse after a sync |
| Single newline inside a paragraph | `<br />` |
| `**bold**` | `<strong>bold</strong>` (cold email should not need it) |
| `*italic*` | `<em>italic</em>` (same) |
| Numbered list | `<ol><li>item</li></ol>` (no inner `<p>`) |
| Dash list (`- item`) | `<p>- item one<br />- item two</p>`: dash paragraphs, not `<ul>`, for email-client compatibility |
| `[text](url)`, tracked | `<a href="{{tracking_link:ID}}">text</a>` |
| An address typed as text without `https://` | Unchanged text inside its `<p>`: no `<a>` and no tracking link |
| Raw URL (should not be in approved copy) | Turn it into a link on a short phrase first (`[see the setup](https://acme.com/setup)`), then serialize as above |
| Untracked link (fallback only) | `<a href="url">text</a>` on the same plain-word text |

- Keep `{...}`, `{{...}}` and `{{tracking_link:ID}}` tokens verbatim, and leave underscores inside identifiers alone.
- Links are full `https://` URLs only (an `http` link is blocked on cold outreach); `mailto` and `tel` are allowed but rarely belong in cold email. Allowed inline tags: `strong`, `em`, `del`, `a`. No underline, inline code, tables or task lists.

## Tracking links

Every markdown link in the approved copy (the signature company link included) gets a tracking link, scoped to one segment. An address typed as text gets none.

1. `tracking_links(operation="tracking-links-list", campaign_id=...)` lists existing links. Reuse one whose name starts with `{segment-slug} url_` and points to the same destination.
2. Otherwise create one: `tracking_links(operation="tracking-links-create", campaign_id=..., name="{segment-slug} url_{n}", domain_name="<full destination URL>", text_value="<link text>")`. `domain_name` takes the full URL, path included. `text_value` is the markdown link text: a few plain words, never a host or URL.
3. Record the mapping `url -> id` for the segment, then replace every link to that URL, in every email and variant, with the wrapped token.

Never share a tracking link across segments. Link text is a few plain words (the company name, "the 2-minute demo"), never a bare URL and never text that reads like a web address (`acme.com`): click tracking sends every link through a click-tracking host (rule 2 puts it on the sending domain's own host, `link.<sending domain>`), so the visible host would not match, and the save raises a `link_host_mismatch` finding.

Example (Email 1; tracking link 116 is `https://acme.com`):

```
Hey {firstName},

{{First Line}}

30+ clinics use this to cut no-shows in half. Most saw it inside the first month, without changing their booking system.

Want me to send the setup for {company}?

Best,
{sender_first_name} {sender_last_name} - [Acme](https://acme.com)

{{PS Line}}
```

```
<p>Hey {firstName},</p><p><br /></p><p>{{First Line}}</p><p><br /></p><p>30+ clinics use this to cut no-shows in half. Most saw it inside the first month, without changing their booking system.</p><p><br /></p><p>Want me to send the setup for {company}?</p><p><br /></p><p>Best,<br />{sender_first_name} {sender_last_name} - <a href="{{tracking_link:116}}">Acme</a></p><p><br /></p><p>{{PS Line}}</p>
```

`Best,` and the name line are consecutive lines (one newline), so they share a paragraph joined by `<br />`. Only blank lines get the `<p><br /></p>` separator.

## Reading stored HTML back (review and edit)

- Reverse the table: `<p>` blocks are paragraphs, `<p><br /></p>` is a blank line, `<br />` a line break. Drop formatting tags.
- Turn `<a href="{{tracking_link:ID}}">text</a>` into `text` plus a note of the token, so you can restore it unchanged. Each `<a>` is one link for the lint's link count.
- Count words and check the lint on the plain text; keep the original HTML for the replace so untouched tokens survive.

## Step shape

`email_sequences(operation="segment-email-sequences-get", segment_id=...)` returns each step in the shape `email_sequences(operation="segment-email-sequences-replace", ...)` takes, so a step goes back as it was read. The write accepts snake_case or the camelCase the read returns. It is a full replace: send every step, changed or not, and the read's `modifiedAt` as `expected_modified_at`.

| Field | Notes |
|-------|-------|
| `id` | Keep on every existing step. A step without `id` is created; a step you leave out of the list is deleted |
| `stepOrder` / `step_order` | 1, 2, 3...; variants of one email share it |
| `variant` | `a`-`d`, prospect-facing A/B arms that all send. Omitted is `a` |
| `name` | 25 characters max (`Offer`, `Offer - With PS`) |
| `subject` | 1-60 characters; `{{Subject Line}}` on every step |
| `body` | The serialized HTML above |
| `bodyFormat` / `body_format` | `plain` for copy written here; `markdown`; `html` only for full HTML emails |
| `waitDays` / `wait_days` | Days before this step sends; Email 1 is 0, or 3 on a campaign that goes LinkedIn first |
| `isActive` | Carry over, so a paused variant stays paused. New steps send `true` |
| `handwrittenEnabled`, `handwrittenBackground`, `handwrittenIntro` | Carry all three over; omitting them turns the handwritten letter off |
| `studioTemplateVersionId` | Carry over when set; omitting it unpins the Studio template and the step sends its stored body |

A handwritten step sends everything above a `{sender_signature}` line or the unsubscribe link as an image of a letter, typed sign-off included. The letter takes no links, URLs or link tokens, so a handwritten step with the typed two-line signature carries no link at all: write the company name plain. A link there fails the save with a 400 naming the step and variant.

## Retrofitting tracking links to a live sequence

Never retrofit a campaign with Send as plain text on: its addresses stay as text (amendment A1). When a sequence that sends as HTML was pushed with plain-text URLs (no `<a>` wrapper):

1. Read it: `email_sequences(operation="segment-email-sequences-get", segment_id=...)`.
2. Find raw URLs in each body (regex `https?://[^\s<)"']+` on the text inside `<p>` tags).
3. Create or reuse a tracking link per unique URL for this segment, as above, with a plain-word `text_value`.
4. Replace each raw URL with `<a href="{{tracking_link:ID}}">a few plain words</a>`, rewording the sentence if needed so the link sits on a phrase; never use the URL or host as the link text.
5. Write every step back with `email_sequences(operation="segment-email-sequences-replace", segment_id=..., steps=[...], expected_modified_at=<modifiedAt of the read>)`, each step carried over per the table above. On 409 `stale_write` the emails changed after your read and nothing was saved: start again at 1.
6. Save the checkpoint: `email_sequences(operation="save-version", segment_id=..., name="Tracking links")`.

On a client's campaign that is already sending, this is a sequence change: it needs a yes that names that client, with its source.

## Variables recap

`references/lead-variables.md` says which lead variables the save rejects and which are often empty. Each AI variable needs a matching personalization prompt for the segment (knowledge-setup's `prompt-writer` playbook writes them; `prompts(operation="list", campaign_id=..., segment_id=..., flow="personalization")` lists them). Campaign-level prompts do not apply to a segment that has its own prompts.
