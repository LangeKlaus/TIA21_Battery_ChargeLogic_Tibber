# Änderungsverlauf

Das Format orientiert sich an [Keep a Changelog](https://keepachangelog.com/de/1.1.0/).
Versionen beziehen sich auf den Baustein `FB0185_ChargeLogic_Tibber`.

## [Unreleased] - 2026-12-14
### Geändert
- `homeassistant/`: Automation und Modbus-Konfiguration auf den produktiven Stand gebracht (alle gelesenen Kostal-Register,
  Automation als Eintrag der `automations.yaml`). Optionale Stopp-Automation entfernt, da nicht eingesetzt.

## [2.7] - 2026-12-14
### Geändert
- `Iar_Prices` ist ein reiner Eingang (zuvor InOut). Verhindert, dass beim Copy-in/Copy-out zwischen
  optimiertem Baustein und Standard-DB (`DB0089`) frische Home-Assistant-Werte überschrieben werden.
- Gruppenkennung der Schnittstelle als Präfix im Kommentar (`// [Messwerte] ...`), exportfest.
- Baustein heißt `FB0185_ChargeLogic_Tibber`.

## [2.6] - 2026-10-18
### Hinzugefügt (25.10.2026)
- Morgenpreise gelten nur, wenn die Morgen-Hälfte keine 0.0-Werte enthält (HA schreibt nicht atomar).
- Home Assistant: `strompreise.yaml` füllt die Sensoren nach lokaler Uhrzeit (Sommer-/Winterzeit-fest).

### Hinzugefügt (18.10.2026)
- Optionale PV-Prognose als Gutschrift beim Ladebedarf (`Ix_UsePvForecast`, `Ir_PvForecastToday_kWh`,
  `Ir_PvForecastTomorrow_kWh`, `Ir_PvUsableFactor`, Ausgang `Or_PvCredit_kWh`).

## [2.5] - 2026-10-18
### Hinzugefügt
- `Ir_MaxPriceChargeFix = 0`: im dynamischen Modus keine absolute Obergrenze.
- Spreizungsbewertung: `Or_PriceSpread`, `Or_EcoMargin`, `Ox_SpreadTooSmall`.
- Diagnose: `Oi_WindowMinIdx`, `Oi_PlanFirstIdx`.
- Neue Statustexte „Spreizung zu klein“ und „Alle Preise über Obergrenze“.

### Behoben
- Erkennung der Morgenpreise: Zeitregel `Ii_TomorrowEarliestSlot` (13:00) und Vergleich mit dem veralteten Stand.
- Preisschwelle wird auch bei Preisänderungen im laufenden Slot neu berechnet.

## [2.4] - 2026-10-14
- Schnittstelle logisch gruppiert, README.

## [2.3] - 2026-10-14
- Überbrückungsladung (lernendes Lastprofil `Sar_LoadProfile`).

## [2.2] - 2026-10-10
- Automatische Erkennung der Preise für morgen (Array-Hälfte 96..191).

## [2.1] - 2026-10-10
- Ausgänge für Preisbereich (Plan/Fenster).

## [2.0] - 2026-10-10
- Namenskonvention (I/O/IO/S/T + x/r/i/di/t/s/dtl/ar/tmr).

## [1.9] - 2026-10-10
- Ausgänge werden nur geschrieben (nie gelesen), ein Schreibblock am Ende, kein `RETURN`.

## [1.8] - 2026-10-10
- Force-Ende setzt Ladung zurück, Parameterprüfung, dynamische Preisschwelle mit Wirtschaftlichkeits-Deckel,
  Fallback auf feste Schwelle, Leistungsbegrenzung.

## [1.1 – 1.7] - bis 2026-01-06
- Hysterese, Debounce, SOC-Block, Force-Charge.
