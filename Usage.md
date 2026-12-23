**English** · [中文](使用)

# Usage

## Opening things

Three equivalent ways:

1. **Command line**: `photoset-reader <folder|archive|image>` (positional; add `--fullscreen` to start
   fullscreen). A `.prsave` progress file works too (same as double-clicking it).
2. **Drag and drop**: drop a folder, archive or image onto the window (with no source the middle of
   the window is a drop zone).
3. **File manager**: double-click a file or a `.prsave` progress file (needs desktop integration,
   see [Install](Install)).

**Single instance**: if the app is already running, opening another file/folder forwards the path to
the existing window (and raises it) instead of starting a second window.

Starting without a path gives an empty window that only accepts drops / the right-click menu.

## Window layout

There is exactly one screen: the **viewer**.

- **Top bar**: progress (index / total), file name (two pages joined with ` · ` in double-page mode),
  the path relative to the source root, and a ★ on the right (favorite the current source's progress).
- **Bottom bar**: previous folder, previous page, play/pause, next page, next folder; on the right:
  layout (single/two pages), zoom lock, slideshow speed, loop mode, fullscreen, OSD, settings.
- **Right-click menu**: open (favorites / progress file / folder / archive / file), rescan,
  save progress, zoom (`−  percent  +`, click the percentage to go back to 100%), scale algorithm,
  settings, quit.
- **Info panel (OSD)**: toggle with `I`. Shows index, file, path, folder, resolution, type, size,
  color space and EXIF. In double-page mode the two columns hug the left and right edges.

## Mouse

| Action | Effect |
|---|---|
| Wheel | Zoom anchored at the pointer |
| Left drag | Pan (when the image is larger than the window) |
| Right click | Open the context menu |

## Slideshow

`Space` starts/stops it. The interval comes from the bottom bar's speed menu or the setting
"Default slideshow interval"; the minimum is 10 ms. Loop modes (none / all / within folder) are on the
bottom bar. While playing, a still mouse for 2.5 s hides the cursor and the overlays; any input wakes them.
While playing, page keys, timeline clicks/drags and folder switching collapse into one final intent
(last wins) that takes priority over the automatic dwell timer without stopping playback; if the
current screen is not ready, the intent runs once it is. Automatic advancement still waits for the
current screen to be presented.

While playing the screen is **not** dimmed, blanked or locked: slideshow and webtoon auto-scroll both
count as playing, and the system's power policy resumes as soon as playback stops (Wayland: the
idle-inhibit protocol; X11: D-Bus ScreenSaver or XScreenSaver; Windows: `SetThreadExecutionState`).
Note that opening the settings panel stops playback, so the inhibition is released then too.

## Webtoon

The bottom-bar toggle switches the whole view to **continuous vertical scrolling** — no layout /
zoom-lock / loop / slideshow / OSD controls. Every item is scaled to the column width (1× = full
width, can zoom out) and stacked with no gaps; the position is item + pixel offset inside it, so a
`.prsave` resumes exactly.

| Action | Effect |
|---|---|
| Wheel / left-drag | Scroll |
| `↑` `↓` | Scroll a quarter screen |
| `PageUp` `PageDown` | Scroll one screen |
| `←` `→` | Previous / next item |
| `Ctrl+wheel`, `+` `-` | Column zoom |
| `Space` | Auto-scroll (constant speed); `[` `]` change the speed (10–2000 px/s) |
| Timeline | Jump by item |

## Double-page (spreads)

Switch layouts on the bottom bar. In double-page mode two pages sit side by side; wide pages get a
screen of their own. Pairing is decided from aspect ratios (wide pages are not paired; a trailing page
gets its own screen).

## Language and theme

Settings → General: theme (follow system / light / dark) and language (follow system / 中文 / English).
**Both apply immediately.**
