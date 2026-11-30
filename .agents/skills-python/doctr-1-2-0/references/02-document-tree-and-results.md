# Document tree, results & exports (docTR 1.2.0)

## The tree

```
Document
└── pages: list[Page]                    # one per input page; .dimensions (height, width), .page (image array)
    ├── blocks: list[Block]              # groups of lines
    │   ├── lines: list[Line]            # words read together
    │   │   └── words: list[Word]        # .value, .confidence, .geometry, .objectness_score
    │   └── artefacts: list[Artefact]    # non-textual elements
    ├── layout: list[LayoutElement]      # with detect_layout=True; .type, .confidence, .geometry
    ├── tables: list[Table]              # with detect_tables=True; .num_rows, .num_cols, .cells
    └── formulas: list[Formula]          # with detect_formulas=True; .value (LaTeX), .confidence
```

Every element has `.render()` (text) and `.export()` (JSON-serializable dict). KIE results use `KIEDocument` with `page.predictions`, a dict of class name → list of `Prediction`.

## Flat word iteration

```python
def iter_words(document):
    for page_idx, page in enumerate(document.pages):
        for block in page.blocks:
            for line in block.lines:
                for word in line.words:
                    yield page_idx, word

doubtful = [(i, w.value, w.confidence) for i, w in iter_words(result) if w.confidence < 0.5]
```

## Coordinates

Geometries are relative to the page size (0..1), origin top-left. `page.dimensions` is `(height, width)`:

```python
height, width = page.dimensions
(xmin, ymin), (xmax, ymax) = word.geometry
x0, y0 = int(xmin * width), int(ymin * height)
x1, y1 = int(xmax * width), int(ymax * height)
word_image = page.page[y0:y1, x0:x1]  # crop from the page image
```

With `assume_straight_pages=False`, geometry is a `(4, 2)` polygon: `np.asarray(word.geometry) * np.array([width, height])`.

## Exports

| Format | Method | Output | Best for |
|---|---|---|---|
| Plain text | `result.render()` | `str` | search, NLP, LLM prompts |
| JSON | `result.export()` | `dict` | storing every word with geometry |
| Markdown | `result.export_as_markdown()` | `str` | LLMs, RAG pipelines |
| AsciiDoc | `result.export_as_asciidoc()` | `str` | technical docs toolchains |
| HTML | `result.export_as_html()` | `str` | web display |
| hOCR (XML) | `result.export_as_xml()` | `list[tuple[bytes, ElementTree]]`, one per page | searchable PDFs, OCR interop |

Dispatcher by name: `result.export_as("markdown" | "asciidoc" | "html" | "text" | "json" | "xml")`.

Useful options (Markdown/AsciiDoc/HTML): `escape` (markup escaping, on), `include_furniture` (headers/footers/footnotes, on), `page_break` (`---` / `<<<` / `<hr>`), `direction` (`auto`, `ltr`, `rtl`, `ttb-rtl`, `ttb-ltr`).

Structure of Markdown/HTML exports depends on detection: without layout, blocks become paragraphs; with `detect_layout=True`, titles/section headers become headings and list items become lists; with `detect_tables=True`, real tables (HTML keeps rowspan/colspan); with `detect_formulas=True`, display math (`$$...$$`).

### Figures in exports

With the layout model running, figure regions render per the `images` argument: `"placeholder"` (default, a comment), `"none"`, `"embedded"` (base64 data URI, self-contained), or `"referenced"` (crops written to a directory). `FigureEncoder("referenced", image_dir="assets")` also sets format (`png`, `jpg`, `webp`), quality, padding and `path_prefix`. Once a figure carries its pixels, the text recognized inside it is left out of the export.

### hOCR

```python
for page_idx, (xml_bytes, xml_tree) in enumerate(result.export_as_xml()):
    with open(f"page_{page_idx + 1}.hocr", "wb") as f:
        f.write(xml_bytes)
```

hOCR is one file per page; feeds tools like OCRmyPDF and hocr-tools.

## Reading order

All exports share one linearization: follows columns of multi-column layouts, infers reading direction from text (RTL for Arabic/Hebrew), uses layout regions when available. `result.pages[0].items_in_reading_order(include_figures=True)` yields page elements in that order for custom exporters. JSON export follows reading order by default (`export(reading_order=False)` keeps detection order).

## Tables → pandas / cells

```python
table = result.pages[0].tables[0]
print(table.num_rows, table.num_cols)   # grid dimensions
grid = table.to_grid()                  # dense list of rows; spanning cell value at top-left position
df = pd.DataFrame(grid[1:], columns=grid[0])

for cell in table.cells:                # TableCell objects
    print(cell.value, (cell.row_start, cell.row_end), (cell.col_start, cell.col_end), cell.geometry)
```

`TableCell` also has `row_span`, `col_span`, `confidence` (mean word confidence) and `objectness_score` (`None` for cells made from words).

## Save & reload

```python
import json
from doctr.io import Document

json.dump(result.export(), open("invoice.json", "w"))
restored = Document.from_dict(json.load(open("invoice.json")))
# page images are not in the export; pass them back: Document.from_dict(data, pages=pages)
```

## Visualization

- `result.show()` — interactive overlay (needs `viz` extra); hover a box to see word + confidence. `display_layout=False` hides layout regions.
- Headless: `doctr.utils.visualization.visualize_page(page.export(), page.page, interactive=False)` returns a Matplotlib figure you can `savefig`.
- `result.synthesize()` — redraws recognized words on blank pages (one image per page) to eyeball what was read where.
