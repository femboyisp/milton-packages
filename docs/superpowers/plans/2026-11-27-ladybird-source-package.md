# Ladybird Source Package Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Package the Ladybird web browser from source for Void Linux (`femboyisp/milton-packages`), verify local compilation and installation, and provide an automated GitHub Actions update workflow.

**Architecture:** Use `srcpkgs/ladybird/template` with `ladybird-2026.48.0-source.tar.xz` and `microsoft/vcpkg` tarball, Qt6 frontend with distribution triplet, and install into `/usr`.

**Tech Stack:** XBPS packaging, CMake, Ninja, vcpkg, GCC/Clang, Qt6, Rust, Bash, GitHub Actions.

## Global Constraints
- Target package name: `ladybird`
- Version: `2026.48.0`
- Revision: `1`
- Architecture: `x86_64`
- License: `BSD-2-Clause`
- Source distfile hash: `2b33b80cbc94bad55d21f1ecacd3dede9f3aa36a9f935d6007057a188763f02a`
- Vcpkg commit: `8f363bdc11359ede4bc51e5eb32a2617538049c8`
- Work on branch: `add/ladybird-2026.48.0`
- PR target branch: `main`

---

### Task 1: Create Build Patches and Desktop Launcher

**Files:**
- Create: `srcpkgs/ladybird/patches/hb-fc-whole-archive.patch`
- Create: `srcpkgs/ladybird/patches/gcc-build.patch`
- Create: `srcpkgs/ladybird/files/ladybird.desktop`

**Interfaces:**
- Produces: Patches and desktop entry required by `srcpkgs/ladybird/template`.

- [ ] **Step 1: Create patches directory and add `hb-fc-whole-archive.patch`**

```bash
mkdir -p srcpkgs/ladybird/patches srcpkgs/ladybird/files
cat <<'EOF' > srcpkgs/ladybird/patches/hb-fc-whole-archive.patch
diff --git a/UI/Qt/CMakeLists.txt b/UI/Qt/CMakeLists.txt
--- a/UI/Qt/CMakeLists.txt
+++ b/UI/Qt/CMakeLists.txt
@@ -284,7 +284,7 @@
 endif()
 
 qt_add_executable(ladybird main.cpp ladybird.qrc)
-target_link_libraries(ladybird PRIVATE ladybird_impl)
+target_link_libraries(ladybird PRIVATE ladybird_impl -Wl,--whole-archive harfbuzz fontconfig -Wl,--no-whole-archive)
 
 if (LINUX AND NOT BUILD_SHARED_LIBS AND NOT (ENABLE_ADDRESS_SANITIZER OR ENABLE_MEMORY_SANITIZER OR ENABLE_THREAD_SANITIZER OR ENABLE_UNDEFINED_SANITIZER))
     target_link_options(ladybird PRIVATE "LINKER:--exclude-libs=ALL")
EOF
```

- [ ] **Step 2: Add `gcc-build.patch`**

```bash
cat <<'EOF' > srcpkgs/ladybird/patches/gcc-build.patch
diff --git a/Meta/CMake/compile_options.cmake b/Meta/CMake/compile_options.cmake
--- a/Meta/CMake/compile_options.cmake
+++ b/Meta/CMake/compile_options.cmake
@@ -107,6 +107,7 @@
 add_cxx_compile_options(-Wno-unknown-warning-option)
 add_cxx_compile_options(-Wno-unused-command-line-argument)
 add_cxx_only_compile_options(-Wno-user-defined-literals)
+add_cxx_compile_options(-Wno-restrict)
 
 add_cxx_compile_options(-Werror)
EOF
```

- [ ] **Step 3: Add `srcpkgs/ladybird/files/ladybird.desktop`**

```bash
cat <<'EOF' > srcpkgs/ladybird/files/ladybird.desktop
[Desktop Entry]
Name=Ladybird
Comment=Truly independent web browser
Exec=ladybird %U
Icon=ladybird
Terminal=false
Type=Application
Categories=Network;WebBrowser;
MimeType=text/html;text/xml;application/xhtml+xml;application/xml;application/rss+xml;application/rdf+xml;x-scheme-handler/http;x-scheme-handler/https;
StartupNotify=true
EOF
```

- [ ] **Step 4: Commit patches and files**

