# Learning Effect in `steam-be`

This repo was migrated from "Hono + try/catch + zod" to Effect v4 (4.2.1)
incrementally. This document is a guided tour of **what changed and why**, in the
order that is easiest to learn. Read a section, then open the file it points to.

> Docs are also shipped inside `node_modules`:
> - `node_modules/effect/AGENTS.md` — concise official style guide
> - `node_modules/effect/ai-docs/src/` — small runnable examples for every topic

```bash
bun install
bun run typecheck   # tsc --noEmit
bun run test        # vitest (8 tests)
bun run dev         # wrangler dev
```

---

## 1. The one idea: `Effect<Success, Error, Requirements>`

An `Effect` is a **description of a program**, not a running promise. It has
three type parameters:

| Parameter      | Meaning                                              | Example in this repo                          |
| -------------- | ---------------------------------------------------- | --------------------------------------------- |
| `Success`      | value you get if it succeeds                         | `Option<Customer>`                            |
| `Error`        | *typed* failures it can end with (no thrown surprise)| `DatabaseError \| CacheError`                 |
| `Requirements` | services it needs from the outside                   | `Database`, `KvStore`, `Auth`                 |

Nothing runs until you hand it to a runtime (`Effect.runPromise`,
`ManagedRuntime`, or our HTTP `handle()` helper). That is what makes services
testable and composable.

**Read:** `src/effect/http.ts` (`handle`), `src/effect/runtime.ts`

---

## 2. Creating effects

Every side effect (Promise, sync throw, random value, date) is wrapped:

```ts
// src/effect/services/Database.ts
const runQuery = <A>(operation: string, query: () => Promise<A>) =>
  Effect.tryPromise({
    try: query,
    catch: (cause) => new DatabaseError({ operation, cause }),
  });
```

- `Effect.succeed(value)` — already have a value
- `Effect.sync(() => ...)` — synchronous side effect that cannot throw
- `Effect.try({ try, catch })` — sync code that can throw
- `Effect.tryPromise({ try, catch })` — Promise that can reject
- `Effect.fail(new SomeError())` — fail with a typed error
- `Effect.logWarning(...)` / `Effect.logInfo(...)` — structured logging

`src/effect/services/ApiKeys.ts` wraps the old crypto helpers with
`Effect.tryPromise`, so a decrypt failure becomes `InvalidApiKey` instead of an
exception.

---

## 3. `Effect.gen` and `yield*` — async/await for effects

```ts
// src/effect/services/Total.ts
const get = Effect.gen(function* () {
  const cached = yield* readCache;
  if (Option.isSome(cached)) return cached;

  const customer = yield* database.findCustomer(CUSTOMER_ID);
  if (Option.isSome(customer)) {
    yield* writeCache(customer.value);
  }
  return customer;
});
```

- `yield* someEffect` awaits it and gives you the success value.
- Errors jump out of the generator automatically — no `try/catch` needed.
- The TS type of `get` is inferred as
  `Effect<Option<Customer>, DatabaseError | CacheError, Database | KvStore>`.
  After the layer is provided, only `Success` and `Error` remain.

For reusable functions, use `Effect.fn("Name")` instead of wrapping
`Effect.gen` in a function. It adds a tracing span and better stack traces:

```ts
const set = Effect.fn("Total.set")(function* (total: number) {
  const updated = yield* database.setCustomerTotal(CUSTOMER_ID, total);
  ...
});
```

> Rule of thumb from the official docs: `Effect.fn("name")` when tracing
> matters, `Effect.fnUntraced` in hot library code, never `Effect.gen` wrapped
> in a plain function.

---

## 4. Typed errors — the compiler tells you what can go wrong

All errors are defined once with `Schema.TaggedError` in
`src/effect/errors.ts`:

```ts
export class NotFound extends Schema.TaggedError<NotFound>()("NotFound", {
  message: Schema.String,
}) {}
```

To fail: `return yield* new NotFound({ message: "..." })` (the `return` is
required so TS narrows the return type).

To recover, match on the `_tag`:

```ts
// catch ONE error, fall back to something else
program.pipe(Effect.catchTag("NotFound", () => Effect.succeed(null)))

// catch SEVERAL
program.pipe(
  Effect.catchTags({
    NotFound: () => Effect.succeed(null),
    Unauthorized: () => Effect.succeed(null),
  })
)

// catch EVERYTHING
program.pipe(Effect.catch(() => Effect.succeed(null)))
```

**Where errors become HTTP responses:** `src/effect/http.ts`. It is the only
file that knows status codes:

| Error tag                                  | HTTP |
| ------------------------------------------ | ---- |
| `InvalidRequest`                           | 400  |
| `Unauthorized`, `InvalidApiKey`            | 401  |
| `NotFound`                                 | 404  |
| `DatabaseError`, `CacheError`, `AuthError`, `CryptoError` | 500 (logged) |

