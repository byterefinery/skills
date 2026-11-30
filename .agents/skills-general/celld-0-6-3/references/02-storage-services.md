# KV, D1, Queues, R2

Each service is reached from a Worker through a binding declared in the Wrangler configuration. A KV namespace, a D1 database, and a Queue are each one celld **cell**, so they get the same lease, replication, and failover as a Durable Object. R2 bindings read and write the fleet bucket directly.

## Contents

- [KV](#kv)
- [D1](#d1)
- [Queues](#queues)
- [R2](#r2)

## KV

A key-value store; each namespace is one cell, and a value above 1 MiB lives in the fleet bucket. See the [Cloudflare KV API docs](https://developers.cloudflare.com/kv/api/) for the API.

- API: `get(key, type)` with `"text"`, `"json"`, `"arrayBuffer"`, or `"stream"` (missing key is `null`); `getWithMetadata()`; `put(key, value, { expiration, expirationTtl, metadata })`; `delete(key)`; `list({ prefix, cursor })`.
- A `kv_namespaces` entry gives a `binding` and an `id` (any string; two Workers that name one `id` reach one namespace; `preview_id` is ignored).
- Limits (Cloudflare limits enforced): key ≤ 512 bytes, value ≤ 25 MiB, metadata ≤ 1024 bytes, at most 100 keys in one bulk `get()`; a call that crosses a limit fails — celld never truncates data. Minimum expiration is 60 seconds.
- `list()` returns at most 1000 keys in byte order.
- Every call goes to the node that owns the namespace cell, so a read costs one cell dispatch; writes to one namespace run one at a time.

Differences from Cloudflare: reads are never stale (they reach the owning cell; Cloudflare KV is eventually consistent); no edge cache — `cacheTtl` has no effect and `cacheStatus` is `null`; a value above 1 MiB requires a fleet bucket (a write without one fails with `KV large values need a fleet bucket`); a namespace has one writer, so use more namespaces to increase write capacity.

## D1

A SQL database; celld gives each database its own SQLite file inside one cell. See the [Cloudflare D1 docs](https://developers.cloudflare.com/d1/worker-api/d1-database/) for the API.

- API: `prepare(sql).bind(...values)`, `all()`, `run()`, `first([column])`, `raw()`, `batch(statements)` (one transaction, one dispatch), `exec(sql)` for multiple unbound statements.
- A `d1_databases` entry gives `binding`, `database_name`, `database_id`; celld uses the `database_id` as identity, or the name when there is no id. A database is created on first use, so a typo in the name opens an empty database without an error.
- `bind()` accepts numbers and strings; a boolean becomes `1`/`0`; an `ArrayBuffer`, typed array, or byte array becomes a `BLOB`; anything else throws `D1_TYPE_ERROR`.
- Limits: statement ≤ 100,000 bytes, ≤ 100 bound parameters, ≤ 100 columns in a table, string/BLOB/row ≤ 2,200,000 bytes.
- `prepare()` accepts exactly one statement; use `exec()` or `batch()` for more (both run in one transaction).
- Group related statements in one `batch()` — one dispatch for all of them. The 100,000-row result cap does not apply to `first()`.
- Application SQL cannot use `BEGIN`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `ATTACH`, `DETACH`, `VACUUM`, `load_extension()`, or a temporary table, index, trigger, or view. `fts5` and `fts5vocab` virtual tables are allowed.
- `celld d1 execute` and `celld d1 migrations apply` run SQL from the command line through a live node.

Differences from Cloudflare: a binding result holds at most 100,000 rows or 32 MiB; invalid UTF-8 in `TEXT` decodes with U+FFFD (store arbitrary bytes in a `BLOB`); a database has one writer; there is no read replica — `withSession()` always selects the primary, `getBookmark()` returns `celld:primary`, and read-only statements report `last_row_id` and `changes` as `0`; `exec()` counts each statement, not each input line; `dump()` throws; there is no D1 REST API and no Time Travel — use `celld d1`.

## Queues

A message broker; each queue is one cell. See the [Cloudflare Queues docs](https://developers.cloudflare.com/queues/configuration/javascript-apis/) for the API.

- Producer: `env.JOBS.send(body, { contentType, delaySeconds })` and `sendBatch(messages)` (up to 100). `contentType` is `"v8"`, `"json"`, `"text"`, or `"bytes"`. A `queues.producers` entry gives a `binding` and a `queue` name; `delivery_delay` sets a default delay.
- Limits: message ≤ 128,000 bytes; `sendBatch()` ≤ 100 messages and 256,000 bytes; `delaySeconds` ≤ 86,400. `send()` resolves after the queue cell commits the message. The cell accepts at most 256 producer calls at a time and refuses further calls with a cell overload error that the producer can retry.
- Consumer: the script exports `queue(batch, env, ctx)`; each message has `id`, `timestamp`, `body`, `attempts`. Settle with `message.ack()`, `message.retry({ delaySeconds })`, `batch.ackAll()`, or `batch.retryAll()` (first call wins). A handler that returns acknowledges every unsettled message; one that throws retries every message it did not acknowledge.
- A `queues.consumers` entry sets `max_batch_size` (default 10, max 100), `max_batch_timeout` (default 5 s, max 60), `max_retries` (default 3), `max_concurrency` (max 250), `retry_delay`, and `dead_letter_queue`. Only one script can consume a queue; a deployment with two fails.
- Delivery is at least once with no guaranteed order; `message.id` stays the same across redelivery, so use it as an idempotency key. celld adds no exponential backoff — compute the delay from `message.attempts`. A message that passes `max_retries` moves to the `dead_letter_queue`, or is deleted when the consumer names none.

Differences from Cloudflare: a queue has one writer; the owner accepts at most 256 concurrent producer calls; celld retains a message for four days (not configurable); pull consumers, the Queues HTTP API, dashboard controls, manual consumer attachment, R2 event notifications, and Queue event subscriptions are unavailable.

## R2

Object storage; a Worker reaches a bucket through an `r2_buckets` binding, and celld stores the objects in the fleet bucket the node opened with `--bucket`. On a node without a fleet bucket, every R2 method fails. See the [Workers API reference](https://developers.cloudflare.com/r2/api/workers/workers-api-reference/) for the API.

- API: `get(key, { range, onlyIf })` (streamed body), `head(key)`, `put(key, value, { httpMetadata, customMetadata, onlyIf })`, `delete(keys)`, `list({ prefix, delimiter, cursor, startAfter })`, `createMultipartUpload(key)` with `uploadPart(number, value)` and `complete(parts)`.
- Each binding has its own `bucket_name`; key `<key>` is stored as the object `r2/<bucket_name>/<key>`. A key is 1 to 1024 bytes; `delete()` removes up to 1000 keys in one call. A streamed `put()` body past 8 MiB becomes a multipart upload.
- There is no public bucket URL, no presigned URL, and no S3 endpoint — put a Worker in front of the bytes to publish them.
- The store percent-encodes keys with non-ASCII characters or special characters, and an empty segment becomes `%`. `list()` returns decoded keys but sorts by the encoded form, which differs from Cloudflare R2's UTF-8 sort; a `cursor` from a celld listing avoids the problem, a `startAfter` may not.
- Multipart uploads live on the node that opened them and cannot resume on another node or after a restart; out-of-order parts wait in memory up to 256 MiB.

Differences from Cloudflare: `customMetadata`, `cacheExpiry`, and the checksums are stored together as one JSON value under the `celld-r2` user-metadata name; an object another tool wrote still reads through the binding (its user metadata becomes `customMetadata`); `celld r2 get|head|put|delete|list` replaces `wrangler r2 object` and reads the fleet bucket directly, so it needs no running node; an object `version` equals its content ETag; `ssecKey` and `jurisdiction` are unavailable; a conditional write cannot use a streamed body larger than 8 MiB; `createMultipartUpload()` does not accept a checksum.
