# Maintainer: Philip Müller <philm@manjaro.org>

pkgname=manjaro-hotfixes
pkgver=2018.08
pkgrel=2
pkgdesc="Manjaro Linux Hotfixes"
arch=("any")
url="https://manjaro.org/"
license=('GPL2')
depends=('systemd' 'dbus')
source=('99-manjaro.rules' 'org.freedesktop.NetworkManager.Manjaro.conf')
sha256sums=('e2e0b74ea78025d93b83801a05658ae8deab1fb013ff2862f0e02748d0cb61af'
            'd3bda2f77205742445580c6dab2490744a4b779daef149c9ac15726cdf211e11')

package() {
    # Copy files
    mkdir -p ${pkgdir}/etc/{polkit-1/rules.d,dbus-1/system.d}
    install -m644 ${srcdir}/99-manjaro.rules ${pkgdir}/etc/polkit-1/rules.d/
    install -m644 ${srcdir}/org.freedesktop.NetworkManager.Manjaro.conf ${pkgdir}/etc/dbus-1/system.d/
}
