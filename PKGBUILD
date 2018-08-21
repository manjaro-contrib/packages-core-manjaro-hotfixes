# Maintainer: Philip Müller <philm@manjaro.org>

pkgname=manjaro-hotfixes
pkgver=2018.08
pkgrel=1
pkgdesc="Manjaro Linux Hotfixes"
arch=("any")
url="https://manjaro.org/"
license=('GPL2')
depends=('systemd' 'dbus')
source=('99-manjaro.rules' 'org.freedesktop.NetworkManager.Manjaro.conf')
sha256sums=('332fad250263294f313df1a2c6b0e550a7ea436d7bc626a31ae56edc1c6c9f06')

package() {
    # Copy files
    mkdir -p ${pkgdir}/etc/{polkit-1/rules.d,dbus-1/system.d}
    install -m644 ${srcdir}/99-manjaro.rules ${pkgdir}/etc/polkit-1/rules.d/
    install -m644 ${srcdir}/org.freedesktop.NetworkManager.Manjaro.conf ${pkgdir}/etc/dbus-1/system.d/
}
