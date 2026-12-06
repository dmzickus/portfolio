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
- date: 2026-12
  text: Got source select and wake working (the receiver wants those keys held), switched volume to calibrated holds
    so it lands exactly, and made the ESP the power and volume control of the Music Assistant player.
- date: 2026-12
  text: Tested Spotify through Music Assistant end to end from standby, then exposed the player to Alexa and set
    announcements to keep the current volume.
- date: 2026-12
  text: Made the living room Echo hand Spotify to the receiver, added a wake volume, a 15-minute idle standby, a
    volume cap, mute that pauses music, and Spotify app volume control.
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

## Making it smart

The first goal was music from Home Assistant. Music Assistant found the Roku TV as an **AirPlay** player, but nothing played until I set the TV's AirPlay to require a password and gave Music Assistant that password; with the on-screen code option it just refused the connection. Then the catch: the TV sends a **fixed level** over optical, so AirPlay volume did nothing. Volume has to come from the receiver itself.

The receiver turned out to be a rebadged Philips, and the Philips service manual showed what's behind the front panel: a single microcontroller reading the buttons, the volume and source encoders, and an **RC-5** infrared receiver. I tried emulating the volume encoder first, but its common pin sat around 2.5 V instead of ground, which a multimeter couldn't explain. The IR line was cleaner, so I went that way instead.

- **Codes:** with no original remote, I guessed standard RC-5 addresses on a Flipper Zero until the receiver answered: volume and mute on system 16, standby on system 17, and "select source" (command 63) on the TV and CD systems, which also wakes it up.
- **Wiring:** two wires soldered to the IR receiver's signal and ground pins. An ESP32 pulls the signal line low through a 1 kΩ resistor to inject the codes directly, with no IR LED.
- **Firmware:** ESPHome, after my first ESP32 turned out to have bad flash and refused to boot anything. Home Assistant gets a power switch, a 0-50 volume slider, mute and a source picker.

Volume, mute and standby worked right away. Source select didn't: the receiver took the same codes from the Flipper but ignored them from the ESP. A second ESP pin listening on the same line sorted it out. The Flipper keeps sending the frame for as long as the button is down, and the receiver only switches inputs after about half a second of that, so a short burst from the ESP did nothing. Holding it for 7 frames works every time, from standby too.

## Getting the volume exact

The receiver never reports its volume, so the ESP has to count every step, and that's where it got fiddly:

- **Toggle bit.** Real remotes flip one bit of the RC-5 frame on every new press, and repeated frames with the same bit mean "held." I copied that, so two quick presses can't look like one long one.
- **Fast taps get dropped.** Sending separate presses much faster than one every 0.4 s lost the odd step. The sniffer showed every frame arriving clean on the wire, and the Flipper drops taps too if I press it fast, so it's the receiver's limit, not the signal.
- **Holds don't.** Holding volume moves one step, waits about half a second, then one step per frame, so N steps is a hold of N + 4 frames. I checked it at several sizes and it landed exactly every time. Now every volume change is one hold, and a 15-step change takes about 2 seconds.
- **Re-anchoring.** Whenever the ESP wakes the receiver, it holds the volume down to 0 and back up to where it should be, so any drift can't last past one session.

The ESP is now the power and volume control of the **Living Room Speakers** player in Music Assistant: starting music wakes the receiver on the TV input, the player's volume slider moves the receiver, and turning it off puts the receiver in standby.

## Does it actually work?

With the receiver in standby, I played a Spotify track on Living Room Speakers. The receiver woke on the TV input right away and music started about 4 seconds later. Because of the re-anchoring, it starts at volume 0 and climbs back to the set level by about 11 seconds. In practice it sounded like a fade-in, though it started to bug me once I used it every day, so I moved the re-anchoring to when it turns off (below). The TV's own speakers stay silent while it plays, so nothing needs muting.

The player is now exposed to Alexa, so "turn on Living Room Speakers" and volume commands go through the same path. Announcements play at whatever the current volume is. Raising and restoring it would mean two slow volume holds for a few seconds of speech.

## Living with it

A week of actually using it turned up a list of small annoyances, so I fixed them one at a time:

- **Alexa plays on the speakers.** When the living room Echo starts Spotify, Home Assistant moves it to the receiver through Spotify Connect, turning the receiver on first if needed. It still starts on the Echo for a second or two before it moves over, which only a custom Alexa skill could fix.
- **Volume as a percentage.** The receiver trips its protection somewhere above 40, so there's a **Max Volume** (35) that nothing can go past, and Alexa, Music Assistant and the Spotify app all treat 100% as that cap. They share one volume on the player, so they have to use the same scale.
- **A default level.** Waking from standby always lands on volume 15. The volume re-anchoring now happens while the receiver is turning off, so music starts at the right level instead of sweeping up from 0.
- **Sliders that keep up.** Dragging the Spotify volume slider used to queue up a hold per tick and fall behind. Now the ESP just heads for the latest value.
- **Standby on its own.** After 15 minutes with nothing playing and the TV off, the receiver goes back to standby.
- **Mute means pause for music.** "Mute" pauses whatever's playing and "unmute" resumes it. For TV and movies it drops the volume to 0 and puts it back, since the receiver's own mute button only toggles and I can't read which state it's in.

Two things are still rough. If someone uses the front panel or the Flipper, Home Assistant can't tell, so its power and volume state stay wrong until the next command or resync. And one morning nothing would respond at all: the receiver's front-panel chip had locked up and ignored every remote, which a power cycle fixed.

## Next

- A center speaker for clearer dialogue, and a powered sub.
- An Alexa skill that sends music straight to the speakers, so it never starts on the Echo.
