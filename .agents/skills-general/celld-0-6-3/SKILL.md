---
name: celld-0-6-3
description: Self-hosted distributed Durable Objects runtime that runs Cloudflare Workers applications on your own machines. Use for deploying, running, or operating Workers, Durable Objects, KV, Queues, D1, R2, Workflows, Cron Triggers, static assets, Dynamic Workers, or containers with the celld daemon and an S3, GCS, or Azure bucket.
license: Apache-2.0
compatibility: Requires the celld v0.6.3 binary (installer or ghcr.io/denoland/celld image), a reachable S3-compatible, GCS, or Azure bucket for a fleet, and esbuild on PATH for Worker code
metadata:
  tags: ["cloud", "workers", "durable-objects", "deno"]
---

# celld 0.6.3

## Overview

celld is a self-hosted, distributed **Durable Objects** runtime by Deno. A `celld` daemon runs a Cloudflare Workers application on your own machines — Workers, Durable Objects, KV, Queues, D1, R2, Workflows, Cron Triggers, and static assets — deployed from the `wrangler.json` you already have. Each object is a **cell**, a named single-threaded server with its own SQLite database. Long-term state lives in a bucket you own (S3-compatible, Google Cloud Storage, or Azure Blob Storage); there is no control plane or consensus service, and an inactive cell costs almost nothing.

- A **node** is one `celld` process (one per machine); the nodes that share one bucket form a **fleet**. Any node can serve any cell, so you add capacity by starting another node against the same bucket.
- Exactly one node serves a cell at a time, claimed by a conditional bucket write; a node never acknowledges a write that a failure could still lose (RPO=0).
- Writes replicate in the LTX format: a single node proves durability through the bucket (one round trip per write); a fleet of two or more nodes proves it when a follower holds the data on disk, which is much faster.

Services: Workers, Durable Objects/cells, Durable Object Facets, KV, Queues, D1, R2, Workflows, Cron Triggers, static assets, Dynamic Workers, and Containers (experimental, including the Cloudflare Sandbox SDK). Not available: Workers AI, Vectorize, Hyperdrive, Browser Rendering, Email Workers.

celld is a beta release. It is not safe for hostile multi-tenant use, and one fleet runs one application.

## Install

```sh
curl -fsSL https://celld.dev/install.sh | sh
```

- Binaries for Linux x86-64, Linux ARM64, and Apple Silicon. Windows is not supported.
- Pin a release with `CELLD_VERSION=v0.6.3` before running the installer; to roll back, run it again with the previous tag. Verify a release asset with `gh attestation verify <asset> --repo denoland/celld`.
- Docker image `ghcr.io/denoland/celld` (Linux x86-64 and ARM64). Persist the runtime state in a volume (pass `CELLD_WATCH=/var/lib/celld/state`) and pass the standard AWS credential environment through.
- `celld deploy` needs `esbuild` on `PATH` for Worker code (asset-only projects do not); `CELLD_ESBUILD` points at a custom esbuild.
- `celld dev` needs no cloud bucket or Docker — it uses a local object store.

## Develop locally

```sh
celld dev [PROJECT_DIR_OR_CONFIG]
```

Starts one node with a local object store. The Worker listener is `http://127.0.0.1:9876` by default.

| flag | effect |
| --- | --- |
| `--port PORT` | The Worker listener port |
| `--host ADDR` | The Worker listener interface; the operator listener stays on loopback |
| `--logs` | Show the node warning and information logs |
| `--clean` | Delete `.celld/dev` before the start |
| `--watch-ignore GLOB` | Ignore one more project-relative glob (repeatable; not valid with `--no-watch`) |
| `--no-watch` | Disable automatic builds and restarts |

- Reads `.dev.vars` beside the Wrangler config, as `wrangler dev` does; without it, `.env` and then `.env.local` (which overrides `.env`). Each entry becomes a Worker variable and overrides `vars`. `celld deploy` does not read these files.
- State persists in `.celld/dev` across restarts and configuration changes, and celld does not migrate it — a stored value from an earlier configuration can fail with an unrelated-looking error. Start from an empty state with `--clean`.
- The command watches the project and rebuilds on a source, configuration, or dotenv change. The current application serves during the build, and a failed build does not replace it.

## Deploy

Run `celld deploy` in a Wrangler project (`wrangler.jsonc` or `wrangler.json`, not `wrangler.toml`):

```sh
celld deploy . --bucket s3://my-cells-bucket
```

`celld deploy` invokes `esbuild` for Worker code, accepts the supported Wrangler configuration subset (an unknown top-level key, including `routes`, stops the deployment), and writes the deployment objects directly. A node does not restart for a new deployment; each node reads `deploy/current.json` every `CELLD_DEPLOY_POLL_S` seconds (default 30) and adopts the deployment in place. `POST /reload` on the internal listener adopts it now. A deployment that does not build leaves the current one serving.

## Start a node

```sh
# local or single node
celld --bucket s3://my-cells-bucket

# fleet node
celld --bucket s3://my-cells-bucket \
  --listen 0.0.0.0:8080 \
  --internal-listen 10.0.0.12:8081 \
  --advertise node-a.internal:8081
```

