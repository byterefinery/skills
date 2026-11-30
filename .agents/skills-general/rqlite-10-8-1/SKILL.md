---
name: rqlite-10-8-1
description: Operate rqlite 10.8.1, a distributed relational database built on SQLite with Raft consensus. Covers the rqlited server, the rqlite CLI client, the HTTP API (execute, query, backup, status endpoints), clustering, backup and restore, and rqbench load testing. Use when the user asks to run, query, cluster, back up, benchmark, or administer rqlite.
license: MIT
compatibility: rqlite 10.8.1 binaries (rqlited, rqlite, rqbench) on PATH, or the rqlite/rqlite Docker image. Building from source requires Go 1.27.
metadata:
  tags:
    - cli
    - database
    - distributed
    - sqlite
---

# rqlite 10.8.1

rqlite is a fault-tolerant, distributed relational database built on SQLite. A single static binary with no external dependencies provides everything — think etcd, but with relational modeling. Nodes replicate via the Raft consensus protocol; all data access goes through a JSON-over-HTTP API (there is no SQL wire protocol). The repo ships three binaries:

- `rqlited` — the server
- `rqlite` — interactive CLI client
- `rqbench` — load-testing tool

## Overview

- **Storage** — SQLite in WAL mode, `SYNCHRONOUS=off` (Raft provides durability). Raft log is stored in bbolt.
- **Default ports** — `4001` HTTP API, `4002` Raft node-to-node communication.
- **Writes** — `POST /db/execute` sends one or more statements, which are applied atomically via the Raft log to all nodes.
- **Reads** — `GET /db/query` with a tunable consistency level (`?level=`).
- **Clustering** — 3-node clusters tolerate 1 failure, 5-node tolerate 2 (Raft quorum is `N/2+1` voting nodes).

## Usage

### Run a single node

```bash
docker run -p 4001:4001 rqlite/rqlite
# or, with a data directory (positional argument, always set):
rqlited /var/lib/rqlite
```

### Create a table and insert a row

```bash
curl -XPOST 'localhost:4001/db/execute?pretty' -H 'Content-Type: application/json' -d '[
     "CREATE TABLE foo (id INTEGER NOT NULL PRIMARY KEY, name TEXT)",
     "INSERT INTO foo(id, name) VALUES(1, \"fiona\")"
]'
```

### Query the data

```bash
curl -G 'localhost:4001/db/query?pretty' --data-urlencode 'q=SELECT * FROM foo'
```

### CLI client

```bash
rqlite -H <host> -p 4001
```

Interactive prompt shows the connection (`127.0.0.1:4001>`); statements run directly. Useful dot commands include `.tables` and `.schema`; `quit` exits. Options: `-a` comma-separated fallback `host:port` alternatives, `-s` scheme (`http`/`https`), `-P` URL prefix, `-i` skip TLS cert verification, `-c` CA cert path, `-u` basic auth `username:password`. The client also honors the `RQLITE_HOST` environment variable, formatted `[scheme:]//host[:port]`.

### HTTP API quick reference

| Endpoint | Purpose |
|---|---|
| `POST /db/execute` | Writes (INSERT, UPDATE, DELETE, DDL); JSON body of one or more statements |
| `GET /db/query` | Reads; `q` query parameter (or body) |
| `POST /db/request` | Unified endpoint accepting both reads and writes |
| `GET /db/backup` | Hot backup; `?fmt=sql` for SQL dump, `?vacuum`, `?compress`, `?tables=` |
| `POST /db/load` | Restore from a backup (works on clusters) |
| `POST /boot` | Fast single-node boot of a new cluster from a backup |
| `GET /status`, `/nodes`, `/leader`, `/readyz` | Node status, cluster members, leader identity, readiness |
| `GET /` | Redirects to the built-in web console at `/console` |

