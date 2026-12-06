---
title: "Phasen und Ergebnisse"
chapter: "v02 · 03"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v02-projektmodell/ · PDF S. 46–72"
tags: [vorlesung/v02, thema/phasen, thema/ergebnisse]
updated: 2026-12-06
---

# Phasen und Ergebnisse

> [!note] Worum es geht
> Die sechs Phasen werden einzeln durchgegangen, jede mit ihren Aktivitäten und ihrem Ergebnisdokument. Am Ende steht die Abgrenzung von Projekt, Auftrag und Angebot.

## Die Phasen über Zeit und Teamgröße

Die Folie ordnet die Phasen nicht als Kette, sondern als Verlauf über Zeit und Teamgröße [Siedersleben, 2003, S. 9–10, PDF S. 47]:

> Die Phasen der Projektdurchführung stellen keine strikte zeitliche Reihenfolge dar. Vielmehr überlappen sich die Phasen und haben wechselseitige Einflüsse aufeinander.

```mermaid
flowchart LR
    S[Studie] --> SP[Systemspezifikation] --> SK[Systemkonstruktion] --> I[Implementierung] --> IE[Integration und Einführung]
    IE --> W[Wartung]
    S -.->|Überlappung| SP
    SP -.->|Überlappung| SK
    SK -.->|Überlappung| I
```

> [!tip] Merksatz
> Die Teamgröße hat ihren Gipfel in der Implementierung. Von der Studie bis zur Spezifikation ist das Team klein und fachlich geprägt.

## Phase 1 · Studie

Leitfrage: Wo ist das Problem? Die Studie soll Ordnung ins Chaos bringen [Siedersleben, 2003, S. 10–11].

| Nr. | Aktivität | Inhalt auf der Folie |
| --- | --- | --- |
| 01 | Analyse der IST-Situation | Anwendungslandschaft, fachliche Funktionen, Probleme, Schwachstellen, aber auch positive Aspekte |
| 02 | Anforderungen | Ziele, Funktionalität und deren Nutzen |
| 03 | Lösungsvarianten | Technische und fachliche Varianten, Vor- und Nachteile, Kosten-/Nutzenbewertung |
| 04 | Empfehlung | Auswahl unter den Varianten |
| 05 | Vorschlag eines Projektplans | Aufwandsschätzung, Meilensteinplan, Mitarbeitergebirge, Übergangsstrategie und daraus abgeleitet Möglichkeiten der Stufung |

Ergebnis der Studie ist ein Dokument entlang dieser Gliederung, auch Lastenheft genannt.

> [!warning] Typische Stolperfalle
> Die Studie liefert eine Empfehlung und einen Planvorschlag, noch keine Lösung. Wer hier schon spezifiziert, hat den Zweck der Phase verfehlt.

## Phase 2 · Systemspezifikation

Leitfrage: Was soll das System leisten? Das wird im Rahmen der Systemspezifikation zusammen mit dem Fachbereich geklärt. Ergebnisdokument ist ein Fachkonzept, auch Feinkonzept oder Pflichtenheft genannt. Es enthält eine detaillierte, konsistente, vollständige und nachvollziehbare Beschreibung der fachlichen Anforderungen [Siedersleben, 2003, S. 11–12].

Bestandteile des Fachkonzepts:

- Geschäftsprozesse
- Anwendungsfälle (use cases)
- Benutzerschnittstelle
- Objektmodell (Daten-/Funktionenmodell)
- Nachbarsysteme (Schnittstellen)

Im Rahmen der Spezifikation wird oftmals auf die Unified Modeling Language (UML) zurückgegriffen. Wie das im Einzelnen aussieht, behandeln [[v03-00-ueberblick|V03]] und [[v04-00-ueberblick|V04]].

### Von der Anforderung zur Spezifikation

Die Folie stellt zwei Denkweisen gegenüber [Siedersleben, 2003, S. 11–12, PDF S. 50].

