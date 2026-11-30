# Fleet operations

## Contents

- [Rebalancing](#rebalancing)
- [Feed an autoscaler](#feed-an-autoscaler)
- [Shut down and roll out a node](#shut-down-and-roll-out-a-node)
- [Diagnose and list cells](#diagnose-and-list-cells)
- [Hot-cell overload](#hot-cell-overload)
- [Upgrade notes](#upgrade-notes)
- [Environment variables](#environment-variables)

## Rebalancing

celld balances ownership across the fleet. Every node reads a shared fleet sample (`fleet/capacity-v1.json`) every `CELLD_REBALANCE_INTERVAL_MS` (default 5000; `0` disables balancing). Each node gets a share of the owned cells in proportion to `CELLD_PLACEMENT_WEIGHT` (default: the CPU count). The most loaded node hands at most 32 idle cells at a time to the node furthest below its target, and a receiver fills to 2% below its target.

- Only a hibernated cell moves, as one record write; its parked hibernatable WebSockets close with code 1012 so the clients reconnect to the new owner. A resident cell moves only after idle eviction hibernates it (`CELLD_IDLE_EVICT_S`), so a fleet without it balances only the cells that hibernate on their own.
- A draining node and a node with a cold-activation backlog (`restoring`) receive no cells. Nothing moves while a node reports a lease without a weight, so a rolling upgrade to a version that records weights completes first.
- `POST /rebalance/pause` on any node pauses balancing for the fleet; `POST /rebalance/resume` on the same node resumes it.

## Feed an autoscaler

celld does not scale itself — an external system starts and stops the nodes, and celld hands the cells off.

- Each node writes its lease to `nodes/<node>.json` in the bucket. The lease lives `CELLD_TTL_MS` (default 10000 ms) and renews at one third of that. Its load block (dated by `sampled_ms`) contains `owned_cells`, `placement_weight`, `resident_cells`, `host_websockets`, `rss_bytes`, `in_use_bytes`, `cpu_percent_x100`, `open_fds`, `pressured`, `memory_headroom`, `shed_cells`, and `restoring`.
- `GET /state` on the internal listener reports the live counters; its `node_load` object is the lease load block. Key fields: `capacity_waiting` (activations queued behind the residency cap — positive means add a node), `activation_waiting`/`restoring` (cold activations waiting for or holding a permit), `owned_cells`/`occupied`/`shedding`, `handed_off`/`rebalanced`/`rebalance_failed`, `remote_route_refreshes`, `allocator`, `libc_malloc`, and per-script `deployment.isolates`.
- A persistent `live_empty` isolate count (over 30 seconds) means isolate maintenance does not run; a persistent `retiring` count means a turn or a request still holds the heap.
- **Scale-out signal**: a positive `capacity_waiting` or a `pressured` lease. **Scale down** only when every remaining node reports `memory_headroom` and a small `restoring` backlog — a drain into a full fleet leaves the cells dormant on the survivors.
- A new node also receives idle cells through the rebalancer, and the load balancer must include it in its rotation.
- `/.well-known/celld/health` on the public listener is a boolean; it reports 503 during a drain and before a joining node settles.

## Shut down and roll out a node

celld shuts down gracefully on SIGTERM or SIGINT: the health path reports 503, new public requests receive 503 with the connection closed, and accepted requests finish. The node hands its cells off in batches — it cancels running alarms (the successor retries them), proves the data durable, publishes a final snapshot, and releases each ownership record to a peer, which keeps the cell dormant until a request arrives. Busy cells move first. `POST /shutdown` on the internal listener starts the same handoff.

| variable | default | effect |
| --- | --- | --- |
| `CELLD_SHUTDOWN_TOTAL_MS` | 40000 | The complete stop bound (drain-token wait is 3/4 of it, handoff no-progress interval 5/8) |
| `CELLD_RELEASES` | 128 | Concurrent complete handoffs |
| `CELLD_READY_FLEET_GATE_MS` | 120000 | The first-readiness gate deadline; `0` disables the gate |

- You must set the orchestrator stop grace (systemd `TimeoutStopSec`, Kubernetes `terminationGracePeriodSeconds`) above `CELLD_SHUTDOWN_TOTAL_MS`, or SIGKILL can interrupt the handoff.
- Concurrent stops do not flood the survivors: a draining node claims a fleet drain token, so nodes hand off one at a time.
- A new process does not report healthy until the fleet settles: no node drains, every node is below its memory low watermark, the restore backlogs are small, and ownership is balanced. At `CELLD_READY_FLEET_GATE_MS`, celld logs `ready_gate_expired` once, but readiness stays closed, so set an orchestrator rollout deadline.
- A remote call to a cell that is changing owner waits for the new owner, for at most `CELLD_OPERATION_DEADLINE_MS` (default 15000). celld retries only an attempt that provably did not start — an application must keep one stable operation ID when it retries an ambiguous fetch, RPC, D1, or service operation, and a WebSocket client must reconnect.
- **Roll out a new version with your orchestrator**: stop each node with SIGTERM, wait for its replacement to report healthy, then move to the next node. celld paces the handoffs and readiness itself.
- `POST /shutdown?handoff=preserve` prepares a same-node restart that keeps the ownership records. The internal operator API is alpha and can change in any release, so keep operator tooling and celld releases together.

## Diagnose and list cells

`celld diagnose --bucket ...` reads the node leases and probes each live peer (it takes no lease and changes no ownership; `--peer NODE_ID`, repeatable, restricts the probe). The report shows expired leases, bad advertised addresses, unreachable peers, authentication failures, and protocol mismatches; each node line shows `restoring`, the cold activations in progress. **During a rolling update, wait for `restoring=0` on every node before you restart the next.**

`celld cell list --bucket ...` prints one `Class:ID` scope per line (a class name filters, `--json` gives one object per line). An instance appears after its first event; an ID that is only derived does not. D1 databases, KV namespaces, and Workflows are cells in reserved classes whose names start with `__` (marked `"reserved": true` in JSON). The listing stops at 1000 instances and prints the `--after SCOPE` continuation on stderr; `--limit N` changes the page size, `--all` reads everything. The listing is not a snapshot, but a sequence of `--after` commands lists each existing instance once.

`celld cell gc --dry-run --bucket ... [--grace-secs N]` prints, for each cell, the epoch prefixes epoch GC can delete, their bytes, and the restore base. It writes nothing. Only a node with a positive `CELLD_LTX_RETENTION_SECS` deletes, with that grace; a pass deletes at most 64 epochs of a cell.

## Hot-cell overload

celld admits at most 64 concurrent fetch events for one Durable Object (`CELLD_MAX_CELL_REQUESTS`). A Queue broker admits 256 concurrent producer calls. Over the limit, celld returns `503` with `Retry-After: 1` and `X-Celld-Overload: cell` and does not start the event; a caught Queue producer error contains `cell overload: admission refused`. A load generator must count these responses as rejected work.

Memory pressure: celld enables a threshold at 80% of available memory by default (`CELLD_MAX_RSS_MB` changes it; `0` disables the threshold and the absolute cap). Under pressure, celld durably replicates and fences the least-recently-used idle cells, publishes them as unowned without resetting their epochs, and refuses to reacquire new unowned cells — it never sheds a cell with active work or a live host WebSocket. Each limit releases at 80% of its value. Each isolate also has a V8 heap limit (default 128 MB, `CELLD_V8_HEAP_LIMIT_MB`): an isolate above 90% of it refuses new hibernatable WebSockets, and at the limit it stops materializing a SQL result set.

## Upgrade notes

Mixed versions cannot share a serving fleet unless the note says the update is rolling. An upgrade from v0.4.1 preserves the existing bucket and node data directories (stop all old nodes, start the new binaries with the same configuration; mixed versions cannot share a serving fleet).

- **v0.1.0 to v0.2.0: stop all.** Different peer addresses and data formats.
- **v0.2.1 to v0.3.0: rolling.** The default durability changes from `bucket` to `fleet`. Do not start a v0.2.x binary after a node runs v0.3.0 unless its shutdown log contains `node-log close: sealed epoch` — otherwise the downgrade can lose acknowledged writes.
- **v0.3.0 to v0.4.0: stop all.** The peer protocol changes; a v0.3.0 node cannot read new large KV values.
- **v0.4.0 to v0.4.1: rolling.** Paged restore starts one lease lifetime after the last v0.4.0 node stops; do not start a v0.4.0 binary after that.
- **v0.5.1 to v0.6.0: stop all with `fleet` durability** (a v0.6.0 node refuses to start against a v0.5.1 follower); a `bucket` durability fleet can roll.
- **v0.6.0 to v0.6.1: rolling.** Until every node runs v0.6.1, do not set `CELLD_LTX_RETENTION_SECS`, do not deploy a Python Worker, and do not raise `CELLD_MAX_ASSET_FILE_BYTES` above 25 MiB.
- **v0.6.1 to v0.6.2: rolling.** Until every node runs v0.6.2, a handler failure on the owner of a forwarded Durable Object fetch can reach the caller as a 500 response.
- **v0.6.2 to v0.6.3: rolling.** A v0.6.3 node no longer trusts the emSign ECC Root CA - G3 certificate or the eight compromised eMudhra intermediate CA certificates for outbound TLS, so upgrade each node promptly. Until every node runs v0.6.3, a v0.6.2 node can still acquire a cell whose ownership record was lost and start it with an empty database. A rollback to v0.6.2 can roll.

## Environment variables

Run `celld -h` for the full list, including advanced tuning switches. An unset variable selects its default; a Boolean variable accepts only `0` or `1`; celld exits at startup on an invalid value. The variables removed in v0.6 (for example `CELLD_OUTPUT_GATE`, `CELLD_AI_BINDING`, `CELLD_OTEL_SINK`, `CELLD_MAX_LOADED_WORKERS`) are rejected — remove them from the environment.

The main operational variables:

| variable | purpose |
| --- | --- |
| `CELLD_BUCKET` | The fleet bucket, and an optional key prefix (same as `--bucket`) |
| `S3_ENDPOINT` / `AWS_REGION` | S3-compatible endpoint and storage region (same as `--endpoint`/`--region`) |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` | Explicit AWS credentials; the standard chain is also available |
| `GOOGLE_APPLICATION_CREDENTIALS` | Google credentials for a `gs://` bucket; Application Default Credentials also work |
| `AZURE_STORAGE_ACCOUNT_NAME`, `AZURE_STORAGE_ACCOUNT_KEY` | The storage account and key for an `az://` bucket; exactly one credential family |
| `CELLD_ADDR`, `CELLD_INTERNAL_ADDR`, `CELLD_ADVERTISE` | The listeners and advertised address (same as `--listen`/`--internal-listen`/`--advertise`) |
| `CELLD_NODE` | An explicit node-session ID (1–128 chars from letters, digits, dots, dashes, underscores) |
| `CELLD_WATCH` | The local work directory for SQLite and replication |
| `CELLD_ESBUILD` | The path of the esbuild executable |
| `CELLD_DURABILITY` | `fleet` (default) or `bucket` — how a write is proven durable |
| `CELLD_MAX_RESIDENT_CELLS` | The hard limit for resident cells, enforced at admission |
| `CELLD_IDLE_EVICT_S` | Seconds after which an idle cell leaves memory and hibernates |
| `CELLD_ACTIVATIONS` | Concurrent cold-cell activations (default 8 per CPU, 16–128) |
| `CELLD_DEPLOY_POLL_S` | Deployment pointer poll interval (default 30) |
| `CELLD_DEPLOY_MAX_AGE_S` | Seconds before a resident Durable Object is forced onto a new deployment (default 60; 0 forces at once) |
| `CELLD_OPERATION_DEADLINE_MS` | Deadline for a non-restore operation (default 15000) |
| `CELLD_MAX_CELL_REQUESTS` | Concurrent fetch events for one Durable Object (default 64) |
| `CELLD_MAX_REQUEST_BODY_BYTES` | Body limit for a public Worker request or direct Durable Object request (default 1 GiB) |
| `CELLD_PLACEMENT_WEIGHT` | The ownership share of this node (default: the CPU count) |
| `CELLD_REBALANCE_INTERVAL_MS` | The fleet sample interval (default 5000; 0 disables balancing) |
| `CELLD_MAX_RSS_MB` | Memory threshold for pressure shedding (default 80% of available; 0 disables threshold and cap) |
| `CELLD_V8_HEAP_LIMIT_MB` | V8 heap limit per isolate (default 128) |
| `CELLD_LTX_RETENTION_SECS` | Positive value enables epoch GC; unset or 0 deletes no epoch prefix |
| `CELLD_LTX_PAGED`, `CELLD_LTX_PAGED_MIN_MB` | Paged takeover restore (default on from 256 MiB chains) |
| `CELLD_LTX_DURABILITY_TIMEOUT_SECS` | Budget for one durability proof (default 10) |
| `CELLD_TTL_MS` | Node lease lifetime (default 10000) |
| `CELLD_ASSET_CACHE_BYTES` | Per-node static asset disk cache (default 512 MiB) |
| `CELLD_MAX_ASSET_FILE_BYTES` | Per-file asset limit (default 25 MiB; must match across deployer and nodes) |
| `RUST_LOG` | The runtime log filter |
