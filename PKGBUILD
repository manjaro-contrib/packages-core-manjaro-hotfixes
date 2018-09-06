# Maintainer: Philip Müller <philm@manjaro.org>

pkgname=manjaro-hotfixes
pkgver=2018.08
pkgrel=6
pkgdesc="Manjaro Linux Hotfixes"
arch=("any")
url="https://manjaro.org/"
license=('GPL2')
depends=('systemd' 'dbus')
source=('99-manjaro.rules' 'org.freedesktop.NetworkManager.Manjaro.conf')
sha256sums=('729c5a8f858e14bc570747e2ce91a2fc4e757a63d9fc9c039728badc6ed41216'
            'd3bda2f77205742445580c6dab2490744a4b779daef149c9ac15726cdf211e11')

package() {
    # Copy files
    install -d -o root -g 102 -m 0750 "${pkgdir}"/etc/polkit-1/rules.d/
    install -d -m 0755 "${pkgdir}"/etc/dbus-1/system.d
    install -m644 ${srcdir}/99-manjaro.rules ${pkgdir}/etc/polkit-1/rules.d/
    install -m644 ${srcdir}/org.freedesktop.NetworkManager.Manjaro.conf ${pkgdir}/etc/dbus-1/system.d/
}
