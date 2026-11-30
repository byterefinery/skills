# Reactivity core — signals, memos, effects, ownership

Source: `documentation/solid-2.0/01-reactivity-batching-effects.md`, `02-signals-derived-ownership.md`, and `CHEATSHEET.md` in the solid repo at tag `solid-js@2.0.4`.

## Contents

- Signals and memos
- Split effects (createEffect, createRenderEffect, createTrackedEffect)
- Batching: flush, onFlush
- onSettled and cleanup
- Ownership: createRoot, runWithOwner
- Escape hatches and utilities
- Dev diagnostics overview

## Signals and memos

```ts
import { createSignal, createMemo, createDeferred, from } from "solid-js";

// Plain signal — [getter, setter]
const [count, setCount] = createSignal(0);
count();                    // read — call it
setCount(1);                // queues; count() still 0 until microtask flush
setCount(c => c + 1);       // updater form

// Readonly derived
const doubled = createMemo(() => count() * 2);

// Writable derived ("writable memo") — derived state with a setter
const [value, setValue] = createSignal(() => props.initial);

// A memo that may lag but never lead (React's useDeferredValue)
const rows = createDeferred(() => fetchRows(period()));

// External push source -> memo. from() takes a subscribe fn
// ((next, error, complete) => unsubscribe), an Observable (RxJS, Symbol.observable)
// or an AsyncIterable (streamed as is). Transform in a downstream memo.
const price = createMemo(() => from(ticker(symbol())));
```

Options:

```ts
createSignal(0, { ownedWrite: true });            // allow writes from inside owned scope
createSignal(0, { unobserved: () => cleanup() }); // fires when the signal loses all subscribers
createMemo(fn, { lazy: true });                   // defer first compute until read; autodispose when unobserved
createMemo(fn, { equals: (a, b) => a.id === b.id });
```

- A write to a writable derived value (`createSignal(fn)`, `createStore(fn)`) lands immediately; a source change later re-runs the function with the write as `prev`. A write on its own never re-runs the function.
- `lazy: true` also opts a memo into **autodisposal** — torn down at its last subscriber, recomputed from scratch on the next read. Default owned memos live for their owner's lifetime. Unowned memos autodispose too.
- `unobserved` callbacks (signals and memos) are the place to close external resources that only need to exist while something is listening.

## Split effects

Effects have two phases: **compute** (reactive reads only; dependencies recorded) and **apply** (side effects; runs after all compute phases in the batch). The split gives a clear dependency picture before any side effects run and is required for async and `Loading`/`Errored` boundaries.

```ts
createEffect(
  () => count(),                 // compute: reads only
  (value, prev) => {             // apply: runs after flush
    console.log(value);
    return () => { /* cleanup */ }; // optional cleanup, runs before the next apply
  }
);
```

Rules:

- The 1.x single-argument form is gone — using it is an error.
- The compute function receives `prev` as its argument (`undefined` on first run); use a default parameter for an initial value: `(prev = 0) => count()`.
- **Effects never compare values.** Whenever compute re-runs, apply runs too (after the previous cleanup), even when compute returned an equal value. To skip work on an unchanged value, put a `createMemo` in front and read it in the compute — the memo's `equals` (default `===`) stops the re-run:

```ts
const active = createMemo(() => status() === "active");

createEffect(
  () => active(),               // re-runs only when `active` actually changes
  isActive => {
    if (!isActive) return;
    const id = setInterval(poll, 1000);
    return () => clearInterval(id);
  }
);
```

- **Error handling** — the second argument may be an `EffectBundle` with `effect` and `error` handlers:

```ts
createEffect(
  () => fetchData(id()),
  {
    effect: data => renderData(data),
    error: (err, cleanup) => { console.error("failed", err); cleanup(); }
  }
);
```

- **Stores in the compute phase** — the apply half runs untracked. Don't pass a store proxy through and read it in apply (dev warns `STRICT_READ_UNTRACKED`); extract plain values in the compute:

```ts
createEffect(
  () => ({ name: store.user.name, age: store.user.age }),
  value => sendAnalytics(value.name, value.age)
);
```

### createRenderEffect

