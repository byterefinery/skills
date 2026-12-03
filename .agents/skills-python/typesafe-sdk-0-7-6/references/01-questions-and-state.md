# Questions and state

`system_one(state, questions)` evaluates every question against the same `state`. Questions accept typed objects (`Noul`, `Choice`, `Score`, `Box`) or raw dicts with a `type` key; both serialize identically.

## State

`state` is `Content` — one of:

- a `str`
- an `Image` (any asset)
- a `Mapping` or `Sequence` of `ContentValue` entries (JSON-like values that may themselves nest assets)

The API treats it as the content all questions refer to; pass a dict like `{"message": "...", "subject": "..."}` for structured input.

## Question primitives

### Noul — yes/no

```python
Noul(instructions="Is this about billing?")
Noul(instructions="Spam?", criteria={"true": "Unsolicited advertising", "false": "A real conversation"})
```

- `criteria` is `NoulCriteria` with optional `true`/`false` descriptions (each `Content` or `None`).
- Raw dict: `{"type": "noul", "instructions": "...", "criteria": {"true": ..., "false": ...}}`.

### Choice — select among alternatives

```python
Choice(instructions="What is the tone?", criteria={"calm": None, "angry": "An upset or hostile message"})
```

- `criteria` is a nonempty mapping of label → description (`Content` or `None`; `None` leaves the label undescribed, interpreted by its name alone).
- Raw dict: `{"type": "choice", "instructions": "...", "criteria": {"calm": None, "angry": "..."}}`.

### Score — ordered rubric

```python
Score(instructions="How urgent is this?", criteria=["Can wait", "Needs attention this week", "Needs attention today"])
```

- `criteria` is a nonempty ordered list; each entry's position is its score, starting at 0. Entries are `Content`.
- Raw dict: `{"type": "score", "instructions": "...", "criteria": ["...", ...]}`.

### Box — locate in an image

```python
Box(instructions="The dog")
```

- Only `instructions` is optional; locate what it describes in the request's image (state must be an image).
- Raw dict: `{"type": "box", "instructions": "The dog"}`.

## Validation (client-side, raises `TypeSafeError`)

- `questions` empty → `At least one question is required.`
- Raw-dict questions must carry a nonempty string `type`.
- `choice`/`score` require `criteria`; a `score` with no criteria is rejected.
- `noul` requires `instructions` or at least one of `criteria.true`/`criteria.false`; `noul` criteria must be a mapping.
- Typed question objects use `extra="forbid"` — unknown keyword arguments are rejected; unset optional fields are omitted from the wire form.
- Non-finite numbers in `instructions`/`criteria` serialize as the strings `"NaN"`, `"Infinity"`, `"-Infinity"` (v0.7.6 behavior).

## Answer objects

`response.answers` maps question names to one of four answer types; the typed views `response.nouls` / `response.choices` / `response.scores` / `response.boxes` filter by type.

| Answer | Fields |
|---|---|
| `NoulAnswer` | `noul` — float 0–1; near 1 favors yes/true, near 0 favors no/false, ~0.5 is uncertainty |
| `ChoiceAnswer` | `choice` — selected label (highest probability among criteria); `confidence` — 0–1; `probabilities` — per-label floats summing ≈ 1 |
| `ScoreAnswer` | `score` — expected (probability-weighted) score, may fall between levels; `confidence` — 0–1; `legend` — rubric keyed by int score; `probabilities` — per-level floats keyed by int score |
| `BoxAnswer` | `box` — `BoxCoordinates` with `top`/`bottom` (fractions of height) and `left`/`right` (fractions of width); `confidence` — 0–1 or `None` |

`ScoreAnswer.legend` and `probabilities` are keyed by integer score levels despite JSON's string keys — use them as int keys.

## Forward compatibility

Answer types the SDK does not model are dropped with a logged warning instead of failing the whole response; the unrecognized entries remain in `response.raw_http_response.json()`.
