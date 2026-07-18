# Worked Examples — Junior to Mid/Senior

Companion to `production-code-best-practices.md`. Every principle there, shown as code here: the junior version, the production version, and *why* the difference matters. Read the bad version first and try to spot the problem before reading the fix — that's the reviewer muscle you're training.

---

## 1. JavaScript

### 1.1 The floating promise (the most common real-world async bug)

```js
// ❌ Junior: looks fine, works in dev, crashes prod
app.post('/signup', async (req, res) => {
  const user = await createUser(req.body);
  sendWelcomeEmail(user.email); // async, but not awaited or caught
  res.status(201).json(user);
});
```

Problems: (1) if `sendWelcomeEmail` rejects, that's an unhandled rejection — Node kills the process; (2) errors vanish silently until then; (3) reviewers can't tell if the missing `await` is intentional.

```js
// ✅ Production: fire-and-forget is fine — but make it EXPLICIT and SAFE
app.post('/signup', async (req, res) => {
  const user = await createUser(req.body);
  // intentionally not awaited: email must not block or fail the signup
  void sendWelcomeEmail(user.email).catch((err) =>
    logger.error({ err, userId: user.id }, 'welcome email failed'),
  );
  res.status(201).json(user);
});
```

Senior move: don't send email in the request at all — enqueue a job (see §4.7). The request path should do the minimum work needed to respond correctly.

### 1.2 Sequential awaits — the accidental 10x slowdown

```js
// ❌ 3 round trips, one after another (~300ms if each is 100ms)
const user = await getUser(id);
const orders = await getOrders(id);
const prefs = await getPrefs(id);
```

```js
// ✅ Independent work runs in parallel (~100ms)
const [user, orders, prefs] = await Promise.all([
  getUser(id),
  getOrders(id),
  getPrefs(id),
]);
```

But know when sequential is *correct*: when call N+1 needs call N's result, or when you're rate-limited. And know the next trap:

```js
// ❌ Unbounded parallelism: 50,000 rows = 50,000 simultaneous DB queries
await Promise.all(rows.map((row) => processRow(row)));

// ✅ Bounded concurrency
import pLimit from 'p-limit';
const limit = pLimit(10);
await Promise.all(rows.map((row) => limit(() => processRow(row))));
```

`Promise.all` also rejects on the *first* failure while the rest keep running. When partial failure is acceptable (batch import, notifications), use `allSettled` and report:

```js
const results = await Promise.allSettled(jobs);
const failed = results.filter((r) => r.status === 'rejected');
if (failed.length) logger.warn({ count: failed.length }, 'some jobs failed');
```

### 1.3 Timeouts — never wait forever

```js
// ❌ If the payment provider hangs, YOUR endpoint hangs, your pool drains,
// and a third-party slowdown becomes your outage.
const res = await fetch('https://api.payments.example/charge', opts);
```

```js
// ✅ Every outbound call gets a deadline
const res = await fetch('https://api.payments.example/charge', {
  ...opts,
  signal: AbortSignal.timeout(5_000),
});
```

Interview-grade understanding: which operations are safe to retry after a timeout? Only idempotent ones. A timed-out charge may have *succeeded* — retrying without an idempotency key double-charges (§4.7).

### 1.4 Error handling with context — the `cause` chain

```js
// ❌ Junior: swallow and continue (worst), or rethrow naked (loses context)
try {
  await syncInventory(sku);
} catch (e) {
  console.log(e); // logged... and then execution continues as if it worked
}
```

```js
// ✅ Translate at layer boundaries, preserve the original via `cause`
class AppError extends Error {
  constructor(code, message, { statusCode = 500, cause } = {}) {
    super(message, { cause });
    this.code = code;          // machine-readable: 'INVENTORY_SYNC_FAILED'
    this.statusCode = statusCode;
  }
}

async function syncInventoryForOrder(order) {
  try {
    await syncInventory(order.sku);
  } catch (err) {
    throw new AppError('INVENTORY_SYNC_FAILED',
      `inventory sync failed for order ${order.id}`,
      { statusCode: 502, cause: err });
  }
}
```

Now the log shows the business context AND the root cause stack. The rule: each layer either **handles** the error (has a real recovery), **translates** it (adds context, rethrows), or **lets it propagate**. `catch { console.log }` is none of these.

### 1.5 Money and float lies

