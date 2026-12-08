---
title: Push-to-Flash OTA for ESP-NOW Devices
short_title: Push-to-flash OTA
summary: A git push builds my ESP32 firmware in GitHub Actions and Home Assistant flashes it over an ESP-NOW mesh,
  without a USB cable or a hole into the home network.
icon: 🚀
highlights:
- git push to running firmware in about five minutes
- GitHub never reaches into the LAN; the LAN pulls
- The device, not the gateway, confirms the flash
status: live
area: embedded
rank: 3
started: 2026-12
role: Solo, on a roommate's ESP-NOW gateway
stack:
- ESP32
- ESP-NOW
- GitHub Actions
- arduino-cli
- Home Assistant
- Bash
focus:
- embedded
- infra
tags:
- ESP32
- Arduino C++
- MQTT
- Home Assistant
- Automation
- Bash
links:
- label: "Code: workflow"
  url: https://github.com/dmzickus/embedded-projects/blob/main/.github/workflows/mesh-ota.yml
- label: "Code: flash scripts"
  url: https://github.com/dmzickus/embedded-projects/tree/main/tools
timeline:
- date: 2026-12
  text: Built the pipeline in one night. The [light switch knob](/smart-switch-mount/) went from v3.0.0 to v3.0.3 over
    the air, each update triggered by a push.
---
A roommate built an ESP-NOW gateway for the apartment: one ESP32 talks to battery and wall devices on its own radio
channel, a second ESP32 bridges their packets to MQTT and hosts a web page for over-the-air updates. That fixed the
Wi-Fi problems my devices always had, but updating one still meant compiling in the Arduino IDE, exporting a `.bin`,
logging into the gateway page and uploading it. I wanted a push to the repo to be the whole process.

## How it works

GitHub can't reach my home network, and I didn't want to give it a way in. So the network pulls instead:

1. **GitHub Actions** compiles the sketch with `arduino-cli` (ESP32 core pinned) whenever a device's folder changes.
2. It publishes the binary as a release asset on the public repo, then calls a Home Assistant webhook through Home
   Assistant's cloud link. The webhook carries only the device's name.
3. **Home Assistant** runs a small shell script. It checks the name against an allowlist and downloads the binary from
   that one release URL only, so whoever learns the webhook can at most re-flash my own published firmware.
4. The script finds the gateway on the LAN by itself (it sweeps the subnet for the update page, so DHCP can move it),
   logs in, stages the firmware and follows the gateway's status page.
5. The device picks the update up the next time it sends anything (at most a minute), streams about 3,700 chunks over
   ESP-NOW in roughly three and a half minutes, reboots, and reports `ota_ok`. Home Assistant shows a ✅ or ⚠️
   notification and a sensor with the firmware version now running.

I can also start a flash from Home Assistant without pushing, which is how Claude ran the first test.

## What went wrong

- **Every update "failed."** The gateway logged "no confirmation within 15 s" the instant a stream finished. Its loop
  reads the clock once, then streams for minutes, then compares the 15-second window against that old reading, so the
  timeout fires immediately. The device's `ota_ok` was arriving fine. I made the device the source of truth and
  passed the one-line fix to my roommate.
- **Packets from my room went missing.** ESP-NOW broadcasts have no acknowledgement or retry, and readings from my
  bedroom showed up minutes apart. The device now sends each message three times with the same ID; the gateway already
  drops duplicates, so exactly one gets through.
- **The first idea was a VPN.** Having the GitHub runner join my private network would have worked, but a public repo
  with a key into the house is a bad trade. Flipping it to a pull with a name-only webhook removed the question.

## Next

- Move the rest of the [ESP builds](/esp-builds/) onto the mesh with the same firmware skeleton, adding each to the
  workflow's device list.
- A repeater near my room if the triple sends aren't enough.