| Seite | Denkt | Beispiel | Anspruch |
| --- | --- | --- | --- |
| Fachbereich | fachlich | „Ein Kunde kann mehrere Bestellungen aufgeben.“ | verständlich, lesbar, in der Begrifflichkeit des Fachbereichs |
| IT-Projektteam | technisch | Kunde 1 zu * Bestellungen | präzise, konsistent, redundanzfrei, oft in Modellierungssprachen wie UML |

Zwischen beiden steht das Abstimmen und Präzisieren. Die Bestandteile der Spezifikation verteilen sich auf dieses Spektrum: fachliche Erläuterungen und Anwendungsfälle sind eher sprachlich und für den Fachbereich gedacht. Objektmodell und Nachbarsystem-Schnittstelle sind eher formal und für das IT-Projektteam gedacht. Die Benutzerschnittstelle liegt dazwischen.

> [!tip] Merksatz
> Spezifikation ist Übersetzungsarbeit. Dasselbe System wird einmal in der Sprache des Fachbereichs und einmal in der Sprache des IT-Teams beschrieben.

## Phase 3 · Systemkonstruktion

Der Fokus liegt auf dem WIE der softwaretechnischen Umsetzung. Die Systemkonstruktion liegt zwischen Spezifikation und Implementierung [Siedersleben, 2003, S. 12–14].

> Die Spezifikation legt die Fachlichkeit der Anwendung fest, die Konstruktion beschreibt die späteren Systembestandteile und deren Zusammenspiel.

Die Phase gliedert sich in zwei Hauptteile.

| Teil | Inhalt auf der Folie |
| --- | --- |
| Technische Konstruktion | Konstruktion der grundlegenden, allen Komponenten gemeinsamen Struktur. „Ablaufumgebung“ für die fachlichen Komponenten (Dialoge, Batch-Programme, Systemschnittstellen). Auswahl der technischen Infrastruktur und Festlegung der technischen Architektur. Nutzung von technischen Standardarchitekturen (für DB-Zugriff, GUI). Wann immer möglich: Erstellung eines technischen Prototyps. |
| Anwendungskonstruktion | Definition der konkreten anwendungsspezifischen Bestandteile des Systems (fachliche SW-Architektur). Zunächst Zerlegung des Systems in Anwendungskomponenten und Schnittstellen zwischen den Komponenten. Später Gestaltung des „Innenlebens“ der fachlichen Komponenten, also Außensicht und Innensicht. Die Innensicht vor Beginn der Implementierung ist nicht immer sinnvoll, wichtig sind aber die Schnittstellen zwischen den Komponenten. |

```mermaid
flowchart LR
    SP[Systemspezifikation] --> TC[Technische Konstruktion]
    SP --> AK[Anwendungskonstruktion]
    TC --> I[Implementierung]
    AK --> I
```

> [!note] Einordnung
> Die Systemkonstruktion ist der Stoff von [[v05-00-ueberblick|V05]]. Dort geht es um Architektur, Sichten, Prinzipien und Muster.

## Phase 4 · Implementierung

Die Komponenten des Systems werden programmiert und getestet. Das Team ist am größten [Siedersleben, 2003, S. 14–15].

- Eine durchdachte Planung mit Zwischenzielen ist unabdingbar. Die Reihenfolge spielt eine Rolle, Stichwort Interdependenzen zwischen Komponenten.
- Verantwortung: Der Programmierer ist für seine Komponenten verantwortlich.
- Schnittstellen: Schon jetzt wird gegen die Komponentenschnittstellen aus der Phase Systemkonstruktion programmiert.
- Komponententest: Der Komponententest sollte jederzeit wiederholbar sein.

## Phase 5 · Systemintegration und Systemeinführung

Zusammenfügen der Komponenten zu einem lauffähigen (Teil-)System und dessen Einfügen in die Umwelt [Siedersleben, 2003, S. 15–16].

| Schritt | Inhalt auf der Folie |
| --- | --- |
| Integrationstest durchführen | Führt mehrere Komponenten zusammen und überprüft deren Funktionen anhand von spezifizierten Testfällen. |
| Systemtest durchführen | Unter Federführung des Qualitätsbeauftragten wird das System als Ganzes wiederum gegen Testfälle überprüft. |
| (Teil-)System ausliefern | Übergabe in die Zielumgebung. |
| Abnahmetest durchführen | Erfolgt immer in der Verantwortung des Auftraggebers: Überprüfung der Installierbarkeit in der Zielumgebung und Wiederholung des Systemtests. |
| Probebetrieb, Einführung | Betrieb des Systems beim Kunden. |

