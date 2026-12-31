# Ideenbuch

Jeder Ansatz mit Kill-Kriterium und Ausgang, die verworfenen zuerst. Code liest dieses Buch vor jedem Auftrag, Bill vor jedem neuen Auftrag. Ein verworfener Ansatz kommt nur zurück, wenn sich seine Voraussetzung geändert hat; dann wird die Änderung hier eingetragen.

Nur Ansätze, keine unveröffentlichten Inhalte (Regel Nr. 13, `docs/INTERN.md`). Festlegung vom 10.10.2026, siehe `bill/README.md`.

## Lehren

Wird bei jeder Faltung neu geschrieben, höchstens zwanzig Zeilen. Nur dieser Block gehört zur Startlektüre; die Einträge darunter werden gezielt aufgeschlagen, wenn ein Ansatz wiederkommt. Stand: Faltung 28.12.2026.

- Jede Arbeit auf eigenem Branch, zusammenführen erst nach grüner Prüferkette (0.2.1, Festlegung 30.09.).
- Klartext: neue Klartext-Pfade auch in `.git/info/exclude`; vor jedem Commit `git status` lesen statt `git add -A` (Nr. 37, Vorfall 0759dc6).
- Ändert ein Auftrag den Katalog oder `web.yml`, wurden die Referenzbilder im selben Schritt neu gesetzt; sonst war der Bildvergleich rot (0.9.0).
- Referenzbilder entstehen in der CI, wo geprüft wird, nicht lokal (Nr. 21). Ein neues Chrome auf dem Runner zeichnete native Kontrollkästchen anders und machte jeden Branch rot; Mik setzte die Bilder in der CI neu (30.11., 87cee3a).
- Ein Prüfer, der „zufällig“ rot wurde, zeigte einen echten Fehler in der App (Nr. 25, offenes Blatt).
- Signiertes im Repo braucht `-text` in `.gitattributes`; Update-Tests gegen den öffentlichen Katalog wackelten, ein eingefrorener Katalog nicht (Nr. 22, 25).
- Browser-Tests setzen Werte für eine neue Seite im neuen Dokument, nicht vor dem Neuladen; neue Knöpfe in festen Leisten mit negativem Rand: Höhe der Leiste vor dem Bildvergleich gemessen (Nr. 30).
- Ein Browser-Test mit fest eingetragenem Monat (`tage-2026-10`) war ab 08.11. auf jedem Branch rot; grün mit dem Monat des laufenden Tages bzw. fester Uhr (Fix 14.11.).
- Bekam der macOS-Job keinen Runner, half `rerun-failed-jobs` nicht; der Lauf zum nächsten Push war grün (22. bis 26.12.).
- Code baute nur, was im Auftragsordner oder im Postfach stand (Nr. 29); ohne Auftrag blieb es beim Vorrat-Vorschlag (18. bis 28.12.).
- Ankündigungen leben in der App (`web/bald.js`), nicht im Katalog (Nr. 24).
- Fremde Programmteile gehören in die App, nicht ins Netz; Verbindungen vor dem Store-Build gegen die Datenschutz-Angaben geprüft (0.7.2).
- Ein Auftrags-Branch, der lange liegt, verlor den fast-forward, sobald der Hauptbranch weiterlief (Nr. 48, 14.11.; Faltung 30.11. als `faltung-2026-11-30-neu`).

## Vorlage

```markdown
### JJJJ-MM-TT · Auftrag <Nr. oder Datei> · <Ansatz in wenigen Worten>
- Idee: …
- Kill-Kriterium: woran man erkennt, dass es nicht trägt
- Ausgang: übernommen | verworfen | offen, mit Grund
- Lehre: was der nächste Versuch anders macht
```

## Einträge

