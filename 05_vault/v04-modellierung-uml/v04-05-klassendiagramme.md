---
title: "UML-Klassendiagramme"
chapter: "v04 · 03 Klassendiagramme"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v04-modellierung-uml/ · PDF S. 121–145"
tags: [vorlesung/v04, thema/klassendiagramm]
updated: 2026-12-06
---

# UML-Klassendiagramme

Das Klassendiagramm stellt die Struktur des Systems dar: seine statischen Eigenschaften und ihre Beziehungen. Es enthält die grundlegenden Modellierungskonstrukte der UML und gilt deshalb als Kern der Modellierungssprache.

> [!note] Worum es geht
> Das Diagramm beantwortet die Frage: Wie sind die Daten und das Verhalten meines Systems im Detail strukturiert? In der Spezifikation aus V03 beschreibt es vor allem das Datenmodell (D1), die fachlichen Datentypen seiner Attribute stehen im Datentypenverzeichnis (D2).

## Vom Objekt zur Klasse

Zentrales Konzept der objektorientierten Modellierung sind Objekte, also einzelne Dinge der betrachteten Welt, etwa die Gäste einer Party. Eine Klasse fasst gleichartige Objekte zu einem Sammelbegriff zusammen, so wie wir vereinfachend von »unseren Freunden« sprechen, die wir zu einer Party einladen.

| Begriff | Bedeutung | Beispiel |
| --- | --- | --- |
| Objekt | Ein einzelnes Exemplar, im Objektdiagramm ein Rechteck mit unterstrichenem Namen | himbeerToni |
| Klasse | Eine Sammlung von Exemplaren mit gemeinsamen Eigenschaften, Einschränkungen und Semantik | Partyteilnehmer |
| Attribut | Eine Eigenschaft der Klasse, bei den Objekten mit konkreten Werten belegt | name, wohnort, geburtsdatum |
| Operation | Das Verhalten, das die Objekte der Klasse anbieten | flirten(), tanzen() |
| «instanceOf» | Dieses Objekt ist ein Exemplar jener Klasse | himbeerToni ist ein Partyteilnehmer |

Für das Objekt HimbeerToni steht »Georg Mayer« als Name, »München« als Wohnort und 1970-12-12 als Geburtsdatum. Die Darstellung konkreter Objekte ist typischerweise dem Objektdiagramm vorbehalten, im Klassendiagramm steht sie nur, um den Unterschied zu zeigen.

## Elemente des Klassendiagramms

Die folgende Abbildung ist nach Rupp und Queins (2012) nachgezeichnet. Sie versammelt alle Elemente an einem Beispiel.

```plantuml
@startuml
abstract class Partyteilnehmer {
  name : String
  wohnort : String
  geburtsdatum : Date
  /betrunken : Boolean = false
  ~intus : Cocktail [1..*]
  #begeistert : Begeisterung
  +flirten()
  +tanzen()
  ~trinke(in c : Cocktail)
}

class Gast {
  +feiere()
}

class Gastgeber {
  hektisch : Boolean = true
  +begruesse(in g : Gast)
  +verabschiede(in g : Gast)
  +treibeAn(in b : Barmixer)
  +raeumeAuf()
}

class Feier {
  +anlass : String
  +motto : String
  +termin : Date
  +abbrechen()
}

class Zutat {
  +menge : Int
  +name : String
  +verfallsdatum : Date
}

class Cocktail {
  name : String
  zutaten : Zutat [1..*]
  +mixe(in z : Zutat [1..*], out c : Cocktail)
}

class Barmixer {
  +mixe(in z : Zutat [1..*], out c : Cocktail)
}

Gast --|> Partyteilnehmer
Gastgeber --|> Partyteilnehmer
Gastgeber "1" --> "*" Partyteilnehmer : besucher
Feier "1" o-- "*" Partyteilnehmer : unterhaltung
Cocktail "1" *-- "1..*" Zutat
Cocktail "1" -- "1" Barmixer : Produktion
Gastgeber "1" -- "1" Barmixer : chef / angestellter
@enduml
```