```js
0.1 + 0.2;              // 0.30000000000000004
1000000.1 * 3;          // 3000000.2999999996 — an invoice that's off by a cent

// ✅ Integer cents, everywhere, converted only at display time
const priceCents = 1999;
const total = priceCents * qty;                    // exact
const display = (total / 100).toFixed(2);          // formatting only
```

Same category: `??` vs `||`. `pageSize || 50` silently turns a legitimate `0` or `''` into the default; `pageSize ?? 50` only defaults on `null`/`undefined`. In a CRUD API, `quantity: 0` and `discount: 0` are real values — `||` corrupts them.

---

## 2. TypeScript

### 2.1 Make illegal states unrepresentable

```ts
// ❌ Junior: boolean soup. What does {loading: true, error: 'x', data: [...]}
// mean? Nothing — but the type system allows it, so eventually it happens.
type State = {
  loading: boolean;
  error: string | null;
  data: Invoice[] | null;
};
```

```ts
// ✅ A discriminated union: exactly the 4 states that can exist, no others
type State =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: Invoice[] }
  | { status: 'error'; error: AppError };

function render(s: State) {
  switch (s.status) {
    case 'idle':    return null;
    case 'loading': return <Spinner />;
    case 'success': return <Table rows={s.data} />;   // data GUARANTEED here
    case 'error':   return <ErrorBox error={s.error} />;
    default: {
      const _exhaustive: never = s;  // compile error if a state is added later
      return _exhaustive;
    }
  }
}
```

Two senior tricks in one: the compiler forces you to handle every state, and the `never` check breaks the build when someone adds a fifth state and forgets this switch. This pattern applies far beyond fetching — order status, subscription lifecycle, wizard steps.

### 2.2 The boundary rule: parse, don't assert

```ts
// ❌ A lie the compiler can't catch. The API changed? You find out in prod.
const user = (await res.json()) as User;
```

```ts
// ✅ One schema = runtime validation + compile-time type, single source of truth
import { z } from 'zod';

const User = z.object({
  id: z.string().uuid(),
  email: z.string().email(),
  role: z.enum(['owner', 'admin', 'member']),
  createdAt: z.coerce.date(),
});
type User = z.infer<typeof User>;         // the static type is DERIVED

const user = User.parse(await res.json()); // throws with a precise message
// or, when you want to handle failure without exceptions:
const result = User.safeParse(await res.json());
if (!result.success) return handleBadUpstream(result.error);
```

Apply the same at every boundary. The one that saves the most 3am pages — env config validated at boot:

```ts
const Env = z.object({
  DATABASE_URL: z.string().url(),
  PORT: z.coerce.number().default(3000),
  STRIPE_KEY: z.string().min(1),
  NODE_ENV: z.enum(['development', 'test', 'production']),
});
export const env = Env.parse(process.env); // missing STRIPE_KEY? Crash NOW,
                                           // at deploy — not at first checkout.
```

### 2.3 `unknown` in catch blocks (a spot every codebase gets wrong)

```ts
// ❌ err is `unknown` — this doesn't compile under strict mode, and the
// common "fix" (err: any) throws away the safety exactly where bugs live
catch (err) { logger.error(err.message); }
```

```ts
// ✅ Narrow before use
catch (err) {
  if (err instanceof AppError) {
    logger.warn({ code: err.code }, err.message);   // known, operational
    throw err;
  }
  const message = err instanceof Error ? err.message : String(err);
  logger.error({ err }, `unexpected: ${message}`);  // unknown = bug
  throw new AppError('INTERNAL', 'internal error', { statusCode: 500, cause: err });
}
```

### 2.4 Branded IDs — free protection in ID-soup CRUD code

```ts
type UserId  = string & { readonly __brand: 'UserId' };
type OrderId = string & { readonly __brand: 'OrderId' };

function refund(orderId: OrderId, requestedBy: UserId) { /* ... */ }

refund(userId, orderId);
//     ^^^^^^ compile error — argument order bug caught at zero runtime cost.
// With plain strings this ships, refunds the wrong thing, and makes the news.
```

### 2.5 `satisfies` and `noUncheckedIndexedAccess`

