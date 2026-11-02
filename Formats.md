**English** · [中文](格式支持)

# Formats

Rule: **anything that decodes into a bitmap is supported**; we only ever show "one image", so no layer
trees, in-page objects or text. PDF is out of scope.

## Images

| Layer | Formats |
|---|---|
| Built into Qt | PNG, BMP, XPM, XBM, PNM |
| Qt official plugins | JPEG, GIF, TIFF, WebP, ICO, ICNS, TGA, SVG |
| Optional plugins (work if the system has them) | AVIF, JPEG XL, QOI, EXR/HDR, RAW, PSD, JP2 … |

## Archives (page containers)

| Format | Supported when |
|---|---|
| ZIP / CBZ, TAR / CBT | Always (random access by nature) |
| RAR / CBR | Only when not solid (solid archives cannot be read randomly) |
| 7Z / CB7 | Same: the header is parsed to detect solid |
| gz / bz2 / xz / zst | Pure streaming, **not supported** (extract first) |

When a solid/streaming archive cannot be opened the app says so, and the source is still browsable as
a plain file (you never wait forever).

## Why HEIC / HEIF is not listed

Its pixels need an **HEVC decoder**, and HEVC is patent-encumbered (Access Advance pool), so no decoder
is shipped. If your system happens to provide libheif + de265 the file **may** open, but that is not a
promise, and it is not listed anywhere as a supported format.

## Color

If a file carries a non-sRGB ICC profile (Display P3, Adobe RGB, grayscale, CMYK…) it is converted to
sRGB after decoding, before it reaches the screen. Images without a profile show `sRGB (no profile)`.
This is "putting the picture in the right place", not color grading — this project does no color editing.
