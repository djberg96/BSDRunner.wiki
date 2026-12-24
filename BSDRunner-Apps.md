# BSDRunner Apps

BSDRunner includes a collection of native-feeling Quickshell tools for running a FreeBSD Hyprland desktop. They share the active BSDRunner theme and keep common desktop and system-management tasks close at hand.

Each section links to a panel-by-panel guide with practical workflows and safety notes.

These screenshots use the **Haas-Bioroid** theme.

Machine-specific network values are blurred for privacy; the complete application interfaces remain visible.

## [Welcome and theme switcher](Welcome-and-Themes)

The welcome screen is the desktop's starting point: switch themes, open common applications, review key bindings, or bring up the power menu.

![BSDRunner welcome screen with theme choices and quick actions](images/apps/welcome.png)

The separate [Themes](Themes) gallery previews every bundled corporate identity and explains what changes across the desktop.

## [Settings](Settings)

Settings provides theme and brightness controls, a keyboard shortcut reference, system information, and links to the other BSDRunner management panels. The [Function Keys](Function-Keys) guide covers the tested ThinkPad-specific mappings.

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

## [WireGuard VPN](WireGuard-VPN)

Manage WireGuard profiles, inspect connection and DNS status, and optionally arm the session-only PF kill switch. The [WireGuard guide](WireGuard-VPN) explains the controls and their limits.

![BSDRunner WireGuard panel with private details obscured](images/apps/wireguard.png)

## [Firewall](Firewall)

The PF application turns a desktop-oriented ruleset into readable controls for outbound access, unsolicited inbound blocking, diagnostics, IPv6 essentials, DHCP, local discovery, logging, and other protections. Changes are validated and confirmation-gated.

![BSDRunner PF desktop protection controls](images/apps/firewall.png)

## [Jails](Jails)

The beginner-focused Jails app presents services rather than raw jail machinery. New Blank FreeBSD, nginx, PostgreSQL, and experimental CPU-only Ollama jails use Blackship 0.5.0+, while existing Bastille and native jails remain visible and operable without migration.

The read-only demo inventory shows a healthy nginx service, a stopped PostgreSQL service, and an external Bastille jail. Selected services expose understandable state, health, resource use, boot behavior, networking, and guarded lifecycle actions; JIDs, manifests, datasets, and runtime names stay in Technical details.

![BSDRunner Jails inventory and beginner map](images/apps/jails-overview.png)

The guided creation flow reviews Blackship project storage, FreeBSD userland, a route-safe private network, service configuration, and exact lifecycle operations before typed confirmation. Per-jail controls include recommended or custom RCTL ceilings, explicit outbound policy and port exposure, temporary read-only source folders, autostart, console access, and stop-first permanent deletion.

| Guided Blackship creation | Resource limits |
| --- | --- |
| ![BSDRunner Blackship service-jail creation workflow](images/apps/jails-wizard.png) | ![BSDRunner Blackship resource-limit editor](images/apps/jails-resources.png) |

![BSDRunner read-only source-folder attachment](images/apps/jails-sources.png)

## [ZFS](ZFS)

The ZFS manager summarizes pool health, datasets, storage and encryption properties, recent snapshots, and dataset actions. Destructive operations remain confirmation-gated.

![BSDRunner ZFS pool and dataset manager](images/apps/zfs.png)

---

The source for every app lives in the [BSDRunner repository](https://github.com/djberg96/BSDRunner).
