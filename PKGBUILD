# Maintainer: Deron Parker <TODO:email>
pkgname=derons-bundle-of-joy
pkgver=2026.12.28.012509
pkgrel=1
pkgdesc="A selection of software."
arch=(any)
#url="https://example.com"
license=(MIT)

conflicts=(rust) # Avoid non-rustup installation
#provides=(rust)

install="$pkgname.install"

depends=(

    7zip
    betterbird-bin
    blueman
    curl
    dust
    fd
    ffmpeg
    flameshot qt6-imageformats
    flatpak
    fzf
    ghostty
    git
    jq
    keepassxc
    libreoffice-fresh
    mate-polkit
    neovim tree-sitter-cli
    pam-u2f libfido2
    paru
    qt5ct qt6ct # to config dark mode 4 qt apps
    rclone
    ripgrep
    ripgrep
    rofi
    rsync
    signal-desktop
    tealdeer
    thunar gvfs thunar-volman thunar-archive-plugin
    tmux
    tree
    ttf-firacode-nerd
    vscodium
    zellij

    i3status-rust # for sway bar
    swaylock

)

pkgver() {
    date -u +%Y.%m.%d.%H%M%S
}
