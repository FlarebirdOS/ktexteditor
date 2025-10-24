pkgname=ktexteditor
pkgver=6.19.0
pkgrel=1
pkgdesc="Advanced embeddable text editor"
arch=('x86_64')
url="https://community.kde.org/Frameworks"
license=(
    'LGPL-2.0-only'
    'LGPL-3.0-only'
)
groups=('kf6')
depends=(
    'gcc-libs'
    'glibc'
    'karchive'
    'kauth'
    'kcodecs'
    'kcolorscheme'
    'kcompletion'
    'kconfig'
    'kconfigwidgets'
    'kcoreaddons'
    'kguiaddons'
    'ki18n'
    'kio'
    'kitemviews'
    'kparts'
    'kwidgetsaddons'
    'kxmlgui'
    'qt6-qtdeclarative'
    'qt6-qtbase'
    'qt6-qtspeech'
    'sonnet'
    'syntax-highlighting'
)
makedepends=(
    'cmake'
    'doxygen'
    'extra-cmake-modules'
    'qt6-qttools'
)
source=(https://download.kde.org/stable/frameworks/${pkgver%.*}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(f2382910fe32e92bfd07def4e8f53d58d85725194a244123d938ab0c42a807f1)

build() {
    cd ${pkgname}-${pkgver}

local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D CMAKE_SKIP_INSTALL_RPATH=ON
        -D BUILD_TESTING=OFF
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