Two kinds of failure exist in Effect:

- **typed errors** — expected, in the `E` channel, handled above
- **defects** — unexpected throws/bugs. `handle()` runs through
  `runPromiseExit`, so even a defect does not crash the request: it is logged
  with `Cause.pretty` and returns a generic 500.

---

## 5. `Option` instead of `undefined`/`null`

Lookups can miss, so services return `Option<A>`:

```ts
findCustomer(id): Effect<Option<Option<Customer>>, DatabaseError>
```

```ts
const customer = yield* database.findCustomer(id);
if (Option.isSome(customer)) { /* customer.value */ }
// or: Option.getOrNull(customer)  (used by GET /api/total)
// or: Option.fromNullishOr(row)   (used when mapping Drizzle results)
```

Files: `src/effect/services/Database.ts`, `src/effect/services/Total.ts`,
`src/routes/playlist.ts` (404 when `deleteRecommendation` returns `None`).

---

## 6. `Schema` replaces zod (and also protects the KV cache)

Old: `zValidator("json", z4.object({...}))` → `c.req.valid("json")`.
New: decode explicitly inside the Effect program:

```ts
// src/routes/playlist.ts
const PlaylistInputSchema = Schema.Struct({
  songTitle: Schema.String,
  songLink: Schema.optionalKey(Schema.String),
});

const input = yield* parseJson(c.req.raw, PlaylistInputSchema); // 400 on bad input
const query = yield* parseQuery(c, PlaylistQuerySchema);         // 400 on bad input
const params = yield* parseParams(c, PlaylistParamsSchema);
```

`parseJson` / `parseQuery` / `parseParams` live in `src/effect/http.ts` and map
both invalid JSON and `SchemaError` to `InvalidRequest`.

Schema is also used for data read from KV, because cached JSON is untrusted
input too:

```ts
// src/effect/services/Total.ts
export const CustomerSchema = Schema.Struct({ id: Schema.String, total: Schema.NullOr(Schema.Number) });
const decodeCustomer = Schema.decodeUnknownOption(CustomerSchema);
// corrupt JSON -> Option.none -> cache miss -> database fallback
```

Other schema features used: `Schema.DateFromString` (query `before`),
`Schema.Finite.check(Schema.isGreaterThanOrEqualTo(0))` (`POST /api/update`),
`Schema.isPattern` (nanoid param validation).

---

## 7. Services + Layers = typed dependency injection

A service is a class extending `Context.Service` with a shape interface:

```ts
export class Database extends Context.Service<Database, DatabaseShape>()(
  "steam-be/Database"
) {
  static readonly layer = Layer.effect(Database, Effect.gen(function* () {
    const env = yield* CloudflareEnv;
    const db = createDB(env);
    ...
    return Database.of({ findCustomer, ... });
  }));
}
```

Consuming a service inside an Effect:

```ts
const database = yield* Database;        // inside Effect.gen
// or, outside: Database.use((database) => database.findCustomer(id))
```

Services in this repo:

| Service          | File                                | Depends on                  | Purpose                         |
| ---------------- | ----------------------------------- | --------------------------- | ------------------------------- |
| `CloudflareEnv`  | `src/effect/services/Env.ts`        | —                           | The `env` bindings (`DB`, `KV`, secrets) |
| `Database`       | `src/effect/services/Database.ts`   | `CloudflareEnv`             | Drizzle queries, all failures → `DatabaseError` |
| `KvStore`        | `src/effect/services/KvStore.ts`    | `CloudflareEnv`             | Raw KV get/put → `CacheError`   |
| `ApiKeys`        | `src/effect/services/ApiKeys.ts`    | `CloudflareEnv`             | Generate/verify bearer tokens   |
| `Total`          | `src/effect/services/Total.ts`      | `Database`, `KvStore`       | Counter + cache-aside logic     |
| `Auth`           | `src/effect/services/Auth.ts`       | `CloudflareEnv`, `Database`, `ApiKeys` | Session, bearer auth, better-auth wrapper |

### Wiring: `src/effect/runtime.ts`

```ts
const InfraLive = Layer.mergeAll(Database.layer, KvStore.layer, ApiKeys.layer);
const AppLive = Layer.mergeAll(Total.layer, Auth.layer).pipe(
  Layer.provideMerge(InfraLive)
);
export type AppServices = Layer.Success<typeof AppLive>;

export const makeAppRuntime = (env: CloudflareBindings) =>
  ManagedRuntime.make(AppLive.pipe(Layer.provide(Layer.succeed(CloudflareEnv, env))));
```

