**English** · [中文](快捷键)

# Shortcuts

Identical to the "Shortcuts" page in settings. Only application-specific keys are listed; `Ctrl+Q`
(quit) is a desktop convention and is therefore not shown.

| Key | Action |
|---|---|
| `←` / `PageUp` | Previous page |
| `→` / `PageDown` | Next page |
| `↑` | Previous folder |
| `↓` | Next folder |
| `Space` | Play / pause slideshow |
| `I` | Show / hide the info panel (OSD) |
| `+` / `=` | Zoom in (Chrome-style steps) |
| `-` | Zoom out |
| `[` | Slideshow interval: one step down |
| `]` | Slideshow interval: one step up |
| `Esc` | Leave fullscreen |
| `Ctrl+Q` | Quit (desktop convention; not listed in settings) |

Interval steps scale with magnitude: below 100 ms ⇒ 10, below 1 s ⇒ 50, below 10 s ⇒ 500, otherwise
1000 (clamped to 0–60000 ms).

Zoom steps: 25 / 33 / 50 / 67 / 75 / 80 / 90 / 100 / 110 / 125 / 150 / 175 / 200 / 250 / 300 / 400 / 500 %.
From an arbitrary ratio (say 86% from fit-to-screen), one "zoom in" lands on the next step (90%).
At either end (≤ 25% going down, ≥ 500% going up) nothing happens.

Mouse: the wheel zooms anchored at the pointer; left-drag pans; right-click opens the menu.
