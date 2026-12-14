# Home-Assistant-Seite

## Voraussetzungen

- [EPEX Spot](https://github.com/mampfes/ha_epex_spot) (Tibber als Quelle) mit Entität `sensor.epex_spot_data_market_price`
- S7-PLC-Integration (HACS) mit Verbindung zur SPS
- Modbus-TCP-Hub `modbus_Kostal` zum Kostal-Wechselrichter

## Dateien

| Datei | Zweck |
|---|---|
| `templates/strompreise.yaml` | 192 Template-Sensoren `epex_price_0 … epex_price_191` (nach lokaler Uhrzeit) |
| `automations/kostal_ladeleistung_schreiben.yaml` | schreibt die Ladevorgabe alle 10 s in Register 1034 |
| `automations/kostal_ladevorgabe_beenden.optional.yaml` | optional: schreibt beim Abschalten einmalig 0 W |
| `modbus/modbus.example.yaml` | Modbus-Hub und Lese-Sensor für Register 1034 (IP ersetzen) |
| `s7plc/s7plc_export_ladelogik.yaml` | Auszug des S7-PLC-Exports: Preis-Sync nach `DB89` und benötigte Sensoren |
| `configuration.example.yaml` | relevante Einbindungen in der `configuration.yaml` |

## Einrichten

1. `templates/strompreise.yaml` nach `/config/templates/` kopieren und in der `configuration.yaml` einbinden
   (`template: !include templates/strompreise.yaml`). Danach *Entwicklerwerkzeuge → YAML → Template-Entitäten neu laden*.
2. In der S7-PLC-Integration die Preis-Sensoren auf `DB89,R0 … R764` schreiben lassen (siehe Auszug in `s7plc/`).
3. Automation `kostal_ladeleistung_schreiben.yaml` anlegen. Entitätsnamen (`s7_plc_batterie_charge_power`,
   `s7_plc_battery_charge_aktiv`) an die eigene Installation anpassen.

## Prüfen

- `{{ state_attr('sensor.epex_spot_data_market_price','data') | length }}` in *Entwicklerwerkzeuge → Vorlage*:
  96 (Normaltag) bzw. 100 / 92 am Umstelltag, nach Veröffentlichung der Morgenpreise das Doppelte.
- Nach 13:00: `sensor.epex_price_96 … 191` müssen ungleich 0 sein und in der SPS in `DB0089.Preis[96…191]` ankommen.
- An den Sync-Entitäten (`sensor.s7_plc_s7_plc_entity_sync_db89_r…`) auf `error_count` achten. Werte über 0 bedeuten
  fehlgeschlagene Schreibzugriffe auf die SPS. Dann die Integration neu laden und den Wert in der SPS gegenprüfen.

## Hinweise

- Die Sensoren liefern `0`, solange ein Preis fehlt. Der Baustein erkennt „Morgenpreise nicht verfügbar“ daran.
- IP-Adressen und Zugangsdaten gehören nicht in dieses Repository. Die Beispiele verwenden Platzhalter.