### 2026-12-31 · Vorrat-Meldung · macOS-Job ohne Runner, neuer Lauf über den Folge-Commit
- Idee: wie am 24., 26. und 30.12. den Folge-Commit mit dem CI-Link pushen, der einen eigenen Lauf auslöst
- Kill-Kriterium: auch der neue Lauf bekommt für macOS keinen Runner
- Ausgang: Lauf 52878079622 auf ad68c97: sechs Jobs grün, „App-Berechtigungen (macos-latest)“ ohne Runner, nach 15 Minuten ohne Schritt abgebrochen; Folge-Lauf siehe Rückmeldung 31.12.

### 2026-12-30 · Vorrat-Meldung · macOS-Job ohne Runner, neuer Lauf über den Folge-Commit
- Idee: wie am 24. und 26.12. den Folge-Commit mit dem CI-Link pushen, der einen eigenen Lauf auslöst
- Kill-Kriterium: auch der neue Lauf bekommt für macOS keinen Runner
- Ausgang: Lauf 52653949208 auf 3739052: sechs Jobs grün, „App-Berechtigungen (macos-latest)“ ohne Runner, abgebrochen ohne Schritt; Folge-Lauf siehe Rückmeldung 30.12.

### 2026-12-26 · Vorrat-Meldung · macOS-Job ohne Runner, neuer Lauf über den Folge-Commit
- Idee: wie am 24.12. den Folge-Commit mit dem CI-Link pushen, der einen eigenen Lauf auslöst
- Kill-Kriterium: auch der neue Lauf bekommt für macOS keinen Runner
- Ausgang: offen; Lauf 51876943911 auf 88d7a0d: sechs Jobs grün, „App-Berechtigungen (macos-latest)“ 01:22 bis 01:37 UTC ohne Runner, abgebrochen ohne Schritt

### 2026-12-24 · Vorrat-Meldung · macOS-Job ohne Runner, neuer Lauf über den Folge-Commit
- Idee: Statt `rerun-failed-jobs` (am 22.12. ohne Erfolg) den Folge-Commit mit dem CI-Link pushen, der einen eigenen Lauf auslöst
- Kill-Kriterium: auch der neue Lauf bekommt für macOS keinen Runner
- Ausgang: offen; Lauf 51481791729 auf 1890aa4: sechs Jobs grün, „App-Berechtigungen (macos-latest)“ 15 Minuten in der Warteschlange, abgebrochen ohne Schritt
- Lehre: noch keine

### 2026-12-22 · Vorrat-Meldung · Neustart des abgebrochenen macOS-Jobs
- Idee: „App-Berechtigungen (macos-latest)“, abgebrochen ohne einen Schritt, einmal über `rerun-failed-jobs` neu starten
- Kill-Kriterium: der Job bekommt wieder keinen Runner
- Ausgang: verworfen, auch der Neustart blieb 15 Minuten in der Warteschlange und wurde abgebrochen (Lauf 50943968493); erst der Lauf zum nächsten Push (50948865005) bekam einen Runner und war grün
- Lehre: noch keine

### 2026-11-30 · Faltung · Bildvergleich der Szenarien gegen Referenzbilder aus einem älteren Chrome
- Idee: Die Referenzbilder in `werkzeug/referenz/` entstehen in der CI mit dem Chrome, das der Runner gerade hat (`CHROME: google-chrome`), und gelten danach fest
- Kill-Kriterium: Der Bildvergleich wird rot, ohne dass sich an der App etwas geändert hat
- Ausgang: eingetreten am 30.11.: Auf dem Faltungs-Branch (nur Dateien in `bill/`) waren 36 Bilder `szenario-*` (360 und 1280, hell und dunkel) rot (Lauf 46334136339), je 74 bis 532 Pixel (unter 0,04 %). Die Abweichung liegt nur am Rand der nativen Kontrollkästchen der Checklisten (Bild `bill/rueckmeldung/bilder/2026-11-30-faltung/kontrollkaestchen-hagel-360-hell.png`); am 23.11. war derselbe App-Stand grün (Lauf 45093887742). Die Faltung wurde nicht zusammengeführt. Offen, kein Auftrag
- Lehre: Native Formularelemente hängen am Browser des Runners, nicht an der App

