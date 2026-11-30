# Control flow — For, Repeat, Show, Switch, Loading, Errored, Reveal, dynamic

Source: `documentation/solid-2.0/03-control-flow.md` and `CHEATSHEET.md` in the solid repo at tag `solid-js@2.0.4`. Control-flow components import from `solid-js` (also re-exported from `@solidjs/web`).

## Contents

- List rendering (For) and ranges (Repeat)
- Conditionals (Show, Switch/Match)
- Async boundary (Loading)
- Error boundary (Errored)
- Reveal (sibling coordination)
- Dynamic components (dynamic / Dynamic)
- Client-only components (clientOnly)
- Context
- Children and lazy

## List rendering: For

One list primitive with explicit keying. The callback argument shapes depend on the keying mode:

- **Default / `keyed={true}`** (identity): `item` is the **raw value**, `index` is an **accessor** (keyed rows can move).
- **`keyed={false}`** (replaces `Index`): `item` is an **accessor**, `index` is a **plain number** (stable by position).
- **`keyed={(item) => key}`** (custom key): **both** arguments are accessors.

```tsx
import { For } from "solid-js";

<For each={todos()}>
  {(todo, i) => <TodoRow todo={todo} index={i()} />}
</For>

// Index-style (reuse by position)
<For each={todos()} keyed={false}>
  {(todo, i) => <TodoRow todo={todo()} index={i} />}
</For>

// Custom key
<For each={todos()} keyed={(t) => t.id} fallback={<EmptyState />}>
  {(todo) => <TodoRow todo={todo()} />}
</For>
```

- `fallback` renders when the list is empty.
- Avoid dynamic boolean `keyed` values with function children — the callback shape is mode-specific; use a literal `true`, literal `false`, or a key function.
- **The callback body is an owner, not a tracking scope** — reading an accessor argument at the top of the callback freezes it at the initial value (dev warns `STRICT_READ_UNTRACKED`). Read accessors in JSX, a memo, or an effect.

## Range/count rendering: Repeat

Renders based on `count` (and optional `from`) with **no list diffing**. The child receives a **plain number** (not an accessor) — the slot is stable. Primarily for store-backed lists where the data at each index manages its own granular updates:

```tsx
<Repeat count={store.items.length} fallback={<EmptyState />}>
  {(i) => <Row name={store.items[i].name} status={store.items[i].status} />}
</Repeat>

// Skeletons / windowing
<Repeat count={10}>{(i) => <Skeleton key={i} />}</Repeat>
<Repeat count={visibleCount()} from={start()}>{(i) => <Row index={i} />}</Repeat>
```

## Conditionals

`Show` supports element or function children. Non-keyed function children receive a **narrowed accessor**; keyed (`keyed`) function children receive the raw narrowed value.

```tsx
<Show when={user()} fallback={<Login />}>
  {(u) => <Profile user={u()} />}
</Show>

// Keyed form — treats value identity as the switching condition
<Show when={user()} keyed>
  {(u) => <Profile user={u} />}
</Show>
```

`Switch` picks the first matching `Match`; `Match` supports element or function children with the same keyed/non-keyed narrowing rules as `Show`.

```tsx
<Switch fallback={<NotFound />}>
  <Match when={route() === "home"}><Home /></Match>
  <Match when={route() === "profile"}>{() => <Profile />}</Match>
</Switch>
```

## Async boundary: Loading

`Loading` shows `fallback` while async values required by its subtree are not ready. Once content has rendered, revalidation keeps it visible (stale-while-revalidating); use `isPending` for in-flight-change UI (see 04-async-and-actions).

```tsx
<Loading fallback={<Spinner />}>
  <UserProfile id={params.id} />
</Loading>
```

**The `on` prop** — a dependency list: a tracked expression whose value is irrelevant (what matters is what it reads). Whenever anything it reads changes, the boundary stops waiting on its current content and shows its fallback again if something under it is still pending. It takes a **value, not a function** — `on={id()}`, not `on={() => id()}`; multiple dependencies via an array: `on={[query(), page()]}`.

```tsx
// Without on: stale content shown during revalidation
// With on: a change to id shows the fallback while the new profile loads
<Loading on={id()} fallback={<Spinner />}>
  <UserProfile id={id()} />
</Loading>
```

If the same data is also read outside the boundary, the frame waits on that read and the fallback is never seen — dev warns `LOADING_ON_OUTSIDE_HOLD`; move the outside read under the boundary so one hold owns the data.

## Error boundary: Errored

