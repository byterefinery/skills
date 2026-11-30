# API rate limiting (source: docs/api-rate-limiting.md)

The API limits **weighted API calls**, not just HTTP requests. One HTTP request can count as multiple API calls depending on how much data it requests. Check the response headers for the cost and remaining quota.

## Free API quotas

| Window | API calls |
|---|---:|
| Minute | 600 |
| Hour | 5,000 |
| Day | 10,000 |

All three limits apply together; a minute reset does not restore the hourly or daily quota. Usage is generally shared by requests from the same public IP (Cloudflare Worker traffic may be grouped by Worker identity), so your app can be rate-limited even when its own usage is low. Resets can occur slightly after a clock boundary.

## Customer API

Use your customer endpoint (e.g. `customer-api.open-meteo.com`) with your API key, via the `apikey` query parameter or the `x-api-key` HTTP header (case-insensitive; the header takes precedence). Subscriptions have a **monthly allowance** of weighted API calls (no minute/hour/day quotas), resetting on the subscription-start day of each month.

- Monthly allowance and concurrency are separate limits. Plans range from API Standard (1 million calls/month) to API Professional tiers up to 100 million calls/month; each Professional tier allows 2–20 HTTP requests processing at once.
- More than **256 concurrent HTTP requests per API key** on standard customer endpoints → HTTP 429 (the dedicated high-resolution endpoint allows 1,024 pending requests).
- Customer weather-data requests support up to 10,000 locations (200,000 for allowances of at least 20 million calls/month); the Elevation API supports up to 100 locations per request. Each location still contributes to the weight.
- API Standard does not include the historical weather, historical forecast, previous runs, single runs, climate, ensemble, seasonal, or satellite radiation customer APIs (Professional or higher required).

## Cost of one HTTP request

For free and customer weather-data requests, calculate a weight per location, then add them:

```text
location weight = max(1, (V / 10) × max(1, D / 14))
API calls per HTTP request = sum of all location weights
```

- **V** = effective number of requested variables, including models. **D** = number of days covered (past + forecast; the endpoint default if unspecified).
- Each location costs at least 1 API call; weights above the minimum can be fractional and are not rounded up.
- Non-ensemble models: add variables requested in `current`, `minutely_15`, `hourly`, `daily`, `weekly`, `monthly`, then multiply by the number of selected models. A variable in both `current` and `hourly` counts twice (10 variables × 2 models → V = 20).
- Locations sharing a date range: multiply the location weight by the number of locations. Different date ranges are calculated separately. Multiple locations in one request do not count as one location.

Examples (non-ensemble, same date range):

| Locations | Variables/model | Models | Days | API calls/request |
|---:|---:|---:|---:|---:|
| 1 | 5 | 1 | 7 | 1 |
| 1 | 15 | 1 | 7 | 1.5 |
| 3 | 15 | 1 | 7 | 4.5 |
| 1 | 10 | 1 | 28 | 2 |
| 1 | 10 | 2 | 7 | 2 |
| 2 | 10 | 2 | 28 | 8 |

The minimum applies to the combined calculation — a range longer than 14 days does not necessarily cost more than one call if you request few variables.

Special cases:

- **Ensemble data** — current/15-min/hourly/daily variables count once per ensemble member of each selected model; weekly/monthly count once per model.
- **Seasonal data** — divide the effective variable count by 120 and round down before applying the formula (minimum of one call per location still applies).
- **Elevation API** — one API call per requested location; the weather-data formula does not apply.
- **Errors** — a request that starts processing but fails is charged one call; requests rejected for an exhausted quota are not charged.

The `X-RateLimit-Cost` header reports the charge of this request.

## Response headers

| Header | Free API | Customer API |
|---|---|---|
| `X-RateLimit-Cost` | API calls charged for this HTTP request (e.g. `1.0`, `2.5`) | Same |
| `X-RateLimit-Limit` | Total quota for the `X-RateLimit-Window` window | Monthly allowance in API calls |
| `X-RateLimit-Remaining` | Smallest remaining quota across windows after this charge | Monthly allowance minus latest recorded usage |
| `X-RateLimit-Window` | Window length in seconds: 60, 3600, 86400 | Omitted (periods vary) |
| `X-RateLimit-Reset` | Unix timestamp (seconds) when the window resets | Next monthly reset, when available |
| `Retry-After` | Seconds to wait before retrying an exhausted-quota rejection | Not provided for quota/concurrency rejections |

The free API reports the window with the fewest calls remaining (ties → latest reset); the reported window can change between requests, and all other limits still apply. Customer usage stats can lag (collected across many servers) — do not expect `X-RateLimit-Remaining` to decrease after every request. Remaining quota never falls below zero and is a snapshot, not a reservation. Reset timestamps are absolute times. Not every response includes every header.

## When a limit is reached

Free API quota rejection (429) example:

```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
X-RateLimit-Limit: 600.0
X-RateLimit-Remaining: 0.0
X-RateLimit-Window: 60
X-RateLimit-Reset: 1800000060
Retry-After: 42

{"error":true,"reason":"Minutely API request limit exceeded. Please try again in one minute."}
```

- Wait at least `Retry-After` seconds, then add a small random delay before retrying; prefer it over the wording in the error message.
- Customer over-quota → HTTP **403 Forbidden** with reason `Your API key is over quota.` — review usage and subscription rather than retrying.
- Do not repeatedly retry invalid requests; fix parameters first.
- To reduce usage: request only needed variables, models, locations, and date ranges; cache responses; spread requests over time; split oversized requests.

## Concurrency and queuing

Concurrency limits are separate from quota — you can have quota remaining and still get a concurrency rejection.

- The free API processes **one HTTP request at a time per client** and queues the rest; **more than 5 concurrent HTTP requests per client** (processing + queued) → 429.
- Queued requests start in arrival order; their connections stay open, increasing response time. Waiting does not add to the weight, and a request rejected for a full queue is not charged.
- Concurrency rejections have reason `Too many concurrent requests` and no `Retry-After` (depends on pending requests finishing). A temporarily overloaded service can also return HTTP 503 — retry those with increasing delays.
- For predictable response times on the free API, send requests sequentially; on rejection, reduce parallelism and retry with increasing plus small random delays. Do not send duplicate requests while earlier ones are still waiting.
