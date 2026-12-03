# Tessera Video Intercom (Deutsch)

Home-Assistant-Helfer für Anrufe zwischen [Tessera](https://github.com/MaxGramser/homeassistant_espscreen)-Screens:
Anrufstatus pro Screen, begrenzte Lautstärke im Anruf, Sprachumschaltung in jedem Anruf, Erreichbarkeit und
Ruhezeiten, Benachrichtigung bei verpasstem Anruf.

Die Anrufe selbst macht Tessera. Dieses Repo fügt den Screens nichts hinzu und ist kein Add-on: ein Home-Assistant-
Paket und vier Blueprints, die auf die Ereignisse reagieren, die Tessera schon sendet.

## Voraussetzungen

- Tessera-App ab 0.4.112, Screens ab Firmware 0.71.0, mit Lautsprecher und Mikrofon (getestet mit zwei Guition
  JC8012P4A1 V3).
- Home Assistant ab 2024.10 mit eingeschalteten [Paketen](https://www.home-assistant.io/docs/configuration/packages/).

## Installation

1. **Paket:** [`packages/tessera_call_status.yaml`](packages/tessera_call_status.yaml) nach `<config>/packages/`
   kopieren, pro Screen den Block anpassen (`node` = ESPHome-Name des Screens; sicher ablesbar unter
   Entwicklerwerkzeuge → Ereignisse → `esp_screens_call_started` abonnieren und anrufen: `from` und `to`).
   Dann Entwicklerwerkzeuge → YAML → Konfiguration prüfen → **Alle YAML-Konfigurationen** neu laden.
2. **Blueprints:** über die Import-Knöpfe in der [englischen README](README.md#2-the-blueprints) importieren, dann
   jeweils **Automation erstellen** und die Felder ausfüllen.

## Die vier Blueprints

| Blueprint | Wofür | Automationen |
|---|---|---|
| Limit the volume during a call | Screen im Anruf leiser (Standard 35 %), danach zurück. Gegen Pfeifen: das Guition-Mikrofon übersteuert ab ca. 50 %. | je Screen |
| Voice switching in every call | Tesseras Sprachumschaltung in jedem Anruf einschalten: die zuhörende Seite wird um 18 dB gedämpft. Kein Knopf zum Sprechen nötig, aber nicht gleichzeitig reden. | eine für alle |
| Who can be called, and quiet hours | „Do not disturb" nach Freigabe-Schalter und Ruhezeiten. | je Screen |
| Tell a phone about a missed call | Handy-Benachrichtigung bei verpasstem Anruf. | je Handy |

## Gut zu wissen

- Abgelehnte und beim Klingeln abgebrochene Anrufe meldet Tessera erst in einer späteren Version an Home Assistant.
  Bis dahin springt der Status-Sensor nach 60 Sekunden von `ringing`/`calling` auf `idle` zurück.
- Anrufe zur Home-Assistant-App aufs Handy gehen nicht: Tessera ruft nur zwischen Screens.

## Lizenz

MIT, siehe [LICENSE](LICENSE). Kein offizieller Teil von Tessera.