```ts
// `satisfies`: validate against a type WITHOUT losing the narrow inferred type
const routes = {
  home: '/',
  invoice: '/invoices/:id',
} satisfies Record<string, `/${string}`>;
routes.invoice; // type is '/invoices/:id' (exact), not just string ✅

// noUncheckedIndexedAccess: the compiler stops trusting your luck
const first = items[0];        // type: Item | undefined
first.name;                    // ❌ compile error — and rightly so: the
                               // empty-array case is a real bug you now MUST handle
if (first) use(first.name);    // ✅
```

---

## 3. React

### 3.1 Kill the `useEffect` fetch

```tsx
// ❌ The junior default. Bugs included free of charge: no cleanup (setState
// after unmount), race condition (fast nav = stale response wins), no cache,
// refetches nothing on focus, error state hand-rolled and probably wrong.
function Invoices({ customerId }: { customerId: string }) {
  const [data, setData] = useState<Invoice[]>();
  const [loading, setLoading] = useState(true);
  useEffect(() => {
    setLoading(true);
    fetch(`/api/customers/${customerId}/invoices`)
      .then((r) => r.json())
      .then(setData)
      .finally(() => setLoading(false));
  }, [customerId]);
  // ...
}
```

```tsx
// ✅ Server state belongs to a server-state library
function Invoices({ customerId }: { customerId: string }) {
  const { data, isPending, error } = useQuery({
    queryKey: ['invoices', customerId],       // cache identity — races solved
    queryFn: () => fetchInvoices(customerId), // returns parsed, Zod-validated data
  });
  if (isPending) return <TableSkeleton />;
  if (error) return <ErrorBox error={error} retry />;
  if (!data.length) return <EmptyState msg="No invoices yet" />;
  return <InvoiceTable rows={data} />;
}
```

Note the *four* rendered states — pending, error, empty, success. Designed empty states are a mid-level tell; juniors ship blank screens.

Mutations with invalidation (the full loop):

```tsx
const queryClient = useQueryClient();
const createInvoice = useMutation({
  mutationFn: postInvoice,
  onSuccess: () =>
    queryClient.invalidateQueries({ queryKey: ['invoices', customerId] }),
});
```

### 3.2 Derive, don't sync

```tsx
// ❌ Mirrored state + effect to keep it in sync = two sources of truth,
// one render out of date, forever.
const [items, setItems] = useState<Item[]>([]);
const [selectedCount, setSelectedCount] = useState(0);
useEffect(() => {
  setSelectedCount(items.filter((i) => i.selected).length);
}, [items]);
```

```tsx
// ✅ It's a computation. Compute it.
const [items, setItems] = useState<Item[]>([]);
const selectedCount = items.filter((i) => i.selected).length;
// expensive? const selectedCount = useMemo(() => ..., [items]) — but measure first
```

Reviewer heuristic: any `useEffect` whose only job is `setState` from other state/props is a bug pattern. Delete the state, compute in render.

### 3.3 Put filter/tab/pagination state in the URL

```tsx
// ❌ In useState: refresh loses it, back button ignores it, links can't share it
const [status, setStatus] = useState<'all' | 'unpaid'>('all');
const [page, setPage] = useState(1);
```

```tsx
// ✅ The URL is the state (Next.js flavor; every router has an equivalent)
const searchParams = useSearchParams();
const router = useRouter();
const status = searchParams.get('status') ?? 'all';
const page = Number(searchParams.get('page') ?? 1);

function setFilter(next: string) {
  const params = new URLSearchParams(searchParams);
  params.set('status', next);
  params.delete('page');            // filter change resets pagination — think through these interactions
  router.push(`?${params}`);
}
```

Bonus: `['invoices', { status, page }]` as the query key and TanStack Query caches each page/filter combination automatically.

### 3.4 The index-as-key bug, demonstrated

```tsx
// ❌ Delete the first row and watch the second row inherit its input state
{rows.map((row, i) => <EditableRow key={i} row={row} />)}

// ✅ Identity, not position
{rows.map((row) => <EditableRow key={row.id} row={row} />)}
```

Why: React reconciles by key. With `key={0}`, deleting row A means row B is now `key={0}` — React thinks it's the *same component* and preserves its local state (the half-typed input, the open dropdown). Data from B, UI state from A. This bug is invisible in demos and constant in production forms.

### 3.5 Forms: schema-driven, not useState-per-field

