# ProjectKit

Version 1.5.0 · [PolyForm Noncommercial 1.0.0](LICENSE) · free forever, never commercial

**English** · [Deutsch](#deutsch)

ProjectKit is a project planning tool that runs entirely in your browser. No server, no account, no tracking. It can be installed as an app and works offline.

## Tools

| Tool | What it does |
|---|---|
| **Work breakdown structure (WBS)** | Break the project down into phases, summary tasks and work packages. WBS codes (1, 1.1, 1.1.2 …) are assigned automatically. Hybrid or tree layout. |
| **Gantt chart** | Schedule in days or hours (e.g. 4.5 h), with hour, day, week and month views, dependencies, total float, critical path, milestones, progress and a today line. Weekends and public holidays are skipped. |
| **Network diagram** | Activity-on-node network with forward and backward pass (ES, EF, LS, LF, TF, FF). The critical path is highlighted. |
| **Risk matrix** | 5 × 5 matrix of probability and impact, with a risk register, strategy, mitigation, owner, status and residual risk. |
| **Costs and economics** | Personnel costs calculated from the plan (hours per person, or duration × hours per day, × hourly rate), workplace, material and external costs, yearly benefit, static payback calculation with chart, and a weighted utility analysis to compare options. |
| **Diagrams (UML and ER)** | Use case and activity diagrams, plus ER diagrams in Chen notation (entities, relationships, attributes, cardinalities) and crow's foot notation (tables with PK/FK). A notation check flags common mistakes. |
| **PDF editor** | Open any PDF, edit its existing text lines, and add text, notes, pen and marker strokes, highlights, rectangles, ellipses, lines, arrows, images, stamps and your own signature, or cover areas. Everything stays selectable, movable, resizable and rotatable, with a properties panel for colours, fill, opacity, line style, fonts and image adjustments. Pixel and object eraser. Move, rotate, duplicate, insert or delete pages. Save as PDF or Word. |
| **Save as** | Export to PDF, Word (.docx), PNG, SVG, HTML report or a JSON project file. |
| **My projects** | Keep several projects side by side, duplicate them, back them up as files or load them again. *Merge with file* combines a version someone sent you with your own: changes made on only one side are applied automatically, and real conflicts are resolved one by one, like a merge in Git. |

All plans share the same data. A change in one view shows up in all the others.

## Features

- **Edit right in the diagram.** Double-click to rename, drag to move, drag a bar edge to change a duration, drag a handle to link tasks, right-click for all actions.
- **Diagram editor:** centre snapping and alignment guides keep lines straight, draggable anchor points change a line's course, line ends can be reconnected, and every element has its own fill, text colour, font size, bold/italic, alignment and line style. Ctrl+Shift+C/V copies a format.
- **Touch:** pan with one finger, pinch to zoom, long-press for the menu.
- **Working days calendar:** choose the weekdays you work on and mark single days as working days or days off in a calendar (e.g. only Mondays). Days off can be shown as a thin divider in the Gantt chart.
- **Gantt export options:** choose which table columns go into the document.
- **Size per plan when exporting:** automatic (minimum font size), on one page, or your own font size. PDFs are vector graphics and Word files contain SVG images, so everything stays sharp when you zoom in.
- **Readable PDF export.** A minimum font size is kept. Large plans are split across several pages, and the cuts fall between elements, so no box is ever cut in half.
- **Own order in the Gantt chart.** Dragging rows in the Gantt chart (or *Show → Sort by start (staircase)*) only re-sorts the Gantt chart, the WBS codes stay the same. Turn on *Link to WBS* if re-sorting should renumber the WBS as well.
- **Hour-precise moving.** With the schedule in hours, bars snap to ¼, ½ or 1 hour depending on the zoom, so a work package can start later in the day. Hold Shift for whole days, Alt for ¼ hours.
- **Dependency types** FS, SS, FF and SF, with lag in days or hours.
- **Hours per person.** Switch the schedule to hours (e.g. for a final project with 80 h) and enter the hours of each person per work package. Durations and personnel costs follow from them. The Gantt keeps showing days, and each bar is as wide as its hours.
- **Templates**: empty project, ticket system example, IT apprenticeship final project, website, event.
- **Light and dark mode**, accent colour and font size settings.
- **English and German.**
- **Keyboard shortcuts.** Press `?` in the app for the full list.
- **Menu bar** (File, Edit, View, Window, Help) like in desktop programs.
- **Settings like in VS Code:** search at the top, sections on the left (General, Appearance, Project and every tool), every setting with a short description. Changed settings are marked and can be reset one by one.
- **Dockable, resizable sidebar and panels.**

## Getting started

**Online:** open the GitHub Pages link of this repository. In Chrome or Edge you can then choose *Settings → App → Install*, on iPhone *Share → Add to Home Screen*.

**Offline as a single file:** open `docs/projectkit.html` straight from your disk. It contains everything it needs.

## Host it on GitHub Pages

1. Push this repository to GitHub.
2. Go to *Settings → Pages*, choose *Deploy from a branch*, branch `main`, folder `/docs`.
3. After a minute the app is live and installable.

## Development

The source is split into small files in `src/`. The build merges them into one file and needs nothing but Node.js:

```
node build.js
```

| Path | Contents |
|---|---|
| `src/index.html` | Markup, loads the CSS and JS files in order |
| `src/css/` | Styles, one file per area |
| `src/js/` | App code, numbered in load order (core, i18n, model, views, diagrams, costs, export, storage …) |
| `src/vendor/` | Embedded libraries |
| `src/icons/` | App icons |
| `docs/` | Build output: `index.html` (PWA with service worker and manifest) and `projectkit.html` (single file) |
| `test/smoke.py` | Playwright smoke test: `python3 test/smoke.py docs/projectkit.html` |

During development you can also open `src/index.html` directly, without building.

## Where is my data?

Everything is saved automatically in your own browser, in both localStorage and IndexedDB. Settings, including which tips you've closed, are stored too. Nothing is uploaded anywhere.

- Every browser and device has its own data. Use *My projects → Back up all as a file* to move projects to another device.
- Private windows and clearing browser data delete your projects. Back up important projects as a file.

## License

ProjectKit is free of charge and must never be used commercially. Copyright (C) 2026 Kayrah.

It is licensed under the **PolyForm Noncommercial License 1.0.0**, see [`LICENSE`](LICENSE). In short:

- Free to use, copy and change for any noncommercial purpose: privately, for study and hobby projects, at schools, universities, in apprenticeships and in charitable or public organisations.
- Not allowed: selling it, offering it as a paid service, or using it for commercial purposes, including changed versions.
- Anyone who passes it on has to include the licence and the line `Required Notice: Copyright (C) 2026 Kayrah (https://github.com/itskayrah/Projectmanagementtool)`.

The embedded libraries keep their own licences (see *Built with*).

## Built with

These libraries are embedded, so the app works without an internet connection:

- [pdf-lib](https://github.com/Hopding/pdf-lib) 1.17.1 · MIT
- [PDF.js](https://github.com/mozilla/pdf.js) 3.11.174 · Apache 2.0
- [JSZip](https://github.com/Stuk/jszip) 3.10.1 · MIT

---

<a id="deutsch"></a>

# ProjectKit

[English](#projectkit) · **Deutsch**

ProjectKit ist ein Projektplanungs-Tool, das komplett im Browser läuft. Kein Server, kein Konto, kein Tracking. Es lässt sich als App installieren und funktioniert offline.

## Tools

| Tool | Was es macht |
|---|---|
| **Projektstrukturplan (PSP)** | Projekt in Phasen, Teilaufgaben und Arbeitspakete gliedern. Die PSP-Codes (1, 1.1, 1.1.2 …) werden automatisch vergeben. Darstellung als Mischform oder Baum. |
| **Gantt-Diagramm** | Zeitplan in Tagen oder Stunden (z. B. 4,5 h), mit Stunden-, Tages-, Wochen- und Monatsansicht, Abhängigkeiten, Gesamtpuffer, kritischem Pfad, Meilensteinen, Fortschritt und Heute-Linie. Wochenenden und Feiertage werden übersprungen. |
| **Netzplan** | Vorgangsknotennetzplan mit Vorwärts- und Rückwärtsrechnung (FAZ, FEZ, SAZ, SEZ, GP, FP). Der kritische Pfad wird hervorgehoben. |
| **Risikomatrix** | 5 × 5-Matrix aus Eintrittswahrscheinlichkeit und Auswirkung, mit Risikoliste, Strategie, Maßnahme, Verantwortlichen, Status und Restrisiko. |
| **Kosten und Wirtschaftlichkeit** | Personalkosten direkt aus dem Plan (Stunden pro Person oder Dauer × Stunden pro Tag, × Stundensatz), Arbeitsplatz-, Sach- und Fremdkosten, jährlicher Nutzen, statische Amortisationsrechnung mit Diagramm und gewichtete Nutzwertanalyse zum Vergleich von Varianten. |
| **Diagramme (UML und ER)** | Anwendungsfall- und Aktivitätsdiagramme sowie ER-Diagramme nach Chen (Entitäten, Beziehungen, Attribute, Kardinalitäten) und in Krähenfuß-Notation (Tabellen mit PK/FK). Eine Prüfung zeigt typische Fehler in der Notation. |
| **PDF-Editor** | Beliebige PDFs öffnen, vorhandene Textzeilen bearbeiten und Text, Notizen, Stift- und Textmarker-Striche, Markierungen, Rechtecke, Ellipsen, Linien, Pfeile, Bilder, Stempel und die eigene Unterschrift einfügen oder Stellen abdecken. Alles bleibt auswählbar, verschiebbar, skalierbar und drehbar, mit Eigenschaften-Panel für Farben, Füllung, Deckkraft, Linienart, Schrift und Bildanpassungen. Pixel- und Objekt-Radierer. Seiten verschieben, drehen, duplizieren, einfügen oder löschen. Speichern als PDF oder Word. |
| **Speichern als** | Export als PDF, Word (.docx), PNG, SVG, HTML-Bericht oder JSON-Projektdatei. |
| **Meine Projekte** | Mehrere Projekte nebeneinander verwalten, duplizieren, als Datei sichern oder wieder laden. *Mit Datei zusammenführen* verbindet eine geschickte Version mit deinem Stand: Änderungen, die nur eine Seite gemacht hat, werden automatisch übernommen, echte Konflikte löst du einzeln, wie bei einem Merge in Git. |

Alle Pläne nutzen dieselben Daten. Eine Änderung in einer Ansicht ist sofort in allen anderen sichtbar.

## Funktionen

- **Direkt im Diagramm bearbeiten.** Doppelklick benennt um, Ziehen verschiebt, die Balkenkante ändert die Dauer, ein Griff verknüpft Vorgänge, Rechtsklick zeigt alle Aktionen.
- **Diagramm-Editor:** Einrasten an der Mitte und Hilfslinien halten Linien gerade, verschiebbare Ankerpunkte ändern den Linienverlauf, Linienenden lassen sich umhängen, und jedes Element hat eigene Füllfarbe, Textfarbe, Schriftgröße, Fett/Kursiv, Ausrichtung und Linienart. Strg+Umschalt+C/V überträgt ein Format.
- **Touch:** ein Finger verschiebt, zwei Finger zoomen, langes Drücken öffnet das Menü.
- **Arbeitstage-Kalender:** Wochentage festlegen und einzelne Tage im Kalender als Arbeitstag oder frei markieren (z. B. nur montags). Freie Tage können im Gantt als schmaler Trenner erscheinen.
- **Gantt-Export:** auswählen, welche Spalten der Tabelle ins Dokument kommen.
- **Größe pro Plan beim Export:** automatisch (Mindestschrift), auf eine Seite oder eigene Schriftgröße. PDFs sind Vektorgrafiken und Word-Dateien enthalten SVG-Bilder, deshalb bleibt beim Hineinzoomen alles scharf.
- **Lesbarer PDF-Export.** Eine Mindestschriftgröße wird eingehalten. Große Pläne werden auf mehrere Seiten verteilt, und die Schnitte liegen zwischen den Elementen, damit keine Box halb abgeschnitten wird.
- **Eigene Reihenfolge im Gantt.** Zeilen im Gantt ziehen (oder *Anzeigen → Nach Start sortieren (Treppe)*) sortiert nur den Gantt um, die PSP-Nummern bleiben gleich. Mit *Mit PSP koppeln* ändert das Umsortieren auch die Nummern im PSP.
- **Stundengenau verschieben.** Bei Zeitplan in Stunden rasten Balken je nach Zoom auf ¼, ½ oder 1 Stunde ein, ein Arbeitspaket kann also später am Tag starten. Umschalt hält ganze Tage, Alt ¼ Stunden.
- **Anordnungsbeziehungen** EA, AA, EE und AE, mit Zeitabstand in Tagen oder Stunden.
- **Stunden pro Person.** Den Zeitplan auf Stunden umstellen (z. B. für ein IHK-Projekt mit 80 h) und bei jedem Arbeitspaket die Stunden pro Person eintragen. Dauer und Personalkosten ergeben sich daraus. Der Gantt zeigt weiter Tage, und jeder Balken ist so breit wie seine Stunden.
- **Vorlagen**: leeres Projekt, Beispiel Ticketsystem, IHK-Abschlussprojekt, Website, Veranstaltung.
- **Hell- und Dunkelmodus**, einstellbare Akzentfarbe und Schriftgröße.
- **Deutsch und Englisch.**
- **Tastenkürzel.** In der App zeigt `?` die vollständige Liste.
- **Menüleiste** (Datei, Bearbeiten, Ansicht, Fenster, Hilfe) wie in Desktop-Programmen.
- **Einstellungen wie in VS Code:** Suche oben, Bereiche links (Allgemein, Darstellung, Projekt und jedes Tool), jede Einstellung mit kurzer Beschreibung. Geänderte Einstellungen sind markiert und lassen sich einzeln zurücksetzen.
- **Andockbare, verstellbare Seitenleiste und Panels.**

## Loslegen

**Online:** den GitHub-Pages-Link des Repositorys öffnen. In Chrome oder Edge dann unter *Einstellungen → App → Installieren*, auf dem iPhone über *Teilen → Zum Home-Bildschirm*.

**Offline als Einzeldatei:** `docs/projectkit.html` direkt von der Festplatte öffnen. Darin steckt alles, was die App braucht.

## Auf GitHub Pages hosten

1. Repository auf GitHub hochladen.
2. Unter *Settings → Pages* die Option *Deploy from a branch* wählen, Branch `main`, Ordner `/docs`.
3. Nach etwa einer Minute ist die App online und installierbar.

## Entwicklung

Der Quellcode liegt aufgeteilt in `src/`. Der Build fügt alles zu einer Datei zusammen und braucht nur Node.js:

```
node build.js
```

| Pfad | Inhalt |
|---|---|
| `src/index.html` | Markup, lädt die CSS- und JS-Dateien in Reihenfolge |
| `src/css/` | Styles, eine Datei pro Bereich |
| `src/js/` | App-Code, nummeriert in Ladereihenfolge (Kern, Sprache, Modell, Ansichten, Diagramme, Kosten, Export, Speicher …) |
| `src/vendor/` | Eingebettete Bibliotheken |
| `src/icons/` | App-Icons |
| `docs/` | Build-Ergebnis: `index.html` (PWA mit Service Worker und Manifest) und `projectkit.html` (Einzeldatei) |
| `test/smoke.py` | Playwright-Rauchtest: `python3 test/smoke.py docs/projectkit.html` |

Beim Entwickeln kannst du `src/index.html` auch direkt ohne Build öffnen.

## Wo sind meine Daten?

Alles wird automatisch in deinem eigenen Browser gespeichert, in localStorage und zusätzlich in IndexedDB. Auch die Einstellungen werden gespeichert, inklusive welche Hinweise du schon geschlossen hast. Nichts wird irgendwohin hochgeladen.

- Jeder Browser und jedes Gerät hat eigene Daten. Mit *Meine Projekte → Alle als Datei sichern* nimmst du Projekte auf ein anderes Gerät mit.
- In privaten Fenstern und beim Löschen der Browserdaten gehen die Projekte verloren. Wichtige Projekte deshalb zusätzlich als Datei sichern.

## Lizenz

ProjectKit ist kostenlos und darf nie kommerziell genutzt werden. Copyright (C) 2026 Kayrah.

Es steht unter der **PolyForm Noncommercial License 1.0.0**, siehe [`LICENSE`](LICENSE). Kurz gesagt:

- Für alle nicht-kommerziellen Zwecke frei nutzbar, kopierbar und veränderbar: privat, zum Lernen und für Hobbyprojekte, in Schulen, Hochschulen, in der Ausbildung und in gemeinnützigen oder öffentlichen Einrichtungen.
- Nicht erlaubt: verkaufen, als Bezahldienst anbieten oder für kommerzielle Zwecke nutzen, auch nicht in veränderter Form.
- Wer es weitergibt, muss die Lizenz und die Zeile `Required Notice: Copyright (C) 2026 Kayrah (https://github.com/itskayrah/Projectmanagementtool)` mitgeben.

Die eingebetteten Bibliotheken behalten ihre eigenen Lizenzen (siehe *Verwendete Bibliotheken*).

## Verwendete Bibliotheken

Diese Bibliotheken sind eingebettet, deshalb funktioniert die App ohne Internet:

- [pdf-lib](https://github.com/Hopding/pdf-lib) 1.17.1 · MIT
- [PDF.js](https://github.com/mozilla/pdf.js) 3.11.174 · Apache 2.0
- [JSZip](https://github.com/Stuk/jszip) 3.10.1 · MIT