- `--advertise` and a non-loopback `--listen` both require an explicit `--internal-listen`. You must route the advertised address to the internal listener yourself — celld cannot verify a hostname or a translated port.
- The public listener serves the Worker over plain HTTP; terminate TLS at an ingress proxy. The internal listener (peer protocol plus unauthenticated operator API) must stay on a trusted private network or an encrypted overlay (WireGuard, Tailscale). celld rejects a literal public `--advertise` unless `--unsafe-public-advertise` is set.
- Nodes find each other through leases in the bucket; there is no join command. A new node must be included in the load balancer rotation.
- Bucket schemes are case-insensitive: `s3://` (standard AWS credential chain, `--endpoint`/`S3_ENDPOINT` for non-AWS, `AWS_REGION=auto` for R2), `gs://` (Application Default Credentials, no S3 endpoint), `az://` (NAME is the container; exactly one credential family). A key prefix (`s3://BUCKET/PREFIX`) lets two fleets share one bucket.

## Operate

```sh
celld diagnose --bucket "$CELLD_BUCKET"              # probes every node lease and live peer
celld cell list --bucket "$CELLD_BUCKET"             # Class:ID scopes; --json, --after, --all, --limit
celld cell gc --dry-run --bucket "$CELLD_BUCKET"     # epoch prefixes GC could delete
celld d1 migrations apply ledger --bucket "$CELLD_BUCKET"
celld kv bulk put sessions wrangler-export.json --bucket "$CELLD_BUCKET"
celld r2 put assets app.zip --path dist/app.zip --bucket "$CELLD_BUCKET"   # needs no running node
celld queue info|pause|resume jobs --bucket "$CELLD_BUCKET"
```

Run the daemon under a supervisor that restarts the process without an attempt limit (systemd, Docker restart policy, Kubernetes); a node that loses its lease fences itself and exits.

Scale out when a node lease reports positive `capacity_waiting` or `pressured` (`GET /state` on the internal listener gives the live counters). Roll out a new version with your orchestrator: SIGTERM each node, wait for its replacement to report healthy, then move to the next node.

## Gotchas

- **The bucket is the root of authority.** Deployments, cell state, ownership and node leases, and the fleet authentication secret all live there; bucket credentials are fleet-admin credentials. Never let a lifecycle rule or another tool write under the reserved prefixes (`cells/`, `nodes/`, `fleet/`, `deploy/`, `wake/`, `log/`, `probe/`, `telemetry/`, ...), and keep each credential scoped to one fleet.
- **One fleet = one application.** No accounts, no multi-tenant scheduler, no managed ingress. Run code from mutually distrusting tenants on separate fleets.
- **Write latency on a one-node fleet is one bucket round trip per write** (about 90 ms region-local in lab measurements). A second node makes a follower fsync the proof (about 25 ms measured). `CELLD_DURABILITY=bucket` forces the bucket path even when peers exist.
- **Renaming the Worker script changes every `idFromName()` id** — a renamed script reaches new, empty objects.
- **A cell keeps no memory across an eviction**; the constructor runs again at each activation. WebSocket clients must reconnect when a cell moves to another node.
- **celld terminates no TLS and the operator API is unauthenticated** — the internal listener is never for the public internet.
- **`celld dev` state is not a fleet.** The local object store is invisible to fleet nodes and to the operator subcommands, which need a real bucket.
- **Upgrades are version-dependent** — some are stop-the-fleet, some rolling, and mixed versions cannot share a serving fleet. See the upgrade notes in [07-fleet-operations](references/07-fleet-operations.md) before changing versions.
- **A deployment that does not build leaves the current one serving**, and a Python deployment requires the `python-workers-v1` node feature on every node before it deploys.

## References

- [01-durable-objects](references/01-durable-objects.md) — cells, lifecycle, identity, the single-threaded model, storage and alarms, differences from Cloudflare
- [02-storage-services](references/02-storage-services.md) — KV, D1, Queues, and R2 bindings with limits and differences
- [03-workflows-cron](references/03-workflows-cron.md) — Workflows durable steps, sleeps, events; Cron Triggers schedule dialect and execution
- [04-static-assets](references/04-static-assets.md) — asset directory, routing, `_headers`/`_redirects`, deployment and response rules
- [05-dynamic-workers](references/05-dynamic-workers.md) — Worker Loader, Dynamic Workers isolation and lifetime, Durable Object Facets
- [06-containers](references/06-containers.md) — experimental containers and sandboxes, images, the isolation boundary, resources
- [07-fleet-operations](references/07-fleet-operations.md) — rebalancing, autoscaler signals, shutdown and rollout, upgrade notes, environment variables
- [08-guarantees](references/08-guarantees.md) — the bucket contract, storage test, ownership epochs, durability proofs, takeover recovery, epoch GC
- [09-security-compat](references/09-security-compat.md) — security model, operator API, Cloudflare compatibility table, platform limitations
