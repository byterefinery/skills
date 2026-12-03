---
name: typesafe-sdk-0-7-6
description: Python SDK v0.7.6 for the TypeSafe AI API. Use when writing or editing Python code that uses typesafe-sdk, TypeSafeClient, AsyncTypeSafeClient, system_one, Noul, Choice, Score, or Box questions, Image assets, RetryPolicy, or TypeSafe error handling.
license: MIT
compatibility: Requires Python 3.11+; network access to api.typesafe.ai; optional extras `http2`, `pil`, `zstd`
---

# typesafe-sdk 0.7.6

## Overview

Python SDK for the [TypeSafe AI](https://typesafe.ai) API. The core call is `client.system_one(state, questions)`, which evaluates a set of named questions against one shared piece of content — text, a JSON object/array, or an image — and returns typed answers keyed by question name.

Four question primitives cover the API surface: `Noul` (yes/no probability), `Choice` (select among labeled alternatives), `Score` (ordered rubric), `Box` (locate something in an image). A sync `TypeSafeClient` and an async `AsyncTypeSafeClient` expose the same methods.

- Install with `uv add typesafe-sdk`; extras are `typesafe-sdk[http2]`, `[pil]`, `[zstd]`
- Upstream docs: https://docs.typesafe.ai/go/python-sdk

## Usage

### Quickstart

Set `TYPESAFE_API_KEY` in the environment, then:

```python
from typesafe_sdk import Choice, TypeSafeClient

with TypeSafeClient() as client:
    response = client.system_one(
        state="I was charged twice. Please fix this ASAP.",
        questions={
            "category": Choice(
                instructions="What is this ticket about?",
                criteria={"billing": None, "technical": None, "other": None},
            ),
        },
    )

print(response.choices["category"].choice)
```

`state` is the content every question refers to; `questions` maps answer names to question objects or raw dicts. Read answers from `response.nouls`, `response.choices`, `response.scores`, or `response.boxes`, or from `response.answers` (all of them). `response.usage` holds `input_tokens`/`output_tokens`; `response.request_id` identifies the call server-side.

### Async client

`AsyncTypeSafeClient` mirrors the sync client — `async with` for the client, `await client.system_one(...)`, `await client.aclose()`. `attach_assets` stays a regular `with` block.

### Models

`client.models.list()` returns `ListModelsResponse`; each `ModelMetadata` has `name` (pass it as the `model` argument), `description`, and `release_date` (YYYY-MM-DD). The default model is `jev-latest`; override per client or per call.

### Custom response models

Pass `response_model=<Pydantic model>` to `system_one` to get a typed body instead of `SystemOneResponse`. Either subclass `SystemOneResponse` and declare answer fields (e.g. `spam: NoulAnswer`) — declared fields are lifted from `answers` into top-level attributes — or pass a standalone `BaseModel` matching the wire body. A mismatch raises `TypeSafeAPIResponseValidationError`.

### Retry and errors

Calls retry by default (2 retries for 408/429/5xx, connection, and timeout errors, ~30 s budget). Configure with `RetryPolicy(...)` at client or call level; disable with `RetryPolicy(max_retries=0)`. All failures are typed `TypeSafeError` subclasses — see [04-retry-and-errors](references/04-retry-and-errors.md).

## Gotchas

- **The API key is required and strictly validated** — pass `api_key` or set `TYPESAFE_API_KEY`; it must be printable ASCII with no whitespace, otherwise the constructor raises `TypeSafeError` before any request.
- **`questions` must be nonempty**, and each answer name you choose identifies the answer in the response. Raw-dict questions need a `type` key (`"noul"`, `"choice"`, `"score"`, `"box"`); question objects reject unknown fields.
- **`Noul` needs `instructions` or at least one described outcome** — `criteria={"true": ..., "false": ...}`. `Choice` and `Score` require nonempty `criteria`; a `Score` rubric is ordered by position, starting at 0.
- **An asset referenced in text is only sent if attached or passed** — inside `with client.attach_assets(img):`, requests containing `str(img)` send the image. A reference to any other asset goes out as plain text, silently.
- **`assets={alias: img}` substitutes the alias string wherever it appears in `state` or question content** — the alias (or `str(img)`), not the `Image` object, belongs inside state text.
- **An `Image` loads once, on first use** — the same object is reused by later requests; buffers other than `bytes` are copied once, so the original may be mutated or closed afterwards. Passing a `str` raises — use `Image.from_base64` for base64 text.
- **`extra_body` merges shallow, last-write-wins** — a key colliding with `state`, `model`, `questions`, or `assets` overrides that field; object values replace rather than deep-merge.
- **`transport` and `http_client` are mutually exclusive** (`ValueError`); whichever is supplied is closed when the client closes.
- **Unrecognized future answer types are dropped, not an error** — the SDK logs a warning and strips them; the raw payload remains in `response.raw_http_response`.
- **`Box` coordinates are fractions (0–1)** of image width/height (`left`, `right`, `top`, `bottom`), and `BoxAnswer.confidence` can be `None` when the model does not provide it.
- **zstd body compression is on by default when available** — pass `compression=False` to send uncompressed bodies (non-official API endpoints may not support compression yet).
- **Non-finite floats in questions serialize as strings** — v0.7.6 emits `"NaN"`/`"Infinity"`/`"-Infinity"` in `instructions`/`criteria` instead of invalid JSON tokens.

## References

- [01-questions-and-state](references/01-questions-and-state.md) — question primitives, raw-dict forms, state, answer objects
- [02-assets-and-images](references/02-assets-and-images.md) — Image sources, `assets` mapping, `attach_assets`, buffer semantics
- [03-client-and-config](references/03-client-and-config.md) — client options, env vars, defaults, async client, response objects
- [04-retry-and-errors](references/04-retry-and-errors.md) — `RetryPolicy` fields, error hierarchy and attributes
