**English** · [中文](Home)

# photoset-reader

A local image viewer for **manga** and **very large image sets**. Offline, no account, no telemetry.
Two things matter here: **scaling quality** and **speed**.

## Start here

| Page | What's inside |
|---|---|
| [Install](Install) | AppImage / system-deps downloads, or build from source; desktop integration |
| [Usage](Usage) | Opening files, the window layout, mouse, slideshow |
| [Shortcuts](Shortcuts) | Every key binding (same list as the settings page) |
| [Progress and favorites](Progress-and-Favorites) | `.prsave` progress files, favorites folder, autosave |
| [Formats](Formats) | Supported image/archive formats, why HEIC is out |
| [Settings](Settings) | What every setting does and when it takes effect |
| [FAQ](FAQ) | Unpaired pages, slow big images, logs, reporting bugs |
| [Development](Development) | Build, test, translate, icons, packaging |

## In one breath

- **Open**: `photoset-reader <folder|archive|image|progress-file>` (positional; `--fullscreen` to start fullscreen), or drag files into the window, or double-click in your file manager (desktop integration also associates `.prsave`).
- **Read**: arrow keys / `PageUp`·`PageDown` / mouse wheel; hover the progress bar for **neighbouring-page thumbnails** (click one to jump); `Space` for the slideshow; `I` for the info panel; `F11` or `Alt+Enter` toggles fullscreen.
- **Webtoon**: bottom-bar toggle, continuous vertical scrolling; `Space` auto-scrolls at a constant speed, `[` `]` change it, and the position is stored as item + pixel offset so it resumes exactly.
- **Resume**: right-click → "Save progress to favorites" (or to a file); pick it up again from the favorites popup or a `.prsave` file.

## Current version

`0.1.0-beta.1` (pre-release), Linux and Windows. Downloads:
[Releases](https://github.com/zhangmq/photoset-reader/releases/tag/v0.1.0-beta.1). Changes:
[CHANGELOG](https://github.com/zhangmq/photoset-reader/blob/master/CHANGELOG.md).
