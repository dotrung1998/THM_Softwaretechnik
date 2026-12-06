---
title: "Bausteingruppe Daten — D1 und D2"
chapter: "v03 · 04 Bausteine der Spezifikation"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v03-systemspezifikation/ · PDF S. 87–106"
tags: [vorlesung/v03, thema/datenmodell, thema/bausteine]
updated: 2026-12-06
---

# Bausteingruppe Daten — D1 und D2

> [!note] Worum es geht
> Das Datenmodell ist das Rückgrat der Spezifikation, weil sich fast alle anderen Bausteine auf dieselben Daten beziehen. Dazu gehört ein Verzeichnis der fachlichen Datentypen.

## Vier Grundbegriffe

Datenmodellierung wird unabhängig von der Notation betrieben, im Sinne der klassischen Entity-Relationship-Modellierung.

| Begriff | Bedeutung | Beispiel |
| --- | --- | --- |
| Entitätstyp | die zentralen Begriffe der Anwendung | Konto, Kunde, Bestellung, Artikel |
| Beziehungstyp | verknüpft Entitätstypen, mit den üblichen Kardinalitäten (1:1, 1:n, n:m) | Kunde hat Verträge |
| Attribut | beschreibt einen Entitätstyp | der Kunde hat Vorname, Nachname und Rechnungsadresse |
| Datentyp | jedes Attribut hat genau einen fachlichen Typ | die Rechnungsadresse ist vom Typ Adresse |

Am Datentyp hängen die feldbezogenen Prüfungen, etwa dass eine Postleitzahl aus fünf Ziffern besteht. Sie stehen damit einmal fest, statt in jedem Dialog und jeder Schnittstelle neu beschrieben zu werden.

> [!tip] Die Notation ist frei
> Ob Entity-Relationship-Diagramm oder UML-Klassendiagramm, ob gezeichnet oder als Text in Mermaid und PlantUML geschrieben, ist zweitrangig. Es kommt auf die vier Begriffe an, nicht auf die Symbole.

> [!warning] Datenmodell ist nicht Klassenmodell
> Ein Klassendiagramm als Notation zu verwenden, macht das Datenmodell noch nicht zum Klassenmodell. Im Datenmodell wird noch kein Zusammenhang zwischen Daten und Funktionen hergestellt. Eine Klasse bündelt Daten und Operationen darauf, welche Operation zu welcher Klasse gehört, ist eine Entwurfsentscheidung der Systemkonstruktion.

## Worauf sich das Datenmodell bezieht

Das Datenmodell steht im Mittelpunkt der Spezifikation, weil fast alle anderen Bausteine auf dieselben Daten zugreifen. Die Vorlesung zeigt sechs Bezüge.

| Baustein | Bezug zum Datenmodell |
| --- | --- |
| B1 Dialoge | was die Sachbearbeitung sieht und eingibt, sind Attribute, die Feldliste nennt den Bezug und den Datentyp, vom Typ erbt das Feld Format und Prüfung |
| B3 Druckausgaben | jeder Wert auf dem Ausdruck steht im Datenmodell oder wird daraus berechnet, die Auszahlung ergibt sich aus Rechnungsbetrag und Selbstbeteiligung |
| F2 Anwendungsfälle | jeder Anwendungsfall liest oder schreibt Daten, eine Matrix macht Lücken sichtbar |
| F1 Geschäftsprozesse | der Prozess zeigt, wann Daten entstehen und sich ändern, der Status des Schadenfalls ist ein Attribut |
| S1 Nachbarsysteme | über Schnittstellen fließen Daten des Modells, das Modell hält fest, welche Daten das System selbst führt |
| SW-Architektur | die Architektur ist Sache der Systemkonstruktion, das Datenmodell ist aber ihre wichtigste Vorlage |

### Das Datenmodell des Beispiels

Stark vereinfacht: Ein Versicherungsnehmer hat Verträge, zu einem Vertrag gibt es Schadenfälle, zu einem Schadenfall Rechnungen, und ein Gutachter begutachtet viele Schadenfälle.

```plantuml
@startuml
hide circle
skinparam classAttributeIconSize 0

class Versicherungsnehmer {
  Name
  Anschrift
}
class Vertrag {
  Vertragsnummer
  Kennzeichen
  Selbstbeteiligung
}
class Schadenfall {
  Schadennummer
  Schadentag
  Schadenort
  Hergang
  Status
}
class Gutachter {
  Name
  Region
}
class Rechnung {
  Rechnungsbetrag
  Rechnungsdatum
}

Versicherungsnehmer "1" -- "n" Vertrag : hat
Vertrag "1" -- "n" Schadenfall : betrifft
Schadenfall "1" -- "n" Rechnung : wird abgerechnet
Gutachter "1" -- "n" Schadenfall : begutachtet
@enduml
```

> [!note] Typen fehlen im Bild
> Jedes Attribut hat einen Datentyp, der Schadentag ist ein Datum, die Selbstbeteiligung ein Betrag. Die Typen selbst stehen im Datentypenverzeichnis (D2).

### Die Matrix der Anwendungsfälle

Trägt man Lesen und Schreiben in eine Matrix ein, werden Lücken sichtbar.

| Anwendungsfall | Vertrag | Schadenfall | Gutachter | Rechnung |
| --- | :-: | :-: | :-: | :-: |
| Schadenfall anlegen | L | S | – | – |
| Gutachter beauftragen | – | S | L | – |
| Rechnung erfassen | – | L | – | S |
| Zahlung freigeben | L | S | – | L |

