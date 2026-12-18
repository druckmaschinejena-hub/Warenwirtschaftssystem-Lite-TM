# README: Warenwirtschaft Textildruck (für Claude)

Stand: 17.12.2026. Diese Datei fasst das Projekt zusammen, damit Claude in einem neuen Chat oder in Claude Code nahtlos weiterarbeiten kann. Sprache mit dem Nutzer: Deutsch.

## 1. Kontext

- Nutzer: selbständig, führt eine Textilbedruck-Firma, hatte bisher kein Warenwirtschaftssystem und wollte eine leichte Variante.
- Anforderungen (vom Nutzer genannt):
  - Mehrere Personen müssen gleichzeitig damit arbeiten können.
  - Optisch sehr übersichtlich.
  - Lager tabellarisch: Flock- und Flexfolie in Metern, DTF-Motive in Stück, Textilien (z. B. Trikot, Hose kurz) nach Farbe.
  - Textilien und Motive werden Produkten zugeordnet. Wird ein Auftrag angelegt (z. B. 1 blaues Spielertrikot), prüft das System das Lager, bucht automatisch ab, aktualisiert die Datenbank und meldet, was fehlt oder geändert werden muss.
  - Funktionierender Wareneingang.
  - Speichern-Tab mit Excel-Download des Lagers, Dateiname mit Datum und Uhrzeit.
  - Excel-Export soll übersichtlich und optisch ansprechend sein (Vorschau als PNG zuerst zeigen).
- Nutzt aktuell den **Gratis-Tarif**. Laut Anthropic-Hilfe gibt es dauerhaften Speicher für Artefakte nur in Pro, Max, Team und Enterprise. Ob der Mitarbeiter über einen Link auf die gemeinsame Datenbank zugreifen kann, ist ungeklärt und muss getestet werden.

## 2. Standards und Begriffe (vom Nutzer festgelegt)

- Druckarten: **DTF** für Wappen und Sponsoren, **Flex** (oder Flock) für Name, Nummer und Initialen. Das gilt als Standard für alle weiteren Produkte.
- **Lélek** (intern) = eine **Dreierreihe**, wird immer als Dreierreihe bestellt. Ein Spieltrikot braucht 2 Lélek (je eine Reihe pro Seite). Im Lager zählt die Reihe, nicht das einzelne Logo.
- Das Erima-Logo und die weißen Ärmelstreifen gehören zum Textil und werden nicht gedruckt.
- Spieltrikot: Jugend mit **Doceins**, Männer mit **Medipolis** und zusätzlich **Auto-Scholz AVS** auf dem Ärmel. Die Männer-Konfiguration (Medipolis + AVS) gilt bei jedem Spieler- und Torwarttrikot.
- Die Hose gibt es nur in Blau.
- Trainer-Polo: weiß, wie das Fan-Polo aufgebaut, aber alle Aufdrucke schwarz.
- Trainingsshirts und Pullover: Nummer oder Initialen in Flex weiß unter dem Erima-Logo. Der Pullover hat im Nacken zusätzlich Akustikbau Jander GmbH (DTF, etwa so groß wie das KSJ-Logo).
- Druckfarben der Sponsoren je nach Textil: weiß, blau oder schwarz. Auf dem gelben Spieltrikot ist alles blau, außer Augenzentrum Gera und Auto-Scholz AVS auf den Ärmeln (weiß). Auf dem blauen Spieltrikot wurde weiß angenommen und bestätigt.

## 3. Sortiment (vom Nutzer geprüft und bestätigt)

**Textilien (Erima):** Torwarttrikot rot, Torwarttrikot grün, Trainingsshirt Langarm blau, Trainingsshirt Kurzarm blau, Polo Fan blau/gelb, Polo Trainer weiß, Zip-Pullover blau/gelb, Spieltrikot gelb, Spieltrikot blau, Hose blau.

**Flexfolie (m):** Flex weiß, Flex blau, Flex schwarz.

**DTF-Motive (Stück):**
- Wappen HBV Jena 90: farbig, weiß, schwarz
- Schriftzug HBV JENA 90: weiß, blau, schwarz
- Sponsoren: ASM, EVER Pharma, Weisskopf Rechtsanwälte, Doceins, Medipolis, ESM, Sparkasse Jena-Saale-Holzland (jeweils weiß und blau), Lélek (weiß und blau)
- Nur weiß: Augenzentrum Gera, Auto-Scholz AVS, Blei Institut, KSJ, Martin Büchel, Stadtwerke Jena, H-Logo, Akustikbau Jander, ROSSBO
- steuerleicht.de: weiß und schwarz

