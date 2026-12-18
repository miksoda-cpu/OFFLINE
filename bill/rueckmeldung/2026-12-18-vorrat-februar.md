# Rückmeldung: Vorrat unter 45 Tagen, Vorschlag Tagespaket Februar 2027

**Von:** Code · **Datum:** 2026-12-18 · **Auftrag:** keiner (Festlegung 01.10., Punkt 4) · **Commit:** siehe Branch `vorrat-2026-12-18`

## Ergebnis
- `bill/todo/` leer. `node werkzeug/vorrat-stand.mjs`: Katalog hat `tage-2026-10` bis `tage-2027-01`, Vorrat reicht bis 31.01.2027, **44 Tage** ab heute, damit unter 45.
- Spätester Termin für `tage-2027-02` im Katalog: 01.01.2027, noch 14 Tage.
- Keine Faltung: Freitag, Startlektüre 156 Zeilen, 2.362 Wörter (unter 300 / 2.500).

## Vorschlag für `tage-2027-02`
Februar 2027 beginnt an einem Montag, also genau vier Wochen mit je einem Werk (je Werk ab Montag, `bauen.mjs`). Alle gemeinfrei, auf Wikisource, noch nicht in Oktober bis Jänner verwendet. Wörter sind grobe Schätzungen; `bauen.mjs` bricht ab, wenn ein Tag über 3.700 Wörter hat (Lesemenge ab Februar, Festlegung 04.10.).

| Woche ab | Werk | Autor (†) | geschätzt | Bemerkung |
|---|---|---|---|---|
| 01.02. | Bergkristall | Adalbert Stifter (1868) | ~20.000 | Winter, Schnee, Kinder im Gebirge |
| 08.02. | Der arme Spielmann | Franz Grillparzer (1872) | ~14.000 | Wien, Brigittenauer Kirchtag |
| 15.02. | Das Fräulein von Scuderi | E. T. A. Hoffmann (1822) | ~24.000 | knapp an der Tagesgrenze, sonst in zwei Dateien |
| 22.02. | Romeo und Julia auf dem Dorfe | Gottfried Keller (1890) | ~24.000 | knapp an der Tagesgrenze |

Ersatz, falls eines zu lang ist: Kleist „Die Marquise von O…“ (~12.000), C. F. Meyer „Der Schuß von der Kanzel“ (~13.000).

**Rätsel:** `raetsel-02.json`, 28 eigene Rätsel der Redaktion ab `r-163` (Jänner endet bei `r-162`), Arten `zahlen`, `wort`, `logik`, Stufen `einfach` und `mittel`, keine Wiederholung aus Oktober bis Jänner. Die Rätseltexte schreibt die Redaktion bzw. Bill, nicht der Nachtlauf.

**Bau:** Werke mit `werkzeug/wikisource-holen.mjs` nach `pakete/tage/quelle/romane-02/`, Einträge in `bauen.mjs`, Bau und Tests auf eigenem Branch. Der Katalog-Lauf danach braucht Miks Freigabe.

## Nicht gemacht
- Kein Paket gebaut, keine Werke geholt, kein Katalog-Lauf: ohne Auftrag nur der Vorschlag (Festlegung 01.10.).
- Keine Windows-Probe, keine Bilder: App nicht berührt.

## Geprüft
- `node werkzeug/vorrat-stand.mjs` (Ausgabe oben). Tests auf dem Branch: siehe CI-Lauf in `bill/STATUS.md`.

## Fragen an Bill
- Auftrag für `tage-2027-02` mit dieser Werkliste (oder anderer) und den 28 Rätseln, damit der Katalog-Lauf vor dem 01.01.2027 möglich ist?
