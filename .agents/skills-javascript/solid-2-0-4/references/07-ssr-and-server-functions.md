# SSR, the HTTP exchange, server functions, server components

Source: `documentation/solid-2.0/10-server-functions.md`, `11-server-components.md`, `12-ssr-http.md` in the solid repo at tag `solid-js@2.0.4`. Everything here lives in `@solidjs/web` (and its subpaths) — in 2.0 the HTTP exchange moved from SolidStart into core, so any Vite app can server-render, stream, and shape responses without a metaframework.

## Contents

- Render entry points and streaming
- The request event and response head
- Cookies
- Server functions ("use server")
- Response helpers and error sanitization
- GET, live, broadcast, invoke
- Server components (experimental)
- Error hooks and tracing

## Render entry points

Client (`@solidjs/web` in the browser): `render(code, element)`, `hydrate(code, element)` — hydration happens once, at t = 0.

Server (`@solidjs/web` under the `node`/`deno`/`worker` conditions):

- `renderToString(code)` — synchronous; async boundaries render their fallbacks.
- `renderToStream(code, options?)` — the streaming renderer: the shell flushes first, and each async boundary streams its resolved fragment plus the activation script that swaps it in. The result is also a thenable — `await renderToStream(...)` resolves once the tree settles with the fully-resolved HTML string. Render errors go to `onError` and the promise still resolves with the HTML produced; the one rejection is the `signal` option aborting.

The stream is consumed through exactly **one** of `pipe(writable)`, `pipeTo(writable)` (web `WritableStream`; returns a promise), or the `readable` getter (a `Response`-body-ready `ReadableStream`):

```tsx
import { renderToStream } from "@solidjs/web";

export function handler(request: Request): Response {
  const stream = renderToStream(() => <App />);
  return new Response(stream.readable, { headers: { "content-type": "text/html" } });
}
```

The document needs the hydration script ahead of the app markup: `generateHydrationScript({ nonce?, eventNames? })` returns it as a string, and `<HydrationScript />` renders it in JSX documents. In hand-built documents the render output ends with the serialized hydration records in a classic inline script, so the client entry must run after it (deferred module or `defer` classic — never `async`); `<HydrationScript />` documents handle ordering themselves.

`onHydrationEnd(callback)` (`solid-js`, `@experimental`) runs once when the hydration phase ends (root pass over and every streamed boundary resumed or cancelled) — for test tooling and markers, register it after calling `hydrate()`.

## The request event and response head

The per-request context is the **request event** (`{ request: Request; locals }`): `getRequestEvent()` (from `@solidjs/web`) reads it anywhere under a request scope (component bodies during SSR, server function bodies, loaders); `provideRequestEvent(event, cb)` (from `@solidjs/web/storage`) establishes the scope. `RequestEventLocals` is the typing seam — module-augment `@solidjs/web` to type `locals` keys (the augmenting file must be a module; don't give a `.d.ts` a sibling `.ts`'s basename).

```ts
declare module "@solidjs/web" {
  interface RequestEventLocals { user: User }
}
```

**The response head from the render tree** — `httpStatus(code, text?)` and `httpHeader(name, value, { append? })` from `@solidjs/web` declare status/headers during SSR **for the lifetime of the calling reactive scope**, writing to the request event's `response` head (the `ResponseStub`). They are scope-tied declarations, called bare in component bodies (including behind an `if`), and **retract** on scope disposal (restore the prior value). On the client both are no-ops. Under streaming, status and headers must be decided by content in the shell — `httpHeader` is a shell-time API; use `deferStream` on the source that decides the status if it must be waited for.

```tsx
import { httpStatus, httpHeader } from "@solidjs/web";

function NotFound() {
  httpStatus(404);
  httpHeader("cache-control", "no-store");
  return <h1>Not found</h1>;
}
```

**Handler lifecycle** — the core protocol is `createRequestEvent(request)` + `provideRequestEvent` + `createSSRResponse(renderToStream(...), event)` for page results, and `commitEventResponse(response)` for any other `Response` (middleware early return, API result). Middleware composes as `(request, next) => Response` via `composeMiddleware([...])`; the chain runs inside the request scope, and nothing reaches the wire until the outermost middleware returns.

## Cookies

Core ships the **codec**, not a session system: `parseCookieHeader(header)` and `serializeCookie(name, value, options)` from `@solidjs/web` (dependency-free, percent-encoded, both entries export the real implementation). The blessed pattern:

