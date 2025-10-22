pkgname=rhash
_pkgname=RHash
pkgver=1.4.6
pkgrel=1
pkgdesc="Utility for verifying hash sums of files"
arch=('x86_64')
url="https://github.com/rhash/RHash"
license=('0BSD')
depends=('glibc')
backup=(etc/rhashrc)
source=(https://github.com/rhash/RHash/archive/v${pkgver}/RHash-${pkgver}.tar.gz)
sha256sums=(9f6019cfeeae8ace7067ad22da4e4f857bb2cfa6c2deaa2258f55b2227ec937a)

build() {
    cd RHash-${pkgver}

    local configure_args=(
        --prefix=/usr
        --libdir=/usr/lib64
        --sysconfdir=/etc
        --extra-cflags="${CFLAGS}"
        --extra-ldflags="${LDFLAGS}"
        --cc="${CHOST}-gcc"
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd RHash-${pkgver}

    make DESTDIR=${pkgdir} install

    # Install library, since the makefiles are still broken
     make -C librhash DESTDIR=${pkgdir} install-lib-headers install-lib-shared install-so-link
}
