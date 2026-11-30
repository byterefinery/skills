# Durable Objects / Cells

A Durable Object is a single-threaded actor with its own SQLite database; celld calls each running one a **cell**. Read the [Cloudflare Durable Objects documentation](https://developers.cloudflare.com/durable-objects/) for the standard API; this page covers celld behavior and the differences.

## Contents

- [Example](#example)
- [API](#api)
- [Lifecycle and eviction](#lifecycle-and-eviction)
- [Identity and addressing](#identity-and-addressing)
- [The single-threaded model](#the-single-threaded-model)
- [Storage and alarms](#storage-and-alarms)
- [Differences from Cloudflare](#differences-from-cloudflare)

## Example

The [counter example](https://github.com/denoland/celld/tree/v0.6.3/examples/counter) keeps a counter in the key-value storage of a Durable Object and uses `idFromName()` to give each name a separate counter.

## API

- `env.COUNTER.idFromName(name)` returns an id; `env.COUNTER.get(id)` returns a stub; `getByName(name)` performs both.
- `newUniqueId()` and `idFromString()` create and parse ids.
- `ctx.storage.get()`, `put()`, `delete()`, `list()`, `deleteAll()` are the key-value methods.
- `ctx.storage.sql.exec()` runs SQL on the object's database.
- `transaction()` and `transactionSync()` group several writes.
- `storage.setAlarm()`, `getAlarm()`, `deleteAlarm()` manage one alarm per object; celld calls the `alarm(alarmInfo)` handler.
- `ctx.acceptWebSocket()` accepts a hibernatable WebSocket; celld calls `webSocketMessage()` for each frame.
- `blockConcurrencyWhile()` closes the input gate.
- `storage.sync()` waits for the durability of earlier committed writes.

## Lifecycle and eviction

- States are **resident** (active or idle), **hibernated**, and **inactive**. Every cell starts inactive and is only an object in the bucket.
- celld removes an idle cell from memory after `CELLD_IDLE_EVICT_S` seconds without work; without that variable, only pressure or the residency cap removes an idle cell.
- A hibernated cell wakes like a cold start, but its hibernatable WebSocket clients stay connected and it stays on its node.
- The constructor runs again on each activation, because a cell keeps no memory across these transitions.
- Each activation can add a new epoch prefix to the bucket; celld deletes the older prefixes only when `CELLD_LTX_RETENTION_SECS` enables epoch GC, so without it the bytes of a cell increase with each activation.
- One 8 GB node holds about 1,000 resident cells, so one resident cell costs approximately $0.05 per month.

## Identity and addressing

- celld creates the object at the first call on a stub, not at `get()`.
- `idFromName()` derives a 64-digit hex id with HMAC-SHA-256 over the name, under a key built from the script name and the class name, so one name reaches one object from every node.
- The namespace contains the script name: renaming the Worker script reaches new, empty objects, and the old objects keep their storage under the old ids.
- `newUniqueId()` draws random bytes, so keep its `toString()` form to reach the object again.
- `idFromString()` verifies the HMAC, so celld refuses an id from a different namespace.
- `ctx.id.name` holds the name when it is 1024 UTF-8 bytes or less; a longer name still routes correctly.

## The single-threaded model

- Exactly one node serves a cell at a time, claimed by a conditional write of an ownership record to the bucket; each activation advances a fencing epoch.
- Inside the cell, one synchronous turn runs at a time; an event that awaits can overlap another event unless `blockConcurrencyWhile()` closes the input gate.
- The output gate holds a response until a durability proof covers every write it can reveal, so an application does not have to `await` a `put()`.
- On one socket, celld starts message handlers in arrival order but does not wait for one to finish before the next starts, so an incoming message can cancel work that an earlier handler awaits.
- A hibernatable WebSocket survives hibernation on the same node, and it closes when the cell moves, so the client must reconnect. Ownership can also move when a node stops or drains.

## Storage and alarms

- A class that a `new_sqlite_classes` migration declares can use the key-value methods and `ctx.storage.sql.exec()`.
- The `transactionSync()` callback receives no argument; a throw rolls it back. A failed nested transaction discards only its own writes; the enclosing transaction can still commit.
- The synchronous `ctx.storage.kv.list()` iterator reads one entry per step and resumes after the last returned key; a new `kv.list()` call invalidates the previous iterator.
- celld captures each committed write as an LTX segment and replicates it to `cells/<cell>/ltx/e<epoch>/` in the fleet bucket.
- celld does not answer a successful `setAlarm()` until a durable wake entry in the bucket covers the alarm. A hibernated cell fires its alarm on its owner node; one node holds the waker role, and it wakes only a cell whose owner stopped.

## Differences from Cloudflare

- celld makes no placement, migration, or jurisdiction promise. `newUniqueId({ jurisdiction })` and `namespace.jurisdiction()` throw.
- Renaming the script changes every id that `idFromName()` derives (see identity above).
- A `migrations` entry accepts `tag` and `new_sqlite_classes` only. A class rename, a class delete, and a class transfer stop the deployment.
- A Durable Object event keeps pending I/O active after the handler returns, so a timer or a subrequest does not require `ctx.waitUntil()`.
- The imported `waitUntil()` and `ctx.waitUntil()` can add work while previously registered background work remains active.
- An RPC stub cannot cross an isolate boundary.
- An outbound WebSocket does not continue after the object moves to another node.
- `SqlStorage.Cursor.toArray()` gives a celld-specific error near the V8 heap limit.
- `storage.sync()` waits for the object store or the fleet ensemble to hold all earlier committed writes; it uses the shorter of the `CELLD_LTX_DURABILITY_TIMEOUT_SECS` default (10 s) and the `CELLD_OPERATION_DEADLINE_MS` default (15 s). It rejects during an open transaction and after an object abort.
- A transaction and `blockConcurrencyWhile()` have a 30-second limit; a timeout resets the object and rolls back an open transaction.
- A failed handler still waits for the durability of any value or write that it can expose.
- Outside an explicit transaction, a SQL write cursor must finish before a response, an outbound effect, or `storage.sync()`; an unfinished `RETURNING` cursor is rejected with an error.