```ts
const cookies = parseCookieHeader(event.request.headers.get("cookie"));
event.response.headers.append("set-cookie",
  serializeCookie("session", token, { httpOnly: true, secure: true, sameSite: "lax", maxAge: 7 * 24 * 60 * 60 }));
```

Reads are a request-only view (an appended `Set-Cookie` does not read back); writes are `Headers.append` semantics with no scope and no retraction; the moment the head commits, the stub's mutating methods throw in the dev build (console.error + no-op in production). Multiple `Set-Cookie` values always travel as separate entries. Sessions are app-layer — the docs' recommended composition is `@remix-run/cookie` (signed, not encrypted) over the request event.

## Server functions ("use server")

A function-level `"use server"` directive (compiled by the build plugin) extracts the function to the server build and replaces it with a fetch-backed reference on the client; a module-level directive does the same for every export. **The directive boundary is the privacy mechanism** — anything referenced only inside the body never reaches the client. The compiler's only contract is the directive; per-function server concerns (validation, auth, logging, rate limiting) are lines of code **inside the body**, global concerns are the handler/transport hooks.

```ts
export async function addTodo(title: string) {
  "use server";
  await db.insert(title);
  return reload({ revalidate: "todos" });
}
```

Runtime (`@solidjs/web/server-functions`):

