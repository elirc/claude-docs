# Production Code Best Practices — JS / TS / React / Node / Agentic Engineering

A reference for what mid/senior JS devs are actually expected to know and do. Companion to the learning plans: treat every item as a checklist when reviewing your own (or AI-written) code.

---

## 1. JavaScript

### Language habits

- `const` by default, `let` when reassignment is required, never `var`.
- Strict equality (`===`) always. Know the two idiomatic exceptions people allow (`== null` to catch null+undefined) and pick one team convention.
- Prefer expressions over mutation: spread (`{...obj, x: 1}`), `map/filter/reduce`, `Array.from`, optional chaining (`?.`), nullish coalescing (`??` — know how it differs from `||`: `0` and `''` are valid values).
- Use `Object.freeze`/immutability by convention, not paranoia. Don't mutate function arguments — it's the #1 source of spooky action at a distance.
- Modules: ESM (`import/export`) everywhere. Know that CJS/ESM interop is still a real pain point (default export mismatches, `require` of ESM packages) — this bites in tooling and old deps.
- Know your data structures: `Map` over object-as-dictionary when keys are dynamic; `Set` for membership; understand shallow vs deep copy (`structuredClone` for deep).
- Dates: never hand-roll date math. Use `Temporal` (now standard) or a library (date-fns/Luxon). Store UTC, convert at the edge, always be explicit about timezone. Timezone bugs are a rite of passage — skip the rite.
- Numbers: floats lie (`0.1 + 0.2`). Money = integer cents or a decimal library, never floats. `BigInt` for IDs that exceed 2^53.

### Async — the section that separates juniors from mids

- `async/await` everywhere; `.then` chains only when composing.
- **Every awaited call can throw.** Decide at each layer: handle, translate, or let it propagate. Never `catch` and silently continue.
- Unhandled rejections crash Node processes (since v15). Never fire-and-forget a promise without `.catch` — if you truly want fire-and-forget, make it explicit (`void doThing().catch(log)`).
- `Promise.all` for parallel independent work; `Promise.allSettled` when partial failure is acceptable; `Promise.race`/`AbortController` for timeouts. Sequential `await` in a loop is the classic accidental performance bug — know when it's actually required (ordering, rate limits).
- Understand the event loop well enough to answer: why does a CPU-heavy loop freeze the server? What's the difference between microtasks and macrotasks? When does `await` yield? (Jake Archibald's "In the Loop" covers this.)
- Concurrency control: unbounded `Promise.all` over 10k items will exhaust connections/memory. Use batching or a limiter (`p-limit`).

### Error handling

- Throw `Error` (or subclasses), never strings. Preserve stack traces; use `cause` (`new Error('ctx', { cause: err })`) when wrapping.
- Distinguish **operational errors** (expected: validation failure, not-found, timeout — handle them) from **programmer errors** (bugs: undefined is not a function — crash loudly, fix the code). Don't try to "recover" from bugs.
- Custom error classes with machine-readable codes (`AppError` with `code`, `statusCode`) beat string matching on messages.

### Footguns every reviewer checks for

Floating promises; mutation of shared state; `for...in` on arrays; truthiness checks that reject `0`/`''`; closures capturing loop variables; relying on object key order; `JSON.parse` without try/catch; `parseInt` without radix awareness; regex-based parsing of things that need real parsers (HTML, URLs — use `URL`).

---

## 2. TypeScript

### Non-negotiable config

- `"strict": true` — non-negotiable in production. Add `noUncheckedIndexedAccess` (array/record access returns `T | undefined` — catches a huge class of bugs) and `noImplicitOverride`, `exactOptionalPropertyTypes` where the team can bear it.
- No `any`. `unknown` is the honest type for "I don't know yet" — it forces narrowing before use. `any` disables the type checker at that spot *and everywhere the value flows*. `as` casts are a smell; each one is a place the compiler was overruled by a human who might be wrong.
- Treat compiler errors as design feedback, not obstacles. If typing something is agonizing, the design is usually wrong.

