# BSDRunner Wiki

Welcome to the BSDRunner wiki.

- [BSDRunner Apps](BSDRunner-Apps) — visual overview and entry point for the custom desktop tools
- [Themes](Themes) — visual gallery of the Default, Haas-Bioroid, Jinteki, NBN, and Weyland identities

## Under the hood

BSDRunner is a [FreeBSD 15](https://www.freebsd.org/) desktop built on [Wayland](https://wayland.freedesktop.org/). It uses [Hyprland](https://hypr.land/) as its compositor and window manager, with [Waybar](https://github.com/Alexays/Waybar) for the top bar and [Quickshell/QML](https://quickshell.org/) for the custom panels and system-management apps shown in this wiki.

The supporting desktop pieces include [Rofi for Wayland](https://davatorium.github.io/rofi/) as the general application launcher, [Kitty](https://sw.kovidgoyal.net/kitty/) as the terminal, [swww](https://github.com/LGFae/swww) for themed wallpapers, and [xdg-desktop-portal-hyprland](https://github.com/hyprwm/xdg-desktop-portal-hyprland) for desktop integration. BSDRunner's management apps sit close to the operating system, presenting guarded interfaces over native FreeBSD facilities such as `pkg`, ZFS, PF, `local_unbound`, and jails. New service jails use [Blackship](https://github.com/seuros/blackship), while existing Bastille and native jails retain compatibility paths.

### Why Hyprland?

BSDRunner aims to be a small, composable Wayland desktop with a strong visual identity. Hyprland provides dynamic tiling and floating windows, workspaces and gestures, plus visual hooks for animated transitions, rounded borders, blur, and theme-driven colors. At the same time, it leaves room for BSDRunner to assemble its own bar, launcher, panels, and system tools from Waybar, Rofi, and Quickshell instead of adopting a full desktop environment.

`swww` is a natural fit for that design: runtime wallpaper changes, transitions, animated-image support, and a scriptable interface all complement BSDRunner's themes and workspace-based wallpaper rotation.

## App guides

- [Welcome and Themes](Welcome-and-Themes)
- [Settings](Settings)
- [Function Keys](Function-Keys)
- [Themes gallery](Themes)
- [App Launcher](App-Launcher)
- [Battery](Battery)
- [Files](Files)
- [Software](Software)
- [Memory](Memory)
- [DNS Cache](DNS-Cache)
- [Network](Network)
- [WireGuard VPN](WireGuard-VPN)
- [Firewall](Firewall)
- [Jails](Jails)
- [ZFS](ZFS)