```tsx
// ✅ One Zod schema drives validation, types, and error messages —
// and it's the SAME schema shape the API validates with (§4.3)
const InvoiceForm = z.object({
  customerId: z.string().uuid('Pick a customer'),
  amountCents: z.number().int().positive('Amount must be positive'),
  dueDate: z.coerce.date().min(new Date(), 'Due date must be in the future'),
});
type InvoiceForm = z.infer<typeof InvoiceForm>;

function NewInvoice() {
  const form = useForm<InvoiceForm>({ resolver: zodResolver(InvoiceForm) });
  const mutation = useMutation({ mutationFn: postInvoice });
  return (
    <form onSubmit={form.handleSubmit((data) => mutation.mutate(data))}>
      <label htmlFor="amount">Amount</label>
      <input id="amount" type="number"
             {...form.register('amountCents', { valueAsNumber: true })} />
      {form.formState.errors.amountCents && (
        <p role="alert">{form.formState.errors.amountCents.message}</p>
      )}
      <button disabled={mutation.isPending}>
        {mutation.isPending ? 'Creating…' : 'Create invoice'}
      </button>
    </form>
  );
}
```

Senior details hiding in plain sight: label wired via `htmlFor` (accessibility), `role="alert"` on errors, submit disabled during flight (double-submit prevention), pending copy on the button.

### 3.6 Decomposition: hooks own logic, components own markup

```tsx
// ❌ 300-line component: fetching, filtering, selection logic, modal state,
// and markup interleaved. Untestable without rendering everything.

// ✅ Extract the logic into a hook you can test and reuse
function useInvoiceSelection(invoices: Invoice[]) {
  const [selected, setSelected] = useState<Set<string>>(new Set());
  const toggle = (id: string) =>
    setSelected((prev) => {
      const next = new Set(prev);
      next.has(id) ? next.delete(id) : next.add(id);
      return next;
    });
  const totalCents = useMemo(
    () => invoices.filter((i) => selected.has(i.id))
                  .reduce((sum, i) => sum + i.amountCents, 0),
    [invoices, selected],
  );
  return { selected, toggle, totalCents, clear: () => setSelected(new Set()) };
}
```

Note the functional `setSelected((prev) => ...)`: state updates that depend on previous state must use the updater form, or rapid toggles drop updates. Also note `Set` copied before mutation — never mutate state in place.

---

## 4. Node & APIs

### 4.1 The vertical slice: route → service → repository

The single most important structure to internalize. One feature, three layers, each testable alone:

```ts
// routes/invoices.ts — HTTP concerns ONLY. No business logic, no SQL.
router.post('/invoices',
  requireAuth,
  validate({ body: CreateInvoiceBody }),               // §4.3
  async (req, res) => {
    const invoice = await invoiceService.create(req.ctx, req.body);
    res.status(201).json(invoice);
  });
// no try/catch! async errors flow to the central error middleware (§4.2)
```

```ts
// services/invoiceService.ts — business logic. No req/res. No SQL strings.
export async function create(ctx: RequestContext, input: CreateInvoiceInput) {
  const customer = await customerRepo.findById(ctx.tenantId, input.customerId);
  if (!customer) throw new AppError('CUSTOMER_NOT_FOUND', 'customer not found', { statusCode: 404 });
  if (customer.status === 'suspended')
    throw new AppError('CUSTOMER_SUSPENDED', 'cannot invoice a suspended customer', { statusCode: 409 });

  const invoice = await invoiceRepo.insert(ctx.tenantId, {
    ...input,
    number: await nextInvoiceNumber(ctx.tenantId),
    status: 'draft',
  });
  await auditLog.record(ctx, 'invoice.created', { invoiceId: invoice.id });
  return invoice;
}
```

```ts
// repos/invoiceRepo.ts — data access. Takes and returns domain objects.
export async function insert(tenantId: string, data: NewInvoice) {
  return db.insertInto('invoices')
    .values({ ...data, tenant_id: tenantId })
    .returningAll()
    .executeTakeFirstOrThrow();
}
```

Why this earns its ceremony: the service is testable with a fake repo (no HTTP server, no DB); the route is 5 lines and obviously correct; swapping Express for Fastify touches one layer. The moment a route calls `db.` directly, this all unravels — that's the architecture violation to hunt in review (and in AI-generated diffs).

### 4.2 One error middleware to rule them all

