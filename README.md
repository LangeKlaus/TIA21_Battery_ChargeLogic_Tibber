# TIA21 Battery ChargeLogic Tibber

Preisgesteuerte Ladelogik für einen Heimspeicher (Kostal G1 / HVS) auf einer **Siemens S7-1511 PN** (TIA Portal V21, SCL).
Grundlage sind die **Tibber-Viertelstundenpreise** (über die EPEX-Spot-Integration in Home Assistant). Die Ansteuerung des
Wechselrichters erfolgt über **Home Assistant** (Modbus, Register 1034).

**Aktuelle Version:** Baustein `FB0185_ChargeLogic_Tibber` V2.7 (14.12.2026) – siehe [CHANGELOG](CHANGELOG.md).

## Funktionen

- Dynamische Preisschwelle: lädt in den günstigsten Viertelstunden des Planungsfensters (Rang-Verfahren),
  mit Wirtschaftlichkeits-Deckel (Wirkungsgrad + Zykluskosten).
- Überbrückungsladung mit gelerntem Lastprofil, wenn der Speicher vor dem nächsten günstigen Slot leerliefe.
- Automatische Erkennung der Preise für morgen (Array-Hälfte 96..191) inkl. Schutz vor Altwerten und unvollständigem Schreiben.
- Zwangsladen bei niedrigem SOC, harter SOC-Block mit Hysterese, Leistungsbegrenzung (BMS, Netzlimit, Taper).
- Optionale PV-Prognose als Gutschrift beim Ladebedarf (Forecast.Solar).
- Transparente Ausgänge (Planbereich, Spreizung, Wirtschaftlichkeits-Marge, Statustext) für Diagnose und HMI.

## Systemüberblick

```mermaid
flowchart LR
    T[Tibber / EPEX Spot] --> HA1[Home Assistant<br/>Template-Sensoren<br/>epex_price_0..191]
    HA1 -- S7 PLC Integration --> DB89[(DB0089<br/>HA_Strompreise)]
    DB89 --> FB[FB0185<br/>ChargeLogic_Tibber]
    FB -- Or_ChargePower_kW x -1000 --> DB187[(DB0187<br/>Battery_charge_power W)]
    DB187 -- S7 PLC Integration<br/>Sensor Batterie_Charge_Power --> HA2[Home Assistant<br/>Automation 10 s]
    HA2 -- Modbus 1034 --> K[Kostal G1]
```

Details: [docs/Architektur.md](docs/Architektur.md).

## Ordnerstruktur

```
.
├── README.md                     Überblick
├── LICENSE
├── assets/                       Icon und Social-Preview-Bild
├── CHANGELOG.md                  Versionsverlauf
├── plc/                          SPS-Seite (TIA Portal)
│   ├── README.md                 Import, Aufruf, Hinweise
│   ├── src/
│   │   ├── FB0185_ChargeLogic_Tibber.scl   Funktionsbaustein (externe Quelle)
│   │   └── DB0089_HA_Strompreise.db        Datenbaustein für die Preise (Standardzugriff)
│   └── examples/
│       └── FB0185_Aufruf_Beispiel.scl      Beispiel für den Aufruf im OB
├── homeassistant/                Home-Assistant-Seite
│   ├── README.md                 Einrichtung und Fehlersuche
│   ├── configuration.example.yaml
│   ├── templates/strompreise.yaml          192 Preis-Sensoren (lokale Uhrzeit)
│   ├── automations/kostal_ladeleistung_schreiben.yaml   produktive Automation
│   ├── modbus/modbus.example.yaml          Modbus-Hub und Kostal-Register (IP als Platzhalter)
│   └── s7plc/s7plc_export_ladelogik.yaml   Auszug der S7-PLC-Entitäten
└── docs/
    ├── Architektur.md            Datenfluss, Array-Layout, Sommer-/Winterzeit
    └── FB0185_Bausteinbeschreibung.txt     Ausführliche Beschreibung des Bausteins
```

## Schnellstart

1. **SPS:** `plc/src/DB0089_HA_Strompreise.db` und `plc/src/FB0185_ChargeLogic_Tibber.scl` als externe Quellen importieren
   („Bausteine aus Quelle generieren“), Baustein aufrufen, `Sar_LoadProfile` remanent setzen. Siehe [plc/README.md](plc/README.md).
2. **Home Assistant:** `templates/strompreise.yaml` einbinden, S7-PLC-Integration die 192 Sensoren nach `DB89` schreiben lassen,
   Automation für Register 1034 anlegen. Siehe [homeassistant/README.md](homeassistant/README.md).

## Hinweise

- Der Baustein wurde mit KI-Unterstützung (Claude) erstellt und im Betrieb beobachtet. Vor dem Dauerbetrieb im Test prüfen.
- Dieses Repository enthält keine Zugangsdaten. IP-Adressen sind in den Beispielen als Platzhalter angegeben.

## Lizenz

[MIT](LICENSE) – Nutzung auf eigene Verantwortung, ohne Gewährleistung. Die Steuerung greift in eine Batterie- und Netzanlage ein.