```bash
git add srcpkgs/ladybird/patches srcpkgs/ladybird/files
git commit -m "ladybird: add build patches and desktop entry"
```

---

### Task 2: Create Ladybird Package Template

**Files:**
- Create: `srcpkgs/ladybird/template`

**Interfaces:**
- Consumes: Patches from Task 1.
- Produces: `srcpkgs/ladybird/template` for `xbps-src`.

- [ ] **Step 1: Write `srcpkgs/ladybird/template`**

```bash
cat <<'EOF' > srcpkgs/ladybird/template
# Template file for 'ladybird'
pkgname=ladybird
version=2026.48.0
revision=1
archs="x86_64"
create_wrksrc=yes
_vcpkg_commit=8f363bdc11359ede4bc51e5eb32a2617538049c8
hostmakedepends="cmake ninja pkg-config tar unzip zip nasm python3 git curl
 rust cargo libtool autoconf autoconf-archive automake patch"
makedepends="qt6-base-devel qt6-position-devel qt6-tools-devel qt6-wayland-devel
 pulseaudio-devel libglvnd-devel MesaLib-devel fontconfig-devel
 vulkan-loader-devel xcb-util-wm-devel ncurses-devel libdrm-devel glib-devel"
depends="qt6-base qt6-position qt6-wayland pulseaudio fontconfig vulkan-loader
 libglvnd xcb-util-wm"
short_desc="Truly independent web browser"
maintainer="Zoa Hickenlooper <zoa@router.sex>"
license="BSD-2-Clause"
homepage="https://ladybird.org"
changelog="https://github.com/LadybirdBrowser/ladybird/releases"
distfiles="https://download.ladybird.org/linux/${version}/ladybird-${version}-source.tar.xz
 https://github.com/microsoft/vcpkg/archive/${_vcpkg_commit}.tar.gz>vcpkg-${_vcpkg_commit}.tar.gz"
checksum="2b33b80cbc94bad55d21f1ecacd3dede9f3aa36a9f935d6007057a188763f02a
 517df4eb086e1e779a5ba5ef8cf25608bfa2da816766ea9d14620f3a61f2249c"

post_extract() {
	mv ladybird-${version} ladybird
	mv vcpkg-${_vcpkg_commit} vcpkg
}

do_configure() {
	export VCPKG_ROOT="${wrksrc}/vcpkg"
	export VCPKG_DISABLE_METRICS="true"
	unset CARGO_TARGET_DIR

	"${VCPKG_ROOT}/bootstrap-vcpkg.sh" -disableMetrics

	cmake \
		--preset Release \
		-B build \
		-S ladybird \
		-DBUILD_SHARED_LIBS=OFF \
		-DCMAKE_BUILD_TYPE=Release \
		-DLADYBIRD_VERSION="${version}" \
		-DLADYBIRD_VCPKG_TYPE=distribution \
		-DCMAKE_INSTALL_PREFIX="/usr" \
		-DCMAKE_TOOLCHAIN_FILE="${VCPKG_ROOT}/scripts/buildsystems/vcpkg.cmake" \
		-DENABLE_INSTALL_HEADERS=OFF \
		-GNinja \
		-Wno-dev
}

do_build() {
	unset CARGO_TARGET_DIR
	ninja -C build ladybird js wasm
}

do_install() {
	for _comp in ladybird_Runtime ladybird_SystemIntegration js wasm; do
		DESTDIR="${DESTDIR}" cmake --install build --component "${_comp}"
	done

	vinstall ${FILESDIR}/ladybird.desktop 644 usr/share/applications
	vinstall ladybird/UI/Qt/ladybird.png 644 usr/share/pixmaps

	vlicense ladybird/LICENSE
}
EOF
```

- [ ] **Step 2: Verify checksums and distfiles fetching**

Run: `./xbps-src fetch ladybird`
Expected: Download and checksum verification succeeds for both files.

- [ ] **Step 3: Commit template**

```bash
git add srcpkgs/ladybird/template
git commit -m "ladybird: add template for 2026.48.0"
```

---

### Task 3: Build, Verify and Package Locally

**Files:**
- Verify: `hostdir/binpkgs/main/ladybird-2026.48.0_1.x86_64.xbps`

**Interfaces:**
- Produces: Working xbps package.

- [ ] **Step 1: Execute package build**

