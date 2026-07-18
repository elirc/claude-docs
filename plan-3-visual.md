# Plan 3 — Visual / Diagram-Heavy

**Goal:** Basic JS coder → mid-level SWE productive on real CRUD codebases (with AI assistance on the job).
**Style:** Every concept is anchored to a diagram of a *real codebase you're working in* — architecture maps, sequence diagrams, ERDs, state machines, deploy pipelines. You prove understanding by drawing, not just by talking. Readings/videos assigned to reinforce what the diagrams reveal.
**Stack:** TypeScript, Node/Express, Next.js + React, Postgres, Redis, Docker, GitHub Actions.
**Timeline:** 16 weeks, full-time (40+ hrs/wk).

## The Core Mechanic

The LLM builds production-grade codebases and onboards you — but its primary teaching medium is the **diagram**, generated as Mermaid (renders in GitHub/VS Code) or Excalidraw. Every codebase ships with a `/docs/diagrams/` folder, and every ticket you take starts and ends with one.

**The golden loop, applied everywhere:**

1. **See it** — LLM produces the diagram (e.g., sequence diagram of the login flow) with a prose walkthrough.
2. **Trace it** — you open the code side-by-side and annotate the diagram with file/line references.
3. **Draw it back** — days later, you redraw the diagram from memory; LLM diffs yours against reality and interrogates the gaps.
4. **Change it** — your ticket's PR must include the *updated* diagram, because real changes change the picture.

**The diagram set every codebase ships with:**

