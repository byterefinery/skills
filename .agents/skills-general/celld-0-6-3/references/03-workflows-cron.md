# Workflows and Cron Triggers

## Contents

- [Workflows](#workflows)
- [Cron Triggers](#cron-triggers)

## Workflows

A Workflow is a durable function that runs as a named sequence of steps, sleeps, and events; celld runs each instance as a cell. See the [Cloudflare Workflows docs](https://developers.cloudflare.com/workflows/build/workers-api/) for the API.

- A class extends `WorkflowEntrypoint` and implements `run(event, step)`. `event.payload` holds the parameters; the return value becomes the `output` field of `status()`.
- `step.do(name, callback)` runs a durable step and retries the callback on failure. `step.sleep(name, duration)` and `step.sleepUntil(name, timestamp)` stop the instance until a deadline. `step.waitForEvent(name, options)` stops it until a matching event.
- `env.MY_WORKFLOW.create()`, `createBatch()`, `get(id)` return an instance; `deleteBatch()` deletes several.
- An instance has `status()`, `sendEvent()`, `pause()`, `resume()`, `restart()`, `terminate()`, and `delete()`.

### Replay

Each time an instance makes progress, celld calls `run()` again from the first line; a finished step returns its stored result without running its callback again. All code outside a step callback runs again on every replay — put each subrequest, each side effect, and each value that must stay stable inside a `step.do()` callback, as the [rules of Workflows](https://developers.cloudflare.com/workflows/build/rules-of-workflows/) require. A step whose result did not commit before a node failure runs again, so a step callback must tolerate a second attempt. `run()` can await work that is not a step, but a replay cannot resume that await; celld fails the instance when such work keeps `run()` pending for 60 seconds while no step runs or waits.

### Sleeps, events, and retries

- `step.waitForEvent()` times out after 24 hours by default. An event that arrives before the instance reaches its wait step is buffered. A sleep, a wait, and a pending retry each store their deadline, so a crash or a slow replay cannot move it; `status()` reports `waiting` for all three.
- A waiting instance holds no isolate; its cell hibernates when the next deadline is further away than the near-alarm residency window (one hour; `CELLD_ALARM_RESIDENT_MS` changes it).
- `step.do()` uses the Cloudflare retry defaults when no `retries` object is supplied: 5 retries, 10-second delay, exponential backoff, 10-minute timeout for one attempt.
- celld sets no limit on concurrent instances; fleet memory and the resident-cell cap bound it.

### Differences from Cloudflare

- celld retains a successful or failed instance for 30 days by default; each duration in the `retention` option can be at most 30 days.
- `locationHint` accepts the Cloudflare values, but fleet ownership selects the cell location.
- Non-step work cannot remain pending for more than 60 seconds.
- A step result, an event payload, and the workflow parameters each have a 1 MiB limit.
- Rollback, a sensitive step result, and a `ReadableStream` step result are unavailable.
- A `workflows` entry cannot carry `schedules`, `limits`, or a `script_name` that names another script.
- The Workflows REST API and the `wrangler workflows` commands are unavailable — drive an instance through the binding.

## Cron Triggers

A Cron Trigger runs a Worker on a schedule. celld keeps the schedule of a script in one reserved cell, so a fleet runs each occurrence once. See the [Cloudflare Cron Triggers docs](https://developers.cloudflare.com/workers/configuration/cron-triggers/) for the standard API.

- A Worker exports a `scheduled(controller, env, ctx)` handler. `controller.cron` holds the expression text, `controller.scheduledTime` the occurrence in milliseconds, and `controller.noRetry()` stops the retries of a failed occurrence. `ctx.waitUntil()` extends the invocation; celld drains this work before the next invocation.
- Schedules are declared in a `triggers.crons` array. `celld deploy` fails on a malformed expression and on `triggers.crons` without `main`; there is no limit on the number of expressions.
- The Cloudflare cron dialect: five fields (minute, hour, day of month, month, day of week), one-minute resolution, UTC. Weekdays are numbered 1 to 7 from Sunday, so `1-5` means Sunday to Thursday. Fields take `*`, values, `a-b` ranges, `a,b` lists, and `/n` steps; month and weekday also take three-letter names; day-of-month takes `L`, `L-<n>`, `LW`, `L-<n>W`, `<d>W`; day-of-week takes `<dow>L` and `<dow>#<n>`. When both day fields are restricted they form a union, and only a literal `*` leaves a field unrestricted.
- celld refuses a descending range such as `SAT-SUN` and a list containing `*` such as `1,*` (Cloudflare accepts both with surprising results). A step cannot exceed the field width, so `*/60` fails in the minute field.

### Execution

- `controller.scheduledTime` holds the scheduled occurrence, not the start of the attempt, so a late run and a retry name the same minute.
- Handlers of one script run one at a time, and each `waitUntil()` work is drained before the next; a handler that takes longer than the interval delays the next occurrence. Move long work into a queue or a Workflow.
- A handler that throws retries after 4 seconds, doubling after each further failure; celld gives up after six failures or at the next occurrence (which never waits for a retry, so a schedule faster than the backoff never retries). An ownership move loses a pending retry.
- After downtime, celld runs one missed occurrence and skips the rest — read the interval from `controller.scheduledTime` to catch up in application code.
- The node that owns the reserved cell runs the occurrence, and that node can change. A `triggers.crons` entry in a service-binding target never runs (celld logs a warning when it loads such a target).
