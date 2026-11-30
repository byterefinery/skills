# ImageMagick 7.1.2-36 CLI options

Complete option list for the `magick` command, as categorized in the bundled `magick.1` man page. Settings persist for the rest of the command line until overridden; operators act immediately; sequence operators work on the whole image stack. `+name` is the inverse/reset form of `-name` (e.g. `+adjoin`, `+set`, `+define`, `+profile`).

- [Image Settings](#image-settings)
- [Image Operators](#image-operators)
- [Image Sequence Operators](#image-sequence-operators)

## Image Settings

| Option | Description |
|---|---|
| `-adjoin` | Join images into a single multi-image file (default). `+adjoin` writes each image to a separate file |
| `-affine matrix` | Affine transform matrix |
| `-antialias` | Remove pixel aliasing |
| `-authenticate value` | Decrypt image with this password |
| `-background color` | Background color |
| `-bias value` | Add bias when convolving an image |
| `-blue-primary point` | Chromaticity blue primary point |
| `-bordercolor color` | Border color |
| `-caption string` | Assign a caption to an image |
| `-cdl filename` | Color correct with a color decision list |
| `-colors value` | Preferred number of colors in the image |
| `-colorspace type` | Alternate image colorspace |
| `-comment string` | Annotate image with comment |
| `-compose operator` | Set image composite operator |
| `-compress type` | Type of pixel compression when writing the image |
| `-decipher filename` | Decrypt pixels with a cipher key |
| `-define format:option=value` | Define one or more image format options. `+define key` removes one |
| `-delay centiseconds` | Display the next image after pausing |
| `-density geometry` | Horizontal and vertical density of the image (DPI) |
| `-depth value` | Image depth (bits per channel) |
| `-direction type` | Render text right-to-left or left-to-right |
| `-display server` | Get image or font from this X server |
| `-dispose method` | Layer disposal method |
| `-dither method` | Apply error diffusion |
| `-encipher filename` | Encrypt plain pixels to cipher pixels |
| `-encoding type` | Text encoding type |
| `-endian type` | Endianness (MSB or LSB) of the image |
| `-family name` | Render text with this font family |
| `-fill color` | Color to use when filling a graphic primitive |
| `-filter type` | Use this filter when resizing an image |
| `-flatten` | Flatten a sequence of images (alias for `-layers flatten`) |
| `-font name` | Render text with this font |
| `-format "string"` | Output formatted image characteristics |
| `-fuzz distance` | Colors within this distance are considered equal |
| `-gravity type` | Horizontal and vertical text placement |
| `-green-primary point` | Chromaticity green primary point |
| `-intent type` | Type of rendering intent when managing image color |
| `-interlace type` | Type of image interlacing scheme |
| `-interpolate method` | Pixel color interpolation method |
| `-kerning value` | Set the space between two letters |
| `-label string` | Assign a label to an image |
| `-limit type value` | Pixel cache resource limit |
| `-loop iterations` | Add Netscape loop extension to a GIF animation |
| `-mask filename` | Associate a mask with the image |
| `-matte` | Store matte channel if the image has one |
| `-mattecolor color` | Frame color |
| `-monitor` | Monitor progress |
| `-orient type` | Image orientation |
| `-origin geometry` | Image origin |
| `-page geometry` | Size and location of an image canvas (setting) |
| `-ping` | Efficiently determine image attributes |
| `-pointsize value` | Font point size |
| `-preview type` | Image preview type |
| `-quality value` | JPEG/MIFF/PNG compression level |
| `-quiet` | Suppress all warning messages |
| `-red-primary point` | Chromaticity red primary point |
| `-regard-warnings` | Pay attention to warning messages |
| `-repage geometry` | Size and location of an image canvas |
| `-sampling-factor geometry` | JPEG sampling factors |
| `-scene value` | Image scene number |
| `-seed value` | Seed a new sequence of pseudo-random numbers |
| `-size geometry` | Width and height of image (for generated/raw images) |
| `-statistic type geometry` | Replace a pixel with a statistic of neighboring pixels |
| `-stretch type` | Render text with this font stretch |
| `-stroke color` | Graphic primitive stroke color |
| `-strokewidth value` | Graphic primitive stroke width |
| `-style type` | Render text with this font style |
| `-synchronize` | Synchronize image to storage device |
| `-taint` | Declare the image as modified |
| `-texture filename` | Name of texture to tile onto the image background |
| `-tile-offset geometry` | Offset of a tiled texture |
| `-treedepth value` | Color tree depth |
| `-transparent-color color` | Color to treat as transparent in color-mapped formats |
| `-undercolor color` | Annotation bounding box color |
| `-units type` | Units of image resolution |
| `-verbose` | Print detailed information about the image |
| `-view string` | FlashPix viewing transforms |
| `-virtual-pixel method` | Virtual pixel access method |
| `-weight type` | Render text with this font weight |
| `-white-point point` | Chromaticity white point |

## Image Operators

| Option | Description |
|---|---|
| `-adaptive-blur geometry` | Blur adaptively; decrease effect near edges |
| `-adaptive-resize geometry` | Adaptively resize with data-dependent triangulation |
| `-adaptive-sharpen geometry` | Sharpen adaptively; increase effect near edges |
| `-annotate geometry text` | Annotate the image with text |
| `-auto-orient` | Automatically orient the image from its EXIF orientation |
| `-bilateral-blur geometry` | Non-linear, edge-preserving, noise-reducing smoothing filter |
| `-black-threshold value` | Force all pixels below the threshold into black |
| `-blur geometry` | Reduce image noise and detail levels |
| `-border geometry` | Surround the image with a border of color |
| `-channel mask` | Set the image channel mask |
| `-charcoal radius` | Simulate a charcoal drawing |
| `-chop geometry` | Remove pixels from the image interior |
| `-clip` | Clip along the first path from the 8BIM profile |
| `-clip-mask filename` | Associate a clip mask with the image |
| `-clip-path id` | Clip along a named path from the 8BIM profile |
| `-colorize value` | Colorize the image with the fill color |
| `-color-matrix matrix` | Apply color correction to the image |
| `-contrast` | Enhance or reduce the image contrast |
| `-contrast-stretch geometry` | Contrast stretch the image |
| `-convolve coefficients` | Convolve the image with the given kernel |
| `-cycle amount` | Cycle the image colormap |
| `-despeckle` | Reduce the speckles within an image |
| `-draw string` | Annotate the image with a graphic primitive |
| `-edge radius` | Apply a filter to detect edges |
| `-emboss radius` | Emboss an image |
| `-enhance` | Apply a digital filter to enhance a noisy image |
| `-equalize` | Perform histogram equalization |
| `-evaluate operator value` | Apply a mathematical operation to an image |
| `-extent geometry` | Set the image size (unfilled areas get the background color) |
| `-extract geometry` | Extract area from the image |
| `-fft` | Discrete Fourier transform |
| `-flip` | Flip image vertically |
| `-floodfill geometry color` | Flood fill from a point with a color |
| `-flop` | Flop image horizontally |
| `-frame geometry` | Surround image with an ornamental border |
| `-function name` | Apply a function to the image |
| `-gamma value` | Level of gamma correction |
| `-gaussian-blur geometry` | Gaussian blur |
| `-geometry geometry` | Preferred size or location of the image |
| `-identify` | Identify the format and characteristics of the image |
| `-ift` | Inverse discrete Fourier transform |
| `-implode amount` | Implode image pixels about the center |
| `-integral` | Calculate the sum of values in the image |
| `-lat geometry` | Local adaptive thresholding |
| `-layers method` | Optimize or compare image layers |
| `-level value` | Adjust the level of image contrast |
| `-linear-stretch geometry` | Linear stretch of image intensity |
| `-median geometry` | Apply a median filter |
| `-mode geometry` | Make each pixel the predominant color of the neighborhood |
| `-modulate value` | Vary brightness, saturation, and hue |
| `-monochrome` | Transform image to black and white |
| `-morphology method kernel` | Apply morphology to the image |
| `-motion-blur geometry` | Motion blur |
| `-negate` | Replace each pixel with its complementary color |
| `-noise geometry` | Add or reduce noise |
| `-normalize` | Transform image to span the full range of colors |
| `-opaque color` | Change this color to the fill color |
| `-ordered-dither NxN` | Apply an ordered dither to the image |
| `-paint radius` | Simulate an oil painting |
| `-polaroid angle` | Simulate a Polaroid picture |
| `-posterize levels` | Reduce the image to a limited number of color levels |
| `-print string` | Interpret string and print to console |
| `-profile filename` | Add, delete, or apply an image profile |
| `-quantize colorspace` | Reduce colors in this colorspace |
| `-radial-blur angle` | Radial blur |
| `-raise value` | Lighten/darken image edges to create a 3-D effect |
| `-random-threshold low,high` | Randomly threshold the image |
| `-range-threshold values` | Range threshold the image |
| `-region geometry` | Apply options to a portion of the image |
| `-render` | Render vector graphics |
| `-resample geometry` | Change the resolution of an image |
| `-resize geometry` | Resize the image |
| `-roll geometry` | Roll an image vertically or horizontally |
| `-rotate degrees` | Apply Paeth rotation to the image |
| `-sample geometry` | Scale image with pixel sampling |
| `-scale geometry` | Scale the image |
| `-segment values` | Segment an image |
| `-selective-blur geometry` | Selective blur |
| `-sepia-tone threshold` | Apply a sepia tone to the image |
| `-set property value` | Set an image property |
| `-shade degrees` | Shade the image using a distant light source |
| `-shadow geometry` | Simulate an image shadow |
| `-sharpen geometry` | Sharpen the image |
| `-shave geometry` | Shave pixels from the image edges |
| `-shear geometry` | Slide one edge of the image along the X or Y axis |
| `-sigmoidal-contrast geometry` | Sigmoidal contrast adjustment |
| `-sketch geometry` | Simulate a pencil sketch |
| `-solarize threshold` | Negate all pixels above the threshold level |
| `-sort-pixels` | Sort each scanline in ascending order of intensity |
| `-splice geometry` | Splice the background color into the image |
| `-spread amount` | Displace image pixels by a random amount |
| `-strip` | Strip image of all profiles and comments |
| `-swirl degrees` | Swirl image pixels about the center |
| `-threshold value` | Threshold the image |
| `-thumbnail geometry` | Create a thumbnail of the image |
| `-tile filename` | Tile image when filling a graphic primitive |
| `-tint value` | Tint the image with the fill color |
| `-transform` | Affine transform image |
| `-transparent color` | Make this color transparent within the image |
| `-transpose` | Flip image vertically and rotate 90 degrees |
| `-transverse` | Flop image horizontally and rotate 270 degrees |
| `-trim` | Trim image edges |
| `-type type` | Image type |
| `-unique-colors` | Discard all but one of any pixel color |
| `-unsharp geometry` | Sharpen the image |
| `-vignette geometry` | Soften the edges of the image in vignette style |
| `-wave geometry` | Alter an image along a sine wave |
| `-white-threshold value` | Force all pixels above the threshold into white |
| `-channel-extract channel-list` | Extract channels |
| `-channel-inject channel-list` | Inject channels |
| `-channel-swap channel,channel` | Swap channels |

## Image Sequence Operators

| Option | Description |
|---|---|
| `-affinity filename` | Transform image colors to match this set of colors |
| `-append` | Append an image sequence top to bottom (`+append` for left to right) |
| `-clut` | Apply a color lookup table to the image |
| `-coalesce` | Merge a sequence of images |
| `-combine` | Combine a sequence of images |
| `-composite` | Composite image |
| `-crop geometry` | Cut out a rectangular region of the image |
| `-deconstruct` | Break down an image sequence into constituent parts |
| `-evaluate-sequence operator` | Evaluate an operator across the sequence |
| `-flatten` | Flatten a sequence of images |
| `-fx expression` | Apply mathematical expression to an image channel(s) |
| `-hald-clut` | Apply a Hald color lookup table |
| `-morph value` | Morph an image sequence |
| `-mosaic` | Create a mosaic from an image sequence |
| `-process arguments` | Process the image with a custom image filter |
| `-separate` | Separate an image channel into a grayscale image |
| `-smush geometry` | Smush an image sequence together |
| `-write filename` | Write images to this file (`+write` restores the sequence) |
| `-clone indexes` | Clone an image in the sequence |
| `-delete indexes` | Delete the image from the image sequence |
| `-duplicate count,indexes` | Duplicate an image one or more times |
| `-insert index` | Insert last image into the image sequence |
| `-swap indexes` | Swap two images in the image sequence |
| `-debug events` | Display copious debugging information |
| `-help` | Print program options |
| `-log format` | Format of debugging information |
| `-list type` | Print a list of supported option arguments |
| `-version` | Print version information |
