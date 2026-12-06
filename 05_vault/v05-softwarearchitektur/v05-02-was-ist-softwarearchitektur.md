---
title: "Was ist Softwarearchitektur?"
chapter: "v05 · 01 Was ist Softwarearchitektur?"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v05-softwarearchitektur/ · PDF S. 16–29"
tags: [vorlesung/v05, thema/softwarearchitektur, thema/komponente]
updated: 2026-12-06
---

# Was ist Softwarearchitektur?

> [!note] Worum es geht
> Der Abschnitt gibt die Definition nach ISO/IEC/IEEE 42010, trennt Außensicht und Innensicht und führt den Komponentenbegriff mit seinen 5+1 Merkmalen ein.

## Definition nach ISO/IEC/IEEE 42010

> [!note] Definition (PDF S. 17)
> Softwarearchitektur ist die grundsätzliche Organisation eines Systems. Sie wird verkörpert durch dessen Komponenten, deren Beziehung zueinander und zur Umgebung sowie die Prinzipien, die für seinen Entwurf und seine Evolution gelten. (International Organization for Standardization 2019)

Drei Bestandteile stecken darin: die Komponenten, ihre Beziehungen und die Prinzipien. Der Bezug zur Umgebung und zur Evolution kommt hinzu.

Architektur unterstützt den Übergang von der Analyse zur Realisierung. Sie beschreibt eine Lösung und basiert auf Entwurfsentscheidungen. Eine Architekturbeschreibung kann Systeme aus verschiedenen Sichten zeigen, Stichwort Multiperspektivität (PDF S. 17).

```mermaid
flowchart LR
    A["Analyse<br/>Systemspezifikation"] --> B["Architektur<br/>Systemkonstruktion"]
    B --> C["Realisierung<br/>Implementierung"]
```

## Außensicht und Innensicht

Die Vorlesung unterscheidet zwei Sichten auf ein Software-System (PDF S. 18):

| | Außensicht | Innensicht |
| --- | --- | --- |
| Für wen | alle, die das System nutzen, unmittelbar oder mittelbar wahrnehmbar | alle, die das System entwerfen, programmieren oder betreiben |
| Wo entsteht sie | in der Spezifikation | als Ergebnis der Konstruktion |
| Inhalt | Geschäftsprozesse, Datenmodell, Funktionenmodell, Dialog-Benutzerschnittstelle, Batch-Benutzerschnittstelle, Nachbarsysteme | Komponentensicht, Laufzeitsicht, Physische Sicht, Betreibersicht, Erstellungssicht (nach Siedersleben) beziehungsweise Bausteinsicht, Laufzeitsicht, Verteilungssicht (nach arc42) |

> [!tip] Merksatz
> Die Außensicht ist das, was der Auftraggeber bestellt und der Anwender bemerkt. Die Innensicht ist das, was der Architekt baut. Beide beeinflussen sich gegenseitig.

Die Details der Innensicht stehen in [[v05-03-sichten-der-architektur|Sichten der Architektur]].

## Komponentensicht: fachlich und technisch

Jedes System besteht aus fachlichen und technischen Komponenten (PDF S. 19).

- **Fachliche Komponenten** bilden die Anwendung ab, etwa Kundenverwaltung und Adressenverwaltung. Sie erfüllen die Funktionen, um derentwillen das System gebaut wurde.
- **Technische Komponenten** stellen allgemeine Dienste bereit, etwa Datenverwaltung und Batchsteuerung. Sie sind unabhängig von der Anwendung, aber entscheidend für Eigenschaften wie Performance und Robustheit.

Für den Betrieb werden Komponenten zu Installationseinheiten zusammengefasst. Diese laufen als Prozesse, mit einem oder mehreren Threads, auf festgelegten Rechnern (PDF S. 20). Dieselbe technische Komponente kann in mehreren Installationseinheiten vorkommen.

```plantuml
@startuml
node "Rechner · Anwendungsserver" {
  component "Installationseinheit · Prozess Bestand" as P1 {
    [Kundenverwaltung] as K
    [Adressenverwaltung] as A
    [Datenverwaltung] as D
  }
}
node "Rechner · Batchserver" {
  component "Installationseinheit · Prozess Batch" as P2 {
    [Batchsteuerung] as B
    [Datenverwaltung] as D2
  }
}
@enduml
```

Die Verteilung im Bild ist ein angenommenes Beispiel (Foliennotiz zu PDF S. 20). Auf dem Anwendungsserver läuft ein Prozess mit den fachlichen Komponenten und der Datenverwaltung, auf dem Batchserver ein Prozess mit der Batchsteuerung.

