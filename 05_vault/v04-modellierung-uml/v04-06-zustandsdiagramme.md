---
title: "UML-Zustandsdiagramme"
chapter: "v04 · 04 Zustandsdiagramme"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v04-modellierung-uml/ · PDF S. 146–155"
tags: [vorlesung/v04, thema/zustandsdiagramm]
updated: 2026-12-06
---

# UML-Zustandsdiagramme

Mit Zustandsdiagrammen lässt sich das Verhalten beliebiger Classifier modellieren. Das Verhalten wird über Zustände und Übergänge zwischen ihnen spezifiziert.

> [!note] Worum es geht
> Ein Zustandsautomat beantwortet die Frage: Wie verhält sich das System in einem bestimmten Zustand bei gewissen Ereignissen? In der Spezifikation aus V03 beschreibt das Zustandsdiagramm zum Beispiel das Verhalten der Dialoge in der Dialogspezifikation (B1).

## Wozu Zustandsdiagramme

Ein Zustandsautomat passt überall dort, wo ein fachliches Objekt im Lauf eines Prozesses verschiedene Zustände durchläuft. Im Schadensystem ist das der Schadenfall: angelegt, gedeckt, beim Gutachter, geprüft, reguliert. Der Status ist ein Attribut im Datenmodell, welche Werte er annehmen kann und in welcher Folge, ergibt sich aus dem Geschäftsprozess. Ein Zustandsdiagramm hält diesen Lebenszyklus fest.

Für Dialoge gilt dasselbe. Oft hängt das Verhalten eines Dialogs von seinem Zustand ab: Im Schadensystem wirkt der Knopf »Gutachter beauftragen« erst, wenn die Deckung bestätigt ist. Siedersleben beschreibt solches Verhalten mit einem Interaktionsdiagramm (IAD), das sich als UML-Zustandsdiagramm notieren lässt.

> [!tip] Sieben Zustände genügen
> Die Kunst liegt in der Beschränkung auf die wesentlichen Zustände. Als grobe Regel soll ein IAD nicht mehr als sieben Zustände enthalten.

Auch eine Dialoglandkarte lässt sich so notieren: Jeder Dialog ist ein Zustand, jeder Wechsel ein Übergang, das auslösende Ereignis steht am Übergang, auch ein Systemereignis wie »Sitzung abgelaufen«.

## Notationselemente

| Element | Darstellung und Bedeutung |
| --- | --- |
| Zustand | Eine Situation, in der sich ein Objekt eine Zeit lang befindet und auf ein Ereignis wartet, Rechteck mit abgerundeten Ecken |
| Zustandsübergang | Der Pfeil in den nächsten Zustand, beschriftet mit Ereignis [Bedingung] / Effekt |
| Startzustand | Der gefüllte Kreis, von ihm geht der erste Übergang aus |
| Finaler Zustand | Der Kreis mit Punkt, erreicht der Automat ihn, ist er beendet |
| Zusammengesetzter Zustand | Enthält selbst wieder Zustände (Unterzustände). Befindet sich das Objekt in einem Unterzustand, ist es zugleich im umgebenden Zustand |
| Nebenläufige Bereiche | Ein durch gestrichelte Linie geteilter Zustand, in dessen Bereichen je ein eigener Automat gleichzeitig läuft |

Die Beschriftung eines Übergangs hat drei Teile, alle optional:

```text
Ereignis [Bedingung] / Effekt
```

> [!tip] Lesart eines Übergangs
> Tritt das Ereignis ein und ist die Bedingung erfüllt, wechselt das Objekt den Zustand, und der Effekt wird ausgeführt.

Im Überblick ordnen sich die Elemente in vier Gruppen: die Grundelemente (Zustand und Zustandsübergang), Anfang und Ende (Startzustand, finaler Zustand), die Hierarchie (zusammengesetzter Zustand mit Unterzuständen) und die Nebenläufigkeit (Bereiche, die gleichzeitig aktiv sind).

## Ein einfacher Zustandsautomat

Das Leihobjekt der Bibliothek ist ausleihbar oder ausgeliehen, es kann reserviert, beschädigt oder entsorgt sein.

```plantuml
@startuml
[*] --> ausleihbar
ausleihbar --> ausgeliehen : Ausleihe erfolgt
ausgeliehen --> ausleihbar : zurückgegeben [nicht reserviert && ohne Beschädigung]
ausgeliehen --> reserviert : zurückgegeben [reserviert && ohne Beschädigung]
ausgeliehen --> beschädigt : zurückgegeben [mit Beschädigung]
reserviert --> ausgeliehen : abgeholt
reserviert --> ausleihbar : [Reservierung storniert XOR Reservierungszeitraum abgelaufen]
beschädigt --> ausleihbar : repariert [nicht reserviert]
beschädigt --> entsorgt : entsorgt
reserviert --> entsorgt : entsorgt
ausleihbar --> entsorgt : entsorgt
@enduml
```

