# Settings

BSDRunner Settings collects links to desktop and system controls, along with Appearance, Keyboard Shortcuts, and System Info panels.

Open it with `Super+I` or run:

```sh
sh ~/.config/bsdrunner/scripts/bsdrunner-settings.sh
```

## Appearance

Choose a BSDRunner theme and adjust screen brightness when a supported backlight is available. See [Themes](Themes) for the theme gallery.

## Keyboard Shortcuts

Browse the Hyprland bindings and their actions. The edit buttons open the Lua configuration or legacy bindings file in an editor; save changes and reload Hyprland if needed. Some laptop function keys arrive as machine-specific ACPI events rather than Hyprland bindings, so they may not appear in this list. See [Function Keys](Function-Keys) for the tested ThinkPad configuration.

## System Info

View hardware, software, display, memory, and storage details and use **Refresh** to update them. When available, the panel uses `fastfetch` JSON and falls back to native FreeBSD information where necessary.

## Other controls

Settings also links to Network, Power & Lock, Firewall, Encrypted DNS, Software, Storage & ZFS, Jails, Date & Time, and Battery. Those controls open their respective panels; see the [app guides](Home#app-guides) for details.
