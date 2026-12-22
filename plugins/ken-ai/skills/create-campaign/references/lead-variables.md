# Lead Variables Reference

Lead variables fill from contact data when an email sends. This file says what each of the 38 names in the lint contract (`email-copywriting` stage reference) holds, and which are safe in copy.

## Variable Syntax

| Type | Syntax | Example | Source |
|------|--------|---------|--------|
| Lead variable | `{variableName}` (single braces, camelCase), optional fallback after a bar | `{firstName}`, `{company}` | Contact data |
| Sender variable | `{sender_snake_case}` (single braces) | `{sender_first_name}` | Sending inbox |
| AI variable | `{{Variable Name}}` (double braces, Title Case, max 30 characters) | `{{First Line}}`, `{{PS Line}}` | AI personalization prompts |
| Tracking link | inserted by the push for a markdown link, never hand-written; a plain text email carries none (amendment A1) | - | Tracking links |

## Safe to use in copy

These fill reliably. Stick to them:

| Variable | Holds |
|----------|-------|
| `{firstName}` | First name: "Hey {firstName}," |
| `{lastName}` | Last name |
| `{company}` | Company name in the short form a person would write (trademark signs, taglines and tails like "Technologies" removed): "how {company} handles..." |
| `{companyDomain}` | Company domain |
| `{title}` | Job title. Use sparingly: mirroring a title back reads like a template |

`{localizedGreeting}` is the greeting word in the contact's language (Hola, Hallo, ...; `Hey` when the language is unknown): `{localizedGreeting} {firstName},`. The save and the code lint accept it, though it is not in the 38-name list. Use it only when the user wants greetings in each contact's language.

## Every other lead variable

| Status | Variables |
|---|---|
| **Fills, rarely belongs in a cold email** | `{linkedInUrl}` (never the alias `{linkedinUrl}`), `{profileUrl}` (the same LinkedIn profile URL), `{email}` (the verified address), `{companyTechnologies}` |
| **Fills, needs a fallback** | `{country}`: the contact's own country as stored, a name such as United Kingdom or a code such as GB; empty when the contact has none, so write `{country|your region}` |
| **Often empty** | `{fullName}`, `{location}`, `{headline}` (LinkedIn), `{industry}`, `{summary}` (profile bio), `{companyLinkedInUrl}`, `{companyLocation}` (headquarters), `{companyDescription}`, `{companyEmployeeCountRange}` |
| **Save rejects** | `{lastJobTitle}`, `{lastJobDescription}`, `{employmentType}`, `{employmentLocation}`, `{skills}`, `{education}`, `{companyEmployeeCount}`, `{companySpecialities}`, `{companyCrunchbaseUrl}`, `{city}`, `{state}`, and the legacy aliases `{name}` (use `{firstName}`), `{companyName}` (use `{company}`), `{role}` (use `{title}`), `{website}` (use `{companyDomain}`) |

**Save rejects**: the sequence fails to save with "Unsupported lead variables", and the code lint (`email_copy(operation="lint", ...)`) rejects them too. **Often empty**: most contacts lack the field, so the merge comes out blank and leaves a broken sentence ("In the  space"); the lint flags it.

Put that kind of detail, location included, into an AI-variable prompt instead (knowledge-setup's `prompt-writer` playbook), which reads the enriched profile and company data and can skip a lead that lacks it.

## Fallbacks

- A safe lead variable may carry one short plain fallback after `|`, used when the contact has no value: `{firstName|there}`, `{company|your team}`. Write the exact name with no spaces inside the braces (`{ firstName | there }` renders as literal text), never an empty fallback, and no `|`, `{` or `}` inside it.
- Sender variables take no fallback: the save rejects `{sender_first_name|...}`.
- A fallback is not spintax. The save reads `{a|b}` as a lead variable `a` with fallback `b`, so any `{option a|option b}` fails. Spintax is written `{spin:a|b}` (rule in the email-copywriting stage's lint contract).

## Campaign custom variables

Contacts uploaded from a file can carry extra columns as campaign custom variables. `email_sequences(operation="sequence-variables-get", campaign_id=...)` returns what that campaign's save accepts: the editor's lead variables plus the campaign's custom variables; `lists(operation="custom-variables-list", campaign_id=...)` lists the custom ones. The save accepts a registered custom variable by its key; the code lint needs that key in `custom_variable_keys`, or it rejects it. Use one only when the user asks for it and the column is filled for every contact, and give it a fallback.

## Sender Variables

Sender variables resolve to the **sending mailbox**, not the contact, and are filled per sender because inboxes rotate. New campaign copy uses only two, both required in the signature block: `{sender_first_name}` and `{sender_last_name}`. `{sender_signature}` is deprecated: the lint and email-review reject it, so never use it.

End with the explicit signature formula, never a hard-coded sender name:

```markdown
Best,
{sender_first_name} {sender_last_name} - Founder at [Acme](https://acme.com)
```

**Company name link (DEFAULT):** link the client company name to its root domain homepage, or a deep link when it fits the campaign better. The push turns it into a tracking link. It is the email's one link; in an email whose CTA already carries a link, or a step sent as a handwritten letter, write the company name plain.

## Common Mistakes

| Wrong | Correct | Why |
|-------|---------|-----|
| `{first_name}`, `{linkedin_url}` | `{firstName}`, `{linkedInUrl}` | Lead variables use camelCase, not snake_case |
| `{company_name}`, `{website_url}`, `{job_title}` | `{company}`, `{companyDomain}`, `{title}` | Not lead variables |
| Lead variable in double braces | `{firstName}` | Double braces are only for AI variables |
| `[Company]`, `[First Name]` | `{company}`, `{firstName}` | Square-bracket stand-ins fail the lint as unresolved placeholders |
| Hand-written tracking token | a markdown link on plain words | The push inserts tracking tokens; write the real URL in the link |

Write only the camelCase syntax above: the platform maps it to its send format at launch. Anything in single braces that is neither a name above nor a registered custom variable fails both the lint and the sequence save.
