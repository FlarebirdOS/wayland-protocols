pkgname=wayland-protocols
pkgver=1.45
pkgrel=1
pkgdesc="Specifications of extended Wayland protocols"
arch=('x86_64')
url="https://wayland.freedesktop.org"
license=('MIT')
makedepends=(
    'meson'
    'wayland'
)
source=(https://gitlab.freedesktop.org/wayland/wayland-protocols/-/releases/${pkgver}/downloads/${pkgname}-${pkgver}.tar.xz)
sha256sums=(4d2b2a9e3e099d017dc8107bf1c334d27bb87d9e4aff19a0c8d856d17cd41ef0)

build() {
    cd ${pkgname}-${pkgver}

    local meson_args=(
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}-${pkgver}

    ${meson_install} ${pkgdir}
}