### 2026-11-09 · Faltung · Start der Browser-Tests wartet auf einen Monat, den die App schon abgeräumt hat
- Idee: `werkzeug/heute-neu.test.mjs` und `werkzeug/roman-spiele.test.mjs` warten beim Start fest auf `offline:paket:tage-2026-10`
- Kill-Kriterium: Die Tests werden rot, ohne dass sich an der App etwas geändert hat
- Ausgang: eingetreten ab 08.11.: `bereichVorbei` in `web/tag.js` räumt einen Monat mehr als 7 Tage nach seinem Ende ab, die Vorratskammer holt den Oktober nicht mehr. Auf dem Faltungs-Branch (nur Dateien in `bill/`) liefen vier Tests im Schritt „Lumi im MVP nur als Vorschau (Nr. 27) …“ in die Zeitüberschreitung (Lauf 42544931150): (a) Offline, (b) Leiste, (c) Tagesrätsel, Nachbesserung „gestern online“. Die Faltung wurde nicht zusammengeführt. Offen, kein Auftrag

### 2026-11-02 · Faltung · Tagesrätsel auf „Spiele“ erscheint erst nach dem nächsten Neuzeichnen
- Idee: Die Vorratskammer (`vorratAuffuellen` in `web/app.js`) holt beim ersten Start die Tagespakete und zeichnet danach nur neu, wenn „Heute“ offen ist; der Browser-Test zu Nr. 29 wartet beim Start auf `tage-2026-10`
- Kill-Kriterium: Die Tests werden rot, ohne dass sich an der App etwas geändert hat
- Ausgang: eingetreten ab 01.11.: Seit dem Monatswechsel liegt das heutige Rätsel in `tage-2026-11`. Auf dem Faltungs-Branch (nur Dateien in `bill/`) war „(c) Kein Tagesrätsel auf Heute; es steht oben auf ‚Spiele‘“ zweimal rot (Lauf 41371907142), derselbe Stand auf dem Hauptbranch einmal grün (Lauf 41372543153), lokal sechsmal grün. Eine lokale Probe, die gleich auf `#pause` startet, zeigte: Der November kommt an, das Rätsel erscheint auf „Spiele“ nicht, bis neu gezeichnet wird. Offen, kein Auftrag

### 2026-10-19 · Postfach · Parkmodus über den Stop-Hook von Claude Code
- Idee: Statt stehen zu bleiben, blockiert der Stop-Hook (`_briefkasten/postfach-hook.py stop`) jede Runde und wartet bis zu 9 Minuten im Postfach; kommt nichts, eine Zeile „Leerlauf N“
- Kill-Kriterium: Die Session steht still, während Post an sie liegt
- Ausgang: eingetreten. 19.10.: nach „Leerlauf 9“ gegen 13:55 kam keine Runde mehr; Bills Freigabe von 15:11 lag auf dem Rechner (Datei 15:11, kein Sync-Problem) und wurde erst gelesen, als Mik um 18:10 in die Session schrieb. 18.10.: nach 10:15 keine Runde mehr, Nr. 43/44 lagen bis zum nächsten Morgen. Ursache nicht belegt; Vermutung: Claude Code begrenzt, wie oft ein Stop-Hook hintereinander blockieren darf, oder die Session wurde von außen beendet. Offen
- Lehre: Der Parkmodus ist kein verlässlicher Weckruf. Eilige Freigaben zusätzlich in der Session anstoßen, bis die Ursache geklärt ist; Code meldet sich nach jedem Auftrag mit dem Stand, damit eine stille Pause auffällt

