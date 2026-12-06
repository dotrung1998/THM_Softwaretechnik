---
title: "Der Modellbegriff"
chapter: "v04 · Einstieg"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v04-modellierung-uml/ · PDF S. 3–12"
tags: [vorlesung/v04, thema/modellbegriff]
updated: 2026-12-06
---

# Der Modellbegriff

Bevor die Vorlesung Diagramme zeigt, klärt sie, was ein Modell überhaupt ist. Die Definition stammt von Stachowiak (1973) und gilt für den MVV-Netzplan genauso wie für ein UML-Diagramm.

> [!note] Worum es geht
> Ein Modell ist ein abstraktes Abbild einer existierenden oder einer noch zu schaffenden Realität. Es lässt weg, was für die jeweilige Frage nicht zählt, und tritt genau dafür an die Stelle des Originals.

## Definition

> [!tip] Modell
> Ein Modell ist ein abstraktes Abbild einer existierenden oder einer noch zu schaffenden Realität. (Stachowiak, 1973)

Der Zusatz »noch zu schaffenden« ist wichtig: Auch ein System, das erst gebaut wird, lässt sich modellieren. Ein Klassendiagramm beschreibt in der Regel genau diesen Fall.

## Die drei Merkmale

Modelle besitzen nach Stachowiak (1973) drei wesentliche Eigenschaften.

### Abbildungsmerkmal

> [!tip] Abbildungsmerkmal
> »Modelle sind stets Modelle von etwas, nämlich Abbildungen, Repräsentationen natürlicher oder künstlicher Originale, die selbst wieder Modelle sein können.«

Jedes Modell hat also ein Original, auf das es verweist. Ein Modell kann selbst wieder als Original eines weiteren Modells dienen.

### Verkürzungsmerkmal

> [!tip] Verkürzungsmerkmal
> »Modelle erfassen im allgemeinen nicht alle Attribute des durch sie repräsentierten Originals, sondern nur solche, die den jeweiligen Modellerschaffern und/oder Modellbenutzern relevant scheinen.«

Das Weglassen ist keine Schwäche, sondern die Leistung des Modells. Ein Netzplan ohne Straßen ist brauchbar, ein Netzplan mit Straßen wäre unlesbar.

### Pragmatisches Merkmal

> [!tip] Pragmatisches Merkmal
> Ein Modell hat den Zweck, unter bestimmten Bedingungen und bezüglich bestimmter Fragestellungen das Original zu ersetzen.

Das Modell steht für einen Zweck. Ändert sich die Frage, ändert sich das brauchbare Modell.

## Beispiel aus der Alltagswelt: der MVV-Netzplan

Der vollständige Netzplan enthält so viele Linien und Haltestellen, dass man ihn aus der Entfernung kaum lesen kann. Die Skizze in der Vorlesung nimmt nur einen Ausschnitt heraus: die S-Bahn-Linien S2 und S8 auf der gemeinsamen Stammstrecke sowie die U-Bahn-Linien U5 und U6.

Die Zeichen und ihre feste Bedeutung:

| Zeichen | Bedeutung |
| --- | --- |
| Kleiner Kreis auf einer Linie | Haltestelle, hier hält der Zug |
| Großer Kreis | Umsteigehalt, hier treffen sich Linien (Laim, Hauptbahnhof, Marienplatz, Odeonsplatz, Ostbahnhof) |
| Farbiger Strang mit Linienzeichen | Linie, sie legt fest, welche Halte ein Zug in welcher Reihenfolge anfährt |
| Form des Linienzeichens | Verkehrsmittel, abgerundet für die S-Bahn, eckig für die U-Bahn |
| Getönte Fläche (M, 1, …) | Tarifzone, sie bestimmt den Fahrpreis |

Der Plan bildet ab, was man für die Fahrt braucht: welche Linie wohin fährt, wo man umsteigt und was die Fahrt kostet. Straßen, Entfernungen und die genaue Lage der Haltestellen fehlen. Das ist das Verkürzungsmerkmal, denn für die Frage, wie man von A nach B kommt, sind sie nicht nötig. Das ist zugleich das pragmatische Merkmal.

> [!example] Eigene Darstellung
> Die Skizze in der Vorlesung ist eine eigene Darstellung und kein Ausschnitt aus dem Plan des MVV. Sie übernimmt Namen und Linienverlauf, nicht die Gestaltung. Viele Haltestellen fehlen, Sendlinger Tor etwa ist in Wirklichkeit ein großer Umsteigehalt, in der Skizze nur ein Halt der U6.

## Die Brücke zur UML

Wer die Zeichen des Netzplans kennt, kann jeden Plan dieser Art lesen. Genauso arbeitet die UML: Ihre Diagramme bestehen aus wenigen Zeichen, deren Bedeutung festgelegt ist. Was ein Rechteck, eine Raute oder ein hohles Dreieck bedeutet, muss man einmal lernen und liest es danach in jedem Diagramm.

> [!tip] Merksatz
> Ein Modell ist ein Abbild mit einem Zweck. Was es weglässt, ist eine Entscheidung, keine Auslassung.

## Prüfungsrelevant

- Die Definition des Modells nach Stachowiak wörtlich wiedergeben können.
- Die drei Merkmale benennen und je ein Beispiel nennen.
- Am Netzplan erklären, was verkürzt wurde und warum.
- Den Unterschied zwischen einem existierenden und einem noch zu schaffenden Original erklären.

## Quelle

- Foliensatz: `01_vorlesungen/v04-modellierung-uml/v04-modellierung-uml.pdf`, S. 3–12
- Foliennotizen: `01_vorlesungen/v04-modellierung-uml/notizen.html`, Abschnitt »Folie 6 — Ein weiteres Beispiel für ein Modell aus unserer Alltagswelt«
- Literaturangabe der Folien: Stachowiak, 1973, und MVV, 2026

Weiter: [[v04-02-use-case-diagramme|UML-Use-Case-Diagramme]] · [[v04-00-ueberblick|Überblick V04]]
