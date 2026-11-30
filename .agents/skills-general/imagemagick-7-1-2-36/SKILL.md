---
name: imagemagick-7-1-2-36
description: Command-line image processing with ImageMagick 7.1.2 — convert formats, resize, crop, rotate, composite, adjust color, and render text with the magick tool, plus identify, montage, mogrify, composite, and compare subcommands. Use when editing, converting, or batch-processing image files from the shell or scripting image pipelines.
license: ImageMagick License (imagemagick.org/license)
compatibility: Requires the ImageMagick 7.1.2 command line (the magick binary), from a package manager or built from source
metadata:
  tags:
    - image-processing
    - cli
---

# imagemagick 7.1.2.36

## Overview

ImageMagick is a free, open-source suite for creating, editing, and converting bitmap images (JPEG, PNG, GIF, TIFF, PDF, and many more). This skill covers the 7.1.2 command line.

In v7, every tool is a subcommand of one `magick` binary; the standalone v6 names (`convert`, `mogrify`, …) are compatibility subcommands:

- `magick` — primary tool. Convert, resize, crop, blur, rotate, draw, composite
- `magick identify` — describe the format and characteristics of one or more images
- `magick mogrify` — batch edit. **Overwrites the source files in place**
- `magick montage` — tiled grid composite with optional frames and labels
- `magick composite` — overlap one image over another
- `magick compare` — mathematical and visual difference between two images
- `magick conjure` — MSL scripting interpreter. `magick stream` — raw pixel streaming
- `animate`, `display`, `import` — X11 animation, viewing, and screen capture

## Usage

### Command anatomy

```
magick [settings] input-file [operators] output-file
```

- **Settings** (e.g. `-background`, `-fill`, `-quality`) persist for the rest of the command line until overridden.
- **Operators** (e.g. `-resize`, `-crop`, `-rotate`) act immediately on the current image(s).
- **Parentheses** isolate an image stack. Operators inside `\( ... \)` do not affect images outside.
- One output filename at the end. Use `-write filename` (restore with `+write`) to branch a sequence to a second file.
- Line continuation is `\` on Linux, `^` on Windows.

```bash
$ magick input.png -quality 85 output.webp            # convert with compression
$ magick input.jpg -resize 800x600^ output.jpg        # resize, aspect preserved
$ magick a.jpg b.jpg +append out.jpg                  # stack images left to right
$ magick wand.gif \( wizard.gif -rotate 30 \) +append out.gif   # rotate inside a stack
```

### Geometry

| Syntax | Meaning |
|---|---|
| `scale%` | Scale width and height by the given percentage |
| `WxH` | Maximum values of width and height. Aspect ratio preserved |
| `WxH^` | Minimum values. Aspect ratio preserved (fills the box, overflows) |
| `WxH!` | Force exactly WxH. Aspect ratio ignored |
| `WxH>` | Shrink only if larger than the given bounds |
| `WxH<` | Enlarge only if smaller than the given bounds |
| `WxH+X+Y` | WxH with a pixel offset (adjusted by the current `-gravity`) |

### Common options

| Option | What it does |
|---|---|
| `-quality N` | Compression quality 1–100 for JPEG, WebP, HEIC (JPEG default 92, PNG 75). 90+ skips chroma downsampling |
| `-resize geom` | Resize. Offsets are ignored. `-gravity` has no effect |
| `-crop WxH+X+Y` | Cut out a rectangular region at offset X+Y |
| `-trim` | Remove edges matching the corner color (use `-fuzz` for near matches). `+repage` drops the leftover canvas |
| `-rotate degrees` | Paeth rotation. Empty corners are filled with the background color |
| `-gravity type` | `NorthWest, North, NorthEast, West, Center, East, SouthWest, South, SouthEast` — positions text and adjusts crop offsets |
| `-level B,W[,gamma]` | Contrast stretch, e.g. `10,90` or `2%,98%,0.5` |
| `-modulate B,S,H` | Brightness, saturation, hue as percentages. 100 = no change |
| `-colors N` | Reduce to at most N colors |
| `-transparent color` | Make the color transparent (with `-fuzz` for near matches). `+transparent` inverts the match |
| `-opaque color` | Replace the color with the current `-fill` color |
| `-fuzz distance{%}` | Treat colors within this distance as equal |
| `-draw 'primitive'` | Draw shapes or text (uses `-fill`, `-stroke`, `-font`, `-pointsize`, `-gravity`) |
| `-compose op` | Set the composition operator used by `-composite` and related operators |
| `-append` / `+append` | Join the image sequence top-to-bottom / left-to-right |
| `-strip` | Remove profiles, comments, and metadata chunks |
| `-density WxH` | Resolution in DPI. Controls rasterization when reading vector formats (PDF, SVG, WMF) |
| `-set key value` | Set an attribute or property on the current sequence |
| `-list type` | Print supported arguments (format, font, identify, …). `-version` prints the version |

### Inspect and batch

```bash
$ magick identify in.jpg                          # one-line summary
$ magick identify -verbose in.jpg                 # full detail incl. per-channel statistics
$ magick -list format                             # supported image formats
$ magick mogrify -resize 50% rose.jpg             # batch edit. OVERWRITES rose.jpg
$ magick mogrify -format jpg *.png                # batch convert to .jpg