- **Server**: `handleServerFunctionRequest(request)` — the web-standard HTTP handler (dispatch the app's `/_server*` paths to it; import `"virtual:solid-server-function-manifest"` in the entry). All policy layers are optional hooks on `configureServerFunctionsServer(...)`: `createEvent`, `provideEvent`, `wrapInvocation` (per-invocation seam — auth guards, logging, error mapping), `transformResult` / `transformDirectResult`, `collectFlightData` (single-flight), `handleNoJS` (no-JS form posts).
- **Client**: `configureServerFunctionsClient({ endpoint?, codec?, fetch?, prepareRequest?, ... })` — endpoint defaults to `/_server`. Calls POST to the call's data address (`<endpoint>/data/<id>`); argument encoding is plain JSON by default (a lone string/FormData/File/Blob goes as-is), and values JSON can't carry (Dates, Maps, Sets, typed arrays, cycles) throw unless you opt in once via `enableRichArguments()` from `@solidjs/web/server-functions/rich-args`. **Treat arguments as untrusted input** — TypeScript types are fiction at the boundary; check them in the function body.
- In a function body, `getRequestEvent()` reads the event and `getServerFunctionInvocation()` reads the in-flight call's id.
- Version skew is recognizable on the wire: an unknown well-formed address gets a 404 labelled `X-Server-Function-Unknown` (client rejection carries `error.unknownFunction: true` — recover by reloading); a `buildId` mismatch answers 409 the same way.

**Thrown errors are sanitized by default** — a plain thrown value reaches the client as a generic `"Internal Server Error"` outside dev builds (dev keeps full fidelity). Intentional client-facing errors: `respond(error, { status })` / thrown envelopes, or `markSafeError(error)` (brand; check with `isSafeError`).

## Response helpers

`redirect`, `reload`, `respond` from `@solidjs/web` — usable from server functions **and** client-side actions, same meaning both sides:

```ts
return redirect("/dashboard", { revalidate: "session" }); // control flow, 302 default
return reload({ revalidate: "todos" });                    // "refetch your data"
return respond(item, { status: 201, revalidate: "items" }); // value + HTTP metadata
```

They are typed by meaning, not by construction: `respond(value)` is typed as `value`; `redirect()`/`reload()` never appear in the return type (`<T = never>`). `respond()` produces a `ResponseEnvelope` — a real `Response` with a JSON body, so no-JS consumers get real JSON while scripted callers get the in-memory value; check with `isResponseEnvelope()`. To scripted callers, redirect statuses are masked to 200 and carried in `X-Server-Function-Redirect` (decode with `decodeRedirectHeaderValue`); unscripted callers get the real 3xx.

## The extension surface (shipped)

| Lifetime | Surface |
|---|---|
| Declaration-static | `GET(fn)` (cacheable GET reads, args codec-encoded in the query — `serverFunctionUrl(fn, ...args)` renders that url for preload/prefetch); `live(fn)` (standing answer: a reconnecting async iterable, `onstatus` callback, implies GET); `broadcast(fn)` (one live render shared by every viewer with the same arguments — implies `live`); `withMeta(fn, meta)` + `getServerFunctionMetadata(fn)` / `isServerFunction(fn)` |
| Session-dynamic | `prepareRequest(init, { id, meta })` client hook (e.g. OAuth bearer tokens) — single hook, not a chain; server-side global policy is the handler hooks |
| Call-scoped | `invoke(fn, options, ...args)` — bounded options only: `signal` (cancel), `keepalive`, `priority`; never a `RequestInit` passthrough |

`live(fn)` connects over the GET transport at `<endpoint>/live/<id>` as an event stream (SSE framing, heartbeat, `Last-Event-ID` reconnection); each iteration is its own connection with backoff. A live source read by a memo/projection is **hybrid by default under SSR** (first value into markup, client reconnects after hydration).

## Server components (experimental)

**A server component is a function returned from a server function** — no new component API, no `"use client"`. The server function's arguments are the server's inputs; the returned component's props are client positions (**slots**) the server marks but never renders. On the client, `dynamicComponent` (from `solid-js`) is the entire consumption surface: a server-function call resolving to a frame stream produces a stable per-call component, so a refetch of the same call **morphs in place** — client state inside the boundary survives server updates. The governing invariant is **single-copy**: content travels as HTML, values as data records, never both.

**Writing one:**

```tsx
async function getStory(id: number) {
  "use server";
  const story = await db.stories.get(id);
  return props => (
    <article>
      <h1>{story.title}</h1>                 {/* server content — HTML, never serialized */}
      <section>
        {story.comments.map(c => (
          <props.comment $key={c.id} cid={c.id}>   {/* render-prop slot */}
            <p>{c.text}</p>
          </props.comment>
        ))}
      </section>
      <footer>{props.children}</footer>      {/* direct-insert slot */}
    </article>
  );
}
```

**Using one:**

```tsx
import { dynamicComponent } from "solid-js";

function StoryPage(props) {
  const Story = dynamicComponent(() => getStory(props.storyId));
  return (
    <Story comment={p => <CollapsibleComment cid={p.cid}>{p.children}</CollapsibleComment>}>
      <ShareBar />
    </Story>
  );
}
```

Enabling in a Vite app: `serverFunctions: { components: true }` on `@solidjs/vite-plugin`. Hand-rolled (the `examples/hackernews` app does this with no Vite): install `frameTransformResult` / `frameTransformDirectResult` / `frameTransformFlightResult` (from `@solidjs/web/frames/server`) on `configureServerFunctionsServer`, call `installServerComponents()` (from `@solidjs/web/frames`) before `hydrate`, and optionally render the document with the `ServerComponentPlugin` + `SERVER_COMPONENT_BOOTSTRAP` for a zero-request t=0 boot. The one hard rule: **hydration happens once, at t = 0, and never again** — post-load responses carry server content and slot args only. Cost: ~6.5 KB min+gzip for the client machinery on top of server functions; apps that import none of it pay zero. Excluded from 2.0 stability guarantees — API and wire format may change.

Reference apps in the repo: `examples/hackernews` vs `examples/hackernews-spa` (same app, markup on server vs client), `examples/todos` vs `examples/todos-server`, `examples/chat` (server-owned markup) vs `examples/chat-client` (client-owned streaming over a `"use server"` async generator), `examples/board` (live data source + optimistic store), `examples/canvas` (multiplayer over `broadcast`), `examples/server-dbmon` (live server-rendered dashboard, `/` vs `/spa`).

## Error hooks and tracing

- **Client**: `configureClientErrors({ onError(error, { ownerPath, boundaryPath }) })` (from `solid-js`) or `render(..., undefined, { onError })` — fires when an `Errored` collected a failure and renders its fallback.
- **Server**: `configureServerErrors({ onError(error, { kind, handling, boundary, functionId, direct, ownerPath, event }) })` (from `@solidjs/web`) — the one seam for reporting and mapping every handled failure (render fallback, fragment rejection, server-function throw, serialization). The hook's return value, when given, is what the client receives. Per-request `onError` on `renderToStream`/`handleServerFunctionRequest` overrides the ambient hook.
- **Tracing**: `getTraceContext()` (from `@solidjs/web`) continues or originates a W3C trace per request — forward `trace.entries.traceparent` to downstream services from server functions. The browser learns the trace from `Server-Timing`/`<meta name="traceparent">` when something is recording it.
