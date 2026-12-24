# WireGuard VPN

BSDRunner's WireGuard panel imports client profiles, manages a tunnel, and shows connection and DNS status. It is designed for existing WireGuard service configurations; it does not create VPN accounts or manage server-side keys.

![BSDRunner WireGuard panel with private profile and network details obscured](images/apps/wireguard.png)

The screenshot is an example. Profile names and network details are obscured; the live panel shows the actual values.

## Open the panel

Open **WireGuard VPN** from Settings or the Apps launcher, or run:

```sh
sh ~/.config/bsdrunner/scripts/bsdrunner-wireguard.sh
```

![BSDRunner Settings with the WireGuard VPN entry](images/apps/wireguard-settings.png)

## Import a profile

Choose **Import profile**, select a WireGuard `.conf` file, and give it an interface name of 1–15 letters, digits, underscores, or hyphens, beginning with a letter or digit. The panel copies an accepted profile to `/usr/local/etc/wireguard` with root ownership and mode `600`; it does not overwrite an existing profile.

The original file remains where it was, with its original permissions. It contains a private key, so protect or remove it separately. The panel also discovers existing appropriately secured profiles in the profile directory. Never share profile files, private keys, or preshared keys.

The importer accepts a single peer and a limited set of standard fields. It rejects unsupported options, including `Table`, `SaveConfig`, and executable `PreUp`, `PostUp`, `PreDown`, and `PostDown` hooks. Profiles are checked again before use; a profile marked **Needs review** cannot be connected from the panel.

## Connect and inspect

Select a profile, then choose **Connect**, **Disconnect**, or **Restart** and confirm the action. Active profiles appear at the top of the list. The details area shows the selected profile's interface state, endpoint, latest handshake, transfer totals, and requested routes.

An interface can be up without a successful handshake; a quiet tunnel can also have an old handshake. Neither one alone proves that all traffic is protected. **Refresh** rereads the status.

To switch profiles, select the other profile and confirm the switch. BSDRunner disconnects the old profile before connecting the new one. Traffic may use the ordinary network between those steps or if the new connection fails. If the kill switch is armed, disarm or recover it before switching and arm it again for the new profile.

**Check IP** makes separate IPv4 and IPv6 HTTPS requests to [ipify](https://www.ipify.org/), which sees the source address of each request. An unavailable result doesn't prove that a protocol is blocked, and an address returned for this check doesn't prove every application uses the same path. Results are cleared after a connection change; check again after reconnecting.

**Random at login** optionally starts a randomly selected valid profile after the desktop starts. It is off by default, leaves an existing WireGuard connection alone, and does not arm the kill switch or protect traffic before the VPN connects.

## DNS status

The DNS panel distinguishes the system resolver, configured public Unbound forwarders, their current route-table interfaces, and the DNS requested by the selected profile. The profile's requested DNS may differ from the resolver in use. Route lookups are snapshots of the routing table, not a DNS-leak test; local zones and applications such as browsers may use different paths.

**Check DNS** makes one `freebsd.org` A lookup through the system resolver. A successful response may come from cache and doesn't verify every application's DNS path. For resolver configuration and diagnostics, see [DNS Cache](DNS-Cache).

## Optional kill switch

The kill switch is **off by default**. With a valid selected profile, choose **Arm Kill Switch** and confirm. PF must be enabled, its installed configuration must match BSDRunner's managed firewall profile, and the WireGuard profile must have one numeric IPv4 endpoint. You can arm it before or after connecting; it stays armed if the connection fails, drops, or is disconnected.

The policy blocks ordinary traffic outside the selected WireGuard interface, including LAN traffic, so jail networking and port forwards can stop working. It permits endpoint UDP, DHCP, and limited IPv6 neighbor discovery as network exceptions. Arming clears existing PF states and interrupts established connections.

Choose **Disarm Kill Switch** and confirm to restore the saved firewall profile. If status is **degraded** or **unknown**, do not rely on the protection; use **Recover Kill Switch** when offered or inspect PF directly. Other privileged tools can replace PF rules or disable PF before the panel detects the change. The kill switch does **not** persist across a reboot.

The kill switch does not change Unbound configuration. Local DNS can continue over loopback, while the resolver's external queries must follow an allowed route and may fail when the tunnel is down. See [Firewall](Firewall) and [DNS Cache](DNS-Cache) for their own controls.

## Related documentation

The [repository WireGuard guide](https://github.com/djberg96/BSDRunner/blob/main/docs/wireguard.md) includes more details on the profile checks, DNS behavior, backend commands, and tests.

Back to the [BSDRunner Apps](BSDRunner-Apps) overview.
