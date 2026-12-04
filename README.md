# Tessera Video Intercom

Home Assistant helpers for the video and voice calls between [Tessera](https://github.com/MaxGramser/homeassistant_espscreen)
screens: a call status per screen, the volume held down during a call so it does not whistle, voice switching in every
call, who can be called and quiet hours, and a note on your phone for a missed call. Plus an **experimental firmware**
with volume keys and a picture of yourself in the call.

[Deutsch](README.de.md)

> [!NOTE]
> **A fun project, vibe-coded with Claude.** This is a hobby project by Ted ([@Teddzen](https://github.com/Teddzen)).
> Everything here, the blueprints, the firmware changes and these docs, was written by Claude, Anthropic's AI
> assistant, in a long chat with Ted; Ted tried it on his two screens and decided what it should do. It is not an
> official part of Tessera and not affiliated with Tessera or Anthropic. Use it at your own risk, and expect rough
> edges.

![How it fits together](docs/images/how-it-works.svg)

## Contents

- [What you get](#what-you-get)
- [What you need](#what-you-need)
- [Install](#install)
- [Screenshots](#screenshots)
- [How each part works](#how-each-part-works)
- [Experimental firmware: volume keys and a picture of yourself](#experimental-firmware-volume-keys-and-a-picture-of-yourself)
- [Good to know](#good-to-know)
- [Troubleshooting](#troubleshooting)
- [Roadmap](#roadmap)
- [License and credits](#license-and-credits)

## What you get

Tessera itself makes the calls between screens: its Call tile, ringing, answering, hanging up, and video with its
Screen camera plugin. This repository adds what Home Assistant can do around a call:

| Part | What it does | Kind |
|---|---|---|
| Call status sensor | A sensor per screen: `idle`, `calling`, `ringing` or `in_call`, with the other screen in `peer` | package |
| Limit the volume during a call | Turns a screen down while it is in a call, back afterwards | blueprint |
| Voice switching in every call | Turns on Tessera's voice switching, so a call cannot build up into a whistle | blueprint |
| Who can be called, and quiet hours | Keeps a screen's *Do not disturb* in step with a switch of yours and quiet hours | blueprint |
| Tell a phone about a missed call | A notification through the Home Assistant app | blueprint |

Nothing of this runs on the screens and nothing is installed beside Home Assistant: a package and four blueprints that
listen to the events Tessera already sends.

## What you need

- Tessera with calls between screens: the Tessera app 0.4.112 or later and screens on firmware 0.71.0 or later, each
  with a speaker and a microphone. For video, the **Screen camera** plugin with its part *Video* on both screens.
- Home Assistant 2024.10 or later.
- Tried on two Guition JC8012P4A1 V3 (10.1 inch, ESP32-P4) with Home Assistant 2026.12.

## Install

### 1. The call status sensors (package)

The blueprints for the volume read a screen's call status from this sensor.

1. Turn on [packages](https://www.home-assistant.io/docs/configuration/packages/) in `configuration.yaml`, if they
   are not on yet:

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

2. Copy [`packages/tessera_call_status.yaml`](packages/tessera_call_status.yaml) to `<config>/packages/`.
3. Fill in one block per screen: `node` is the screen's ESPHome name, its `name` and `unique_id` anything unique, and
   one `input_number` per screen at the bottom. To be sure of a screen's name, open **Developer tools > Events**,
   listen to `esp_screens_call_started` and make a call: `from` and `to` are the names.
4. **Developer tools > YAML > Check configuration**, then **All YAML configuration** to reload.

Each screen now has a sensor that is `idle`, `calling`, `ringing` or `in_call`.

### 2. The blueprints

Press a button to import a blueprint into your Home Assistant:

| Blueprint | Import | Automations |
|---|---|---|
| Limit the volume during a call | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTeddzen%2Ftessera-video-intercom%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Ftessera_call%2Fcall_volume_limit.yaml) | one per screen |
| Voice switching in every call | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTeddzen%2Ftessera-video-intercom%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Ftessera_call%2Fauto_voice_switching.yaml) | one for all screens |
| Who can be called, and quiet hours | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTeddzen%2Ftessera-video-intercom%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Ftessera_call%2Favailability_quiet_hours.yaml) | one per screen |
| Tell a phone about a missed call | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTeddzen%2Ftessera-video-intercom%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Ftessera_call%2Fmissed_call_notification.yaml) | one per phone |

Without the buttons: **Settings > Automations & scenes > Blueprints > Import blueprint**, and paste the file's
address, for example
`https://github.com/Teddzen/tessera-video-intercom/blob/main/blueprints/automation/tessera_call/call_volume_limit.yaml`.

Then open a blueprint, **Create automation**, fill in its fields and save. For the volume blueprint that is the
screen's status sensor, its media player (`media_player.<screen>_media_player`) and its `input_number` from the
package.

**Where to start:** *Voice switching in every call* and *Limit the volume during a call* together are the ones meant
against a call that whistles on the Guition panels.

## Screenshots

Importing a blueprint (Home Assistant, German interface):

![Import dialog](docs/images/import-blueprint.png)

The four blueprints after the import:

![The imported blueprints](docs/images/blueprints-imported.png)

Creating an automation from *Limit the volume during a call*:

![The blueprint's fields, part 1](docs/images/volume-blueprint-1.png)
![The blueprint's fields, part 2](docs/images/volume-blueprint-2.png)

The call view with the [experimental firmware](#experimental-firmware-volume-keys-and-a-picture-of-yourself), as a
sketch until there are photos of a real call:

![Sketch of the call view](docs/images/call-view-sketch.svg)

## How each part works

**Call status sensor.** A trigger-based template sensor per screen that follows Tessera's events
`esp_screens_call_started`, `_answered`, `_missed`, `_declined` and `_ended`. Tessera 0.4.112 does not report a
declined call, or one the caller ends while it rings; until it does, `ringing` and `calling` fall back to `idle`
after 60 seconds (Tessera ends a ring after 45).

**Limit the volume during a call.** On the Guition ESP32-P4 panels the microphone clips from about half volume, and
then the echo canceller no longer keeps a call from whistling. The blueprint turns the screen down to the volume you
choose (35 % to start with) while it is in a call: the caller as it dials, the one called only once it answers, so
the ringtone stays loud. Afterwards the screen goes back to its own volume, unless someone changed it during the
call. It never turns a screen up.

**Voice switching in every call.** Tessera can turn down the microphone of the side that listens while the other one
speaks, by 18 dB until a quarter of a second after the last word. Nobody presses anything to speak: the one who
speaks first holds the line, and two people cannot talk over each other. Tessera starts calls between two screens
that both cancel echo *without* it; this blueprint turns it on a moment after the answer with Tessera's own event
`esphome.screen_call` (action `switch`), the same the small key in the call sends, and both screens show it on that
key.

**Who can be called, and quiet hours.** Keeps the screen's own switch *Do not disturb* in step with an
`input_boolean` of yours (on: the screen takes calls) and quiet hours, also over midnight. A caller then reads that
the screen does not want to be disturbed. Tessera's doorbell is not a call and still rings.

**Tell a phone about a missed call.** A notification through the Home Assistant app on `esp_screens_call_missed`,
for every screen or one.

## Experimental firmware: volume keys and a picture of yourself

Two things Home Assistant cannot add, because they are part of the screen's call view, are in a fork of Tessera:

- **Quieter and Louder keys** in the call, a tenth of the screen's volume per press, the new value shown for a moment.
- **A picture of yourself** in a video call, small in the bottom left corner.
- And Tessera telling Home Assistant about **every** end of a call (declined, cancelled, gone).

It builds and starts on two Guition JC8012P4A1 V3; the keys and the picture of yourself in a real call are still to
be tried. It is experimental, and a screen that builds from it gets no automatic Tessera updates until you point it
back. Everything about it, how to try it and how to go back:
**[docs/FIRMWARE.md](docs/FIRMWARE.md)**.

These changes are offered to Tessera as well; once Tessera has them, the fork is not needed.

## Good to know

- **Calls to the Home Assistant app on a phone are not possible:** Tessera calls go between screens.
- The voice switching blueprint uses Tessera's event `esphome.screen_call`
  ([Tessera docs/CALLS.md](https://github.com/MaxGramser/homeassistant_espscreen/blob/main/docs/CALLS.md)). Should
  Tessera offer "always start with voice switching" as a setting, use that instead.
- The *Do not disturb* blueprint owns the switch: a *Do not disturb* switched by hand stays until the next change of
  your switch or of the quiet hours.

## Troubleshooting

| Symptom | Look at |
|---|---|
| The status sensor stays `idle` during a call | `node` in the package must be the screen's ESPHome name exactly (with `-`, as in the events) |
| The volume does not go down | The automation's fields: the right status sensor, the same screen's media player, its own `input_number` |
| It still whistles | Both blueprints on? Try 30 % in the volume blueprint; screens in different rooms |
| Nothing rings | *Do not disturb* is on: your "can be called" switch, or quiet hours |
| A blueprint will not import | Home Assistant 2024.10 or later; paste the `github.com/.../blob/main/...` address |

## Roadmap

- Photos of a real call with the experimental firmware.
- The firmware changes in Tessera itself, so no fork is needed.
- Maybe: calls to the Home Assistant app on a phone (needs Tessera).

## License and credits

MIT, see [LICENSE](LICENSE).

- [Tessera](https://github.com/MaxGramser/homeassistant_espscreen) by MaxGramser (AGPL-3.0) does the actual calling;
  the experimental firmware is a fork of it under its license.
- Written by Claude (Anthropic) for and with Ted. A fun project, not a product.
