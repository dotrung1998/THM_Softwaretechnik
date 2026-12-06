---
title: "Die Use-Case-Spezifikation"
chapter: "v04 · 01 Use-Case-Diagramme"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v04-modellierung-uml/ · PDF S. 105–107"
tags: [vorlesung/v04, thema/use-case, thema/spezifikation]
updated: 2026-12-06
---

# Die Use-Case-Spezifikation

Das Diagramm gibt den Überblick, die Spezifikation beschreibt jeden Use-Case als Text. Die Folien geben dafür eine Schablone mit 17 Abschnitten vor.

> [!note] Worum es geht
> »Zusätzlich zu einem Use-Case Diagramm sollte eine ergänzende, textuelle Use-Case Spezifikation erfolgen […]«. Die Schablone sagt, welche Angaben zu einem Use-Case gehören. Sie ersetzt keine Prosa, sie ordnet sie.

## Die Schablone

| Nr. | Abschnitt | Inhalt / Erläuterung |
| --- | --- | --- |
| 01 | Bezeichner | Eindeutiger Bezeichner des Use Case |
| 02 | Name | Eindeutiger Name für den Use Case |
| 03 | Autoren | Namen der Autoren, die an dieser Use-Case-Beschreibung mitgearbeitet haben |
| 04 | Priorität | Wichtigkeit des Use Case gemäß der verwendeten Priorisierungstechnik |
| 05 | Kritikalität | Kritikalität des Use Case, z. B. hinsichtlich des Schadensausmaßes bei Fehlverhalten |
| 06 | Quelle | Bezeichnung der Quelle ([Stakeholder \| Dokument \| System]), von der der Use Case stammt |
| 07 | Verantwortlicher | Der für diesen Use Case verantwortliche Stakeholder |
| 08 | Beschreibung | Komprimierte Beschreibung des Use Case |
| 09 | Auslösendes Ereignis | Angaben des Ereignisses, das den Use Case auslöst |
| 10 | Akteure | Auflistung der Akteure, die mit dem Use Case in Beziehung stehen |
| 11 | Vorbedingung | Eine Liste notwendiger Voraussetzungen, die erfüllt sein müssen, bevor die Ausführung beginnen kann |
| 12 | Nachbedingung | Eine Liste von Zuständen, in denen sich das System unmittelbar nach der Ausführung des Hauptszenarios befindet |
| 13 | Ergebnis | Beschreibung der Ausgaben, die während der Ausführung des Use Case erzeugt werden |
| 14 | Hauptszenario | Beschreibung des Hauptszenarios eines Use Case |
| 15 | Alternativszenarien | Beschreibungen von Alternativszenarien oder lediglich Angabe der auslösenden Ereignisse |
| 16 | Ausnahmeszenarien | Beschreibung von Ausnahmeszenarien oder lediglich Angabe der auszulösenden Ereignisse |
| 17 | Qualitäten | Querbezüge zu Qualitätsanforderungen |

## Wie die Schablone angewendet wird

In einer Spezifikation erscheint die Schablone nicht auf zwei Teile verteilt, sondern als eine Tabelle je Use Case: Bezeichner, Name und die Verwaltungsangaben (01–09) stehen in derselben Tabelle wie Akteure, Bedingungen und Szenarien (10–17).

> [!warning] Nicht jeder Abschnitt trifft zu
> Ein einfacher Use Case hat womöglich kein Alternativ- oder Ausnahmeszenario, und nicht jeder hat einen eigenen Querbezug zu Qualitätsanforderungen. Abschnitte, die für einen Use Case nicht zutreffen, entfallen. Die Tabelle zeigt, was zu beschreiben ist, wenn alle Aspekte zutreffen.

## Bezug zum Diagramm

Die Abschnitte 09, 12 und 13 nehmen auf, was die Assoziation im Diagramm nicht zeigen kann. Die Assoziation sagt nur, dass ein Akteur beteiligt ist. Auslöser, Nachbedingung und Ergebnis stehen in der Spezifikation, siehe [[v04-02-use-case-diagramme|UML-Use-Case-Diagramme]].

Die Abschnitte 15 und 16 hängen mit den Erweiterungen zusammen: Alternativ- und Ausnahmeszenarien sind der Text zu dem, was im Diagramm als «extend» mit Bedingung steht.

> [!tip] Merksatz
> Das Diagramm ordnet, der Text definiert. Der Funktionsumfang steht in der Spezifikation, nicht in der Ellipse.

## Prüfungsrelevant

- Die 17 Abschnitte in der richtigen Reihenfolge und mit ihrer Aufgabe nennen.
- Den Unterschied zwischen Haupt-, Alternativ- und Ausnahmeszenario erklären.
- Vorbedingung und Nachbedingung voneinander abgrenzen.
- Begründen, warum das Diagramm die Spezifikation nicht ersetzt.

## Quelle

- Foliensatz: `01_vorlesungen/v04-modellierung-uml/v04-modellierung-uml.pdf`, S. 105–107
- Foliennotizen: `01_vorlesungen/v04-modellierung-uml/notizen.html`, Abschnitt »Folie 28 — Eine Schablone zur Use-Case-Spezifikation«
- Literaturangabe der Folien: Rupp und Queins, 2012

Zurück: [[v04-02-use-case-diagramme|UML-Use-Case-Diagramme]] · [[v04-00-ueberblick|Überblick V04]]
