# Experimental firmware: volume keys and a picture of yourself in a call

> [!WARNING]
> Experimental, vibe-coded with Claude, tried on two Guition JC8012P4A1 V3 only. A screen that builds from it gets
> **no automatic Tessera updates** until you point it back. If a build fails, the screen keeps the firmware it has.

## What is in it

The fork [Teddzen/homeassistant_espscreen](https://github.com/Teddzen/homeassistant_espscreen), branch
[`intercom`](https://github.com/Teddzen/homeassistant_espscreen/tree/intercom): Tessera at its release
`screens-v0.4.112` with four commits on top.

| Commit | What it changes |
|---|---|
| Calls: every call that started ends with one event in Home Assistant | The Tessera app (`calls.py`): a declined call fires `esp_screens_call_declined`; a call called off or lost while it rang fires `esp_screens_call_missed` with `why` (`no_answer`, `cancelled`, `gone`). With tests. Takes effect only with a Tessera app built from it, not through the screens. |
| Calls: Quieter and Louder keys during a call | The firmware (`module_call.cpp`): two keys beside the speaker key, a tenth of the screen's own volume (the media player's, as under Extras) per press, between 5 and 100 %; the timer shows the new volume for two seconds. On smaller screens they become small keys in the corner. |
| Calls: the picture of oneself in a video call | The firmware: your own camera small in the bottom left corner of the picture's room (about 230 x 130 on a 10-inch screen), the other screen's picture about 5 % narrower above it, the two never overlapping. Only in a live video call with the camera on; the camera key takes it away. Needs the Screen camera plugin. |
| Fork only | Makes the JC8012P4A1 V3 take its components and fonts from the fork. Not meant for Tessera. |

The three call changes are written to Tessera's own rules (its docs, changelog and tests are updated with them) and
are offered to Tessera. Not yet measured: what the picture of yourself costs the other's pictures a second. The
picture is not mirrored.

![Sketch of the call view](images/call-view-sketch.svg)

## Try it (JC8012P4A1 V3 only)

Only this board's package points to the fork; another board would build Tessera's own components and not get the
keys or the picture.

1. In Home Assistant, open the screen's own YAML in the ESPHome folder, `/config/esphome/<screen>.yaml` (with the
   File editor or Studio Code Server). Keep a copy of it.
2. Change three lines:

   ```yaml
   substitutions:
     GITHUB_REF: "intercom"                    # was "screens-v0.4.112"

   packages:
     display:
       url: https://github.com/Teddzen/homeassistant_espscreen    # was MaxGramser's
       ref: intercom                                             # was screens-v0.4.112
       files: [packages/jc8012p4a1v3.yaml]
   ```

3. In the Tessera app: open the screen, **⋯ > Firmware & USB**. Under *ESPHome profile* pick **this screen's** file
   (the page preselects one, check it), *Install on* **Wi-Fi / OTA**, then **Build & install**. The first build takes
   about 8 to 12 minutes.
4. The page ends with `Succeeded: install`. The screen restarts and comes back on its own.

Do one screen first, and the second once the first came back as usual. For the keys and the picture on both ends of
a call, both screens need it.

## Go back to Tessera

Put the three lines back as they were (`GITHUB_REF` and `ref` to the Tessera version your app shows, for example
`screens-v0.4.112`, and `url` to `https://github.com/MaxGramser/homeassistant_espscreen`), then build and install the
same way. From then on the screen gets Tessera's updates again.

## Build it yourself

```sh
git clone --branch intercom https://github.com/Teddzen/homeassistant_espscreen.git
```

The patches alone are the first three commits of the branch.
