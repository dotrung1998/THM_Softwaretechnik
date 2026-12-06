---
title: "Changelog — Herkunft der Notizen"
chapter: "Meta"
kind: index
source: "Bestandsaufnahme des Vaults gegen 01_vorlesungen/, 02_uebungen/, 03_repo_material/ und 04_quellen/"
tags: [index, meta, changelog]
updated: 2026-12-06
---

# Changelog — Herkunft der Notizen

Dieser Vault ist am 6. Dezember 2026 aus dem Offline-Material gebaut, das in `/Applications/THM_Softwaretechnik` liegt. Jede Notiz nennt ihre Quelle im Frontmatter und am Ende im Abschnitt „Quelle“. Diese Notiz hält die Herkunft für alle Notizen zusammen.

Aufbau des Vaults: **153 Markdown-Dateien**, davon 80 unter `quellen/` (79 Quellen plus Index), 67 zu Vorlesungen und Übungen, 3 unter `lernen/`, 2 Vorlagen und der Startpunkt [[START-HERE]]. Zusammen etwa 80033 Wörter.

## Die fünf Materialschichten

| Schicht | Pfad | Wofür benutzt |
| --- | --- | --- |
| Foliensätze | `01_vorlesungen/vXX/*.pdf` | Inhalt der Vorlesungsnotizen, Seitenbereiche im Frontmatter |
| Foliennotizen | `01_vorlesungen/vXX/notizen.html` | Ergänzungen, Belege und Zahlen zu einzelnen Folien |
| Übungsblätter | `02_uebungen/ueXX/seite.html` | Aufgabentexte der Übungsnotizen |
| Übungs-Repository | `03_repo_material/.../ueXX/` | Abgabestruktur, Vorlagen, Fallbeschreibungen |
| Externe Quellen | `04_quellen/*.md` | Grundlage der 79 Quellennotizen |

Die Seitenzahlen beziehen sich immer auf die PDF-Seite des Foliensatzes, gezählt ab dem Titelblatt. Die Nummer „Folie N“ in den Foliennotizen der Website ist die Zählung des Web-Players und weicht davon ab. Deshalb nennen die Notizen den PDF-Seitenbereich und zitieren die Notizenseite nur über ihren Anker `folie-N`.

## Vorlesungen

Die Notizen folgen der Reihenfolge der Folien. Geschnitten wurde an den Abschnittsmarken des Foliensatzes (`ABSCHNITT 01` bis `ABSCHNITT 05`) und, wo ein Abschnitt sehr lang war, an seinen eigenen Themenüberschriften.

### V01 — Einführung in die Softwaretechnik

| Notiz | Kapitel | Quelle | Wörter | Diagramme |
| --- | --- | --- | ---: | --- |
| [[v01-00-ueberblick]] | v01 | v01-einfuehrung/ · PDF S. 2–3 | 400 |  |
| [[v01-01-was-software-ist]] | v01 · 01 Was Software ist | v01-einfuehrung/ · PDF S. 4–24 | 756 | 1 mermaid |
| [[v01-02-charakteristika-von-software]] | v01 · 02 Warum ist Software so schwer zu entwickeln | v01-einfuehrung/ · PDF S. 25–33 | 641 |  |
| [[v01-03-sieben-veraenderungen]] | v01 · 02 Warum ist Software so schwer zu entwickeln | v01-einfuehrung/ · PDF S. 34–47 | 1103 |  |
| [[v01-04-bilanz-2026]] | v01 · 02 Warum ist Software so schwer zu entwickeln | v01-einfuehrung/ · PDF S. 48–50 | 880 |  |
| [[v01-05-softwaretechnik-als-disziplin]] | v01 · 03 Was ist Softwaretechnik | v01-einfuehrung/ · PDF S. 51–53 | 427 | 1 mermaid |
| [[v01-06-geschichte-der-softwaretechnik]] | v01 · 03 Was ist Softwaretechnik | v01-einfuehrung/ · PDF S. 54–57 | 1916 |  |
| [[v01-07-status-quo]] | v01 · 03 Was ist Softwaretechnik | v01-einfuehrung/ · PDF S. 58 | 514 |  |
### V02 — Ein Projektmodell für Softwareprojekte

