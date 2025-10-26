pkgname=(
    bubblewrap
    bubblewrap-suid
)
pkgbase=bubblewrap
pkgver=0.11.0
pkgrel=1
pkgdesc="Unprivileged sandboxing tool"
arch=(x86_64)
url="https://github.com/containers/bubblewrap"
license=('LGPL-2.0-or-later')
depends=(
    'gcc-libs'
    'glibc'
    'libcap'
)
makedepends=(
    'bash-completion'
    'docbook-xsl'
    'git'
    'libxslt'
    'meson'
)
source=(git+ssh://git@github.com/containers/bubblewrap#tag=v${pkgver})
sha256sums=(7548a7381750f818e35048f9e6b49c96b4e9b991012cad21272df10d47eaa452)

build() {
    cd ${pkgbase}

    local meson_args=(
        -D selinux=disabled
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package_bubblewrap() {
    cd ${pkgbase}

    ${meson_install} ${pkgdir}
}

package_bubblewrap-suid() {
    pkgdesc+=" (setuid variant)"
    conflicts=('bubblewrap')

    cd ${pkgbase}

    ${meson_install} ${pkgdir}

    chmod u+s ${pkgdir}/usr/bin/bwrap
}
