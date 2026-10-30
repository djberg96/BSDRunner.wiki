# BSDRunner Wiki

Welcome to the BSDRunner wiki.

- [BSDRunner Apps](BSDRunner-Apps) — visual overview and entry point for the custom desktop tools

## Under the hood

BSDRunner is a [FreeBSD 15](https://www.freebsd.org/) desktop built on [Wayland](https://wayland.freedesktop.org/). It uses [Hyprland](https://hypr.land/) as its compositor and window manager, with [Waybar](https://github.com/Alexays/Waybar) for the top bar and [Quickshell/QML](https://quickshell.org/) for the custom panels and system-management apps shown in this wiki.

The supporting desktop pieces include [Rofi for Wayland](https://davatorium.github.io/rofi/) as the general application launcher, [Kitty](https://sw.kovidgoyal.net/kitty/) as the terminal, [swww](https://github.com/LGFae/swww) for themed wallpapers, and [xdg-desktop-portal-hyprland](https://github.com/hyprwm/xdg-desktop-portal-hyprland) for desktop integration. BSDRunner's management apps sit close to the operating system, presenting guarded interfaces over native FreeBSD facilities such as `pkg`, ZFS, PF, `local_unbound`, and jails, with [Bastille](https://bastillebsd.org/) integration where appropriate.

## App guides

- [Welcome and Themes](Welcome-and-Themes)
- [App Launcher](App-Launcher)
- [Battery](Battery)
- [Files](Files)
- [Software](Software)
- [Memory](Memory)
- [DNS Cache](DNS-Cache)
- [Network](Network)
- [Firewall](Firewall)
- [Jails](Jails)
- [ZFS](ZFS)