| Notiz | Kapitel | Quelle | Wörter | Diagramme |
| --- | --- | --- | ---: | --- |
| [[v02-00-ueberblick]] | v02 | v02-projektmodell/ · PDF S. 2–3 | 242 |  |
| [[v02-01-projektbegriff]] | v02 · Einstieg | v02-projektmodell/ · PDF S. 4–13 | 487 |  |
| [[v02-02-struktur-des-vorgehens]] | v02 · 01 | v02-projektmodell/ · PDF S. 14–39 | 738 | 2 mermaid |
| [[v02-03-beteiligte-und-rollen]] | v02 · 02 | v02-projektmodell/ · PDF S. 40–45 | 597 | 2 mermaid |
| [[v02-04-phasen-und-ergebnisse]] | v02 · 03 | v02-projektmodell/ · PDF S. 46–72 | 1279 | 3 mermaid |
| [[v02-05-stufen-und-iterationen]] | v02 · 04 | v02-projektmodell/ · PDF S. 73–77 | 594 | 2 mermaid |
| [[v02-06-bilanz-2026-cognitive-debt]] | v02 · Bilanz | v02-projektmodell/ · PDF S. 78–80 | 947 |  |
### V03 — Systemspezifikation und Bausteine der Spezifikation

| Notiz | Kapitel | Quelle | Wörter | Diagramme |
| --- | --- | --- | ---: | --- |
| [[v03-00-ueberblick]] | v03 | v03-systemspezifikation/ · PDF S. 2–3 | 287 |  |
| [[v03-01-definition-und-ziele]] | v03 · 01 Definition und Ziele | v03-systemspezifikation/ · PDF S. 4–15 | 882 | 1 mermaid |
| [[v03-02-spezifikationsmethoden]] | v03 · 02 Spezifikationsmethoden | v03-systemspezifikation/ · PDF S. 16–25 | 933 | 2 mermaid |
| [[v03-03-requirements-engineering]] | v03 · 03 Requirements Engineering | v03-systemspezifikation/ · PDF S. 26–34 | 842 | 1 mermaid |
| [[v03-04-anforderungen-ermitteln-und-dokumentieren]] | v03 · 03 Requirements Engineering | v03-systemspezifikation/ · PDF S. 35–59 | 1232 | 2 mermaid |
| [[v03-05-bausteine-der-spezifikation]] | v03 · 04 Bausteine der Spezifikation | v03-systemspezifikation/ · PDF S. 60–74 | 952 | 2 mermaid |
| [[v03-06-ablaeufe-und-funktionen]] | v03 · 04 Bausteine der Spezifikation | v03-systemspezifikation/ · PDF S. 75–86 | 1224 | 2 mermaid |
| [[v03-07-bausteingruppe-daten]] | v03 · 04 Bausteine der Spezifikation | v03-systemspezifikation/ · PDF S. 87–106 | 1230 | 1 plantuml |
| [[v03-08-benutzerschnittstelle]] | v03 · 04 Bausteine der Spezifikation | v03-systemspezifikation/ · PDF S. 107–139 | 1659 | 2 mermaid |
| [[v03-09-nachbarsysteme-und-schnittstellen]] | v03 · 04 Bausteine der Spezifikation | v03-systemspezifikation/ · PDF S. 140–150 | 752 | 1 mermaid |
| [[v03-10-datenmigration-und-inbetriebnahme]] | v03 · 04 Bausteine der Spezifikation | v03-systemspezifikation/ · PDF S. 151–166 | 1155 | 1 mermaid |
| [[v03-11-nichtfunktionale-anforderungen]] | v03 · 04 Bausteine der Spezifikation | v03-systemspezifikation/ · PDF S. 167–182 | 950 |  |
| [[v03-12-querschnittskonzepte-und-leitsaetze]] | v03 · 04 Bausteine der Spezifikation | v03-systemspezifikation/ · PDF S. 183–196 | 1316 |  |
### V04 — Modellierung mittels UML