The single error path: async errors propagate through the reactive graph to `Errored` (or an effect's `error` option). No inline `.error` branching. The fallback can be static or a callback `(err, reset)` — `reset` is an action that re-runs the errored branch (boundaries heal automatically; `resetErrorBoundaries` is gone).

```tsx
<Errored
  fallback={(err, reset) => (
    <div>
      <p>Something went wrong.</p>
      <pre>{String(err())}</pre>
      <button onClick={reset}>Retry</button>
    </div>
  )}
>
  <Page />
</Errored>
```

**Reporting what a boundary caught** — `configureClientErrors({ onError(error, { ownerPath, boundaryPath }) })` from `solid-js` (or `render(..., undefined, { onError })` per root) fires when an `Errored` collects a failure and renders its fallback. Uncaught errors are different: nothing contained them, the reactive system halts (`REACTIVITY_HALTED`), and the error goes to `reportError` (`window.onerror` etc.). An effect's own `error` arm is author handling and is not reported.

## Reveal: coordinating sibling Loadings

Replaces `SuspenseList`. Coordinates the reveal timing of sibling `Loading` boundaries:

- `order` — `"sequential"` (default; boundaries reveal in DOM order), `"together"` (the whole group waits, then reveals at once), `"natural"` (each reveals as its own data resolves; its purpose is nesting).
- `collapsed` — boolean, sequential only: boundaries past the frontier render nothing instead of their own fallback.

```tsx
<Reveal>
  <Loading fallback={<Skeleton />}><ProfileHeader /></Loading>
  <Loading fallback={<Skeleton />}><Posts /></Loading>
</Reveal>

<Reveal order="together">...</Reveal>
<Reveal collapsed>...</Reveal>
```

Nesting: a nested `<Reveal>` is a single composite slot to its parent; group membership is direct-children-only — a `<Loading>` or `<Errored>` nested inside another slot's content severs coordination for its subtree. SSR: `renderToString` supports `sequential` (without `collapsed`) and `natural`; `order="together"` and `collapsed` require streaming (`renderToStream`).

## Dynamic components: the `dynamic` factory

`dynamic(source)` from `@solidjs/web` (the 1.x `createDynamic(source, props)` is gone) is a `lazy`-style factory: given a source that produces a component or native tag name, it returns a **stable `Component<P>`** whose identity is driven reactively. Children, refs, and reactive props flow through the normal JSX path.

```tsx
import { dynamic } from "@solidjs/web";

const Active = dynamic(() => (isEditing() ? Editor : Viewer));
return <Active value={value()} />;

// Native tag swap
const Tag = dynamic(() => (multiline() ? "textarea" : "input"));
```

- `<Dynamic component={...}>` (the 1.x JSX wrapper) is **deprecated** — kept in 2.0 (no runtime warning) but new code should use the factory.
- The source evaluation is shared across all mounted instances; source may be async and composes with `Loading`/`Errored` through the normal not-ready flow (see 04 for SSR serialization rules on async sources).
- `dynamicComponent(source)` (from `solid-js`, re-exported by `@solidjs/web`) is the component-only form — for sources that only ever answer with a component (e.g. server components); it never retains the element runtime.
- Hoist the factory per component instance (inside `<For>`/render callbacks, the callback body is the place) or per module for a constant tag.

## Client-only components: clientOnly

`clientOnly(() => import("./Chart.jsx"))` from `@solidjs/web` wraps a dynamically imported component so it renders **only in the browser**: the server renders `props.fallback` (and nothing else) and never starts the import; the client claims the server's fallback DOM at hydration, then swaps in the component after the tree has settled. Composes with **no** `Loading` boundary (avoids suspense entirely) and its code never runs on the server — the tool for browser-only libraries (`window`, DOM measurement).

```tsx
import { clientOnly } from "@solidjs/web";

const Chart = clientOnly(() => import("./Chart.jsx"));
<Chart fallback={<div>Loading chart…</div>} data={data()} />;
```

Pass `{ lazy: true }` to defer the import to first render (by default it starts at module load). All instances share the loaded module; the importer is invoked at most once.

## Context

The **context value is the provider component** — `Context.Provider` is gone.

```tsx
import { createContext, useContext } from "solid-js";

// Default-less — the canonical form. No Provider → throws ContextNotFoundError.
const TodosContext = createContext<TodosCtx>();

function App() {
  return (
    <TodosContext value={createTodos()}>
      <TodoList />
    </TodosContext>
  );
}

function TodoList() {
  const [todos, { addTodo }] = useContext(TodosContext); // typed as TodosCtx, no | undefined
}

// Default form — reserved for primitive fallbacks (theme, locale, frozen config)
const Theme = createContext<"light" | "dark">("light");
const theme = useContext(Theme); // "light" outside any Provider
```

- `createContext<T>()` without a default is typed `Context<T>`: `useContext` returns `T` directly and throws `ContextNotFoundError` when no Provider is mounted. Drop the 1.x `useX`-with-throw wrapper hooks.
- `undefined` is never a context value — it means "not provided". For an optional context use `null`: `createContext<T | null>(null)`.
- Context is for state that belongs to a subtree, including app-wide state under SSR: a value created inside a component is created once per request and the Provider owns and disposes it. **Module scope is shared by every request in the same process** — reserve it for constants (and the `createContext` call itself).

## Children and lazy

```tsx
import { children, lazy } from "solid-js";

const list = children(() => props.children); // resolve once
list.toArray();

const Heavy = lazy(() => import("./Heavy")); // async component; pairs with Loading
```

Component types (from `solid-js`): `Component<P>` (no implicit children), `VoidComponent<P>` (forbids children), `ParentComponent<P>` (optional renderer-neutral `Element` children), `FlowComponent<P, C>` (requires children of type C). For renderer-neutral values use `Element` from `solid-js` — the `JSX` namespace is no longer exported from `solid-js` (see 08-typescript-jsx-transform).
