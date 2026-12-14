# Home-Assistant-Seite

## Voraussetzungen

- [EPEX Spot](https://github.com/mampfes/ha_epex_spot) (Tibber als Quelle) mit Entität `sensor.epex_spot_data_market_price`
- S7-PLC-Integration (HACS) mit Verbindung zur SPS
- Modbus-TCP-Hub `modbus_Kostal` zum Kostal-Wechselrichter

## Dateien

| Datei | Zweck |
|---|---|
| `templates/strompreise.yaml` | 192 Template-Sensoren `epex_price_0 … epex_price_191` (nach lokaler Uhrzeit) |
| `automations/kostal_ladeleistung_schreiben.yaml` | produktive Automation: schreibt die Ladevorgabe alle 10 s in Register 1034 (Eintrag der `automations.yaml`) |
| `modbus/modbus.example.yaml` | Modbus-Hub `modbus_Kostal` mit den gelesenen Kostal-Registern (nur die IP ersetzen) |
| `s7plc/s7plc_export_ladelogik.yaml` | Auszug des S7-PLC-Exports: Preis-Sync nach `DB89` und benötigte Sensoren |
| `configuration.example.yaml` | relevante Einbindungen in der `configuration.yaml` |

## Einrichten

1. `templates/strompreise.yaml` nach `/config/templates/` kopieren und in der `configuration.yaml` einbinden
   (`template: !include templates/strompreise.yaml`). Danach *Entwicklerwerkzeuge → YAML → Template-Entitäten neu laden*.
2. In der S7-PLC-Integration die Preis-Sensoren auf `DB89,R0 … R764` schreiben lassen (siehe Auszug in `s7plc/`).
3. Automation `kostal_ladeleistung_schreiben.yaml` in die `automations.yaml` übernehmen (oder per Oberfläche über „In YAML bearbeiten“). Entitätsnamen (`s7_plc_batterie_charge_power`,
   `s7_plc_battery_charge_aktiv`) an die eigene Installation anpassen.

## Gelesene Kostal-Register (Modbus, Slave 71, Float32, Word-Swap)

| Register | Sensor |
|---|---|
| 1026 | `battery_charge_power` (W) |
| 1028 | `battery_charge_current_per` (%) |
| 1030 | `battery_charge_power_per` (%) |
| 1032 | `battery_charge_current` (A) |
| **1034** | **`battery_charge_power_Watt` (W): Ladevorgabe, wird zusätzlich von der Automation beschrieben** |
| 1036 | `battery_charge_power_percent` (%) |
| 1038 / 1040 | `battery_max_charge_power` / `battery_max_discharge_power` (W) |
| 1042 / 1044 | `battery_minimum_SOC` / `battery_maximum_SOC` (%) |
| 1068 | `battery_work_capacity` (Wh) |

Beim Abschalten der Freigabe schreibt die Automation nichts mehr. Der Kostal fällt dann nach seinem Timeout auf die
eigene Logik zurück. Eine zusätzliche Stopp-Automation (0 W) wird bewusst nicht eingesetzt.

## Prüfen

- `{{ state_attr('sensor.epex_spot_data_market_price','data') | length }}` in *Entwicklerwerkzeuge → Vorlage*:
  96 (Normaltag) bzw. 100 / 92 am Umstelltag, nach Veröffentlichung der Morgenpreise das Doppelte.
- Nach 13:00: `sensor.epex_price_96 … 191` müssen ungleich 0 sein und in der SPS in `DB0089.Preis[96…191]` ankommen.
- An den Sync-Entitäten (`sensor.s7_plc_s7_plc_entity_sync_db89_r…`) auf `error_count` achten. Werte über 0 bedeuten
  fehlgeschlagene Schreibzugriffe auf die SPS. Dann die Integration neu laden und den Wert in der SPS gegenprüfen.

## Hinweise

- Die Sensoren liefern `0`, solange ein Preis fehlt. Der Baustein erkennt „Morgenpreise nicht verfügbar“ daran.
- IP-Adressen und Zugangsdaten gehören nicht in dieses Repository. Die Beispiele verwenden Platzhalter.