- `Layer.effect` builds a service from an Effect.
- `Layer.succeed` gives an already-built value (the request's `env`).
- `Layer.provide` satisfies a layer's requirements and hides them.
- `Layer.provideMerge` satisfies requirements **and** keeps those services in
  the output (so routes can use `Database` directly too).
- `ManagedRuntime.make(layer)` turns a closed layer into something runnable
  from non-Effect code (Hono, Express, CLI...).

**Why a runtime per request?** Cloudflare gives `env` per request, so
`runtimeMiddleware` builds a runtime with that `env` and `dispose()`s it after
the request. If you later add long-lived resources (pools, connections), the
layer can use `Effect.acquireRelease` and `dispose()` will run the finalizers.

---

## 8. Bridging to Hono: `ManagedRuntime` + `handle()`

Hono stays as the HTTP router and is still plain Hono. Effect owns everything
behind the route handlers.

Order of middleware in `src/index.ts`:

```ts
app.use("/api/*", cors({...}));
app.use("*", runtimeMiddleware); // creates c.get("runtime")
app.use("*", authMiddleware);    // resolves c.get("user") / c.get("session")
```

A route handler is just:

```ts
app.get("/api/total", async (c) =>
  handle(
    c,
    Total.use((total) => total.get),
    (customer) => c.json(Option.getOrNull(customer))
  )
);
```

`handle` (`src/effect/http.ts`) does:

1. `c.get("runtime").runPromiseExit(effect)`
2. success → your `onSuccess` callback builds the `Response`
3. failure → `Cause.findErrorOption` → `errorResponse` (status code table)
4. defect → logged with `Cause.pretty`, generic 500

Because `handle` accepts `Effect<A, E, AppServices>`, a handler can only ask for
services that exist in `AppLive` — a missing layer is a compile error.

`authMiddleware` (`src/effect/middleware.ts`) is the same idea for middleware:
run `Auth.authenticate(headers)`, put the user on the Hono context, or return a
response early on error.

**Simple guards stay plain Hono on purpose.** The admin check for
`/api/update` and the "signed in?" check in playlist POST/DELETE are ordinary
`if` statements — there is no benefit in wrapping a context read in Effect.

---

## 9. Auth flow in the new code

Research what `Auth.authenticate(headers)` does in
`src/effect/services/Auth.ts`:

1. If `Authorization: Bearer <token>` is present:
   - `ApiKeys.verify(token)` → decrypt + parse `userId--issuedAtMs`, or `InvalidApiKey`
   - `Database.findUserById(userId)` → must exist and
     `user.lastKeyGeneratedAt.getTime() === issuedAtMs`
   - success → `{ user, session: null }`
   - any mismatch → `InvalidApiKey` (401, not anonymous)
2. Otherwise `better-auth` session lookup → `Option<SessionContext>`
3. No credentials at all → `Option.none()` (anonymous allowed)

`POST /api/auth/token` and `GET /signin` both call the shared `issueApiToken`
helper in `src/routes/auth.ts`: it truncates time to whole seconds (Drizzle's
SQLite `timestamp` mode stores seconds), generates the token with
`ApiKeys.generate`, and saves the same timestamp via
`Database.setLastKeyGeneratedAt`. One active key per user: issuing a new token
invalidates the old one.

`Auth.signInEmail` calls `betterAuth.api.signInEmail({ body })` **without**
`asResponse: true`. With `asResponse: true` you get a `Response` whose body is
better-auth's JSON `{ token, user, ... }` and whose `.url` is just the redirect
target (empty when no `callbackURL` is passed — not a token). Without it,
better-call returns that JSON directly, so the service maps it to
`{ userId, sessionToken }`. `sessionToken` is better-auth's session token
(normally delivered to browsers as a `Set-Cookie`); the token accepted by this
app's `Authorization: Bearer` is the `ApiKeys.generate` token.

> Reminder: `better-auth` is not rewritten in Effect. `createAuth(env)` in
> `src/lib/auth.ts` stays plain; `Auth` wraps its promises with
> `Effect.tryPromise`. You do not have to rewrite libraries to adopt Effect.

---

## 10. Testing with layers (the payoff)

Open `test/total.test.ts`. The real `Total` service is tested with **fake**
`Database` and `KvStore` layers built from `Ref` in-memory state:

```ts
const layer = Total.layer.pipe(
  Layer.provide(Layer.mergeAll(makeDatabaseLayer({ customer, reads }), makeKvLayer(kv)))
);
const result = yield* Total.use((total) => total.get).pipe(Effect.provide(layer));
```

Tests cover: cache hit (DB not called), cache miss populates KV, corrupt cache
falls back to DB, increment refreshes cache, set overwrites both.

`test/api-keys.test.ts` uses the **real** layer with a fake `CloudflareEnv` to
test encryption round-trip and rejection of tampered/garbage tokens.

Effect tests run with `it.effect` from `@effect/vitest`; vitest config aliases
`@/` to `src/` (`vitest.config.ts`).

Other testing tools to learn later: `TestClock` (control time for retries and
cache TTLs), `it.effect.each`, `it.live`.

---

## 11. Observability is built in

- `Effect.fn("Database.findCustomer")` / `Effect.withSpan("Total.get")` create
  spans (visible in Effect DevTools / Otlp exporters).
- `Effect.logWarning(...)` is structured logging.
- Fibers carry the span context through async boundaries automatically.

---

## Before → After cheat sheet

| Before (Hono/zod)                                   | After (Effect)                                      |
| --------------------------------------------------- | --------------------------------------------------- |
| `try { await db... } catch { return c.json(..., 500) }` | `Effect.tryPromise({ try, catch: e => new DatabaseError(...) })` then one mapper |
| `zValidator("json", schema)` + `c.req.valid("json")`| `Schema.Struct` + `parseJson(c.req.raw, schema)`    |
| `createDB(c.env)` scattered in handlers             | `yield* Database` (single shared instance per runtime) |
| `c.env.KV.get/put` scattered                        | `yield* KvStore` / `yield* Total`                   |
| `c.get("user") as User` from better-auth session   | `Auth.authenticate` → `Option<AuthContext>`         |
| module-level imported helper functions              | `Context.Service` + `Layer` + `ManagedRuntime`      |
| mocks via `vi.mock`                                 | swap `Layer`s (`Layer.succeed`)                     |

---

## Honest note: behavior changes made during migration

These are intentional differences from the old code — review them:

1. **Dependencies were refreshed** by `bun install` within the existing ranges
   (e.g. better-auth 1.3.4 → 1.7.31, wrangler → 4.176). `nodejs_compat` was
   added to `wrangler.jsonc` because the newer better-auth imports
   `node:crypto` and `node:async_hooks`.
2. **zod removed** (and `@hono/zod-validator`). Invalid body/query/params now
   return `400 { "error": "<schema error message>" }` instead of the validator's
   previous shape. Invalid `before` query date is 400 (was a 500-ish DB failure).
3. **500 responses are standardized** to `{ "error": "Internal server error" }`
   (previously playlist routes had messages like `"Failed to fetch playlist"`).
4. **`GET /api/total`** returns JSON `null` when the customer row is missing
   (previously `c.json(undefined)`).
5. **Bearer auth is now actually active.** The old `authMiddleware` in
   `lib/auth.ts` was never mounted; `index.ts` only used session lookup. The new
   `authMiddleware` runs `Auth.authenticate` (bearer first, then session).
   It also fixes: (a) bearer verification used `env.SECRET` while generation
   used `env.BETTER_AUTH_SECRET`; (b) `POST /api/auth/token` now persists the
   issued timestamp, so a token can actually match `lastKeyGeneratedAt`;
   (c) timestamps are truncated to seconds because Drizzle's SQLite `timestamp`
   mode stores seconds (previously ms were compared against seconds-rounded
   values).
6. **Session fallback no longer mutates `lastKeyGeneratedAt`** on first login
   (old code initialized it if null). Only token issuance (`POST /api/auth/token`,
   `GET /signin`) changes it.
7. `GET /signin/github|google` failure now returns 500 JSON (was plain text
   `"Failed to sign in"`).
8. `POST /api/update` rejects non-finite/negative totals via Schema (zod's
   `number().nonnegative()` was similar; note zod accepted `0`, same here).
9. A **runtime is created per request** and disposed after `next()`. This is
   simple and correct with per-request `env`, with a tiny per-request overhead.

---

## Where to go next (practice ideas)

1. **Retries / schedules**: wrap `env.KV.get` in `Effect.retry(Schedule.spaced(...))`
   (or `Effect.retry({ times: 2 })`). Examples in
   `node_modules/effect/ai-docs/src/06_schedule/10_schedules.ts`.
2. **Timeouts**: wrap the better-auth call in `Effect.timeout("2 seconds")`
   (it adds `Cause.TimeoutError` to the error channel) and map that to
   `AuthError`.
3. **Concurrency**: `Effect.all([...], { concurrency: "unbounded" })` — e.g.
   fetch the cached total while logging a metric.
4. **Replace Hono with Effect's HttpApi** once comfortable: Schema-defined
   endpoints, typed clients, middleware as Layers. Hono is still a fine edge.
5. **Effect DevTools / Otlp tracing**: enable `observability` in
   `wrangler.jsonc` and export spans.
6. **Write a test for `Auth.authenticate`** with fake `Database`/`ApiKeys`
   layers: returns `None` without headers, `Some` with session, `InvalidApiKey`
   for mismatched timestamps.
