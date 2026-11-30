# Data APIs

Optional APIs built on the preload mechanism for parallel, cache-aware data fetching.

## `query`

Wraps a fetcher in a cached query function. Arguments must be serializable — they become part of the cache key:

```jsx
const getUser = query(async (id) => {
  return (await fetch(`/api/users/${id}`)).json();
}, "users"); // query key + serialized arguments
```

What the cache does:

1. Dedupes on the server for the lifetime of the request.
2. Fills a 5-second preload cache in the browser — hover preloads and enter-route preloads dedupe against it.
3. Provides a reactive refetch mechanism keyed by query key, so routes that aren't new can retrigger on action revalidation.
4. Serves as a back/forward cache for up to 5 minutes in the browser. User-initiated navigation and link clicks bypass it; revalidation or a new fetch updates it.

Key helpers on the cached function:

```ts
getUser.key; // "users"
getUser.keyFor(5); // "users[5]"
```

Revalidate with the exported `revalidate` method, or return `revalidate` keys from actions. Passing the whole key invalidates all entries for that query; `keyFor` invalidates a single entry.

Typical pairing with a preload function:

```js
// preload function
function preloadUser({ params, location }) {
  void getUser(params.id);
}

<Route path="/users/:id" component={User} preload={preloadUser} />;
```

## `createAsync`

Light wrapper over `createResource`: the tracking function works like `createMemo`, expects a promise, and turns it into a Signal. Reading before the promise settles triggers Suspense/Transitions. It preserves the `latest` field from `createResource` (to be removed in the future).

```jsx
const user = createAsync(() => getUser(params.id));
return <h1>{user().name}</h1>;
// or
return <h1>{user.latest.name}</h1>;
```

Calling a `query` function directly inside `createResource` won't work properly — the fetcher isn't reactive and it won't invalidate properly. Use `createAsync`.

## `createAsyncStore`

Like `createAsync` but backed by a deeply reactive store — good for large models that receive fine-grained updates. Also supports (future-removed) `latest`:

```jsx
const todos = createAsyncStore(() => getTodos());
```

## `action`

Data mutations that can trigger invalidations and further routing. Actions only work with POST requests, so put `method="post"` on the form:

```jsx
import { action, revalidate, redirect } from "@solidjs/router";

const myAction = action(async (data) => {
  await doMutation(data);
  throw redirect("/", { revalidate: getUser.keyFor(data.id) }); // throw a response to redirect
});

// in component
<form action={myAction} method="post" />
// or
<button type="submit" formaction={myAction}></button>
```

### `.with()`

Actions bind typed arguments instead of `FormData`, similar to `bind`:

```js
const deleteTodo = action(api.deleteTodo);

<form action={deleteTodo.with(todo.id)} method="post">
  <button type="submit">Delete</button>
</form>
```

### Second argument

`action(fn)` accepts a name or an options object `{ name, onComplete }`. `name` identifies SSR actions that aren't server functions (it provides the stable reference form `action` attributes need across SSR). `onComplete` configures post-completion behavior and does not run when JavaScript is disabled.

## `useAction`

Wraps an action outside a form so it can be called directly — this is where the router context comes from:

```jsx
const submit = useAction(myAction);
submit(...args);
```

Outside a form you can pass custom (typed) data instead of `FormData`. Unlike forms, `useAction` requires client-side JavaScript and is not progressive-enhancement friendly. Calling the raw action function directly in development throws a descriptive error pointing at `useAction` (added in 1.0.1).

## `useSubmission` / `useSubmissions`

Inject optimistic updates while an action is in flight. `useSubmissions` returns all matching submissions, `useSubmission` the latest. Both accept the action and an optional filter function over the input:

```jsx
type Submission<T, U> = {
  readonly input: T;
  readonly result?: U;
  readonly pending: boolean;
  readonly url: string;
  clear: () => void;
  retry: () => void;
};

const submissions = useSubmissions(action, (input) => filter(input));
const submission = useSubmission(action, (input) => filter(input));
```
