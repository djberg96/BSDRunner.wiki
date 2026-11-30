# Network

The Network app combines Wi-Fi state, access-point discovery, recovery, diagnostic history, command-line-style tests, and printer discovery in one window.

![BSDRunner network center](images/apps/network.png)

Machine-specific values in these screenshots are obscured; the live app displays the actual interface, addresses, routes, BSSID, resolver state, tool targets, and discovered devices.

## Open it

Choose **Network** in the App Launcher or run:

```sh
sh ~/.config/bsdrunner/scripts/bsdrunner-network.sh
```

## Header and recovery controls

The status header summarizes the active interface and connection state. Adjacent cells show IPv4 address, default gateway, BSSID, channel, and band. **Refresh** rereads state, **Rescan** requests a new wireless scan, and **Restart Wi-Fi** performs the deliberately more disruptive recovery action.

Hover the information icon beside the interface name to see Wi-Fi link details. The **Bluetooth: Visible/Hidden** button controls whether the available Bluetooth controller is discoverable by nearby devices; it does not turn the radio off or guarantee pairing.

The Help dialog explains capability labels found in scan results, including RSN/WPA, HT/VHT/HE, WME, BSSLOAD, WPS, and related 802.11 terms.

## Access Points panel

Filter scan results by All, 2.4 GHz, 5 GHz, or Hotspots. Rows show SSID, BSSID, channel, band, signal, and pin state. Selecting an access point opens the join flow; **Join Other** permits manual SSID entry.

When several access points advertise the same SSID, BSDRunner collapses them into one summary row instead of repeating the name down the entire list. The summary shows the AP count, channel spread, band coverage, and strongest observed signal. Select the summary to expand or collapse its individual BSSID rows; joining and pinning still happen on those precise child rows. Unique SSIDs remain ordinary rows, and the band filters continue to count physical access points rather than group headings.

Pinning associates a saved profile with a specific BSSID when a stable access point matters. Hover help explains whether a row or SSID is already pinned. The join dialog keeps SSID/BSSID context visible and collects the network password only for the requested connection action. Joining a specific access-point row tries that BSSID first, then restores the profile’s previous roaming setting. Band tabs filter the scan list; they do not permanently lock a network to one band.

A connection can succeed even when the profile cannot be saved. If the status reports a save failure, the new profile may disappear when the Wi-Fi service restarts. Profile saving depends on the local `wpa_supplicant` configuration; do not assume credentials were persisted just because the connection works.

On a configured ThinkPad, F10 and F11 can switch to an iPhone hotspot and return to the previous network after confirmation. See [Function Keys](Function-Keys#hotspot-shortcuts) for prerequisites and recovery behavior.

## Waybar network indicator

Hover the wireless icon in Waybar for the full SSID, interface, band, channel, and IPv4 address. SSIDs containing spaces or markup characters such as `&` are preserved and escaped for GTK/Pango, so a name such as `Comfort Inn & Suites` appears exactly as advertised.

Select the icon for network actions. Right-click it for the more disruptive wireless-recovery path.

## Right-side tabs

### Events

Shows recent network events and highlights timeouts, disconnects, and buffer errors. Use it after a rescan or recovery to understand what changed.

### Diagnostics

![BSDRunner network diagnostics with machine-specific values redacted](images/apps/network-diagnostics.png)

Summarizes connection-level DNS policy and its active resolvers, followed by preset checks. Each check reports hostname, expected classification, target, return code, and responding server.

This tab diagnoses which resolver path the current network supplies; it does not configure PF enforcement or Unbound forwarding. Use the [Firewall](Firewall) app to enable or apply **Block plain DNS bypasses**, and use the [DNS Cache](DNS-Cache) app's **Protection** tab to inspect DoT, DNSSEC, temporary resolver exceptions, PF counters, jail policy, and the end-to-end protection test.

### Tools

![BSDRunner network tools with machine-specific values redacted](images/apps/network-tools.png)

Provides Ping, Traceroute, Drill, and HTTP checks. Select a tool, enter its host or URL, run it, and read the output below. These are focused troubleshooting tools, not background monitoring.

### Printers

![BSDRunner printer discovery with machine-specific values redacted](images/apps/network-printers.png)

Combines mDNS/IPP discovery, configured CUPS queues, and raw IPP URIs. It also reports whether `avahi-browse`, `ippfind`, and `lpstat` are available. Discovered rows include protocol, address, model/capabilities, and an administration URL when advertised.

## Suggested troubleshooting order

1. Check the header for interface, address, gateway, and media state.
2. Use **Refresh**, then **Rescan** if access points are stale.
3. Read **Events** for a concrete failure.
4. Use **Diagnostics** for resolver-policy problems.
5. Run Ping, Drill, HTTP, or Traceroute from **Tools**.
6. Use **Restart Wi-Fi** only after the read-only checks point to interface recovery.

Back to the [BSDRunner Apps](BSDRunner-Apps) overview.