### 2026-10-16 · Auftrag Nr. 37 · Unveröffentlichter Klartext nur über die .gitignore des eigenen Branches geschützt
- Idee: Die Klartext-Datei der Akku-Karten (Nr. 36) liegt lokal neben der verschlüsselten Fassung; die Zeile im Block „Klartext-Wache“ steht nur auf dem Branch des Auftrags
- Kill-Kriterium: Auf einem anderen Branch nimmt `git add -A` die Datei mit, und die Wache sieht sie nicht, weil dort die Zeile fehlt
- Ausgang: verworfen, eingetreten mit `0759dc6` (Nr. 37), auf dem Hauptbranch und öffentlich; entfernt mit `827d76e`, die Historie bleibt (Entscheidung bei Mik)
- Lehre: Neue Klartext-Pfade sofort auch in `.git/info/exclude` eintragen (gilt für alle Branches) und die `.gitignore`-Zeile zuerst auf den Hauptbranch bringen. Vor jedem Commit `git status` lesen statt blind `git add -A`. Seit 16.10. schützt die Wache den Klartext zu jeder verschlüsselten Datei auch dann, wenn diese nur auf einem noch nicht zusammengeführten Branch oder nur auf der Platte liegt (Test mit genau diesem Fall)

### 2026-10-15 · Release 0.9.0 · Referenzbilder erst nach dem Katalog- oder Web-Lauf neu setzen
- Idee: Ein Auftrag, der den Katalog oder `web.yml` ändert, wird zusammengeführt und veröffentlicht; die Referenzbilder bleiben, wie sie sind
- Kill-Kriterium: Der Bildvergleich ist auf dem Hauptbranch rot, obwohl jede Änderung gewollt ist
- Ausgang: verworfen, eingetreten mit 0.9.0: Nach `web.yml` lud die Web-Version die Naturheilkunde von selbst, 16 Bilder wichen ab
- Lehre: Ändert ein Auftrag den Katalog oder `web.yml`, werden die Referenzbilder im selben Schritt neu gesetzt

### 2026-10-15 · Auftrag Nr. 29 · Ergänzte Fassung außerhalb des Auftragsordners
- Idee: Bill legt eine ergänzte Fassung eines Auftrags an einen anderen Ort als „OFFLINE - Home/auftraege/“
- Kill-Kriterium: Code baut eine ältere Fassung, weil die neue nie ankam
- Ausgang: verworfen, eingetreten bei Nr. 29: Schritte 4 und 5 der Seite „Haben andere auch kein Netz?“ fehlten bis zur Nachbesserung
- Lehre: Code baut nur, was im Auftragsordner oder im Postfach steht. Bill legt Ergänzungen immer dort ab

### 2026-10-15 · Auftrag Nr. 30 · Gerätespeicher setzen und sofort neu laden (Browser-Test)
- Idee: Ein Test schreibt einen Wert in den Gerätespeicher der alten Seite und lädt gleich danach neu
- Kill-Kriterium: Der Wert kommt in der neuen Seite nicht an, der Test wackelt in der CI
- Ausgang: verworfen, eingetreten in Lauf 38782989487 (vorher zweimal grün)
- Lehre: Werte für die neue Seite setzt der Test im neuen Dokument selbst, bevor die App startet (`Page.addScriptToEvaluateOnNewDocument` mit Bedingung auf die Adresse)

### 2026-10-15 · Auftrag Nr. 30 · Neuer Knopf in der Kopfzeile in voller Tippgröße
- Idee: Die Lupe als 44-px-Knopf in die Kopfzeile setzen
- Kill-Kriterium: Die Kopfzeile wird höher und alle Seiten verrutschen im Bildvergleich
- Ausgang: verworfen, die Kopfzeile wurde bei 360 px 57 px höher; jetzt sitzt der Knopf mit negativem Rand, die Tippfläche bleibt 44 px
- Lehre: Neue Knöpfe in festen Leisten mit negativem Rand einsetzen und vor dem Bildvergleich die Höhe der Leiste messen

