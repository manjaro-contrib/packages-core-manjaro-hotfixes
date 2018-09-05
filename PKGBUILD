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
sha256sums=('176be346a79d04e3ac19d786303d806b7606adbbfaf55b54b04b616a6f7a4c56'
            'd3bda2f77205742445580c6dab2490744a4b779daef149c9ac15726cdf211e11')

package() {
    # Copy files
    install -d -o root -g 102 -m 0750 "${pkgdir}"/etc/polkit-1/rules.d/
    install -d -m 0755 "${pkgdir}"/etc/dbus-1/system.d
    install -m644 ${srcdir}/99-manjaro.rules ${pkgdir}/etc/polkit-1/rules.d/
    install -m644 ${srcdir}/org.freedesktop.NetworkManager.Manjaro.conf ${pkgdir}/etc/dbus-1/system.d/
}