> [!warning] Die Lücke im Modell
> Kein Anwendungsfall legt einen Gutachter an. Entweder fehlt ein Anwendungsfall, der Gutachter pflegt, oder die Daten kommen aus einem Nachbarsystem. Beides gehört in die Spezifikation. Umgekehrt ist ein Entitätstyp, den niemand liest, ein Kandidat zum Streichen.

## Wie ein Datenmodell entsteht

Datenmodelle entstehen nicht auf einmal, sie wachsen allmählich (Siedersleben, 2003, S. 55–58).

| Schritt | Inhalt | Spielregel |
| --- | --- | --- |
| 1 Quellen erschließen | Gespräche mit dem Fachbereich, Formulare, Schnittstellen zu Nachbarsystemen, abzulösende Altsysteme | am Anfang steht eine ungeordnete Begriffliste mit Dubletten |
| 2 Grobform bilden | die wichtigsten Entitätstypen, Attribute und eine erste Komponentenbildung | in überschaubare, fachlich motivierte Komponenten teilen, komponentenübergreifende Beziehungen beachten |
| 3 Datentypen festlegen | jedes Attribut bekommt einen fachlichen Typ | das Datum ist ein Datentyp und kein Entitätstyp, niemand legt ein Datum an oder löscht es |
| 4 Abgleichen | mit Anwendungsfällen, Dialogen, Batches und Nachbarsystemen | deckt Lücken auf, im Beispiel fehlt der Gutachter |

> [!tip] Primärschlüssel sind nicht obligatorisch
> Hat ein Entitätstyp keinen fachlichen Schlüssel, wird genau das dokumentiert, keine künstliche Nummer erfunden. Im Beispiel sind das die Beteiligten an einem Unfall, etwa Unfallgegner oder Zeugen, für die es keine Nummer gibt und deren Name und Anschrift weder eindeutig noch verlässlich sind.

> [!warning] Generierte Entwürfe prüfen
> Ein Sprachmodell schreibt den Entwurf heute oft als Text, etwa in Mermaid. Solche Entwürfe verstoßen gern gegen die Spielregeln: Sie geben jedem Entitätstyp einen künstlichen Schlüssel id, verwenden technische Typen wie string, int und date statt fachlicher Datentypen, erfinden plausibel klingende Attribute und raten Kardinalitäten. Ein generierter Entwurf ist ein Ausgangspunkt, den das Team mit dem Fachbereich prüft.

## D2 · Das Datentypenverzeichnis

> [!tip] Definition
> Jedes Attribut hat genau einen Datentyp, und am Datentyp stehen die feldbezogenen Prüfungen. Das Verzeichnis sammelt diese Datentypen an einer Stelle, die Attribute im Datenmodell, die Felder in den Dialogen und die Daten an den Schnittstellen verweisen nur noch darauf.

> [!warning] Fachlich, nicht technisch
> Gemeint sind fachliche Datentypen wie Betrag, Kfz-Kennzeichen, Schadennummer oder IBAN. Die technischen Grundtypen String, Integer, Decimal, Date und Boolean gehören nicht hinein, sie sind bekannt und sagen nichts über die Anwendung. Dass ein Kennzeichen ein String ist, hilft niemandem.

Auszug aus dem Datentypenverzeichnis des Schadensystems:

| Datentyp | Bedeutung | Format und Wertebereich | Prüfungen |
| --- | --- | --- | --- |
| Betrag | Geldbetrag in Euro | 2 Nachkommastellen, bis 9.999.999,99 € | nicht negativ |
| Kfz-Kennzeichen | amtliches Kennzeichen | z. B. GI-KL 742 | 1–3 Buchstaben, 1–2 Buchstaben, 1–4 Ziffern, höchstens 8 Zeichen |
| Schadennummer | Schlüssel des Schadenfalls | S-JJJJ-NNNN, z. B. S-2026-0815 | eindeutig |
| IBAN | Bankverbindung | DE, 2 Prüfziffern, 18 Ziffern | Prüfziffer nach Modulo 97 |

> [!example] Warum sich das lohnt
> Selbstbeteiligung, Rechnungsbetrag und Zahlbetrag sind alle vom Typ Betrag. Seine Regeln stehen damit genau einmal fest und gelten für alle drei Attribute, für jedes Dialogfeld und jede Schnittstelle. Das ist derselbe Gedanke wie bei den Anwendungsfunktionen, was mehrfach gebraucht wird, steht einmal.

## Prüfungsrelevant

- Die vier Grundbegriffe und ihre Beziehung zueinander erklären.
- Datenmodell gegen Klassenmodell abgrenzen, keine Operationen im Datenmodell.
- Die sechs Bezüge des Datenmodells aufzählen.
- Die vier Schritte zum Datenmodell mit je einer Spielregel nennen.
- Fachliche und technische Datentypen unterscheiden, mit Beispiel Betrag.
- Die drei Angaben eines Eintrags im Datentypenverzeichnis nennen, Bedeutung, Format mit Wertebereich, Prüfungen.

## Quelle

- Foliensatz: `01_vorlesungen/v03-systemspezifikation/v03-systemspezifikation.pdf`, S. 87–106
- Foliennotizen: `01_vorlesungen/v03-systemspezifikation/notizen.html`, Folie 43 bis 46
- Vorher: [[v03-06-ablaeufe-und-funktionen]], weiter: [[v03-08-benutzerschnittstelle]]
- Verwandt: [[v04-05-klassendiagramme]]