```ts
// ❌ Junior: try/catch in every handler, each inventing its own error JSON
// ✅ Errors are translated to HTTP in exactly one place
app.use((err: unknown, req: Request, res: Response, _next: NextFunction) => {
  if (err instanceof ZodError) {
    return res.status(400).json({
      error: { code: 'VALIDATION', message: 'invalid request', details: err.flatten() },
    });
  }
  if (err instanceof AppError) {
    return res.status(err.statusCode).json({
      error: { code: err.code, message: err.message },
    });
  }
  // Unknown = programmer error. Log everything, reveal nothing.
  req.log.error({ err }, 'unhandled error');
  return res.status(500).json({
    error: { code: 'INTERNAL', message: 'internal server error' },
  });
});
```

The last branch is the security-relevant one: stack traces and DB error strings in responses leak schema and file paths to attackers. Log rich, respond bland.

### 4.3 Validation middleware — the edge where `unknown` becomes typed

```ts
const CreateInvoiceBody = z.object({
  customerId: z.string().uuid(),
  amountCents: z.number().int().positive().max(10_000_000),
  dueDate: z.coerce.date(),
  lineItems: z.array(z.object({
    description: z.string().min(1).max(500),
    amountCents: z.number().int().positive(),
  })).min(1).max(100),                    // bounds on EVERYTHING —
});                                        // unbounded arrays are a DoS vector

function validate(schemas: { body?: ZodSchema; query?: ZodSchema; params?: ZodSchema }) {
  return (req: Request, _res: Response, next: NextFunction) => {
    if (schemas.body)   req.body   = schemas.body.parse(req.body);
    if (schemas.query)  req.query  = schemas.query.parse(req.query);
    if (schemas.params) req.params = schemas.params.parse(req.params);
    next(); // ZodError propagates to the error middleware — no try/catch
  };
}
```

Details that signal seniority: `.max()` on numbers, strings, and array lengths (every missing bound is a resource-exhaustion invitation); `z.coerce.date()` because JSON has no dates; parse *replaces* `req.body` so downstream code gets the cleaned, typed version — unknown keys stripped.

### 4.4 The IDOR bug — the most common real vulnerability in CRUD apps

```ts
// ❌ Authenticated ≠ authorized. Any logged-in user can read ANY invoice
// by guessing IDs. This exact bug ships constantly.
router.get('/invoices/:id', requireAuth, async (req, res) => {
  const invoice = await db.selectFrom('invoices')
    .where('id', '=', req.params.id)
    .selectAll().executeTakeFirst();
  res.json(invoice);
});
```

```ts
// ✅ Every query is scoped to the requester's tenant — ownership is part
// of the WHERE clause, not an afterthought
const invoice = await db.selectFrom('invoices')
  .where('id', '=', req.params.id)
  .where('tenant_id', '=', req.ctx.tenantId)   // THE line
  .selectAll().executeTakeFirst();
if (!invoice) throw new AppError('NOT_FOUND', 'invoice not found', { statusCode: 404 });
```

Two subtleties: return 404, not 403 — a 403 confirms the resource exists (information leak). And structurally prevent the bug rather than remembering it 200 times: make repo functions *require* `tenantId` as their first parameter (as in §4.1), so the unscoped query can't be written.

### 4.5 Transactions and the forgotten client

```ts
// ❌ Two writes, no transaction: crash between them = money deducted, no credit
await accountRepo.debit(fromId, amountCents);
await accountRepo.credit(toId, amountCents);

// ❌ Sneakier: a transaction where one query secretly uses the GLOBAL client,
// so it runs OUTSIDE the transaction and commits even on rollback
await db.transaction().execute(async (trx) => {
  await trx.updateTable('accounts')/* debit */.execute();
  await db.updateTable('accounts')/* credit — `db` not `trx`! */.execute();
});
```

```ts
// ✅ The transaction handle flows through every operation inside it
await db.transaction().execute(async (trx) => {
  await accountRepo.debit(trx, fromId, amountCents);
  await accountRepo.credit(trx, toId, amountCents);
  await ledgerRepo.record(trx, { fromId, toId, amountCents });
});
// repo functions take the executor: (db: Db | Trx, ...) — callable both ways
```

Plus the DB-level backstop: `CHECK (balance_cents >= 0)` on the table. Application code has bugs; constraints don't sleep.

### 4.6 N+1, diagnosed and fixed

```ts
// ❌ 1 query for invoices + N queries for customers. 200 invoices = 201 queries.
const invoices = await invoiceRepo.list(tenantId);
for (const inv of invoices) {
  inv.customer = await customerRepo.findById(tenantId, inv.customerId);
}
```

