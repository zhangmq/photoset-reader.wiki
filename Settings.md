**English** · [中文](设置说明)

# Settings

Tabs: **General / Image / System / Decode support / Shortcuts**. Most entries are **defaults**: they
apply to newly opened sources, not to the current reading state.

**Edits use draft semantics**: nothing takes effect until you press **OK**, which also writes the
configuration file; **Discard** writes nothing (there is nothing to roll back, since the values never
became active); **Restore defaults** only resets the form and still needs OK.

## General

| Item | Meaning |
|---|---|
| Theme | Follow system / light / dark, applied immediately |
| Language | Follow system / 中文 / English, applied immediately (UI only; logs and CLI are English) |
| Default slideshow interval | **0–60000 ms** (`0` = no minimum delay), with presets for 100 ms / 0.5/1/2/3/4/5 s |
| Default zoom | Original / fit screen / fit width / fit height |
| Default layout | Single page / two pages |
| Default loop mode | No loop / loop all / loop within folder |
| Favorites folder | Where progress files live (any directory, external drives included); changing it does not move existing files |

## Image

| Item | Meaning |
|---|---|
| Scale algorithm | `Nearest` / `Smooth (Qt)` / `Bicubic` / `Lanczos 2` / `Lanczos 3`. Parameters inside each algorithm are fixed. Under **software rendering** (no usable GPU) the other entries are **disabled outright**: only Qt's smooth path is used |
| Downsample on load | **On by default**: first paint decodes at screen scale (JPEG uses DCT 1/2–1/8); once prefetch is idle and playback is stopped the current screen is upgraded to the original. Images too large for a full decode are force-downsampled even with this off |
| Tile rendering | **Off by default**: page/webtoon views upload and draw in tiles (at most 1024 source pixels per tile) so one GPU texture cannot exceed the limit; images with a longest side ≥ 3840 prefer the DirectTile sequential stream into a temporary row store and fall back to a normal full decode when streaming is unsupported |
| Reveal tiles as they arrive | **Off by default**: progressively show completed tiles/source rows; only meaningful with tile rendering on |

## System

| Item | Meaning |
|---|---|
| Include hidden items | Hidden folders are skipped by default (detection follows the OS: dot prefix / hidden attribute) |
| Recursion depth | Maximum subfolder depth to scan (default 5) |
| Prefetch | **On by default**: window size (1–4 pages) is chosen automatically from flip rate × per-image latency; no manual image count. Off = current screen only |
| Nested archive limit | Nested archives larger than this are not opened (default 512 MB); takes effect on the next expansion |
| Archive cache folder | Empty by default = `archive-cache` under the cache directory (Linux: `~/.cache/photoset-reader/archive-cache`); sequential solid RAR cache; applies on the next open/rescan |
| Log level | `debug` / `info` / `warning` (default) / `error` / `off`; applies immediately and is saved; `--log-level` overrides it for one run |

When they take effect: **Prefetch** and the Image switches are handed to the current viewer
(the original-image upgrade only runs when not playing and prefetch is idle);
"Include hidden items / Recursion depth / Nested archive limit / Archive cache folder" are scan
parameters and apply on the **next open or manual rescan** — changing settings never rebuilds the
current source.

## Decode support

A read-only page listing the suffixes this machine can **really** decode together with the component
behind each one (built-in Qt / `windowscodecs.dll` / `libgdk_pixbuf-2.0.so.0` / the external program's
real path), marking providers as "fallback only" or "not available". The data comes from a single probe
at startup — restart the app after installing system codec packages. See [Formats](Formats).

## Shortcuts

A read-only table, identical to [Shortcuts](Shortcuts).