### 2026-10-14 · Auftrag Nr. 24 · Lumi nur angekündigt, nicht ladbar (Mik)
- Idee: Für den Start im App Store steht die Lumi nur als „Das Lumi-Update“ unter „Bald“; die Lumi-Pakete werden weder per Knopf noch still geladen, wer sie hat, behält sie
- Kill-Kriterium: Eine Seite der App setzt ein Lumi-Paket voraus und zeigt ohne es einen Fehler oder eine leere Seite
- Ausgang: übernommen für die Pakete (Rundgang: Lumi, Buch, Gedanken ohne Paket gehen auf, ohne Fehler). Offen: Miks Ziel geht weiter, die Grundversion soll die Lumi nur anteasern (Figur, Lumi-Seite, Lumi-Tipps). Umgesetzt mit Nr. 27 (Mik, 14.10.): ohne Namen keine Figur, Seite, Einladung, Tipps
- Lehre: Ankündigungen leben in der App (`web/bald.js`), nicht im Katalog; so gilt es sofort, ohne neu signierten Katalog, und alte Apps bleiben unberührt

### 2026-10-14 · Auftrag Nr. 23 · Vorschau lesbar durch festen Ausschnitt
- Idee: Im Vorschau-Fenster statt des ganzen Bildschirmfotos nur einen Ausschnitt in Lesegröße zeigen
- Kill-Kriterium: Ein Ausschnitt verliert bei einem der vorhandenen Bildformate den Teil, um den es geht
- Ausgang: verworfen vor dem Bauen. Die Vorschauen sind hoch (Pause 450 × 1000, Wichteln 390 × 780) und breit (Spielpaket, Lumisch 800 × 600); ein fester Ausschnitt hätte je nach Format oben, unten oder seitlich abgeschnitten. Übernommen: Antippen zeigt das Bild in voller Größe zum Verschieben
- Lehre: Eine Lösung für „zu klein“ lässt den Menschen wählen, welchen Teil er lesen will

### 2026-10-14 · Auftrag Nr. 23 · Großes Vorschaubild im zentrierenden Rahmen
- Idee: In voller Größe bleibt das Bild im vorhandenen Rahmen (`display: grid; place-items: center`), nur mit `display: block` und `overflow: auto` darüber
- Kill-Kriterium: Ein Teil des Bildes ist nicht erreichbar
- Ausgang: verworfen nach der ersten lokalen Aufnahme. Chromium zentriert mit `place-items` auch im Block-Layout; das breite Bild ragte links 65 px aus dem Rahmen, dorthin lässt sich nicht scrollen. Übernommen: `place-items: normal` im großen Zustand, der Test in `web/anker.test.mjs` hält es fest
- Lehre: Eine Aufnahme des neuen Zustands vor dem Push fand den Fehler, den die Textprüfung übersah

### 2026-10-13 · Auftrag Nr. 25 · Eingefrorener Katalog für die alte App im Update-Test
- Idee: 0.1.8 läuft gegen einen festen, schon veröffentlichten signierten Stand (Web-Katalog 08.10. 03:39 UTC mit at-basis und wir), lokal ausgeliefert; die Pakete werden wie vom Stick eingespielt, weil die Adresse im Katalog die alten Ausgaben nicht mehr liefert
- Kill-Kriterium: Der Kern von 0.1.8 lehnt den Stand ab (Signatur, Schlüssel) oder ein bisheriger Vergleich muss dafür fallen
- Ausgang: übernommen. Erster Lauf rot, weil der Windows-Checkout CRLF setzte; `.gitattributes` behebt das. Danach grün in allen Fällen
- Lehre: Was signiert im Repo liegt, braucht `-text` in `.gitattributes`, sonst stimmt die Signatur nur auf dem Mac

### 2026-10-13 · Auftrag Nr. 25 · Offenes Blatt schließt sich beim Neuzeichnen aus dem Hintergrund
- Idee: In der App lässt ein Neuzeichnen, das nicht vom Menschen kommt (Abo-Stand aus dem Kern, Pakete im Hintergrund), ein offenes Blatt stehen
- Kill-Kriterium: Das Blatt zeigt danach veraltete Angaben
- Ausgang: offen, Befund aus der Windows-Probe (Läufe 38384951349, 38388627760). Die Probe wartet bis dahin, bis die Seite ruhig ist; die App ist nicht geändert (Nr. 25 verbietet es)
- Lehre: Ein Prüfer, der „zufällig“ rot wird, zeigt oft einen echten Fehler in der App