### Die Elemente im Einzelnen

| Element | Notation und Bedeutung |
| --- | --- |
| Klasse | Rechteck mit bis zu drei Abschnitten: Name, Attribute, Operationen |
| Klassenname | Steht fett und zentriert im obersten Abschnitt |
| Attribut | Eigenschaft der Klasse, notiert als `name : Typ`, auf Wunsch mit Vorgabewert (= false) und Multiplizität ([1..]) |
| Sichtbarkeit | `+` öffentlich, `-` privat, `#` geschützt, `~` im Paket |
| Abgeleitetes Attribut | Ein Schrägstrich kennzeichnet ein Attribut, das sich aus anderen berechnen lässt, z. B. /betrunken |
| Operation | Eine Leistung der Klasse, mit Parametern in Klammern, in, out und inout geben die Richtung an |
| Assoziation | Eine Beziehung zwischen Klassen, als einfache Linie |
| Multiplizität | Wie viele Objekte an einem Ende beteiligt sind: 1 genau eines, 1.. mindestens eines, * beliebig viele |
| Assoziationsende | Der Rollenname am Ende der Linie sagt, welche Rolle die Objekte in der Beziehung spielen |
| Assoziationsname | Benennt die Beziehung als Ganzes, z. B. »Produktion« zwischen Cocktail und Barmixer |
| Gerichtete Assoziation | Die Pfeilspitze zeigt die Navigierbarkeit: Ein Gastgeber kennt seine Gäste, die Gäste müssen den Gastgeber über diese Beziehung nicht kennen |
| Generalisierung | Das hohle Dreieck zeigt auf die allgemeinere Klasse, Gast und Gastgeber erben von Partyteilnehmer |
| Abstrakte Klasse | Der kursive Name zeigt, dass es keine eigenen Objekte gibt, nur von den Spezialisierungen |
| Aggregation | Die hohle Raute: Teil-Ganzes, die Teile bestehen auch ohne das Ganze |
| Komposition | Die gefüllte Raute: strenge Teil-Ganzes-Beziehung, das Teil ist an genau ein Ganzes gebunden und entsteht und vergeht mit ihm |

> [!warning] Die Raute entscheidet
> Hohle Raute heißt Aggregation, gefüllte Raute heißt Komposition. Die Raute steht immer am Ende des Ganzen, nicht am Teil.

> [!warning] Pfeil und Raute nicht verwechseln
> Die Pfeilspitze an der Assoziation zeigt Navigierbarkeit, nicht Vererbung. Vererbung ist die Linie mit dem hohlen Dreieck.

## Das Klassendiagramm als Datenmodell

Die Diagramme rund um die Ausleihe sind Datenmodelle im Sinne des Bausteins D1 aus V03. Von den Elementen der vorigen Folie bleiben dafür nur Klassen, Attribute und Beziehungen samt Multiplizitäten, die Klassen haben keinen Abschnitt für Operationen.

> [!tip] Datenmodell ist nicht Klassenmodell
> Ein Datenmodell beschreibt, welche Daten das System fachlich kennt, nicht, wie es sie verarbeitet. Die Funktionen beschreibt die Spezifikation in den Anwendungsfällen (F2) und Anwendungsfunktionen (F3). Welche Operation zu welcher Klasse gehört, ist eine Entwurfsentscheidung der Systemkonstruktion. Wer sie schon im Datenmodell verteilt, nimmt den Entwurf vorweg.