Same split compute/apply pattern, but the apply runs **synchronously during the render phase** (as DOM elements are created/updated), not batched to the next microtask. Use it for DOM-level work that must happen synchronously during rendering (the runtime's own attribute/property bindings). For application-level side effects, prefer `createEffect`.

### createTrackedEffect

The single-callback form, marked `@deprecated` — retained to ease 1.x migration, not for new code. Use `createEffect(compute, effect)` for side effects that follow reactive state, `onSettled` for one-time DOM work after render.

## Batching: flush, onFlush

Updates are applied on the next **microtask** by default. After calling a setter, reads return the last committed value until the batch flushes (next microtask, or explicitly via `flush()`). DOM updates and effect callbacks also run after the flush.

- `batch()` is removed. `flush()` is the way to synchronously apply pending updates (e.g. before reading the DOM to focus an input).
- `flush(fn)` runs `fn` in a synchronous flush scope — its writes are drained before `flush(fn)` returns, so you can update state and immediately read reactive values or DOM without leaving a queued flush behind. The callback's return value is preserved; nested `flush(fn)` calls drain at each level.
- **`onFlush(fn)`** keeps a write out of another update's hold: when one write in a frame starts async work (a route change, a refetch), same-frame writes are held with it. `onFlush` runs `fn` once, right after the pending flush and before the browser paints, so its writes commit on their own. Call it from event handlers and effect callbacks (dev warns `ON_FLUSH_IN_OWNED_SCOPE` in a body/computation — use `onSettled` there). `queueMicrotask` is not a substitute.

```ts
const select = (id: string) => {
  onFlush(() => setOpen(false)); // closes now, whatever onSelect does
  props.onSelect?.(id);
};
```

## onSettled and cleanup

`onSettled` replaces `onMount`: run logic once when the current activity has settled (after mount, or from an event handler to defer work until the reactive graph is idle). It accepts a reactive read and may return cleanup.

```ts
onSettled(() => {
  const id = setInterval(() => setCount(c => c + 1), 1000);
  return () => clearInterval(id);
});
```

For component-level setup-and-teardown, use `onSettled` with a returned cleanup, not `onCleanup` directly. `onCleanup` is for reactive lifecycle cleanup inside computations (a run that never committed is cleaned up when it's superseded — so an `AbortController` aborted in `onCleanup` before the first `await` cancels an unfinished fetch); it is not expected to be used inside side effects. Unlike other tracked scopes these primitives cannot create nested primitives, and they return a cleanup function instead of their previous value.

Never await a visible frame's cleanup from inside the transition that replaces it (deadlock) — the on-screen run stays fully live until its replacement lands.

## Ownership

- `createRoot(dispose => { ... })` is **owned by its parent by default** — a root created inside an existing owned scope is disposed when the parent is disposed. You still get the `dispose` callback for manual cleanup.
- Cleanups run in unwind order: an owner's children are disposed before its own cleanups; within one owner, later registrations run before earlier ones (LIFO).
- **Detaching is explicit** — `runWithOwner(null, fn)` for truly detached state (module singletons, external integrations).

```ts
// A truly detached singleton
export const singleton = runWithOwner(null, () => {
  const [value, setValue] = createSignal(0);
  return { value, setValue };
});
```

App code uses `render()` to mount; reach for `createRoot` in tests, library setup, and other non-render entry points where you need an owner so primitives can dispose properly. Get/restore the current owner with `getOwner()` / `runWithOwner(owner, fn)` across async boundaries in library code.

## Escape hatches and utilities

Reach for these only when the named situation applies.

```ts
untrack(() => count());        // read without subscribing (NOT a fix for STRICT_READ_UNTRACKED)
flush();                       // drain queued updates synchronously
isEqual(a, b);                 // the default equality function
getObserver();                 // the currently active observer
onCleanup(() => dispose());    // reactive cleanup inside a computation
const v = await resolve(() => user());   // wait for a reactive expression to settle
createRoot(dispose => { /* ... */ });    // manual owned scope
runWithOwner(null, fn);        // detach from the parent owner
const track = createReaction(() => doWork());  // one-shot tracked callback (advanced)
track(() => count());
throw new NotReadyError();     // library authors: signal "not ready" through the graph
```

- **Never use `untrack` to silence `STRICT_READ_UNTRACKED`** — the value still goes stale, and the warning was the only sign. Move the read (JSX, memo, effect compute) instead.
- `snapshot(store)` — non-reactive plain value of a store (serialization, interop; replaces 1.x `unwrap`).
- `deep(store)` — subscribe to every nested property and return a plain snapshot (use in a compute phase when an effect must react to any nested change).

## Dev diagnostics overview

Dev builds print `[CODE] message` plus an `in <App> › <TodoRow> › effect` owner line and, when the build wrote source locations, an `at src/App.tsx:18:3` line. The first report of each code ends with a footer pointing at the code's docs page and the shipped repair guide (`node_modules/solid-js/skills/reactivity-diagnostics/SKILL.md`). Fix the cause; never suppress a code.

The codes you will actually meet:

| Code | Meaning / fix |
|---|---|
| `STRICT_READ_UNTRACKED` | Top-level reactive read in a component body or a flow-callback body. Move the read to where the value is used (JSX, memo, effect compute, event handler, or an accessor handed to a hook). Never wrap in `untrack`. |
| `REACTIVE_WRITE_IN_OWNED_SCOPE` | A setter call inside a memo/effect compute/component body. Move writes to event handlers, `onSettled`, or actions; or opt in with `{ ownedWrite: true }` for internal state. |
| `UNCOMMITTED_INPUT_OVERWRITTEN` | A `value`/`checked` binding re-ran and wrote an unchanged value over uncommitted typed text. Keep a draft signal from `onInput`; commit on `onChange`/submit. |
| `LOWERCASE_EVENT_ATTRIBUTE` | A function passed to a lowercase `on*` attribute. Lowercase `on*` are plain attributes (inline-handler style); use camelCase `onClick` for Solid events. |
| `ON_FLUSH_IN_OWNED_SCOPE` | `onFlush` called in a component body or computation. Call it from event handlers/effect callbacks; use `onSettled` there. |
| `LOADING_ON_OUTSIDE_HOLD` | A `<Loading on={...}>` dependency is also read outside the boundary, so the fallback can never be seen. Move the outside read under the boundary so one hold owns the data. |
| `SILENT_HOLD` / `LONG_HOLD` | A transition hold with no visible acknowledgment (or an acknowledged hold with a long tail). Acknowledge with `isPending()`, `latest()`, `createOptimistic`, or `affects()`; give the boundary an `on`. |

Full code list and the attribution engine (`DEV.attribution`, `whyDidRun`, `costs`, `waterfalls`) live in `documentation/solid-2.0/08-dev-diagnostics.md` in the repo, and `@solidjs/diagnostics` exposes the agent loop: `captureArtifact()` plus `expectNoDiagnostics`, `expectRerunBudget`, `expectNoWaste`, `expectNoSilentHolds` and Vitest matchers. With `@solidjs/vite-plugin`'s diagnostics option the dev server answers `POST /__solid/diagnostics` (`begin`, `active`, `whyDidRun`, `costs`, `end`).
