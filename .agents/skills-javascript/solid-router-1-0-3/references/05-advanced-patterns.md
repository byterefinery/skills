# Advanced Patterns

## Match filters

Each path parameter can be validated with a `MatchFilter` — an enum array, a regex, or a function. A failed filter means the route doesn't match:

```jsx
import type { MatchFilters } from "@solidjs/router";

const filters: MatchFilters = {
  parent: ["mom", "dad"], // allow enum values
  id: /^\d+$/, // only allow numbers
  withHtmlExtension: (v: string) => v.length > 5 && v.endsWith(".html"),
};

<Route
  path="/users/:parent/:id/:withHtmlExtension"
  component={User}
  matchFilters={filters}
/>
```

So `/users/mom/123/contact.html` matches, `/users/aunt/123/contact.html` does not, `/users/mom/me/contact.html` does not, and `/users/dad/23/contact` (missing `.html`) does not.

## Optional parameters

A trailing `?` makes a parameter optional — `/stories/:id?` matches `stories` and `stories/123` but not `stories/123/comments`.

## Wildcard routes

`*` matches any end of the path and must be the last path part (`foo/*any/bar` creates no routes). Name it to expose the matched tail:

```jsx
// matches foo/, foo/a/, foo/a/b/c
<Route path="foo/*" component={Foo} />

// exposes the wild part as the `any` param
<Route path="foo/*any" component={Foo} />
```

## Multiple paths

A route can match several paths with an array. The component stays mounted across them without re-rendering:

```jsx
// login -> register does not re-render the Login component
<Route path={["login", "register"]} component={Login} />
```

## Nested routes

These two definitions are equivalent:

```jsx
<Route path="/users/:id" component={User} />
```

```jsx
<Route path="/users">
  <Route path="/:id" component={User} />
</Route>
```

Only leaf `Route` nodes are given a route. To make the parent its own route too, declare it separately:

```jsx
// won't work the way you'd expect
<Route path="/users" component={Users}>
  <Route path="/:id" component={User} />
</Route>

// this works
<Route path="/users" component={Users} />
<Route path="/users/:id" component={User} />

// this also works
<Route path="/users">
  <Route path="/" component={Users} />
  <Route path="/:id" component={User} />
</Route>
```

Nesting renders through `props.children` in the parent component:

```jsx
function PageWrapper(props) {
  return (
    <div>
      <h1> We love our users! </h1>
      {props.children}
      <A href="/">Back Home</A>
    </div>
  );
}

<Route path="/users" component={PageWrapper}>
  <Route path="/" component={Users} />
  <Route path="/:id" component={User} />
</Route>;
```

You can nest indefinitely — in the onion example below the only actual route is `/layer1/layer2`, rendered as three nested divs:

```jsx
<Route
  path="/"
  component={(props) => <div>Onion starts here {props.children}</div>}
>
  <Route
    path="layer1"
    component={(props) => <div>Another layer {props.children}</div>}
  >
    <Route path="layer2" component={() => <div>Innermost layer</div>} />
  </Route>
</Route>
```

## Preload functions

Preload functions start fetching in parallel with route code loading. They fire when a route is entered and eagerly when links are hovered.

| key | type | description |
| --- | --- | --- |
| `params` | object | Route parameters (same as `useParams()` inside the component) |
| `location` | `{ pathname, search, hash, query, state, key }` | Current location info (corresponds to `useLocation()`) |
| `intent` | `"initial" \| "navigate" \| "native" \| "preload"` | `"initial"` — route first shown (page load); `"native"` — browser back/forward; `"navigate"` — router navigation or anchor click; `"preload"` — link hover, not navigating |

```js
function preloadUser({ params, location }) {
  void getUser(params.id);
}

<Route path="/users/:id" component={User} preload={preloadUser} />;
```

The return value is passed to the page component for every intent **except** `"preload"`. A common layout exports the preload/data pair from a `route.data.js` file so the data function can be imported without loading the page:

```js
// in route.data.js
import { getUser } from "./queries";
export default function preloadUser({ params }) {
  return getUser(params.id);
}
```

## Config-based routing

Routes can be a plain array (or single object) instead of JSX:

```jsx
const routes = [
  {
    path: "/users",
    component: lazy(() => import("/pages/users.js")),
  },
  {
    path: "/users/:id",
    component: lazy(() => import("/pages/users/[id].js")),
    children: [
      { path: "/", component: lazy(() => import("/pages/users/[id]/index.js")) },
      { path: "/settings", component: lazy(() => import("/pages/users/[id]/settings.js")) },
      { path: "/*all", component: lazy(() => import("/pages/users/[id]/[...all].js")) },
    ],
  },
  { path: "/", component: lazy(() => import("/pages/index.js")) },
  { path: "/*all", component: lazy(() => import("/pages/[...all].js")) },
];

render(() => <Router>{routes}</Router>, document.getElementById("app"));
```

## Scroll restoration

Back/forward scroll restoration is opt-in via `<Router scrollRestoration>` (added in 0.16.3). It sets `history.scrollRestoration = "manual"`, captures positions continuously keyed by history entry depth, persists them across reloads, and restores after the navigation settles — cancelled by the first user scroll. In 1.0.0 the restore became a single scroll once routing settles (the earlier `ResizeObserver` chase was dropped). Off by default.

## Migrations from 0.9.x

0.10 removed the Context API for non-hydrating parts of the app:

- **`<Outlet>`, `<Routes>`, `useRoutes`** — gone. Outlets are `props.children` in the page component; `<Router>` is the routes container with a `root` prop for the top-level layout.
- **`element` prop on `Route`** — removed; use `component`.
- **`data` functions & `useRouteData`** — replaced by the preload mechanism. To reproduce the old pattern, disable preloads (`<Router preload={false}>`), return a resource from your preload function, and pass `props.data` into a Context yourself.
