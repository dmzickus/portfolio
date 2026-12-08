---
title: Light Switch Knob
short_title: Light switch knob
status: live
area: embedded
summary: A 3D-printed mount over the wall switch with an ESP32 and rotary encoder. It sends relative steps instead
  of absolute levels, and now runs on an ESP-NOW mesh with updates flashed over the air from a git push.
icon: 🎛️
highlights:
- 3D-printed mount over the wall switch
- Sends relative steps, never absolute state
- ESP-NOW instead of Wi-Fi, updated over the air
tags:
- ESP32
- Rotary encoder
- 3D printing
- MQTT
- Home Assistant
- Arduino C++
links:
- label: "Code: firmware"
  url: https://github.com/dmzickus/embedded-projects/tree/main/smart-home/dylan_light_knob
- label: Push-to-flash pipeline
  url: /mesh-ota/
started: '2025'
focus:
- embedded
stack:
- ESP32
- Rotary encoder
- DHT11
- ESP-NOW
- MQTT
- Home Assistant
rank: 10
timeline:
- date: '2025'
  text: 'First mount: encoder tracks absolute brightness and drifts out of sync with the bulbs.'
- date: '2025'
  text: Switched to relative commands; Home Assistant stays the source of truth.
- date: 2026-11
  text: Home Assistant side moved to queued step automations; adding OTA updates over MQTT so firmware changes don't
    need a USB cable.
- date: 2026-12
  text: Rewrote it as an ESP-NOW node on a roommate's gateway (v3). No Wi-Fi to drop, full quadrature decoding fixed
    turns that undid themselves, and updates now ship over the air with a [git push](/mesh-ota/).
---
# 3D-Printed Smart Switch Mount — ESP32 + MQTT + Rotary Encoder

## Overview

Smart bulbs introduce a frustrating physical limitation: the wall switch must remain permanently "on" to keep the bulbs powered. This forces you to rely entirely on an app or voice assistant to control the lights, which is highly inconvenient when walking into a pitch-black room. 

To solve this, my roommate and I designed a custom 3D-printed mount that fits directly over the existing light switch. Inside, an ESP32 paired with a rotary encoder and a DHT11 temperature/humidity sensor restores physical control over the smart bulbs without cutting their power, communicating directly with Home Assistant over MQTT.

---

## Hardware

- **Microcontroller:** ESP32
- **Input:** Rotary Encoder (CLK on GPIO 14, DT on GPIO 27, SW on GPIO 26)
- **Sensor:** DHT11 Temperature and Humidity Sensor (GPIO 4)
- **Enclosure:** Custom 3D-printed mount designed to cover a standard wall switch.

---

## Iteration History

### Stage 1 — Hardware Validation & LCD Debugging (`rotary_lcd_working.ino`)

The first challenge was reliably reading the rotary encoder without hardware interrupts and debouncing the built-in push button. Early iterations outputted the encoder position and button state to a 16x2 I2C LCD screen for immediate visual debugging before introducing any networking complexity.

### Stage 2 — Absolute State via MQTT (`rotary_light_works_mqtt.ino`)

Once the hardware inputs were reliable, I added WiFi and MQTT using `PubSubClient`. In this iteration, the ESP32 attempted to manage the state internally—storing an absolute brightness value (0–100) and tracking whether the light was "ON" or "OFF." 

```cpp
if (digitalRead(pinDT) != currentCLK) {
  brightness -= 10;
} else {
  brightness += 10;
}
if (brightness > 100) brightness = 100;
if (brightness < 0)   brightness = 0;

client.publish(brightness_state_topic, String(brightness).c_str(), true);
```
This created synchronization issues. If the lights were adjusted via the Home Assistant app, the ESP32's internal state became outdated, leading to jumping brightness levels on the next physical rotation.

### Stage 3 — Relative Commands & Sensor Integration (`rotary_light_toggle_temp_humidity.ino`)

To fix the state mismatch, the architecture was shifted. The ESP32 became a "dumb" input device that simply publishes relative action strings over MQTT, making Home Assistant the ultimate source of truth. A DHT11 sensor was also integrated into the loop, publishing environmental data every two seconds.

```cpp
// Publishing relative rotational commands
if (digitalRead(pinDT) != currentCLK) {
  client.publish(brightness_state_topic, "decrease", true);
} else {
  client.publish(brightness_state_topic, "increase", true);
}
```

