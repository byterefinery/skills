# ocr_predictor options (docTR 1.2.0)

All options are keyword arguments of `doctr.models.ocr_predictor`. Defaults in parentheses.

## Page geometry

| Option | Default | Effect |
|---|---|---|
| `assume_straight_pages` | `True` | Upright pages, horizontal text; fastest, straight boxes. `False` for rotated/skewed documents (polygon geometries) |
| `straighten_pages` | `False` | Estimate page rotation and rotate pages back before running models |
| `export_as_straight_boxes` | `False` | With `assume_straight_pages=False`, export axis-aligned boxes instead of polygons |
| `preserve_aspect_ratio` | `True` | Pad pages instead of stretching when resizing |
| `symmetric_pad` | `True` | With `preserve_aspect_ratio=True`, pad on all sides, not bottom-right only |
| `preserve_original_coords` | — | CLI option: with `straighten_pages`, map boxes back to the original pages |

## Extra predictions

| Option | Default | Effect |
|---|---|---|
| `detect_orientation` | `False` | Estimated page rotation in degrees → `page.orientation` |
| `detect_language` | `False` | Estimated language → `page.language` |
| `detect_layout` | `False` | Layout regions (11 classes) attached to each page → `page.layout`; also improves exports (headings, lists, furniture placement) |
| `layout_arch` | `"lw_detr_s"` | Layout architecture name or model instance |
| `detect_tables` | `False` | Table structure recognition (`tablecenternet`) on `Table` regions → `page.tables`; enables the layout model |
| `detect_formulas` | `False` | Formula recognition as LaTeX (`formulanet`) on `Formula` regions → `page.formulas`; enables the layout model |
| `ignore_regions` | `None` | Layout classes to mask out before OCR, e.g. `["Picture", "Page-footer"]`; requires the layout model |

## Output structure

| Option | Default | Effect |
|---|---|---|
| `resolve_lines` | `True` | Group words into lines |
| `resolve_blocks` | `False` | Group lines into blocks (default: all lines of a page form one block) |
| `paragraph_break` | `0.035` | Minimum horizontal gap, relative to page width, that splits two words into different lines |
| `keep_reading_order` | `False` | Sort the blocks of every page in reading order |

## Performance

| Option | Default | Effect |
|---|---|---|
| `det_bs` | `2` | Batch size of the detection model (also used by layout and table models) |
| `reco_bs` | `128` | Batch size of the recognition model (word crops per batch) |
| `disable_page_orientation` | `False` | Skip the page orientation classifier |
| `disable_crop_orientation` | `False` | Skip the word crop orientation classifier |

## Tuning text detection

The detection post-processor binarizes a probability map into boxes. Two thresholds:

```python
predictor = ocr_predictor(pretrained=True)
predictor.det_predictor.model.postprocessor.bin_thresh = 0.3  # min pixel probability to count as text; lower -> catch faint text
predictor.det_predictor.model.postprocessor.box_thresh = 0.1  # min mean box score to keep; lower -> keep more uncertain words
```

## Confidence aggregation

Character probabilities are aggregated into `word.confidence` with one of: `"min"` (least confident character; default for CRNN, VIPTR, SAR, MASTER), `"mean"` (default for ViTSTR and PARSeq), `"geometric_mean"`, `"harmonic_mean"`, `"median"`, `"max"`, or any callable taking the 1D probability array.

```python
# At construction (modifies a model instance passed as reco_arch)
predictor = ocr_predictor(pretrained=True, confidence_aggregation="geometric_mean")
# Or afterwards
predictor.reco_predictor.model.postprocessor.confidence_aggregation = "mean"
```

Very wide crops (>8x wider than tall) are split into overlapping parts and merged; combine their confidences with `predictor.reco_predictor.split_confidence_aggregation` (`"min"` default). Set `predictor.reco_predictor.resolve_ambiguous_overlaps = False` to merge by expected overlap alone.

## Restricting output characters (whitelist)

```python
from doctr.datasets import VOCABS
from doctr.models.utils import add_whitelist

handle = add_whitelist(predictor, [VOCABS["german"], VOCABS["polish"]])
result = predictor(pages)
handle.remove()  # or use as context manager: with add_whitelist(predictor, VOCABS["latin"]): ...
```

`strategy="mask"` (default) drops forbidden characters; `strategy="nearest"` folds each onto the closest allowed one (e.g. é→e for ASCII-only output). Closest character is found by transliteration by default; pass `mapping="weights"` or a `{"forbidden": "allowed"}` dict to override.

## Hooks

Hooks edit detected boxes **before recognition** — remove, move/resize, or add boxes. A hook receives a list with one NumPy array per page: `(N, 4)` straight boxes (`xmin, ymin, xmax, ymax`) or `(N, 4, 2)` polygons, and returns the same structure.

```python
def skip_margins(loc_preds, band=0.05):
    kept = []
    for boxes in loc_preds:
        center_y = (boxes[:, 1] + boxes[:, 3]) / 2
        keep = (center_y > band) & (center_y < 1 - band)
        kept.append(boxes[keep])
    return kept

predictor.add_hook(skip_margins)  # hooks run in the order added
```

Notes: a list of pages is processed in one pass; lazy page sources and `stream()` are processed chunk by chunk (`page_chunk_size` pages, 32 default), so hooks are called once per chunk. Each returned box keeps the objectness score of its closest detected box (1.0 if added on a page with no detections). With the KIE predictor, hooks receive/return a dict with one list per class.

## Streaming long documents

```python
predictor = ocr_predictor(pretrained=True, page_chunk_size=32)
doc = DocumentFile.from_files("invoices/", lazy=True)
for page in predictor.stream(doc):  # yields pages as soon as processed
    print(page.render()[:80])
```

`on_error="skip"` (or a callable receiving `page_idx`, `error`) skips unreadable files instead of stopping the run.
