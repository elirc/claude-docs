# Plan 2 — Socratic / Dialogue-Driven

**Goal:** Basic JS coder → mid-level SWE productive on real CRUD codebases (with AI assistance on the job).
**Style:** Learn through interrogation. The LLM builds real codebases and teaches by *asking you questions* about them — quizzes, code-review debates, debugging interrogations — rather than lecturing. Readings/videos assigned to close the gaps the dialogue exposes.
**Stack:** TypeScript, Node/Express, Next.js + React, Postgres, Redis, Docker, GitHub Actions.
**Timeline:** 16 weeks, full-time (40+ hrs/wk).

## The Core Mechanic

Same skeleton as any serious plan — the LLM generates production-grade codebases with onboarding docs, you work tickets in them — but here **every learning moment is a conversation, and you talk first.** The LLM never explains something you haven't first attempted to explain yourself. Wrong answers are the curriculum: each one triggers a follow-up question chain until you self-correct, *then* a reading assignment to cement it.

### The standing system prompt (use for the whole program)

> "You are my Socratic engineering mentor. You've built this codebase; I'm the new hire. Never explain a concept before asking me to explain it first. When I'm wrong, don't correct me — ask the question that exposes the flaw. When I'm right, push one level deeper ('and why is that safe under concurrency?'). End each session by listing my knowledge gaps and assigning one article or video per gap. Keep a running scorecard of my weak areas and interrogate them again days later without warning."

### Session types (your daily toolkit)

- **Codebase interrogation:** LLM picks a file/flow and grills you: "What happens if this query returns 10k rows? Why is this middleware ordered before that one? What breaks if we remove this transaction?"
- **Explain-back onboarding:** You read the LLM's ARCHITECTURE.md, then must re-explain the system to the LLM *from memory* while it pokes holes.
- **PR defense:** You submit a PR; the LLM reviews only by asking questions ("What did you consider and reject here? What's your test *not* covering?"). PR merges only when you've defended or fixed every point.
- **Reverse review:** LLM writes a diff with 3–6 planted flaws (bug, security hole, missing edge case, bad naming, perf issue). You review it; it defends its bad code and you must win the argument.
- **Debugging interrogation:** LLM plants a bug and reveals only symptoms ("users report invoices off by one day"). It answers only questions you ask, like a user/log would. Trains hypothesis-driven debugging.
- **Prediction drills:** Before running anything — "What will this migration do to existing rows? What status code comes back? What does `EXPLAIN` show?" Predict, run, reconcile.
- **Friday viva:** Weekly 45-min oral exam drawn from your scorecard's weak areas.

---

## Phase 1 — Foundations Under Cross-Examination (Weeks 1–3)

**Codebase #1: "LinkLoft"** — bookmark manager SaaS (Express+TS API, React, Postgres, session auth, CRUD, pagination, search). LLM builds it with full onboarding docs.

- Week 1: Explain-back onboarding on the whole app. Daily codebase interrogations on: request lifecycle, async/await and the event loop, middleware, SQL joins, sessions. Prediction drills before every script run.
- Week 2: 8–10 small tickets, each closed with a PR defense. Two debugging interrogations (planted N+1 query; broken cookie config).
- Week 3: Ship "shared collections" feature end-to-end. Full PR defense plus a design pre-interrogation *before* you code: "How will you model this? What are two alternatives? Why not them?"

**Supplements (assigned per exposed gap, ~5 hrs/wk):** TS Handbook + Total TypeScript articles; Jake Archibald "In the Loop"; MDN HTTP overview + caching; postgresqltutorial.com; use-the-index-luke.com; Learn Git Branching; Pro Git ch. 2–3.

**Exit criteria:** You can verbally walk any endpoint of a small codebase end-to-end and survive 10 minutes of "why?" follow-ups without contradiction.

## Phase 2 — The Big Codebase, Deposed Daily (Weeks 4–8)

**Codebase #2: "Crewbill"** — multi-tenant project-management + invoicing SaaS: Next.js frontend, Node API, Postgres multi-tenancy, JWT + RBAC, stubbed billing provider, BullMQ/Redis background jobs (emails, PDF invoices), S3-style uploads, audit logs, webhooks, 60+ files, real tests.

