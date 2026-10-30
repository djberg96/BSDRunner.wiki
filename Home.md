# BSDRunner Wiki

Welcome to the BSDRunner wiki.

- [BSDRunner Apps](BSDRunner-Apps) — visual overview and entry point for the custom desktop tools

## Under the hood

BSDRunner is a FreeBSD 15 desktop built on Wayland. It uses **Hyprland**—not Sway—as its compositor and window manager, with **Waybar** for the top bar and **Quickshell/QML** for the custom panels and system-management apps shown in this wiki.

The supporting desktop pieces include **Rofi for Wayland** as the general application launcher, **Kitty** as the terminal, **swww** for themed wallpapers, and `xdg-desktop-portal-hyprland` for desktop integration. BSDRunner's management apps sit close to the operating system, presenting guarded interfaces over native FreeBSD facilities such as `pkg`, ZFS, PF, `local_unbound`, and jails, with Bastille integration where appropriate.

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
