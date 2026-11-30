# Migrating from 1.x to 2.0

Source: `packages/solid/CHEATSHEET.md` ("What changed from 1.x") and `packages/solid/skills/solid-2.0/SKILL.md` in the solid repo at tag `solid-js@2.0.4`. The repo's maintained, section-by-section guide is `documentation/solid-2.0/MIGRATION.md` (quick checklist, core behavior changes, async data & transitions, stores, control flow, DOM, context, new in 2.0, detailed removal guide, rename/removal map) — use it for app-level migrations.

## Imports moved

| 1.x | 2.0 |
|---|---|
| `import { createStore } from "solid-js/store"` | `import { createStore } from "solid-js"` |
| `import { render } from "solid-js/web"` | `import { render } from "@solidjs/web"` |
| `"jsxImportSource": "solid-js"` | `"jsxImportSource": "@solidjs/web"` |
| `solid-js/h` / `solid-js/html` / `solid-js/universal` | `@solidjs/h` / `@solidjs/html` / `@solidjs/universal` |

## Renames

| 1.x | 2.0 |
|---|---|
| `Suspense` | `Loading` |
| `SuspenseList` | `Reveal` |
| `ErrorBoundary` | `Errored` |
| `mergeProps` | `merge` |
| `splitProps` | `omit` |
| `unwrap` | `snapshot` |
| `onMount` | `onSettled` |
| `createSelector` | `createProjection` (or `createStore(fn)`) |
| `equalFn` | `isEqual` |
| `getListener` | `getObserver` |
| `indexArray` | `mapArray` |
| `Context.Provider` | `<Context value={...}>` (context value **is** the provider) |
| `classList={{...}}` | `class={{...}}` (object/array forms) |
| `createDynamic(source, props)` | `dynamic(source)` factory (from `@solidjs/web`) |

## Removed (with replacements)

| Removed | Use instead |
|---|---|
| `batch` | Default microtask batching; `flush()` to apply now |
| `createComputed` | `createMemo` / split `createEffect` / function-form `createSignal` |
| `createResource` | Async computations + `<Loading>` (`createMemo(() => fetchX(id()))`) |
| `startTransition`, `useTransition` | Built-in transitions; `isPending` / `<Loading>` / optimistic APIs |
| `on(...)` helper | Split effects (compute phase = explicit deps) |
| `onError` / `catchError` | `<Errored>` or effect `error` option |
| `produce` | Default — store setters are draft-first |
| `createMutable` / `modifyMutable` | `createStore` with draft setters |
| `observable` | `createMemo(() => from(source))`; push out with `createEffect` |
| `Index` | `<For keyed={false}>` |
| `resetErrorBoundaries` | Boundaries heal automatically |
| `use:foo={x}` directives | `ref={foo(x)}` (arrays compose: `ref={[a, b(x)]}`) |
| `attr:` / `bool:` namespaces | Standard attribute behavior |
| `on:` / `oncapture:` | `onClick` for Solid events; ref callbacks for native listener options |
| `tabIndex` attribute | `tabindex` (lowercase) |

## Before/after patterns

```ts
// 1.x effect with dependencies + cleanup
createEffect(on(count, v => {
  console.log(v);
  return () => console.log("cleanup");
}));
// 2.0 — split effect; the compute phase is the dependency list
createEffect(
  () => count(),
  (v) => {
    console.log(v);
    return () => console.log("cleanup");
  }
);

// 1.x resource
const [user, { refetch }] = createResource(id, fetchUser);
// 2.0
const user = createMemo(() => fetchUser(id()));
// wrap reads in <Loading>; refetch => refresh(user)
```

```jsx
// 1.x
<ThemeContext.Provider value="dark"><Page /></ThemeContext.Provider>
// 2.0
<ThemeContext value="dark"><Page /></ThemeContext>

// 1.x
<Index each={items()}>{(item, i) => <Row item={item()} i={i} />}</Index>
// 2.0
<For each={items()} keyed={false}>{(item, i) => <Row item={item()} i={i} />}</For>
```

## Behavior changes to internalize

- **`createEffect` takes two arguments** — `(compute, apply)`; the single-arg form is an error.
- **Setters don't update reads immediately** — reads return the previous value until the microtask flushes (or `flush()`). In tests: `flush()` before asserting.
- **No writes inside owned scope** — writing a signal/store from inside a memo, effect compute, or component body throws in dev (`REACTIVE_WRITE_IN_OWNED_SCOPE`). Move writes to event handlers / `onSettled` / actions. `untrack` does **not** help: the guard fires on the ambient owner. Opt in narrowly with `{ ownedWrite: true }`.
- **No top-level reactive reads in a component body** — reading signals/props directly at the top of a component warns (`STRICT_READ_UNTRACKED`); same for the bodies of `<For>`/`<Show>`/`<Match>` callbacks (they are owners, not tracking scopes). Read inside JSX, a memo, an effect's compute, or hand hooks accessors (`useThing(() => props.id)`). Wrapping in `untrack` is not a fix.
- **Props are values, not accessors** — `<X v={count()} />` at the call site, never destructure props in the child. The single most common AI-generated bug.
- **Effects never compare** — when compute re-runs, apply and the previous cleanup run even if compute returned an equal value. Put a `createMemo` in front when you want equality-gating.
- **`<For>` callback shape follows keying** — default/identity: raw item + index accessor; `keyed={false}`: item accessor + stable number; custom key: both accessors.
- **`<Show>`/`<Match>` function children narrow** — non-keyed children receive accessors; keyed children receive raw values.
- **Stores: setters take a draft callback** — mutate the draft in place; returning a value is shallow replacement (no keyed reconcile — that's a projection feature). `undefined` is a real value in `merge` (overrides, not skip).
- **Async lives in computations** — return a Promise/AsyncIterable from `createMemo`/`createStore(fn)`/`createProjection`; pending reads participate in `<Loading>`.
- **`isPending` ≠ 1.x `.loading`** — fires while a value *change* is in flight, not for every fetch; a bare `refresh()` is silent — `affects(x); refresh(x)` to read as pending.
- **One error path** — async errors flow to `<Errored>` (or effect `error`); no inline `resource.error` branching.
- **`createRoot` is owned by parent by default** — detached only via `runWithOwner(null, fn)`.
- **Refs are functions** — `ref={el => ...}`; arrays compose; `use:` gone.
- **Boolean attributes are presence/absence** — `<video muted={false} />` removes the attribute.
- **Built-in attributes are lowercase** — `tabindex` not `tabIndex`; event handlers stay camelCase.
- **Event handlers bind once** — the binding expression is not reactive (`onClick={cond() ? a : b}` picks at mount).
- **Inputs are not strictly controlled** — draft-signal pattern for editable fields; a re-run of `value={x()}` overwrites uncommitted text (dev warns `UNCOMMITTED_INPUT_OVERWRITTEN`).
- **`createTrackedEffect` is deprecated** — retained for migration; use split `createEffect` or `onSettled`.
- **Server writes are deprecated** — setter writes on the server are tolerated as data-only today with a `[SERVER_WRITE]` warning (once per process per category); server render is pure — change enters through async sources, never setters.
