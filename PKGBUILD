pkgname=gdl
pkgver=3.40.0
pkgrel=1
pkgdesc="GNOME Docking Library"
arch=('x86_64')
url="https://gitlab.gnome.org/Archive/gdl"
license=('LGPL-2.0-or-later')
depends=(
    'cairo'
    'gdk-pixbuf'
    'glib2'
    'glibc'
    'gtk3'
    'libxml2'
)
makedepends=(
    'git'
    'glib2-devel'
    'gobject-introspection'
    'gtk-doc'
    'intltool'
)
source=(git+https://gitlab.gnome.org/Archive/gdl.git#tag=GDL_${pkgver//./_})
sha256sums=(af014f5d2a4422b740c599bbf0cc0b8d739b18a7519e2b991018bb5f885ffad9)

prepare() {
    cd ${pkgname}

    # Fix build with libxml2 2.12
    git cherry-pick -n 414f83eb4ad9e5576ee3d089594bf1301ff24091

    autoreconf -fvi
}

build() {
    cd ${pkgname}

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var
        --disable-static
        --enable-gtk-doc
        ${configure_options}
    )

    CFLAGS+=" -Wno-error=incompatible-pointer-types"

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}

    make DESTDIR=${pkgdir} install
}