**14 Produkte (Zuordnung):** Torwarttrikot Jugend rot/grün, Torwarttrikot Männer rot/grün, Spieltrikot Jugend gelb/blau, Spieltrikot Männer gelb/blau, Hose blau, Trainingsshirt Langarm, Trainingsshirt Kurzarm, Polo Fan, Polo Trainer, Zip-Pullover. Die genauen Teile stehen in der Datenbank (Collection `prods`) bzw. im Blatt „Zuordnung“.

## 4. Die Web-App (veröffentlichtes Artefakt)

- Link: https://claude.ai/artifact/W3skaGrP1H2iJAUufiJZ9k
- Datei: eine einzige HTML-Datei (`warenwirtschaft.html`, ca. 23 KB), Vanilla JS, kein Framework.
- Veröffentlicht mit den Capabilities **`db`** und **`downloads`**. Daten über `claude.use("db")`, Downloads über `claude.use("downloads")`.
- Excel-Erzeugung im Browser mit SheetJS 0.18.5 von cdnjs.

### Tabs
1. **Lager:** Tabelle (Artikel, Kategorie, Bestand, Mindestbestand, Status), Suche, Kategoriefilter, Zu-/Abgang „±“, Bestand setzen „=“, Löschen. Oben ein roter Kasten „Nachbestellen“ mit Mengenvorschlag (doppelter Mindestbestand minus Bestand).
2. **Wareneingang:** mehrere Positionen sammeln, optional Lieferant/Notiz, gemeinsam einbuchen; Verlauf der letzten Wareneingänge.
3. **Zuordnung:** Produkte aus Teilen und Mengen zusammenstellen.
4. **Neuer Auftrag:** Produkt, Stückzahl, Kunde, Termin. Live-Lagerprüfung (braucht / hat / fehlt). Bei ausreichendem Bestand: abbuchen, Auftrag anlegen, Protokoll schreiben, Warnung bei Unterschreiten des Mindestbestands. Bei zu wenig Bestand wird nichts gebucht.
5. **Aufträge:** Board mit Neu, In Produktion, Fertig, Geliefert.
6. **Speichern:** Excel-Download (zwei Blätter: Lager, Nachbestellen), Dateiname `Lager_JJJJ-MM-TT_HH-MM.xlsx`.

### Datenmodell (Collections)
- `items`: `{name, cat, variant, unit, stock, min}`. `cat` ∈ Textil, Flockfolie, Flexfolie, DTF-Motiv, Sonstiges. `unit` = `m` bei Folien, sonst `Stk`.
- `prods`: `{name, parts: [{itemId, qty}]}`
- `jobs`: `{kunde, motiv, menge, termin, status}`. `status` ∈ neu, prod, fertig, geliefert.
- `log`: `{ts, text, kind?}`. `kind: "in"` bei Wareneingängen.
- Doc-IDs der angelegten Artikel: Präfix `t-` (Textil), `f-` (Folie), `m-` (Motiv), z. B. `t-spiel-gelb`, `f-flex-w`, `m-lelek-b`. Produkte: Präfix `p-`.
- Neue Artikel aus der App haben automatisch erzeugte IDs.

### Stand der Daten
- 46 Artikel, 14 Produkte angelegt. Bestände bis auf wenige Testwerte noch 0. Ein Artikel „Akustikbau Jander GmbH weiß“ existiert doppelt (einer von Claude, einer vom Nutzer in der App angelegt, Bestand 5, Mindestbestand 5). Einen davon löschen.
- Zuordnungen enthalten bisher **keine Flex-Teile** (Nummer, Name, Initialen), weil der Verbrauch in m nicht bekannt ist.
- Textilien sind **nach Farbe, nicht nach Größe** angelegt.

## 5. Wichtige technische Erfahrungen

