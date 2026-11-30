# Model zoo (docTR 1.2.0)

All architectures have pretrained weights. Any detection + recognition pair works in `ocr_predictor(det_arch=..., reco_arch=...)`. Names or model instances both accepted.

## Choosing

| Goal | Detection | Recognition |
|---|---|---|
| Good default (accurate, runs on CPU) | `fast_base` | `crnn_vgg16_bn` |
| Maximum speed (CPU, edge, high volume) | `fast_tiny`, `db_mobilenet_v3_large` | `crnn_mobilenet_v3_small`, `viptr_tiny` |
| Maximum accuracy (ideally GPU) | `db_resnet50`, `fast_base` | `parseq`, `vitstr_base`, `master` |

Benchmarks are a starting point — compare a few combinations on a sample of your own documents.

## Text detection

All predict a segmentation map, then boxes; all support straight and rotated boxes (`assume_straight_pages=False`). Input shape (1024, 1024, 3). Benchmarks: recall/precision on FUNSD and CORD, sec/it at batch 1.

| Architecture | # params | FUNSD rec./prec. | CORD rec./prec. | sec/it |
|---|---:|---:|---:|---:|
| `db_resnet34` | 22.4 M | 82.76 / 76.75 | 89.20 / 71.74 | 0.8 |
| `db_resnet50` | 25.4 M | 83.56 / 86.68 | 92.61 / 86.39 | 1.1 |
| `db_mobilenet_v3_large` | 4.2 M | 82.69 / 84.63 | **94.51** / 70.28 | 0.5 |
| `linknet_resnet18` | 11.5 M | 81.64 / 85.52 | 88.92 / 82.74 | 0.6 |
| `linknet_resnet34` | 21.6 M | 81.62 / 82.95 | 86.26 / 81.06 | 0.7 |
| `linknet_resnet50` | 28.8 M | 81.78 / 82.47 | 87.29 / 85.54 | 1.0 |
| `fast_tiny` | 13.5 M (8.5 M) | 84.90 / 85.04 | 93.73 / 76.26 | 0.7 (0.4) |
| `fast_small` | 14.7 M (9.7 M) | **85.36** / 86.68 | 94.09 / 78.53 | 0.7 (0.5) |
| `fast_base` (default) | 16.3 M (10.6 M) | 84.95 / **86.73** | 94.39 / 85.36 | 0.8 (0.5) |

Families: DBNet (`db_*`), LinkNet (`linknet_*`), FAST (`fast_*`). FAST models are reparameterized by the predictors for inference (parenthesized values).

## Text recognition

Input shape (32, 128, 3) — crops resized to 32 px high. Benchmarks: word accuracy on FUNSD/CORD crops (exact match), sec/it at batch 64.

| Architecture | Decoding | # params | FUNSD exact | CORD exact | sec/it |
|---|---|---:|---:|---:|---:|
| `crnn_vgg16_bn` (default) | CTC | 15.8 M | 88.21 | 95.47 | 0.6 |
| `crnn_mobilenet_v3_small` | CTC | 2.1 M | 87.25 | 93.91 | **0.05** |
| `crnn_mobilenet_v3_large` | CTC | 4.5 M | 87.38 | 94.46 | 0.08 |
| `master` | Transformer | 58.7 M | **88.57** | **95.73** | 2.7 |
| `sar_resnet31` | Attention | 55.4 M | 88.10 | 94.83 | 4.9 |
| `vitstr_small` | Parallel | 21.4 M | 88.00 | 95.40 | 1.4 |
| `vitstr_base` | Parallel | 85.2 M | 88.33 | 95.32 | 3.6 |
| `parseq` | Permuted autoregressive | 23.8 M | 88.53 | 95.56 | 1.5 |
| `viptr_tiny` | CTC | 3.2 M | 86.03 | 93.08 | 0.08 |

## Layout, table structure, formula

| Task | Architecture | Default | Enable via |
|---|---|---|---|
| Layout analysis (11 classes: Title, Section-header, Text, List-item, Caption, Footnote, Formula, Table, Picture, Page-header, Page-footer) | LW-DETR | `lw_detr_s` | `detect_layout=True`, `layout_arch=...` |
| Table structure recognition | TableCenterNet | `tablecenternet` | `detect_tables=True` |
| Formula recognition (LaTeX output) | FormulaNet | `formulanet` | `detect_formulas=True` |

## Orientation classifiers

Lightweight MobileNetV3, loaded automatically when needed:

| Factory | Predicts |
|---|---|
| `page_orientation_predictor()` | Page orientation among 0°, 90°, 180°, 270° |
| `crop_orientation_predictor()` | Word crop rotation among 0°, 90°, 180°, 270° |

## End-to-end benchmark (detection + recognition pairs)

Word counts as correct when both localized and transcribed. Recall/precision on FUNSD and CORD:

| Pair | FUNSD rec./prec. | CORD rec./prec. |
|---|---:|---:|
| `db_resnet50` + `crnn_vgg16_bn` | 73.37 / 76.11 | 84.80 / 79.09 |
| `db_resnet50` + `master` | **73.90** / **76.66** | 85.84 / 80.07 |
| `db_resnet50` + `vitstr_small` | 73.06 / 75.79 | **85.95** / **80.17** |
| `db_resnet50` + `parseq` | 73.52 / 76.27 | 85.91 / 80.13 |

## Vocabularies

A recognition model can only output characters from its training vocabulary. Pretrained models use `french` (Latin with common Western European accents, digits, punctuation, currency symbols). docTR ships 100+ vocabularies in `doctr.datasets.VOCABS`:

```python
from doctr.datasets import VOCABS
print(VOCABS["german"][-8:])   # äöüßÄÖÜẞ
# combine: VOCABS["german"] + VOCABS["polish"]; dedupe with "".join(dict.fromkeys(...))
```

Vocabularies are plain strings; building blocks like `digits`, `punctuation`, `currency` are included. For other languages: restrict a model with a whitelist, use a community model (e.g. multilingual PARSeq), or train your own. Check a model's vocab with `predictor.model.cfg["vocab"]`.

## Standalone predictors

All take a list of `(H, W, 3)` uint8 RGB arrays (or a lazy page source / iterable) and return one result per image; all accept `pretrained=True` and expose `.model` (a plain PyTorch module with `.cfg`).

| Predictor | Input | Output per image |
|---|---|---|
| `detection_predictor("fast_base")` | Pages | `{class_name: array of boxes + scores}` — straight `(N, 5)`: xmin, ymin, xmax, ymax, score; rotated `(N, 5, 2)` |
| `recognition_predictor("crnn_vgg16_bn")` | Word crops (one word per image) | `(text, confidence)` |
| `layout_predictor("lw_detr_s")` | Pages | `{"class_names", "boxes" (N,4), "scores"}` |
| `table_predictor("tablecenternet")` | Table images | `{"cells", "num_rows", "num_cols"}`; cells have geometry, score, row/col start/end. `predictor.predict_regions(pages, regions, word_boxes)` assigns words to cells from layout regions |
| `formula_predictor("formulanet")` | Formula images (margins included) | `(latex, confidence)`; also `predict_regions(pages, regions)` |
| `page_orientation_predictor()` / `crop_orientation_predictor()` | Pages / word crops | `(class_idxs, angles, probs)` |

Long inputs are processed chunk by chunk (`chunk_size` default: 32 for detection/layout/table/page-orientation, 1024 for recognition/crop-orientation, 128 for formula) with the next chunk decoded in a background thread. `detection_predictor(..., return_maps=True)` also returns segmentation maps.
