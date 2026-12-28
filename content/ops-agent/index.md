---
title: Claude Ops Agent for the Homelab
short_title: Homelab ops agent
summary: One locked-down control machine lets Claude manage five machines from a chat, check them every morning, and
  warn my phone when something breaks, including when the control machine itself goes down.
icon: 🤖
highlights:
- One custom MCP server controls five machines
- Login checked twice, no open ports
- Phone alerts, plus an outside check on the checker
status: live
area: homelab
rank: 2
started: 2026-11
role: Solo; designed the server, the permission model and the policy it enforces
stack:
- Python
- MCP
- SSH
- systemd
- Uptime Kuma
- Cloudflare Tunnel
- Cloudflare Access
- Gmail
focus:
- infra
- fullstack
tags:
- Python
- MCP
- AI agents
- Docker
- Linux
- systemd
- Cloudflare
- Security
- Self-hosting
links:
- label: "Code: homelab-ops"
  url: https://github.com/dmzickus/homelab-ops
timeline:
- date: 2026-11-17
  text: First version goes live, report-only, behind Cloudflare Access with OAuth.
- date: 2026-11-17
  text: Added a root runner that executes only fixed, typed actions, so Claude never gets a shell. Daily 7 AM report
    scheduled.
- date: 2026-11-18
  text: Widened the autonomy tier. Small config fixes and broken cron jobs get repaired first, and the report lists
    only what's left.
- date: 2026-11-18
  text: API access to every app in the media stack, with keys pulled from one secrets file.
- date: 2026-11-20
  text: OMV share management (changes need my approval). The couch game box joins the daily scan.
- date: 2026-11-25
  text: The game pipeline's held and quarantined items are now part of the daily check.
- date: 2026-12-24
  text: The media VM it ran on is gone, and version 1 with it. The replacement media server gets a simpler connector.
- date: 2026-12-28
  text: Version 2. One control VM reaches every machine over SSH, the daily report covers all of them, and Uptime Kuma
    and an outside check send alerts to my phone.
---
I wanted the homelab to tell me when something was wrong instead of me finding out when a roommate says the TV app is broken. Now Claude checks five machines every morning, fixes what it's allowed to, and emails me what's left. I can also open a chat and ask it to fix something on any of them.

This is the second version. The first one was built around never giving an AI a root shell. This one does give it a root shell, and I'll explain why.

## How it works

One small VM is the control machine. It runs a Python [MCP](https://modelcontextprotocol.io) server with five tools: list the machines, run a command, run a long command, check health, and read a service's logs. Each tool takes the name of a machine, and the server reaches it over SSH.

| Layer | What it does |
|---|---|
| Cloudflare Tunnel | Connects outward, so there are no open ports. |
| Cloudflare Access | Requires my login before anything gets through. |
| The server | Checks that login again on every request: signature, app, expiry and email. |
| The guard | Refuses commands that look like a disaster, like formatting a disk or cutting off remote access. |
| SSH key | Only works from the control machine's own address. |

The control machine holds the key to everything else, so nothing public runs on it. Experiments go on a separate VM.

The media server also keeps its own connector as a backup, because that's the one people notice when it breaks. Home Assistant has its own too. The Proxmox host isn't connected at all, since it's my roommate's.

## Who watches the watcher

Different problems get caught in different places:

| What breaks | How I find out |
|---|---|
| An app, site or machine goes down | Uptime Kuma alerts my phone after about 5 minutes |
| A failed service or a full disk | Scripts check inside each machine every 15 minutes and report to Uptime Kuma |
| The control machine, its host or the internet | An outside service stops hearing from it and alerts me |
| Backups, drive health, updates | The morning email |

The morning run starts with one script that sums up every machine in about four seconds. Claude only digs deeper if something looks wrong, which keeps it cheap.

## Why I gave up on "no root shell"

In version 1, Claude could only queue typed actions from a list, and a separate root process checked and ran them. It was safer, and I still like the design. But every new ability meant changing code, and it only covered one machine. When that machine died, the agent went with it.

Version 2 trades that safety for being useful on everything. The guard is a net for mistakes, not a sandbox, because root can get around a list of patterns. What makes me OK with it is that these machines hold things I can rebuild, the login is checked twice, and every command is logged.

The daily run has tighter rules than I do in a chat. It can restart apps and start a backup, but it isn't allowed to reboot anything, install updates, delete data, or make anything public.

## What I learned

- **Check that the monitoring is monitoring.** Uptime Kuma had been running for four days before a full scan showed it had zero monitors set up. It looked healthy the whole time.
- **Look for things that will break later.** The same scan found that three machines' Tailscale logins would have expired in June and dropped them off the network.
- **Dead servers leave a mess.** The [couch game box](/couch-box/) was still trying to load games from the old media VM, and one job had been failing every 30 minutes.
- **The policy mattered more than the code.** That was true in version 1 and still is. Writing down what should run where is what makes any of this possible to check.

## Next

- An off-site copy of the media server's backups, which still live on the same machine
- Moving the couch box onto its own network