> [!note] Rekonstruktion
> Die PDF-Datei enthält nur das gerenderte Bild. Das Diagramm ist aus den Zustands- und Kantenbeschriftungen der Folie nachgezeichnet: ausleihbar, ausgeliehen, reserviert, beschädigt, entsorgt, »Ausleihe erfolgt«, »zurückgegeben [nicht reserviert && ohne Beschädigung]«, »zurückgegeben [reserviert && ohne Beschädigung]«, »zurückgegeben [mit Beschädigung]«, »repariert [nicht reserviert]«, »abgeholt«, »zurückgelegt« und »[Reservierung storniert XOR Reservierungszeitraum abgelaufen]«.

> [!warning] Bedingung und Ereignis
> Die Bedingung steht in eckigen Klammern, das Ereignis davor. »zurückgegeben [mit Beschädigung]« heißt: Das Ereignis ist die Rückgabe, die Beschädigung ist die Bedingung.

## Hierarchisierung von Zuständen

Ein zusammengesetzter Zustand enthält selbst Zustände. Das Kartenterminal ist aus oder bereit, und im Zustand »Bereit« laufen die Unterzustände der Bedienung.

```plantuml
@startuml
[*] --> Aus
Aus --> Bereit : ON gedrückt
Bereit --> Aus : OFF gedrückt

state Bereit {
  [*] --> Kartenpruefung
  Kartenpruefung --> Ausleihvorgang : [Prüfung ok]
  Kartenpruefung --> Kartenauswurf : [Prüfung fehlgeschlagen]
  Ausleihvorgang --> Kartenauswurf : Ausleihvorgang beendet
  Ausleihvorgang --> Kartenauswurf : Abbrechen gewählt
  Kartenauswurf --> Kartenpruefung : Karte eingeführt
}
@enduml
```

> [!note] Rekonstruktion
> Nachgezeichnet aus den Beschriftungen der Folie: Aus, Bereit, Kartenprüfung, Ausleihvorgang, Kartenauswurf, ON gedrückt, OFF gedrückt, [Prüfung ok], [Prüfung fehlgeschlagen], Abbrechen gewählt, Ausleihvorgang beendet, Karte eingeführt.

Befindet sich das Terminal im Unterzustand »Kartenprüfung«, ist es zugleich im Zustand »Bereit«. Der Übergang OFF gedrückt gilt deshalb aus jedem Unterzustand heraus.

## Nebenläufigkeit

Ein Zustand lässt sich durch eine gestrichelte Linie in Bereiche teilen, in denen je ein eigener Automat gleichzeitig läuft. Das Infotainmentsystem ist im Zustand »Aktiv« gleichzeitig im Radiobetrieb und in der Navigation.

```plantuml
@startuml
[*] --> Standby
Standby --> Aktiv : eingeschaltet
state Aktiv {
  state Radio {
    [*] --> Radiobetrieb : [Radio]
  }
  --
  state Navigation {
    [*] --> Zieleingabe : [Navigation]
    Zieleingabe --> Routenfuehrung
  }
}
@enduml
```

> [!note] Rekonstruktion
> Nachgezeichnet aus den Beschriftungen: Standby, Aktiv, eingeschaltet, [Radio] mit Standby und Radiobetrieb, [Navigation] mit Standby, Zieleingabe und Routenführung.

> [!warning] Zwei Automaten, ein Zustand
> Die Bereiche sind keine Unterzustände im Sinne der Hierarchie, sie laufen gleichzeitig. Ein Ereignis im Radiobetrieb ändert den Zustand der Navigation nicht.

## Prüfungsrelevant

- Die Notationselemente zeichnen und benennen.
- Einen Übergang mit Ereignis, Bedingung und Effekt korrekt beschriften und lesen.
- Startzustand und finalen Zustand unterscheiden.
- Hierarchie und Nebenläufigkeit auseinanderhalten, beide teilen den Zustand, aber auf verschiedene Weise.
- Einen Lebenszyklus aus der Spezifikation in einen Zustandsautomaten übersetzen.

Zurück: [[v04-05-klassendiagramme|UML-Klassendiagramme]] · Weiter: [[v04-07-modellierungswerkzeuge|Modellierungswerkzeuge]] · [[v04-00-ueberblick|Überblick V04]]

## Quelle

- Foliensatz: `01_vorlesungen/v04-modellierung-uml/v04-modellierung-uml.pdf`, S. 146–155
- Foliennotizen: `01_vorlesungen/v04-modellierung-uml/notizen.html`, Abschnitte zu den Folien 44 und 45
- Literaturangabe der Folien: Rupp und Queins, 2012, S. 329–400, Siedersleben 2003, S. 58–61