| Notiz | Kapitel | Quelle | Wörter | Diagramme |
| --- | --- | --- | ---: | --- |
| [[v04-00-ueberblick]] | v04 | v04-modellierung-uml/ · PDF S. 2–13 | 403 |  |
| [[v04-01-modellbegriff]] | v04 · Einstieg | v04-modellierung-uml/ · PDF S. 3–12 | 666 |  |
| [[v04-02-use-case-diagramme]] | v04 · 01 Use-Case-Diagramme | v04-modellierung-uml/ · PDF S. 14–104 | 2518 | 11 plantuml |
| [[v04-03-use-case-spezifikation]] | v04 · 01 Use-Case-Diagramme | v04-modellierung-uml/ · PDF S. 105–107 | 576 |  |
| [[v04-04-aktivitaetsdiagramme]] | v04 · 02 Aktivitätsdiagramme | v04-modellierung-uml/ · PDF S. 108–120 | 966 | 4 plantuml |
| [[v04-05-klassendiagramme]] | v04 · 03 Klassendiagramme | v04-modellierung-uml/ · PDF S. 121–145 | 1291 | 2 plantuml |
| [[v04-06-zustandsdiagramme]] | v04 · 04 Zustandsdiagramme | v04-modellierung-uml/ · PDF S. 146–155 | 939 | 3 plantuml |
| [[v04-07-modellierungswerkzeuge]] | v04 · 05 Modellierungswerkzeuge | v04-modellierung-uml/ · PDF S. 156–185 | 1616 | 1 plantuml, 2 mermaid |
### V05 — Systemkonstruktion (Softwarearchitektur)

| Notiz | Kapitel | Quelle | Wörter | Diagramme |
| --- | --- | --- | ---: | --- |
| [[v05-00-ueberblick]] | v05 | v05-softwarearchitektur/ · PDF S. 1–105 | 395 |  |
| [[v05-01-architekturbegriff]] | v05 · Einstieg | v05-softwarearchitektur/ · PDF S. 3–15 | 540 | 1 mermaid |
| [[v05-02-was-ist-softwarearchitektur]] | v05 · 01 Was ist Softwarearchitektur? | v05-softwarearchitektur/ · PDF S. 16–29 | 982 | 2 plantuml, 1 mermaid |
| [[v05-03-sichten-der-architektur]] | v05 · 01 Was ist Softwarearchitektur? | v05-softwarearchitektur/ · PDF S. 30–41 | 1247 | 2 plantuml, 1 mermaid |
| [[v05-04-prinzipien-des-architekturentwurfs]] | v05 · 02 Prinzipien des Architekturentwurfs | v05-softwarearchitektur/ · PDF S. 42–59 | 1250 | 1 mermaid |
| [[v05-05-architekturmuster]] | v05 · 03 Architekturmuster | v05-softwarearchitektur/ · PDF S. 60–100 | 1621 | 5 mermaid |
| [[v05-06-arc42]] | v05 · 04 Die arc42-Methode | v05-softwarearchitektur/ · PDF S. 101–103 | 533 |  |
### V90 — KI-Agenten und Coding Agents

| Notiz | Kapitel | Quelle | Wörter | Diagramme |
| --- | --- | --- | ---: | --- |
| [[v90-00-ueberblick]] | v90 | v90-ki-agenten/ · PDF S. 2–4 | 360 | 1 mermaid |
| [[v90-01-vom-chatbot-zum-ki-agenten]] | v90 · 01 Vom Chatbot zum KI-Agenten | v90-ki-agenten/ · PDF S. 5–53 | 1669 | 3 mermaid |
| [[v90-02-agenten-live-erleben]] | v90 · 02 Agenten live erleben | v90-ki-agenten/ · PDF S. 54–78 | 1558 | 2 mermaid |
| [[v90-03-coding-agents]] | v90 · 03 Coding Agents | v90-ki-agenten/ · PDF S. 79–110 | 1614 | 2 mermaid |
| [[v90-04-agentic-coding]] | v90 · 04 Agentic Coding | v90-ki-agenten/ · PDF S. 111–127 | 1652 | 1 mermaid |
### Übung 1 — Erste Schritte mit Git und GitHub

| Notiz | Kapitel | Quelle | Wörter | Diagramme |
| --- | --- | --- | ---: | --- |
| [[ue01-00-ueberblick]] | ue01 · Überblick | ue01-git-github/ · 02_uebungen/ue01-git-github/seite.html | 510 |  |
| [[ue01-01-grundlagen-versionsverwaltung]] | ue01 · Grundlagen | ue01-git-github/ · 02_uebungen/ue01-git-github/seite.html | 562 |  |
| [[ue01-02-aufgaben]] | ue01 · Aufgaben | ue01-git-github/ · 02_uebungen/ue01-git-github/seite.html | 1449 |  |
| [[ue01-03-loesungsskizze]] | ue01 · Lösungsskizze | ue01-git-github/ · 02_uebungen/ue01-git-github/seite.html | 646 | 1 mermaid |
### Übung 2 — Das Projektmodell am Fall

