# Jails

The Jails app presents FreeBSD jails as understandable services instead of asking a beginner to start with JIDs, manifests, datasets, and firewall syntax. New service jails are managed by [Blackship](https://github.com/seuros/blackship) 0.5.0 or newer. Existing native and Bastille jails remain visible and operable without migration.

![BSDRunner Jails inventory and beginner map](images/apps/jails-overview.png)

The screenshot uses read-only demo data: a healthy nginx service, a stopped PostgreSQL service, and an external Bastille jail. A selected service shows its purpose, private address, health, current resource use, boot behavior, outbound policy, port exposure, and state-aware actions. Low-level details stay behind **Show technical details**.

## Open it

Choose **Jails** in the App Launcher or run:

```sh
sh ~/.config/bsdrunner/scripts/bsdrunner-jails.sh
```

Explore the complete workflow without changing the host:

```sh
sh ~/.config/bsdrunner/scripts/bsdrunner-jails.sh --demo
```

Demo mode permits previews but rejects lifecycle, networking, creation, and other mutations.

## Understand the main screen

The left inventory combines:

- BSDRunner-managed Blackship services
- existing Bastille jails, labeled **Managed by Bastille**
- native jails, labeled **External**

Running, stopped, healthy, and incomplete states are reported independently. BSDRunner uses the friendly manifest service name as the primary identity and keeps Blackship's runtime name in Technical details.

The Beginner Map explains the five pieces behind every jail:

1. **Storage** — an isolated filesystem root, normally on ZFS.
2. **Userland** — a compatible FreeBSD release.
3. **Network** — a private address, loopback interface, NAT, DNS, and policy.
4. **Config** — name, hostname, packages, health checks, and boot behavior.
5. **Lifecycle** — preview, create, start, stop, restart, console, and removal.

Choose **Hide Map** when you want the action buttons and Technical details beside the selected jail.

## Create a service jail

![BSDRunner Blackship service-jail creation workflow](images/apps/jails-wizard.png)

The **Create** view begins with a checklist: install Blackship, select storage, create the private network, and pick a starter. BSDRunner owns one Blackship project:

- manifest: `/usr/local/etc/bsdrunner/blackship.toml`
- state: `/var/db/bsdrunner/blackship`
- dataset: `POOL/bsdrunner/blackship`
- network: `bsdrunner` on `blackship0`

The guided installer verifies the official FreeBSD amd64 Blackship binary before installing it and never downgrades a compatible newer version. Candidate manifests and generated Jailfiles are validated before root-owned files are replaced.

The five review steps show the selected pool, release, route-safe private address, packages, ports, outbound policy, resource guidance, autostart choice, and exact Blackship operations. Defaults are private networking, no automatic inbound exposure, and autostart off. Final creation requires typed confirmation.

### Starter services

| Starter | What BSDRunner prepares |
| --- | --- |
| **Blank FreeBSD** | A clean learning or build-your-own jail. The user must provide its name. |
| **nginx web server** | `nginx-lite`, a BSDRunner welcome page, service enablement, and an HTTP health check. |
| **PostgreSQL database** | PostgreSQL 18 when available, otherwise 17; private `appdb` and `app` credentials; no automatic port 5432 exposure. |
| **Ollama · Experimental** | An amd64, CPU-only private API with Vulkan disabled, no models downloaded, cloud features disabled, and a 32K context window. |

Preset names begin with `nginx_1`, `postgres_1`, or `ollama_1` and increment when needed. They remain editable.

Ollama requires at least 8 GiB of host RAM, 20 GiB of free storage before models, and working RCTL enforcement. Its memory ceiling defaults to 75% of host RAM. GPU passthrough and model management are outside this workflow.

If provisioning stops partway through, BSDRunner keeps the manifest entry and completed data, marks the service **Setup incomplete**, and offers Retry or Console instead of silently discarding work.

## Resource limits

![BSDRunner Blackship resource-limit editor](images/apps/jails-resources.png)

Every managed Blackship jail has a beginner-oriented **Resource limits** action:

- **No limits** removes BSDRunner-managed ceilings where the starter permits it.
- **Recommended** selects a practical profile for that service.
- **Custom** accepts memory, CPU-core, and process ceilings.

These values are maximums, not reservations. Unused CPU and memory remain available to the rest of the host. Custom input is checked against physical RAM and online CPUs. A running jail receives the change without a restart through Blackship Eva; a failed live update restores the previous manifest. Advanced Blackship resource tables remain read-only so the simplified editor cannot erase settings it does not understand.

## Attach a source folder

![BSDRunner read-only source-folder attachment](images/apps/jails-sources.png)

A running managed jail can receive temporary access to one selected host directory:

- the source must be an existing directory below the user's home directory
- the entire home directory and paths outside it are rejected
- the destination is one direct child such as `/workspace/sys-admin`
- the nullfs mount is verified as read-only, `nosuid`, and `noexec`
- stop, restart, deletion, or the explicit Detach action removes the mount
- detaching never deletes or changes the host folder

This is useful for a coding tool inside an Ollama jail. Ollama itself is a model server, not a file-reading agent: a separate tool such as Pi or Codex must read the files and send relevant content to the model.

## Day-to-day management

Managed jail actions include:

- **Start**, **Stop**, **Restart**, and **Console**
- health and resource summaries
- autostart through a small BSDRunner rc service
- a read-only canonical manifest viewer
- confirmed outbound policies: Internet only, LAN + Internet, or No outbound
- explicit TCP/UDP port forwarding, never automatic exposure
- source-folder attachment and resource limits

Autostart is stored as a Blackship manifest tag. The rc service is enabled only while at least one managed jail requests it, restores networking at boot, and lets Blackship reconcile tagged services and their dependencies in order.

### Permanent deletion

Deletion lives in **Technical details → Danger zone**, away from ordinary Stop controls. BSDRunner shows the jail root and data at risk, requires the exact service name, and refuses to force-delete a running jail. It offers a clean stop first.

A confirmed removal asks Blackship to remove the jail filesystem and associated ZFS storage, then removes BSDRunner-owned manifest, build-context, autostart, policy, and port-forward records. It does not remove Blackship, FreeBSD, shared releases, other jails, or attached host folders. There is no undo, so back up service data first.

## Existing Bastille and native jails

BSDRunner does not automatically migrate legacy jails. Native and Bastille rows keep their guarded lifecycle actions. Bastille jails additionally retain outbound-policy, port-forward, and allowlisted nginx service controls. New presets and the richer managed-service actions use Blackship.

## Safety model

BSDRunner validates names, addresses, routes, manifests, Jailfiles, mounts, and live jail identity before mutation. Installer checksums, exact confirmations, narrow privilege escalation, PF syntax checks, atomic file replacement, and explicit partial-failure reporting are used throughout. Demo mode is read-only.

For implementation details and backend commands, see the repository's [Jails documentation](https://github.com/djberg96/BSDRunner/blob/main/docs/jails.md). For a command-line walkthrough of an isolated local-AI jail, see [Running AI Securely in a FreeBSD Jail](https://github.com/djberg96/BSDRunner/blob/main/docs/secure-ai-in-a-freebsd-jail.md).

Back to the [BSDRunner Apps](BSDRunner-Apps) overview.
