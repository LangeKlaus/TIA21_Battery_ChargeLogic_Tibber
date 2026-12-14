# Architektur

## Datenfluss

```mermaid
flowchart TB
    subgraph HA[Home Assistant]
        EPEX[EPEX Spot<br/>sensor.epex_spot_data_market_price]
        TPL[templates/strompreise.yaml<br/>epex_price_0 .. 191]
        SYNC[S7 PLC Integration<br/>entity_sync -> DB89,R0 .. R764]
        AUTO[Automation alle 10 s<br/>modbus.write_register 1034]
    end
    subgraph SPS[S7-1511 PN]
        DB89[(DB0089 Preis 0..191)]
        FB[FB0185 ChargeLogic_Tibber]
        DB187[(DB0187 Battery_charge_power)]
        OUT[Sensor Batterie_Charge_Power, Battery_charge_aktiv<br/>laut Export DB81,R70 und DB81,X74.0]
    end
    K[Kostal G1<br/>Slave 71, Register 1034]
    EPEX --> TPL --> SYNC --> DB89 --> FB
    FB --> DB187
    DB187 --> OUT --> AUTO --> K
```

Die Zuordnung von `DB0187.Battery_charge_power` zu den in Home Assistant gelesenen Adressen (`DB81,R70` und `DB81,X74.0`)
ist projektspezifisch (Kopie in der SPS) und hier nicht abgebildet. Im Export steht außerdem die Text-Entität
„Tect PLC Ladelogik Tibber“ (`DB88,S0.80`), vermutlich der Statustext `Os_ReasonStop`.

## Layout des Preis-Arrays

| Index | Bedeutung |
|---|---|
| 0 … 95 | heute, Viertelstunde `n` beginnt um `n · 15 min` (lokale Uhrzeit) |
| 96 … 191 | morgen, gleiche Zählung |

- Adresse im DB: `Preis[n]` = `DB89,R(4·n)` (Real = 4 Byte).
- Die Zuordnung erfolgt **nach lokaler Uhrzeit** (Wall-Clock), damit sie zur SPS-Uhr passt (`Slot = Stunde · 4 + Minute / 15`).
- **Sommer-/Winterzeit:** Am Umstelltag hat der Tag 92 bzw. 100 Viertelstunden. Die Template-Sensoren suchen den Preis nach
  Startzeit, nicht nach Listenposition. Die doppelte Stunde im Herbst (zweite 02:00–03:00) hat keinen eigenen Slot.
- Fehlt ein Preis (z. B. Morgenpreise noch nicht geliefert), liefert der Sensor `0`.

## Erkennung der Preise für morgen

Tibber liefert die Preise für morgen etwa ab 13:00. Davor steht in `Preis[96..191]` ein alter Stand. Der Baustein wertet die
Morgen-Hälfte nur aus, wenn

1. sie sich von heute unterscheidet,
2. kein Wert exakt `0.0` ist (Home Assistant schreibt Wert für Wert),
3. der aktuelle Slot mindestens `Ii_TomorrowEarliestSlot` ist (Standard 52 = 13:00) und
4. sich die Hälfte gegenüber dem vor 13:00 bzw. beim Tageswechsel gemerkten Stand geändert hat.

Bis dahin arbeitet der Baustein mit den 96 Slots von heute (`Oi_ValidSlots = 96`, `Ox_TomorrowOk = FALSE`).

## Ansteuerung des Kostal

- Register 1034, Float32, Funktionscode 16, Slave 71, **negativ = Laden**, DC-Seite, Low-Word zuerst.
- Die SPS bildet Watt: `Or_ChargePower_kW * 1000.0 * -1.0`.
- Home Assistant schreibt alle 10 s, solange `Battery_charge_aktiv` an ist. Der Wechselrichter fällt nach einem Timeout (laut Forumsangabe etwa 60 s,
  nicht selbst gemessen) auf seine eigene Logik zurück (Sicherheitsmechanismus bei HA-/Modbus-Ausfall).
- Eine Stopp-Automation (0 W beim Abschalten) wird nicht eingesetzt: Nach Ende der Freigabe läuft der Kostal bis zum Timeout
  mit dem letzten Sollwert weiter, danach nach seiner eigenen Logik.
