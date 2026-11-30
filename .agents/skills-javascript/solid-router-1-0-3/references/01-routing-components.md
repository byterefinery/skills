# Routing Components

## `<Router>`

The main router component for the browser. It doubles as the routes container — children can only be `<Route>` components (or a route config array/object).

| prop | type | description |
| --- | --- | --- |
| `children` | `JSX.Element`, `RouteDefinition`, or `RouteDefinition[]` | The route definitions |
| `root` | Component | Top level layout component — the ideal place for navigation and context providers |
| `base` | string | Base URL to use for matching routes |
| `actionBase` | string | Root URL for server actions, default `/_server` |
| `preload` | boolean | Enables/disables preloads globally, default `true` |
| `explicitLinks` | boolean | Disables all anchors being intercepted and instead requires `<A>`. Default `false` |
| `url` | string | The URL to match (used for SSR; on the server `Router` defaults to static behavior) |
| `scrollRestoration` | boolean | Opt-in manual scroll restoration for back/forward navigation (added 0.16.3) |

## `<A>`

Like the `<a>` tag but supports automatic base-path + relative-path resolution and active class styling (requires client-side JavaScript).

The `<A>` tag gets an `active` class when its `href` matches the current location, `inactive` otherwise. By default matching includes descendants (href `/users` matches `/users` and `/users/123`) — use the boolean `end` prop to require an exact match. This matters for a link to `/`, which would otherwise match everything. In 1.0.3, `aria-current="page"` is only set when the link's query also matches (parameter order aside); the active class remains path-only.

| prop | type | description |
| --- | --- | --- |
| `href` | string | Path of the route to navigate to. Resolved relative to the route the link is in; prefix with `/` to refer to the root |
| `noScroll` | boolean | Turn off the default scroll-to-top on navigation |
| `replace` | boolean | Don't add a new entry to browser history |
| `state` | unknown | Value pushed to the history stack when navigating |
| `inactiveClass` | string | Class applied when the link is inactive |
| `activeClass` | string | Class applied when the link is active |
| `end` | boolean | `true` = active only on exact `href` match; `false` (default) = active when the current location starts with `href` |

Server-rendered output example (from the SSR test suite):

```html
<a href="/docs/intro" class=" active" link aria-current="page">here</a>
<a href="/other" class="inactive" link>go</a>
```

Links with a `target` attribute (e.g. `<a target="_self">`) are not intercepted; links with a non-http(s) scheme (`mailto:`, `tel:`, `blob:`, …) are never intercepted.

## `<Navigate>`

Immediately navigates to the provided path as soon as it renders. `href` may be a function receiving `{ navigate, location }` for dynamic paths:

```jsx
function getPath({ navigate, location }) {
  return "/some-path";
}

// Navigating to /redirect redirects to the result of getPath
<Route path="/redirect" component={() => <Navigate href={getPath} />} />;
```

## `<Route>`

| prop | type | description |
| --- | --- | --- |
| `path` | string | Path partial defining the route segment |
| `component` | Component | Component rendered for the matched segment |
| `matchFilters` | MatchFilters | Additional constraints for matching the route's parameters |
| `children` | JSX.Element | Nested `<Route>` definitions |
| `preload` | RoutePreloadFunc | Function called during preload or when the route is navigated to |

## Alternative routers

### Hash mode

Switches matching from `location.pathname` to the URL hash:

```jsx
import { HashRouter } from "@solidjs/router";

<HashRouter />;
```

### Memory mode

For testing in non-browser environments:

```jsx
import { MemoryRouter } from "@solidjs/router";

<MemoryRouter />;
```

### SSR / static routing

Use `StaticRouter` directly, or let the browser `Router` default to static behavior on the server by passing the URL:

```jsx
import { isServer } from "solid-js/web";
import { Router } from "@solidjs/router";

<Router url={isServer ? req.url : ""} />;
```

SSR example from the test suite:

```jsx
import { renderToString } from "solid-js/web";
import { A, Route, StaticRouter } from "@solidjs/router";

const html = renderToString(() => (
  <StaticRouter url={req.url}>
    <Route path="/docs/intro" component={Intro} />
  </StaticRouter>
));
```

## SPAs in deployed environments

A client-side router without SSR needs host-level rewrites so deep links don't 404 on the CDN.

Netlify — `_redirects` file:

```
/*   /index.html   200
```

Vercel — `vercel.json`:

```json
{
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}
```
