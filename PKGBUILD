# Maintainer: reburn <au0228@outlook.com>
# Local tweaks (all self-contained in this file): auto-detect the OpenCV
# pkg-config name; ship a pacman hook that warns when a dependency update
# breaks the build's linked libraries.

pkgname=libfprint-cs9711-rebase-git-updated
_pkgname=libfprint-CS9711
pkgver=1.94.10+1.r2091.20260119.3c93fc2
pkgrel=1
pkgdesc="libfprint with CS9711 fingerprint driver support (archeYR fork, cs9711-rebase branch)"
arch=(x86_64)
url="https://github.com/archeYR/libfprint-CS9711"
license=(LGPL-2.1-or-later)
depends=(
  libgcc
  libstdc++
  glib2
  glibc
  libgudev
  libgusb
  opencv
  openssl
  pixman
)
makedepends=(
  git
  glib2-devel
  gobject-introspection
  gtk-doc
  meson
  python-cairo
  python-gobject
  systemd
  cmake
  doctest
)
checkdepends=(
  cairo
  umockdev
  doctest
)
provides=("libfprint=${pkgver}" "libfprint-2.so" "libfprint-cs9711")
conflicts=(libfprint)
groups=(fprint)
source=("git+https://github.com/archeYR/libfprint-CS9711.git#branch=cs9711-rebase")
sha256sums=('SKIP')

pkgver() {
  cd "$_pkgname"
  _ver="$(git describe --tags --long 2>/dev/null | sed -E -e 's|^[vV]||' -e 's|\-g[0-9a-f]*$||' | tr '-' '+')"
  if [ -z "$_ver" ]; then
    _ver="1.94.10+1"
  fi
  _rev="$(git rev-list --count HEAD)"
  _date="$(git log -1 --date=format:'%Y%m%d' --format='%ad')"
  _hash="$(git rev-parse --short HEAD)"
  printf '%s' "${_ver}.r${_rev}.${_date}.${_hash}"
}

prepare() {
  cd "$_pkgname"

  # Use the newest installed OpenCV pkg-config module (opencv4, opencv5, ...),
  # so the next OpenCV major bump doesn't need another manual edit.
  local _cv
  _cv=$(pkg-config --list-all | awk '{print $1}' | grep -E '^opencv[0-9]+$' | sort -V | tail -n1)
  if [ -z "$_cv" ]; then
    echo "No OpenCV pkg-config module found" >&2
    return 1
  fi
  echo "Using OpenCV module: $_cv"

  # Only patch if upstream doesn't already list this module. (Upstream now
  # uses dependency('opencv4', 'opencv5'); rewriting the first name would
  # duplicate 'opencv5', which meson rejects.)
  local _mb=libfprint/sigfm/meson.build
  if grep -qE "['\"]${_cv}['\"]" "$_mb"; then
    echo "Upstream already supports $_cv; leaving $_mb unchanged"
  else
    sed -i -E "s/dependency\(['\"]opencv[0-9]*['\"]/dependency('${_cv}'/g" "$_mb"
  fi
}

build() {
  local meson_options=(
    -D installed-tests=false
  )
  arch-meson "$_pkgname" build "${meson_options[@]}"
  meson compile -C build
}

package() {
  meson install -C build --destdir "$pkgdir"

  # pacman hook: after dependency updates, warn if libfprint now links
  # against libraries that no longer exist (e.g. an OpenCV soname bump).
  install -d "$pkgdir/usr/share/libalpm/hooks"
  cat > "$pkgdir/usr/share/libalpm/hooks/libfprint-cs9711-check.hook" <<'EOF'
[Trigger]
Operation = Install
Operation = Upgrade
Type = Package
Target = opencv*
Target = glib2
Target = libgusb
Target = libgudev
Target = openssl
Target = pixman
Target = fprintd

[Action]
Description = Checking CS9711 libfprint for missing libraries...
When = PostTransaction
Exec = /bin/sh -c 'm=$(ldd /usr/lib/libfprint-2.so.2 2>/dev/null | grep "not found"); [ -z "$m" ] || { echo "==> WARNING: CS9711 libfprint is linked against missing libraries:"; echo "$m"; echo "==> Fingerprint login will fail until rebuilt: makepkg -sfi in your build dir, then sudo systemctl restart fprintd"; }; exit 0'
EOF
  chmod 644 "$pkgdir/usr/share/libalpm/hooks/libfprint-cs9711-check.hook"
}