Run: `./xbps-src -j$(nproc) pkg ladybird`
Expected: Build succeeds and package is generated.

- [ ] **Step 2: Inspect generated package content**

Run: `xbps-query -f -R --repository hostdir/binpkgs/main ladybird`
Expected: Lists `/usr/bin/ladybird`, `/usr/bin/js`, `/usr/bin/wasm`, desktop entry, and icon.

- [ ] **Step 3: Commit any necessary build tweaks**

```bash
git status
# If any adjustments were made, commit them
```

---

### Task 4: Create GitHub Actions Auto-Update Workflow

**Files:**
- Create: `.github/workflows/ladybird-update.yml`

**Interfaces:**
- Produces: Scheduled auto-update workflow for Ladybird.

- [ ] **Step 1: Write `.github/workflows/ladybird-update.yml`**

```bash
cat <<'EOF' > .github/workflows/ladybird-update.yml
name: ladybird auto-update

on:
  schedule:
    - cron: '0 0 * * *'
  workflow_dispatch:

jobs:
  update:
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pull-requests: write

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          ref: main
          fetch-depth: 0
          token: ${{ secrets.GITHUB_TOKEN }}

      - name: Setup git user
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"

      - name: Check for new Ladybird release
        run: |
          manifest=$(curl -sL https://download.ladybird.org/releases.json)
          latest=$(echo "$manifest" | jq -r '.releases[0].version')
          echo "Latest release: $latest"

          current=$(grep '^version=' srcpkgs/ladybird/template | cut -d= -f2)
          echo "Current template version: $current"

          if [ "$latest" = "$current" ]; then
            echo "Already up to date ($latest)."
            exit 0
          fi

          source_download=$(echo "$manifest" | jq -r '.releases[0].downloads[] | select(.platform=="source")')
          tarball_url=$(echo "$source_download" | jq -r '.url')
          tarball_hash=$(echo "$source_download" | jq -r '.sha256')

          branch="auto/ladybird-$latest"
          if gh pr list --state open --json headRefName --jq '.[].headRefName' | grep -qx "$branch"; then
            echo "PR for $branch already exists."
            exit 0
          fi

          git checkout -b "$branch"

          # Download source tarball temporarily to read vcpkg.json baseline
          curl -sL "$tarball_url" -o /tmp/ladybird-source.tar.xz
          vcpkg_baseline=$(tar -xOf /tmp/ladybird-source.tar.xz "ladybird-$latest/vcpkg.json" | jq -r '.["builtin-baseline"]')
          rm -f /tmp/ladybird-source.tar.xz

          vcpkg_url="https://github.com/microsoft/vcpkg/archive/${vcpkg_baseline}.tar.gz"
          vcpkg_hash=$(curl -sL "$vcpkg_url" | sha256sum | awk '{print $1}')

          sed -i \
            -e "s|^version=.*|version=$latest|" \
            -e "s|^revision=.*|revision=1|" \
            -e "s|^\_vcpkg_commit=.*|_vcpkg_commit=$vcpkg_baseline|" \
            srcpkgs/ladybird/template

          sed -i -E "s|checksum=\".*\"|checksum=\"$tarball_hash\n $vcpkg_hash\"|" srcpkgs/ladybird/template

          git add srcpkgs/ladybird/template
          git commit -m "ladybird: update to $latest"
          git push origin "$branch"

          gh pr create \
            --base main \
            --head "$branch" \
            --title "ladybird: update to $latest" \
            --body "Automated update of Ladybird to version $latest from releases.json."
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
EOF
```

- [ ] **Step 2: Commit workflow file**

```bash
git add .github/workflows/ladybird-update.yml
git commit -m "workflows: add ladybird auto-update workflow"
```

---

### Task 5: Push Branch and Submit Pull Request into Main

**Files:**
- Pull Request against `main`

- [ ] **Step 1: Push feature branch to origin**

Run: `git push -u origin add/ladybird-2026.48.0`
Expected: Branch pushed successfully.

- [ ] **Step 2: Create Pull Request into `main`**

Run: `gh pr create --base main --head add/ladybird-2026.48.0 --title "ladybird: add package at 2026.48.0" --body "Adds the Ladybird web browser source package (2026.48.0) and automated update workflow."`
Expected: PR created with URL.
