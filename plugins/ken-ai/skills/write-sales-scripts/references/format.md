# The script document

A script is saved as one JSON document: `call_scripts(operation="create", ..., document={...})` or `call_scripts(operation="update", ..., document={...})`. The Scripts page edits it and the live guide reads it, so write exactly this shape. Every field below is written, arrays may be empty unless a line says otherwise, and no other field is added. Every spoken field (`text`, `say`, `ask`, `thenAsk`, `pitch`, `price`, `proof`) is said out loud by the rep.

## Ids

Every `id` (product lines, stages, lines, questions, follow-ups, branches, objections, answers, disqualifiers, endings, sources) is 1 to 64 lowercase letters, digits or underscores, unique in the whole document, in English, and starts with its prefix: `pl_` product line, `st_` stage, `ln_` line, `q_` question, `dd_` follow-up, `sb_` stage branch, `ob_` objection, `an_` answer, `dq_` disqualifier, `en_` ending, `src_` source. No hyphens: `st_discover`, never `st-discover`.

## Top level

| Field | What it holds |
| --- | --- |
| `formatVersion` | Always `1`. |
| `callType` | `cold_call`, `inbound_qualification`, `discovery`, `demo`, `closing`, `follow_up` or `renewal_upsell`: the script's call type. |
| `language` | The script's language: `en`, `es`, `fr`, `de`, `hi`, `ru`, `pt`, `ja`, `it` or `nl`, the same as the script's own. |
| `title` | A short name for the rep's list. |
| `audience` | Who the rep is talking to: role, company type, situation. |
| `goal` | What a good outcome of this call is, in one sentence. |
| `minutes` | The planned call length, whole minutes, at least 1. |
| `productLines` | The lines the user named, or, when they named none, what this company itself sells, under Knowledge's names (at least one). |
| `stages` | The call, stage by stage, in call order. The first stage is where the call starts. |
| `objections` | Answers to pushback, usable at any stage. |
| `answers` | Answers to factual questions a buyer may ask at any point ("Does it work with X?"), from Knowledge. |
| `qualification` | `mustLearn` (what the rep must find out) and `disqualifiers` (when to end the call because the buyer is not a fit). |
| `endings` | The ways the call can end (4 to 6). |
| `sources` | Quotes from Knowledge that back the script's claims. |

## `productLines[]`

`{id, name, fitsWhen, notFitWhen, pitch, proof, price, src}`

- `name`: a line the user named, spelled as Knowledge spells it, even where Knowledge calls it a plan; when the user named none, one of this company's own product lines, exactly as Knowledge names it in the company's own files or facts about the company itself. A product fact about an account, prospect or competitor never names one. Any other plan, tier, add-on, role, package or segment the script pitches is not a line of its own: write it into a line's `fitsWhen`, a branch or an objection reply.
- `fitsWhen`, `notFitWhen`: the signals that this line is or is not right for the buyer, each naming the question id that finds it out.
- `pitch`: what the rep says to pitch it, two or three short sentences.
- `proof`: facts or results the rep may use, only what Knowledge holds. `price`: what the rep says about price, or `""` when Knowledge gives none.
- `src`: the ids of the sources that back the line's claims.

## `stages[]`

`{id, kind, name, goal, minutes, lines, questions, order, branches, doneWhen, next}`

- `kind`: `open`, `agenda`, `rapport`, `qualify`, `discover`, `quantify`, `recap`, `present`, `demo`, `price`, `ask`, `objections`, `next_step`, `wrap` or `other`.
- `name`: a short label for the rep, never empty. `goal`: what the stage is for. `minutes`: planned minutes, 0 to 180, may be a fraction.
- `lines[]`: what the rep says, `{id, text, src, must}`. `src` lists the ids of the sources it relies on; `must` is `false` unless the user says the line may never be skipped.
- `questions[]`: what the rep asks, at most 4 a stage, `{id, text, why, must, listenFor, skipIfKnown, fills, digDeeper, branches}`:
  - `why`: why it is asked. `listenFor`: the answers that matter ("Strong: ...", "Vague: ...", "Not a fit: ...").
  - `skipIfKnown`: `{"on": true, "sources": [...]}` when research, the CRM or an earlier call usually gives the answer, naming where (`research`, `crm`, `earlier_calls`); else `{"on": false, "sources": []}`.
  - `digDeeper[]`: follow-ups for a thin answer, `{id, when, ask, until}`: when the answer sounds like `when`, ask `ask`, until `until` is true.
  - `fills`: `null`. `branches`: `[]` (the standard's if-then turns go in the stage's `branches`).
