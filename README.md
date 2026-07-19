# TicketPilot — AI Support Staff for Discord Communities

> **Unlimited tickets, AI triage, flat $29/mo. No per-request pricing cliffs.**

**Status:** ⚠️ **validation-gated — do not build until interviews pass** · **Target:** $29/mo flat via Discord's native store

## Why this exists (and why it's gated)

Verified research (July 2026):

- **The pricing gap is confirmed:** hobbyist ticket bots sit at $2.49–7.99/mo; Mava (the professional tool) ladders **$39 → $99 → $199 → $599/mo priced by support-request volume** — any active community hits the $39→$99 cliff fast. Discord Premium Apps handle billing natively (15% fee to $1M, store-page distribution included).
- **The demand is NOT confirmed:** two adversarial research passes found zero first-hand admin complaints about ticket-bot pricing or limits. The gap may be real but unfelt.
- Therefore: **10 admin interviews first** (script in PLAN.md), with pre-committed go/pivot/kill criteria. Build only on GO.

## Key docs

- [`PLAN.md`](./PLAN.md) — validation kit (interview script, target sourcing, go/no-go criteria) + the conditional MVP spec.

## Kickoff Prompt

Paste this into Claude Code from the repo root. Note the gate — the first phase is validation support, not code:

```
Read PLAN.md carefully. TicketPilot is validation-gated: we build ONLY if the admin
interviews in PLAN.md Part C/D return GO. Your first job is to run the validation
operation with me, then conditionally scaffold.

Phase 0 — validation ops (now):
1. Build the interview tracking sheet (CSV or simple web form + SQLite) with the columns
   in PLAN.md Part A4 of the outreach plan, and formulas/logic that auto-evaluate the
   go/pivot/kill criteria from Part D as rows fill in.
2. Help me build the 60-target list: draft the top.gg / Disboard / Reddit search queries
   from PLAN.md Part B, and create a simple scraper ONLY for publicly listed server
   directories (no Discord ToS violations — no member scraping, no automated DMs;
   outreach stays manual).
3. Draft my per-target personalized first-touch DMs from the templates, batched 10/day.

Phase 1 — decision (after 10 interviews): read the filled sheet, apply the criteria
mechanically, and give me the GO / PIVOT / KILL verdict with reasoning. Also draft the
"State of Discord Support Tools" summary I promised interviewees.

Phase 2 — on GO only:
4. Verify current Discord docs: Premium Apps eligibility (verified team-owned app,
   US/UK/EU), SKU/Entitlement API, App Directory listing requirements.
5. docs/ARCHITECTURE.md (ticket threads, AI triage pipeline with per-ticket cost caps,
   analytics dashboard behind Discord OAuth) + week-by-week issues per PLAN.md Part E.
6. Scaffold the bot (Node/TS, discord.js), ticket core first, AI layer second.

Constraints: AI cost per ticket must stay under $0.05 at the default model tier; staff
always stay in control (AI drafts, humans send, except explicit auto-answer FAQ mode).
```

## Portfolio context

Fourth product in the plan (`alertproof` → `skuforge` → `checkoutwatch` → `ticketpilot`), running its validation phase in parallel with the AlertProof build (interviews are evening/async work).
