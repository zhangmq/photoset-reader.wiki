**English** · [中文](快捷键)

# Shortcuts

Identical to the “Shortcuts” page in settings (both read the **same list**, so they cannot drift).
There are two independent systems.

## A. Browsing / playback (window-level, focus-independent)

Active whenever the **window is active**, no matter which item holds the focus.

| Key | Action |
|---|---|
| `←` / `PageUp` | Previous page |
| `→` / `PageDown` | Next page |
| `↑` | Previous folder |
| `↓` | Next folder |
| `Space` | Play / pause slideshow |
| `I` | Show / hide the info row |
| `+` / `=` | Zoom in (Chrome-style steps) |
| `-` | Zoom out |
| `[` | Slideshow interval: one step down |
| `]` | Slideshow interval: one step up |
| `F11` / `Alt+Enter` | Toggle fullscreen |
| `Esc` | Leave fullscreen |
| `Menu` / `Shift+F10` | Open the context menu (**window centre**, unrelated to the mouse position) |
| `Ctrl+Q` | Quit (desktop convention; not listed in settings) |

**In webtoon mode the same keys mean something else** (page-mode actions never leak through):

| Key | Action |
|---|---|
| `↑` `↓` | Scroll up / down a quarter screen (**not** previous/next folder) |
| `PageUp` `PageDown` | Scroll up / down one screen |
| `←` `→` | Previous / next item (**not** previous/next page) |
| `Space` | Start / stop auto-scroll |
| `[` `]` | Auto-scroll speed −/+ (×1.25 steps, 10–2000 px/s) |
| `+` `=` / `-` | Column zoom in / out |

**Why fullscreen needs its own key**: Windows has no system-wide “toggle fullscreen” shortcut.
`Alt+Enter` and `F11` are both **application** conventions (the OS only provides `Win+↑/↓`,
`Win+←/→` for maximise and snapping).

**Interval gears**: `0..100` step 10 ms, `150..950` step 50 ms, `1000..9500` step 500 ms,
`10000..60000` step 1000 ms — 97 steps in total. Accelerating and decelerating are **exact inverses**
(you can always walk back the same way). `[`/`]` and the bottom-bar ± buttons share one entry point.

**Zoom steps**: 25 / 33 / 50 / 67 / 75 / 80 / 90 / 100 / 110 / 125 / 150 / 175 / 200 / 250 / 300 / 400 / 500 %.
From an arbitrary ratio (say 86% from fit-to-window), one “zoom in” lands on the next step (90%).
At either end nothing happens.

**Mouse**: the wheel zooms anchored at the pointer; left-drag pans; right-click opens the menu at the pointer.

## B. Panels (standard focus navigation)

The context menu, settings, about, confirm and password dialogs and the favorites list are **separate
focus scopes** and follow the operating system's keyboard conventions:

| Key | Action |
|---|---|
| `Tab` / `Shift+Tab` | Move the focus between controls |
| `↑` / `↓` | Choose inside a menu / list |
| `Enter` | Confirm; on a row with a submenu, **open it and step inside** |
| `→` / `←` | Enter the submenu / go back to the parent menu (submenu stays open) |
| `Esc` | Close the topmost panel |

While a panel is open, system **A steps aside entirely** (the keys belong to the panel); it resumes as
soon as the panel closes. Tooltips never take focus, so they never affect A.
