---
title: The $50 Thrift-Store Surround System
short_title: Thrift-store surround
summary: A Magnavox receiver from around 2000 for $10 and four vintage speakers for $40, set up in one evening as real
  Dolby Digital surround for the apartment TV. It took a can of contact cleaner and a lot of staring at a VFD display.
icon: 🔊
highlights:
- $10 receiver, $40 for four speakers
- Real Dolby Digital over optical
- Tested in the store with scrap wire
status: live
area: other
rank: 50
started: 2026-12
role: Solo
stack:
- Magnavox MFX 450 receiver
- EMI 629 speakers
- Nordmende SP-600 speakers
- Optical (Toslink)
- Roku TV
- ESP32
- ESPHome
- Music Assistant
tags:
- Hardware debugging
- Rotary encoder
- Home Assistant
- ESP32
- Automation
links:
- label: "Notes: settings and wiring"
  url: https://github.com/dmzickus/homelab/tree/main/living-room-audio
- label: "Code: ESP32 receiver control"
  url: https://github.com/dmzickus/embedded-projects/tree/main/smart-home/mfx450_remote
timeline:
- date: 2026-12
  text: Bought a Magnavox MFX 450 receiver ($10) and four vintage speakers ($40) at a thrift store, after testing the
    receiver on the shelf with scrap speaker wire.
- date: 2026-12
  text: Cleaned the dead volume knob, calibrated levels with a phone SPL meter, and got Dolby Digital 5.1 from the TV
    over optical.
- date: 2026-12
  text: Added it to Music Assistant as an AirPlay player through the Roku TV, then found the TV's optical output ignores
    AirPlay volume.
- date: 2026-12
  text: Found its RC-5 remote codes with a Flipper Zero and wired an ESP32 into the IR receiver, so Home Assistant can
    change the volume, mute and put it in standby.
---
I went to a thrift store and saw a black receiver on a shelf with a $10 sticker. It turned out to be a **Magnavox MFX 450**, a 5.1 receiver from around 2000 with Dolby Digital and DTS. It has no HDMI, but it does have optical and coax inputs, and that's all a TV needs.

## Testing it in the aisle

I couldn't take anything home first, so I tested it in the store. FM static from the tuner showed the amp worked. A Venturer speaker from a neighbouring shelf, wired up with whatever I could find, confirmed the left, right and center outputs. The center only woke up once I turned on a surround mode. The one real problem was the **volume knob**: it turned smoothly but the receiver ignored it. On a receiver this age that's almost always a dirty rotary encoder rather than a dead amp, so I bought it.

Next to it was a set of four speakers for $40, which turned out to be two pairs: **Nordmende SP-600s** and a pair of **EMI 629s**, both 8 Ω. EMI was the British record company's hi-fi arm, and these were imported to the US in the late '60s and '70s. I couldn't test them in the store, so I shone a flashlight through the grilles to check the foam and took the gamble.

## Setup

- **Wire:** 100 ft of 18/2 from Home Depot, which is plenty for apartment runs.
- **Layout (4.0):** EMIs as the fronts, Nordmendes as the rears, no center or sub yet. Center dialogue and bass fold into the fronts.
- **Calibration:** the receiver's test tone plus a phone SPL meter app. The Nordmendes are less efficient, so the rears needed a boost and the fronts came down.
- **TV:** the Roku TV sends audio over optical. On its default format the sound crackled and dropped out, because the receiver predates Dolby Digital Plus. Forcing the output to plain **Dolby Digital** fixed it, and the display lit up `AC3 3/2.1`.
- **Volume knob:** one round of contact cleaner sprayed down the shaft brought it mostly back to life. It needs a second round.

## What I learned

- **Pro Logic is not stereo.** It sends filtered, delayed ambience to the rears, so music sounded smeared and the rears felt quiet even with their level maxed. Movies in Dolby Digital are the opposite: real, separate rear channels.
- **Surround off means downmix.** With surround off, the receiver folds even 5.1 into the two fronts, so there's no single setting that does both "stereo music" and "5.1 movies."
- **Don't max an old amp.** I turned it all the way up once and it shut itself off. That was the protection circuit, not a crash. Everything survived.

## Making it smart (in progress)

The first goal was music from Home Assistant. Music Assistant found the Roku TV as an **AirPlay** player, but nothing played until I set the TV's AirPlay to require a password and gave Music Assistant that password; with the on-screen code option it just refused the connection. Then the catch: the TV sends a **fixed level** over optical, so AirPlay volume did nothing. Volume has to come from the receiver itself.

The receiver turned out to be a rebadged Philips, and the Philips service manual showed what's behind the front panel: a single microcontroller reading the buttons, the volume and source encoders, and an **RC-5** infrared receiver. I tried emulating the volume encoder first, but its common pin sat around 2.5 V instead of ground, which a multimeter couldn't explain. The IR line was cleaner, so I went that way instead.

- **Codes:** with no original remote, I guessed standard RC-5 addresses on a Flipper Zero until the receiver answered: volume and mute on system 16, standby on system 17, and "select source" (command 63) on the TV and CD systems, which also wakes it up.
- **Wiring:** two wires soldered to the IR receiver's signal and ground pins. An ESP32 pulls the signal line low through a 1 kΩ resistor to inject the codes directly, with no IR LED.
- **Firmware:** ESPHome, after my first ESP32 turned out to have bad flash and refused to boot anything. Home Assistant gets a power switch, a 0-50 volume slider, mute and a source picker.

Volume, mute and standby work. **Source select doesn't yet:** the receiver takes the exact same codes from the Flipper but ignores them from the ESP, even with repeated frames and both toggle-bit values. The ESP now has a second pin listening on the same line, so the next step is to capture what the Flipper actually sends and replay it.

## Next

- Capture and replay the source-select codes, so Home Assistant can wake the receiver and switch it to the TV input on its own.
- Combine the AirPlay player and the receiver controls into one "Living Room Speakers" player, then voice control.
- A center speaker for clearer dialogue, and a powered sub.
