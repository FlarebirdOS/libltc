pkgname=libltc
pkgver=1.3.2
pkgrel=1
pkgdesc="Linear/Logitudinal Time Code (LTC) Library"
arch=('x86_64')
url="https://x42.github.io/libltc/"
license=('LGPL-3.0-or-later')
depends=('glibc')
makedepends=('doxygen')
source=(https://github.com/x42/libltc/releases/download/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(0a6d42cd6c21e925a27fa560dc45ac80057d275f23342102825909c02d3b1249)

prepare() {
    cd ${pkgname}-${pkgver}

    autoreconf -fiv
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
    doxygen
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install

    install -vDm 644 {AUTHORS,ChangeLog,README.md} -t ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}
    install -vDm 644 doc/html/*.{css,html,js,png} -t ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}/html/
}
