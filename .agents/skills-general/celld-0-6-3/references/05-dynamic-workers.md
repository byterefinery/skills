# Dynamic Workers and Durable Object Facets

## Contents

- [Dynamic Workers](#dynamic-workers)
- [Durable Object Facets](#durable-object-facets)

## Dynamic Workers

A Dynamic Worker is Worker code that a running Worker supplies at runtime and loads through a Worker Loader binding, such as code a customer uploads or a model writes. celld compiles the code into a separate V8 isolate on the node of the loader. Cloudflare runs this feature in an open beta, so the API can change. See the [Cloudflare Dynamic Workers docs](https://developers.cloudflare.com/dynamic-workers/) for the standard API.

- `env.LOADER.get(id, getCode)` loads a Worker under a string id; `env.LOADER.load(code)` loads an anonymous Worker.
- `getCode` returns a `WorkerCode` object: `mainModule`, `modules`, `compatibilityDate`, `compatibilityFlags`, `env`, `globalOutbound`, `limits`, and `tails`.
- `stub.getEntrypoint(name, options)` returns a Fetcher for the default export or a named `WorkerEntrypoint`; `stub.getDurableObjectClass(name, options)` returns a Durable Object class (for example for a facet); `stub.dispose()` releases the loaded Worker.
- A `worker_loaders` entry accepts only the `binding` name; celld stops the deployment when the entry sets `tails` or `limits` — set them in the `WorkerCode` object instead.

### Loading rules

- celld calls `getCode` only when it must compile, so a throw in `getCode` surfaces at the first use of the Worker, not at `get()`.
- A `modules` value can be a module object such as `{ wasm: bytes }`; celld refuses bare bytes, as workerd does. A relative import resolves from the name of the importing module.
- `compatibilityDate` is required. Module sources total 64 MiB by default (`CELLD_MAX_DYNAMIC_WORKER_CODE_BYTES` on each node raises the limit; loaded code cannot).
- When both `WorkerCode.limits` and `getEntrypoint()` set a limit, celld uses the lower value.

### Isolation boundary

The loaded isolate has its own context and heap, but it runs in the process of the loader — it is not a second process or a virtual machine. For a kernel boundary, run the code in a container under a named runtime (see [06-containers](06-containers.md)).

- The loaded Worker gets no binding and no `vars` entry of the deployment and no Worker Loader binding; it reaches only the `env` of its `WorkerCode`. A capability call is an RPC into the isolate of the loader.
- When `WorkerCode` omits `globalOutbound`, the loaded Worker inherits the egress policy of the loader. `null` makes `fetch()` and `connect()` throw. A Fetcher brokers each `fetch()` through the loader; a `connect()` or a WebSocket through a Fetcher throws.

### Lifetime and caching

- `get(id, getCode)` memoizes the compiled Worker by id inside one loader binding of one host isolate; each isolate, each node, and each `worker_loaders` entry has its own map and pays the compile again. `load(code)` compiles on each call.
- A stub, entrypoint, Durable Object class, or running facet keeps its loaded Worker alive; the id map holds a weak reference, so a later `get()` can run `getCode` again.
- `dispose()` releases the loaded Worker and removes the id from the map; other stubs for that load cannot start new calls, and an in-flight call finishes.
- celld drops every loaded Worker when its host isolate retires, after in-flight calls finish; a loaded Worker never outlives its loader, and a redeploy compiles the code again.

### Differences from Cloudflare

- The process limit is 256 live Dynamic Workers, and each script generation can use 255 slots, so one loader cannot take the whole process; a load over either limit throws.
- `getEntrypoint()` supports `props` and `limits`; `getDurableObjectClass()` supports only `props`. A structured-clone encoded `props` value can be at most 1 MiB.
- A `globalOutbound` Fetcher cannot use `connect()` or a WebSocket.
- A `WorkerCode.tails` array accepts Service Binding Fetchers; each receives one event after a Dynamic Worker fetch invocation finishes, containing the request metadata, response status, console logs, the uncaught exception, and the invocation outcome. celld records at most 256 KiB of serialized console log records per invocation.
- celld enforces `cpuMs` and `subRequests` in `WorkerCode.limits` and in a `getEntrypoint()` call; it rejects `allowExperimental`.
- `WorkerCode.env` accepts structured-clone values and Service Binding capabilities, encoded to at most 1 MiB total.
- A loaded Worker entrypoint cannot transfer to another Worker; awaitable and pipelined properties are unavailable.

## Durable Object Facets

A facet is a child object inside a Durable Object, with a SQLite database of its own. A supervisor class starts a facet from a class that a Worker Loader provides, so generated or untrusted code gets durable storage without a Durable Object namespace. See the [Cloudflare Durable Object Facets docs](https://developers.cloudflare.com/dynamic-workers/usage/durable-object-facets/) for the standard API.

- `ctx.facets.get(name, callback)` returns a stub for the named facet. The callback returns `{ class, id }`, and celld runs it only when the facet is not already running.
- The class comes from `worker.getDurableObjectClass("App")` on a Worker Loader binding, or from `ctx.exports.App` for an exported `DurableObject` class without a storage migration (that facet runs in the isolate of its root).
- `ctx.exports.App({ props })` creates a class handle with startup properties (copied; must support structured cloning).
- `ctx.facets.abort(name, reason)` stops a facet and keeps its database (a call on the stopped stub throws the reason). `ctx.facets.delete(name)` stops a facet and removes its database and the databases of every facet below it.
- The stub answers `fetch()` and the RPC methods of the class.

### A facet is a part of its root object

- A facet is not a cell: it has no ownership record or fencing epoch of its own and uses those of the root cell. It runs on the owner node of the root, and an eviction, reset, or move takes the root object and its facets as one group; the startup callback runs again at the next call.
- A facet write commits in the database of the facet, so a rollback of a root transaction does not undo a facet call inside it; a facet and its root object never commit atomically.
- The name alone selects the database (name limit 256 bytes), so a changed `id` still reaches the stored data. A facet can start facets of its own, to a total depth of 4 counting the root object. No name reaches a facet from outside its root object, so external traffic must go through the supervisor — use a separate Durable Object when children must run on different nodes.
- A facet can accept or open WebSockets, and celld delivers their events to the facet, not the root object. A facet socket does not hibernate — it keeps the root cell resident until it closes. `abort()` and `delete()` close a facet's sockets with code `1001` (no close event on the facet); a drain, ownership move, or generation swap closes them with `1012`, and an output gate failure with `1011`.

### Differences from Cloudflare

- A Durable Object binding cannot supply a facet class, and neither can a class with a storage migration.
- Each facet has a separate SQLite database, replicated as a separate stream under the bucket prefix of the root Durable Object.
- A facet cannot set an alarm — `storage.setAlarm()` throws inside a facet, so the root object must hold the schedule.
- A facet stub is not awaitable, a pipelined property path is unavailable (a call must name one method), and the `clone()` method is unavailable.