```plantuml
@startuml
class Kunde {
  -Geburtsdatum
  -Name
  -Vorname
}

class Reservierung {
  -Reservierungsdatum
  -Status
}

class Ausleihe {
  -Ausleihdatum
}

class Leihobjekt {
  -Bezeichnung
  -Freigabealter
  -Genre
}

class Buch {
  -Autor
}

class DVD {
  -Erscheinungsjahr
}

class Zeitschrift {
  -Ausgabe
}

class Zeitschriftenband {
  -Jahr
}

class Ausleihposition {
  -Rückgabedatum
}

Kunde "1" --> "0..*" Reservierung : erstellt
Kunde "1" --> "0..*" Ausleihe : tätigt
Reservierung "0..*" --> "1" Leihobjekt : liegt vor für
Leihobjekt <|-- Buch
Leihobjekt <|-- DVD
Leihobjekt <|-- Zeitschrift
Zeitschrift <|-- Zeitschriftenband
Ausleihe "1" *-- "1..*" Ausleihposition
@enduml
```

Ein Kunde erstellt Reservierungen und tätigt Ausleihen, eine Reservierung liegt für genau ein Leihobjekt vor. Buch, DVD und Zeitschrift sind spezielle Leihobjekte und erben die Attribute Bezeichnung, Freigabealter und Genre.

### Aggregation und Komposition im Vergleich

| Beziehung | Raute | Bedeutung im Beispiel |
| --- | --- | --- |
| Aggregation | hohl | Eine Feier hat Teilnehmer. Entfällt die Feier, bleiben die Teilnehmer relevant und bestehen weiter |
| Komposition | gefüllt | Eine Ausleihe hat Ausleihpositionen. Entfällt die Ausleihe, verlieren die Positionen ihren Bezug und bestehen nicht eigenständig weiter |

> [!example] Zeitschriftenband
> Der Zeitschriftenband ist eine Spezialisierung der Zeitschrift und erbt deren Attribute. Er steht in der Abbildung der Aggregationsfolie als eigenes Beispiel für eine weitere Ebene der Generalisierung.

## Bezug zu den anderen Bausteinen

Das Datenmodell ist Bezugspunkt vieler Bausteine, die deshalb auf das Klassendiagramm verweisen.

- B1 Dialogspezifikation: Die Feldliste eines Dialogs nennt zu jedem Feld seinen Datentyp und das Attribut im Datenmodell.
- S1 Nachbarsystemschnittstellen und S2 Datenmigration: Die Daten an einer Schnittstelle und das Ziel jeder Spalte des Altsystems beziehen sich auf das neue Datenmodell.
- E2 Glossar: Die Namen der Klassen und Attribute sind Begriffe der Fachsprache und stehen mit ihrer Definition im Glossar.

Die fachlichen Datentypen wie Betrag, Kfz-Kennzeichen oder IBAN stehen nicht im Diagramm, sondern einmal im Datentypenverzeichnis. Die UML erlaubt, solche Typen selbst als Datentyp («dataType») oder als Aufzählung («enumeration») zu modellieren.

## Prüfungsrelevant

- Die Elemente des Klassendiagramms zeichnen und benennen.
- Sichtbarkeitszeichen und abgeleitete Attribute erklären.
- Multiplizitäten an beiden Enden einer Assoziation richtig lesen und schreiben.
- Aggregation und Komposition an der Raute unterscheiden und begründen.
- Den Unterschied zwischen Datenmodell und Klassenmodell erklären. Das ist die Kernaussage dieses Abschnitts.
- Ein kleines Datenmodell mit Generalisierung selbst zeichnen.

Weiter: [[v04-06-zustandsdiagramme|UML-Zustandsdiagramme]] · [[v04-00-ueberblick|Überblick V04]]

## Quelle

- Foliensatz: `01_vorlesungen/v04-modellierung-uml/v04-modellierung-uml.pdf`, S. 121–145
- Foliennotizen: `01_vorlesungen/v04-modellierung-uml/notizen.html`, Abschnitte zu den Folien 37, 38, 39 und 40
- Literaturangabe der Folien: Rupp und Queins, 2012, S. 107–169, Siedersleben 2003, S. 55–58
