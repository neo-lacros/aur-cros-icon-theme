# Maintainer: Shadichy <shadichy@blisslabs.org>

pkgname=cros-icon-theme
pkgver=0.1.0
pkgrel=1
pkgdesc='ChromeOS icon theme for Linux (CrosIcons light and dark)'
arch=('any')
url='https://github.com/neo-lacros/cros-icon-theme'
license=('BSD-3-Clause')
depends=('hicolor-icon-theme')
optdepends=('cros-gtk-theme: matching ChromeOS Jelly GTK 2/3/4 themes'
            'cros-qt-theme: matching ChromeOS Jelly Qt 5/6 & Kvantum themes')
makedepends=('python' 'git')
options=('!strip' '!debug')

_chromium_src=""

_resolve_chromium_src() {
  _chromium_src=""
  local base=""
  [[ -n "${CHROMIUM_LOCAL_SRC:-}" ]] || return 0
  base="$(cd "${startdir:-$PWD}" && cd "${CHROMIUM_LOCAL_SRC}" 2>/dev/null && pwd)" || return 0
  [[ -d "${base}/ash/resources/vector_icons" ]] && _chromium_src="${base}"
  [[ -z "${_chromium_src}" && -d "${base}/src/ash/resources/vector_icons" ]] && _chromium_src="${base}/src"
  [[ -z "${_chromium_src}" && -d "${base}/chromium/src/ash/resources/vector_icons" ]] && _chromium_src="${base}/chromium/src"
  return 0
}

_resolve_chromium_src
source=(
  'LICENSE'
  'cros-icon-theme::git+https://github.com/neo-lacros/cros-icon-theme.git#tag=v${pkgver}'
)
sha256sums=(
  'a6a03dff45a0e9613cd1c43475acf8ffda1be00624b3ee9fdb7d96a810daa653'
  'SKIP'
)
if [[ -z "${_chromium_src}" ]]; then
  source+=('chromium-src::git+https://chromium.googlesource.com/chromium/src.git#branch=main')
  sha256sums+=('SKIP')
fi

prepare() {
  _resolve_chromium_src
  [[ -n "${_chromium_src}" ]] && return 0

  cd "${srcdir}/chromium-src"
  git sparse-checkout init --cone
  git sparse-checkout set \
    ash/resources/vector_icons \
    ash/webui \
    chromeos/ui/vector_icons \
    ui/file_manager/file_manager/foreground/images
  git checkout --force HEAD
}

build() {
  _resolve_chromium_src
  local chromium_src="${_chromium_src}"
  [[ -n "${chromium_src}" ]] || chromium_src="${srcdir}/chromium-src"

  rm -rf "${srcdir}/out"
  python3 "${srcdir}/cros-icon-theme/gen_cros_icons.py" \
    --src "${chromium_src}" \
    --out "${srcdir}/out"
}

package() {
  install -dm755 "${pkgdir}/usr/share/icons"
  cp -a "${srcdir}/out/CrosIcons" "${pkgdir}/usr/share/icons/CrosIcons"
  cp -a "${srcdir}/out/CrosIcons-Dark" "${pkgdir}/usr/share/icons/CrosIcons-Dark"
  install -Dm644 "${srcdir}/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
