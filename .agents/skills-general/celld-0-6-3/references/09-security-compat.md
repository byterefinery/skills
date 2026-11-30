# Security and Cloudflare compatibility

## Contents

- [Security](#security)
- [Cloudflare compatibility](#cloudflare-compatibility)
- [Limitations](#limitations)

## Security

celld v0.6.3 is a beta release, not safe for hostile multi-tenant use; only the latest release receives security fixes. **One fleet runs one application.** celld trusts the application code, the fleet nodes, and the operators — do not run code from mutually distrusting tenants in one fleet. Application code cannot reach the engine's host functions (an internal script receives them as function parameters, and `globalThis` carries no `__`-prefixed property).

celld depends on two external boundaries: **a trusted private network** protects the internal listener, and **object storage credentials** control the fleet.

### Separate the listeners

celld opens two HTTP listeners and terminates TLS on neither:

| listener | serves | required protection |
| --- | --- | --- |
| `--listen` (public) | The deployed Worker | Terminate TLS and authenticate users in a proxy or the application |
| `--internal-listen` (default a free loopback port) | The peer protocol and the operator API | Restrict to trusted operators and fleet nodes; never expose it to the public internet; use an encrypted overlay (WireGuard, Tailscale) when the network does not provide confidentiality |

`--advertise` gives peers the internal address. The public listener reserves only `/.well-known/celld/health` (200 with `{"ok":true}` when healthy, 503 otherwise); the Worker owns every other public path, including `/health`. The internal listener returns 404 for an unknown path, so an operator request cannot become an application request.

Internal listener request groups, all requiring the trusted private network: most operator routes have **no request authentication**; `/peer/tunnel` carries the fleet HMAC (a clock limit and replay protection) only on establishment — the calls inside the tunnel are plain, unsigned HTTP; the peer-control and reserved-cell routes sign each request with the fleet HMAC. The HMAC does not authenticate tunnel bytes after establishment and does not encrypt traffic, so it does not replace the private network.

### The internal operator API

The operator API is alpha — a release can change its paths or response formats — and these routes do not authenticate the caller:

- `GET /state` reports node state.
- `/cell/<SCOPE>` resolves or activates a cell; `/evict/<SCOPE>` tries to evict a resident cell.
- `/do/<ID>` sends a direct request to an ordinary Durable Object; it refuses every reserved runtime class (D1, Workflows, KV, Queues), whose protocols can access application data — use the HMAC-authenticated `/runtime/<SCOPE>` route for those.
- `POST /shutdown` starts a graceful ownership handoff; `handoff=preserve` prepares a same-node reload.
- `POST /reload`, `POST /rebalance/pause`, `POST /rebalance/resume` control the deployment and the balancer.
- `/peer/probe` returns a signed diagnostic response; do not call the other reserved peer paths directly.

Eviction errors have the form `{"ok":false,"error":{"kind":"refused","reason":"cell_active"}}`, with kinds `refused`, `cancelled`, and `failed` over reasons such as `cell_active`, `alarm_imminent`, `eviction_limit`, `new_activity`, `durability_timeout`.

### Forwarded headers and bodies

celld ignores `X-Forwarded-Host` and `X-Forwarded-Proto` by default. Set `--trust-forwarded-headers` or `CELLD_TRUST_FORWARDED_HEADERS=1` only when a trusted proxy replaces both headers (celld uses the last value in each header). The hostname is still client-controlled — do not use an unchecked hostname for an authorization decision. Without a trusted proxy, the `Host` header sets the hostname in `request.url` (malformed values fall back to `celld.local`).

The public listener and `/do/<ID>` limit a request body to 1 GiB by default (`CELLD_MAX_REQUEST_BODY_BYTES` lowers it); celld returns 413 for a declared oversized body and when a Worker reads past the limit.

### Protect the fleet bucket

The fleet bucket is the root of authority: it stores the deployments, the cell state, the ownership and node leases, and the shared peer-authentication secret. A holder of the bucket credentials controls the fleet. Give each credential access to one fleet bucket only, and rotate it after a suspected disclosure.

## Cloudflare compatibility

Only differences from the linked Cloudflare APIs are listed; an entry without a note matches Cloudflare. celld rejects an unsupported configuration or API at deployment or first use.

### Services

| service | status |
| --- | --- |
| Workers, Durable Objects, Durable Object Facets, Static assets, Cron Triggers, Dynamic Workers, KV, Queues, D1, Workflows, R2 | Yes |
| Containers | Experimental |
| Python Workers | Partial — `fetch` handlers on the Pyodide 0.28.3 / CPython 3.13.2 runtime line (no Durable Objects, Workflows, Cron, or Queue consumers in Python; no packages with compiled extensions; build with `uv run pywrangler sync`, and `celld deploy` bundles the Pyodide runtime so nothing downloads at run time) |
| Workers AI, Vectorize, Hyperdrive, Browser Rendering, Email Workers | No |

### Runtime APIs

Fetch/Request/Response/Headers, Bindings, Context, Handlers, RPC, Streams, WebSockets, Web Crypto, Web standards, WebAssembly, timers, Console, and HTMLRewriter are implemented, with listed gaps; Node.js compatibility and Cache are partial; **BroadcastChannel** is not implemented (the class exists so a bundle can load, but its constructor throws). Notable gaps:

- The `cache` request option is unavailable; an inbound `Request` has a `cf` object without Cloudflare edge fields; celld removes `Content-Length` from a Worker response (except `HEAD`).
- `passThroughOnException()` has no effect (no CDN); the `tail` and `email` handlers are unavailable.
- An RPC stub cannot cross an isolate boundary; a remote RPC retries only when the failed attempt did not start — use a stable operation ID for an application retry.
- Unclaimed inactive HTTP streams expire after 60 seconds.
- An outbound Worker socket closes when its event and `waitUntil` work end; a WebSocket transport cannot move to a new cell owner, so a client must reconnect.
- `acceptWebSocket()` throws above 90 percent of the V8 heap limit.
- Node.js: implemented built-ins are `assert`, `async_hooks`, `buffer`, `diagnostics_channel`, `events`, `fs`, `os`, `path`, `stream`, `timers/promises`, `util`; `node:crypto` lacks Diffie-Hellman, streaming signatures, ciphers, RSA-PSS, and DSA; `node:zlib` is synchronous gzip/deflate only; `node:fs` exposes an empty request-local `/tmp` and a read-only `/bundle`.
- Cache is an always-miss cache: `put()` stores nothing, `match()` returns `undefined`, `delete()` returns `false`.
- A TCP socket cannot outlife its event; a Durable Object must reconnect during a later event. celld does not block the destination ports that Cloudflare blocks — the fleet network controls egress.
- Honored compatibility flags: `delete_all_deletes_alarm`, `js_rpc`, `fetcher_no_get_put_delete`, `sqlite_vec`, `websocket_standard_binary_type`, and the static-assets navigation flags; every other flag is accepted without effect.

### Wrangler configuration

`celld deploy` accepts `wrangler.jsonc` or `wrangler.json`, not `wrangler.toml`. `name` must be 1–63 lowercase ASCII letters, digits, or internal hyphens. Accepted top-level keys: `$schema`, `name`, `main`, `no_bundle`, `compatibility_date`, `compatibility_flags`, `durable_objects`, `migrations`, `assets`, `services`, `triggers`, `vars`, `d1_databases`, `kv_namespaces`, `queues`, `workflows`, `r2_buckets`, `worker_loaders`, `containers`, `define`, `rules`. **Any other top-level key, including `routes`, stops the deployment.** An asset-only project can omit `main`. A rule `type` must be `Text`, `Data`, or `CompiledWasm` with globs of the form `**/*.ext` or `*.ext`; `no_bundle` with `define` or `rules` stops the deployment.

## Limitations

- A fleet runs one application; celld has no account service, multi-tenant scheduler, or managed ingress.
- Durable state lives in an S3-compatible, GCS, or Azure bucket; only `celld dev` can use the local SQLite object store.
- Ownership balancing counts cells by node weight, not by CPU or memory use, and moves only hibernated cells.
- celld does not terminate TLS; peer traffic is plaintext HTTP, so the network must provide confidentiality.
- The bucket credential methods differ by provider (S3: standard AWS chain; GCS: Application Default Credentials; Azure: exactly one credential family — an account key, a managed identity, or a workload identity; a managed identity from Azure App Service or Container Apps does not work).
- An outbound Durable Object WebSocket keeps its cell resident, closes when the cell moves, so the application must store the connection intent and reconnect.
- Binaries for Linux x86-64, Linux ARM64, and Apple Silicon; Windows is not supported.
