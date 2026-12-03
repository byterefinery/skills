# Client and configuration

## Environment variables

| Variable | Purpose | Default when unset |
|---|---|---|
| `TYPESAFE_API_KEY` | API key | none — missing key raises `TypeSafeError` |
| `TYPESAFE_DEFAULT_MODEL` | Default model name | `jev-latest` |
| `TYPESAFE_BASE_URL` | API root | `https://api.typesafe.ai` |
| `TYPESAFE_LOG_LEVEL` | `debug`/`info`/`warn`/`warning`/`error` for the `typesafe_sdk` logger | unset — configure via standard logging |

Explicit constructor arguments take precedence over environment variables; empty or whitespace-only env values are ignored. API keys are stripped and must be printable ASCII without whitespace.

The public `typesafe_sdk.constants` module exports these names (`API_KEY_ENV`, `DEFAULT_MODEL`, `DEFAULT_TIMEOUT`, ...) for reference.

## `TypeSafeClient` constructor

All parameters are keyword-only:

| Parameter | Notes |
|---|---|
| `api_key` | Falls back to `TYPESAFE_API_KEY`; validated strictly |
| `model` | Falls back to `TYPESAFE_DEFAULT_MODEL`, then `jev-latest` |
| `retry` | `RetryPolicy`; `RetryPolicy(max_retries=0)` disables retries |
| `timeout` | Seconds or `httpx2.Timeout`; default 10.0 s per HTTP operation; inherits `http_client.timeout` when a client is supplied |
| `headers` | Extra request headers |
| `transport` | Custom `httpx2.BaseTransport`; mutually exclusive with `http_client` (`ValueError`); closed with the client |
| `http_client` | Custom `httpx2.Client`; closed with the client |
| `base_url` | Falls back to `TYPESAFE_BASE_URL` |
| `compression` | `"zstd"` or `False` (uncompressed); default is zstd when an encoder is available, otherwise uncompressed. zstd needs the `zstd` extra on Python 3.13 and earlier (standard library from 3.14); unavailable zstd with `compression="zstd"` raises `TypeSafeError` |

Construction raises `TypeSafeError` for a missing/invalid key, an invalid timeout, or unavailable zstd — before any network activity.

## `system_one` call parameters

Positional: `state: Content`, `questions: Mapping[str, Question]`.

Keyword overrides, each falling back to the client-level setting: `model`, `retry`, `timeout`.

- `assets: Mapping[str, Asset]` — per-call assets keyed by their reference string (see [02-assets-and-images](02-assets-and-images.md)).
- `extra_headers: Mapping[str, str]` — added on top of client headers; authentication, SDK identification, and `Accept` remain protected.
- `extra_body: Mapping[str, JSONValue | None]` — additional top-level request fields, shallow-merged after `state`/`model`/`questions`/`assets` are set; last-write-wins, objects replace rather than deep-merge.
- `response_model: type[BaseModel]` — see Custom response models in SKILL.md.

Returns the `response_model` instance, or `SystemOneResponse` when none is given.

## Response objects

`SystemOneResponse` (and custom models) expose:

- `model`, `usage` (`input_tokens`, `output_tokens`, either may be `None` when unreported), `answers` plus the typed views `nouls`/`choices`/`scores`/`boxes`
- `request_id` — the `x-typesafe-request-id` response header
- `raw_http_response` — the underlying `httpx2.Response` (use it to recover dropped future answer types)

## Async client

`AsyncTypeSafeClient` takes the same constructor parameters and provides:

- `async with AsyncTypeSafeClient() as client:` for lifetime management
- `await client.system_one(...)` with the same signature and returns
- `await client.aclose()` (the sync client's `close()` has no await)
- `client.attach_assets(...)` is still a regular synchronous `with` block
- `client.models.list()` is awaited

## Logging

The SDK logs to the standard-library `typesafe_sdk` logger. Set `TYPESAFE_LOG_LEVEL` for a quick default; otherwise configure it through `logging`. Secret headers (authorization, api-key, cookies, ...) are redacted from log output; request and response bodies are not.

## Endpoints

The SDK calls `POST /v1/systemone` and `GET /v1/models` under the base URL.
