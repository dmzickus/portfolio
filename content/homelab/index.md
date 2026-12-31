---
title: Homelab
short_title: Homelab
summary: A Raspberry Pi NAS that grew into a dedicated media server, Proxmox VMs and an OPNsense firewall with five
  VLANs, with remote access through Tailscale and Cloudflare. Every other homelab project runs on this.
icon: 🗄️
highlights:
- Pi 5 NAS → Proxmox VM → its own media server
- OPNsense firewall routing five VLANs
- Tailscale for me, public addresses for friends, no open ports
status: live
area: homelab
rank: 1
started: 2026-04
role: Design, build and day-to-day operation (the Proxmox host is shared with a roommate)
stack:
- Proxmox
- Debian
- OpenMediaVault
- Docker
- OPNsense
- Tailscale
- Cloudflare Tunnel
- mergerfs
focus:
- infra
tags:
- Linux
- Docker
- Proxmox
- Networking
- VLANs
- OPNsense
- Tailscale
- Cloudflare
- Raspberry Pi
- Self-hosting
links:
- label: "Demo: my start page"
  url: https://dylanzickus.com/dashboard-demo/
- label: "Code: homelab configs"
  url: https://github.com/dmzickus/homelab
- label: "Code: Home Assistant config"
  url: https://github.com/dmzickus/home-assistant-config
timeline:
- date: 2026-04
  text: First Raspberry Pi 5 arrives and becomes a NAS running OpenMediaVault and Samba, with Tailscale for remote
    access.
- date: 2026-04
  text: Tried network-booting a small Pi cluster from one SSD. Shelved; the cluster idea is parked for now.
- date: 2026-06
  text: Repurposed an HP Z240 workstation. It started as a CPU-only LLM box, then became a small hosting server.
- date: 2026-06
  text: Planned a Pi-hole + Unbound DNS stack on a Pi 3B. Never deployed. The Pi's 100 Mbps NIC was a bottleneck,
    and OPNsense later made it unnecessary.
- date: 2026-09
  text: Storage and services moved off the Pi into a Debian VM on a Proxmox host, with the Intel iGPU passed through
    and two 2 TB drives pooled with mergerfs.
- date: 2026-10
  text: OPNsense VM takes over routing. Five VLANs through a managed switch; VMs can only reach each other through
    firewall rules.
- date: 2026-10
  text: The old Pi 5 is retired from NAS duty and becomes a dedicated Tailscale exit node.
- date: 2026-11
  text: Public apps move from Tailscale Funnel to Cloudflare Tunnel behind Cloudflare Access.
- date: 2026-11
  text: Claude starts running the homelab's daily health check through a custom MCP server. See the [ops agent](/ops-agent/).
- date: 2026-12
  text: The media VM is gone. Jellyfin and requests are rebuilt from backup on the HP Z240 workstation, at the same
    public addresses.
- date: 2026-12
  text: Two small VMs replace it on the Proxmox host. One monitors and manages every machine, the other is a playground.
- date: 2026-12
  text: One start page for everything, with live numbers from every machine. There's a [demo with made-up numbers](/dashboard-demo/).
---
This is the platform everything else runs on: the [media server](/media-stack/), [music](/music-stack/), [photos](/immich/), the [couch game box](/couch-box/) and the [ops agent](/ops-agent/) that watches over all of it. It started as one Raspberry Pi in April 2026 and has been rebuilt three times since. After the latest rebuild, music and photos aren't back up yet.

## What it looks like now

| Piece | Job |
|---|---|
| HP Z240 (Xeon E3-1245 v5) | The media server. Runs the [media stack](/media-stack/) in Docker, with a 2 TB drive for the library. |
| Proxmox host (Intel i5-8500, 48 GB) | Runs VMs. It's my roommate's machine, so the rule is that VMs never talk to the hypervisor. |
| Control VM (Debian) | Uptime Kuma and the [ops agent](/ops-agent/)'s connector. Nothing public runs here. |
| Playground VM (Debian) | For experiments I don't mind breaking. |
| OPNsense VM | Router and firewall for the VLANs. Its NIC is passed through, with one trunk to a managed switch. |
| Raspberry Pi 3 | Tailscale exit node. |
| Home Assistant (Pi 5) | The [smart home](/home-assistant/), deliberately kept on its own box. |

## Network

The network is split into five VLANs: local devices, trusted machines, exposed services, management, and an isolated one for untrusted things like the [game pipeline](/couch-box/). VMs can't see each other directly. Everything goes through OPNsense rules, so a compromised VM can't reach the Proxmox management interface.

Remote access comes in two flavours. I use **Tailscale** for anything only I or my roommates should reach. A few apps are meant for friends and family. Jellyfin uses Tailscale's public Funnel address, and media requests go through a **Cloudflare Tunnel** with the app's own login. My management tools also sit behind **Cloudflare Access**. Nothing is port-forwarded on the home router.

## Why it left the Raspberry Pi

The original Pi 5 did everything: NAS, media server, about fifteen containers, Samba. It worked until it didn't. When I tried to add an NFS export for a transcoding node, the kernel couldn't even allocate memory for the NFS threads. The Pi had 486 MB free and was nearly 2 GB into swap. That was the push to move to real hardware.

The migration had a few hard requirements:

- **Hardlinks had to keep working.** The download and library folders are on one filesystem so imports are instant and don't double the space used. That meant one unified `/data` tree, mounted identically in every container.
- **Keep the history.** Watch history and stats, app databases, and requests all moved over; Jellyfin itself went from a native install to a container with its data carried along.
- **The drives moved, they weren't copied.** The same two disks were moved to the new host and pooled.

## Third rebuild

In December the media VM went away, and a backup of its settings was what survived. The library itself is replaceable, so the settings were the part that mattered. Jellyfin came back on the Z240 with everyone's accounts, at the same public address.

It also changed how I split things up. The media server is now its own machine, and the thing that watches everything runs somewhere else.

## How it's kept tidy

Every service stack lives in its own `/opt/<stack>` folder with a compose file. Every container gets a name and a healthcheck. Secrets live in one env file. Scheduled jobs log to one place. I wrote those rules down as a policy file when I set up the [ops agent](/ops-agent/). Writing them down turned out to be the most useful part of that project, because anything that follows the rules can be monitored and repaired automatically.

## What's next

- An off-site copy of the media server's backups
- Bringing music and photos back
- Locking the couch box onto its own VLAN with Tailscale ACLs instead of the default allow-all
- [Frigate](/frigate/) if outdoor cameras ever happen
