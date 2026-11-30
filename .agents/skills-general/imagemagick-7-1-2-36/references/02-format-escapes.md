# ImageMagick 7.1.2-36 percent escapes

Percent escapes access image metadata in options that print formatted strings, e.g. `-format`, `-print`, and `montage -label`. Example:

```bash
$ magick identify -format "%m:%f %wx%h" bird.miff
MIFF:bird.miff 512x480
```

## Lookup order

When you request `%[key]`, the key is resolved in this order until a match is found:

1. Special prefixes — `artifact:`, `option:`, `exif:`, `fx:` (including globs like `exif:*`, `artifact:*`).
2. If `key` is a glob pattern (no known prefix), search the free-form properties table.
3. Special image attribute names (width, height, depth, …).
4. Free-form properties, then artifacts, then options.
5. No match — the escape is replaced with an empty string (possibly with a warning).

Long-name forms are case-insensitive. Artifacts and options are the two ways to override the search order with explicit prefixes: `%[artifact:setting]`, `%[option:setting]`.

Escapes work even with no image in the container — a blank image is created for the calculation, e.g. `magick -print "%[fx:.8765/3.14]" null: null:`.

## Short-form escapes

| Escape | Description |
|---|---|
| `%b` | File size of image read in |
| `%c` | Comment meta-data property |
| `%d` | Directory component of path |
| `%e` | Filename extension or suffix |
| `%f` | Filename (including suffix) |
| `%g` | Layer canvas page geometry (equivalent to `%Wx%H%X%Y`) |
| `%h` | Current image height in pixels |
| `%i` | Image filename (becomes the output filename for `info:`) |
| `%k` | Calculated — number of unique colors |
| `%l` | Label meta-data property |
| `%m` | Image file format (file magic) |
| `%n` | Number of images in current image sequence, reported once per frame |
| `%o` | Output filename (used for delegates) |
| `%p` | Index of image in current image list |
| `%q` | Quantum depth (compile-time constant) |
| `%r` | Image class and colorspace |
| `%s` | Scene number |
| `%t` | Filename without directory or extension |
| `%u` | Unique temporary filename (used for delegates) |
| `%w` | Current width in pixels |
| `%x` / `%y` | X / Y resolution (density) |
| `%z` | Image depth |
| `%A` | Transparency channel state — Undefined, Blend, Copy, or Update |
| `%B` | File size of image read in, bytes |
| `%C` | Image compression type |
| `%D` | Image GIF dispose method |
| `%G` | Original image size (`%wx%h`, before any resizes) |
| `%H` | Page (canvas) height |
| `%N` | Number of images in current image sequence, reported once per sequence |
| `%O` | Page (canvas) offset (`%X%Y`) |
| `%P` | Page (canvas) size (`%Wx%H`) |
| `%Q` | Image compression quality (0 = default) |
| `%T` | Image time delay (centi-seconds) |
| `%U` | Image resolution units |
| `%W` | Page (canvas) width |
| `%X` / `%Y` | Page (canvas) X / Y offset (including sign) |
| `%@` | Calculated — trim bounding box, without actually trimming |
| `%#` | Calculated — signature hash of image values |
| `%%` | Literal percent sign |

## Notes

- Every short form also has a long form in braces: `%[f]` ≡ `%f`.
- **Short-form escapes are NOT expanded when the percent follows a digit** — `10%x10` does not expand `%x`. Use the long form `10%[x]10` when the `%` is meant to expand after a number.
- Calculated attributes (`%k`, `%@`, `%#`) can take a noticeable amount of time on large images.
