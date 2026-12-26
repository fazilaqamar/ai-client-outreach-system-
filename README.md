# AI Client Outreach System

A research-first outreach system for finding and contacting small businesses that can genuinely benefit from AI services — built around one rule: **set up the system first, then do outreach. No random pitching.**

Built by [Fazila Qamar](https://github.com/fazilaqamar) as a personal project. It supports two separate service tracks and keeps them separate:

- **AI UGC videos** for beauty, skincare, shoes and realtor brands.
- **AI agents & automation** (n8n workflows) for service businesses, starting with realtors.

## The problem

Generic mass outreach does not work, and it damages the sender. Most freelancers spray the same pitch at hundreds of businesses, guess email addresses, and invent results they do not have. Businesses ignore it, inboxes flag it, and nothing is learned from the silence.

This system does the opposite: fewer prospects, each one audited first, each message referencing a specific, verified observation about that business.

## How it works

```text
1. Pick ONE niche per batch
        │
2. Find active buyers (Meta Ad Library: businesses already
   paying for video ads; Page Transparency to confirm the real Page)
        │
3. Audit the problem leak before pitching
   (weak/static creative, no UGC, inactive socials,
    slow lead replies, manual follow-ups, no CRM logging)
        │
4. Identify the owner from public sources only
   (About pages, contact/privacy pages, LinkedIn, interviews)
        │
5. Verify the contact route — published email with a source,
   or a verified business inbox addressed to the owner by name.
   Emails are NEVER guessed.
        │
6. Personalised first touch: insight first, soft CTA,
   price states exactly what it buys, "just say no" line
        │
7. Multi-channel sequence, one channel at a time:
   Day 1 email → Day 3–4 social touch → Day 6–7 follow-up
   with a NEW insight → Day 12–14 polite breakup.
   Stop immediately on any "no".
        │
8. Log everything in a tracker: dedupe, replies, bounces,
   outcomes. Never contact the same business twice,
   never pitch the same business from both tracks.
```

## Architecture / components

| Component | What it does |
|---|---|
| [`docs/method.md`](docs/method.md) | The full research method: Ad Library targeting, Page Transparency checks, owner identification, email verification rules |
| [`docs/sequence.md`](docs/sequence.md) | The multi-channel sequence, timing, and stop rules |
| [`templates/`](templates/) | Insight-first email, social DM, new-insight follow-up, and breakup templates with placeholders |
| [`examples/tracker-template.csv`](examples/tracker-template.csv) | Empty tracker structure (headers only, no prospect data) |
| [`examples/audit-checklist.md`](examples/audit-checklist.md) | Per-prospect audit checklist used before any pitch |

Operationally it runs as scheduled daily batches (research → verify → draft → send with a gap between emails → log → report), with replies checked before every new batch and positive replies answered the same day with prepared concepts/demo.

## Honest status

- **In active use since 25 December 2026** for the author's own client outreach in both tracks.
- **No clients yet, and none are claimed.** Samples and demos are labelled as samples. There are no case studies, testimonials, or results in this system because there are none to report yet — templates deliberately exclude fake social proof, invented urgency, and guaranteed outcomes.
- Response-rate figures from the creators whose methods inspired parts of this system are their marketing claims, not a promise of this system.
- Personalisation must be real: every claim about a prospect is checked on their own website or ads before a message is sent.
- AI-generated video concepts never fake skin results, texture, fit/comfort, or personal experience.

## Rules that are not negotiable

1. **No guessed emails.** A contact route is used only if it is published on an official/public source that can be cited.
2. **No fake proof.** No invented clients, results, testimonials, or guarantees.
3. **Audit before pitch.** If there is no specific, verified problem leak, there is no message.
4. **Quality over count.** A batch sends only as many messages as there are verified, personalised prospects — never padded with giants or copy-paste spam.
5. **Respect the no.** Opt-outs and refusals are recorded and never followed up.
6. **Tracks stay separate.** A business is pitched one service, never both.

## Privacy

This repository contains **no prospect data**: no names, emails, or business lists. The tracker template is headers only. Real prospect records stay in a private tracker outside this repo.

## Author

Fazila Qamar — AI Engineer (agents, automation, n8n, RAG, speech systems), Lahore, Pakistan.
GitHub: [@fazilaqamar](https://github.com/fazilaqamar)
