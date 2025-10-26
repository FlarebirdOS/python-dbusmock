pkgname=python-dbusmock
pkgver=0.37.1
pkgrel=1
pkgdesc="Mock D-Bus objects for tests"
arch=('x86_64')
url="https://github.com/martinpitt/python-dbusmock"
license=('LGPL-3.0-or-later')
depends=(
    'glib2'
    'python'
    'python-dbus-python'
    'python-pygobject3'
)
makedepends=(
    'python-build'
    'python-installer'
    'python-setuptools'
    'python-setuptools-scm'
    'python-wheel'
)
source=(https://github.com/martinpitt/python-dbusmock/archive/${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(3a46a0b9fd4541fa8f12c70d3f0a85b426a182d7d251ca04494565d7fc6e11e3)

build() {
    cd ${pkgname}-${pkgver}

    export SETUPTOOLS_SCM_PRETEND_VERSION="${pkgver%%+*}"

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
