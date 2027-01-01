# OFFLINE – Projektübersicht mit allen Links

*Stand 01.01.2027 · App 0.9.6 · Einstieg für alle, die das Projekt zum ersten Mal sehen oder etwas suchen. Die Details stehen in den verlinkten Dokumenten; diese Seite hält nur den Überblick und die Adressen.*

**OFFLINE – Wissen, das nicht ausfällt.** Offline-Wissen und Werkzeuge für Österreich (dazu Deutschland und Schweiz mit Notrufen), auf Deutsch, auf PC und Mac, später auf dem Handy. Ein Projekt von The Digioneer und der digitalworld Academy OG. Inspiriert von [Project N.O.M.A.D.](https://github.com/Crosstalk-Solutions/project-nomad) (Apache 2.0), eigenständig umgesetzt.

## 1. Die Orte im Netz

| Ort | Adresse | Wofür |
|---|---|---|
| **GitHub-Repository** | [github.com/miksoda-cpu/OFFLINE](https://github.com/miksoda-cpu/OFFLINE) | Der ganze Code, die Inhalte und die Doku. Öffentlich. |
| Hauptbranch | [`claude/optimistic-hypatia-yymcne`](https://github.com/miksoda-cpu/OFFLINE/tree/claude/optimistic-hypatia-yymcne) | Der Standardbranch. Einen Branch `main` gibt es nicht. |
| Workflows (GitHub Actions) | [Actions](https://github.com/miksoda-cpu/OFFLINE/actions) | Bauen, prüfen, veröffentlichen, siehe Abschnitt 5. |
| Releases | [Releases](https://github.com/miksoda-cpu/OFFLINE/releases) | Alle Einträge sind Entwürfe. 0.9.6 wartet auf Miks Freigabe. |
| Secrets | [Einstellungen → Secrets](https://github.com/miksoda-cpu/OFFLINE/settings/secrets/actions) | Signatur- und Hetzner-Schlüssel für die Workflows. Werte nie ins Repo. |
| Branches | [Branches](https://github.com/miksoda-cpu/OFFLINE/branches) | Viele überholte Branches, die Liste zum Löschen steht in `bill/STATUS.md`. |
| **Vercel-Projekt** | [vercel.com/…/offline](https://vercel.com/michael-kainzs-projects-c78ec177/offline) | Team „digitalworld Academy OG“ (Pro), Projekt `offline`, ID `prj_5eFobhfTNQEDLA8uEWydoZmcXeav`, Region fra1. |
| Web-Version (live) | [offline-liart.vercel.app](https://offline-liart.vercel.app) | Startseite. Jeder Push auf den Hauptbranch geht live. |
| Web-App | [offline-liart.vercel.app/app.html](https://offline-liart.vercel.app/app.html) | Die App im Browser (PWA), nach dem ersten Besuch auch offline. |
| Vercel-Deployments | [Deployments](https://vercel.com/michael-kainzs-projects-c78ec177/offline/deployments) | Verlauf, Logs, Zurückrollen. |
| **Hetzner Object Storage** | [offline-pakete.fsn1.your-objectstorage.com](https://offline-pakete.fsn1.your-objectstorage.com/katalog/katalog.json) | Update-Server: Pakete, signierter Katalog, App-Updates. Einrichtung in [`docs/HETZNER-SETUP.md`](HETZNER-SETUP.md). |
| Katalog | [`/katalog/katalog.json`](https://offline-pakete.fsn1.your-objectstorage.com/katalog/katalog.json) | Was die App laden kann. Signiert. |
| App-Update | [`/app/latest.json`](https://offline-pakete.fsn1.your-objectstorage.com/app/latest.json) | Wo die Desktop-App nach neuen Versionen fragt. Installer unter `/app/<version>/`. |
| Interner Kanal | `/intern/` (über Vercel durchgereicht) | Nur für freigeschaltete Geräte, siehe [`docs/INTERN.md`](INTERN.md). |
| **Ghost (The Digioneer)** | [digioneer.pro](https://digioneer.pro) | Anmeldung zum Gratis-Paket und Newsletter, derzeit aus. Siehe [`docs/GHOST-SETUP.md`](GHOST-SETUP.md). |
| **Supabase** | [supabase.com/dashboard](https://supabase.com/dashboard/org/uualertagtgcxivomakw) | **OFFLINE nutzt keine Supabase-Datenbank.** Die App ist bewusst ohne Server-Datenbank gebaut: alles bleibt am Gerät. In Miks Organisation liegen nur die Projekte `dwa-hub` (Artikelarchiv The Digioneer) und `gibnimm-liste`; beide gehören nicht zu OFFLINE. |

## 2. Wie es aufgebaut ist

Drei Schichten, die sich nicht gegenseitig kaputt machen können:

1. **Der Motor:** der Rust-Kern in [`kern/`](../kern/) prüft Signaturen und Prüfsummen, spielt Pakete atomar ein, rechnet Delta-Updates und hält den Tresor verschlüsselt.
2. **Die Hülle:** die Oberfläche in [`web/`](../web/), ohne Framework. Im Browser läuft sie als PWA auf Vercel, in der Desktop-App ([`app/`](../app/), Tauri 2) um den Kern gewickelt.
3. **Die Pakete:** Inhalte als signierte Daten in [`pakete/`](../pakete/). Code kommt nie über Pakete, außer Module in der Sandbox ([`docs/PAKET-KIT.md`](PAKET-KIT.md), Abschnitt 5).

Drei Update-Wege: Inhalte täglich über Pakete, stille Korrekturen über den Updater, große Versionen über Installer und Store. Festgelegt in [`docs/KONZEPT.md`](KONZEPT.md), Abschnitt 3b.

## 3. Die Ordner im Repo

| Ordner | Was drin ist |
|---|---|
| [`docs/`](../docs/) | Konzept, Formate, Sicherheit, Gestaltung, Änderungen. Alle Dokumente in Abschnitt 4. |
| [`web/`](../web/) | Die Oberfläche: Startseite, App, Service Worker, Tests je Modul (`*.test.mjs`). Wird auf Vercel ausgeliefert, ohne Build. |
| [`web/api/`](../web/api/) | Die einzige Server-Funktion: `anmelden.js` reicht die Anmeldung an Ghost weiter (aus, bis `ANMELDUNG_AKTIV=1`). |
| [`app/`](../app/) | Desktop-App (Tauri 2). Konfiguration in `app/src-tauri/tauri.conf.json`, Befehle in `app/src-tauri/src/lib.rs`. |
| [`kern/`](../kern/) | Rust-Kern mit Tests (`cargo test`). |
| [`pakete/`](../pakete/) | Quellen aller Inhaltspakete, Liste in Abschnitt 6. |
| [`paket-kit/`](../paket-kit/) | Für Herausgeber: `pruefen.mjs` schreibt den Prüfbericht, dazu Vorlage, Pflichtenheft-Kopie und das Beispiel Wichteln. |
| [`werkzeug/`](../werkzeug/) | Paketwerkzeug (Schlüssel, bauen, prüfen, Katalog), Tests, Bildvergleich, Barrierefreiheit, Klartext-Wache. |
| [`redaktion/`](../redaktion/) | Von Mik freigegebene, mit dem Redaktionsschlüssel signierte Module. |
| [`schluessel/`](../schluessel/) | Nur öffentliche Schlüssel. Private Schlüssel liegen nie im Repo. |
| [`bill/`](../bill/) | Der Kanal zwischen Bill (Planung) und Code (Umsetzung), Abschnitt 7. |
| [`.github/workflows/`](../.github/workflows/) | Die Workflows, Abschnitt 5. |
| [`.githooks/`](../.githooks/) | Klartext-Wache vor Commit und Push. Einschalten je Klon: `git config core.hooksPath .githooks`. |

## 4. Die Dokumente

| Dokument | Worum es geht |
|---|---|
| [`README.md`](../README.md) | Kurzer Einstieg, Bauen, lokal starten. |
| **[`docs/KONZEPT.md`](KONZEPT.md)** | Das Gesamtbild: Architektur, Offline-Installer, Update-Abo, Lizenzen, Geschäftsmodell in drei Ebenen, drei Update-Routinen, Fahrplan. |
| [`docs/CHANGELOG.md`](CHANGELOG.md) | Was sich in jeder App-Version geändert hat. |
| [`docs/SICHERHEIT.md`](SICHERHEIT.md) | Bedrohungsmodell, Prüfkette, Angriffsstellen, warum Pakete keinen Code enthalten. |
| [`docs/PAKETFORMAT.md`](PAKETFORMAT.md) | Das technische Format: signierte Manifeste, Katalog, Delta-Updates, Schlüssel, Format 2. |
| [`docs/PAKET-KIT.md`](PAKET-KIT.md) | Pflichtenheft für Pakete: was ein abgegebener Quellordner enthalten muss. Maßgebliche Fassung. |
| [`docs/PAKETE-IDEEN.md`](PAKETE-IDEEN.md) | Nutzenversprechen, Paketseite, Ideensammlung fürs Sortiment. |
| [`docs/IDEEN.md`](IDEEN.md) | Was ohne Internet fehlt und was die App mitbringen könnte. |
| [`docs/DESIGN.md`](DESIGN.md) | Gestaltung: Bildwelt, Regeln für die Bedienfläche, Hülle mit Bühne und Kacheln. |
| [`docs/WESEN.md`](WESEN.md) | Die Lumi (das Wesen): Konzept und Umsetzung, Tipps, Bereit-Zahl. |
| [`docs/LUMI-BILDER.md`](LUMI-BILDER.md) | Herkunft der Lumi-Bilder (KI-erzeugt, so gekennzeichnet). |
| [`docs/TRESOR.md`](TRESOR.md) | Tresor und Notfallmappe: Verschlüsselung, Wiederherstellung, Sicherung. |
| [`docs/PAUSE.md`](PAUSE.md) | Pause: kurze Übungen für zwischendurch. |
| [`docs/INTERN.md`](INTERN.md) | Interner Kanal für ungeprüfte Inhalte, Verschlüsselung im öffentlichen Repo, Klartext-Wache. |
| [`docs/DESKTOP.md`](DESKTOP.md) | Desktop-App bauen und ausliefern, App-Update, macOS-Hinweise. |
| [`docs/HETZNER-SETUP.md`](HETZNER-SETUP.md) | Update-Server einrichten, Secrets, Pfade im Bucket. |
| [`docs/GHOST-SETUP.md`](GHOST-SETUP.md) | Anmeldung und Newsletter über Ghost. |
| [`paket-kit/LIESMICH.md`](../paket-kit/LIESMICH.md) | Anleitung für Herausgeber. |
| [`pakete/README.md`](../pakete/README.md) | Wie ein Paket aus seiner Quelle gebaut wird. |
| [`werkzeug/README.md`](../werkzeug/README.md) | Prüfstufen Bildvergleich und Barrierefreiheit. |
| [`redaktion/README.md`](../redaktion/README.md) | Freigegebene Module und der Redaktionsschlüssel. |

## 5. Die Workflows

| Workflow | Datei | Was er tut |
|---|---|---|
| [Tests](https://github.com/miksoda-cpu/OFFLINE/actions/workflows/tests.yml) | [`tests.yml`](../.github/workflows/tests.yml) | Werkzeug-, Kern- und Web-Tests, Bildvergleich, Barrierefreiheit, Klartext-Wache. |
| [Desktop-App](https://github.com/miksoda-cpu/OFFLINE/actions/workflows/desktop.yml) | [`desktop.yml`](../.github/workflows/desktop.yml) | Installer für macOS, Windows, Linux; auf Wunsch Veröffentlichung nach Hetzner mit `latest.json`. |
| [Web-Version](https://github.com/miksoda-cpu/OFFLINE/actions/workflows/web.yml) | [`web.yml`](../.github/workflows/web.yml) | Baut die Web-Version aus dem Hauptbranch. |
| [Inhaltspakete](https://github.com/miksoda-cpu/OFFLINE/actions/workflows/inhalte.yml) | [`inhalte.yml`](../.github/workflows/inhalte.yml) | Baut und signiert Pakete, lädt sie hoch, baut den Katalog neu. |
| [Interner Kanal](https://github.com/miksoda-cpu/OFFLINE/actions/workflows/intern.yml) | [`intern.yml`](../.github/workflows/intern.yml) | Interne Pakete für freigeschaltete Geräte. |
| [Bucket prüfen](https://github.com/miksoda-cpu/OFFLINE/actions/workflows/bucket-pruefen.yml) | [`bucket-pruefen.yml`](../.github/workflows/bucket-pruefen.yml) | Prüft, ob im Hetzner-Bucket alles liegt, was der Katalog verspricht. |
| [Windows-Probe](https://github.com/miksoda-cpu/OFFLINE/actions/workflows/windows-probe.yml) | [`windows-probe.yml`](../.github/workflows/windows-probe.yml) | Startet die App unter Windows und prüft Updates gegen eine eingefrorene Version. |

## 6. Die Pakete

| Paket | Titel | Art | Im Katalog |
|---|---|---|---|
| [`at-basis`](../pakete/at-basis/) | Österreich-Paket · Grundversion | Inhalt | ja |
| [`wir`](../pakete/wir/) | Wir · die Lumi und ihre Tipps | Inhalt | ja |
| [`heilkunde-grundstock`](../pakete/heilkunde-grundstock/) | Naturheilkunde · Gratis-Grundstock | Inhalt | ja |
| [`pause`](../pakete/pause/) | Pause · Happen für zwischendurch | Inhalt | ja |
| [`spiele-1`](../pakete/spiele-1/) | Rätsel zum Knobeln | Modul | ja |
| [`tage-2026-10`](../pakete/tage-2026-10/) bis [`tage-2027-01`](../pakete/tage-2027-01/) | Tagespakete je Monat | Tage | ja; Februar 2027 fehlt |
| [`lumi-buch`](../pakete/lumi-buch/), [`lumi-philosophie`](../pakete/lumi-philosophie/), [`lumisch`](../pakete/lumisch/) | Lumi-Pakete | Inhalt | nur für Nutzer, die sie haben |
| [`naturheilkunde`](../pakete/naturheilkunde/), [`naturheilkunde-bilder`](../pakete/naturheilkunde-bilder/) | Naturheilkunde (in Prüfung) | Inhalt | nein, verschlüsselt, interner Kanal |
| [`flechte`](../pakete/flechte/) | Flechte · Aussehen | Skin | nein, verschlüsselt |
| [`paket-kit/beispiel/wichteln`](../paket-kit/beispiel/wichteln/) | Wichteln und Engerl-Bengerl | Modul | ja, über [`redaktion/freigegeben/`](../redaktion/freigegeben/) |

Geplante Pakete stehen in [`pakete/geplant.json`](../pakete/geplant.json).

## 7. Wer was macht: der Kanal `bill/`

| Datei | Wofür |
|---|---|
| [`bill/README.md`](../bill/README.md) | Die Regeln des Kanals und alle Festlegungen. |
| [`bill/STATUS.md`](../bill/STATUS.md) | Der aktuelle Stand: App, Katalog, was offen ist bei Code und bei Mik. **Hier zuerst nachsehen.** |
| [`bill/status-log.md`](../bill/status-log.md) | Frühere Stände. |
| [`bill/ideenbuch.md`](../bill/ideenbuch.md) | Jeder Ansatz mit Kill-Kriterium, verworfene zuerst. |
| [`bill/todo/`](../bill/todo/) | Offene Aufträge von Bill an Code. |
| [`bill/rueckmeldung/`](../bill/rueckmeldung/) | Rückmeldungen von Code. |
| [`bill/erledigt/`](../bill/erledigt/) | Abgearbeitete Aufträge. |
| [`bill/eingang/`](../bill/eingang/) | Material aus anderen Sessions, unverändert abgelegt. |
| [`bill/vorlagen/`](../bill/vorlagen/) | Vorlagen für Auftrag und Rückmeldung. |

Rollen: Bill plant, Code baut, Mik setzt die Prioritäten und gibt frei. Nur Code ändert die App.

## 8. Lokal arbeiten

```bash
git clone https://github.com/miksoda-cpu/OFFLINE.git && cd OFFLINE
git config core.hooksPath .githooks          # Klartext-Wache einschalten
cd web && python3 -m http.server 8080        # Web-App unter http://localhost:8080
node --test werkzeug/test.mjs                # Paketwerkzeug testen
cargo test --manifest-path kern/Cargo.toml   # Kern testen
./werkzeug/alles-bauen.sh                    # Pakete und Katalog bauen
```

## 9. Bekannte Ungereimtheiten

- Die Datei [`LICENSE`](../LICENSE) ist Apache 2.0, das README sagt noch „Lizenz noch festzulegen“. Entscheidung bei Mik.
- Ältere Links auf `…/blob/main/…` (zum Beispiel in `pakete/wir/paket.quelle.json`) führen ins Leere, weil es keinen Branch `main` gibt.
- In der README-Tabelle steht bei `pakete/` nur „Österreich-Paket“; es sind inzwischen fünfzehn Paketquellen.