- In veröffentlichten Seiten funktionieren **`alert()`, `confirm()`, `prompt()` nicht**. Dialoge und Fehlermeldungen sind deshalb eigene In-Page-Elemente (Modal und Toast).
- Vor jedem Veröffentlichen die Syntax prüfen (`node --check` auf das extrahierte Skript). Ein einziger Klammerfehler führte schon zu einer leeren Seite („Verbinde …“).
- Kleine Änderungen mit `Artifact` `action: "edit"` (old_str/new_str) statt Datei neu zu veröffentlichen. Capabilities ändern nur über ein `publish` mit `capabilities`.
- Inputs in `[data-keep]` verhindern, dass ein Live-Update (Snapshot) beim Tippen den Fokus zerstört. Render wird dann zurückgestellt.
- Stand wird per `update` aus dem aktuellen Snapshot berechnet, das ist last-write-wins. Gleichzeitiges Buchen desselben Artikels kann daher eine Änderung überschreiben.
- Datenbank per Tool lesen/schreiben: `read_db` (mit `out_dir` unter `/mnt/user-data/outputs/`) und `write_db` (`batch`, maximal 50 Einträge, atomar).
- Das Veröffentlichen in Claude Code (CLI/Desktop) ist laut Doku nur in Bezahltarifen möglich. Für VS Code nennt die Doku keine Unterstützung. Das Live-Schalten für den Mitarbeiter läuft über das Teilen des Artefakts, nicht über VS Code.

## 6. Excel-Export (Speichern-Tab)

- Aktuell erzeugt SheetJS CE eine **unformatierte** Datei (keine Farben, keine fixierte Kopfzeile). Das hat der Nutzer als zu unübersichtlich und hässlich bemängelt.
- Geplantes neues Design (Vorschau liegt als `Vorschau_Lager_Excel.png` vor, **noch nicht umgesetzt** und noch nicht freigegeben): Formatierung benötigt eine andere Bibliothek, z. B. ExcelJS von jsDelivr (exakt gepinnte Version, mindestens 14 Tage alt). Inhalt: Titelzeile mit Stand und Anzahl, dunkelblaue Kopfzeile (`1F3A5F`), Kategorie als erste Spalte mit eigener Farbe, wechselnde Zeilenfarben, Trennlinie zwischen Kategorien, Status farbig (Leer rot, Nachbestellen gelb, OK grün), fixierte Kopfzeile, Filter, Druck A4 hochkant auf Seitenbreite mit Seitenzahl. Zweites Blatt „Nachbestellen“.

## 7. Alternative für den Gratis-Tarif: Google Tabellen

- Datei: `Warenwirtschaft_Google_Tabellen.xlsx`, erstellt mit openpyxl, zum Hochladen in Google Drive und Öffnen als Google Tabelle.
- Blätter: Anleitung, Lager, Wareneingang, Prüfung, Aufträge, Zuordnung, Nachbestellen, Listen.
- Lager: Eingabespalten A bis E (Kategorie, Artikel, Einheit, Anfangsbestand, Mindestbestand), berechnete Spalten F bis J. Bestand = Anfangsbestand + Wareneingang − Verbrauch durch Aufträge (SUMPRODUCT über SUMIFS, Status „Storniert“ zählt nicht). Hilfsspalte K (versteckt) für die Liste „Nachbestellen“, die ohne FILTER auskommt.
- Prüfung: Produkt und Stückzahl wählen, rote Zeilen zeigen fehlendes Material.
- Produkte für Auswahllisten stehen im Blatt „Listen“ und müssen dort von Hand ergänzt werden.
- Formeln wurden in LibreOffice getestet (3 Spieltrikots Männer gelb: Abbuchung, 2× Lélek je Trikot, Storno), **nicht** in Google Tabellen selbst.

## 8. Offene Punkte

1. Größen der Textilien: Welche Größen führt der Nutzer, und soll es pro Größe einen Artikel geben (Jugend und Männer getrennt)? Aktuell heißt es nur „Torwarttrikot rot“ usw.
2. Flex-Verbrauch in m pro Nummer, Initialen und Name, um ihn in die Zuordnung zu übernehmen.
3. Wer steckt hinter dem H-Logo auf dem Pullover-Rücken?
4. Excel-Design freigeben lassen und dann im Artefakt umsetzen.
5. Doppelten Artikel „Akustikbau Jander GmbH weiß“ bereinigen.
6. Klären, welchen Weg der Nutzer geht: Artefakt (braucht Bezahltarif für den gemeinsamen Speicher) oder Google Tabellen (kostenlos).
7. Mitarbeiter-Zugriff testen: Eigenes Konto nötig? Kann er einbuchen? Sieht der Nutzer die Änderungen live?

## 9. Hinweise zum Umgang mit dem Nutzer

- Antworten kurz und auf Deutsch, bei Dateien nur das Wichtige sagen.
- Nichts schätzen, was der Nutzer nicht genannt hat (Größen, Flex-Verbrauch). Stattdessen offen nachfragen.
- Ungetestetes klar als ungetestet benennen (z. B. Verhalten in Google Tabellen oder im Browser).
