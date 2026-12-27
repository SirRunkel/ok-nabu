# ok-nabu

A DIY local voice assistant for Home Assistant, built with ESPHome.

![The ok-nabu enclosure with mute active: the logo on top glows red](docs/images/enclosure.jpg)

**Status:** first release.

## What works

- Wake word "Okay Nabu", detected on the device
- Voice commands through a Home Assistant Assist pipeline
- Spoken replies on a local speaker, with adjustable volume
- Announcements from Home Assistant (`assist_satellite.announce`)
- Status LED, mute touch button, custom touch button
- Short tones when the wake word is detected and when muting or unmuting

## Demo

![A voice command: the logo glows blue while listening and green while replying](docs/images/demo.gif)

## Hardware

ESP32 Dev Kit C with 38 pins (ESP32-WROOM-32, CP2102), INMP441 microphone,
MAX98357A amplifier with a 4 ohm speaker, WS2812B LED and two TTP223 touch
modules. In the enclosure the ESP32 sits on a 4 x 6 cm perfboard.
See [docs/wiring.md](docs/wiring.md).

## Enclosure

The 3D printed enclosure is available on
[MakerWorld](https://makerworld.com/de/models/3865707-esp32-voice-assistant-for-home-assistant-enclosure)
under a non-commercial license. The MIT license of this repository does not apply
to the enclosure.

## Inside

![ESP32 board mounted upright behind the holder for the touch modules and LED](docs/images/inside-esp32.jpg)

![Speaker in its mount, MAX98357A amplifier on the right, perfboard behind](docs/images/inside-speaker.jpg)

![From above: touch modules on both ends, microphone and LED in between](docs/images/inside-top.jpg)

## Assembly

![Animation: speaker and carrier board into the base, modules into the IO holder, holder onto the base, cover on top, four screws from below](docs/images/assembly.gif)

1. Put the speaker into the base.
2. Slide the carrier board with the ESP32 into the base.
3. Fit the touch modules, the microphone and the LED into the IO holder.
4. Put the IO holder on the base.
5. Put the cover on.
6. Fasten it to the base with four self-tapping countersunk screws, M3 x 6 mm,
   from below.

The animation leaves out the wires, and the electronic parts are simplified.

## Getting started

1. Copy `esphome/secrets.yaml.example` to `esphome/secrets.yaml` and fill it in.
2. Flash with `esphome run esphome/ok-nabu.yaml`, or use ESPHome Device Builder.
3. Add the device in Home Assistant.
4. Set the loudness with the "Speaker volume" control (default 85 %).

Tested with ESPHome 2026.11.3.

## Announcements

The device plays announcements from an automation or script:

```yaml
action: assist_satellite.announce
target:
  entity_id: assist_satellite.ok_nabu_assist_satellite  # use your entity ID
data:
  message: "Please open a window."
```

Announcements are also played while the microphone is muted.
While the device is speaking, it does not listen for the wake word.

## Layout

| Folder     | Content                                   |
|------------|-------------------------------------------|
| `esphome/` | ESPHome configuration                     |
| `docs/`    | Documentation and wiring schematics       |

## Credits

Inspired by [impatientmaker/esphome-voice-assist](https://github.com/impatientmaker/esphome-voice-assist)
(MIT), which is based on [this article by Tristam](https://tristam.ie/2024/1126/).

The enclosure was designed from scratch, inspired by
[REMUS's ReSpeaker Lite enclosure](https://makerworld.com/en/models/1710605-home-automation-voice-assistant-respeaker-lite)
on MakerWorld.

## License

MIT, see [LICENSE](LICENSE).
