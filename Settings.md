**English** · [中文](设置说明)

# Settings

Four tabs: **General / Image / System / Shortcuts**. Most entries are **defaults**: they apply to
newly opened sources, not to the current reading state.

## General

| Item | Meaning |
|---|---|
| Theme | Follow system / light / dark, applied immediately |
| Language | Follow system / 中文 / English, applied immediately (UI only; logs and CLI are English) |
| Default slideshow interval | 10–60000 ms, with presets for 0.5/1/2/3/4/5 s |
| Default zoom | Original / fit screen / fit width / fit height |
| Default layout | Single page / two pages |
| Default loop mode | No loop / loop all / loop within folder |
| Favorites folder | Where progress files live (any directory, external drives included); changing it does not move existing files |

## Image

| Item | Meaning |
|---|---|
| Scale algorithm | `Nearest` / `Smooth (Qt)` / `Bicubic` / `Lanczos 2` / `Lanczos 3`. Parameters inside each algorithm are fixed; with software rendering only `Smooth (Qt)` takes effect |

## System

| Item | Meaning |
|---|---|
| Include hidden items | Hidden folders are skipped by default (detection follows the OS: dot prefix / hidden attribute) |
| Recursion depth | Maximum subfolder depth to scan (default 5) |
| Prefetch window | Images decoded ahead (default 8); the window slides as you page |
| Nested archive limit | Nested archives larger than this are not opened (default 512 MB); takes effect on the next expansion |

Changing "Include hidden items / Recursion depth / Prefetch window" rebuilds the current source
(equivalent to a rescan) because they are construction arguments of the sequence/viewer.

## Shortcuts

A read-only table, identical to [Shortcuts](Shortcuts).
