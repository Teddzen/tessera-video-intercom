# Tessera Video Intercom

Home Assistant helpers for the calls between [Tessera](https://github.com/MaxGramser/homeassistant_espscreen) screens:
a call status per screen, the volume held down during a call, voice switching in every call, who can be called and
quiet hours, and a note on your phone for a missed call.

Tessera itself makes the calls (its Call tile, ringing, answering, video with the Screen camera plugin). This adds
nothing to the screens and no app: it is a Home Assistant package and four blueprints that listen to the events
Tessera already sends.

[Deutsch](README.de.md)

## What you need

- Tessera with calls between screens: the app 0.4.112 or later, screens on firmware 0.71.0 or later, a speaker and a
  microphone on each screen (tried on two Guition JC8012P4A1 V3).
- Home Assistant 2024.10 or later with [packages](https://www.home-assistant.io/docs/configuration/packages/) switched on.

## Install

### 1. The call status sensors (package)

1. In `configuration.yaml`, if it is not there yet:

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

2. Copy [`packages/tessera_call_status.yaml`](packages/tessera_call_status.yaml) to `<config>/packages/`.
3. For each screen, fill in its block: `node` is the screen's ESPHome name. To be sure of it, open
   **Developer tools > Events**, listen to `esp_screens_call_started` and make a call: `from` and `to` are the names.
4. **Developer tools > YAML > Check configuration**, then **All YAML configuration** to reload (or restart).

Each screen now has a sensor that is `idle`, `calling`, `ringing` or `in_call`, with the other screen in `peer`.

### 2. The blueprints

| Blueprint | Import | One automation |
|---|---|---|
| Limit the volume during a call | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTeddzen%2Ftessera-video-intercom%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Ftessera_call%2Fcall_volume_limit.yaml) | per screen |
| Voice switching in every call | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTeddzen%2Ftessera-video-intercom%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Ftessera_call%2Fauto_voice_switching.yaml) | for all screens |
| Who can be called, and quiet hours | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTeddzen%2Ftessera-video-intercom%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Ftessera_call%2Favailability_quiet_hours.yaml) | per screen |
| Tell a phone about a missed call | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTeddzen%2Ftessera-video-intercom%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Ftessera_call%2Fmissed_call_notification.yaml) | per phone |

Import one, then **Create automation** from it and fill in its fields.

## What each one does

**Limit the volume during a call.** On the Guition ESP32-P4 panels the microphone clips from about half volume, and
then the echo canceller no longer keeps a call from whistling. This turns the screen down to the volume you choose
(35 % to start with) while it is in a call: the caller as it dials, the one called once it answers, so the ringtone
stays loud. Afterwards the screen goes back to its own volume, unless someone changed it during the call. It never
turns a screen up. Needs the screen's status sensor and its helper from the package.

**Voice switching in every call.** Tessera can turn down the microphone of the side that listens while the other one
speaks (by 18 dB, until a quarter of a second after the last word), so a voice cannot come back and whistle. Nobody
presses anything to speak: the one who speaks first holds the line, and two people cannot talk over each other.
Tessera starts a call between two screens that both cancel echo without it; this turns it on a moment after the
answer, as the small key in the call does, and both screens show it on that key.

**Who can be called, and quiet hours.** Keeps the screen's own switch *Do not disturb* in step with an input_boolean
of yours (on: the screen takes calls) and quiet hours. A caller then reads that the screen does not want to be
disturbed. Tessera's doorbell is not a call and still rings.

**Tell a phone about a missed call.** A notification through the Home Assistant app when nobody answered.

## Good to know

- A declined call, and a call the caller ended while it rang, reach Home Assistant only with a Tessera that reports
  them. Until then the status sensor goes back from `ringing` or `calling` to `idle` after 60 seconds.
- The voice switching blueprint uses Tessera's own event `esphome.screen_call` with the action `switch`, the one the
  screen's key sends ([Tessera docs/CALLS.md](https://github.com/MaxGramser/homeassistant_espscreen/blob/main/docs/CALLS.md)).
  Should Tessera offer it as a setting of its own, use that instead.
- Calls to the Home Assistant app on a phone are not possible: Tessera calls go between screens.

## License

MIT, see [LICENSE](LICENSE). Not affiliated with Tessera; Tessera is MaxGramser's project under the AGPL-3.0.
