# KIE predictor & training (docTR 1.2.0)

## KIE (key information extraction)

`kie_predictor` takes the same arguments as `ocr_predictor`, but its detection model can have multiple classes, so each detected box carries a *type* (`date`, `total`, `address`, ...). Output is a `KIEDocument`: per page, `page.predictions` maps class name → list of `Prediction` (word with value, confidence, geometry, crop_orientation).

```python
from doctr.io import DocumentFile
from doctr.models import kie_predictor

predictor = kie_predictor(det_arch="db_resnet50", reco_arch="crnn_vgg16_bn", pretrained=True)
result = predictor(DocumentFile.from_pdf("invoice.pdf"))

for class_name, predictions in result.pages[0].predictions.items():
    for prediction in predictions:
        print(class_name, prediction.value, prediction.confidence)
```

**Important:** pretrained detection models only know the `words` class — out of the box KIE behaves like OCR with a flat output. Its value comes from a detection model trained on your own classes.

### Using your own KIE classes

1. Annotate documents with one polygon list per class (multi-class detection format; docTR Labeler can help).
2. Train a multi-class detection model (`references/detection/train.py`).
3. Load it with its class names:

```python
from doctr.models import db_resnet50, kie_predictor

det_model = db_resnet50(pretrained=False, pretrained_backbone=False, class_names=["date", "total", "invoice_id"])
det_model.from_pretrained("path/to/checkpoint.pt")

predictor = kie_predictor(det_arch=det_model, reco_arch="crnn_vgg16_bn", pretrained=True)
dates = [p.value for p in result.pages[0].predictions["date"]]
```

`KIEDocument` offers the same tools as `Document`: `show()` (one color per class), `export()`, and all export formats. With KIE, hooks receive/return a dict with one box list per class.

## Training custom models

Training/evaluation/latency scripts live in the repo's `references/` folder (not the package):

```bash
git clone https://github.com/mindee/doctr.git && cd doctr
pip install -e . && pip install -r references/requirements.txt
```

All scripts share an interface: architecture as first argument, `--train_path` / `--val_path`, plus `--epochs`, `--batch_size`, `--lr`, `--pretrained` (start from pretrained weights — recommended for fine-tuning), `--name`, `--device`, `--output_dir`. Run any with `--help`.

### Data layout

One folder per split: `train_set/images/...` + `train_set/labels.json`. Coordinates are **absolute pixels**.

- **Detection**: per image `{"img_dimensions": [h, w], "img_hash": "<sha256>", "polygons": [[[x1,y1],...4 corners]]}`. Multi-class: `polygons` is a dict with one list per class; every class must appear in both splits (empty list allowed).
- **Recognition**: images are **word crops**; labels.json maps filename → transcription (UTF-8, no spaces, characters must be in the training vocabulary).
- **Layout**: like detection plus `"classes": [...]` aligned with polygons.
- **Table structure**: images of tables; `{"cells": [polygons], "logic": [[start_col, end_col, start_row, end_row]]}` (0-indexed, inclusive).
- **Formula**: images of formulas → LaTeX source without delimiters, e.g. `"\\frac{a}{b^{2}}"`. `build_vocab.py` extends the vocabulary with your labels' tokens.
- **Orientation**: no labels — a folder of upright images; the script generates rotated targets.

### Training commands

```bash
python references/detection/train.py db_resnet50 --train_path train --val_path val --epochs 5 --pretrained
# built-in datasets instead of local folders: --train_datasets FUNSD CORD --val_datasets FUNSD
# (available: CORD, FUNSD, IC03, IIIT5K, SVHN, SVT, SynthText — single-class only)

python references/recognition/train.py crnn_vgg16_bn --train_path train --val_path val --vocab german --epochs 5 --pretrained
# without datasets, trains on synthetic words generated from the vocabulary

python references/layout/train.py lw_detr_s --train_path train --val_path val --epochs 5
python references/table/train.py tablecenternet --train_path train --val_path val --epochs 5
python references/formula/train.py formulanet --train_path train --val_path val --epochs 5

python references/classification/train_orientation.py mobilenet_v3_small_page_orientation \
  --type page --train_path train --val_path val --epochs 5   # --type crop for word crops
```

Hardware: `--device` (CUDA index, `cuda:N`, `mps`, `cpu`; auto-picks CUDA → MPS → CPU). `--amp` enables mixed precision on CUDA (`--amp-dtype bfloat16` on Ampere+). Multi-GPU via torchrun: `torchrun --nproc_per_node=2 references/detection/train.py ... --backend nccl`. Apple Silicon: `PYTORCH_ENABLE_MPS_FALLBACK=1`.

Outputs: checkpoint `<name>.pt` in `--output_dir` plus `<name>.json` with run metadata (architecture, task settings, dataset hashes, arguments). `--wb` / `--clearml` for tracking; each task folder has `evaluate.py` and `latency.py`; `--push-to-hub` publishes to the Hugging Face Hub.

## Loading checkpoints into predictors

Every factory accepts a model **instance** instead of an architecture name; mix custom and pretrained freely. Build the architecture with the same settings as training (vocab, class names), then `from_pretrained`:

```python
from doctr.models import db_resnet50, crnn_vgg16_bn, ocr_predictor

det_model = db_resnet50(pretrained=False, pretrained_backbone=False)
det_model.from_pretrained("path/to/detection.pt", map_location="cpu")

reco_model = crnn_vgg16_bn(pretrained=False, pretrained_backbone=False, vocab=VOCABS["german"])  # must match training vocab
reco_model.from_pretrained("path/to/recognition.pt")

predictor = ocr_predictor(det_arch=det_model, reco_arch=reco_model, pretrained=True)  # pretrained=True still loads orientation classifiers when needed
```

`from_pretrained` accepts a local path or URL. The `<name>.json` next to the checkpoint records the settings needed to rebuild the model.
