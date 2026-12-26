# Maintainer: Parch Linux
pkgname=parch-secureboot
pkgver=1
pkgrel=4
pkgdesc='Opt-in shim-based Secure Boot setup for Parch Linux'
arch=('x86_64')
url='https://parchlinux.com/'
license=('GPL-3.0-only')
depends=(
  'bash'
  'coreutils'
  'efibootmgr'
  'findutils'
  'gawk'
  'gnupg'
  'grep'
  'mokutil'
  'openssl'
  'sbsigntools'
  'sed'
  'shim-signed-bin'
  'systemd-ukify'
  'util-linux'
)
optdepends=(
  'grub: standalone GRUB Secure Boot backend'
  'refind: rEFInd Secure Boot backend'
)
source=(
  'parch-secureboot'
  'zzzz99-parch-secureboot.hook'
)
sha256sums=(
  'cd0db225071f0220a8e7c1022d80af4a7b1c1083aeb29b4e7144d6984650fc87'
  '883545847cd2ef8c49e95138a5381eba763a9b4473df7b61be4d06d521204eb1'
)

package() {
  install -Dm755 "$srcdir/parch-secureboot" "$pkgdir/usr/bin/parch-secureboot"
  install -Dm644 "$srcdir/zzzz99-parch-secureboot.hook" "$pkgdir/usr/share/libalpm/hooks/zzzz99-parch-secureboot.hook"
}
