---
name: solid-router-1-0-3
description: Solid Router 1.0.3 — the official router for SolidJS 1.x. Covers the Router/Route/A/Navigate components, dynamic routes with params, optional segments, match filters, and wildcards, nested routes via props.children, preload functions with intent, data APIs (query, createAsync, createAsyncStore, action, useAction, useSubmission(s)), response helpers (redirect, reload, json), router primitives (useParams, useNavigate, useLocation, useSearchParams, useIsRouting, useMatch, useCurrentMatches, usePreloadRoute, useBeforeLeave), HashRouter/MemoryRouter/StaticRouter, config-based routing, opt-in scrollRestoration, and SSR. Use when building Solid.js apps with client-side routing, SPA navigation, data fetching with preloads, or server-side rendering with Solid.js 1.x and SolidStart 2.0.
license: MIT
compatibility: "Requires Solid.js 1.x — router 1.x pairs with Solid 1.x and SolidStart 2.0. JSX transform via babel-preset-solid or @babel/plugin-transform-react-jsx."
metadata:
  tags:
    - javascript
    - solidjs
    - routing
    - frontend
    - spa
---

# solid-router 1.0.3

## Overview

`@solidjs/router` v1.0.3 is the official router for SolidJS 1.x. It brings fine-grained reactivity to route navigation so a single-page app becomes multi-paged without full page reloads. 1.0.0 is a version realignment of the API-stable 0.16 line, not a breaking change, so `^1.0.0` has normal caret semantics.

Core features:

- **All routing modes** — history-based `Router`, hash-based `HashRouter`, static/SSR `StaticRouter` (or `Router` on the server), and `MemoryRouter` for tests
- **TypeScript** — full integration for type-safe development
- **Universal rendering** — seamless client and server rendering
- **Declarative routes** — define routes as `<Route>` components or as a config array/object
- **Preload functions** — parallel data fetching with the render-as-you-fetch pattern; preloads fire on navigation and on link hover
- **Dynamic parameters** — `:param`, optional `:param?`, wildcards `*`, `matchFilters` validation
- **Data APIs with caching** — `query` (dedupe, 5s preload cache, back/forward cache up to 5 min), `createAsync`, `createAsyncStore`, `action` with response helpers

## Usage

```bash
npm add @solidjs/router
```

```jsx
import { render } from "solid-js/web";
import { Router, Route } from "@solidjs/router";

import Home from "./pages/Home";
import Users from "./pages/Users";

const App = (props) => (
  <>
    <h1>My Site with lots of pages</h1>
    {props.children}
  </>
);

render(
  () => (
    <Router root={App}>
      <Route path="/users" component={Users} />
      <Route path="/" component={Home} />
      <Route path="*404" component={NotFound} />
    </Router>
  ),
  document.getElementById("app")
);
```

Links can be plain `<a>` tags (intercepted automatically) or the router's `<A>`, which adds active/inactive class styling:

```jsx
<nav>
  <A href="/about">About</A>
  <a href="/">Home</a>
</nav>
```

Route components read params reactively:

```jsx
import { useParams } from "@solidjs/router";

export default function User(props) {
  const params = useParams();
  return <h1>User {params.id}</h1>;
}
```

## Gotchas

- **Only leaf `Route` nodes become routes.** A `<Route path="/users" component={Users}>` that also has children does NOT register `/users` as a route — declare the parent path explicitly alongside the nested children.
- **No `<Outlet>`, `<Routes>`, or `useRoutes`** (removed in 0.10). Nested routes render through `props.children` in the parent component, and `<Router>` itself is the routes container — its children can only be `<Route>` components. Top-level layout goes in `root`.
- **The `element` prop is gone from `Route`** — use `component`.
- **Actions only work with POST requests** — put `method="post"` on the form, or call the action via `useAction`.
- **`useSearchParams` values are strings** in a proxy object — access properties to subscribe; set `''`, `undefined`, or `null` to remove a key. Updates behave like navigation (auto-scroll disabled).
- **`<A>` matching is prefix-based by default** — `href="/"` matches everything and `/users` matches `/users/123`. Use the `end` prop for exact matching (especially for a root link).
- **Preload return values are dropped when `intent` is `"preload"`** — they are only passed to the page component for `initial`, `native`, and `navigate` intents.
- **Don't call a `query` function directly inside `createResource`** — the fetcher isn't reactive and invalidation breaks. Use `createAsync(() => myQuery(id))`.
- **1.0.3 behavior** — `<A>` sets `aria-current="page"` only when the link's query also matches the current location (parameter order aside), so `/?tag=a` and `/?tag=b` are no longer all marked current. The active class still matches on the path only.
- **Non-http(s) links are never intercepted** (`mailto:`, `tel:`, `blob:`, `data:`, …, fixed in 1.0.1). To opt a specific link out of interception, give it any `target` value (e.g. `<a target="_self">`), or set `explicitLinks` on the router to require `<A>` everywhere.
- **Navigation `state` uses the structured clone algorithm** — some object types (functions, DOM nodes) cannot be passed.
- **Routes sharing the same path match are treated as the same route** — to force a re-render on param change (e.g. for transitions), wrap the component in a keyed `<Show when={params.id} keyed>`.
- **SSR actions need a stable unique name** — `action(fn, "my-action")` — because form `action` attributes must serialize identically on server and client.
- **Deep links 404 on CDNs without SPA rewrites** — add a fallback redirect to `index.html` (Netlify `_redirects`, Vercel `rewrites`); see 05-advanced-patterns.

## References

- [01-routing-components](references/01-routing-components.md) — Router/Route/A/Navigate props, Hash/Memory/StaticRouter, SSR, SPA deploy rewrites
- [02-route-primitives](references/02-route-primitives.md) — useParams, useNavigate, useLocation, useSearchParams, useIsRouting, useMatch, useCurrentMatches, usePreloadRoute, useBeforeLeave
- [03-data-apis](references/03-data-apis.md) — query, createAsync, createAsyncStore, action, useAction, useSubmission(s)
- [04-response-helpers](references/04-response-helpers.md) — redirect, reload, json and the throw-response pattern
- [05-advanced-patterns](references/05-advanced-patterns.md) — match filters, optional/wildcard/multi-path routes, nested routes, preload functions, config-based routing, scrollRestoration, migrations
