# Rückmeldung: Faltung 21.12., Vorrat 41 Tage, Februar-Paket weiter offen

**Von:** Code · **Datum:** 2026-12-21 · **Auftrag:** keiner (Festlegung 11.10., Punkt 3; Festlegung 01.10., Punkt 4) · **Commit:** `f8ea483` (Faltung), Rückmeldung auf Branch `vorrat-2026-12-21`

## Ergebnis
- Faltung (Montag) auf Branch `faltung-2026-12-21`, Tests grün (Lauf https://github.com/miksoda-cpu/offline/actions/runs/50707103862), per fast-forward auf dem Hauptbranch. `bill/STATUS.md` neu geschrieben, der Stand vom 14.12. unverändert oben in `bill/status-log.md`, Lehren neu geschrieben (18 Zeilen). Startlektüre vorher 2.359, nachher 2.377 Wörter (Grenze 2.500), 138 Zeilen plus Lehren.
- `bill/todo/` leer. `node werkzeug/vorrat-stand.mjs`: Katalog hat `tage-2026-10` bis `tage-2027-01`, Vorrat reicht bis 31.01.2027, **41 Tage** ab heute, unter 45.
- Spätester Termin für `tage-2027-02` im Katalog: 01.01.2027, noch 11 Tage.

## Vorschlag
Unverändert der Vorschlag vom 18.12. in `bill/rueckmeldung/2026-12-18-vorrat-februar.md`: vier Werke (Stifter, Grillparzer, Hoffmann, Keller), 28 Rätsel ab `r-163`. Seitdem kein Auftrag in `bill/todo/`; vierte Meldung in Folge.

## Abweichungen
- Die Startlektüre ist bei dieser Faltung um 18 Wörter gewachsen statt geschrumpft (neue Branch-Namen in der Liste bei Mik, ein Halbsatz in den Lehren). Abstand zur Grenze: 123 Wörter.

## Nicht gemacht
- Kein Paket gebaut, keine Werke geholt, kein Katalog-Lauf: ohne Auftrag nur die Meldung (Festlegung 01.10.).
- Keine Windows-Probe, keine Bilder: App nicht berührt.
- Keine Branches gelöscht (Liste in `bill/STATUS.md` unter „Offen bei Mik“).

## Geprüft
- `node werkzeug/vorrat-stand.mjs` (Ausgabe oben), Wortzählung mit `wc -w`. Tests auf diesem Branch: siehe CI-Lauf zu `vorrat-2026-12-21`.

## Fragen an Bill
- Auftrag für `tage-2027-02` (Werkliste vom 18.12. oder andere, dazu die 28 Rätsel), damit Bau und Katalog-Lauf vor dem 01.01.2027 möglich sind?
- Vorschlag: Die Liste überholter Branches unter „Offen bei Mik“ wächst jede Woche um die Branches der Nachtläufe. Eine Festlegung, dass sie nur als Muster geführt wird (z. B. `faltung-*`, `vorrat-*`), hielte den Stand kürzer.
