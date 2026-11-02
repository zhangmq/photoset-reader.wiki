**English** · [中文](开发与构建)

# Development

## Build and test

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j"$(nproc)"
ctest --test-dir build --output-on-failure
```

Offscreen self-check (no real display; GPU-scaled frames are not captured, use a real machine to eyeball
the image):

```bash
QT_FORCE_STDERR_LOGGING=1 QT_QPA_PLATFORM=offscreen QT_QUICK_BACKEND=software \
  ./build/photoset-reader -d .testdata/vol01 --shot /tmp/out.png --delay 2500
```

Pass criteria: the screenshot exists **and** the log has **zero `qml:` warnings**.

## Code map

| Directory | Contents |
|---|---|
| `src/ui/` | QML UI (`Theme.qml` design tokens, `components/`, `fullscreen/`) |
| `src/uimodel.*` | Application-level VM (`ui`): open/save/settings/notifications/favorites/single instance |
| `src/viewermodel.*` | Reading-state VM (`ui.viewer`): cursor, screen, prefetch, zoom, slideshow |
| `src/sequence.*` · `archive.*` · `sevenzcheck.*` | Scanning and page containers (ZIP/RAR/7Z/TAR) |
| `src/imageread.*` · `exifmeta.*` | Decoding and EXIF/ICC (single decoder = `QImageReader`) |
| `src/gpuscale.*` · `gpuscaleritem.*` | GPU linear-light scaling (shaders) |
| `tests/` | Standalone test executables (`ib-test-*`) |
| `scripts/` | Build / package / deps / translations / icons |

## Logging

Categorized logging (`src/logging.{h,cpp}`): categories `ib.app`, `ib.ui`, `ib.scan`, `ib.decode`,
`ib.gpu`; `PHOTOSET_LOG=debug|info|warning|error|off` (default `info`); messages are English, format
`[module] event: detail`; repeated messages are rate-limited with `iblog::firstTime()`.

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
./scripts/package-appimage.sh   # dist/photoset-reader-<version>-x86_64.AppImage
./scripts/package-linux.sh      # dist/photoset-reader-<version>-linux.tar.zst (bundles Qt + third-party libs)
```

The version lives only in `CMakeLists.txt` (`project(... VERSION x.y.z)`); artifact names carry it.