### Type design

- **Model states so illegal states are unrepresentable.** Discriminated unions over boolean flags:
  `type Fetch<T> = {status:'idle'} | {status:'loading'} | {status:'ok'; data:T} | {status:'error'; error:AppError}` — now you can't access `data` while loading. This one idea does more for correctness than any lint rule.
- `type` vs `interface`: pick a convention (common: `type` by default, `interface` for public/extendable contracts). Not worth fighting over; consistency is the point.
- Prefer narrow input types and precise return types on public functions; let inference handle internals. Don't annotate what TS already infers.
- Generics: use them to *preserve* type information through a function, not to show off. If a generic parameter is used once, you probably don't need it.
- Utility types you must be fluent in: `Partial`, `Pick`, `Omit`, `Record`, `ReturnType`, `Awaited`, `Extract/Exclude`, `satisfies` (validate a value against a type *without* widening it), `as const`.
- Branded/opaque types (`type UserId = string & { __brand: 'UserId' }`) prevent passing an `OrderId` where a `UserId` goes — cheap insurance in CRUD apps full of string IDs.

### The boundary rule (the most important TS idea)

Compile-time types are erased at runtime. **Every piece of data crossing a boundary — HTTP body, env var, DB row, queue message, LLM output, `JSON.parse` — is `unknown` until validated.** Use a runtime schema library (Zod is the default; Valibot/ArkType are fine) to parse at the edge and *derive* the static type from the schema (`z.infer`). One source of truth, validated at runtime, typed at compile time. Typing an API response with `as ApiResponse` is a lie waiting to page you.

### Ecosystem hygiene

Type your env config once at startup (fail fast on missing vars). Generate types from your DB (Kysely/Drizzle/Prisma) and from OpenAPI specs rather than hand-mirroring. Keep `tsconfig` strictness consistent across packages in a monorepo. Know that `tsc --noEmit` in CI is a test suite you get for free.

---

## 3. React

### Modern component model

- Function components + hooks only. Components should be small, named, and mostly *dumb* — push logic into hooks and plain functions you can test without rendering.
- **Rendering is a pure function of props + state.** No side effects in the render body. If you take one mental model from React, take this.
- Composition over configuration: children and slots beat 15-prop mega-components. Lift state only as high as it needs to go; colocate it as low as possible.
- Keys: stable identity, never array index for dynamic lists (causes state bleeding between rows).

### State — most React bugs are state-category mistakes

Classify every piece of state and store it in the right place:

- **Server state** (data from your API): don't hand-roll with `useEffect` + `useState`. Use TanStack Query or SWR (or RSC/loaders in a framework) — they own caching, revalidation, dedupe, and loading/error states. The `useEffect`-fetch pattern in interviews is a red flag in production.
- **URL state** (filters, tabs, pagination): put it in the URL. Shareable, back-button-friendly, survives refresh.
- **Form state**: React Hook Form (or framework actions) + Zod resolver. Don't `useState` every field.
- **Local UI state**: `useState`/`useReducer`.
- **Global client state** (rare after removing the above): Zustand/Jotai/Context. Most apps that "need Redux" actually had misclassified server state.
- Derive, don't sync: if a value can be computed from existing state/props, compute it in render — don't mirror it into another `useState` with an effect.

### Effects — the most misused API

