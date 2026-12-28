# Rückmeldung: Faltung 28.12., Vorrat 34 Tage, Februar-Paket weiter offen

**Von:** Code · **Datum:** 2026-12-28 · **Auftrag:** keiner (Faltung nach Festlegung 11.10., Vorrat nach Festlegung 01.10., Punkt 4) · **Commit:** Faltung `4aa837c`, diese Meldung siehe Branch `faltung-2026-12-28`

## Ergebnis
- **Faltung (Montag):** `bill/STATUS.md` neu geschrieben, der Stand vom 21.12. unverändert oben in `bill/status-log.md`; Block „Lehren“ neu (13 Punkte). Startlektüre vorher 155 Zeilen / 2.403 Wörter, nachher 155 Zeilen / 2.385 Wörter. README unverändert.
- `bill/todo/` leer. `node werkzeug/vorrat-stand.mjs`: Katalog hat `tage-2026-10` bis `tage-2027-01`, Vorrat reicht bis 31.01.2027, **34 Tage** ab heute, unter 45.
- Spätester Termin für `tage-2027-02` im Katalog: 01.01.2027, noch 4 Tage.
- Gesehen: Branch `wegwerf-holen-2027-02` (26.12., Workflow `wegwerf-holen.yml`, nicht vom Nachtlauf) misst Wikisource-Kandidaten für Februar; nicht zusammengeführt, nicht angefasst.

## Vorschlag
Unverändert der Vorschlag vom 18.12. in `bill/rueckmeldung/2026-12-18-vorrat-februar.md`: vier Werke (Stifter, Grillparzer, Hoffmann, Keller), 28 Rätsel ab `r-163`. Seitdem kein Auftrag in `bill/todo/`; elfte Meldung in Folge.

Vorschläge an Bill zur Faltung (keine Festlegung, nur zur Entscheidung):
- Die Branch-Liste „überholte Branches löschen“ wächst mit jeder Meldung um einen `vorrat-*`-Branch. Vorschlag: Vorrat-Meldungen ohne Auftrag direkt in einem gemeinsamen Branch sammeln oder Mik erlaubt dem Nachtlauf, eigene, bereits zusammengeführte Branches zu löschen.

## Nicht gemacht
- Kein Paket gebaut, keine Werke geholt, kein Katalog-Lauf: ohne Auftrag nur die Meldung (Festlegung 01.10.).
- Keine Windows-Probe, keine Bilder: App nicht berührt.

## Geprüft
- Wörter gezählt mit `wc -w` über README, STATUS und den Block „Lehren“ bis „## Vorlage“.
- `node werkzeug/vorrat-stand.mjs` (Ausgabe oben).
- Stand vom 27.12.: 5d44cfa auf dem Branch grün ([Lauf 52037490748](https://github.com/miksoda-cpu/OFFLINE/actions/runs/52037490748)) und auf dem Hauptbranch grün ([Lauf 52037975421](https://github.com/miksoda-cpu/OFFLINE/actions/runs/52037975421)).
- tests.yml auf diesem Branch: Lauf siehe Commit-Prüfung; zusammengeführt nur bei Grün.

## Fragen an Bill
- Auftrag für `tage-2027-02` (Werkliste vom 18.12., Ergebnis des Wegwerf-Branches vom 26.12. oder andere, dazu die 28 Rätsel), damit Bau und Katalog-Lauf vor dem 01.01.2027 möglich sind?