| Notiz | Kapitel | Quelle | Wörter | Diagramme |
| --- | --- | --- | ---: | --- |
| [[ue02-00-ueberblick]] | ue02 · Überblick | ue02-projektmodell/ · 02_uebungen/ue02-projektmodell/seite.html | 640 |  |
| [[ue02-01-aufgaben]] | ue02 · Aufgaben | ue02-projektmodell/ · 02_uebungen/ue02-projektmodell/seite.html | 1406 |  |
| [[ue02-02-loesungsskizze]] | ue02 · Lösungsskizze | ue02-projektmodell/ · 02_uebungen/ue02-projektmodell/seite.html | 939 | 2 mermaid |
### Übung 3 — Anforderungen an den Terminplaner

| Notiz | Kapitel | Quelle | Wörter | Diagramme |
| --- | --- | --- | ---: | --- |
| [[ue03-00-ueberblick]] | ue03 | ue03-anforderungen/ · 02_uebungen/ue03-anforderungen/seite.html | 544 |  |
| [[ue03-01-aufgaben]] | ue03 · Aufgaben | ue03-anforderungen/ · 02_uebungen/ue03-anforderungen/seite.html | 1160 |  |
| [[ue03-02-loesungsskizze]] | ue03 · Lösungsskizze | ue03-anforderungen/ · 02_uebungen/ue03-anforderungen/seite.html | 965 | 1 mermaid |
### Übung 4 — Einen Coding Agent einrichten

| Notiz | Kapitel | Quelle | Wörter | Diagramme |
| --- | --- | --- | ---: | --- |
| [[ue04-00-ueberblick]] | ue04 | ue04-coding-agent/ · 02_uebungen/ue04-coding-agent/seite.html | 599 |  |
| [[ue04-01-aufgaben]] | ue04 · Aufgaben | ue04-coding-agent/ · 02_uebungen/ue04-coding-agent/seite.html | 1572 |  |
| [[ue04-02-loesungsskizze]] | ue04 · Lösungsskizze | ue04-coding-agent/ · 02_uebungen/ue04-coding-agent/seite.html | 790 | 1 mermaid |
### Übung 5 — Skills und Werkzeuge für Agenten

| Notiz | Kapitel | Quelle | Wörter | Diagramme |
| --- | --- | --- | ---: | --- |
| [[ue05-00-ueberblick]] | ue05 | ue05-skills-werkzeuge/ · 02_uebungen/ue05-skills-werkzeuge/seite.html | 566 |  |
| [[ue05-01-aufgaben]] | ue05 · Aufgaben | ue05-skills-werkzeuge/ · 02_uebungen/ue05-skills-werkzeuge/seite.html | 2820 |  |
| [[ue05-02-loesungsskizze]] | ue05 · Lösungsskizze | ue05-skills-werkzeuge/ · 02_uebungen/ue05-skills-werkzeuge/seite.html | 1176 | 2 mermaid |
### Übung 6 — Modellieren von Hand und mit dem Agenten

| Notiz | Kapitel | Quelle | Wörter | Diagramme |
| --- | --- | --- | ---: | --- |
| [[ue06-00-ueberblick]] | ue06 | ue06-modellierung/ · 02_uebungen/ue06-modellierung/seite.html | 799 |  |
| [[ue06-01-aufgaben]] | ue06 · Aufgaben | ue06-modellierung/ · 02_uebungen/ue06-modellierung/seite.html | 2383 | 1 mermaid |
| [[ue06-02-loesungsskizze]] | ue06 · Lösungsskizze | ue06-modellierung/ · 02_uebungen/ue06-modellierung/seite.html | 1515 | 2 plantuml, 2 mermaid |
## Übungen

Jede Übung hat drei Notizen: den Überblick, die Aufgaben im Wortlaut mit Abgabe und eine Lösungsskizze. Die Aufgabentexte stammen aus `02_uebungen/ueXX/seite.html`, die Abgabestruktur aus dem Repository. Die Lösungsskizzen sind eigene Ausarbeitungen, keine Musterlösungen des Kurses, sie tragen diesen Hinweis als Callout und bleiben bei den Fällen und Begriffen des Materials.

## Quellen

