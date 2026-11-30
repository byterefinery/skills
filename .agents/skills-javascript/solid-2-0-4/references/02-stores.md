# Stores — draft-first mutation, projections, reconcile

Source: `documentation/solid-2.0/04-stores.md` and `CHEATSHEET.md` in the solid repo at tag `solid-js@2.0.4`. All APIs import from `solid-js` (the 1.x `solid-js/store` subpath is gone).

## Contents

- Draft-first setters
- Returning a value from a setter
- Merging and omitting props
- `reconcile`
- Projections and derived stores
- `deep` and `snapshot`
- Shallow stores
- Class instances in stores

## Draft-first setters

The primary store update form is a setter that receives a **mutable draft** (produce-style). 1.x path setters are gone — a path becomes a draft write; ranges/filters become loops; setting `undefined` becomes `delete`.

```ts
import { createStore } from "solid-js";

const [store, setStore] = createStore({ greeting: "hi", list: [] });

setStore((s) => {
  s.greeting = "hello";
  s.list.push("value");
});

// 1.x: setStore("user", "address", "city", "Paris")
setStore((s) => { s.user.address.city = "Paris"; });

// 1.x: setStore("items", { from: 1, to: 4, by: 2 }, 99)
setStore((s) => { for (let i = 1; i <= 4; i += 2) s.items[i] = 99; });

// 1.x: setStore("nickname", undefined)
setStore((s) => { delete s.nickname; });
```

### Returning a value performs a shallow replacement/diff

When mutation is awkward (filter/remove most often), return a value from the setter. Arrays replace by index + length; objects shallow-diff at the top level. **No keyed reconciliation here** — for that, use `reconcile` or a projection.

```ts
setStore((s) => s.list.filter((x) => x !== "x"));
setStore((s) => ({ ...s, list: [] }));
```

Don't keep mutating an object after handing it to a store — a later in-place change isn't observed, and re-assigning the same reference is a no-op (the store sees the same reference). Pass a fresh object.

## Merging and omitting

`mergeProps` and `splitProps` are gone.

```ts
import { merge, omit } from "solid-js";

const merged = merge(defaults, props, overrides); // undefined is a value — it overrides, not "skip"
const rest = omit(props, "a", "b");               // view without the listed keys; "a" in rest === false
```

Prefer passing `props` through rather than copying.

## `reconcile`

`reconcile(value, key?)` returns a diffing function that updates a store (or a nested part of one) from new data while preserving identity for unchanged entries. The key is a property name or function; it defaults to `"id"`; pass `null` for **positional** matching (1.x `reconcile(v, { key: null, merge: true })` — merge semantics are always on in 2.0).

In 2.0 you call it **inside the setter callback**, targeting the part of the draft you want to reconcile:

```ts
import { reconcile } from "solid-js";

// 1.x: setStore("todos", reconcile(serverTodos))
setStore((s) => {
  reconcile(serverTodos, "id")(s.todos);
});
```

This pairs naturally with projections, where returning a value from the derive function uses reconciliation automatically (keyed by `options.key`, default `"id"`).

## Projections and derived stores

The relationship mirrors the signal/memo split:

| Signals | Stores |
|---|---|
| `createMemo(fn)` — readonly derived value | `createProjection(fn, seed, options?)` — readonly derived store |
| `createSignal(fn)` — writable derived value | `createStore(fn, seed, options?)` — writable derived store |

**`createProjection(fn, seed, options?)`** — the derive function receives a draft it can mutate. If it **returns a value**, that value is **reconciled** into the output (keyed by `options.key`, default `"id"`). It may return a Promise or AsyncIterable (async derivation — see 04-async-and-actions).

```ts
import { createProjection } from "solid-js";

// Selection without notifying every row
const [selectedId, setSelectedId] = createSignal("a");
const selected = createProjection((s) => {
  const id = selectedId();
  s[id] = true;
  if (s._prev != null) delete s[s._prev];
  s._prev = id;
}, {});

// Reconcile returned list data (keyed reconciliation)
const users = createProjection(async () => api.listUsers(), [], { key: "id" });
```