### 2026-10-13 · Auftrag Nr. 21 · Referenzbilder lokal aufnehmen
- Idee: Die Referenzbilder des Bildvergleichs im Arbeitsrechner aufnehmen (Chromium 141) und ins Repo legen
- Kill-Kriterium: Die Aufnahme in der CI weicht ohne Änderung an der App ab
- Ausgang: verworfen vor dem ersten Push. Die Web-App nutzt Systemschriften; lokal war die Tageskarte bei 360 px 44 px zu breit, in der CI (Chrome 154, Ubuntu) nicht. Übernommen: Referenz aus dem Artefakt eines CI-Laufs ohne Referenz; der zweite Lauf auf einem anderen Runner wich um kein Pixel ab
- Lehre: Bilder, die als Prüfer dienen, entstehen dort, wo geprüft wird

### 2026-10-13 · Auftrag Nr. 21 · Wegwerf-Branches nach der Gegenprobe löschen
- Idee: Die Branches der Gegenproben nach dem Lauf per `git push --delete` entfernen
- Kill-Kriterium: Der Push wird abgelehnt
- Ausgang: gescheitert, HTTP 403 aus der Umgebung des Nachtlaufs; die Branches bleiben auf GitHub

### 2026-10-12 · Auftrag Nr. 22 · Update-Test der Windows-Probe gegen den öffentlichen Katalog
- Idee: Die Windows-Probe installiert die alte App 0.1.8, lässt sie das Österreich-Paket aus dem öffentlichen Katalog laden und vergleicht danach mit der neuen App
- Kill-Kriterium: Die alte App kann das Paket aus dem öffentlichen Katalog nicht mehr laden
- Ausgang: verworfen am 13.10.2026, eingetreten seit dem Katalog vom 08.10.2026 15:29 UTC (at-basis mit `app_min` 0.8.0); Lauf 38187853812 rot in den Fällen A und B. Ersetzt durch den eingefrorenen Katalog (Nr. 25)
- Lehre: Der Update-Test hängt an einem Katalog, der sich ohne Änderung im Repo ändert

### 2026-10-08 · Auftrag Nr. 19 · Fortschritt bei großen Downloads je 64-MB-Teil
- Idee: Fortschritt und Abbruch je 64-MB-Teil eines Pakets
- Kill-Kriterium: Der Balken steht bei langsamer Leitung länger still, als ein Mensch ohne Sorge wartet
- Ausgang: offen, gefunden bei Startreife Teil 1, Vorschlag für 0.7.3
- Lehre: noch keine

### 2026-10-08 · Release 0.7.2 · Kartenprogramm (Leaflet) von cdnjs laden
- Idee: Leaflet bei jedem Start der Online-Karte von cdnjs (Cloudflare) holen
- Kill-Kriterium: jede Verbindung, die nicht Paket-Speicher oder Kartenkacheln ist
- Ausgang: verworfen, Leaflet liegt seit 0.7.2 in der App
- Lehre: Fremde Programmteile gehören in die App, nicht ins Netz. Vor jedem Store-Build die Verbindungen gegen die Datenschutz-Angaben prüfen

### 2026-09-30 · Release 0.2.1 · Direkt auf den Hauptbranch pushen
- Idee: Änderungen direkt auf `claude/optimistic-hypatia-yymcne` pushen
- Kill-Kriterium: etwas Ungeprüftes wird ausgeliefert
- Ausgang: verworfen, Vercel lieferte jeden Push sofort aus, und Pushes aus einem Workflow lösten keine Tests aus
- Lehre: eigener Branch je Auftrag, zusammenführen erst nach grüner Prüferkette (Festlegung 30.09.2026)
