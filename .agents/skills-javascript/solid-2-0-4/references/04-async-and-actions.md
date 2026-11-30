# Async data and actions — no createResource

Source: `documentation/solid-2.0/05-async-data.md`, `06-actions-optimistic.md`, and `CHEATSHEET.md` in the solid repo at tag `solid-js@2.0.4`.

## Contents

- Async in computations
- Loading is the boundary; isPending, latest, createDeferred
- resolve and until
- loadingValue / seedLoadingValue
- refresh and affects
- Actions and optimistic updates
- SSR hydration policies (ssrSource, deferStream, transparent)
- The tracking run: known limitations
- Migration from createResource

## Async in computations

Any computation may return a **Promise or AsyncIterable** to represent pending work. Consumers read the accessor as usual; an unsettled read signals "not ready" through the reactive graph, and `Loading` is the boundary that turns that state into UI. This removes the separate `createResource` primitive.

```ts
import { createMemo } from "solid-js";

const user = createMemo(() => fetchUser(params.id));

// In JSX: {user().name} inside <Loading fallback={<Spinner />}>
```

Types stay clean — no pervasive `T | undefined` "loading holes"; loading state is structural (`Loading` boundaries) plus expression-level (`isPending`).

**Cancellation and cleanup** — Solid drops a superseded run's result on its own; stopping the work is up to the run:

- A returned iterable is closed (`return()`) as soon as the run re-runs. An iterable you `for await` over inside an async compute is yours — wrap it in `from()` to get the same prompt close.
- A frame's `onCleanup` runs when something replaces it on screen. Register `onCleanup(() => ac.abort())` before the first `await` to abort an unfinished request promptly:

```ts
const results = createMemo(async () => {
  const ac = new AbortController();
  onCleanup(() => ac.abort()); // before the first await
  return (await fetch(`/search?q=${query()}`, { signal: ac.signal })).json();
});
```

The on-screen run stays fully live until its replacement lands (children keep reacting, subscriptions keep running) — never await its cleanup from inside the transition that replaces it (deadlock).

**Writable async sources** (function-form `createSignal`/`createStore`, `createProjection`, optimistic variants) can be written before their first answer lands; the base itself is never readable until something is written or lands. Guard updaters that may run in that window: `set(prev => (prev ?? 0) + 1)`.

## Loading, isPending, latest, createDeferred

- `Loading` covers **branch readiness**: it shows the fallback until the branch's async values are ready; after content has shown, revalidation keeps it visible. The `on` prop re-arms it (see 03-control-flow).
- `isPending(fn)` — true while a **value change** is in flight for this read (an input changed, or `affects()` declared one). It actively reads `fn`, so placement matters: put indicators under the boundary that owns the data read. A re-ask of the same question (bare `refresh()`, polling, confirming refetch) is **not** pending. Outside a `Loading` boundary it's fine when the expression only reads upstream state that cannot be not ready.

```tsx
<Loading fallback={<button disabled>Loading…</button>}>
  <button disabled={isPending(() => user())}>Save</button>
  <Show when={isPending(() => users() || posts())}>Updating…</Show>
</Loading>
```

