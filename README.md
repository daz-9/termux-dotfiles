# termux-dotfiles

Standalone dotfiles repository extracted (with full git history) from [`termux_reinstall`](https://github.com/daz-9/termux_reinstall).

## Layout

- `hypr/` — Hyprland Lua config (`hyprland.lua` for `hypr-android`)
- `quickshell/` — Quickshell Wayland/Hyprland/X11 configs, launchers, and QML `components/`
- `wayland/` — Sway, SwayFX, Foot, and Wayland session launchers
- `x11/` — bspwm, sxhkd, polybar, rofi, Chromium/Firefox, GTK, cursors, Xresources
- `nvim/` — Neovim plugin specs
- `shell/` — Starship prompt config
- `tmux/` — `tmux.conf`
- `termux/` — Termux `colors.properties`
- `lazygit/` — `config.yml`

## Usage with `termux_reinstall`

`termux_reinstall` automatically resolves dotfiles from `~/projects/termux-dotfiles` (override via `TERMUX_DOTFILES_DIR` or `TERMUX_DOTFILES_REPO`).
