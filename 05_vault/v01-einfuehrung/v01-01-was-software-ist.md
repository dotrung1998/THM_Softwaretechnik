---
title: "Was Software ist"
chapter: "v01 · 01 Was Software ist"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v01-einfuehrung/ · PDF S. 4–24"
tags: [vorlesung/v01, thema/softwarebegriff, thema/komplexitaet]
updated: 2026-12-06
---

# Was Software ist

> [!note] Worum es geht
> Der Abschnitt klärt zuerst den Begriff Software mit drei Definitionen aus der Literatur. Danach trennt er Systemsoftware von Anwendungssoftware und führt softwareintensive Systeme ein. Zum Schluss ordnet er Anwendungen nach sechs Arten von Komplexität.

## Einstieg

Die Vorlesung beginnt mit einer scherzhaften Definition, die als Merkhilfe taugt.

> [!quote] Carsten Lucke, S. 5
> Software ist alles, was nicht kaputt geht, wenn man Cola darüber verschüttet.

Danach steht die offene Frage im Raum: Wie würden Sie den Begriff Software definieren? Die Antwort liefert die nächste Folie.

## Drei Definitionen aus der Literatur

Alle drei Definitionen sind nach Balzert (2009, S. 3) zitiert.

| Quelle | Definition |
| --- | --- |
| Brockhaus 1988 `[Broc88]` | Sammelbezeichnung für Programme, die für den Betrieb von Rechensystemen zur Verfügung stehen, einschließlich der zugehörigen Dokumentation |
| Hesse et al. 1984 `[HKL+84, S. 204]` | Menge von Programmen oder Daten zusammen mit begleitenden Dokumenten, die für ihre Anwendung notwendig oder hilfreich sind |
| ANSI/IEEE 1983 `[ANSI83, S. 31]` | Computer programs, procedures, rules, and possibly associated documentation and data pertaining to the operation of a computer system |

> [!tip] Merksatz
> Software ist ein umfassenderer Begriff als Programm. Zu ihr gehören immer auch eine Dokumentation und eventuell zugehörige Daten.

> [!warning] Häufiger Fehler
> „Software“ mit „Programm“ gleichzusetzen. Wer nur den Code betrachtet, lässt Dokumentation und Daten weg, und genau die machen einen Teil der Schwierigkeit aus.

## Systemsoftware und Anwendungssoftware

Die Vorlesung trennt zwei große Klassen und nennt die Abgrenzung nach Balzert (2009, S. 4–5).

### Systemsoftware

Systemsoftware, auch Basissoftware genannt, ist für eine Computer-Plattform, eine spezielle Hardware oder eine Hardwarefamilie entwickelt. Sie ermöglicht oder erleichtert den Betrieb und die Wartung dieser Hardware.

- Eine Plattform ist durch den verwendeten Prozessortyp und das eingesetzte Betriebssystem gekennzeichnet.
- Zur Systemsoftware zählt immer das Betriebssystem.
- In der Regel kommen Compiler, Datenbanken, Kommunikationsprogramme und spezielle Dienstprogramme hinzu.

### Anwendungssoftware

Anwendungssoftware, auch Applikationssoftware genannt, löst Aufgaben des Anwenders mit Hilfe eines Computersystems. Sie setzt in der Regel auf der Systemsoftware der verwendeten Hardware auf oder benutzt sie für die eigenen Aufgaben.

> [!note] Zusammenhang
> Anwendungssoftware, Systemsoftware und Hardware bilden zusammen ein Computersystem.

```mermaid
graph TD
    A[Anwendungssoftware] --> B[Systemsoftware]
    B --> C[Hardware]
    A -.nutzt.-> B
```

## Software-intensive Systeme

Eine wichtige wirtschaftliche Bedeutung haben heute softwareintensive Systeme.

- In einem softwareintensiven oder softwarebasierten System werden wesentliche Eigenschaften durch die eingebettete Software realisiert.
- Im Gegensatz zu reinen Softwarelösungen ist die Software hier nur ein, wenn auch wichtiger, Systembestandteil.

Beispiele aus dem Abschnitt zur Komplexität der Systemumgebung: Flugzeugsteuerungen, Radaranlagen, Kraftwerkssteuerungen.

## Komplexitätsarten von Anwendungen

Sechs Arten von Komplexität strukturieren die folgenden Folien (Balzert 2009, S. 6–7).

| Komplexitätsart | Kennzeichen | Beispiele |
| --- | --- | --- |
| Funktionen | eine Vielzahl von Funktionen | Textverarbeitung, DTP-Systeme, integrierte Büroprogramme mit über 700 Funktionen |
| Daten | eine Vielzahl von Datenstrukturen oder sehr komplexe Datenstrukturen | Datenbanksysteme |
| Algorithmen | komplexe numerische Berechnungen | im Text nicht näher benannt |
| Zeitabhängiges Verhalten | nebenläufige Prozesse, gegenseitiger Ausschluss, Synchronisation, definierte Zeitbedingungen | Betriebssysteme, verteilte Systeme, Prozesssteuerungen |
| Systemumgebung | Einbettung in andere Systeme, Zusammenwirken von Softwaresystem und Gesamtsystem | Flugzeugsteuerungen, Radaranlagen, Kraftwerkssteuerungen |
| Benutzungsoberfläche | komplexe Interaktion zwischen Benutzer und Computersystem | CAD- und CASE-Systeme, Spiele, Büroanwendungen, moderne Web-Anwendungen |

### Die Abfrage im Hörsaal

Zu vier Anwendungsklassen fragt die Vorlesung, welche Komplexitätsarten die Teilnehmer:innen vermuten. Die Folien zeigen das Sechser-Raster mit angekreuzten Feldern und einer Zahl daneben.

| Anwendungsklasse | Angekreuzte Felder laut Folie |
| --- | --- |
| Administrative, kaufmännische, betriebswirtschaftlich orientierte Software | 2 Kreuze |
| Technisch-wissenschaftliche Software | 2 Kreuze |
| Softwareintensive Systeme | 3 Kreuze |
| GUI-intensive Software | 1 Kreuz |

> [!warning] Grenze der Quelle
> Aus dem PDF ist nur die Anzahl der Kreuze lesbar, nicht welche Felder angekreuzt sind. Die Zuordnung zu einzelnen Komplexitätsarten lässt sich daraus nicht belegen. Wer die Auflösung braucht, sieht sie in der Vorlesung oder im Foliensatz.

## Prüfungsrelevant

- Software umfasst Programme, Dokumentation und Daten. Drei Definitionen mit Quellenangabe nennen können.
- Unterschied Systemsoftware und Anwendungssoftware, inklusive der Definition von Plattform.
- Softwareintensive Systeme: wesentliche Eigenschaften entstehen durch eingebettete Software.
- Die sechs Komplexitätsarten mit je einem Beispiel.
- Der Abschnitt liefert das Vokabular für die Frage, warum Software schwer zu entwickeln ist. Siehe [[v01-02-charakteristika-von-software|Charakteristika von Software]].

## Quelle

- Foliensatz: `01_vorlesungen/v01-einfuehrung/v01-einfuehrung.pdf`, S. 4–24
- Foliennotizen: `01_vorlesungen/v01-einfuehrung/notizen.html`
- Zurück zum Überblick: [[v01-00-ueberblick|V01 · Überblick]]
