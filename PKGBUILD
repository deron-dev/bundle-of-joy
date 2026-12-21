# Maintainer: Deron Parker <TODO:email>
pkgname=derons-bundle-of-joy
pkgver=2026.12.21.165457
pkgrel=1
pkgdesc="A selection of software."
arch=(any)
#url="https://example.com"
license=(MIT)

conflicts=(rust) # Avoid non-rustup installation
#provides=(rust)

install="$pkgname.install"

depends=(

    dust
    flatpak
    git
    jq
    keepassxc
    libfido2
    neovim
    ripgrep
    rofi
    tealdeer
    tmux
    tree

)

pkgver() {
    date -u +%Y.%m.%d.%H%M%S
}
