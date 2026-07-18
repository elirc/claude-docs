# Plan 1 — Project-First / Hands-On

**Goal:** Basic JS coder → mid-level SWE productive on real CRUD codebases (with AI assistance on the job).
**Style:** Build first, learn theory when you hit a wall. Reading/videos assigned as reinforcement, never as prerequisite.
**Stack:** TypeScript, Node/Express, Next.js + React, Postgres, Redis, Docker, GitHub Actions.
**Timeline:** 16 weeks, full-time (40+ hrs/wk).

## The Core Mechanic

You don't learn from tutorials. You get dropped into codebases the LLM builds for you, the way a new hire gets dropped into a company repo. Each phase:

1. **LLM builds** a real-world project (full specs below) — production-grade, not toy-grade: tests, migrations, CI, error handling, the works.
2. **LLM writes onboarding docs** for it: README, ARCHITECTURE.md, a guided codebase tour, and inline comments explaining *why*, not *what*.
3. **You onboard** — read the tour, run it locally, trace requests through the code.
4. **You do tickets** — the LLM writes realistic Jira-style tickets (bugs, features, refactors) and you ship them on branches with PRs. The LLM reviews your PRs like a senior engineer.
5. **Theory on demand** — every time you're blocked or confused, that's the trigger for a reading/video assignment (list below), then back to the code.

### Prompt templates you'll reuse constantly

- **Build:** "Build [project spec]. Production quality: TypeScript strict mode, layered architecture, Postgres migrations, integration + unit tests, seed data, Docker Compose, GitHub Actions CI. Include realistic imperfections a 3-year-old codebase would have."
- **Onboard:** "You are the tech lead onboarding a junior engineer to this codebase. Write ARCHITECTURE.md, a CODEBASE_TOUR.md that walks through one full request lifecycle, and a GLOSSARY.md of every pattern/library used and why it was chosen over alternatives."
- **Ticket:** "Act as my engineering manager. Write me a ticket of [difficulty] touching [area]. Include acceptance criteria and nothing else — no hints."
- **Review:** "Review my PR diff as a strict senior engineer. Flag correctness, naming, missing tests, edge cases, and anything a real reviewer would block on. Don't fix it for me."
- **Explain:** "I don't understand [thing] in this codebase. Explain it using this codebase's actual code as the example, then link the general concept."

**Rule of the whole plan:** the LLM writes code for *new* codebases and reviews yours — but during ticket work, **you type the fix**. AI-on-the-job means directing and verifying AI output, so in Phase 3+ you'll also practice delegating tickets to the LLM and reviewing *its* diffs.

---

## Phase 1 — Foundations Through a Small Real App (Weeks 1–3)

**Codebase #1: "LinkLoft"** — a bookmark manager SaaS. Express + TS API, React frontend, Postgres, auth (sessions), CRUD for bookmarks/tags/collections, pagination, search.

Week 1: Onboard. Run it, break it on purpose (kill the DB, corrupt a migration, delete a middleware), fix it. Trace one request from browser → route → service → SQL → response and write your own doc of the trace; have the LLM grade the doc.

Week 2: Tickets. 8–10 small tickets: add an endpoint, fix an N+1 query, add validation, write missing tests, add a DB index and prove it helped with `EXPLAIN`.

Week 3: Feature. Ship "shared collections" end to end: schema migration, API, UI, tests, PR. LLM reviews hard; iterate until approved.

**Reading/video supplements (assign when relevant, ~5 hrs/wk):**
- TypeScript: official TS Handbook (as reference), Matt Pocock's Total TypeScript free articles/videos
- Event loop: Jake Archibald, "In the Loop" (JSConf.Asia) — watch when async confuses you
- HTTP: MDN "An overview of HTTP" + "HTTP caching"
- SQL: postgresqltutorial.com through joins/aggregates; use-the-index-luke.com when you hit the index ticket
- Git: Learn Git Branching (interactive) + Pro Git ch. 2–3

**Exit criteria:** You can clone an unfamiliar small repo, get it running, trace any endpoint, and ship a reviewed PR without hand-holding.

## Phase 2 — The Big Codebase (Weeks 4–8)

**Codebase #2: "Crewbill"** — multi-tenant project-management + invoicing SaaS. This is the centerpiece: Next.js app + separate Node API, Postgres with multi-tenancy, JWT auth + RBAC (owner/admin/member), Stripe-style billing (stubbed provider), background jobs (BullMQ + Redis) for emails and PDF invoice generation, file uploads to S3-compatible storage, audit logs, webhooks, ~60+ files, real test suite.

Week 4: Full onboarding, same drill as Phase 1 but bigger. Deliverable: your own ONBOARDING_NOTES.md, graded by the LLM against the real architecture.

