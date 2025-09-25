pkgname=openxr
pkgver=1.1.52
pkgrel=1
pkgdesc="An open standard for virtual reality and augmented reality platforms and devices"
arch=('x86_64')
url="https://www.khronos.org/openxr/"
license=('Apache-2.0')
depends=(
    'jsoncpp'
    'libglvnd'
    'libx11'
    'libxrandr'
    'libxxf86vm'
    'vulkan-loader'
)
makedepends=(
    'cmake'
    'mesa'
    'ninja'
    'python'
    'vulkan-headers'
    'wayland'
)
source=(https://github.com/KhronosGroup/OpenXR-SDK-Source/releases/download/release-${pkgver}/OpenXR-SDK-Source-release-${pkgver}.tar.gz)
sha256sums=(cbba015abc192101b82f35a616913a13392c75b7d4bcd968e82313126e1706c0)

build() {
    cd OpenXR-SDK-Source-release-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D BUILD_TESTS=ON
        -D PRESENTATION_BACKEND=xlib
        -D DYNAMIC_LOADER=ON
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd OpenXR-SDK-Source-release-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
