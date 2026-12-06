---
title: "Abläufe und Funktionen — F1 bis F3"
chapter: "v03 · 04 Bausteine der Spezifikation"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v03-systemspezifikation/ · PDF S. 75–86"
tags: [vorlesung/v03, thema/bausteine, thema/use-case]
updated: 2026-12-06
---

# Abläufe und Funktionen — F1 bis F3

> [!note] Worum es geht
> Die Bausteingruppe, die beschreibt, was im Unternehmen geschieht und was das System dazu beiträgt. Sie hat drei Stufen: Geschäftsprozess, Anwendungsfall, Anwendungsfunktion.

## F1 · Geschäftsprozesse

> [!tip] Definition
> Jeder Geschäftsprozess ist eine zeitliche und logische Folge von Arbeitsschritten (Aktivitäten), die materielle oder immaterielle Dinge erstellen, manipulieren oder weitergeben. Daran können Menschen und Maschinen mitwirken. Jeder Geschäftsprozess beschreibt also einen Ablauf der realen Geschäftswelt, unabhängig von jeder DV-Unterstützung. (Siedersleben, 2003, S. 52)

Das Beispiel der Vorlesung ist der Geschäftsprozess »Kfz-Schaden regulieren«, von der Schadenmeldung bis zur Zahlung. Die Bahnen ordnen jede Aktivität einem Akteur zu.

```mermaid
flowchart LR
    subgraph K["Kunde"]
        A1["Schaden melden<br/>Telefon"]
    end
    subgraph V["Versicherung"]
        A2["Schaden aufnehmen<br/>Schadensystem"]
        A3["Deckung prüfen<br/>Schadensystem"]
        A4["Gutachter beauftragen<br/>Schadensystem"]
        A7["Rechnung prüfen<br/>Schadensystem"]
        A8["Zahlung anweisen<br/>Zahlungsverkehr"]
    end
    subgraph G["Gutachter"]
        A5["Fahrzeug begutachten<br/>Gutachter-Software"]
    end
    subgraph W["Werkstatt"]
        A6["Fahrzeug reparieren<br/>ohne DV"]
    end
    A1 --> A2 --> A3 --> A4 --> A5 --> A6 --> A7 --> A8
```

> [!warning] Das System ist nur ein Teil des Prozesses
> Von den acht Aktivitäten unterstützt das neue Schadensystem nur vier, und zwar an zwei getrennten Stellen. Dazwischen liegen Wochen, in denen der Fall beim Gutachter und in der Werkstatt ist. Zwei Akteure gehören gar nicht zum Unternehmen.

> [!warning] Das häufige Missverständnis
> Der Geschäftsprozess ist keine Aneinanderreihung der Anwendungsfälle des eigenen Systems. Wer ihn so aufschreibt, verliert die Akteure außerhalb, die Schritte ohne DV, die anderen Systeme und die Übergänge dazwischen. Die Anwendungsfälle folgen aus dem Prozess, nicht umgekehrt.

Zur Geschäftsprozessmodellierung nennt die Vorlesung fünf Elemente, unabhängig von der Notation:

- Akteure, also alle Beteiligten, Personen, Organisationseinheiten, Geschäftspartner, Kunden und DV-Systeme.
- Aktivitäten, aus denen der Prozess besteht.
- Dokumente, die Akteure im Rahmen von Aktivitäten erstellen.
- Datenablagen, also Dateien, Datenbanken, aber auch ein Aktenschrank.
- Datenflüsse zwischen Aktivität und Aktivität, Aktivität und Dokument sowie Datenablage und Aktivität.

> [!note] Vier essentielle Punkte nach Siedersleben
> Grafik allein genügt nicht, zu jedem Prozess gehören ein paar Seiten Erläuterung. Prozessmodelle sind keine Flussdiagramme, wer dabei programmiert, macht einen großen Fehler. Die Werkzeugunterstützung ist zweitrangig. Und Geschäftsprozesse sind nur ein erster Schritt, aus Entwicklersicht unvollständig und unpräzise, Programmrahmen daraus zu generieren ist nicht sinnvoll.