Common query parameters (case-sensitive, presence flags unless noted): `pretty`, `timings` (per-statement timings), `level` (consistency, see below), `queue` (queued writes), `noleader` (execute without checking leadership), `redirect` (302 to the leader instead of executing locally), `transaction` (run in a transaction), `bypass`, `noparse` (skip SQL parsing for execute), `sync` (execute with Raft fsync), `errors` (`v1` legacy field, `v2` structured field), `freshness` / `freshness_strict` (bound staleness for `level=none`), `timeout`, `retries`, `norwrandom`, `norwtime` (disable deterministic rewriting of `RANDOM()` and time functions).

**Read consistency** via `?level=` — `weak` (default; fast, local leadership check, may be ~1s stale), `none` (fastest, may be stale; bound with `freshness`), `linearizable` (verifies leadership via quorum heartbeat), `strong` (read goes through the Raft log; slowest).

**Write modes** — standard (waits for Raft consensus before returning), queued (`?queue`; returns immediately, writes are batched, orders of magnitude faster with a small durability tradeoff), bulk (multiple statements in a single request/Raft entry).

### Cluster a node set

```bash
# join an existing cluster (Raft address of an existing node)
rqlited -node-id node-2 -http-adv-addr 10.0.0.2:4001 -raft-adv-addr 10.0.0.2:4002 -join 10.0.0.1:4002 /var/lib/rqlite

# simultaneous bootstrap of N nodes (all started together)
rqlited -node-id node-N -bootstrap-expect 3 -bootstrap-expect-timeout 120s ...

# read-only replica (receives replication, does not vote)
rqlited -raft-non-voter ...
```

Automatic discovery via `-disco-mode` (`dns`, `dns-srv`, `consul`, `etcd`) plus `-disco-key` (default `rqlite`) and `-disco-config`. Full flag list with defaults in [01-server-flags](references/01-server-flags.md).

### Backup and restore

```bash
# hot binary backup (or ?fmt=sql for a SQL dump)
curl -o backup.rqlite 'localhost:4001/db/backup?vacuum&compress'
# restore into a running cluster
curl -XPOST 'localhost:4001/db/load' --data-binary @backup.rqlite
```

`-auto-backup <config>` schedules periodic backups to AWS S3, MinIO, Google Cloud, or the local filesystem; `-auto-restore <config>` does the same for restores.

### Load test

```bash
rqbench -a localhost:4001 -n 100 'INSERT INTO foo(name) VALUES("fiona")'
```

Options: `-b` statements per request, `-m` print progress every m requests, `-p` endpoint (default `/db/execute`), `-t` transport, `-x` explicit transaction per request.

## Gotchas

- **pprof is disabled by default since 10.8.0** — `/debug/pprof` is only served with the `-http-pprof` flag, and `/debug/vars` no longer includes the node's command line. Both were restricted because profiling data can be sensitive.
- **`ATTACH DATABASE` and `VACUUM INTO` are blocked since 10.8.1** — a security hardening so no statement can read or create a file outside the database. Upgrading from older 10.8.x releases is recommended.
- **`weak` read consistency is the default** — a read on the leader can still be ~1s stale. Use `?level=linearizable` when the read must observe the latest committed write.
- **Queued writes are not durable on return** — `?queue` returns immediately; the durability window is the queue flush. Don't combine queued writes with assumptions about immediate replication.
- **`retries` can double-apply writes** — a retried request re-sends a forwarded request that may already have been applied.
- **Non-deterministic functions are rewritten** — `RANDOM()`, `datetime('now')` etc. are made deterministic before Raft log storage so all replicas see identical results; disable with `?norwrandom` / `?norwtime` only if you understand the consistency impact.
- **The data directory is a required positional argument** to `rqlited` (`rqlited [flags] <data directory>`), not a flag.
- **Advertised addresses matter** — if a node binds `0.0.0.0`, set `-http-adv-addr` and `-raft-adv-addr` to the address other nodes can actually reach; Raft and HTTP addresses are separate.
- **Foreign keys are off by default** — SQLite FK enforcement requires the `-fk` flag.
- **Raft quorum** — a cluster needs `N/2+1` reachable voting nodes to make progress; `raft-non-voter` read replicas do not count toward quorum.

## References

- [01-server-flags](references/01-server-flags.md) — complete `rqlited` flag reference grouped by section, with defaults