- `latest(fn)` — peek at the in-flight value during a transition (may fall back to the stale value).
- `createDeferred(fn)` — a memo that may lag but never lead (React's `useDeferredValue`): after its first answer, a refetch keeps the last value on screen instead of holding the change; `isPending(() => rows())` reports the refetch.

## resolve and until

- `resolve(fn)` — a Promise that resolves once the reactive expression `fn` produces a settled (non-pending) value. Cannot be called inside a reactive scope (it resolves the current value, no tracking). Useful in tests and imperative code.
- `until(fn, options?)` — resolves the first time the reactive **predicate** settles **truthy** (falsy keeps waiting), with optional `{ timeout }` (rejects `TimeoutError`) and `{ signal }`. Inside an `action()` it reads the **authoritative view** — its own optimistic overrides are invisible, so a tentative write can never satisfy its own ack; uncommitted transition-staged data reads normally. The acknowledgment primitive for mutations confirmed on a live channel (sockets, subscriptions, live queries): `yield until(() => messages.some(m => m.clientId === id), { timeout: 10_000 })`.

## loadingValue / seedLoadingValue (declared first paint, advanced)

The primary pattern for first-load UI is structural (`Loading`). This option is the escape hatch when the right loading UI is the real UI rendered with provisional data (placeholder rows through the same components, a chart from default data dimmed with an indicator):

```ts
const feed = createMemo(() => fetchFeed(id()), {
  loadingValue: { provisional: true, items: placeholderItems }
});
```

The node is born committed with the declared value — the first flight never suspends readers, never trips a `Loading` boundary, and `isPending` reads `false` while it's in flight. The declaration must be shaped like a real answer (`loadingValue: T`); store-family sources declare it as `seedLoadingValue: true` (promotes the seed). The guardrail: this is for default data the user can tell is provisional, not for impersonating an answer that hasn't arrived.

## refresh and affects

`refresh(target)` explicitly re-runs a derived source (derived signal/store/projection) when the source of truth may have changed. It's an action: call it from event handlers, effects, or actions, not pure computations.

- **A bare `refresh()` is quiet** — it re-asks the same question; the fresh value reveals silently and `isPending` stays `false`. To make a reload read as pending, declare it: `affects(x); refresh(x)`.
- **Awaitable** — `refresh()` returns a promise for the target's **next quiescent state** (the re-ask and anything that supersedes it have settled). Accessor targets resolve with the settled value; store targets resolve with the store node (reads through it afterwards are fresh). A failed re-ask rejects — `yield refresh(x)` in an action throws back at the yield point and reverts the optimistic state.
- Refresh granularity is the derive function's: refresh a derived store by its root (`refresh(todos)`), not per node.
- Inside an action, call `refresh(x)` from the generator; don't call it after an `await` (including inside an async helper the action yields) — that code runs outside the action's transaction, and awaiting it there hangs.

`affects(target, key?)` declares that the surrounding work will change the targeted data — the marked data (and anything derived from it) reads as pending from the declaration until the transaction settles or reverts; values stay readable throughout. Targets mirror how you read: `affects(store)` marks a store record and everything reachable from it, `affects(record, "key")` marks exactly the named slot (one key per call — keys do not form a path), `affects(accessor)` marks a signal/memo source.

Division of labor: **optimistic writes** show the expected value (they are verdict-inert), **`affects`** pends data you know is changing but can't show yet, and **process affordances** ("saving…", a disabled button) are co-written state — an optimistic boolean in the action — not verdicts.

## Actions and optimistic updates

`action(fn)` wraps a generator (or async generator) and returns an async function to call from handlers. Inside an action you can: do optimistic writes, `yield`/`await` async work, and `refresh()` derived reads — all inside the same transition.

```ts
import { action, createOptimisticStore, refresh, affects } from "solid-js";

const [todos, setOptimisticTodos] = createOptimisticStore(() => api.getTodos(), []);

const addTodo = action(function* (todo) {
  setOptimisticTodos((s) => { s.push(todo); }); // optimistic write — reverts on settle/revert
  yield api.addTodo(todo);                       // async work
  refresh(todos);                                // reconcile with the source of truth
});
```

- **`createOptimistic(value)` / `createOptimistic(fn)`** — signal-shaped; writes are treated as optimistic and **revert when the transition completes**.
- **`createOptimisticStore(fnOrValue, seed, options?)`** — the store analogue; the second argument is the backing host object/array (an explicit seed). Accepts `shallow: true`.
- Keep the result by refreshing or writing the source of truth — an optimistic write alone is reverted when the action settles.
- Async generator form (`async function*`) is supported for better TS ergonomics; a bare `yield` resumes the action in the same transition context after an `await`.

## Transitions

Transitions are a core scheduling concept, not an explicit wrapper: `startTransition`/`useTransition` are removed; multiple transitions can be in flight. The user-facing pieces are `isPending`, `Loading`, and the optimistic/action APIs.

## SSR hydration policies

Two option fields are accepted wherever computation options are (`createMemo`, function-form `createSignal`/`createStore`, `createProjection`, the optimistic variants, and effects):

**`ssrSource`** — the hydration policy:

- `"server"` _(default)_ — the client uses the serialized server value as its initial state; the compute does **not** re-run for the initial value (no duplicate fetch on load). Choose when the compute is deterministic from server-available inputs.
- `"hybrid"` — the client seeds from the serialized value, then, for a compute returning an **async iterable**, continues the stream from it (the server consumed exactly one yield; the client re-runs the generator once the adopted answer has landed, its first yield duplicates and is discarded, later yields update the node). For sync/promise-shaped computes it's identical to `"server"`.
- `"client"` — skip the server value entirely; the server never runs the compute, the client defers it until hydration completes. What the server renders in its place: with no declaration the source is a hole that must sit under a `Loading` boundary (reads suspend finally; outside a boundary it's a render error); with `loadingValue`/`seedLoadingValue` the declared value renders instead.

**`deferStream: true`** — defers the SSR stream flush until this primitive's first value resolves (server-only; ignored on the client). Lets a late-resolving source hold the document open rather than forcing the surrounding `Loading` fallback into the HTML.

**`transparent: true`** (integration tier, effects and memos) — makes the node invisible to hydration (inherits its parent's id; compute runs live during hydration). For client-only reactive nodes created while hydrating (e.g. a router wiring link state); the supported alternative to branching on `isHydrating()`.

## The tracking run: known limitations

A compute that adopts a serialized value (`"server"`/`"hybrid"`) still has dependencies to record, so the hydrating client runs it synchronously and discards the result. For that window the global `Promise` and `fetch` are replaced by fakes that **never settle**. Consequences:

- **A non-fake `await` before the request sends a duplicate** — code after an `await` on anything that isn't a fake resumes after the window, when `fetch` is real again; the request goes out and its answer is discarded (wasted work). Start the request synchronously; put async preparation after it.
- **Caches must not keep promises created during the tracking run** — a promise awaiting the fake `fetch` (or built from the fake `Promise`) never settles, and storing it hangs every later reader. Use `lazy()` for components (it refuses to cache a load made during a trace); keep module caches out of hydrated computes. While `isHydrating()` (from `solid-js`) is true, treat a hydrated seed value as fresh and don't populate the cache by running the fetcher; to wrap a hydrated value in a real promise, capture `Promise` at module load (the fakes only replace the global inside the window).
- Server functions called from a hydrating compute should be **reads** — the client awaits before it sends in two cases (a configured `prepareRequest`, and codec-encoded arguments via `enableRichArguments()`), and the duplicate POST re-runs the function on the server.

## Migration from createResource

```ts
// 1.x
const [user, { refetch }] = createResource(id, fetchUser);
<Show when={user.loading}>…</Show>;
<Show when={user.error} fallback={<Profile user={user()} />}>…</Show>;

// 2.0 — async in computations + boundaries
const user = createMemo(() => fetchUser(id()));

<Loading fallback={<UserSkeleton />}>
  <Show when={isPending(() => user())}>Updating…</Show>
  <Errored fallback={(err, reset) => <p onClick={reset}>{String(err())}</p>}>
    <Profile user={user()} />
  </Errored>
</Loading>;
```

| 1.x | 2.0 |
|---|---|
| `const [user] = createResource(id, fetchX)` | `const user = createMemo(() => fetchX(id()))` under `<Loading>` |
| `resource.loading` | `isPending(() => user())` (structural first loads handled by `Loading`) |
| `resource.error` | `<Errored>` (or effect `error` option) |
| `refetch()` | `refresh(user)` — `affects(user); refresh(user)` to read as pending |
| `mutate(next)` | `createOptimisticStore`/`createOptimistic` + `action` + `refresh` |
| `startTransition` / `useTransition` | built-in transitions; `action(...)`, `isPending`, optimistic APIs |