Draft rules that matter:

- **The draft stays valid until the next run or disposal** — a subscription callback, timer, or post-`await` continuation can write through it (register `onCleanup(unsubscribe)`). Writes through a superseded/disposed draft are dropped silently; the cleanup is still yours.
- **A derive must never swallow `NotReadyError`** — don't wrap its reads in a broad `try/catch`. Reading a not-yet-settled async source inside a derive throws, and that propagation is how loading states coordinate (on the server it is the only re-derive channel). To branch on readiness, probe with `isPending()` instead of catching.
- `shallow: true` is accepted by `createProjection` and `createOptimisticStore` (see below).
- With `seedLoadingValue: true`, the seed is the displayed value during the loading window; a first-run callback captured while that flag is set works a detached copy of the seed — set up long-lived subscriptions on later runs.

**`createStore(fn, seed, options?)`** — the writable analogue: same derive semantics, but returns `[store, setter]` for imperative writes too. The second argument is a real backing host object/array for the derived store (an explicit **seed**, not an initial value).

```ts
const [cache, setCache] = createStore((draft) => {
  draft.value = expensive(selector());
}, { value: 0 });

setCache((s) => { s.override = true; });
```

## `deep` and `snapshot`

- `snapshot(store)` — non-reactive plain value, for serialization or interop (replaces 1.x `unwrap`).
- `deep(store)` — deep observation: subscribes to every nested property and returns a plain (non-proxy) snapshot. Use in the compute phase of a split effect when the effect must react to *any* nested change:

```ts
createEffect(
  () => deep(store),
  (snap) => saveToLocalStorage(JSON.stringify(snap))
);
```

`deep` sets up deep tracking; `snapshot` does not.

## Shallow stores (`shallow: true`)

A **specialized performance opt-in**, not a general recommendation: `createStore(value, { shallow: true })` creates a single-layer store — the root's own keys are fully reactive, while the values under them are **plain records replaced by reference** (no proxies, no tracking, no deep diffing below the boundary).

Reach for it when profiling shows ingestion cost on data whose records change wholesale (polling dashboards, server collections, streamed lists). The contract, stated once: **records are replaced, never edited.**

```ts
const [rows, setRows] = createStore(initialRows, { shallow: true });
onPoll((fresh) => setRows(reconcile(fresh, null))); // positional at the boundary
```

Consequences:

- Reads below the boundary hand back the plain record; mutating a record in place notifies nothing.
- Records that pass through a shallow boundary stay plain permanently; ingesting a value that is already deep-tracked throws in dev.
- In a deep store, reference-keyed `<For>` works because reconcile preserves each row's proxy across payloads; shallow rows have no proxy — give `<For>` an explicit key (`keyed={(row) => row.id}`).
- `Object.freeze` does not keep a value out of tracking (stores never write to their sources).
- **When not to use it:** state you edit field-by-field (forms, editors, sparse in-place mutation) — the default deep store is optimal for that.

It's also how to keep a self-managing object (an actor, a client, an emitter) out of tracking.

## Class instances in stores

A class instance inside a store is wrapped like a plain object: its fields are tracked, and `instanceof` and `constructor` still answer the class. Getters and methods run on the store proxy (so `this` is the proxy and a getter tracks the fields it reads). Writes go through the setter: a method called on the draft inside a setter writes through the store and notifies; called outside a setter, its writes are ignored.

```ts
class Cart {
  items: { price: number }[] = [];
  get total() { return this.items.reduce((sum, i) => sum + i.price, 0); }
  add(item: { price: number }) { this.items.push(item); }
}

const [store, setStore] = createStore({ cart: new Cart() });
// <p>{store.cart.total}</p> updates when items change
setStore((s) => { s.cart.add({ price: 3 }); });
```

`markRaw(value)` keeps a self-managing object (or every instance of a class via `markRaw(MyClass)`) out of store wrapping entirely — added in 2.0.3.