```mermaid
flowchart LR
    IT[Integrationstest] --> ST[Systemtest] --> AU[Auslieferung] --> AB[Abnahmetest] --> PB[Probebetrieb und Einführung]
```

Drei Hinweise ergänzen die Kette [PDF S. 63]:

- Mitarbeit des Kunden ist vertrauensbildend und wünschenswert, zum Beispiel Testdaten oder Ressourcen.
- Auf allen Testebenen erfolgt eine Protokollierung von Fehlern.
- Die erfolgreiche Abnahme ist zugleich auch ein juristischer Akt.

> [!warning] Typische Stolperfalle
> Der Abnahmetest ist kein zweiter Systemtest des Teams. Er liegt in der Verantwortung des Auftraggebers und prüft die Installierbarkeit in der Zielumgebung.

## Phase 6 · Wartung

Die Wartungsphase beginnt nach der Einführung des Systems [Siedersleben, 2003, S. 16–17].

- In der Regel gibt es eine Vereinbarung mit dem Kunden über die Anzahl betreuender Mitarbeiter.
- Auch die Wartungsphase wird als Projekt geführt, mit fixem Beginn und fixem Ende.
- Abschätzung und Bearbeitung einzelner Aufgaben, Budgetkontrolle durch den Projektmanager.

Bestandteile der Phase Wartung:

- Fehlerbeseitigung
- Technische Anpassungen an der Software, zum Beispiel Performance-Optimierung
- Neue oder erweiterte Funktionen, sogenannte Change Requests
- Beratung des Fachbereichs
- Anwenderbetreuung, also Helpdesk, Hotline und 1st-Level-Support

## Projekt, Auftrag, Angebot

Die Folie trennt drei Begriffe, die im Alltag oft zusammenfallen [Siedersleben, 2003, S. 6].

| Begriff | Abgrenzung |
| --- | --- |
| Projekt | Spannt stets den Bogen vom Start bis zum produktiven System und umfasst alle genannten Phasen. |
| Auftrag | Beauftragung und vertragliche Vereinbarung erfolgen abschnittsweise. Unterschiedliche Aufträge können durchaus unterschiedlichen Auftragnehmern erteilt werden. |
| Angebot | Grundlage jeder Beauftragung. Enthält die Definition der Aufgaben, die zu erstellenden Ergebnisse, den Zeitrahmen und den erwarteten Aufwand. |

> [!tip] Merksatz
> Ein Projekt kann aus mehreren Aufträgen bestehen, und jeder Auftrag beginnt mit einem Angebot. Es ist gute Sitte, jeden Auftrag mit einem Kick-off zu beginnen und mit einem Touchdown zu beschließen.

## Prüfungsrelevant

- Sechs Phasen mit Leitfrage und Ergebnisdokument, besonders Studie als Lastenheft und Systemspezifikation als Fachkonzept oder Pflichtenheft.
- Die fünf Aktivitäten der Studie in der richtigen Reihenfolge.
- Die fünf Bestandteile des Fachkonzepts.
- Die zwei Hauptteile der Systemkonstruktion und was in jeden gehört.
- Die fünf Schritte von Integration und Einführung, mit Verantwortung für Systemtest und Abnahmetest.
- Die fünf Bestandteile der Wartung.
- Projekt, Auftrag und Angebot voneinander abgrenzen.

## Quelle

- Foliensatz: `01_vorlesungen/v02-projektmodell/v02-projektmodell.pdf`, S. 46–72
- Foliennotizen: `01_vorlesungen/v02-projektmodell/notizen.html`
- [[v02-00-ueberblick|Überblick V02]] · [[v02-03-beteiligte-und-rollen|Beteiligte und ihre Rollen]] · [[v02-05-stufen-und-iterationen|Stufen und Iterationen]]
