# Ladybird Source Package Design Specification

## 1. Overview & Goals
This specification defines the packaging of the Ladybird web browser (`ladybird`) for the Milton Void Linux package repository (`femboyisp/milton-packages`).

Ladybird is built from the official source release tarball (`ladybird-2026.48.0-source.tar.xz`) using Ladybird's distribution CMake configuration, Qt6 UI frontend, bundled vcpkg port management, and Cargo/Rust toolchain.

Additionally, an automated GitHub Actions workflow (`.github/workflows/ladybird-update.yml`) is provided to query `https://download.ladybird.org/releases.json`, detect new releases, update template checksums, and submit automated pull requests into `main`.

---

## 2. Git & Branching Strategy
As required by the repository model:
- `master` strictly mirrors upstream `void-linux/void-packages` and receives no custom packages directly.
- Feature branch `add/ladybird-2026.48.0` will be created from `main`.
- All development and testing will occur on `add/ladybird-2026.48.0`.
- Upon successful build and verification, a pull request will be opened against `main` and merged.

---

## 3. Package Definition & Build Architecture

### 3.1 Metadata & Distfiles
- **Package Name:** `ladybird`
- **Version:** `2026.48.0`
- **Revision:** `1`
- **Architecture:** `x86_64`
- **License:** `BSD-2-Clause`
- **Homepage:** `https://ladybird.org`
- **Distfiles:**
  1. `https://download.ladybird.org/linux/${version}/ladybird-${version}-source.tar.xz`
     - SHA-256: `2b33b80cbc94bad55d21f1ecacd3dede9f3aa36a9f935d6007057a188763f02a`
  2. `https://github.com/microsoft/vcpkg/archive/8f363bdc11359ede4bc51e5eb32a2617538049c8.tar.gz`
     - Snapshot of Microsoft's vcpkg baseline matching `vcpkg.json:builtin-baseline`.

### 3.2 Dependencies
- **`hostmakedepends`:**
  `cmake ninja pkg-config tar unzip zip nasm python3 git curl rust cargo libtool autoconf autoconf-archive automake patch`
- **`makedepends`:**
  `qt6-base-devel qt6-position-devel qt6-tools-devel qt6-wayland-devel pulseaudio-devel libglvnd-devel MesaLib-devel fontconfig-devel vulkan-loader-devel xcb-util-wm-devel ncurses-devel libdrm-devel glib-devel`
- **`depends`:**
  `qt6-base qt6-position qt6-wayland pulseaudio fontconfig vulkan-loader libglvnd xcb-util-wm`

### 3.3 Patches
- `patches/hb-fc-whole-archive.patch`:
  Ensures `harfbuzz` and `fontconfig` symbols are statically linked with whole-archive in the Qt frontend target to avoid runtime missing symbol errors.
- `patches/gcc-build.patch`:
  Passes `-Wno-restrict` to prevent GCC 14 false-positive warning halts under `-Werror`.

### 3.4 Build Phases (`srcpkgs/ladybird/template`)
- `do_configure`:
  1. Bootstraps vcpkg in `$wrksrc/vcpkg` using `bootstrap-vcpkg.sh -disableMetrics`.
  2. Configures CMake using `-GNinja`, `-DCMAKE_TOOLCHAIN_FILE=${wrksrc}/vcpkg/scripts/buildsystems/vcpkg.cmake`, `-DLADYBIRD_VCPKG_TYPE=distribution`, `-DBUILD_SHARED_LIBS=OFF`, `-DCMAKE_BUILD_TYPE=Release`, and `-DCMAKE_INSTALL_PREFIX=/usr`.
- `do_build`:
  Executes `ninja -C build ladybird js wasm`.
- `do_install`:
  Installs executables `ladybird`, `js`, and `wasm`, companion helper processes, assets from `Base/res/`, desktop entry, and icons into standard `/usr` paths.

---

## 4. GitHub Actions Auto-Update Workflow
File: `.github/workflows/ladybird-update.yml`
- **Schedule:** Daily at `00:00 UTC` + `workflow_dispatch`.
- **Logic:**
  1. Queries `https://download.ladybird.org/releases.json`.
  2. Retrieves the latest release version, source tarball URL (`ladybird-<version>-source.tar.xz`), and SHA-256 hash.
  3. Checks against `srcpkgs/ladybird/template`.
  4. If newer, extracts the vcpkg baseline from `vcpkg.json` of the new source tarball.
  5. Updates template version, revision, distfiles, and checksums.
  6. Creates branch `auto/ladybird-<version>`.
  7. Opens a Pull Request against `main`.

---

## 5. Verification & Quality Gates
1. Run `./xbps-src -j$(nproc) pkg ladybird` to verify successful compilation and packaging.
2. Verify package file list with `xbps-query -f` on generated package.
3. Test binary execution (`ladybird --version` or headless test).
4. Run `./xbps-src clean` and commit changes.