`useEffect` is for synchronizing with *external systems* (subscriptions, DOM APIs, analytics), not for reacting to state changes. "You Might Not Need an Effect" (react.dev) is mandatory reading. Every effect needs: correct dependency array (fix the lint error, don't silence it), cleanup function, and an answer to "what external thing is this synchronizing with?" — if none, delete it.

### Server components & frameworks (the current era)

- Know the RSC model: Server Components render on the server with data access and no JS shipped; Client Components (`'use client'`) handle interactivity. Data flows down; server actions/mutations flow up. Understand what runs where and what serializes across the boundary.
- Default to server rendering for data-heavy pages; reach for client components at the interactivity leaves.
- Understand hydration errors — what causes them (server/client render mismatch: dates, random, browser-only APIs) and how to fix them properly.

### Performance

Measure first (React DevTools Profiler). The usual real fixes, in order: fix waterfalls (parallelize fetches), virtualize long lists, code-split routes, memoize only proven-hot paths (`memo`/`useMemo`/`useCallback` are optimizations, not hygiene — the React Compiler is making manual memoization increasingly obsolete). Premature memoization clutters code and hides bugs.

### Quality bar

- Accessibility is not optional: semantic HTML first, labels on inputs, keyboard navigation, focus management in modals. eslint-plugin-jsx-a11y in CI.
- Testing: React Testing Library — test behavior the user sees, query by role/label, avoid testing implementation details. A few Playwright E2E flows over an ocean of shallow unit tests.
- Error boundaries around routes/widgets; suspense boundaries with meaningful fallbacks; every async UI needs designed loading, empty, and error states — that's the difference between demo and production.

---

## 4. Node & APIs

### Architecture

- **Layered, boring, consistent**: routes/controllers (HTTP concerns only) → services (business logic, framework-agnostic) → data access (queries). The rule that keeps codebases sane: *controllers never touch the DB; services never touch `req`/`res`.*
- Structure by feature/domain (`/invoices`, `/users`), not by kind (`/controllers`, `/models`) once past trivial size.
- Dependency direction: business logic depends on abstractions, not on Express or Prisma specifically. You don't need full hexagonal ceremony — you need to be able to test a service without an HTTP server.
- Config: env vars only (12-factor), validated with a schema at boot, one typed `config` module. No `process.env` sprinkled through the code. Fail fast at startup, not at 3am on first use.

### API design (REST, done properly)

- Resources are nouns, plural (`/invoices/:id`); verbs come from methods. Nested one level max.
- Correct semantics: 200/201/204 vs 400 (client's fault, say why) vs 401 (who are you) vs 403 (you can't) vs 404 vs 409 (conflict) vs 422 (validation, if you distinguish) vs 5xx (your fault, say nothing sensitive). GET is safe and cacheable; PUT/DELETE idempotent; POST isn't — provide **idempotency keys** for anything money-shaped.
- Consistent error envelope across the whole API: `{ error: { code, message, details? } }` with machine-readable codes. Consider RFC 9457 (Problem Details).
- Pagination from day one on every list endpoint (cursor-based for anything that grows; offset acceptable for admin screens). Filtering/sorting via query params with an allowlist.
- Version via URL (`/v1/`) or header — pick one, and treat breaking changes as a last resort: additive evolution first.
- Document with OpenAPI; generate the client types from it. An undocumented API is a private one.

### The request pipeline (every endpoint, every time)

Validate input at the edge (Zod on params/query/body — reject, don't sanitize-and-hope) → authenticate (who) → authorize (may they touch *this specific resource* — the missing `WHERE tenant_id = ?` / IDOR check is the most common real-world vuln in CRUD apps) → do the work in a service → map domain errors to HTTP in one central error middleware. No `try/catch` boilerplate in every handler; async errors flow to the error middleware.

### Security (OWASP-shaped)

Parameterized queries only (the ORM does this — don't string-build SQL, ever); hash passwords with argon2/bcrypt; short-lived access tokens + rotation if using JWTs (and know why sessions are often the better default); `helmet` for headers; strict CORS (explicit origins, not `*` with credentials); rate limiting on auth and expensive endpoints; never log secrets/tokens/passwords; dependency auditing in CI (`npm audit`/Socket/Snyk); secrets in a secret manager, not in the repo — one leaked `.env` in git history is forever.

### Data layer

- Migrations are code: versioned, reviewed, reversible-in-principle, run by CI/CD, never hand-edited on prod. Know the zero-downtime dance (expand → backfill → contract).
- Transactions around any multi-write invariant. Know your ORM's transaction API and its pitfalls (e.g., forgetting to pass the tx client to one query inside the block).
- N+1 is the classic ORM disease — detect it (query logging in dev) and fix with joins/includes/dataloaders.
- Indexes for every query pattern you actually run; verify with `EXPLAIN ANALYZE`. Every unindexed foreign key is a future incident.
- Constraints in the database (NOT NULL, UNIQUE, FKs, CHECKs) — the DB is the last line of defense and the only one that survives every code path, including the bug you haven't written yet.

### Operations

- Structured JSON logging (pino) with request IDs propagated through the stack; log levels that mean something. `console.log` is for local dev only.
- Health endpoints (`/healthz` liveness, readiness that checks deps); graceful shutdown (stop accepting, drain in-flight, close DB pool) — orchestrators send SIGTERM and you must handle it.
- Error tracking (Sentry) + basic metrics (latency, error rate, throughput) from day one. If you can't see it, it's down.
- The event loop is the scaling constraint: keep handlers non-blocking; push CPU work (PDF gen, image resize) and slow side effects (email) to background jobs (BullMQ) with retries, backoff, and **idempotent handlers** (every queue is at-least-once; your consumer WILL see duplicates).
- Timeouts on every outbound call (HTTP, DB) — the default of "wait forever" turns a slow dependency into your outage. Retries with backoff + jitter, only on idempotent operations.

### Testing strategy

Integration tests against a real database (Testcontainers or docker-compose in CI) are the backbone for CRUD services — they catch what unit tests structurally can't (SQL, serialization, middleware order). Unit-test pure business logic. A handful of E2E smoke tests. Mock only true externals (payment provider, email). Test the error paths — the happy path is the easy 20%.

---

## 5. Agentic Engineering (Claude Code and friends)

The job in 2026 isn't "can AI write code" — it's orchestrating AI to ship production code, with you as the accountable engineer at every gate. The converged loop: **research → plan → execute → verify → review → ship.**

### The prime constraint: context

Everything the agent reads — files, command output, your messages — fills a context window, and performance degrades as it fills. Most best practices are context management in disguise:

- `/clear` between unrelated tasks. The "kitchen sink session" is the #1 failure mode.
- After two failed corrections on the same issue, stop correcting: `/clear` and write a better prompt incorporating what you learned. A clean session with a good prompt beats a long session full of failed attempts.
- Delegate exploration to **subagents** ("use a subagent to investigate how auth handles token refresh") — they read the files in their own context and report a summary back, keeping your main session clean for the actual change.
- Use checkpoints/`/rewind` to undo agent work and try a different approach cheaply; treat risky attempts as disposable.

### Explore → plan → code

Don't let the agent jump straight to implementation on non-trivial work. Use plan mode: have it read the relevant code and produce a plan you *edit* before execution. Skip planning for one-sentence diffs (typos, log lines) — plan mode has overhead. Plan when scope is uncertain, multiple files change, or the code is unfamiliar. For big features, invert it: have the agent **interview you** first and write a spec (SPEC.md), then execute the spec in a fresh session.

### Verification is the whole game

An agent stops when the work *looks* done. Without a check it can run, you are the verification loop and every mistake waits for you. So: give every task a machine-checkable definition of done — a test suite, a build exit code, a lint pass, a script diffing output against a fixture, a screenshot compared to a design. Ask for **evidence, not assertions**: the test output, the command run and its result. Escalate rigor with the autonomy: for unattended runs, use stop-hooks/goal conditions that block completion until the check passes, and an **adversarial review** — a fresh-context subagent that sees only the diff and the requirements (not the reasoning that produced them) and reports gaps. Caveat: a reviewer told to find gaps will find some; scope it to correctness, not style, or you'll over-engineer.

### CLAUDE.md — persistent context, ruthlessly pruned

A file the agent reads every session: build/test commands it can't guess, style rules that differ from defaults, repo etiquette, gotchas. Keep it short (rule of thumb: if removing a line wouldn't cause mistakes, remove it) — bloated CLAUDE.md files get ignored, and important rules drown. Check it into git; treat it like code: prune when the agent misbehaves, test changes by watching behavior. Exclude anything the agent can infer by reading code.

### The extension toolkit — know which tool for which job

- **Skills** (`.claude/skills/*/SKILL.md`): reusable domain knowledge or workflows, loaded on demand ("our API conventions", "/fix-issue 1234"). Use for anything relevant *sometimes* — keeps CLAUDE.md lean.
- **Subagents** (`.claude/agents/*.md`): isolated context + restricted tools for delegation — investigation, security review, verification. Use for parallelism and context isolation.
- **Hooks**: deterministic scripts at workflow points (run eslint after every edit, block writes to `/migrations`). CLAUDE.md is advisory; hooks are guaranteed. Use for rules with zero acceptable exceptions.
- **MCP servers / CLI tools**: prefer CLIs (`gh`, `aws`, `sentry-cli`) — most context-efficient. MCP for tools without good CLIs (Figma, issue trackers, DBs).
- **Permissions**: allowlist known-safe commands, sandbox for isolation, auto-mode classifiers for reduced interruptions. Scope tools tightly (`--allowedTools`) for anything unattended.

### Working style that ships

- Treat the agent like a very fast junior engineer: clear constraints, demanded plan, enforced tests, gated changes. Tell it where to look, what not to touch, how to prove success, when to stop.
- Precise prompts beat corrections: name files (`@src/auth/session.ts`), point at existing patterns to follow ("do it like HotDogWidget.php"), state constraints ("no new deps"), describe the symptom + likely location + definition of fixed.
- Course-correct *early* — interrupt the moment it veers, don't let it finish a wrong approach.
- Scale horizontally once one session works: parallel sessions in git worktrees; Writer/Reviewer pattern across two sessions (fresh context reviews better — no bias toward code it just wrote); test-writer vs implementer; headless mode (`claude -p`) in CI and for fan-out migrations (script a loop over 2,000 files, test the prompt on 3 first).
- **You own the code.** Every AI line merges under your name. The senior skill is exactly the reviewer skill: reading diffs critically, catching architecture violations (a route reaching past the service layer into the DB), spotting missing edge cases and tests, and knowing when the plausible-looking answer is wrong. The other four sections of this doc are that rubric.

### Failure patterns (recognize these in yourself)

Kitchen-sink sessions; correcting in circles instead of restarting; over-stuffed CLAUDE.md; trusting plausible-looking output without verification ("if you can't verify it, don't ship it"); unscoped "investigate X" that fills context with hundreds of files; letting reviewer-agents drive over-engineering; and vibe-merging — shipping a diff you couldn't explain in review.

---

## Sources (agentic engineering section)

- [Best practices for Claude Code — official docs](https://code.claude.com/docs/en/best-practices)
- [claude-code-best-practice (GitHub, with input from Boris Cherny)](https://github.com/shanraisshan/claude-code-best-practice)
- [Claude Code Best Practices: 12 Patterns Agentic Engineers Use](https://levelup.gitconnected.com/claude-code-best-practices-12-patterns-agentic-engineers-use-65264e3eb919)
- [How Claude Code is used in practice — Anthropic](https://www.anthropic.com/research/claude-code-expertise)
- [Claude Code Workflow: Best Practices That Ship Code](https://dev.to/galian/claude-code-workflow-best-practices-that-ship-code-na)
- [Claude Code agentic workflow patterns — MindStudio](https://www.mindstudio.ai/blog/claude-code-agentic-workflow-patterns)
