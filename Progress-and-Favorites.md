**English** · [中文](进度与收藏夹)

# Progress and favorites

The app **does not remember what you opened**; progress is only written in two situations.

## Favorites

- Location: `<config>/favorites/` (default `~/.config/photoset-reader/favorites/`; change it in
  Settings → General → Favorites folder, any directory including external drives).
- Right-click → "Open favorites" lists the progress files there; you can filter and remove entries
  (removing deletes the record, never the source files).
- Available for **folders** and **archives** only (a single image has no progress).

## Progress files (`.prsave`)

- "Save progress to file" stores the source and the position; "Open progress file" loads one from
  anywhere.
- With desktop integration installed, **double-clicking a `.prsave`** in your file manager restores it
  (MIME type `application/x-photoset-progress`).
- Opening a progress file starts **at the saved position right away** (position and layout are set before
  the sequence is attached, so it never flashes page 1 first).
- Format: a text metadata block, `---`, then JSON rows; the old single-JSON format (v1) is still read.
- A progress file stores **item keys** (relative paths etc.), not indices — adding or removing files
  does not shift your position.

## Autosave

When the current source is already associated with a progress file (you just saved, or you opened one):

1. every fixed interval (30 s by default);
2. before the sequence is destroyed (switching source / quitting).

Preconditions: the scan is **complete** (a cancelled scan never overwrites an older record), the file
still exists (if it is gone the association is dropped), and the content actually changed.

## Moving to another machine

Copy the `.prsave` file (or bring the favorites folder along). Progress stores paths relative to the
source root, so as long as the folder structure is unchanged the position is restored (the source path
itself is inside the file; if it moved, open the source again).