Die 79 Notizen unter `quellen/` sind aus `04_quellen/` übernommen. Dort liegen die Kopfnotizen, die die Kursseite je externer Quelle führt: URL, Wozu, verlinkt von und die Abschnitte, in denen der Link steht. Diese Angaben sind unverändert übernommen, ergänzt um Frontmatter und einen Verweis zurück. Einen Volltext der externen Seiten gibt es im Material nicht, die Notizen behaupten also nichts über deren Inhalt. Die Gesamtliste steht in [[quellen-index]].

Die Dateinamen sind die der Vorlage, damit die Zuordnung zu `04_quellen/` ohne Nachschlagen gelingt. Beispiel: `quellen/03_martinfowler.com.md` stammt aus `04_quellen/03_martinfowler.com.md`.

## Rekonstruierte Diagramme

Die Foliensätze enthalten Diagramme nur als gerenderte Bilder. Im HTML der Kursseite steckt kein PlantUML- oder Mermaid-Quelltext, eine Suche über `00_site/` findet nur Erwähnungen der Formate, keine Quellen. Jedes Diagramm in diesem Vault ist deshalb aus den Beschriftungen der jeweiligen Folie neu gezeichnet: Klassen- und Akteursnamen, Zustände, Kanten, Beschriftungen. Die betroffenen Notizen nennen die Folien, aus denen sie gebaut sind.

Das gilt besonders für die Zustandsmodelle in [[v04-06-zustandsdiagramme]], den Ausleihvorgang in [[v04-04-aktivitaetsdiagramme]], die Bausteinsicht in [[v05-03-sichten-der-architektur]] und den Agentenkreislauf in [[v90-01-vom-chatbot-zum-ki-agenten]]. Die Diagramme sind Text und in Obsidian lesbar, sie sind aber keine Kopie der Originalgrafik.

## Was nicht zu einer Notiz wurde

| Befund | Wo | Warum |
| --- | --- | --- |
| Vier Verständnisfragen mit Ankreuzfeldern | V01, PDF S. 13–24 | Im PDF ist nur die Zahl der Kreuze lesbar, nicht welche Felder angekreuzt sind. In [[v01-01-was-software-ist]] als Warnung vermerkt, statt eine Zuordnung zu erfinden |
| Zwei Diagramm-Grafiken (Marktvolumen, Objektcodebefehle) | `01_vorlesungen/v01-einfuehrung/chart-*.png` | Liegen nur als Bild vor. Die zugehörigen Zahlen stehen in den Foliennotizen und sind dort übernommen |
| Demo-Oberflächen der Agenten | V90, PDF S. 55–78 | Screenshots ohne Textschicht. Als Beschreibung und Mermaid-Skizze wiedergegeben, nicht als Bild |
| Volltexte der externen Quellen | `04_quellen/` | Phase 1 hat nur Kopfnotizen gesichert. Die Quellennotizen geben deshalb nur URL, Zweck und Fundstelle wieder |
| Einzelabgaben der Kommilitonen | `03_repo_material/.../ue0X/<name>/` und `ue01/steckbriefe/` | Rund 900 Dateien fremder Abgaben. Erfasst ist die Aufgabe und die Abgabestruktur, nicht der Inhalt fremder Lösungen |
| Prüfungsform, Punkte, Hilfsmittel | gesamtes Material | Wird nirgends genannt. [[pruefungsvorbereitung]] sagt das ausdrücklich |
| Begriffe SOLID, MVC, Observer, Dependency Injection | gesamtes Material | Kein Treffer in Foliensätzen, Notizen und Übungen. Nicht definiert, sondern am Ende von [[glossar]] als Lücke benannt |

## Prüfung des Vaults

Geprüft am 2026-12-06 mit einem eigenen Skript über alle Markdown-Dateien:

- Frontmatter: alle Dateien beginnen mit `---` und tragen `title`, `chapter`, `kind`, `source`, `tags`, `updated`.
- Wikilinks: jeder Link zeigt auf eine vorhandene Datei, geprüft über den Dateinamen ohne Endung. Link-Aliase und Tabellen-Links mit `\|` werden dabei aufgelöst.
- Inhalt: keine Notiz ist leer, jede hat eine Überschrift und mindestens einen Absatz.
- Codeblöcke: alle Codezäune sind paarig, jede PlantUML-Datei hat `@startuml` und `@enduml`.
