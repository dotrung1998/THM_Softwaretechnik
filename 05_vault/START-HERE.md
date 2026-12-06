---
title: "START HERE — Softwaretechnik THM"
chapter: "00 · Einstieg"
kind: index
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ · Kursübersicht, Foliensätze, Übungsblätter"
tags: [index, moc, softwaretechnik]
updated: 2026-12-06
---

# START HERE — Softwaretechnik THM

Dieser Vault enthält den ganzen Kurs **Softwaretechnik** von Prof. Dr. Carsten Lucke, THM, Campus Friedberg, Fachbereich MND, Kurs `thm_wk-1208`. Sechs Vorlesungen, sechs Übungen und die externen Quellen der Kursseite, aufbereitet als Notizen mit Frontmatter, Wikilinks und Diagrammen als Text.

Die Notizen sind aus dem Offline-Material gebaut, das in `/Applications/THM_Softwaretechnik` liegt: die Foliensätze als PDF (`01_vorlesungen/`), die Foliennotizen der Website (`notizen.html`), die Übungsblätter (`02_uebungen/`), das Übungs-Repository (`03_repo_material/`) und die Quellennotizen (`04_quellen/`). Jede Notiz nennt im Frontmatter ihre Quelle mit Seitenbereich oder Datei. Wo etwas nicht im Material steht, steht es auch nicht in der Notiz. Die Herkunft jeder einzelnen Notiz ist in [[changelog]] nachzulesen.

## Wie der Kurs gebaut ist

Der Kurs folgt dem Projektmodell, das V02 einführt. Die Vorlesungen laufen die Phasen entlang.

```mermaid
flowchart LR
  A[Studie] --> B[Systemspezifikation]
  B --> C[Systemkonstruktion]
  C --> D[Implementierung]
  D --> E[Systemintegration und Systemeinführung]
  E --> F[Wartung]
```

V02 erklärt das Modell. V03 füllt die Systemspezifikation. V04 liefert die Notation für die Modelle. V05 behandelt die Systemkonstruktion. V01 und V90 rahmen das Ganze: die Einführung in die Disziplin und ein Exkurs zu KI-Agenten.

## Vorlesungen

| Vorlesung | Thema | Folien | Notizen |
| --- | --- | ---: | ---: |
| [[v01-00-ueberblick\|V01 — Einführung]] | Was Software ist, warum sie schwer zu bauen ist, was Softwaretechnik leistet | 61 | 8 |
| [[v02-00-ueberblick\|V02 — Projektmodell]] | Projektbegriff, Struktur des Vorgehens, Rollen, sechs Phasen, Stufen und Iterationen | 82 | 7 |
| [[v03-00-ueberblick\|V03 — Systemspezifikation]] | Definition und Ziele, Methoden, Requirements Engineering, Bausteine der Spezifikation | 199 | 13 |
| [[v04-00-ueberblick\|V04 — Modellierung mit UML]] | Modellbegriff, Use-Case-, Aktivitäts-, Klassen- und Zustandsdiagramme, Werkzeuge | 187 | 8 |
| [[v05-00-ueberblick\|V05 — Softwarearchitektur]] | Architekturbegriff, Komponenten, Sichten, Prinzipien, Muster, arc42 | 105 | 7 |
| [[v90-00-ueberblick\|V90 — KI-Agenten]] | Vom Chatbot zum Agenten, Demos, Coding Agents, Agentic Coding | 129 | 5 |

## Übungen

| Übung | Thema | Abgabe | Notizen |
| --- | --- | --- | ---: |
| [[ue01-00-ueberblick\|Ü01 — Git und GitHub]] | Fork, Clone, Commit, Push, Pull Request | `steckbriefe/<benutzername>.md` | 4 |
| [[ue02-00-ueberblick\|Ü02 — Projektmodell am Fall]] | Gesprächsnotiz, Phasenplan, Spezifikationsgliederung | `ue02/<benutzername>/` | 3 |
| [[ue03-00-ueberblick\|Ü03 — Anforderungen]] | Stakeholder, Systemkontext, Anforderungen schreiben | `ue03/<benutzername>/` | 3 |
| [[ue04-00-ueberblick\|Ü04 — Coding Agent]] | Agent einrichten und eine Sitzung dokumentieren | `einrichtung.md`, `sitzung.md` | 3 |
| [[ue05-00-ueberblick\|Ü05 — Skills und Werkzeuge]] | Skill schreiben, Werkzeug anbinden | keine Einreichung | 3 |
| [[ue06-00-ueberblick\|Ü06 — Modellierung]] | Vier UML-Diagramme, von Hand und mit dem Agenten | `ue06/<benutzername>/` | 3 |

## Lernen und Nachschlagen

| Notiz | Was drin steht |
| --- | --- |
| [[glossar]] | Die Begriffe des Kurses von Anforderung bis Zustandsdiagramm, je mit Verweis auf die Notiz |
| [[pruefungsvorbereitung]] | Die Kernpunkte je Vorlesung, gesammelt aus den Abschnitten „Prüfungsrelevant“ |
| [[changelog]] | Woher jede Notiz stammt, was rekonstruiert wurde und was im Material fehlt |
| [[quellen-index]] | Alle 79 externen Quellen der Kursseite, nach Vorlesung und Übung sortiert |

## Konventionen dieses Vaults

Jede Notiz trägt sechs Frontmatter-Felder.

| Feld | Inhalt |
| --- | --- |
| `title` | Der Titel, wie er als Überschrift steht |
| `chapter` | Vorlesung oder Übung plus Abschnitt, etwa `v03 · 03 Requirements Engineering` |
| `kind` | `vorlesung`, `uebung`, `quelle`, `index` oder `glossar` |
| `source` | Kurs-URL und PDF-Seitenbereich, bei Übungen die Seite und die Repo-Datei |
| `tags` | `vorlesung/vXX` oder `uebung/ueXX` plus ein bis drei `thema/...` |
| `updated` | Datum der letzten Änderung, Format `YYYY-MM-DD` |

Dateinamen beginnen mit dem Kurskürzel, damit Wikilinks eindeutig bleiben: `v03-07-bausteingruppe-daten.md`, `ue06-01-aufgaben.md`. Die `00-ueberblick`-Notiz eines Ordners ist sein Index.

## Diagramme

Alle UML-Diagramme stehen als ```plantuml, alle Ablauf- und Strukturbilder als ```mermaid im Text. Die PDF-Foliensätze enthalten nur gerenderte Bilder, im HTML der Kursseite steckt kein PlantUML- oder Mermaid-Quelltext. Die Diagramme sind deshalb aus den Beschriftungen der jeweiligen Folie rekonstruiert. Das ist in [[changelog]] vermerkt, und jede betroffene Notiz nennt die Folien, aus denen sie gebaut ist.

## Lesereihenfolge für die Prüfungsvorbereitung

1. [[pruefungsvorbereitung]] für den Überblick über alle sechs Vorlesungen.
2. Die `00-ueberblick`-Notiz der Vorlesung, die als nächstes dran ist.
3. Die Abschnitte „Prüfungsrelevant“ am Ende jeder Notiz.
4. [[glossar]] für die Begriffe, die noch nicht sitzen.