- C4-style context + container diagrams (system → services → components)
- ERD of the full schema, plus a "hot tables" close-up
- Sequence diagrams for the 5 most important flows (signup, auth'd request, payment, background job, webhook)
- State machines for anything stateful (invoice status, job lifecycle, subscription states)
- Deploy/infra map (containers, DNS, CDN, DB, queue) and the CI/CD pipeline as a flowchart
- A "map of the repo" — folder structure annotated with which layer each folder is

### Prompt templates

- **Build+map:** "Build [spec], production quality (TS strict, layered, migrations, tests, Docker, CI). Then generate the full diagram set as Mermaid in /docs/diagrams, each with a 200-word walkthrough tying it to specific files."
- **Zoom:** "Diagram what happens between [step A] and [step B] in more detail, down to function-call level, with file:line references."
- **Diff my drawing:** "Here's my from-memory Mermaid of [flow]. Diff it against the real code. List what I got wrong or missed, then ask me why each gap matters."
- **Ticket:** "Write me a realistic ticket touching [area]. Acceptance criteria include updating the affected diagrams."
- **Review:** "Review my PR as a senior engineer. Check the code AND whether my updated diagrams still match the code."

Tooling: VS Code + Mermaid preview extension; Excalidraw for freehand; keep every diagram in Git so diagram diffs show up in your PRs.

---

## Phase 1 — Small App, Full Picture (Weeks 1–3)

**Codebase #1: "LinkLoft"** — bookmark manager SaaS (Express+TS API, React, Postgres, session auth, CRUD, pagination, search), built with its complete diagram set.

- Week 1: Onboard via the diagrams. For each of the 5 core flows: see it → trace it (annotate with file:line) → draw it back next day. Break the app on purpose and mark *on the diagram* where it broke.
- Week 2: 8–10 small tickets (new endpoint, N+1 fix, validation, missing tests, index + `EXPLAIN`). Each PR includes updated diagrams. For the index ticket, draw the query plan before/after.
- Week 3: Ship "shared collections" end-to-end. Before coding: draw the proposed ERD change + sequence diagram; LLM critiques the drawing *before you write any code*. After: PR + diagram updates.

**Supplements (~5 hrs/wk, tied to that week's diagrams):** TS Handbook + Total TypeScript; Jake Archibald "In the Loop" (the best *visual* explanation of the event loop); MDN HTTP overview; "How DNS works" comic (howdns.works); postgresqltutorial.com; use-the-index-luke.com; Learn Git Branching (fully visual); ByteByteGo YouTube for one-concept-one-diagram reinforcement.

**Exit criteria:** You can redraw any LinkLoft flow from memory with <2 material errors, and every PR you ship keeps the diagrams true.

## Phase 2 — The Big Codebase as a Map (Weeks 4–8)

**Codebase #2: "Crewbill"** — multi-tenant project-management + invoicing SaaS: Next.js frontend, Node API, Postgres multi-tenancy, JWT + RBAC, stubbed billing, BullMQ/Redis jobs (emails, PDF invoices), S3-style uploads, audit logs, webhooks, 60+ files, real tests. Ships with ~15 diagrams including tenant-isolation map, RBAC permission matrix, and job-lifecycle state machine.

- Week 4: Onboarding cartography. Work through the diagram set top-down (context → containers → components → sequences). Deliverable: one hand-drawn "everything map" of Crewbill on a single page; LLM grades it.
- Weeks 5–7: Sprint simulation (LLM as EM): 3 sprints × (2 features, 2 bugs, 1 refactor, 1 flaky-test hunt). Rules: bugs get a "suspect region" circled on the diagram before you open code; features get a design diagram approved before coding; refactors get before/after component diagrams. Planted bugs (tenant leak, job race, timezone) are chosen because they're *visible in diagrams* — a missing tenant filter is a missing arrow.
- Week 8: Solo vertical feature — "recurring invoices" — starting from a state machine you design (draft → scheduled → generated → sent → paid/failed), through schema/jobs/API/UI/tests behind a feature flag.

**Supplements:** The Copenhagen Book (auth); OWASP Top 10 (map each to where Crewbill defends it — mark on diagram); ByteByteGo multi-tenancy + queue videos; Hussein Nasser on queues; Twelve-Factor App; Kent C. Dodds "Testing Trophy" (itself a diagram); a webhooks-lifecycle explainer.

**Exit criteria:** Given any Crewbill ticket, you can point to the affected components on the map before opening the code, and be right ~80% of the time.

## Phase 3 — Engineering Work, Diagrammed (Weeks 9–13)

Add **Codebase #3: "HelpDeck"** — deliberately legacy: plain JS, callbacks, thin tests, outdated deps, **no docs and no diagrams**.

- Week 9: Reverse-cartography. Cold-read HelpDeck and produce its diagram set *yourself* (this is the skill: turning unfamiliar code into a mental map). LLM diffs your diagrams against the code and interrogates gaps.
- Week 10: Legacy tickets. Fix 4 bugs with minimal blast radius — draw the blast radius first, literally circle it. One characterization-tests-first refactor with before/after diagrams.
- Week 11: DevOps week. Dockerize, CI pipeline (drawn as a flowchart first, then implemented), deploy both apps (Fly.io/Railway/Render), pino logging + Sentry. Mock incident: you get symptoms and must mark hypotheses on the infra map, then investigate in hypothesis order. Postmortem includes a timeline diagram.
- Week 12: AI-delegation week. LLM implements your Crewbill tickets; you review its diffs *against the diagrams* — does the change respect the architecture? It plants violations (a route reaching directly into the DB, skipping the service layer) that are obvious on the map and easy to miss in a diff. This is the on-the-job AI-supervision skill.
- Week 13: Data week. Zero-downtime backfill migration (draw the multi-step deploy dance first), 3 query optimizations with `EXPLAIN ANALYZE` (visualize plans with explain.dalibo.com), Redis caching with an invalidation-flow diagram.

**Supplements:** Working Effectively with Legacy Code (key ideas); Julia Evans zines (debugging, networking — the most visual engineering material in existence); zero-downtime migration posts; logs/metrics/traces primer; GitHub Actions guide.

**Exit criteria:** You can map an undocumented repo in ~2 days, plan changes by blast radius, and catch architecture violations in AI-written code on sight.

## Phase 4 — Judgement on the Whiteboard (Weeks 14–16)

- Week 14: Design debates, drawn. Six decisions (monolith vs services, JWT vs sessions, queue vs cron, REST vs tRPC, caching strategy, SQL modeling) — for each you draw both alternatives, annotate tradeoffs on the diagrams, and defend a ruling. → DECISIONS.md + diagram portfolio.
- Week 15: Capstone. New spec (booking system with availability logic). You produce the full diagram set *first*, get it critiqued, then direct the LLM's implementation against your own architecture. Red-team review after (security, load, edge cases) — marked on your diagrams.
- Week 16: Package + interviews. Two polished public repos, each with its diagram set (this reads as unusually senior on GitHub). Three mock interviews: whiteboard walkthrough of your codebase, live mapping of an unseen repo, CRUD systems-design on a virtual whiteboard (the format real interviews use — you've been training it for 16 weeks).

**Exit criteria = the bar:** Handed a marker and an unfamiliar system, you can draw it, spot its risks, and defend a change plan — the literal shape of mid-level interviews and design reviews.

---

## Weekly Rhythm

- 5 hrs/day in the code (tickets, PRs, reviews) — diagrams bookending each ticket
- 1 hr/day supplements (readings/videos tied to the week's diagrams)
- 30 min/day: redraw one older diagram from memory (spaced repetition, visual edition); LLM diffs it
- Friday: map review — LLM picks 3 flows, you whiteboard them cold, gaps set next week's focus

## What "mid-level" means here (your checklist)

Ships end-to-end unaided; tests by default; reads unfamiliar code fast *because you map it*; catches real bugs in human/AI code; owns the deploy story; argues tradeoffs with pictures. The visual habit compounds: engineers who diagram are the ones trusted with design work.