- `order`: the ids of the stage's lines and questions, each exactly once, in the order the rep uses them.
- `branches[]`: the stage's if-then turns, `{id, when, say, goTo}`: when the buyer says or shows `when`, the rep says `say` and goes to `goTo`, a stage id, an ending id, or `"stay"` (remain in this stage).
- `doneWhen`: what must be true to leave the stage, at least one entry, each a fact learned or an agreement.
- `next`: the stage or ending that follows when the stage is done.

## The rest

- `objections[]`: `{id, buyerSays, say, thenAsk, goTo}`. `buyerSays` lists two or three ways a buyer puts it; `say` is the answer; `thenAsk` the question after it; `goTo` a stage id, an ending id, or `"stay"` (back to the stage it came up in).
- `answers[]`: `{id, buyerAsks, say, src}`. `buyerAsks` lists the ways the question comes; `say` answers it from Knowledge; `src` the ids of its sources. A worry or pushback ("What if it doesn't work out?") is an objection, not an answer.
- `qualification`: `{mustLearn, disqualifiers}`. A disqualifier is `{id, when, say, goTo}`, where `goTo` is a `not_fit` or `not_now` ending.
- `endings[]`: `{id, kind, when, say, nextStep}`. `kind` is `next_step`, `closed_won`, `not_fit`, `not_now` or `handoff`; `when` is how the call went to end this way; `say` the closing words; `nextStep` what happens after the call (may be `""` for `not_fit`).
- `sources[]`: `{id, ref, quote}`. `ref` is where the quote is: `k:f<fileId>` for a Knowledge file (a `citationId` of `kfl_812` or `kfl_812_l14` gives `k:f812`; for any other `citationId`, such as a fact's `kfa_812`, quote the file that says it), or `call:<meetingId>` for a recorded call (`mtg_812` gives `call:812`). Any other form is a fault, a `citationId` or a file name included. `quote` is 10 to 25 words copied exactly from one sentence there, never fewer: a price, number or term Knowledge gives only in a table, a list, a heading or a shorter sentence gets no source (`references/standard.md`, section 2). A source backs the wording; it never widens what the script may claim. A recorded call is never a source for a fact about the company.
- `src`, on a product line, a line or an answer, is always a list of source ids, `[]` when the item relies on no company fact: `"src": ["src_price", "src_terms"]`. The API saves the document as written and no publish rule reads `src`; a list is what Ken's own script writer stores, so write a list, never a bare id or `null`.

## How the call flows

The call starts at the first stage and follows `next`, or a stage branch's `goTo` when its `when` holds. An objection, an answer or a disqualifier can come up in any stage. The default path is the stages reached by following `next` from the first stage: keep it to 35 to 55 spoken words a planned minute.

## The publish rules

A draft saves whatever it holds; publishing refuses a document that breaks any of these, with 400 `script_document_invalid` and each problem's path. Check them yourself before you save, because a person reads the draft next:

1. Every `id` is unique in the document and matches `^[a-z0-9_]{1,64}$`.
2. Every `next`, `goTo` (other than `"stay"`) and `order` entry names an id that exists, and each stage's `order` lists each of its own lines and questions exactly once.
3. Every stage can be reached from the first stage by following `next` and stage branches' `goTo`.
4. Every stage has a `name` and at least one `doneWhen` entry, and `minutes` from 0 to 180.
5. A question holds at most one `otherwise` branch, and a question inside a branch holds no branches.
6. At least 1 and at most 20 stages, at most 60 lines and questions in a stage, at most 400 KB in all.

The publish does not check two more rules this standard needs, so check them too: an ending can be reached by following `next` and stage branches from the first stage, and every claim about the company carries a source.

## Worked example

An invented company. Rotaly's Knowledge holds four sentences, in four files: "Rotaly puts every clinic on one rota, and staff swap shifts from their phones without calling the office." (Product overview, `kfl_311`), "Rotaly costs 4 dollars per staff member a month, billed monthly with no annual contract." (Pricing, `kfl_312`), "Rotaly is built for dental and medical practices with two to forty sites that share staff." (Who we serve, `kfl_318`), and "Rotaly connects with Dentrix and Open Dental to keep staff lists in sync." (Integrations, `kfl_325`). Its cold call for practice managers, 4 minutes:

```json
{
 "formatVersion": 1,
 "callType": "cold_call",
 "language": "en",
 "title": "Cold call: practice managers at multi-site dental groups",
 "audience": "Practice managers at dental groups with two or more clinics that share staff",
 "goal": "A booked 20-minute call with the person who builds the rota",
 "minutes": 4,
 "productLines": [
  {
   "id": "pl_rotaly",
   "name": "Rotaly",
   "fitsWhen": [
    "Two or more clinics share staff (q_sites)",
    "Gaps get covered by texts, calls or one spreadsheet per site (q_today)"
   ],
   "notFitWhen": [
    "One clinic only (q_sites)"
   ],
   "pitch": "We put every clinic on one rota. Staff swap shifts from their phones, without calling the office.",
   "proof": [
    "It connects with Dentrix and Open Dental to keep staff lists in sync.",
    "It's built for dental and medical practices with two to forty sites that share staff."
   ],
   "price": "It's 4 dollars per staff member a month. There's no annual contract.",
   "src": ["src_core", "src_price", "src_pms", "src_sites"]
  }
 ],
 "stages": [
  {
   "id": "st_open",
   "kind": "open",
   "name": "Open",
   "goal": "Say who is calling and why this practice, and get 30 seconds.",
   "minutes": 0.5,
   "lines": [
    {
     "id": "ln_hello",
     "text": "Hi {first name}, it's {rep name} at Rotaly.",
     "src": [],
     "must": false
    },
    {
     "id": "ln_why",
     "text": "I'm calling because {practice} runs {number of clinics} clinics, and rotas get hard across sites.",
     "src": [],
     "must": false
    }
   ],
   "questions": [
    {
     "id": "q_permission",
     "text": "Can I take 30 seconds to say why, and you tell me if it's worth a meeting?",
     "why": "Asks for the floor",
     "must": false,
     "listenFor": [
      "Strong: yes, or go ahead",
      "Vague: what's this about? Give the one-line reason again",
      "Not a fit: a flat no, use ob_not_interested"
     ],
     "skipIfKnown": {
      "on": false,
      "sources": []
     },
     "fills": null,
     "digDeeper": [],
     "branches": []
    }
   ],
   "order": [
    "ln_hello",
    "ln_why",
    "q_permission"
   ],
   "branches": [
    {
     "id": "sb_gatekeeper",
     "when": "Someone other than the practice manager answers",
     "say": "Thanks. It's {rep name} at Rotaly. Could you put me through to whoever builds the staff rota?",
     "goTo": "stay"
    },
    {
     "id": "sb_voicemail",
     "when": "The call goes to voicemail",
     "say": "{first name}, it's {rep name} at Rotaly, about the rota across your clinics.",
     "goTo": "en_voicemail"
    }
   ],
   "doneWhen": [
    "The buyer agreed to hear the reason, or asked what it is about"
   ],
   "next": "st_reason"
  },
  {
   "id": "st_reason",
   "kind": "qualify",
   "name": "Reason and two questions",
   "goal": "Check the rota problem and how many clinics share staff.",
   "minutes": 1.5,
   "lines": [
    {
     "id": "ln_problem",
     "text": "When a practice opens a second site, the rota often ends up in two spreadsheets.",
     "src": [],
     "must": false
    },
    {
     "id": "ln_pitch",
     "text": "We put every clinic on one rota, and staff swap shifts from their phones.",
     "src": ["src_core"],
     "must": false
    }
   ],
   "questions": [
    {
     "id": "q_today",
     "text": "How are you covering last-minute gaps across your clinics today?",
     "why": "Finds the manual work the rota causes",
     "must": false,
     "listenFor": [
      "Strong: texts, calls, one spreadsheet per site, or overtime to cover gaps",
      "Vague: it's fine, so use the follow-up",
      "Red flag: a rota tool they already like"
     ],
     "skipIfKnown": {
      "on": false,
      "sources": []
     },
     "fills": null,
     "digDeeper": [
      {
       "id": "dd_today",
       "when": "They say it's fine",
       "ask": "When did a gap last take more than an hour to fill?",
       "until": "They name a recent gap, or say there was none"
      }
     ],
     "branches": []
    },
    {
     "id": "q_sites",
     "text": "How many of your clinics share staff?",
     "why": "Rotaly is built for two to forty sites that share staff",
     "must": false,
     "listenFor": [
      "Strong: two or more clinics that share staff",
      "Not a fit: one clinic only, use dq_single_site"
     ],
     "skipIfKnown": {
      "on": true,
      "sources": [
       "research",
       "crm"
      ]
     },
     "fills": null,
     "digDeeper": [],
     "branches": []
    }
   ],
   "order": [
    "ln_problem",
    "q_today",
    "q_sites",
    "ln_pitch"
   ],
   "branches": [
    {
     "id": "sb_tool",
     "when": "They already use a rota tool and like it",
     "say": "Good to hear.",
     "goTo": "stay"
    }
   ],
   "doneWhen": [
    "We know how gaps get covered today and how many clinics share staff"
   ],
   "next": "st_ask"
  },
  {
   "id": "st_ask",
   "kind": "ask",
   "name": "Ask for the meeting",
   "goal": "Book a 20-minute call.",
   "minutes": 1,
   "lines": [
    {
     "id": "ln_ask",
     "text": "It's worth a short look at how one rota would work for your clinics.",
     "src": [],
     "must": false
    }
   ],
   "questions": [
    {
     "id": "q_slot",
     "text": "Would Tuesday at 10 or Thursday at 2 work for 20 minutes?",
     "why": "Two set times make a yes easy",
     "must": false,
     "listenFor": [
      "Strong: picks one of the times",
      "Vague: maybe next month, so offer a day in that month"
     ],
     "skipIfKnown": {
      "on": false,
      "sources": []
     },
     "fills": null,
     "digDeeper": [],
     "branches": []
    }
   ],
   "order": [
    "ln_ask",
    "q_slot"
   ],
   "branches": [
    {
     "id": "sb_later",
     "when": "They want a later week",
     "say": "No problem. Which day that week suits you?",
     "goTo": "stay"
    }
   ],
   "doneWhen": [
    "The buyer picked a day and time, or said no"
   ],
   "next": "st_confirm"
  },
  {
   "id": "st_confirm",
   "kind": "next_step",
   "name": "Confirm",
   "goal": "Send the invite before hanging up.",
   "minutes": 0.5,
   "lines": [
    {
     "id": "ln_send",
     "text": "I'm sending it now, so you'll see it before we hang up.",
     "src": [],
     "must": false
    }
   ],
   "questions": [
    {
     "id": "q_email",
     "text": "What's the best email for the invite?",
     "why": "The invite goes out on the call",
     "must": false,
     "listenFor": [
      "Strong: an email address"
     ],
     "skipIfKnown": {
      "on": false,
      "sources": []
     },
     "fills": null,
     "digDeeper": [],
     "branches": []
    }
   ],
   "order": [
    "q_email",
    "ln_send"
   ],
   "branches": [],
   "doneWhen": [
    "The buyer gave an email and saw the invite arrive"
   ],
   "next": "en_booked"
  }
 ],
 "objections": [
  {
   "id": "ob_not_interested",
   "buyerSays": [
    "Not interested.",
    "We're fine, thanks."
   ],
   "say": "Fair enough, I called out of nowhere.",
   "thenAsk": "Is it that the rota's working fine, or just bad timing?",
   "goTo": "stay"
  },
  {
   "id": "ob_price",
   "buyerSays": [
    "What does it cost?",
    "How much is it?"
   ],
   "say": "Fair question. It's 4 dollars per staff member a month, with no annual contract.",
   "thenAsk": "Worth 20 minutes to see if it fits your clinics?",
   "goTo": "st_ask"
  },
  {
   "id": "ob_send_info",
   "buyerSays": [
    "Just send me an email.",
    "Send me something."
   ],
   "say": "Happy to. So it's useful, what should it answer for you?",
   "thenAsk": "And can we hold 20 minutes on Thursday to go through it?",
   "goTo": "stay"
  },
  {
   "id": "ob_bad_time",
   "buyerSays": [
    "Now's not a good time.",
    "I'm with a patient."
   ],
   "say": "Understood. It's about the rota across your clinics.",
   "thenAsk": "Can I call back tomorrow at 9, or is 4 better?",
   "goTo": "stay"
  },
  {
   "id": "ob_wrong_person",
   "buyerSays": [
    "I don't do the rota.",
    "That's not me."
   ],
   "say": "Thanks for telling me.",
   "thenAsk": "Who builds the rota across your clinics?",
   "goTo": "en_referred"
  },
  {
   "id": "ob_have_tool",
   "buyerSays": [
    "We already have a scheduling tool.",
    "We use something for that."
   ],
   "say": "Makes sense.",
   "thenAsk": "How does it handle a swap between two clinics?",
   "goTo": "stay"
  }
 ],
 "answers": [
  {
   "id": "an_pms",
   "buyerAsks": [
    "Does it work with Dentrix?",
    "Can it pull our staff list?"
   ],
   "say": "Yes. It connects with Dentrix and Open Dental to keep staff lists in sync.",
   "src": ["src_pms"]
  }
 ],
 "qualification": {
  "mustLearn": [
   "How gaps get covered today",
   "How many clinics share staff",
   "Who builds the rota"
  ],
  "disqualifiers": [
   {
    "id": "dq_single_site",
    "when": "The practice has one clinic",
    "say": "Thanks, that helps. Rotaly is built for practices with two to forty sites, so I won't take your time.",
    "goTo": "en_not_fit"
   }
  ]
 },
 "endings": [
  {
   "id": "en_booked",
   "kind": "next_step",
   "when": "The buyer agreed to a meeting",
   "say": "Thanks, {first name}. You'll have the invite for {day} at {time} in a minute.",
   "nextStep": "The rep sends the invite on the call. The 20-minute call is with whoever builds the rota."
  },
  {
   "id": "en_callback",
   "kind": "not_now",
   "when": "The buyer asked to talk another time",
   "say": "No problem. I'll call you {day} at {time}. Thanks for picking up.",
   "nextStep": "The rep calls back at the time agreed."
  },
  {
   "id": "en_referred",
   "kind": "handoff",
   "when": "The buyer named someone else who builds the rota",
   "say": "Thanks, that helps. I'll call {their name} and say you pointed me their way.",
   "nextStep": "The rep calls the person named."
  },
  {
   "id": "en_not_fit",
   "kind": "not_fit",
   "when": "The practice has one clinic, or the buyer said no for good",
   "say": "Thanks for your time. If you open a second site, I'd be glad to talk then.",
   "nextStep": ""
  },
  {
   "id": "en_voicemail",
   "kind": "not_now",
   "when": "The call went to voicemail",
   "say": "I'll try you again on {day}, or call me back on {callback number}.",
   "nextStep": "The rep tries again on the day named."
  }
 ],
 "sources": [
  {
   "id": "src_core",
   "ref": "k:f311",
   "quote": "Rotaly puts every clinic on one rota, and staff swap shifts from their phones without calling the office."
  },
  {
   "id": "src_price",
   "ref": "k:f312",
   "quote": "Rotaly costs 4 dollars per staff member a month, billed monthly with no annual contract."
  },
  {
   "id": "src_sites",
   "ref": "k:f318",
   "quote": "Rotaly is built for dental and medical practices with two to forty sites that share staff."
  },
  {
   "id": "src_pms",
   "ref": "k:f325",
   "quote": "Rotaly connects with Dentrix and Open Dental to keep staff lists in sync."
  }
 ]
}
```

Every fact about Rotaly in it comes from those four sentences, and the script uses all four. A real Knowledge base holds far more, and a finished script uses every fact a buyer on this call would ask about. The rest is the rep's slots (`{first name}`, `{day}`), questions about the buyer, and general lines about the role ("the rota often ends up in two spreadsheets").
