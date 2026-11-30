# What celld guarantees

celld makes two promises: **exactly one node serves a cell at a time**, so two machines never write the same database; and **celld does not acknowledge a write until the write survives a failure** (RPO=0). Both require a bucket with working conditional writes and ranged reads, and a supervisor that restarts the process.

## Contents

- [What the bucket must provide](#what-the-bucket-must-provide)
- [The storage test](#the-storage-test)
- [The supervisor](#the-supervisor)
- [Ownership and epochs](#ownership-and-epochs)
- [The acknowledgement rule](#the-acknowledgement-rule)
- [Ensembles, takeover, and recovery](#ensembles-takeover-and-recovery)
- [Epoch GC](#epoch-gc)
- [Self-fencing](#self-fencing)

## What the bucket must provide

- A conditional create (the write fails when the object exists) and a conditional overwrite (the write fails when the object changed after the read).
- Read-after-write consistency, and ranged reads (the requested byte range, and only those bytes).
- For epoch GC (`CELLD_LTX_RETENTION_SECS`) only, list-after-write consistency.

The qualified stores are Amazon S3, Cloudflare R2, Tigris, Google Cloud Storage, and Azure Blob Storage. **Backblaze B2, Hetzner Object Storage, and DigitalOcean Spaces do not implement the required conditional writes, so two nodes can own one cell on them.** A store that accepts the conditional headers but ignores the condition fails late and silently, so run the storage test. MinIO (community edition) passes the storage test but is not qualified for production. A `gs://` bucket uses the Cloud Storage XML API with generation preconditions and Application Default Credentials; for an `az://` bucket the NAME is the container.

## The storage test

`celld diagnose` sends four conditional writes to the bucket (`ok bucket conditional write (create, reject-create, update, reject-stale)`); two of the four must fail, and if the store accepts either, the command exits with an error that names the store. `celld diagnose --read-only` uses a credential that cannot write. Each node runs the same writes before it serves, then reads a range of a second object. A node stops immediately when a required conditional write or ranged read is unsupported, or when the store ignores a condition or the `Range` header; it retries an ambiguous failure at most three times, then starts with a warning.

celld reserves `probe/`, `cells/`, `nodes/`, `node-cells/`, `fleet/`, `deploy/`, `deploy-blobs/`, `log/`, `wake/`, and `telemetry/`, and deletes objects under some of them. **An application must not write under any of them, and an operator must not delete, expire, or overwrite an object under these prefixes** (except `probe/` and `telemetry/`) — with a key prefix, each reserved prefix follows the key prefix.

## The supervisor

Run celld under a supervisor that restarts the process, such as systemd, Docker with a restart policy, or Kubernetes. A node that loses its lease fences itself and exits, and without a restart the fleet loses that capacity. The supervisor must restart without an attempt limit and wait at least one lease lifetime between attempts.

## Ownership and epochs

- Each cell has one ownership record in the bucket, `cells/<cell>/own.json`, which names the owner node's session and carries a fencing epoch. A node acquires a cell with a conditional create (no record) or compare-and-swap (existing record), so two nodes cannot acquire the same cell. Every activation advances the epoch, so an epoch never has two writers. celld never deletes the record, and it must stay in the bucket for the life of the cell.
- The replicator copies each cell's SQLite data to `cells/<cell>/ltx/e<epoch>/` with unconditional PUTs. The epoch in the key is the fence: a node that lost ownership can keep writing, but only into a superseded prefix, and a restore selects the current lineage.
- **A lost ownership record is fatal for the cell**: a missing record next to LTX means celld refuses to acquire the cell (a new record at epoch 1 would start it with an empty database), and every request that must read the record fails with `celld ownership record lost` on stderr. Restore by first stopping each node that served the cell with SIGTERM, waiting for the stopped node's log to be recovered (a same-`CELLD_NODE` process recovers it at startup; otherwise wait until its lease is absent or sealed), then writing a released record at the newest epoch, e.g. `{"node": "", "epoch": 7}`.

## The acknowledgement rule

A gate holds each response until a durability proof covers every write it can reveal: a write response, a read-only response when the object has an uncovered committed write, an error response (a thrown message can carry a value the handler read), an R2 mutation, a raw TCP connect/write/TLS upgrade/shutdown, and each chunk of a streamed body. A client therefore cannot act on a value that a crash can still lose.

- `CELLD_DURABILITY=bucket`: the node answers after the write reaches the bucket, then reads the ownership record once and acknowledges only if it still names this node at this epoch — a partitioned node can commit locally and replicate into its superseded prefix, but it does not acknowledge.
- `CELLD_DURABILITY=fleet` (the default): the owner sends each write to one or two other nodes, its followers, and every follower must fsync it; the bucket upload follows. The takeover seals the prior node-log session before it restores, so a stale owner cannot complete another fleet proof.
- An unfinished SQL write cursor can return rows before SQLite commits; outside an explicit transaction, the application must consume those rows before output or `storage.sync()`.

## Ensembles, takeover, and recovery

- A node never counts itself as a follower, and one follower is enough: **a fleet needs two running nodes before any node can complete a fleet proof**, so a one-node fleet in `fleet` mode waits for the bucket on every write. A node with one follower recruits a second when another node becomes available.
- When a node stops, another takes its cells over and first collects the data the stopped node had not uploaded. Each process session creates a conditional node-log record before its first fleet-durable acknowledgement; an absent record proves the session never acknowledged past the bucket, a sealed record proves recovery completed, and an open record forces recovery (fence the record, seal the followers, upload their retained segments, mark sealed) before the restore.
- Recovery limits to know: a follower's HTTP error does not prove its data absent, so persistent errors can block recovery; an older node's entries-only tail (`CLT1`) proves neither completeness nor loss; a deleted final batch is undetectable if no later batch records its range.
- Recovery of a large dead node can take minutes (retained bundles are read in windows of at most 512 MiB). A cell whose recovery stalls retries with a backoff (`CELLD_RECOVERY_RETRY_MS`, default 1000) and fails after `CELLD_RECOVERY_RETRIES` (default 240) attempts.
- A restore chains the epoch prefixes from the newest down to an epoch that opened with a whole-database snapshot. A paged cell (chain ≥ `CELLD_LTX_PAGED_MIN_MB`, default 256 MiB) opens over a sparse local file, reads each page from the objects on first use, and fills the rest in the background.

## Epoch GC

When `CELLD_LTX_RETENTION_SECS` is positive, the owner of a cell deletes the epoch prefixes no restore reads, in both durability modes. The order matters: it builds the chain only when the newest epoch is its own, waits for a paged cell's local file to complete, checks that the ownership record still names it at this epoch, then writes `retired.json` with the base and deletes the prefixes below it — keeping its own epoch, the one before, and each epoch younger than the configured time. A pass runs at most every 5 minutes and deletes at most 64 epochs of a cell. With `CELLD_LTX_HYDRATE_MBPS=0`, a paged cell never qualifies. Epoch GC skips facet streams and needs list-after-write consistency.

## Self-fencing

Each node holds a lease in the bucket with an expiry, renewed after one third of the lifetime (`CELLD_TTL_MS`, default 10000 ms). When the expiry passes, the node fences itself: it stops each active cell and fails every incomplete request. It also fences at once when its lease record is gone or no longer matches what it published. The fence writes nothing; peers read the lease as dead and acquire the cells through the ownership records. A fenced node logs a line starting with `SELF-FENCE:` (cause `node_lease_watchdog_fence`, `node_lease_record_missing_fence`, or `node_lease_record_mismatch_fence`) and exits with code 3; the state is terminal — only a restart returns the node.
