# Route Primitives

Primitives that read off the Router and Route context. All are exported from `@solidjs/router`.

## `useParams`

Reactive, store-like object with the current route's path parameters:

```js
const params = useParams();

// fetch user based on the id path parameter
const [user] = createResource(() => params.id, fetchUser);
```

## `useNavigate`

Returns a `navigate` method. Options:

- `resolve` (boolean, default `true`) — resolve the path against the current route
- `replace` (boolean, default `false`) — replace the history entry
- `scroll` (boolean, default `true`) — scroll to top after navigation
- `state` (any) — passed to `location.state`; serialized with the structured clone algorithm, so not all object types are supported

```js
const navigate = useNavigate();

if (unauthorized) {
  navigate("/login", { replace: true });
}
```

## `useLocation`

Reactive `location` object:

```js
const location = useLocation();

const pathname = createMemo(() => parsePath(location.pathname));
```

## `useSearchParams`

Returns a `[searchParams, setSearchParams]` tuple. The object is a proxy — access properties to subscribe to updates. Values are strings and property names retain their casing. The setter merges its object into the query string; values `''`, `undefined`, and `null` remove the key. Updates behave like a navigation (same optional second parameter as `navigate`) and auto-scroll is disabled by default.

```js
const [searchParams, setSearchParams] = useSearchParams();

return (
  <div>
    <span>Page: {searchParams.page}</span>
    <button
      onClick={() =>
        setSearchParams({ page: (parseInt(searchParams.page) || 0) + 1 })
      }
    >
      Next Page
    </button>
  </div>
);
```

## `useIsRouting`

Signal indicating whether a route Transition is in progress — useful for showing stale/pending state while a Suspended route resolves:

```js
const isRouting = useIsRouting();

return (
  <div classList={{ "grey-out": isRouting() }}>
    <MyAwesomeContent />
  </div>
);
```

## `useMatch`

Takes an accessor returning a path and returns a Memo of the match info if the current path matches:

```js
const match = useMatch(() => props.href);

return <div classList={{ active: Boolean(match()) }} />;
```

## `useCurrentMatches`

Returns all the matches for the current route — use it to read extra data you attached to route definitions:

```js
const matches = useCurrentMatches();

const breadcrumbs = createMemo(() =>
  matches().map((m) => m.route.info.breadcrumb)
);
```

## `usePreloadRoute`

Returns a function to preload a route manually — the same thing that happens on link hover, as an API:

```js
const preload = usePreloadRoute();

preload(`/users/settings`, { preloadData: true });
```

## `useBeforeLeave`

Registers a function called before leaving a route. The handler receives `from` (current Location), `to` (target path), `options` (NavigateOptions), `preventDefault()`, `defaultPrevented` (readonly boolean — true if an earlier handler already prevented), and `retry(force?)` — call `retry(true)` to force the same navigation without re-running leave handlers:

```js
useBeforeLeave((e) => {
  if (form.isDirty && !e.defaultPrevented) {
    // block immediately, prompt user async
    e.preventDefault();
    setTimeout(() => {
      if (window.confirm("Discard unsaved changes - are you sure?")) {
        e.retry(true);
      }
    }, 100);
  }
});
```

## Also exported

`useHref` and `useResolvedPath` are exported from the package index in 1.0.3 (href resolution helpers); they are not documented in the README — verify against `src/routing.ts` in the repo before relying on exact signatures.