The button logic was expanded to count loops while the switch was held down (20 loops at a 50ms delay = 1 second hold), allowing a single press to send a "toggle" payload and a long press to send a "reset" payload.

### Stage 4 — ESP-NOW Node (v3, December 2026)

The Wi-Fi drops never really went away, so I stopped using Wi-Fi. A roommate built an ESP-NOW gateway for the apartment, and v3 of the knob is a node on it: it broadcasts small packets on a fixed radio channel, and the gateway forwards them to the same MQTT topics as before, so none of the Home Assistant side had to change. The firmware has no network credentials in it anymore.

Three things came up on the way:

- **Turns that undid themselves.** The old code read the DT pin once on each falling edge of CLK. Contact bounce made a single click register as down, up, down, so the light brightened and dimmed on one turn. v3 decodes every Gray-code transition on both pins and only counts a click once the knob settles, so bounce cancels out.
- **Lost packets.** ESP-NOW broadcasts have no retry, and my room is far from the gateway. Each message now goes out three times with the same ID, and the gateway keeps one.
- **Updates.** After one last USB flash, every version since has been built by GitHub Actions and flashed over the mesh by Home Assistant. See [push-to-flash OTA](/mesh-ota/).

Encoder turns are batched every 150 ms into a signed step count, and Home Assistant turns that into one brightness change of 10% per click.

---

## Home Assistant Integration

With the ESP32 publishing simple string commands (`increase`, `decrease`, `toggle`, `reset`), Home Assistant automations take over the actual control of the smart bulbs (`light.dylan_s_lights_2`). 

**Brightness Adjustment (Step Percentage):**
```yaml
alias: Increase Dylan's Lights
trigger:
  - trigger: mqtt
    topic: home/lights/esp32/brightness/state
    payload: increase
action:
  - action: light.turn_on
    data:
      brightness_step_pct: 10
      transition: 0
    target:
      entity_id: light.dylan_s_lights_2
```
*(A mirrored automation handles the "decrease" payload using `brightness_step_pct: -10`)*

**Long-Press Reset (100% White):**
```yaml
alias: Reset Dylan's Lights
trigger:
  - trigger: mqtt
    topic: home/lights/esp32/state
    payload: reset
action:
  - action: light.turn_on
    data:
      brightness_pct: 100
      rgb_color: [255, 255, 255]
    target:
      entity_id: light.dylan_s_lights_2
```

---

## Architecture Diagram

```text
┌─────────────────────────────────┐
│     Custom 3D-Printed Mount     │
│  - Covers physical wall switch  │
│  - Rotary Encoder (Turn & Push) │
│  - DHT11 Temp/Humidity Sensor   │
└────────────┬────────────────────┘
             │ GPIO Inputs
             ▼
┌─────────────────────────────────┐
│              ESP32              │
│  - Debounces rotary & button    │
│  - Reads DHT11 sensor           │
│  - Translates to string payloads│
└────────────┬────────────────────┘
             │ MQTT Publish (WiFi)
             ▼
┌─────────────────────────────────┐
│      Mosquitto MQTT Broker      │
│  home/lights/esp32/state        │
│  home/lights/esp32/brightness   │
└────────────┬────────────────────┘
             │ MQTT Subscribe
             ▼
┌─────────────────────────────────┐
│         Home Assistant          │
│  - Automations interpret strings│
│  - Adjusts smart bulb entities  │
└─────────────────────────────────┘
```

---

## Status & Reflections

- **Functional but Flawed (through v2):** The system successfully maps rotation to 10% brightness steps, clicks to toggles, and holds to resets. However, the ESP32 suffered from intermittent WiFi connection drops, requiring periodic reboots. v3 replaced Wi-Fi with ESP-NOW, which ended that. 
- **Architectural Lesson:** Moving state management off the edge device (the ESP32) and centralizing it in Home Assistant (using relative step commands) was a major turning point in building resilient smart home hardware. 
- **Current State:** Since integrating Alexa and mmWave presence sensors, the physical switch is rarely used. It remains on the wall mostly as an aesthetic piece and a functional fallback for guests.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Microcontroller | ESP32 |
| Inputs/Sensors | Rotary Encoder, DHT11 |
| Firmware | Arduino (C++) — WiFi, PubSubClient, DHT |
| Messaging | ESP-NOW to a gateway, then MQTT (Mosquitto broker) |
| Updates | GitHub Actions build, OTA over the mesh via Home Assistant |
| Smart home | Home Assistant Automations |
| Fabrication | 3D Printing (CAD enclosure) |
