---
name: pandoc-3-14
description: Convert documents between 40+ markup and word-processing formats with pandoc 3.14 (Markdown, HTML, LaTeX, docx, EPUB, PDF, ODT, PPTX, and more), including PDF generation, citation rendering, and Lua filters. Use when the user needs to convert, extract, or transform documents from the command line.
license: GPL-2.0
compatibility: Requires pandoc 3.14 on PATH. PDF output additionally needs a LaTeX engine (default pdflatex) or an alternative --pdf-engine such as xelatex, lualatex, tectonic, wkhtmltopdf, weasyprint, context, groff, or typst.
metadata:
  tags:
    - cli
    - conversion
    - documents
    - markdown
---

# pandoc 3.14

Pandoc is a universal markup converter — a Haskell library and a command-line tool built from readers (parse input into a native AST) and writers (render the AST to the target format). Pandoc's extended Markdown is the pivot format, with syntax for tables, footnotes, citations, math, and metadata blocks. Because the intermediate AST is less expressive than many input formats, conversions from expressive formats can be lossy: pandoc preserves structure, not formatting details like margin size.

## Overview

```
pandoc [options] [input-file]...
```

- No input files → reads stdin; output goes to stdout unless `-o FILE` is given.
- Formats guessed from file extensions; `--list-input-formats` and `--list-output-formats` print full lists.
- Common inputs: `markdown` (pandoc Markdown), `gfm`, `commonmark`, `rst`, `org`, `html`, `latex`, `docx`, `odt`, `epub`, `pptx`, `xlsx`, `ipynb`, `man`... Common outputs: `html`, `latex`, `context`, `typst`, `docx`, `odt`, `epub3`, `pptx`, `pdf`, `plain`, `gfm`, `beamer`, `rst`, `man`, `revealjs`...
- Extensions toggle individually by appending `+EXT`/`-EXT` to a format name (e.g. `-t html-smart+pipe_tables`); `--list-extensions=FORMAT` lists them.

## Usage

Basic conversions:

```bash
pandoc -f markdown -t latex hello.txt
pandoc -o output.html input.txt          # guessed from extensions
pandoc -s -o output.html input.txt       # standalone document (needs -s for head/body)
pandoc -f html -t markdown https://example.com    # absolute URI fetched over HTTP
```

Key options (full list in `pandoc --help`):

- **PDF** — `pandoc test.txt -o test.pdf` uses LaTeX by default. Choose the engine with `--pdf-engine=pdflatex|lualatex|xelatex|latexmk|tectonic|wkhtmltopdf|weasyprint|pagedjs-cli|prince|context|groff|pdfroff|typst`, and the intermediate format with `-t latex|context|html|ms|typst`. Pass engine flags via `--pdf-engine-opt=...`.
- **Table of contents** — `--toc` with optional `--toc-depth=N`; only takes effect with `-s`.
- **Headings** — `--shift-heading-level-by=N` shifts all heading levels (negative promotes; `-1` is right for documents that use a leading level-1 title plus level-2+ sections).
- **Citations** — `--citeproc --bibliography refs.bib --csl style.csl` (rendered references; default style `chicago-author-date`). `--natbib` or `--biblatex` for LaTeX.
- **Docx track changes** — `--track-changes=accept|reject|all` (docx reader only; `all` wraps insertions/deletions/comments in spans for scripting).
- **Filters** — `-F PROGRAM` (executable AST filter) and `-L SCRIPT.lua` (Lua filter); filters run on the intermediate AST.
- **Metadata and variables** — `-M KEY=VAL` / `--metadata-file=FILE` for input metadata; `-V KEY=VAL` for writer variables (templates). `--print-default-template=FORMAT` dumps the template to inspect variables.
- **Defaults files** — `--defaults FILE` (YAML or JSON) loads a reusable option set; files in the user-data-dir `defaults/` subdirectory work from anywhere (e.g. `pandoc --defaults letter`).
- **HTML extras** — `--embed-resources` (single file, no external dependencies), `--css URL`, `--section-divs`, `--number-sections`, `--top-level-division=section|chapter|part`, `--wrap=none`, `--self-contained` (deprecated).
- **Syntax highlighting** — `--syntax-highlighting=default|none|idiomatic|STYLE`; `--list-highlight-languages` and `--list-highlight-styles` list choices.
- **Multiple inputs** — files are concatenated (blank lines between) before parsing; use `--file-scope` to parse each file individually.
- **Untrusted input** — `--sandbox` limits reader/writer IO to files on the command line (note it does not limit filters or PDF generation).
- **Info** — `pandoc --version` also prints the user data directory; `pandoc --completion=bash|zsh|fish`.

Exit codes: 0 success; notable nonzero codes are 1 IO error, 6 option error, 43 PDF error, 64 parse error, 83 filter error, 84 Lua error, 99 resource not found. Check codes in scripts before trusting stdout.

## Gotchas

- **Format guessing is asymmetric** — stdin input is assumed `markdown` and stdout/unknown-extension output is assumed `html`. Pass `-f` and `-t` explicitly for any other combination; guessing only helps the markdown→html default path.
- **Binary formats never hit stdout** — `odt`, `docx`, `epub`, and `pdf` output are not written to stdout unless forced with `-o -`.
- **`--toc` silently does nothing without `-s`** — and it has no effect on `man`, `docbook`, or `jats` output.
- **Deprecated options** — `--base-header-level` → `--shift-heading-level-by=X` (where X = NUMBER − 1); `--no-highlight` → `--syntax-highlighting=none`; `--self-contained` → `--embed-resources --standalone`; `--highlight-style=STYLE` → `--syntax-highlighting=STYLE`.
- **Lossy conversions** — conversions from formats more expressive than pandoc's Markdown (docx, complex LaTeX) can drop elements; complex tables and fine-grained formatting may not survive a round trip.
- **Everything is UTF-8** — on non-UTF-8 locales, pipe through `iconv` (`iconv -t utf-8 input.txt | pandoc`).
- **PDF via LaTeX needs a real TeX install** — default engine is `pdflatex` and many CTAN packages (unicode-math, fontspec for xelatex/lualatex, booktabs, graphicx, ...) must be present, typically via TeX Live. To debug, emit the intermediate instead: `pandoc -s -o test.tex` and compile `test.tex` by hand.
- **3.14 data-file lookup** — set `PANDOC_DATA_DIRS` (absolute paths, `:` separated) to add directories searched for templates, filters, defaults files, metadata files, and CSL styles after the user data directory.
- **Metadata blocks vs `-M`** — YAML metadata blocks in the source and `--metadata-file` values can be overridden by `-M` on the command line; prefer one mechanism per document.
