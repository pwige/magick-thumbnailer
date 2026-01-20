pkgname=magick-thumbnailer
pkgver=1.0.0
pkgrel=1
pkgdesc='A simple ImageMagick-based thumbnailer'
arch=('x86_64')
url="https://github.com/pwige/magick-thumbnailer"
license=('MIT')
depends=('imagemagick')
makedepends=('git')
source=("${pkgname}::git+${url}.git#tag=${pkgver}")
b2sums=('SKIP')

package() {
	cd "$pkgname"
	mkdir -p ${pkgdir}/usr/share/thumbnailers
	cp src/*.thumbnailer ${pkgdir}/usr/share/thumbnailers/
}
