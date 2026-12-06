<h1 align="center">Dotfiles</h1>

### Stack

| Category        | Program                                                                                          |
| --------------- | ------------------------------------------------------------------------------------------------ |
| WM / Compositor | [umbriel](https://github.com/noctalia-dev/umbriel)                                                |
| Compositor (alt.) | [Hyprland](https://hypr.land)                                                                     |
| Desktop shell   | [noctalia](https://github.com/noctalia-dev/noctalia)                                             |
| Shell           | [fish](https://github.com/fish-shell/fish-shell) + [starship](https://github.com/starship/starship) |
| File manager    | [yazi](https://github.com/sxyazi/yazi)                                                           |

### Layout

- `global/` — shared configs (fish, starship, yazi, foot, fastfetch, noctalia, yt-dlp)
- `umbriel/` — Umbriel config (compositor, keybinds, window rules), autostart on tty1
- `hyprland/` — Hyprland Lua config (kompositor alternatif), autostart on tty1

### Install

```bash
git clone https://github.com/szmaou/dotfiles.git ~/.dotfiles && cd ~/.dotfiles
stow --no-folding -d . -t ~ global
stow --no-folding -d . -t ~ umbriel   # atau hyprland, jangan keduanya
```

Butuh `stow`. Daftar paket sistem (official, AUR, flatpak) ada di `pkg.txt`.

### Hyprland (alternatif)
`hyprland/` berisi config Lua untuk Hyprland sebagai alternatif `umbriel/`. Keduanya sama-sama menyediakan `~/.config/fish/conf.d/autostart.fish`, jadi **hanya satu yang boleh ter-stow**.

Ganti kompositor dengan stow manual:
```bash
cd ~/.dotfiles

# umbriel -> hyprland
stow --no-folding -d . -t ~ -D umbriel
stow --no-folding -d . -t ~ hyprland

# hyprland -> umbriel
stow --no-folding -d . -t ~ -D hyprland
stow --no-folding -d . -t ~ umbriel
```
Keduanya autostart di tty1. Runtime Hyprland butuh `hyprland` + `xdg-desktop-portal-hyprland`. Portal umbriel dan Hyprland boleh terpasang bersamaan: tidak ada konflik paket, dan `xdg-desktop-portal` memilih backend dari `XDG_CURRENT_DESKTOP` (`umbriel` vs `Hyprland`). Install sekali:
```bash
sudo pacman -S --needed xdg-desktop-portal-hyprland
```
Setelah ganti kompositor, logout penuh agar sesi systemd/portal lama tidak dipakai ulang. Noctalia generate `~/.config/hypr/noctalia.lua`; config memuatnya dengan `pcall` dan punya warna fallback statis.