$ magick montage -geometry 120x120+4+4 -background '#336699' in*.png out.png
$ magick compare -metric rmse a.png b.png diff.png
$ magick composite -gravity center logo.png photo.png out.png
```

`compare -metric` accepts NCC (default), RMSE, PSNR, MSE, and others. Exit status: 2 on error, 0 if the images are similar.

### Input and output tricks

- Built-in image sources: `pattern:checkerboard`, `canvas:none`, `logo:`, `rose:`. `-size WxH` sets the canvas for generated and raw images.
- Force a signature-less raw stream by prefixing the format: `-size 640x480 -depth 8 rgb:image image.png`.
- `-` reads/writes stdin/stdout. `info:` prints image metadata instead of pixels (pair with `-format` / `-verbose`).
- Multi-frame output: `+adjoin` forces one file per frame. Without it, ImageMagick appends the scene number to the filename (e.g. `out-0.png`, `out-1.png`).
- Filename globbing (`*.jpg`) works on all platforms.

## Gotchas

- **`mogrify` overwrites the input files.** Use `magick` with an output filename for anything that should produce a new file.
- **`-crop WxH` without an offset tiles the image** into WxH-sized crops and emits multiple images. Always pass `+X+Y` for a single region crop.
- **`-trim` and `-rotate` keep the virtual canvas** — the result still reports the old page size. Follow with `+repage` (or `-extent`) to make the change physical.
- **Quote `#` colors** — `-background '#336699'`; the shell interprets an unquoted `#`.
- **`-resize 800x600` is a maximum box, not an exact size.** To fill the box exactly, use `-resize 800x600^ -gravity center -extent 800x600`; use `800x600!` to distort instead.
- **Settings persist across the whole command line** — a `-fill red` set for one `-draw` still applies to the next. Reset with `-set` or `+set key`.
- **stdin/stdout streams need an explicit format** (`rgb:-`, `gif:-`) because there is no file extension to sniff.
- **v6 muscle memory** — the top-level v7 command is `magick`. Bare `magick input.jpg output.png` replaces `convert`, though `magick convert …` still parses via the compatibility sub-commands.
- **Security policy can silently block formats and delegates.** Distributions bundle a `policy.xml` (Open, Limited, Secure, Websafe profiles ship in `config/`). If a format or operation fails without an obvious error, check the policy first.

## References

- [01-cli-options](references/01-cli-options.md) — complete option list: image settings, image operators, image sequence operators
- [02-format-escapes](references/02-format-escapes.md) — percent escapes for filenames and property output
