**English** · [中文](常见问题)

# FAQ

**Why are some pages unpaired in double-page mode?**
Pairing is based on aspect ratio: wide (spread) pages get a screen of their own, two adjacent portrait
pages are paired, a trailing single page gets its own screen. That is layout logic, not a lost page.

**Why does "Loading…" flash while paging big images?**
That is the image not being ready yet (first decode). Raise the prefetch window in Settings → System.
A short wait while paging is allowed; piling up or skipping pages is not.

**Why are there no thumbnails / no library?**
This tool only does "viewing": no library, no thumbnail wall, just the viewer. Progress and favorites
are how you remember positions.
Hovering the **progress bar** does show thumbnails of the neighbouring pages (turn it off in
Settings → General) — that is a paging aid, not a gallery.

**Where are progress files and favorites?**
`~/.config/photoset-reader/favorites/` by default; change it in Settings → General → Favorites folder.
See [Progress and favorites](Progress-and-Favorites).

**How do I switch between Chinese and English?**
Settings → General → Language, applied immediately; or let it follow the system language.

**Where are the logs? How do I report something useful?**
Logs go to **stderr** and are always English. Change the level in **Settings → System → Log level**
(`debug` / `info` / `warning` (default) / `error` / `off`); it applies immediately and is saved.
For a single run:

```bash
photoset-reader --log-level debug --log-file ~/photoset.log ~/comics
```

`--log-file` also appends the log to a file (timestamp + category + level) instead of relying on the
terminal; the Windows build is a GUI-subsystem binary with no console, so this is how a bug report
carries its logs.

**Does the app phone home?**
No. That is part of the product definition: no cloud sync, no online sources, no account, no telemetry,
no update checks.

**Is HEIC supported?**
Not listed as supported (HEVC patents), see [Formats](Formats).

**How do I report a bug?**
Open an issue at <https://github.com/zhangmq/photoset-reader/issues> and include the output of
`photoset-reader --version`, your distribution and desktop (X11/Wayland), reproduction steps and,
when relevant, a `--log-level debug` log.
