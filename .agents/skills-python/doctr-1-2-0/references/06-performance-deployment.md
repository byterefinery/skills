# Performance & deployment (docTR 1.2.0)

## GPU

Predictors are PyTorch modules; inputs move automatically:

```python
import torch
from doctr.models import ocr_predictor

device = torch.device("cuda" if torch.cuda.is_available() else "cpu")   # or "mps" on Apple Silicon
predictor = ocr_predictor(pretrained=True).to(device)
```

Applies to every predictor (detection, recognition, layout, table, formula, orientation).

## Half precision (GPU only)

```python
predictor = ocr_predictor(pretrained=True).cuda().bfloat16()  # recommended; needs Ampere+ (compute capability 8.0+)
# .half() for float16 on older GPUs
```

The CLI enables bfloat16 automatically on compatible GPUs (`--device cuda:0`).

## Batch sizes & call pattern

`det_bs` (pages, default 2) and `reco_bs` (word crops, default 128). Larger batches are faster on a GPU with free memory; lower them under OOM. Pass all pages of a document (or several documents) in **one call** so batches are full.

## Skip what you don't need

- Keep `assume_straight_pages=True` for upright documents (avoids orientation classifiers and rotated-box post-processing).
- With rotated documents, `disable_page_orientation=True` / `disable_crop_orientation=True` skip the light classifiers when you know the text is horizontal.
- Only enable `detect_layout`, `detect_tables`, `detect_formulas`, `detect_orientation`, `detect_language` when used. The formula model decodes LaTeX token by token — latency grows with formula length.
- Use lighter architectures (see 03-models.md).

## torch.compile

Compile the models first, then build the predictor with them:

```python
import torch
from doctr.models import fast_base, vitstr_small, ocr_predictor

predictor = ocr_predictor(
    torch.compile(fast_base(pretrained=True).eval()),
    torch.compile(vitstr_small(pretrained=True).eval()),
)
```

- First calls are slow while graphs compile — warm up before measuring.
- `master` recognition does not support compilation yet; only the default `inductor` backend is officially supported.
- Orientation classifiers can be compiled too (see `doctr.models.classification` factories) when rotated-document mode is used.

## CPU inference

PyTorch uses all cores by default; limit per worker with `torch.set_num_threads(n)` when sharing a machine. For the smallest footprint, export to ONNX and run with OnnxTR (optionally 8-bit quantized).

## Environment variables

| Variable | Default | Effect |
|---|---|---|
| `DOCTR_CACHE_DIR` | `~/.cache/doctr` | Where downloaded weights (`models/`) and datasets (`datasets/`) are stored |
| `DOCTR_MULTIPROCESSING_DISABLE` | unset | `TRUE` disables the thread pools used for data processing (e.g. where `/dev/shm` is not writable) |

Logging goes through the standard `logging` module under the `doctr` logger.

## Offline use

Populate the cache on a connected machine (instantiating predictors downloads weights), then copy the cache directory to the offline machine. Or load weight files from any path with `model.from_pretrained("path/to/weights.pt")`.

## AWS Lambda

The runtime only allows writing to `/tmp` and lacks shared memory:

```bash
DOCTR_MULTIPROCESSING_DISABLE=TRUE
DOCTR_CACHE_DIR=/tmp/doctr
```

Package weights in the container image or a layer to avoid downloading at every cold start.

## Docker

Images on `ghcr.io/mindee/doctr`, GPU-ready (CUDA 12.2; host must be ≥ 12.2). Tag scheme: `<deps>-py<python_version>-<doctr_version|YYYY-MM>` where `<deps>` is `torch` or `torch-viz-html-contrib`.

```bash
docker run -it --gpus all ghcr.io/mindee/doctr:<tag> bash
docker build -t doctr .   # build locally; --build-arg FRAMEWORk=... PYTHON_VERSION=... DOCTR_VERSION=...
```

## FastAPI template & demo app

The repo's `api/` folder is a FastAPI app exposing docTR over HTTP (Docker + uv): routes `POST /detection`, `POST /recognition`, `POST /ocr`, `POST /kie`; multipart files (`application/pdf`, `image/jpeg`, `image/png`) plus architecture query params; Swagger at `/docs`.

```python
import requests
params = {"det_arch": "fast_base", "reco_arch": "crnn_vgg16_bn"}
with open("invoice.pdf", "rb") as f:
    files = [("files", ("invoice.pdf", f.read(), "application/pdf"))]
print(requests.post("http://localhost:8080/ocr", params=params, files=files).json())
```

The `demo/` Streamlit app (also on Hugging Face Spaces) lets you upload a document, pick models, and inspect segmentation maps, words and the reconstructed page. `scripts/analyze.py <file>` is a quick terminal analysis of one PDF/image.