## F2 · Anwendungsfälle

> [!tip] Definition
> Anwendungsfälle verbinden das DV-System mit den Geschäftsprozessen. Die Menge der Anwendungsfälle definiert den Funktionsumfang des Systems. Jeder Anwendungsfall ist eine Folge von Interaktionen zwischen Akteuren und dem System, beschreibt das für den Anwender sichtbare Verhalten in seiner Sprache und aus seiner Sicht und liefert ein benutzbares Ergebnis. (nach Siedersleben, 2003, S. 53–55)

Im Beispiel ist das Ergebnis von »Schadenfall anlegen« der angelegte Schadenfall mit seiner Schadennummer. Damit kann die Sachbearbeitung weiterarbeiten. Wie das System das intern leistet, steht nicht im Anwendungsfall.

### Von Aktivitäten zu Anwendungsfällen

Der Übergang ist ein schöpferischer Akt und keinesfalls automatisierbar. Eine Aktivität ist in der Regel gröber als ein Anwendungsfall.

| Beobachtung | Beispiel |
| --- | --- |
| eine Aktivität zerfällt in mehrere Anwendungsfälle | die vier unterstützten Aktivitäten ergeben acht Anwendungsfälle, die Rechnungsprüfung allein drei: Rechnung erfassen, Rechnung prüfen, Zahlung freigeben |
| ein Anwendungsfall deckt mehrere Aktivitäten ab | »Schadenfall anlegen« erledigt Schaden aufnehmen und Deckung prüfen in einem Zug |
| Aktivitäten ohne DV oder in anderen Systemen | werden keine Anwendungsfälle dieses Systems |

### Wer einen Anwendungsfall auslöst

- im Dialog, im Zusammenspiel mit einem menschlichen Benutzer.
- im Batch, unter der Kontrolle eines Steuerprogramms.
- auf Veranlassung eines Nachbarsystems oder einer systemübergreifenden Steuerung.
- auf Veranlassung eines anderen Anwendungsfalls.

> [!tip] Kontextfrei
> Anwendungsfälle sind kontextfrei. Derselbe Anwendungsfall kann im Dialog, im Batch oder von einem Nachbarsystem gerufen werden. Die feinen Unterscheidungen der UML zwischen include und extend führen nach Siedersleben nur zur Verwirrung.

### Wie man Anwendungsfälle beschreibt

Ein Use-Case-Diagramm sagt nicht viel, noch mehr als bei den Geschäftsprozessen kommt es auf den Text an. Die vorgeschlagene Gliederung:

1. Vorbedingungen, Auslöser
2. Ablauf
3. alternative Abläufe, Erweiterungen, Sonderfälle
4. Ergebnis, Nachbedingungen
5. Nutzungshäufigkeit
6. Anforderungen an Performance, Parametrierbarkeit, Flexibilität, Berechtigung

> [!warning] Nutzungshäufigkeit ist keine Nebensache
> Ein Anwendungsfall, der zehnmal im Jahr durchgeführt wird, ist völlig anders zu behandeln als einer, der 10 000-mal am Tag anfällt.

> [!example] Größenordnung
> Ein mittleres Projekt hat etwa 30 Anwendungsfälle von im Mittel drei Seiten, zusammen rund 90 Seiten. Standard-Anwendungsfälle wie Anlegen, Ändern und Löschen (CRUD) beschreibt man einmal und verweist dann darauf.

### Die Schablone mit 17 Abschnitten

In einer Spezifikation erscheint die Schablone als eine Tabelle je Use Case. Nicht jeder Abschnitt trifft auf jeden Use Case zu.

