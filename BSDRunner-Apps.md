# BSDRunner Apps

BSDRunner includes a collection of native-feeling Quickshell tools for running a FreeBSD Hyprland desktop. They share the active BSDRunner theme and keep common desktop and system-management tasks close at hand.

Each section links to a panel-by-panel guide with practical workflows and safety notes.

These screenshots use the **Haas-Bioroid** theme.

Machine-specific network values are blurred for privacy; the complete application interfaces remain visible.

## [Welcome and theme switcher](Welcome-and-Themes)

The welcome screen is the desktop's starting point: switch themes, open common applications, review key bindings, or bring up the power menu.

![BSDRunner welcome screen with theme choices and quick actions](images/apps/welcome.png)

The separate [Themes](Themes) gallery previews every bundled corporate identity and explains what changes across the desktop.

## App launcher and battery controls

The compact app launcher exposes BSDRunner tools alongside frequently used desktop applications. The battery popover shows charge state and lets the user choose the low-battery alert threshold.

Detailed guides: [App Launcher](App-Launcher) and [Battery](Battery).

| App launcher | Battery controls |
| --- | --- |
| ![BSDRunner app launcher](images/apps/app-launcher.png) | ![BSDRunner battery status and alert threshold controls](images/apps/battery.png) |

## [Files](Files)

A lightweight file manager with places, breadcrumbs, filtering, directory creation, hidden-file controls, and sortable metadata.

![BSDRunner Files browsing the BSDRunner repository](images/apps/files.png)

## [Software](Software)

The package browser brings the FreeBSD package catalog into the desktop. It supports browsing, filtering, package details, dependency display, installation, removal, targeted upgrades, and guarded upgrade-all transactions.

![BSDRunner Software browsing the FreeBSD package catalog](images/apps/software.png)

## [Memory](Memory)

The memory inspector groups processes by executable and reports private resident memory, process count, and CPU use without Linux-specific tooling.

![BSDRunner private resident memory inspector](images/apps/memory.png)

## [DNS cache](DNS-Cache)

The DNS tool manages the local Unbound cache, shows service and boot state, switches between network DNS and the local cache, restarts or flushes the resolver, and provides lookup testing.

![BSDRunner DNS cache status and controls](images/apps/dns-cache.png)

## [Network](Network)

The network center combines Wi-Fi status and recovery, access-point scanning, diagnostics, event logs, network tools, and printer discovery in one application.

![BSDRunner network center](images/apps/network.png)

## [Firewall](Firewall)

The PF application turns a desktop-oriented ruleset into readable controls for outbound access, unsolicited inbound blocking, diagnostics, IPv6 essentials, DHCP, local discovery, logging, and other protections. Changes are validated and confirmation-gated.

![BSDRunner PF desktop protection controls](images/apps/firewall.png)

## [Jails](Jails)

The beginner-focused Jails app presents native and Bastille jails as a readable inventory, explains the storage/userland/network/config/lifecycle model, and keeps guarded management actions close to the selected jail.

This demo inventory intentionally mixes existing native jails (`web` and `postgres`) with a Bastille-managed jail (`build`). BSDRunner can discover native jails and expose basic lifecycle actions for them, but the guided **Create Basic Jail** workflow requires Bastille; it does not create native jails when Bastille is absent.

![BSDRunner Jails inventory and beginner map](images/apps/jails-overview.png)

The guided creation flow walks through Bastille storage, the FreeBSD userland and jail type, networking, configuration, and final lifecycle confirmation. Existing Bastille jails can also receive explicit outbound policies, port forwards, and allowlisted service management; the service view recognizes an existing host-to-jail mapping instead of suggesting a duplicate.

| Guided jail creation | Port forwarding and nginx management |
| --- | --- |
| ![BSDRunner guided basic-jail creation wizard](images/apps/jails-wizard.png) | ![BSDRunner Jails port forwarding and nginx service controls](images/apps/jails-services.png) |

## [ZFS](ZFS)

The ZFS manager summarizes pool health, datasets, storage and encryption properties, recent snapshots, and dataset actions. Destructive operations remain confirmation-gated.

![BSDRunner ZFS pool and dataset manager](images/apps/zfs.png)

---

The source for every app lives in the [BSDRunner repository](https://github.com/djberg96/BSDRunner).
