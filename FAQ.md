**English** · [中文](常见问题)

# FAQ

**Why are some pages unpaired in double-page mode?**
Pairing is based on aspect ratio: wide (spread) pages get a screen of their own, two adjacent portrait
pages are paired, a trailing single page gets its own screen. That is layout logic, not a lost page.

**Why does "Loading…" flash while paging big images?**
That is the image not being ready yet (first decode). Prefetch is on by default and picks its window
(1–4 pages) from the flip rate, so there is no manual image-count setting. A short wait while paging
is allowed; piling up or skipping pages is not. For huge images with tile rendering on, a longest
side ≥ 3840 prefers the DirectTile sequential stream and falls back to a normal decode when streaming
is unsupported.

**The screen still dims or blanks while playing?**
Check the log for `[ui] inhibit: on (…)` (`--log-level debug`):
- nothing ⇒ the inhibition was never applied (that was the case when opening from the favourites
  before 0.1.0; fixed since);
- `failed (…)` ⇒ this desktop exposes no usable inhibition path (minimal compositor / no desktop
  service);
- `on (wayland idle-inhibit)` but the screen still dims ⇒ most likely the monitor's own power saving
  or ambient-light feature, or another program (e.g. `swayidle`) blanking the screen — not this app.

Also note that opening the settings panel stops playback, and playback stops at the end of the list,
so the inhibition is released and the system policy applies again.

**Why are there no thumbnails / no library?**
This tool only does "viewing": no library, no thumbnail wall, just the viewer. Progress and favorites
are how you remember positions.
Hovering the **progress bar** does show thumbnails of the neighbouring pages (turn it off in
Settings → General) — that is a paging aid, not a gallery.

**Where are progress files and favorites?**
`~/.config/photoset-reader/favorites/` by default; change it in Settings → General → Favorites folder.
See [Progress and favorites](Progress-and-Favorites).

**What does the “Progress read-only” badge in the top bar mean?**
A `.prsave` file may be written by **one window at a time** (a `xxx.prsave.lock` sidecar appears next
to it). Usually either another window has the same progress file open, or a lock file was left behind by
a killed process (which the app normally detects and takes over). Reading works exactly as usual in
read-only mode; the progress is simply not written back. Open a different progress file, or close the
window holding it.

**The window is right there, why do none of the shortcuts respond?**
Make sure the window is the **active** window (click its title bar once). The app's own shortcuts are
window-level: they work whenever the window is active and do **not** require any control to hold the
focus — but while a panel (context menu / settings / confirm) is open they step aside for the panel's
own keyboard navigation.

**Why do `Alt+Enter` / `F11` toggle fullscreen on Windows?**
Because the application implements it. Windows has no system-wide “toggle fullscreen” shortcut — the OS
only provides `Win+↑/↓` (maximise / restore) and `Win+←/→` (snapping). Maximised state and fullscreen are
independent: going fullscreen from a maximised window and leaving it returns to maximised.

**What happens without a GPU (VM / remote desktop)?**
The app falls back to software rendering (Qt's smooth scaling) and disables the other scaling algorithms
in settings. Bicubic/Lanczos are not usable there: on the CPU they measured 67–188 ms per screen
single-threaded, i.e. 5–15 fps while dragging.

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