| Nr. | Abschnitt | Inhalt |
| --- | --- | --- |
| 01 | Bezeichner | eindeutiger Bezeichner des Use Case |
| 02 | Name | eindeutiger Name für den Use Case |
| 03 | Autoren | Namen der Autoren der Beschreibung |
| 04 | Priorität | Wichtigkeit gemäß der verwendeten Priorisierungstechnik |
| 05 | Kritikalität | etwa Schadensausmaß bei Fehlverhalten |
| 06 | Quelle | Stakeholder, Dokument oder System |
| 07 | Verantwortlicher | der verantwortliche Stakeholder |
| 08 | Beschreibung | komprimierte Beschreibung |
| 09 | Auslösendes Ereignis | was den Use Case auslöst |
| 10 | Akteure | die beteiligten Akteure |
| 11 | Vorbedingung | was vor der Ausführung erfüllt sein muss |
| 12 | Nachbedingung | Zustand unmittelbar nach dem Hauptszenario |
| 13 | Ergebnis | die erzeugten Ausgaben |
| 14 | Hauptszenario | Beschreibung des Hauptszenarios |
| 15 | Alternativszenarien | Alternativen oder ihre auslösenden Ereignisse |
| 16 | Ausnahmeszenarien | Ausnahmen oder die auszulösenden Ereignisse |
| 17 | Qualitäten | Querbezüge zu Qualitätsanforderungen |

## F3 · Anwendungsfunktionen

> [!tip] Definition
> Anwendungsfälle sollen kurz, einfach und übersichtlich bleiben. Ist die Anwendung wirklich kompliziert, beschreibt man komplexe fachliche Algorithmen als Anwendungsfunktion außerhalb des Anwendungsfalls. (Siedersleben, 2003, S. 55)

Das Beispiel der Vorlesung ist die Deckungsprüfung. Drei Anwendungsfälle brauchen sie: beim Anlegen des Schadenfalls, vor der Beauftragung eines Gutachters und bei der Prüfung der Rechnung.

```mermaid
flowchart LR
    F2a["F2 Schadenfall anlegen"] -->|benutzt| F3["F3 Anwendungsfunktion<br/>Deckung prüfen"]
    F2b["F2 Gutachter beauftragen"] -->|benutzt| F3
    F2c["F2 Rechnung prüfen"] -->|benutzt| F3
    F3 --> R["Vertrag am Schadentag in Kraft?<br/>Beitrag bezahlt?<br/>Schadenart mitversichert?<br/>Selbstbeteiligung abziehen"]
```

> [!tip] Der Nutzen
> Steht die Prüfung in jedem Anwendungsfall, ist sie dreimal zu schreiben, zu prüfen und bei jeder Änderung der Bedingungen nachzuziehen. Früher oder später widersprechen sich die Fassungen. Als Anwendungsfunktion steht sie einmal da, die Anwendungsfälle verweisen darauf und bleiben kurz.

> [!warning] Was nicht hierher gehört
> Gemeint sind Algorithmen aus Sicht des Anwenders, also fachliche Regeln. Informatik-Algorithmen wie Suchen oder Sortieren gehören in die Systemkonstruktion.

> [!note] Keine Standardgliederung
> Eine Standardgliederung gibt es bewusst nicht. Anwendungsfunktionen sind oft schon anderswo beschrieben, in firmeneigenen Papieren, in Lehrbüchern oder in den Versicherungsbedingungen. Die Spezifikation verweist darauf und prüft diese Darstellungen aus DV-Sicht auf Konsistenz und Vollständigkeit.

## Prüfungsrelevant

- Die drei Stufen F1, F2, F3 mit je einer Definition unterscheiden.
- Aus vier unterstützten Aktivitäten acht Anwendungsfälle ableiten können, wie im Beispiel.
- Die vier Auslöser eines Anwendungsfalls nennen.
- Die sechs Punkte der Standardgliederung einer Use-Case-Beschreibung wiedergeben.
- Begründen, warum eine Anwendungsfunktion ausgelagert wird, Stichwort dreimal dieselbe Regel.

## Quelle

- Foliensatz: `01_vorlesungen/v03-systemspezifikation/v03-systemspezifikation.pdf`, S. 75–86
- Foliennotizen: `01_vorlesungen/v03-systemspezifikation/notizen.html`, Folie 37, 38, 41 und 42
- Vorher: [[v03-05-bausteine-der-spezifikation]], weiter: [[v03-07-bausteingruppe-daten]]
- Übung dazu: [[ue06-00-ueberblick]]
