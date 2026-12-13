# Kontoeröffnung – Lernpfad für Bankkaufleute (BBZ Schleswig)

Interaktive Lernwebsite für Auszubildende zur Bankkauffrau / zum Bankkaufmann (Fach Bankwirtschaft).
Reines HTML, CSS und JavaScript – ohne Server, ohne Anmeldung, ohne personenbezogene Daten.
Der Lernfortschritt wird nur im Browser des jeweiligen Geräts gespeichert (localStorage) und kann auf der Startseite zurückgesetzt werden.

**Adresse nach Veröffentlichung:** https://sh060281.github.io/Test-/

## Lernpfade in diesem Repository

| Lernpfad | Adresse | Ordner |
|---|---|---|
| Kontoeröffnung Schritt für Schritt | https://sh060281.github.io/Test-/ | Hauptordner |
| Basiskonto und P-Konto | https://sh060281.github.io/Test-/basiskonto-p-konto/ | `basiskonto-p-konto/` (eigene `js/inhalte.js`, eigener `qr-code.png`, eigene `PRUEFLISTE-LEHRKRAFT.md`, Word-Fassung mit Lösungen in `word/`; nutzt `css/style.css` und `bbz-logo.png` aus dem Hauptordner) |
| Französisch: Mengenangaben, Verneinung, Adjektive, vouloir & pouvoir | https://sh060281.github.io/Test-/franzoesisch/ | `franzoesisch/` (eine einzige Datei `index.html`, alle Inhalte und Erklärungen stehen oben im Skript-Teil `TOPICS`) |
| Französisch Runde 2: gleiche Themen, neue Aufgaben (Fehler finden, Zuordnen u. a.) | https://sh060281.github.io/Test-/franzoesisch-2/ | `franzoesisch-2/` (eine Datei `index.html`, Inhalte im Skript-Teil `TOPICS`) |
| Physik Klasse 10: Wärmelehre (Teilchenmodell, Aggregatzustände, Wärmeausdehnung & Thermometer, Wärme & innere Energie, Alltagsaussagen, Energie berechnen mit Wasser, Leistung) – mit Wissens- und Merkkästen, Infoblättern, Simulation, Rechentrainer und Probetest | https://sh060281.github.io/Test-/physik-waerme/ | `physik-waerme/` (eine Datei `index.html`; Inhalte im Skript-Teil `TOPICS`, Rechenaufgaben mit Zufallszahlen in `GEN`, Testdatum oben in `TESTDATUM`) |
| Englisch Klasse 10: Reported Speech (Backshift, Pronomen, Zeit-/Ortsangaben, Fragen, Aufforderungen, Modalverben, say/tell & Reporting Verbs, Ausnahmen, Fehlerdetektiv, Rückwärts-Übung) – mit Merkhilfen, Infoblättern, Lernkarten, Lernhilfen, 8 Texten zum Umschreiben, Tempo-Trainer, Schreibwerkstatt und Probetest | https://sh060281.github.io/Test-/reported-speech/ | `reported-speech/` (eine Datei `index.html`; Aufgaben im Skript-Teil `TOPICS`, Texte in `TEXTE`, Lernkarten in `KARTEN`, Dialoge der Schreibwerkstatt in `DIALOGE`) |
| Englisch Klasse 5: Unit 2 „Homes and families“ (passend zu Access 1 G9) – simple present mit he/she/it-s, Schreibung & Aussprache des -s, don't/doesn't, Fragen mit do/does & Kurzantworten, Signalwörter & in/at/on, Objektpronomen, Wortschatz Home & family; mit Merkzettel, Infoblättern, Vokabeltrainer (Karteikarten, Schreiben, Quiz, Hören), 6 Lückentexten, 2 Lesetexten, Satz-Maschine, Verb-Blitz, Schreibwerkstatt „My day“ mit automatischer Textprüfung und Abschlusstest | https://sh060281.github.io/Test-/englisch-5-unit2/ | `englisch-5-unit2/` (eine Datei `index.html`; Aufgaben im Skript-Teil `TOPICS`, Lückentexte in `LUECKEN`, Lesetexte in `LESEN`, Vokabeln in `VOKABELN`, Mustertexte in `MUSTER`) |
| LF 8 Sport- und Fitnesskaufleute: Veranstaltungen organisieren (Word) | – | `lf8-veranstaltungen/` (Lernstrecke „Schlei-Fitness-Day“ mit 12 Stationen und Lösungsheft) |

## Dateien

| Datei | Inhalt |
|---|---|
| `index.html` | Startseite (für GitHub Pages) |
| `css/style.css` | Gestaltung (BBZ-Grau/Rot, mobil zuerst) |
| `js/inhalte.js` | **Alle Texte, Merkkästen, Quizfragen und das Fallspiel** – hier lassen sich Inhalte ohne Programmierkenntnisse ändern |
| `js/app.js` | Seitenlogik (Quiz, Fortschritt, Abschlusstest, Fallspiel) |
| `qr-code.png` | QR-Code auf https://sh060281.github.io/Test-/ |
| `bbz-logo.png` | **Noch hochladen** (Dateiname genau so). Bis dahin erscheint ein Text-Ersatz „BBZ Schleswig“. |

## GitHub Pages aktivieren

1. Repository auf github.com öffnen → **Settings** → links **Pages**.
2. Unter „Build and deployment“ → **Source: Deploy from a branch**.
3. **Branch:** `main`, Ordner **`/ (root)`** → **Save**.
4. Nach 1–2 Minuten ist die Seite unter https://sh060281.github.io/Test-/ erreichbar (Adresse steht oben auf der Pages-Seite).

Bei kostenlosen GitHub-Konten funktioniert Pages nur, wenn das Repository **öffentlich** (public) ist.
Wird das Repository umbenannt, ändert sich die Adresse – dann muss der QR-Code neu erzeugt werden.

## Logo einfügen

Auf github.com im Repository: **Add file → Upload files** → `bbz-logo.png` hochladen → **Commit changes**.
