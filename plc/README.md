# SPS-Seite (TIA Portal V21, S7-1511)

## Dateien

| Datei | Inhalt |
|---|---|
| `src/FB0185_ChargeLogic_Tibber.scl` | Funktionsbaustein, optimierter Zugriff, externe Quelle |
| `src/DB0089_HA_Strompreise.db` | Datenbaustein mit `Preis[0..191]` und Kennwerten, **Standardzugriff** |
| `examples/FB0185_Aufruf_Beispiel.scl` | Beispielaufruf im Zyklus-OB |

## Einspielen

1. In TIA: *Externe Quellen* → Quelldateien hinzufügen (`.db` zuerst, dann `.scl`) → *Bausteine aus Quelle generieren*.
2. Baustein mit eigenem Instanz-DB aufrufen (siehe Beispiel). Die Zeile für den Kostal-Sollwert steht **nach** dem Aufruf.
3. `Sar_LoadProfile` im Instanz-DB **remanent** setzen. Das gelernte Lastprofil bleibt sonst bei Neustart und Download nicht erhalten.
4. CPU-Zeitzone auf Berlin mit Sommerzeit stellen. Der Baustein liest die Uhrzeit mit `RD_LOC_T`.
5. `Ir_HouseLoad_kW` beschalten: Hausverbrauch minus PV (nicht negativ), **ohne** die Speicherladung.

> **Nicht während eines Ladevorgangs einspielen.** Ändert sich die Schnittstelle, wird der Instanz-DB neu erzeugt
> (Statics und Remanenz gehen verloren). Danach `Oi_ProfileLearned` prüfen.

## Wichtige Entwurfsentscheidungen

- **`Iar_Prices` ist ein reiner Eingang** (kein InOut). `DB0089` hat Standardzugriff und wird von Home Assistant über
  Absolutadressen (`DB89,R…`) beschrieben, der Baustein hat optimierten Zugriff. Bei InOut kopiert TIA den Array beim Aufruf
  hinein und danach zurück; ein Schreibzugriff von Home Assistant dazwischen kann so überschrieben werden (Nullen, Altwerte).
- **Ausgänge werden nie gelesen.** Alle Berechnungen laufen auf Arbeitsvariablen (`T…`), ein einziger Schreibblock am Ende.
- **Namenskonvention:** Bereich `I`/`O`/`IO`/`S`/`T` + Typ `x`/`r`/`i`/`di`/`t`/`s`/`dtl`/`ar`/`tmr` + `_` + Name,
  z. B. `Ix_EnableAutoCharge`.
- **Gruppenkennung** steht als Präfix im Kommentar der ersten Variable jeder Gruppe (`// [Messwerte] …`), damit sie den
  TIA-Export überlebt.

Ausführliche Beschreibung: [../docs/FB0185_Bausteinbeschreibung.txt](../docs/FB0185_Bausteinbeschreibung.txt).
