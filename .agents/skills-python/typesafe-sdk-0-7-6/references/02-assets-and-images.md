# Assets and images

Currently the only asset kind is `Image` (`Asset` is a type alias for it). Images can be passed per call via `system_one(assets=...)` or attached to a client for a block via `attach_assets`.

## Creating an Image

```python
from pathlib import Path
from typesafe_sdk import Image

Image(Path("photos/product.png"))          # path-like
Image(raw_bytes)                           # any Buffer: bytes, bytearray, memoryview, mmap, NumPy array
Image.from_base64(b64_text)               # base64 text; wrapped-line whitespace is ignored
Image.from_pil(pil_image, format="jpeg")   # requires the `pil` extra
Image(memoryview(container)[offset : offset + length])  # slice of a larger buffer, no copy first
```

- `from_base64` raises `TypeSafeError` on empty or invalid base64.
- `from_pil` saves with Pillow defaults except JPEG quality 95; JPEG cannot store transparency or palettes — pass `format="png"` for RGBA or P mode images.

## Referencing images in content

- `str(image)` is the unique reference (`<image:uuid-hex>`). Embed it in state or question text with an f-string.
- `system_one(assets={alias: image})` — the alias string is replaced by the asset wherever it appears as or inside a string in `state`, question instructions, or criteria. Aliases must be nonempty strings; the same image under several aliases resolves once.
- `with client.attach_assets(image_or_list):` — for calls made inside the block, any attached asset whose `str()` reference appears in the request is sent. Outside the block the reference means nothing.
- The SDK only sends assets that are attached, passed in `assets`, or placed directly in the content. A reference to any other asset is sent as plain text, silently — no error.
- An `Image` placed directly in `state` (e.g. `state=image`) works without an alias.

## Loading and buffering semantics

- An `Image` is read and validated once, on first use, and the resolution is cached — every later request reuses it.
- Non-`bytes` buffers (bytearray, memoryview, mmap, shaped arrays) are copied into memory once on first use; the original can be mutated or closed afterwards.
- Passing a `str` raises `TypeSafeError` ("pass image file bytes or a path, or use Image.from_base64"); empty data and unreadable paths raise `TypeSafeError` too, with the failing alias named when passed via `assets`.
- Content type is detected from the file signature (PNG, JPEG); unrecognized images are still sent, labeled `application/octet-stream` — the API detects the real format itself.

## Where asset errors surface

- Pre-send validation failures (bad alias, unreadable file, empty data) raise `TypeSafeError` from the call itself, before any HTTP request.
- Vision questions over images require a vision-language model; the model choice is yours — see `client.models.list()` for what your account can use.