Weeks 5–7: Sprint simulation. LLM acts as EM: plans 3 one-week sprints of mixed tickets (2 features, 2 bugs, 1 refactor, 1 "investigate this flaky test" per sprint). Every ticket = branch → PR → review → merge. Bugs are planted realistically (race condition in job processing, tenant-isolation leak, timezone bug in invoices).

Week 8: Ship a vertical feature solo: "recurring invoices" — schema, jobs, API, UI, emails, tests, feature flag.

**Supplements:**
- Auth: "The Copenhagen Book" (lucia-auth author) on sessions/JWT tradeoffs; OWASP Top 10 overview
- Multi-tenancy & schema design: read Crewbill's own SCHEMA_DECISIONS.md (have LLM write it), then a ByteByteGo video on multi-tenancy
- Background jobs/queues: Hussein Nasser's queueing videos; BullMQ docs
- Twelve-Factor App (all 12, they'll finally make sense now)
- Testing: Kent C. Dodds, "The Testing Trophy" + "Write tests. Not too many. Mostly integration."

**Exit criteria:** You can pick up an arbitrary ticket in a 60+ file codebase and ship it in 1–2 days with a passing review.

## Phase 3 — Working Like an Engineer (Weeks 9–13)

Still in Crewbill, plus **Codebase #3: "HelpDeck"** — a deliberately *legacy* help-desk app: JS (not TS), callback-style code in places, thin tests, outdated deps, inconsistent conventions. LLM writes it warts-and-all with no onboarding docs.

Week 9: Cold-read HelpDeck. *You* write the onboarding docs; LLM grades them. This is the single highest-value exercise in the plan — reading legacy code is the job.

Week 10: Legacy work. Fix 4 bugs in HelpDeck without refactoring beyond the blast radius. Then do one safe incremental refactor with tests-first (characterization tests).

Week 11: DevOps week. Dockerize HelpDeck, add CI (lint/test/build), deploy both apps to a real host (Fly.io/Railway/Render), add health checks, structured logging (pino), and error tracking (Sentry free tier). Break prod on purpose; do a mock incident + postmortem doc.

Week 12: AI-delegation week. For every Crewbill ticket this week, have the LLM write the implementation; your job is *only* to review, test, catch its bugs (LLM plants some), and iterate the prompts. This is the on-the-job AI skill, trained explicitly.

Week 13: Data week. Write a gnarly migration (backfill + zero-downtime pattern), optimize 3 slow queries with `EXPLAIN ANALYZE`, add Redis caching with proper invalidation to one hot endpoint.

**Supplements:**
- Legacy code: key ideas from "Working Effectively with Legacy Code" (summaries + LLM discussion; full book optional)
- Debugging: Julia Evans' debugging zine/blog posts
- Migrations: PlanetScale/strong_migrations blog posts on zero-downtime migrations
- Observability: any "logs vs metrics vs traces" primer; Sentry docs
- CI/CD: GitHub Actions official guide

**Exit criteria:** You can onboard yourself to an undocumented legacy repo, ship safely in it, deploy and monitor a service, and productively supervise an LLM doing implementation work.

## Phase 4 — Judgement & Job-Readiness (Weeks 14–16)

Week 14: Architecture judgement. LLM presents 6 design decisions from Crewbill/HelpDeck with 2–3 alternatives each (monolith vs services, JWT vs sessions, queue vs cron, SQL vs NoSQL for a feature, REST vs tRPC, cache strategies). For each: you argue a position in writing, LLM steelmans the other side, you revise. Keep these as a DECISIONS.md portfolio piece.

Week 15: Capstone under pressure. LLM specs a new medium-size app (e.g., booking system with availability logic). You build it in one week *directing* the LLM heavily but owning architecture, review, tests, and deploy. Then LLM red-teams it: security review, load questions, edge cases.

Week 16: Package it. Polish 2 repos for public GitHub (real READMEs, CI badges, deployed demos). LLM runs 3 mock interviews: a codebase walkthrough, a practical debugging session on a repo you've never seen, and a systems-design-for-CRUD conversation. Write a one-page "how I work with AI" doc — differentiator in interviews.

**Exit criteria = the actual bar:** Given a strange repo and a vague ticket, you can scope it, ask the right questions, ship it with tests, and defend your choices in review.

---

## Weekly Rhythm (all phases)

- 5–6 hrs/day in the code (tickets, PRs, reviews)
- 1 hr/day assigned reading/video *tied to that day's blocker*
- 30 min/day: write a daily engineering log (what broke, what you learned) — the LLM quizzes you from it every Friday
- Friday: retro with the LLM — it lists your recurring weaknesses and adjusts next week's tickets to target them

## What "mid-level" means here (your checklist)

Ships features end-to-end without step-by-step guidance; writes tests by default; reads unfamiliar code faster than writing new code; knows when to ask vs dig; can review others' (or AI's) code and catch real bugs; understands the deploy/runtime story of what they ship; makes reasonable tradeoff arguments. Every phase's exit criteria maps to these.