- Week 4: Onboarding by deposition. LLM's docs cover 80% of the system; the other 20% you must discover and explain back unprompted ("What did the docs *not* tell you that matters?").
- Weeks 5–7: Sprint simulation (LLM as EM): 3 sprints × (2 features, 2 bugs, 1 refactor, 1 flaky-test investigation). Every PR is a defense; every bug is a debugging interrogation; one reverse review per week. Planted realism: tenant-isolation leak, job race condition, timezone bug.
- Week 8: Solo vertical feature — "recurring invoices" (schema, jobs, API, UI, emails, tests, feature flag) — preceded by a one-hour design viva and closed by a merciless PR defense.

**Supplements:** The Copenhagen Book (sessions vs JWT); OWASP Top 10; ByteByteGo multi-tenancy video; Hussein Nasser on queues; Twelve-Factor App; Kent C. Dodds "Testing Trophy."

**Exit criteria:** In a 60+ file codebase, you can defend any PR you ship — tradeoffs, edge cases, test strategy — against sustained senior-level questioning.

## Phase 3 — Engineering Judgement via Argument (Weeks 9–13)

Add **Codebase #3: "HelpDeck"** — deliberately legacy: plain JS, patchy tests, callbacks, outdated deps, no docs.

- Week 9: Cold-read deposition. You explore HelpDeck and the LLM interrogates your growing mental model daily; you finish by writing its onboarding docs, which the LLM attacks question-by-question.
- Week 10: Legacy tickets. Fix 4 bugs with minimal blast radius; each fix defended ("Why not refactor this while you're here? What could your change break that your tests don't cover?"). One characterization-tests-first refactor.
- Week 11: DevOps week. Dockerize, add CI, deploy both apps (Fly.io/Railway/Render), logging (pino) + Sentry. Mock incident: LLM role-plays the pager and panicked stakeholders; answers only what you ask; you drive to root cause, then defend your postmortem.
- Week 12: AI-delegation week. LLM implements your Crewbill tickets; you review by interrogating *it* — flip the Socratic direction. It plants bugs; your review must catch them by asking the right questions of the diff. This is the on-the-job AI skill, trained explicitly.
- Week 13: Data week. Zero-downtime backfill migration, 3 query optimizations with `EXPLAIN ANALYZE`, Redis caching with invalidation — each preceded by prediction drills and closed by defense.

**Supplements:** Working Effectively with Legacy Code (key chapters/summaries); Julia Evans debugging posts; zero-downtime migration posts (PlanetScale/strong_migrations); logs-vs-metrics-vs-traces primer; GitHub Actions guide.

**Exit criteria:** You can debug from symptoms by asking the right questions, ship safely in undocumented legacy code, and rigorously review AI-written diffs.

## Phase 4 — The Long Cross-Examination (Weeks 14–16)

- Week 14: Design debates. Six recorded (written) debates on real decisions from your codebases: monolith vs services, JWT vs sessions, queue vs cron, REST vs tRPC, cache strategy, SQL modeling choices. You argue, LLM steelmans the opposite, you write the final ruling → DECISIONS.md portfolio piece.
- Week 15: Capstone under interrogation. New app spec (booking system with availability logic). You direct the LLM's implementation but must pass a design viva before coding and a red-team defense after (security, load, edge cases).
- Week 16: Package + mock interviews. Polish 2 repos for GitHub (READMEs, CI, deployed demos). Three vivas: codebase walkthrough, live debugging on an unseen repo, CRUD systems-design conversation. The LLM grades against a mid-level rubric and drills your two weakest areas one final time.

**Exit criteria = the bar:** You can defend any technical decision you make to a skeptical senior engineer — because you've done it every day for four months.

---

## Weekly Rhythm

- 4–5 hrs/day hands-on in the code (tickets, PRs)
- 1–2 hrs/day structured dialogue sessions (interrogations, defenses, drills)
- 30 min/day: write answers to yesterday's missed questions in your own words
- Friday: viva + scorecard review; LLM re-tests anything you got wrong 3+ days ago (spaced repetition, adversarial edition)

## What "mid-level" means here (your checklist)

Ships end-to-end without hand-holding; tests by default; reads code faster than writing it; catches real bugs in others'/AI's code; understands deploy/runtime; argues tradeoffs credibly. The Socratic format makes the last one your strongest suit — judgement is built by having to justify everything.
