**English** · [中文](开发与构建)

# Development

## Build and test

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j"$(nproc)"
ctest --test-dir build --output-on-failure
```

**The shipped binary has no test/acceptance switches** (screenshots, probes and dev timers were
removed). UI changes are checked on a real machine plus the log:

```bash
QT_FORCE_STDERR_LOGGING=1 QT_QPA_PLATFORM=offscreen QT_QUICK_BACKEND=software \
  ./build/photoset-reader .testdata/vol01          # expect zero `qml:` warnings
photoset-reader --log-level debug --log-file log.txt <source>   # when you need details
```

Keep test runs isolated: `XDG_CONFIG_HOME=$PWD/.tmp/xdg` (**absolute path required**; relative paths
are ignored and fall back to the real config).

## Code map

| Directory | Contents |
|---|---|
| `src/ui/` | QML UI (`Theme.qml` design tokens, `components/`, `fullscreen/`) |
| `src/uimodel.*` | Application-level VM (`ui`): open/save/settings/notifications/favorites/single instance |
| `src/viewermodel.*` | Reading-state VM (`ui.viewer`): cursor, screen, prefetch, zoom, slideshow |
| `src/sequence.*` · `archive.*` · `sevenzcheck.*` | Scanning and page containers (ZIP/RAR/7Z/TAR) |
| `src/imageread.*` · `exifmeta.*` | Decoding and EXIF/ICC (single decoder = `QImageReader`) |
| `src/gpuscale.*` · `gpuscaleritem.*` | GPU linear-light scaling (shaders) |
| `tools/` | Developer tools (`ib-iconpicker`, a separate binary, not shipped) |
| `tests/` | Standalone test executables (`ib-test-scan` / `ib-test-meta` / `ib-test-progress`) |
| `scripts/` | Build / package / deps / translations / icons |

> **The shipped binary contains no test/acceptance switches** (screenshots, probes and dev timers were
> removed). UI checks happen on a real machine plus the log; tests live in `tests/` as separate
> executables.

## Logging

Categorized logging (`src/logging.{h,cpp}`): categories `ib.app`, `ib.ui`, `ib.scan`, `ib.decode`,
`ib.gpu`; the level comes from **Settings → System → Log level** (default `warning`), with
`--log-level` as a one-run override; messages are English, format `[module] event: detail`; repeated
messages are rate-limited with `iblog::firstTime()`; per-item failures are aggregated into one warning.

## Translations

Source strings are **English** (`qsTr()` / `tr()`); Chinese lives in
`i18n/photoset-reader_zh_CN.ts` and is compiled into resources.

```bash
./scripts/update-translations.sh           # after changing UI text
./scripts/update-translations.sh --check   # verify: all literals covered, zh_CN has no unfinished
```

Adding a language: add the code to `LANGS` in the script, translate, build. No C++/QML changes needed.

## Icons

`assets/icons/photoset-reader.svg` is the single source; PNGs are rendered by script:

```bash
./scripts/render-icons.sh          # re-render 16…512
./scripts/render-icons.sh --check  # are the PNGs older than the SVG?
```

## Packaging

```bash
./scripts/package-appimage.sh               # dist/photoset-reader-<version>-x86_64.AppImage (static Qt)
./scripts/package-linux.sh                  # dist/photoset-reader-<version>-linux.tar.zst (bundles Qt + third-party libs)
./scripts/package-linux.sh --system-deps    # dist/photoset-reader-<version>-linux-system-deps.tar.zst (system Qt, ships install.sh)
```

A release uploads **AppImage + system-deps** (see
[Releases](https://github.com/zhangmq/photoset-reader/releases)).
The version lives only in `CMakeLists.txt` (`project(... VERSION x.y.z)`); artifact names carry it.
