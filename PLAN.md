# Discord AI Ticket Bot — Validation Kit + Conditional MVP Scope
### Validate first (1–2 weeks), build only if it passes. Target: $29–49/mo flat · Build window: 5–6 weeks

---

## Part A: Why Validation Comes First

Two research passes confirmed the *pricing* gap but found **zero first-hand evidence** that admins feel the pain: Mava's ladder (Free 30 requests → **$39 Founder**, 100 requests/3 seats → **$99 Growth**, 500 requests → $199 → $599) leaves an exploitable volume cliff, and hobbyist bots ($2.49–7.99) lack AI/analytics. But nobody found admins complaining. The gap could be real and unfelt — communities may just tolerate Ticket Tool. Ten conversations settle in two weeks what no amount of building would.

## Part B: Finding 10 Interviewees

Target profile: admins/mods of servers with **5k+ members and an active support channel** — crypto/NFT projects, indie game studios, SaaS communities, large creator servers. These are the ones with enough ticket volume to hit Mava's cliff or outgrow Ticket Tool.

Where to find them: Discord admin/mod communities (search Disboard and top.gg for "community managers," "server owners," moderation-focused servers); r/discordapp and r/Discord_Bots (search "ticket bot" posts and DM recent posters — they've self-identified); Twitter/X community-manager circles; and the support servers *of Ticket Tool and Mava themselves* (observe what users ask for — don't pitch there, just read).

Outreach message (friendly, no pitch):

> "Hey — I'm a developer researching how larger servers handle support tickets before I build anything. Not selling anything. Would you have 15 minutes to tell me what you use and what's annoying about it? Happy to share what I learn from the other admins I talk to."

The "I'll share what I learn" offer converts surprisingly well with admins — they're curious what peers use.

## Part C: The Interview Script (15 min)

**Current state (5 min)**
1. How does support work in your server today — what bot/tool, how many tickets a week, how many staff touch them?
2. What do you pay for it today? (Bot premium? Mava? Nothing?)
3. Walk me through the last ticket that went badly.

**Pain depth (5 min)**
4. What's the most repetitive part of handling tickets? *(Listen for: same questions repeatedly → AI triage validates)*
5. Do you know your response times / which staff handle the most tickets? Do you wish you did? *(analytics validation)*
6. Have you ever outgrown or switched ticket bots? Why? What almost made you switch?

**Willingness to pay (5 min — the ones that matter)**
7. If a bot could auto-answer the repetitive half of your tickets with AI and draft replies for the rest, what would that be worth per month? *(Open-ended FIRST — don't anchor.)*
8. Then anchor: "Tools like Mava run $39–99/mo depending on volume; hobbyist bots are $3–8. Where would something like this need to land for you?"
9. Who decides on paid tools for the server, and what's the budget approval like? *(Many servers have no budget at all — this kills more sales than price.)*
10. "If I build this, do you want to be a beta tester?" *(The real WTP question — count only enthusiastic yeses.)*

**Log every answer in a sheet the same day.**

## Part D: Go / No-Go Criteria (decide before interviewing, so you can't rationalize after)

- **GO** if ≥4 of 10: currently pay ≥$10/mo for support tooling OR name a concrete pain unsolved by their current bot, AND state unprompted a price ≥$20/mo, AND ≥5 opt into the beta.
- **PIVOT** if pain is real but price lands at $5–15 → ship a leaner bot at $9–15/mo through Discord's store and win on AI quality per dollar instead of the mid-band.
- **KILL** if most say "Ticket Tool free is fine" and budgets don't exist → fall back to portfolio ideas #3 (checkout monitoring) or the utility micro-bot portfolio, and keep the interview notes — they're reusable market intel for any Discord product.

## Part E: Conditional MVP Scope (build only on GO)

**Positioning:** "AI support staff for serious Discord communities — unlimited tickets, flat $29/mo." Attack Mava's per-request pricing with flat pricing; attack hobbyist bots with AI.

**MVP features (5–6 weeks):**

1. **Ticket core (wk 1–2):** panel with open-ticket button → private thread per ticket, claim/assign, close with transcript (HTML export to a web link), reopen, per-category panels. This is table stakes — match Ticket Tool here, no more.
2. **AI layer (wk 3–4, the differentiator):**
   - *Auto-answer:* admin pastes docs/FAQ (or the bot ingests chosen channels); AI answers instantly on ticket open; user clicks "solved" or "talk to a human." Deflection rate is your headline metric — show it on the dashboard.
   - *Draft replies:* for escalated tickets, AI drafts a response from context; staff edit/send. Staff stay in control — admins distrust full auto.
   - *Auto-triage:* classify + route to category/role, priority-flag by sentiment/keywords (e.g. payment issues).
3. **Analytics (wk 4):** tickets/week, first-response and resolution times, per-staff counts, AI deflection %. Simple web dashboard (your full-stack lane) behind Discord OAuth.
4. **Billing + distribution (wk 5):** Discord Premium Apps — server subscription at $29/mo (Discord handles billing, takes 15%; requires verified team-owned app, US/UK/EU dev — you qualify). Free tier: 25 tickets/mo, no AI (funnel + App Directory placement). List on top.gg from day one — v2 research found no evidence App Directory alone converts, so treat top.gg + your beta servers as the launch channel.
5. **Wk 6:** polish, onboarding (a "setup in 3 clicks" wizard), beta rollout to the interviewees who opted in — their servers are your first case studies ("Server X deflected 43% of tickets in week one").

**Explicitly OUT of MVP:** multi-platform (Telegram etc.), web-widget chat, Zendesk-style email, macros marketplace, per-seat anything.

**Cost model:** AI cost per ticket at ~2–4 LLM calls ≈ $0.01–0.05 with a mid-tier model — at $29/mo a server needs ~600+ AI-touched tickets/mo before margins hurt; cap AI usage on free tier only.

**Revenue math:** 10 servers = $290/mo gross (~$247 after Discord's 15%). 25 servers ≈ $600/mo net. Churn insurance: annual plan at 2 months free once stable.

---
*Sequencing note: run Part B–C interviews during weeks 1–2 while building the Shopify staff-alerts app — the two don't compete for the same hours (interviews are evenings/async DMs). Decision point at the end of week 2 sets whether weeks 4+ include this build.*
