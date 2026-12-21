# Maintainer: Deron Parker <TODO:email>
pkgname=derons-bundle-of-joy
pkgver=2026.12.21.220452
pkgrel=1
pkgdesc="A selection of software."
arch=(any)
#url="https://example.com"
license=(MIT)

conflicts=(rust) # Avoid non-rustup installation
#provides=(rust)

install="$pkgname.install"

depends=(

    betterbird-bin protonmail-bridge
    curl
    dust
    fd
    flameshot qt6-imageformats
    flatpak
    fzf
    ghostty
    git
    jq
    keepassxc
    libfido2
    libreoffice-fresh
    mate-polkit
    neovim tree-sitter-cli
    ripgrep
    ripgrep
    rofi
    tealdeer
    tmux
    tree
    ttf-firacode-nerd
    vscodium
    zellij

)

pkgver() {
    date -u +%Y.%m.%d.%H%M%S
}
