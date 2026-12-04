# Tessera Video Intercom

Home-Assistant-Helfer für Video- und Sprachanrufe zwischen [Tessera](https://github.com/MaxGramser/homeassistant_espscreen)-Screens:
Anrufstatus pro Screen, begrenzte Lautstärke im Anruf gegen Pfeifen, Sprachumschaltung in jedem Anruf, Erreichbarkeit
und Ruhezeiten, Handy-Benachrichtigung bei verpasstem Anruf. Dazu eine **experimentelle Firmware** mit Lauter/Leiser-
Tasten und einem Bild von dir selbst im Anruf.

[English](README.md)

> [!NOTE]
> **Ein Spaßprojekt, „vibe-gecodet" mit Claude.** Das ist ein Hobbyprojekt von Ted ([@Teddzen](https://github.com/Teddzen)).
> Alles hier, die Blueprints, die Firmware-Änderungen und diese Doku, hat Claude geschrieben, der KI-Assistent von
> Anthropic, in einem langen Chat mit Ted; Ted hat es an seinen zwei Screens ausprobiert und entschieden, was es tun
> soll. Kein offizieller Teil von Tessera, nicht mit Tessera oder Anthropic verbunden. Nutzung auf eigene Gefahr.

![So spielt alles zusammen](docs/images/how-it-works.svg)

## Was du bekommst

Die Anrufe selbst macht Tessera: Kachel „Anrufen", Klingeln, Annehmen, Auflegen, Video mit dem Plugin Screen camera.
Dieses Repo ergänzt, was Home Assistant rund um einen Anruf tun kann:

| Teil | Was es macht | Art |
|---|---|---|
| Anrufstatus-Sensor | pro Screen `idle`, `calling`, `ringing` oder `in_call`, Gegenstelle in `peer` | Paket |
| Limit the volume during a call | Screen im Anruf leiser, danach zurück | Blueprint |
| Voice switching in every call | Tesseras Sprachumschaltung in jedem Anruf an, gegen Pfeifen | Blueprint |
| Who can be called, and quiet hours | „Do not disturb" nach deinem Schalter und Ruhezeiten | Blueprint |
| Tell a phone about a missed call | Benachrichtigung über die Home-Assistant-App | Blueprint |

Auf den Screens läuft davon nichts, und neben Home Assistant wird nichts installiert.

## Voraussetzungen

- Tessera-App ab 0.4.112, Screens ab Firmware 0.71.0, mit Lautsprecher und Mikrofon. Für Video auf beiden Screens das
  Plugin **Screen camera** mit dem Teil *Video*.
- Home Assistant ab 2024.10.
- Getestet mit zwei Guition JC8012P4A1 V3 (10,1 Zoll, ESP32-P4) und Home Assistant 2026.12.

## Installation

### 1. Anrufstatus-Sensoren (Paket)

1. In `configuration.yaml` Pakete einschalten, falls noch nicht geschehen:

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

2. [`packages/tessera_call_status.yaml`](packages/tessera_call_status.yaml) nach `<config>/packages/` kopieren.
3. Pro Screen einen Block ausfüllen: `node` = ESPHome-Name des Screens, `name` und `unique_id` beliebig, eindeutig,
   und unten ein `input_number` pro Screen. Den Namen sicher herausfinden: **Entwicklerwerkzeuge → Ereignisse**,
   `esp_screens_call_started` abonnieren und anrufen, `from` und `to` sind die Namen.
4. **Entwicklerwerkzeuge → YAML → Konfiguration prüfen**, dann **Alle YAML-Konfigurationen** neu laden.

### 2. Blueprints

Über die Import-Knöpfe in der [englischen README](README.md#2-the-blueprints), oder von Hand:
**Einstellungen → Automationen & Szenen → Blueprints → Blueprint importieren** und die Adresse der Datei einfügen,
zum Beispiel
`https://github.com/Teddzen/tessera-video-intercom/blob/main/blueprints/automation/tessera_call/call_volume_limit.yaml`.

Dann die Blueprint öffnen, **Automation erstellen**, Felder ausfüllen, speichern. Beim Lautstärke-Blueprint: der
Status-Sensor des Screens, sein Media Player (`media_player.<screen>_media_player`) und sein `input_number` aus dem
Paket.

**Gegen Pfeifen** gedacht sind *Voice switching in every call* und *Limit the volume during a call* zusammen.

## Screenshots

Blueprint importieren:

![Import-Dialog](docs/images/import-blueprint.png)

Die vier Blueprints nach dem Import:

![Importierte Blueprints](docs/images/blueprints-imported.png)

Automation aus *Limit the volume during a call* erstellen:

![Felder, Teil 1](docs/images/volume-blueprint-1.png)
![Felder, Teil 2](docs/images/volume-blueprint-2.png)

Die Anrufansicht mit der experimentellen Firmware, als Skizze bis zu Fotos eines echten Anrufs:

![Skizze der Anrufansicht](docs/images/call-view-sketch.svg)

## So funktioniert es

- **Status-Sensor:** folgt Tesseras Ereignissen. Tessera 0.4.112 meldet Ablehnen und Abbrechen beim Klingeln nicht;
  bis dahin fällt `ringing`/`calling` nach 60 s auf `idle` zurück.
- **Lautstärke:** Das Guition-Mikrofon übersteuert ab etwa 50 %, dann wirkt die Echo-Unterdrückung nicht mehr. Im
  Anruf geht der Screen auf deine Anruf-Lautstärke (Start: 35 %): der Anrufer beim Wählen, der Angerufene erst beim
  Annehmen, damit der Klingelton laut bleibt. Danach zurück, außer jemand hat im Gespräch nachgeregelt. Nie lauter.
- **Sprachumschaltung:** Die zuhörende Seite wird um 18 dB gedämpft, bis eine Viertelsekunde nach dem letzten Wort.
  Kein Knopf zum Sprechen, aber nicht gleichzeitig reden. Eingeschaltet über Tesseras Ereignis `esphome.screen_call`
  (Aktion `switch`), wie die kleine Taste im Anruf.
- **Erreichbarkeit/Ruhezeiten:** steuert den Schalter „Do not disturb" des Screens, auch über Mitternacht.
- **Verpasst:** Benachrichtigung bei `esp_screens_call_missed`.

## Experimentelle Firmware

Lauter/Leiser-Tasten im Anruf, ein Bild von dir selbst im Videoanruf und Ereignisse für jedes Anrufende: in einem
Fork von Tessera. Läuft auf zwei JC8012P4A1 V3; die neuen Funktionen im echten Anruf sind noch zu testen. Solange ein
Screen daraus baut, bekommt er keine automatischen Tessera-Updates. Alles dazu, Ausprobieren und Zurückstellen:
**[docs/FIRMWARE.md](docs/FIRMWARE.md)** (englisch). Die Änderungen werden auch Tessera angeboten.

## Gut zu wissen

- **Anrufe zur Home-Assistant-App aufs Handy gehen nicht:** Tessera ruft nur zwischen Screens.
- Der Ruhezeiten-Blueprint „besitzt" den Schalter „Do not disturb": von Hand geschaltet bleibt er bis zur nächsten
  Änderung deines Schalters oder der Ruhezeiten.

## Fehlersuche

| Problem | Prüfen |
|---|---|
| Status bleibt `idle` | `node` im Paket genau wie im Ereignis (mit `-`) |
| Lautstärke geht nicht runter | Felder der Automation: richtiger Sensor, Media Player desselben Screens, eigenes `input_number` |
| Pfeift weiter | Beide Blueprints an? 30 % probieren; Screens in getrennten Räumen |
| Nichts klingelt | „Do not disturb" an: dein Schalter oder Ruhezeit |

## Lizenz und Dank

MIT, siehe [LICENSE](LICENSE). [Tessera](https://github.com/MaxGramser/homeassistant_espscreen) von MaxGramser
(AGPL-3.0) macht die eigentlichen Anrufe; die experimentelle Firmware ist ein Fork davon unter dessen Lizenz.
Geschrieben von Claude (Anthropic) für und mit Ted. Ein Spaßprojekt, kein Produkt.
