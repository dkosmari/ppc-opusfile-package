_pkgname=opusfile
pkgname="ppc-${_pkgname}"
pkgver=0.12
pkgrel=1
pkgdesc='Library for opening, seeking, and decoding .opus files.'
arch=('any')
url='https://www.opus-codec.org'
license=('BSD-3-Clause')
groups=('ppc-portlibs')
depends=('ppc-libogg'
         'ppc-libopus')
makedepends=('dkp-toolchain-vars'
             'ppc-pkg-config')
options=(!buildflags !strip libtool staticlibs)
source=("https://downloads.xiph.org/releases/opus/${_pkgname}-${pkgver}.tar.gz")

build() {
    source "${DEVKITPRO}/ppcvars.sh"

    cd "${srcdir}/${_pkgname}-${pkgver}"
    
    ./configure \
        --host=powerpc-eabi \
        --prefix="${PORTLIBS_PREFIX}" \
        --disable-shared \
        --enable-static \
        --enable-fixed-point \
        --disable-examples \
        --disable-doc \
        --disable-http

    make
}

package() {
    source "${DEVKITPRO}/ppcvars.sh"

    cd "${srcdir}/${_pkgname}-${pkgver}"

    make install DESTDIR="${pkgdir}"

    rm -r "${pkgdir}${PORTLIBS_PREFIX}/share"

    install -Dm 644 COPYING -t "${pkgdir}${PORTLIBS_PREFIX}/licenses/${pkgname}"
}

sha256sums=('118d8601c12dd6a44f52423e68ca9083cc9f2bfe72da7a8c1acb22a80ae3550b')
