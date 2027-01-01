# Stand

Neu geschrieben bei der Faltung am 28.12.2026 (Code, Nachtlauf). Der vorige Stand liegt unverändert in `bill/status-log.md`, Änderungen je Version in `docs/CHANGELOG.md`. Wird bei jeder Faltung von Grund auf neu geschrieben.

## Kanal
Aufträge in `bill/todo/`, Rückmeldungen in `bill/rueckmeldung/`, Erledigtes in `bill/erledigt/`; Festlegungen in `bill/README.md`. Nur Code ändert die App, Prioritäten setzt Mik. Nr. 38 bis 48 und 0.9.6 liefen über das Postfach bzw. Miks Session (Bilder unter `bill/rueckmeldung/bilder/`).

## App
- **Desktop 0.9.6:** Tag `v0.9.6` (17.11.2026, Lauf 44077549348), Desktop-App gebaut (Lauf 44077849838); GitHub-Release am 28.12. weiter Entwurf. Inhalt in `docs/CHANGELOG.md` (Nr. 45, 47, 48). Mac-App signiert und notarisiert, sobald die fünf Apple-Secrets da sind, sonst Ad-hoc.
- **Zuletzt veröffentlicht:** Desktop 0.9.5 (19.10.2026) und die Web-Version, die den Hauptbranch selbst baut. Umfang: MVP nach Festlegung 11.10. (AT voll, DE/CH mit Notrufen; zwölf Szenarien, Grundvorsorge, Vorräte mit Einkaufsliste, Radio, Sirenen, Notrufe, Akku, Bereit, Naturheilkunde, Karte online, Impressum, Spiele nur Desktop). Unter „Bald“: Wikipedia, Wikivoyage, Offline-Karte, Lumi-Update, Tresor.
- **Katalog:** at-basis 2026.10.19 (`app_min` 0.9.5), heilkunde-grundstock 2026.10.15, spiele-1 2026.10.07.1, Wichteln, Tagespakete `tage-2026-10` bis `tage-2027-01`; Lumi-Pakete nur für Nutzer, die sie haben. Die Windows-Probe prüft gegen eingefrorenes 0.8.0 / at-basis 2026.10.16.
- **Läuft:** Rust-Kern, Signatur, Delta-Updates, kiwix-serve, Store-Build ohne Updater und internen Kanal.
- **Vorrat Tagespakete:** bis 31.01.2027, am 01.01.2027 noch 30 Tage (unter 45 seit 18.12.). Frist für Februar 2027 im Katalog (01.01.2027) erreicht, Paket fehlt.
- **Prüferkette:** 56e2f6a grün auf dem Branch (Lauf 52880074780) und dem Hauptbranch (Lauf 52881030281, 31.12.). Zwischen 22. und 28.12. bekam der macOS-Job mehrmals keinen Runner; jeweils der nächste Lauf war grün (Ideenbuch 22.12. bis 26.12.). Referenzbilder `szenario-*` seit 30.11. mit dem neuen Chrome des Runners (87cee3a).

## Im Repo, nicht veröffentlicht
Skin Flechte und die internen Pakete `naturheilkunde`, `naturheilkunde-bilder` liegen nur verschlüsselt im Repo (`"freigegeben": false`, `docs/INTERN.md`). Die Klartext-Wache läuft vor Commit und Push, auch für Klartext zu verschlüsselten Dateien anderer Branches.

## Beschlossen, noch nicht gebaut
Kinder-Modus ab 6, Einstellungen in drei Schichten, „Wohin“, Mesh, Handy (Android, iOS), Schließfach. Gesamtkonzept im Projektdokument „OFFLINE-Gesamtkonzept“, nicht in `docs/`.

## Offen bei Code
- `bill/todo/` leer (01.01.2027); letzter Auftrag vom 26.10.
- Tagespaket Februar 2027: Vorschlag (vier Werke, 28 Rätsel ab `r-163`) in `bill/rueckmeldung/2026-12-18-vorrat-februar.md`, seither täglich erneut gemeldet; wartet auf Auftrag. Auf dem Branch `wegwerf-holen-2027-02` (26.12., nicht vom Nachtlauf, nicht zusammengeführt) misst ein Wegwerf-Workflow Wikisource-Kandidaten für Februar.
- Tagesrätsel auf „Spiele“ erscheint beim ersten Start erst nach dem nächsten Neuzeichnen (Befund 02.11., Vorschlag in `bill/rueckmeldung/2026-11-09-faltung.md`, kein Auftrag).
- Abnahme durch Bill für Nr. 26 und Nr. 38 bis 48 ist im Repo nicht vermerkt.
- Große Downloads: Fortschritt und Abbruch nur je 64-MB-Teil.
- `bereich`/`pflicht` in wir, lumi-buch, lumi-philosophie, pause erst mit der nächsten Ausgabe dieser Pakete; der Lumi-Tipp in `wir` nennt noch den alten Satz am Tagesende.
- Sandbox-Probe in der App unter Linux offen.
- Hilfe-Sätze: 14 passen nicht genau zum Code (vor allem „Pause ist Training für den Kopf“), wartet auf Bills Wortlaut.
- Parkmodus im Postfach (Stop-Hook) weckt die Session nicht verlässlich (Ursache offen).

## Offen bei Mik
- **Tagespaket Februar 2027:** Frist 01.01.2027 erreicht, Paket nicht im Katalog, Vorrat endet 31.01.2027; Auftrag an Code und Katalog-Lauf nur mit Miks Freigabe.
- **Release 0.9.6:** Entwurf auf GitHub veröffentlichen (nur mit Miks Freigabe); ob der Rundgang nach Festlegung 30.09. dafür gelaufen ist, ist im Repo nicht vermerkt.
- **Startreife:** D-U-N-S-Nummer für die digitalworld Academy OG, dann Apple Developer Program (danach die fünf Apple-Secrets) und Google Play als Firma, Azure Artifact Signing für Windows; Auftragsverarbeitung mit Hetzner im diwo-Konto. Liste: `bill/rueckmeldung/2026-10-07-startreife.md`.
- **Anker:** 42 MVP-Bildschirme bewerten, dazu der Bildsatz aus Nr. 21 (`bill/rueckmeldung/bilder/2026-10-anker-mvp/`); erst danach gelten die Referenzbilder als abgenommen.
- **GitHub:** überholte Branches löschen (der Nachtlauf löscht nicht): `wegwerf-nr21-*`, `bill-faltung`, `faltung-2026-*` (außer dem jüngsten), `bilder-chrome-2026-11-30`, `vorrat-2026-12-*`, `nr-0-9-6`, `rel-0-9-6`.
- Klartext-Vorfall 0759dc6 (16.10.): Datei entfernt, Historie bleibt, Entscheidung bei Mik.

## Extern wartend
Anwalt (35 Fragen, Haftung einer Notfall-App), Lizenzanfragen an Institutionen, ärztliche Prüfung der Guides.

## Gedächtnis
Wörter der Startlektüre (README, dieser Stand, Lehren; Grenze 2.500), eine Zeile je Faltung; ältere Zeilen stehen in den Einträgen vom 16.11. bis 28.12. in `bill/status-log.md`.
- 28.12.2026 · vorher 2.403 · nachher 2.385 (Nachtlauf; README unverändert; Vorrat neu gemessen, Prüferkette und Branch-Liste gekürzt, Wegwerf-Branch vom 26.12. vermerkt; Lehre zum macOS-Runner neu, doppelte „Offen“-Zeile der Lehren entfernt, steht unter „Offen bei Code“)
