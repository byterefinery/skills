---
name: doctr-1-2-0
description: >
  docTR 1.2.0 — open-source OCR toolkit powered by PyTorch (python-doctr). Use for
  OCR on PDFs, images or web pages; extracting text with bounding boxes and confidence;
  layout analysis; table structure recognition (to pandas); formula recognition as LaTeX;
  rotated/skewed document handling; key information extraction (KIE); exporting to JSON,
  Markdown, HTML, AsciiDoc, hOCR; training custom detection/recognition/layout/table/formula
  models. Triggers on docTR, doctr, python-doctr, OCR, ocr_predictor, kie_predictor,
  DocumentFile, layout analysis, table recognition, formula LaTeX, rotated page OCR,
  hOCR export, doctr-cli.
license: Apache-2.0
compatibility: >
  Python 3.11+. Installs PyTorch as backend. Extras; viz (matplotlib, mplcursors) for
  show(); html (weasyprint, needs system Pango) for from_url; contrib (onnxruntime) for
  artefact detection. Pretrained weights download on first use to ~/.cache/doctr
  (DOCTR_CACHE_DIR). GPU optional; bfloat16 needs Ampere+ (compute capability 8.0+).
metadata:
  tags:
    - python
    - ocr
    - computer-vision
    - pytorch
    - document-processing
---

# doctr 1.2.0

## Overview

docTR is an open-source OCR library (Mindee, maintained by t2k GmbH), powered by PyTorch. End-to-end OCR is a two-stage pipeline: **text detection** (localize words) then **text recognition** (read each word crop). Optional stages plug into the same pipeline: orientation handling, layout analysis, table structure recognition, and formula recognition as LaTeX.

**Core API:**
- **`DocumentFile`** — load pages from PDF (`from_pdf`), images (`from_images`), web URLs (`from_url`, needs `html` extra), or mixed sources/folders (`from_files`). Returns a list of `(H, W, 3)` RGB uint8 NumPy arrays. `lazy=True` gives a page source for long documents (bounded memory).
- **`ocr_predictor()`** — end-to-end pipeline; returns a `Document` tree (Page → Block → Line → Word) plus optional `page.layout`, `page.tables`, `page.formulas`.
- **`kie_predictor()`** — key information extraction with multi-class detection; predictions grouped by class per page.
- **Standalone predictors** — `detection_predictor`, `recognition_predictor`, `layout_predictor`, `table_predictor`, `formula_predictor`, `page_orientation_predictor`, `crop_orientation_predictor`.
- **`doctr-cli`** — command-line entry point, format inferred from output extension.

**Default architectures:** detection `fast_base`, recognition `crnn_vgg16_bn` (trained on the `french` vocabulary). Always pass `pretrained=True` unless loading your own weights — without it models are randomly initialized.

## Usage

```python
from doctr.io import DocumentFile
from doctr.models import ocr_predictor

predictor = ocr_predictor(pretrained=True)  # build once, reuse for all documents
pages = DocumentFile.from_pdf("report.pdf")
result = predictor(pages)

print(result.render())                    # plain text in reading order
json_output = result.export()             # nested dict, JSON-ready
markdown = result.export_as_markdown()    # or export_as_html / _asciidoc / export_as_xml (hOCR)
```

**Layout, tables & formulas** — enable the layout model to get structure:

```python
predictor = ocr_predictor(pretrained=True, detect_tables=True, detect_formulas=True)
result = predictor(pages)

for table in result.pages[0].tables:      # Table objects with row/column grid
    print(table.num_rows, table.num_cols, table.to_grid())  # to_grid -> dense string grid
for formula in result.pages[0].formulas:  # Formula objects
    print(formula.value)                  # LaTeX source

# tables -> pandas
import pandas as pd
grid = result.pages[0].tables[0].to_grid()
df = pd.DataFrame(grid[1:], columns=grid[0])
```

**Rotated documents:**

| Situation | Options |
|---|---|
| Upright pages, horizontal text (default) | `assume_straight_pages=True` — fastest |
| Skewed/rotated pages, want straight boxes out | `straighten_pages=True` |
| Any orientation, multiple box directions | `assume_straight_pages=False` (geometries become 4-point polygons) |
| Polygons in, rectangles out | `assume_straight_pages=False, export_as_straight_boxes=True` |
| Only want to know each page's rotation | `detect_orientation=True` → `page.orientation` |

**CLI:**

```bash
doctr-cli --input_path invoice.pdf --output invoice.json
doctr-cli --input_path report.pdf --detect_tables --output report.md
doctr-cli --input_path skewed.pdf --straighten_pages --output skewed.txt
```

## References

- [01-predictor-options](references/01-predictor-options.md) — all `ocr_predictor` keyword options, detection thresholds, confidence aggregation, whitelist, hooks
- [02-document-tree-and-results](references/02-document-tree-and-results.md) — navigating the Document tree, coordinates, pixel conversion, exports (JSON/Markdown/HTML/hOCR), figures, visualization, save/reload
- [03-models](references/03-models.md) — detection/recognition/layout/table/formula architecture names, benchmarks, choosing architectures, vocabularies
- [04-loading-documents](references/04-loading-documents.md) — DocumentFile sources, lazy page sources for long documents, streaming results, mixing sources
- [05-kie-and-training](references/05-kie-and-training.md) — KIE predictor, training custom models (data formats, reference scripts), loading checkpoints
- [06-performance-deployment](references/06-performance-deployment.md) — GPU/half precision, batch sizes, torch.compile, env vars, offline cache, Docker, FastAPI template

## Gotchas

- **Create the predictor once and reuse it** — building loads (and downloads) models. One call over a list of pages is faster than one call per page; batching uses `det_bs`/`reco_bs`.
- **All geometries are relative coordinates in [0, 1]**, origin top-left: straight boxes are `((xmin, ymin), (xmax, ymax))`; with `assume_straight_pages=False` they are `(4, 2)` polygons. `page.dimensions` is `(height, width)` — multiply x by width and y by height to get pixels.
- **Table words are removed from `page.blocks`** when `detect_tables=True`, so the same text is not returned twice; read them via `page.tables` or an export. Same for formula regions with `detect_formulas=True`.
- **`ignore_regions` requires the layout model** — enable `detect_layout=True` (or `detect_tables`/`detect_formulas`), otherwise nothing is masked.
- **Recognition vocabularies have no space character** — the standalone recognition predictor reads one word per crop; use the OCR predictor for lines/pages. Pretrained models use the `french` vocabulary; restrict output with `add_whitelist(predictor, [VOCABS["german"]])` (a whitelist can only restrict, never add characters).
- **NumPy inputs must be RGB uint8, 3 channels** — OpenCV loads BGR (`cv2.cvtColor(img, cv2.COLOR_BGR2RGB)`); stack grayscale to 3 channels.
- **Multi-frame TIFFs are read as a single image (first frame)** — split into frames first if needed.
- **PDFs are always OCR'd on rendered pages**, even when a text layer exists; `scale=1` is 72 dpi, default `scale=2` (144 dpi).
- **Half precision (`bfloat16()`/`.half()`) only works on GPU**; the CLI enables bfloat16 automatically on compatible GPUs. `torch.compile` is not supported for the `master` recognition architecture.
- **KIE out of the box behaves like OCR** — pretrained detection models only know the `words` class; KIE's value comes from a detection model trained on your own classes.
- **Pretrained weights are not in the package** — downloaded on first use to `~/.cache/doctr`; set `DOCTR_CACHE_DIR` to relocate (offline: populate cache on a connected machine and copy it).
