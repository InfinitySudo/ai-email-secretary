# AI Email Secretary — Claude-Powered Inbox Triage with Human-in-the-Loop

> A Claude-powered triage agent that reads six small-business inboxes, classifies every message, drafts replies in the owner's voice, and runs follow-up sequences — but never sends anything until a human taps **Approve** on an inline Telegram button. An autonomous assistant with a hand on the brake.

**Stack:** Python · asyncio · Claude API (tool-use) · Gmail / IMAP · python-telegram-bot · PostgreSQL · systemd

> This is a **showcase repository** describing the architecture and engineering decisions of a private production codebase. Source code is not included.

---

## What it does

Small-business owners drown in email: invoices, leads, vendor questions, scheduling, spam. This agent does the reading and the first draft, and turns the owner into a one-tap approver instead of a full-time typist.

- **Classify** — every incoming mail is sorted (lead / invoice / vendor / scheduling / personal / noise) with a short rationale.
- **Draft** — for anything that needs a reply, Claude writes a response in the business's tone, with the relevant context pulled in.
- **Human-in-the-loop approval** — the draft is pushed to Telegram with inline **Approve / Edit / Skip** buttons. Nothing leaves the outbox without a human tap.
- **Follow-ups** — unanswered threads get scheduled, polite nudges; the agent tracks who still owes a reply.
- **Multi-inbox** — one agent runs six independent inboxes, each with its own persona, rules, and approver.
- **Digests** — periodic summaries of what came in, what was handled, and what's waiting.

## Architecture

```
Gmail / IMAP poller ──► new message
        │
        ▼
   Claude (tool-use) ──┬── classify(message) → category + rationale
        │              ├── draft_reply(thread, business_voice)
        │              └── schedule_followup(thread, when)
        ▼
   draft ──► Telegram inline buttons  [ Approve ] [ Edit ] [ Skip ]
        │                                   │
        │                                   ▼
        │                          human taps Approve
        ▼                                   │
   PostgreSQL (threads, state, audit) ◄─────┘
        │
        ▼
   SMTP send  (only after approval)

mai-poller · mai-api · mai-bot  — three cooperating systemd services
```

## What's interesting

- **Autonomy with a brake.** The hard design question wasn't "can the LLM draft a reply" — it's "how do you let it act without letting it embarrass the owner." The answer is a strict approval gate: the agent can do everything except press send.
- **Tone is per-inbox.** A roofing contractor and a wrestling club don't write the same way. Each inbox carries its own voice profile so drafts don't read like generic ChatGPT.
- **Idempotent polling.** Email is a messy event source — duplicates, threads, races. State lives in PostgreSQL so a restart never double-replies or double-nudges.
- **Three-service split.** Polling, the API, and the Telegram bot are separate processes so a stuck poll never takes the approve-button UI down with it.
- **Auditable.** Every classification, draft, edit, and send is logged — you can reconstruct exactly why the agent did what it did.

## Scale & status

- 6 inboxes in production under one agent.
- Three cooperating services (poller / API / Telegram bot) under systemd.
- Full thread + decision audit trail in PostgreSQL.

## What I'd build next

- Learning from edits — when the owner rewrites a draft, fold that back into the voice profile.
- Calendar tool-use for true scheduling, not just scheduling-intent detection.
- Confidence-gated auto-send for the safest categories (e.g. read receipts, simple acknowledgements).

---

## About this repo

This is a **portfolio showcase**. The production code, mailbox data, and credentials are private. If you're a hiring manager or recruiter and want a deeper technical walkthrough of the agent + approval loop — happy to do a live call.

**Author:** Artem Borysiuk — solo full-stack & AI engineer.
