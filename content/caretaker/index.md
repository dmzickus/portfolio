---
title: Caretaker, an AI that fixes Home Assistant but asks first
short_title: Caretaker for Home Assistant
summary: A Home Assistant app that looks over a setup, finds what's broken and proposes a plan. Nothing changes
  until the owner approves it; every step is backed up, checked, and undone if the check fails.
icon: 🛡️
highlights:
- Plans fixes and safe updates, owner approves
- Backup, verify and undo on every step
- The AI only sees placeholders, never real names or IPs
status: building
area: software
rank: 1
started: 2026-12
role: Solo; product, add-on, server and agent design
stack:
- Python
- Home Assistant add-on
- Cloudflare Workers
- Gemini / Claude APIs
- Resend
focus:
- fullstack
- infra
tags:
- Home Assistant
- Python
- Automation
- Cloudflare
- Self-hosting
links:
- { label: Website, url: "https://check.spotty-connection.fun" }
- { label: Repository, url: "https://github.com/dmzickus/ha-healthcheck" }
timeline:
- date: 2026-12
  text: Started as a free health check for Home Assistant and a breaking-change matcher for each release.
- date: 2026-12
  text: Turned the paid tier into an agent that plans fixes and safe updates the owner approves, with backup, verify and undo. First approved change ran on my own install.
- date: 2026-12
  text: Opened a free beta on the Home Assistant forum.
- date: 2026-12
  text: Update checks now cover custom integrations and dashboard cards, each marked Safe, Read this first or Wait.
- date: 2026-12
  text: The same check now covers apps, ESPHome devices, device firmware and Home Assistant itself, with an alert when a verdict changes.
- date: 2026-12
  text: The free check now finds automations and dashboards that point at things that no longer exist, shows known bugs in what you use, and suggests automations, groups and dashboard sections.
---

Home Assistant breaks quietly. A device falls off the network, an update changes an integration, and you
find out weeks later when an automation doesn't fire. Since Home Assistant 2026.12 you can point an AI app
at it and let it change things directly, but those changes happen without asking first. I wanted the
careful version: something that does the investigating and the busywork, but shows me exactly what it wants
to change and can put it back.

## How it works

Caretaker is a Home Assistant app (add-on) plus a small server on Cloudflare Workers.

1. **Investigate.** The agent runs inside the app and uses read-only tools: integrations, unavailable
   entities grouped by integration, logs, history, what uses an entity, pending updates.
2. **Plan.** A model on the server turns what it read into a plan. Each step is a typed tool call with a
   reason, a risk level, and a preview of exactly what changes (a diff for automations, scripts and
   dashboard views). Things it can't fix, like a device that's unplugged, go in a "needs you" list.
3. **Approve.** The owner approves the whole plan, one step at a time, or stops it.
4. **Execute.** A backup comes first for anything medium-risk. Each step is re-checked right before it
   runs and verified after; if the check fails, that step is undone and the plan stops. Reversible steps
   keep an Undo button.

The model never sees real names or addresses. Before anything leaves the house, people's names (taken from
Home Assistant's own person list), IPs, emails, MACs and URLs become placeholders like `<person1>` and
`<ip2>`. The lookup table stays in the app, which swaps real values back in only when an approved step runs.

On top of the loop: **safe updates** (each release's breaking changes matched against this install's config,
fixes first, then the update with a backup and a health comparison afterwards), **hourly problem checks**
that prepare a plan when something newly breaks, and a **chat** for questions and custom builds.

**Every update** gets its own check, and it's free: custom integrations, cards, apps, ESPHome devices, device
firmware and Home Assistant itself. Each waiting update is marked Safe, Read this
first or Wait, with the reason. Plain code decides, on the owner's machine. It reads the notes of every version in
between, and they can only make a verdict stricter, so a project can't talk its way to Safe. AI writes one sentence
about what changed, once per version, in a public list that everyone downloads whole. That way the check never has to
say which projects someone has.

**The free check also looks for what broke quietly.** It lists automations, scripts and dashboards that use a device or
entity that no longer exists, and shows what got fixed or got worse since the last check. **Known problems** matches
Home Assistant's public bug reports to the integrations someone uses, and counts how many people say it worked before
an update. **Ideas** suggests what a setup is ready for and doesn't have yet: motion lights, leak alerts, a light group,
one button for things that always get switched off together, a dashboard section for a forgotten room. All of it is
plain rules on the owner's machine, with no AI and nothing sent. Each idea comes with YAML to paste or steps to follow, and Caretaker can
be asked to build most of them, with the same approval as everything else.

## What went wrong / what I learned

- My first rules for custom updates called two real ones Safe that weren't: their notes said "make sure to" do
  something first. That only showed up when the notes were read by hand. Both are tests now.
- Home Assistant hands over the notes of the last five releases at most. Further behind than that, it quietly gives only
  the newest, so the check treats the gap as something to read, not as Safe.
- Updating a custom integration could never have worked: Home Assistant refuses a built-in backup for those. Now a full
  backup runs first.
- The first live run found the Roomba problem and ignored the dead entities entirely. Cheap models skip
  parts of a request, so the app now merges its own rule-based checks into every plan.
- Bigger models on the free tier were too slow for an interactive loop and timed out, so the default stays
  on a fast model and a stronger one is opt-in.
- A headless-browser click-through caught a real bug: the same person's name in two capitalizations got two
  placeholders, so a plan could target `light.Dylan_s_lamp` instead of `light.dylan_s_lamp`. Now there's one
  placeholder per person and the case is restored from context.
- One apostrophe in the page's text broke every button. There's now a test that the page's script parses.
- The update check couldn't see which apps need a newer Home Assistant. Home Assistant refuses the full app list to an
  app with normal rights, and my code read that as "no apps". Only a run on my real install showed it. It now asks for
  each app on its own instead of asking for more rights.
- When Home Assistant didn't answer a question about backups, the check announced "No automatic backups" and took
  points off. "I couldn't check" and "it's broken" are now two different answers.
- The ideas left out half the lights in a house. Home Assistant can hide a light once it's in a group, and my
  code took hidden to mean unwanted. Again, only a real install showed it.

## Next

- Payments, once the beta has shown it works
- A dashboard card through HACS