## Der Begriff Komponente ist nicht einheitlich

> [!warning] Kein allgemein akzeptierter Begriff
> Obwohl jedes technische System auf irgendeine Art in Komponenten gegliedert ist, gibt es keine allgemein akzeptierte Definition dieses Begriffs. Viele Softwarearchitekten malen ihre Komponenten als Kästchen und verbinden sie durch Striche und Pfeile unklarer Semantik, oft mit der Bedeutung „Datenfluss von A nach B“ oder „A hat irgendetwas zu tun mit B“. (PDF S. 21, nach Siedersleben 2004)

Zwei Definitionen aus der Literatur stehen auf PDF S. 22:

| Quelle | Definition |
| --- | --- |
| Szyperski et al. (2002) | A software component is a unit of composition with contractually specified interfaces and explicit context dependencies only. A software component can be deployed independently and is subject to composition by third parties. |
| D'Souza und Wills (1999) | A software component is a coherent package of software implementations that (a) has explicit and well-specified interfaces for services it provides, (b) has explicit and well-specified interfaces for services it expects, and (c) can be composed with other components, perhaps customizing some of their properties, without modifying the components themselves. |

Gemeinsam ist beiden Definitionen: festgelegte Schnittstellen und das Zusammensetzen mit anderen Komponenten.

## Die 5+1 Merkmale einer Komponente

Jede Komponente besitzt die folgenden 5+1 Merkmale (PDF S. 23–29, nach Siedersleben 2004, S. 42 f.):

| # | Merkmal | Bedeutung |
| --- | --- | --- |
| 1 | Exportiert Schnittstellen | Sie bietet Schnittstellen an, die wie ein Vertrag garantiert sind, samt ihrer genauen Semantik. Jede Komponente, die die Schnittstelle S exportiert, ist eine Implementierung von S. |
| 2 | Importiert Schnittstellen | Sie benutzt Schnittstellen anderer und läuft erst, wenn alle bereitstehen. Dafür sorgt die Konfiguration. Die Formulierung „C importiert S“ lässt offen, wer S definiert. |
| 3 | Versteckt die Implementierung | Sie ist austauschbar gegen jede Komponente, die dieselbe Schnittstelle exportiert. |
| 4 | Einheit der Wiederverwendung | Sie kennt ihre Umgebung nicht und macht darüber nur minimale Annahmen. |
| 5 | Enthält andere Komponenten | Neue Komponenten entstehen aus vorhandenen zusammengesetzt, über beliebig viele Stufen. |
| +1 | Einheit der Planung | Neben der Schnittstelle ist sie die wesentliche Einheit von Entwurf und Implementierung, damit der Planung. |

> [!tip] Merksatz
> Die Schnittstelle ist der Vertrag, die Komponente ist die Einheit, die ihn erfüllt und sich dahinter versteckt. Genau deshalb lässt sie sich austauschen.

Die Skizzen der Folien folgen der UML-Notation für Komponenten. Eine angebotene Schnittstelle wird als Kreis am Stiel gezeichnet („Lolli“), eine benötigte als offener Halbkreis („Buchse“).

```plantuml
@startuml
component "Deckungsprüfung" as Deckung
component "Vertragsverwaltung" as Vertraege
interface "DeckungPruefen" as IDeckung
interface "VertragLesen" as IVertrag

Deckung -up- IDeckung
Vertraege -up- IVertrag
Deckung ..> IVertrag : «use»
@enduml
```

## Prüfungsrelevant

- Definition nach ISO/IEC/IEEE 42010 in ihren drei Teilen: Komponenten, Beziehungen, Prinzipien.
- Unterschied Außensicht (Spezifikation) und Innensicht (Konstruktion).
- Fachliche und technische Komponenten unterscheiden können, mit je einem Beispiel.
- Die 5+1 Merkmale vollständig nennen und je eines erklären können.
- Wissen, dass es keine allgemein akzeptierte Komponentendefinition gibt, und zwei Definitionen gegenüberstellen.

## Quelle

- Foliensatz: `01_vorlesungen/v05-softwarearchitektur/v05-softwarearchitektur.pdf`, S. 16–29
- Foliennotizen: `01_vorlesungen/v05-softwarearchitektur/notizen.html` (Folie 13, 16, 19)
- Kursseite: <https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v05-softwarearchitektur/>

Weiter: [[v05-00-ueberblick|Überblick v05]] · [[v05-03-sichten-der-architektur|Sichten der Architektur]]
