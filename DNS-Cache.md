# DNS Cache

The DNS Cache app explains and controls the laptop's local Unbound path: service state, boot state, active resolver, upstream forwarding, travel-network fallback, and lookup testing.

![BSDRunner DNS cache status and controls](images/apps/dns-cache.png)

## Open it

Choose **DNS Cache** in the App Launcher or run:

```sh
sh ~/.config/bsdrunner/scripts/bsdrunner-dns.sh
```

## Header and action row

The header distinguishes Cache Active, Network DNS, Running, Cache Off, and unavailable states. The summary cards show the local Unbound service, boot setting, and whether BSDRunner's setup helpers are ready. The status card reports the last refresh or action.

Actions are confirmation-gated:

- **Enable** starts local Unbound, enables it at boot, and routes the laptop through it.
- **Network DNS** temporarily uses DNS supplied by the current network—useful for captive portals.
- **Local Cache** restores the normal localhost resolver path.
- **Restart** restarts local Unbound.
- **Flush** clears cached answers.
- **Encrypt DNS / Plain DNS** toggles public forwarding between DNS-over-TLS and ordinary DNS.
- **Disable** stops local Unbound and disables it at boot.

Unavailable or already-satisfied actions are dimmed.

## Resolver panel

The left panel explains the active resolution path:

- **Resolver** says whether `/etc/resolv.conf` points to localhost or external servers.
- **System Nameservers** shows the addresses currently visible to applications.
- **Network DNS** preserves the resolvers learned from `resolvconf` or fallback discovery.
- **Forwarding Resolvers** shows Unbound forwarding zones and targets, with a TLS or Plain badge.

Local router zones remain separate from public forwarding. Enabling encrypted forwarding uses certificate-verified public resolvers while retaining local-network routing where configured.

## Lookup Test panel

Enter a hostname such as `freebsd.org` and choose **Test**. The result area shows the resolver command output or the most recent action message. This is the quickest way to distinguish “the service is running” from “lookups actually work.”

## Captive-portal workflow

1. Choose **Network DNS** and confirm.
2. Complete the portal login in a browser.
3. Choose **Local Cache** and confirm.
4. Run a lookup test.

Network DNS is intentionally a temporary escape hatch; returning to Local Cache restores BSDRunner's normal resolver model.

Back to the [BSDRunner Apps](BSDRunner-Apps) overview.
