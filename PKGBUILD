pkgname=libxdmcp
pkgver=1.1.5
pkgrel=1
pkgdesc="X11 Display Manager Control Protocol library"
arch=('x86_64')
url="https://xorg.freedesktop.org/"
license=('MIT-open-group')
depends=(
    'glibc'
    'xorgproto'
)
makedepends=('xorg-util-macros')
source=(https://www.x.org/pub/individual/lib/libXdmcp-${pkgver}.tar.xz)
sha256sums=(d8a5222828c3adab70adf69a5583f1d32eb5ece04304f7f8392b6a353aa2228c)

build() {
    cd libXdmcp-${pkgver}

    local configure_args=(
        --sysconfdir=/etc
        --disable-static
        --docdir=/usr/share/doc/libXdmcp-${pkgver}
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd libXdmcp-${pkgver}

    make DESTDIR=${pkgdir} install
}
