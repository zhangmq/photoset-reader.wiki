**English** · [中文](安装)

# Install

Platform: **Linux** (primary). A Windows build is planned but not done yet; macOS is out of scope.

## Download and run (alpha)

Latest pre-release: [**v0.1.0-alpha.1**](https://github.com/zhangmq/photoset-reader/releases/tag/v0.1.0-alpha.1)
(AppImage 26 MB, system-deps tarball 1.5 MB). Expect the CLI and features to still move during alpha.

| Form | For | How |
|---|---|---|
| **AppImage** | no dependency digging (bundles Qt and the third-party libraries) | `chmod +x photoset-reader-0.1.0-alpha.1-x86_64.AppImage`, then run it; without FUSE use `--appimage-extract-and-run` |
| **System-deps tarball** | Qt 6 + third-party libs already installed | unpack `photoset-reader-0.1.0-alpha.1-linux-system-deps.tar.zst`, then `./install.sh` (defaults to `~/.local`; `--prefix`, `--uninstall`) |

The tarball's `install.sh` checks runtime dependencies (printing distro-specific install commands when
something is missing), copies the files, rewrites the `.desktop` `Exec=` to an absolute path, rebuilds
the desktop/MIME databases and makes `.prsave` files open with the app. To remove it, run
`./install.sh --uninstall` from the same unpacked directory.

## Build from source (for development)

Requirements: CMake ≥ 3.21, C++20, Qt 6 (Widgets / Quick / QuickControls2 / ShaderTools / DBus /
Concurrent; LinguistTools is optional — the system `lrelease` is used when it is missing), libarchive,
libexif, libheif, liblzma, zlib, libunrar.

One command (check deps → build → test → install → desktop integration, including the `.prsave`
MIME type and the default handler):

```bash
git clone https://github.com/zhangmq/photoset-reader.git
cd photoset-reader
./scripts/install.sh                      # installs into ~/.local (no root needed)
./scripts/install.sh --prefix /usr/local  # system-wide (needs sudo)
```

Other flags: `--deps-only`, `--install-deps` (install missing packages via your distro, needs sudo),
`--no-tests`, `--no-desktop`, `-j N`.

When packages are missing the script stops and points you at:

```bash
./scripts/install-deps.sh --check --build   # just report what's missing
./scripts/install-deps.sh --build           # install for Arch / Debian·Ubuntu / Fedora / openSUSE
```

Manual equivalent:

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j"$(nproc)"
ctest --test-dir build --output-on-failure
cmake --install build --prefix "$HOME/.local"
```

`cmake --install` installs the binary, the `.desktop` entry (with an **absolute** `Exec=`), the full
hicolor icon set (16–512 + vector), the `.prsave` MIME package
(`share/mime/packages/photoset-reader.xml`) and
`share/doc/photoset-reader/{LICENSE,THIRD-PARTY.md,THIRD-PARTY.en.md,GPL-3.0-only.txt,LGPL-3.0-only.txt}`
(the third-party notice comes in both Chinese and English; the last two are required by LGPL §4(b) —
Qt is statically linked inside the AppImage, see `THIRD-PARTY.md`). Translations are compiled into the binary — there is **no** separate
translations directory.

## Packaging it yourself (for development)

```bash
./scripts/package-appimage.sh                 # dist/photoset-reader-<version>-x86_64.AppImage (static Qt; run scripts/build-static-qt.sh first)
./scripts/package-linux.sh --system-deps      # dist/photoset-reader-<version>-linux-system-deps.tar.zst (ships install.sh)
```

The version comes from `CMakeLists.txt` (the only place it lives), so the file names and `--version`
agree.

## Desktop integration and file associations (optional)

`./scripts/install.sh` does this automatically for user-space prefixes; you can also run it alone:

```bash
./scripts/install-desktop.sh                       # Exec resolved from PATH
./scripts/install-desktop.sh --exec ./build/photoset-reader
```

Making it the default handler only writes your own `~/.config/mimeapps.list`:

```bash
xdg-mime default photoset-reader.desktop image/jpeg image/png image/webp \
    application/vnd.comicbook+zip application/vnd.comicbook-rar application/x-cb7 application/x-cbt \
    application/x-photoset-progress
```

`.prsave` is a custom extension; rebuild the MIME database so file managers see it
(`install.sh` does this for you):

```bash
update-mime-database "$PREFIX/share/mime"
```

Remove the desktop integration with `./scripts/install-desktop.sh --uninstall`.

## Uninstall

- Source install: delete `$PREFIX/bin/photoset-reader`, `$PREFIX/share/applications/photoset-reader.desktop`,
  `$PREFIX/share/icons/hicolor/*/apps/photoset-reader.*`, `$PREFIX/share/mime/packages/photoset-reader.xml`
  and `$PREFIX/share/doc/photoset-reader/` (then re-run `update-mime-database`).
- Configuration and favorites live in `~/.config/photoset-reader/` (favorites default to
  `~/.config/photoset-reader/favorites/`); keep them if you plan to reinstall.
