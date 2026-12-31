# Setup questions

Answer a question with its `questionId` and the `id` of each chosen choice. Generated questions have ids like `q_1` and the same shape as the fixed ones below. Never answer a question for the person, and never send an email address in `text`.

| questionId | kind | choices (id: label) | something else |
|---|---|---|---|
| `read` | multi | `looks_right`: Looks right; `product`: The product is off; `buyer`: The buyer is off; `market`: The market is off; `size`: The company size is off | yes, the correction |
| `experience` | single | `never`: Never done outbound; `some`: A few times; `pro`: It's my job; `agency`: I run outbound for clients | no |
| `goal` | single | `accounts`: A few big accounts; `campaigns`: Many accounts at volume; `both`: Both | no |
| `deal_size` | single | `lt_1k`: Under $1k; `1k_5k`: $1k to $5k; `5k_25k`: $5k to $25k; `25k_100k`: $25k to $100k; `gt_100k`: Over $100k | no |
| `skip_accounts` | multi | one choice per detected customer or competitor: `id` is the account id, `label` the company, `detail` says `customer` or `competitor` | no |
| `stack_crm` | single | `yes`: Yes, that's our CRM; `other`: No, we use another; `none`: No CRM yet | no |
| `stack_scheduler` | single | `yes`, `other`, `none` | no |
| `stack_notetaker` | single | `yes`, `other`, `none` | no |
| `approval_mode` | single | `every_touch`: I approve every touch; `batches`: I approve batches; `auto_after_samples`: Auto-send after I approve samples; `agency_split`: I approve ours, clients approve theirs | no |
| `hands_on` | single | `everything`: Everything before it goes out; `first_then_flagged`: The first of each kind, then only what Ken flags; `flagged_only`: Only what Ken flags | no |
| `reach` | single | `app`: In the app; `daily_email`: One daily email; `slack`: Slack | no |
| `performance_help` | single | `book_call`: Yes, book a call; `not_now`: Not now | no |
| `recruiting_role` | single | `careers_page`: Read my careers page; `paste_jd`: I'll paste the job description; `describe`: I'll describe the role | yes |
| `widen_search` | single | `search_wider`: Search more widely (offered once per build); `name_companies`: I'll name a few companies (the names go in `text`, comma separated); `connect_first`: Set up sending first | no |
| `website` | multi | `try_again`: Try (the domain) again; `no_website`: We don't have a website | yes, the website |

`teammate_role` is asked only of a teammate a workspace invited, never in a sign-up.

`hands_on` and `reach` are asked in place of `approval_mode` in a workspace that sets how much Ken asks before it acts. Answer them only while they are in `openQuestions`: every other workspace is asked `approval_mode`, and an answer to these two is refused there. `reach` lists `slack` only when the workspace can connect Slack. Ask them and send the person's pick as for any other question: the build keeps the answer and the question closes. An answer you send sets no policy, though: only the person's own answer in the app does. Tell the person so, and that they answer both in the app under Settings > Notifications, on the card "How Ken works with you".

`widen_search` is asked when a build found no account or wrote no plan, and the build waits for the answer. `search_wider` and `name_companies` search again; `connect_first` ends the build so the person connects their email first. Offer only the choices the question lists: `connect_first` is left out when the person has no mailbox left to connect. It can be asked again, without `search_wider`, when the second try also finds nobody.

`website` is asked in place of `read` when Ken could not read the company's website, and the build waits for the answer. Ask the person for their company's website and send it as `text` with no `choiceIds` (`billr.io` or a full URL): Ken saves it as the workspace's website and reads it. `try_again` reads the same domain again, and `no_website` goes on without a read. When the new site cannot be read either, or the text is not a website, `website` is asked again and its `context` says why. Answer it only while it is in `openQuestions`: an answer sent at any other time changes nothing.

"What do you sell, and who buys it?" is a generated `multi` question, asked when Ken could read nothing about the company and the person wrote no brief. The build drafts nothing until it is answered. Send the person's sentence as `text` with no `choiceIds`: it becomes their brief, and the accounts are searched for that customer. A `brief` input answers it too. Its two choices, `name_companies` and `skip`, go on without a customer: the build then searches no accounts and asks `widen_search` at the end.

A question leaves `openQuestions` once it is answered or once the stage named in its `expiresWith` finishes.
