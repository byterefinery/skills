# Retry and errors

## `RetryPolicy`

A frozen dataclass, set at client level or per call. Defaults in parentheses:

| Field | Meaning |
|---|---|
| `max_retries` (2) | Retries after the initial attempt; `0` disables retries |
| `backoff_initial` (0.5) | First backoff delay in seconds; doubled each attempt up to `backoff_max`; `0` disables backoff |
| `backoff_max` (5.0) | Maximum backoff delay in seconds; `0` disables backoff |
| `backoff_jitter` (0.25) | Fraction (0–1) of each delay randomly subtracted |
| `http_statuses` ({408, 429, 500–599}) | Status codes that trigger a retry |
| `respect_retry_after` (True) | Honor `Retry-After` and `retry-after-ms` response headers instead of backoff |
| `api_connection_error` (True) | Retry `TypeSafeAPIConnectionError` |
| `api_timeout_error` (True) | Retry `TypeSafeAPITimeoutError` |
| `exceptions` (empty set) | Additional exception types that trigger a retry |
| `predicate` (None) | Optional `Callable[[BaseException], bool]`; `True` triggers a retry in addition to the built-in rules |
| `timeout` (30.0) | Total retry budget in seconds per call, including the initial attempt and delays; stops before a retry whose delay would reach or exceed the budget, re-raising the last error; `None` disables the limit |

Invalid combinations (negative counts, non-finite delays, jitter outside 0–1) raise `TypeSafeError` at policy construction.

```python
from typesafe_sdk import RetryPolicy, TypeSafeClient

client = TypeSafeClient(retry=RetryPolicy(max_retries=3, timeout=10.0, http_statuses={429, 500, 502, 503, 504}))
# or disable:
client = TypeSafeClient(retry=RetryPolicy(max_retries=0))
```

## Error hierarchy

Everything derives from `TypeSafeError` (also the base for client-side validation failures: missing key, empty questions, bad asset, unavailable zstd).

- `TypeSafeAPIError` — an unsuccessful HTTP response after all retries. Attributes: `status`, `body` (JSON body, plain text, or `None`), `headers`, `endpoint` (method and URL without credentials/query), `request_id` (the `x-typesafe-request-id` header, or `None`). `str()` renders as `METHOD URL: status message (request_id=...)`. Subclasses by status:
  - 400 `TypeSafeBadRequestError`
  - 401 `TypeSafeAuthenticationError`
  - 403 `TypeSafePermissionDeniedError`
  - 404 `TypeSafeNotFoundError`
  - 422 `TypeSafeUnprocessableEntityError`
  - 429 `TypeSafeRateLimitError` — extra `retry_after_ms` (server-requested wait in milliseconds, or `None`)
  - 5xx `TypeSafeInternalServerError`
  - other statuses → `TypeSafeAPIError`
- `TypeSafeAPIConnectionError` (also a `ConnectionError`) — the request failed without an HTTP response.
  - `TypeSafeAPITimeoutError` (also a `TimeoutError`) — extra `timeout` attribute (the setting that was exceeded).
- `TypeSafeAPIResponseValidationError` — a successful HTTP response whose body was structurally invalid for the response model. `field_path` points at the first missing or invalid field, e.g. `answers.tone.confidence`.

## Server error messages

`TypeSafeAPIError` extracts a message from the body in this order: `error` (string or `error.message`), then `message`, then `detail` (string, `detail.message`, or a joined `detail[]` list of validation entries with `loc` paths). When nothing is found, the raw body is used, truncated at 200 characters. 422 bodies typically carry a `detail[]` list — the joined string names each invalid field path.

## Typical handling

```python
from typesafe_sdk import TypeSafeAPIError, TypeSafeAPIResponseValidationError, TypeSafeAuthenticationError, TypeSafeRateLimitError

try:
    response = client.system_one(state=..., questions=...)
except TypeSafeAuthenticationError:
    ...  # bad or missing API key
except TypeSafeRateLimitError as error:
    ...  # wait error.retry_after_ms if set
except TypeSafeAPIResponseValidationError as error:
    ...  # error.field_path names the broken field
except TypeSafeAPIError as error:
    ...  # error.status, error.body, error.request_id
```