```ts
// ✅ Option A: join (one query)
const invoices = await db.selectFrom('invoices')
  .innerJoin('customers', 'customers.id', 'invoices.customer_id')
  .where('invoices.tenant_id', '=', tenantId)
  .select(['invoices.id', 'invoices.amount_cents', 'customers.name as customer_name'])
  .execute();

// ✅ Option B: batch fetch (two queries) — better when the join would duplicate rows
const invoices = await invoiceRepo.list(tenantId);
const customerIds = [...new Set(invoices.map((i) => i.customerId))];
const customers = await customerRepo.findByIds(tenantId, customerIds); // WHERE id = ANY($1)
const byId = new Map(customers.map((c) => [c.id, c]));
```

How you *find* these: turn on query logging in dev and watch one page load. If the log scrolls, you have N+1. ORMs with lazy relations generate this pattern silently — that's why reviewers ask "how many queries does this endpoint run?"

### 4.7 Idempotency: keys for POSTs, handlers for jobs

```ts
// Money-shaped POST: client sends a key; retries return the original result
router.post('/charges', requireAuth, async (req, res) => {
  const key = req.get('Idempotency-Key');
  if (!key) throw new AppError('IDEMPOTENCY_KEY_REQUIRED', 'header required', { statusCode: 400 });

  const existing = await idempotencyRepo.find(req.ctx.tenantId, key);
  if (existing) return res.status(existing.status).json(existing.body); // replay, don't redo

  const charge = await chargeService.create(req.ctx, req.body);
  await idempotencyRepo.save(req.ctx.tenantId, key, { status: 201, body: charge });
  res.status(201).json(charge);
});
```

```ts
// Queue consumer: at-least-once delivery means duplicates WILL arrive
worker.process('send-invoice-email', async (job) => {
  const { invoiceId } = job.data;
  // natural idempotency check beats a "did I run?" flag
  const invoice = await invoiceRepo.findById(job.data.tenantId, invoiceId);
  if (invoice.emailSentAt) return;                    // duplicate — done
  await mailer.sendInvoice(invoice);
  await invoiceRepo.markEmailSent(job.data.tenantId, invoiceId);
});
```

(Yes, there's still a tiny window between send and mark — for email that's acceptable; for payments you'd use the provider's idempotency key too. *Knowing which failures are acceptable* is the actual senior skill.)

### 4.8 Boot and shutdown done right

```ts
// Boot: validate config first (fail fast), then connect, then listen
const env = Env.parse(process.env);          // §2.2 — crashes on bad config
const db = createPool(env.DATABASE_URL);
await db.selectFrom('migrations').execute(); // verify DB reachable before accepting traffic
const server = app.listen(env.PORT);

// Shutdown: orchestrators send SIGTERM, then SIGKILL ~30s later. Use the window.
process.on('SIGTERM', async () => {
  logger.info('SIGTERM: draining');
  server.close(async () => {                 // stop accepting, finish in-flight
    await queue.close();                     // stop taking jobs
    await db.destroy();                      // release connections
    process.exit(0);
  });
  setTimeout(() => process.exit(1), 25_000).unref();  // failsafe before SIGKILL
});
```

Without this, every deploy kills in-flight requests — users see 502s on each release and nobody can figure out why "deploys cause errors."

---

## 5. Testing

### 5.1 Integration test with a real database (the backbone for CRUD)

```ts
// tests/invoices.test.ts — Testcontainers spins up disposable Postgres;
// tests hit the REAL stack: routing, middleware, SQL, serialization
beforeAll(async () => {
  container = await new PostgreSqlContainer('postgres:16').start();
  db = createPool(container.getConnectionUri());
  await migrate(db);
  app = buildApp({ db });                    // app factory takes deps — this is
});                                           // why dependency injection matters

it('creates an invoice and can fetch it back', async () => {
  const { agent, tenantId } = await seedTenantAndLogin(app);
  const create = await agent.post('/invoices').send({
    customerId: await seedCustomer(db, tenantId),
    amountCents: 5000,
    dueDate: '2026-08-01',
    lineItems: [{ description: 'Consulting', amountCents: 5000 }],
  });
  expect(create.status).toBe(201);

  const fetch = await agent.get(`/invoices/${create.body.id}`);
  expect(fetch.body.amountCents).toBe(5000);
});

it('rejects negative amounts with a machine-readable code', async () => {
  const res = await agent.post('/invoices').send({ ...valid, amountCents: -1 });
  expect(res.status).toBe(400);
  expect(res.body.error.code).toBe('VALIDATION');
});

it('does NOT leak invoices across tenants', async () => {   // §4.4, as a test
  const other = await seedTenantAndLogin(app);
  const res = await other.agent.get(`/invoices/${create.body.id}`);
  expect(res.status).toBe(404);              // not 403 — see §4.4
});
```

