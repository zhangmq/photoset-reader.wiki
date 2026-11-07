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

## What this machine can actually do: Settings → Decode support

The tables above describe **intent**; whether a format really decodes depends on what is installed.
The app probes once at startup and shows the result in **Settings → Decode support** (the log carries
one `[cap]` line per provider):

| Component | Meaning |
|---|---|
| Built-in (Qt) | Compiled into the binary (PNG/BMP/XPM/XBM/PNM…); no component name is shown |
| `windowscodecs.dll` | Windows Imaging Component: covers many RAW/HEIF formats, depending on installed codecs |
| `libgdk_pixbuf-2.0.so.0` | gdk-pixbuf on Linux (GNOME stack), optional |
| External programs | `magick` / `convert` / `vips` etc., used as a **fallback** only (they claim no suffixes); the real path is shown |

When a `.so` / `.dll` is missing the whole provider disappears **silently** (everything is loaded via
`dlopen` at runtime), so if a format refuses to open, look at that page first.

## Why HEIC / HEIF is not listed

Its pixels need an **HEVC decoder**, and HEVC is patent-encumbered (Access Advance pool), so no decoder
is shipped. If your system happens to provide libheif + de265 the file **may** open, but that is not a
promise, and it is not listed anywhere as a supported format.

## Color

If a file carries a non-sRGB ICC profile (Display P3, Adobe RGB, grayscale, CMYK…) it is converted to
sRGB after decoding, before it reaches the screen. Images without a profile show `sRGB (no profile)`.
This is "putting the picture in the right place", not color grading — this project does no color editing.
