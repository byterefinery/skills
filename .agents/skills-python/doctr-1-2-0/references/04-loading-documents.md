# Loading documents (docTR 1.2.0)

Predictors work on **pages**: a list of NumPy arrays of shape `(H, W, 3)`, RGB, uint8. `doctr.io.DocumentFile` reads sources into that format. Its methods return plain lists, so you can concatenate them.

## Sources

```python
from doctr.io import DocumentFile

DocumentFile.from_pdf("report.pdf")              # every page rendered to an image (pypdfium2)
DocumentFile.from_images("scan.jpg")             # one path -> one-page doc; list of paths -> multi-page
DocumentFile.from_url("https://example.com")     # web page printed to PDF via WeasyPrint (needs `html` extra)
DocumentFile.from_files(["a.pdf", "b.png", "scans/"])  # any mix of PDFs, images, folders, URLs; folders expanded sorted by name
```

- **PDF**: `scale=1` is 72 dpi, default `scale=2` (144 dpi); raise for small print. Encrypted: `password="..."`. Raw bytes work (`from_pdf(f.read())`). Pages are always OCR'd on the rendered image, even if a text layer exists.
- **Images**: any OpenCV format (PNG, JPEG, TIFF, BMP, WebP). Multi-frame TIFF reads only the first frame — split into frames first and pass NumPy arrays.
- **Raw bytes** work for images too.
- **NumPy arrays directly**: pass a list of arrays to the predictor; ensure RGB (OpenCV is BGR), uint8, 3 channels.

## Long documents & large collections: lazy page sources

Every page of a list is decoded in memory (~6 MB per A4 page at scale=2). `lazy=True` returns a **page source** that behaves like a list (`len`, indexing, slicing, iteration) but decodes pages on demand:

```python
predictor = ocr_predictor(pretrained=True)
doc = DocumentFile.from_pdf("1000_pages.pdf", lazy=True)   # only the first page rendered on access
result = predictor(doc)                                     # one call, bounded memory
```

The predictor processes a page source chunk by chunk (`page_chunk_size`, 32 default), decoding the next chunk in a background thread. `result.pages[i].page` re-renders from the source on access (so `show()` keeps working); pages transformed by `straighten_pages=True` keep their image in memory instead.

- A page source holds no open file between accesses; if an input file is moved/deleted, accessing a page's image raises `FileNotFoundError`. For many random accesses to one PDF, use `with DocumentFile.from_pdf(..., lazy=True) as doc: ...`.
- `doc.locate(page_idx)` → `(source_idx, page_idx_in_source)`; consecutive images (e.g. a folder) are grouped into one source.
- Unreadable files are reported at source creation (`PageDecodeError`, a `ValueError`, naming the file). Pass `on_error="skip"` to `from_files` and/or the predictor to skip instead of stop.

Source classes: `PDFSource` (scale, password, rgb_mode), `ImageSource` (files, folders, bytes), `ConcatSource` (concatenation; also obtained with `+`).

## Streaming results

```python
with open("result.txt", "w") as f:
    for page in predictor.stream(doc):      # yields pages one by one as processed
        f.write(f"--- page {page.page_idx + 1} ---\n{page.render()}\n")
```

`stream()` accepts `on_error="skip"` or a callable `(page_idx, error)`. `page_idx` is always the index in the whole input.

## Low-level readers

| Function | Reads |
|---|---|
| `doctr.io.read_pdf` | PDF → list of arrays (`scale`, `password`, `rgb_mode`) |
| `doctr.io.read_img_as_numpy` | one image → array (optionally resized) |
| `doctr.io.read_img_as_tensor` | one image → `torch.Tensor` |
| `doctr.io.decode_img_as_tensor` | image bytes → `torch.Tensor` |
| `doctr.io.read_html` | web page → PDF bytes |
