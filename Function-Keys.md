# Function Keys

This page describes the working configuration on a ThinkPad X1 Carbon Gen 9 running FreeBSD and BSDRunner. The physical symbols, firmware events, and required setup vary between laptops. Several entries below are **machine-specific opt-ins**, not universal BSDRunner defaults.

| Key | Action on the tested ThinkPad |
| --- | --- |
| F1 | Toggle speaker mute. |
| F2 / F3 | Lower / raise speaker volume. |
| F4 | Toggle microphone mute. Check the Input Devices meter in the audio controls when testing a microphone. |
| F5 / F6 | Decrease / increase display brightness. Settings → Appearance also has a brightness control. |
| F7 | Open the display-mode chooser: Laptop only, Duplicate, Extend, or External only. |
| F8 | Toggle the configured Wi-Fi interfaces and ThinkPad Bluetooth control, then restore their previous states on the next press. |
| F9 | Open or close the BSDRunner notification center. |
| F10 | Ask for confirmation, then switch to a configured iPhone hotspot. |
| F11 | Ask for confirmation, then restore the Wi-Fi network used before F10. |
| F12 (star) | Open or close clipboard history. |

## Display and wireless keys

F7 needs a connected external display. Single-display choices ask you to keep the setting and restore both displays if you do not confirm in time. For a graphical way to arrange displays, `wdisplays` can adjust their layout. Some monitor and adapter combinations may need a different resolution or refresh rate before an image appears.

F8 controls the FreeBSD Wi-Fi interfaces and the ThinkPad Bluetooth switch that the script can access. It should not be assumed to power down every possible radio. Turning Wi-Fi off interrupts network connections. Bluetooth visibility in the Network window is a separate setting: hiding the laptop from discovery does not turn Bluetooth off.

## Hotspot shortcuts

F10 and F11 use a saved Wi-Fi profile and a local hotspot name. Both present a menu with **Cancel** selected by default. They temporarily interrupt connectivity when switching networks.

1. Enable Personal Hotspot on the phone and join it once using Network settings. Verify the profile was saved: a successful connection alone is not proof of persistence. If the app says the profile could not be saved, it may disappear after the Wi-Fi service restarts.
2. Configure the exact hotspot SSID, using the name shown in Network settings. This file contains the network name, not the Wi-Fi password:

   ```sh
   mkdir -p ~/.config/bsdrunner
   jq -n --arg ssid 'Your iPhone network name' '{ssid: $ssid}' > ~/.config/bsdrunner/hotspot.json
   ```

3. Reconnect to the regular Wi-Fi network. With the ThinkPad hotspot watcher enabled, press F10 and choose **Connect to iPhone hotspot**.
4. Press F11 and choose **Restore previous Wi-Fi**. The shortcut tries the previous access point first and falls back to the same network if that access point is unavailable. Normal roaming can change the access point later.

F11 can restore a previous network only when F10 recorded it. If the hotspot was joined manually, return to the regular network manually first. If F10 cannot connect, it attempts to restore the previous connection.

## Hardware-specific setup

The volume and brightness bindings in the shipped Hyprland configuration use standard `XF86` key names. The tested ThinkPad reports several other physical keys through FreeBSD `acpi_ibm` events instead. BSDRunner includes opt-in watchers for microphone mute (`0x1b`), displays (`0x07`), wireless controls (`0x05`), notifications (`0x17`), and hotspot connect/restore (`0x18` / `0x19`). Enable these only after verifying the events on the specific machine; event values are not guaranteed to mean the same thing on other ThinkPads. The tested laptop starts its watchers from its local `~/.config/hypr/conf/custom.lua`.

The star key on the tested machine also required a local `acpi_ibm` driver change to produce `XF86Favorites`; without it, **Fn+F12** sends the ordinary F12 key, which BSDRunner binds to clipboard history. The [driver patch in the BSDRunner repository](https://github.com/djberg96/BSDRunner/tree/main/patches/freebsd) is hardware-specific; check the status of the [FreeBSD change](https://github.com/freebsd/freebsd-src/pull/2595) before applying it to another system.

The clipboard panel needs Quickshell, `cliphist`, and Wayland clipboard tools. The display chooser uses Rofi; brightness controls require a working backlight interface. Key availability and privileged network operations also depend on the local FreeBSD configuration.

See [Settings](Settings) for the general shortcut reference and [Network](Network) for Wi-Fi controls.