Notice what's tested: the happy path, a validation failure, and the *security invariant*. The tenant-isolation test is the one that catches the refactor that drops the `WHERE tenant_id` clause two years from now.

### 5.2 Testing behavior, not implementation (React)

```tsx
// ❌ Breaks on every refactor, catches no real bugs
expect(wrapper.state('isOpen')).toBe(true);
expect(component.find('.modal-title').text()).toBe('New Invoice');

// ✅ Tests what the user experiences; survives any internal refactor
const user = userEvent.setup();
render(<InvoicePage />, { wrapper: TestProviders });

await user.click(screen.getByRole('button', { name: /new invoice/i }));
expect(screen.getByRole('dialog', { name: /new invoice/i })).toBeInTheDocument();

await user.type(screen.getByLabelText(/amount/i), '50.00');
await user.click(screen.getByRole('button', { name: /create/i }));

expect(await screen.findByText(/invoice created/i)).toBeInTheDocument();
```

Queries by **role and label** double as accessibility tests — if `getByLabelText` can't find your input, neither can a screen reader. API calls are mocked at the network layer (MSW), not by mocking your own modules: your fetch/parse/render pipeline stays under test.

---

## 6. Agentic Engineering — prompts as worked examples

### 6.1 The task prompt, before and after

```text
❌ "add tests for the invoice service"

✅ "Add integration tests for invoiceService.create in tests/invoices.test.ts,
following the existing patterns there (Testcontainers, app factory, seedTenant
helpers). Cover: happy path, CUSTOMER_NOT_FOUND (expect 404 + code), suspended
customer (409 + CUSTOMER_SUSPENDED), and cross-tenant isolation (create as
tenant A, fetch as tenant B, expect 404). Don't mock the DB. Run
`npm test -- invoices` and show me the passing output."
```

Every clause maps to a principle: named files, pointed-at existing patterns, enumerated cases (including the security one), a constraint ("don't mock the DB"), and a machine-checkable finish line with evidence demanded.

### 6.2 A CLAUDE.md that earns its tokens

```markdown
# Commands
- Dev: `docker compose up -d && npm run dev`
- Test one file: `npm test -- <file>` (NEVER run the full suite; it's slow)
- Migrations: `npm run db:migrate:create -- <name>`; never edit applied migrations

# Architecture rules
- routes → services → repos. Routes never touch `db`. Repos take `tenantId` first arg.
- All input validated with Zod at the route; schemas in src/schemas/
- Money is integer cents. Timestamps are UTC timestamptz.

# Gotchas
- `req.ctx` is set by requireAuth; routes without it have no tenant scoping — flag this in review
```

Everything here is either unguessable (commands, gotchas) or a rule that differs from defaults. Nothing the agent could learn by reading the code. Under 20 lines.

### 6.3 The adversarial review prompt

```text
"Use a subagent to review the diff on this branch against TICKET.md. Check:
(1) every acceptance criterion is implemented and tested, (2) no query lost
its tenant_id scope, (3) no route bypasses the service layer, (4) new inputs
are Zod-validated with bounds, (5) nothing outside the ticket's scope changed.
Report only correctness gaps — no style opinions."
```

The checklist is this document. That's the point: the review rubric you'd apply by hand is exactly what you delegate — and items (2) and (3) are the architecture violations from §4.1 and §4.4 that plausible-looking AI diffs most often contain.

---

## How to use this doc

Don't read it once — work it. For each example: cover the ✅ version, fix the ❌ yourself, compare. Then hunt each pattern in a real codebase (the plans' Crewbill/HelpDeck projects are seeded with several). When you can spot the floating promise, the missing tenant scope, the synced-state effect, and the un-passed transaction client *in someone else's diff at review speed* — that's the mid-to-senior line.
