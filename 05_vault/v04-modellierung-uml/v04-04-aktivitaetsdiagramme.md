---
title: "UML-Aktivitätsdiagramme"
chapter: "v04 · 02 Aktivitätsdiagramme"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v04-modellierung-uml/ · PDF S. 108–120"
tags: [vorlesung/v04, thema/aktivitaetsdiagramm]
updated: 2026-12-06
---

# UML-Aktivitätsdiagramme

Aktivitätsdiagramme sind das Notationsmittel der Wahl, wenn es um Abläufe geht. Sie beantworten die Frage: Wie realisiert mein System ein bestimmtes Verhalten?

> [!note] Worum es geht
> Im Mittelpunkt steht eine Aufgabe, die in Einzelschritte zerlegt wird. Das Diagramm zeigt Reihenfolge, Verzweigungen, Nebenläufigkeit und den Weg der Daten. Aus der Spezifikation V03 sind das die Bausteine F1 »Geschäftsprozesse« und F2 »Anwendungsfälle«, beide brauchen eine Notation für Abläufe.

## Wozu Aktivitätsdiagramme

Aktivitätsdiagramme können die Abarbeitung eines Use-Cases oder einer Operation visualisieren, aber auch einen kompletten Geschäftsvorfall zu Papier bringen. Ein komplexer Verlauf lässt sich unter Berücksichtigung von Nebenläufigkeiten, alternativen Entscheidungswegen und Ähnlichem modellieren und nachvollziehen.

Aus der Spezifikation nennt Siedersleben UML-Aktivitätsdiagramme ausdrücklich als eine mögliche Notation für Geschäftsprozesse, neben ereignisgesteuerten Prozessketten und BPMN. Die Bahnen (Swimlanes) ordnen jede Aktivität einem Akteur zu, so wie im Beispiel »Kfz-Schaden regulieren« in V03.

> [!warning] Zwei Warnungen aus V03 gelten weiter
> Prozessmodelle sind keine Flussdiagramme. Und Grafik allein genügt nicht, zu jedem Geschäftsprozess gehören ein paar Seiten Erläuterung.

Wo das Diagramm sonst hilft: bei Anwendungsfunktionen mit vielen Fallunterscheidungen (F3), beim Steckbrief eines Batches unter »Ablauf« und »Fehler« (B2) und beim Ablauf einer Umstellung mit point of no return (S3).

## Notationselemente

| Element | Darstellung und Bedeutung |
| --- | --- |
| Aktion | Ein einzelner Schritt im Ablauf, der nicht weiter zerlegt wird, Rechteck mit abgerundeten Ecken |
| Kontrollfluss | Der Pfeil von einem Knoten zum nächsten, ist eine Aktion beendet, geht es entlang des Pfeils weiter |
| Startknoten | Der gefüllte Kreis, an dem der Ablauf beginnt |
| Endknoten | Der Kreis mit Punkt, erreicht der Ablauf ihn, endet die ganze Aktivität |
| Entscheidungsknoten | Die Raute, an der sich der Ablauf in alternative Wege verzweigt, genau einer wird genommen |
| Bedingung | Die Bedingung in eckigen Klammern an einem ausgehenden Pfeil (Guard), sie legt fest, welcher Weg gilt |
| Zusammenführung | Dieselbe Raute, an der alternative Wege wieder zu einem werden |
| Fork | Der Balken, an dem sich ein Ablauf in nebenläufige, also gleichzeitig mögliche Abläufe teilt |
| Join | Der Balken, an dem nebenläufige Abläufe aufeinander warten und sich wieder vereinigen |
| Objektknoten | Ein Rechteck im Fluss, es zeigt, welche Daten oder Gegenstände von einer Aktion zur nächsten weitergegeben werden |
| Komplexe Aktion | Eine strukturierte Aktion («structured»), die selbst wieder einen Ablauf enthält |

> [!warning] Bedingungen an einer Raute
> Die Bedingungen an einer Raute sollten sich gegenseitig ausschließen. Sonst ist nicht bestimmt, welcher Weg gilt.

Im Überblick ordnen sich die Elemente in vier Gruppen: die Grundelemente (Aktion, Kontrollfluss, Start- und Endknoten), die Verzweigung (Entscheidung, Bedingung, Zusammenführung), die Nebenläufigkeit (Fork, Join) und Objekte und Hierarchie (Objektfluss, komplexe Aktion).

## Beispiel: der Ausleihvorgang

Der Ablauf verbindet eine komplexe Aktion, zwei Verzweigungen und eine Schleife. »Berechtigung prüfen« ist als «structured» markiert, also eine Aktion mit eigenem Innenleben.

```plantuml
@startuml
start
:Berechtigung prüfen;
if (entleihberechtigt?) then (ja)
  repeat
    :Leihobjekt identifizieren;
    :Verfügbarkeit prüfen;
    if (verfügbar?) then (ja)
      :Ausleihe bestätigen;
      :Ausleihposition speichern;
    else (nicht verfügbar)
    endif
  repeat while (Ausleihvorgang fortsetzen?) is (ja)
else (nicht entleihberechtigt)
endif
:Ausleihvorgang beenden;
stop
@enduml
```

> [!note] Rekonstruktion
> Die PDF-Datei enthält nur das gerenderte Bild. Das Diagramm ist aus den Beschriftungen der Folie nachgezeichnet: »Berechtigung prüfen«, »Leihobjekt identifizieren«, »Verfügbarkeit prüfen«, »Ausleihe bestätigen«, »Ausleihposition speichern«, »weiteres Vorgehen wählen« sowie den Bedingungen [entleihberechtigt], [nicht entleihberechtigt], [verfügbar], [nicht verfügbar], [Ausleihvorgang fortsetzen] und [Ausleihvorgang beenden]. Die Lage der Kanten ist aus diesen Beschriftungen erschlossen.

### Verfeinerung einer komplexen Aktion

»Berechtigung prüfen« lässt sich aufklappen. Der eigene Ablauf darin besteht aus zwei Aktionen: Kundendaten einlesen und Kundendaten prüfen. Aus der Prüfung führen die beiden Wege [entleihberechtigt] und [nicht entleihberechtigt] wieder heraus.

```plantuml
@startuml
start
:Kundendaten einlesen;
:Kundendaten prüfen;
if (Prüfung) then (entleihberechtigt)
else (nicht entleihberechtigt)
endif
stop
@enduml
```

So lassen sich Diagramme hierarchisch gliedern: Von außen ist die komplexe Aktion ein einzelner Schritt, von innen ein vollständiger Ablauf.

## Nebenläufigkeit mit Fork und Join

Nach »Ausleihe bestätigen« laufen zwei Dinge gleichzeitig: Die Ausleihposition wird gespeichert, und Empfehlungen werden angezeigt. Der Balken teilt den Ablauf, ein zweiter Balken führt ihn wieder zusammen, bevor es weitergeht.

```plantuml
@startuml
start
:Ausleihe bestätigen;
fork
  :Ausleihposition speichern;
fork again
  :Empfehlungen anzeigen;
end fork
:weiteres Vorgehen wählen;
stop
@enduml
```

> [!tip] Fork und Join
> Ein Fork teilt in Abläufe, die gleichzeitig möglich sind. Ein Join wartet, bis alle angekommen sind. Beide werden als dicker Balken gezeichnet.

## Objektfluss

Der Objektknoten zeigt, was von einer Aktion zur nächsten weitergereicht wird. Im Beispiel reicht »Leihobjekt identifizieren« ein Leihobjekt an »Verfügbarkeit prüfen« weiter. Der Objektknoten steht für ein Objekt, sein Typ ist die Klasse aus dem Datenmodell. Diese Verbindung greift die Werkzeugfolie später wieder auf, siehe [[v04-07-modellierungswerkzeuge|Modellierungswerkzeuge]].

```plantuml
@startuml
start
:Leihobjekt identifizieren;
:Verfügbarkeit prüfen;
stop
note right
  Zwischen beiden Aktionen steht ein Objektknoten
  mit dem Typ Leihobjekt.
end note
@enduml
```

## Wann welches Diagramm

Nicht jeder Ablauf ist ein Aktivitätsdiagramm. Hängt das Verhalten eines Dialogs (B1) von seinem Zustand ab, beschreibt man es besser mit einem Zustandsdiagramm, siehe [[v04-06-zustandsdiagramme|UML-Zustandsdiagramme]].

| Frage | Diagramm |
| --- | --- |
| Wie läuft ein Use-Case oder ein Geschäftsprozess ab? | Aktivitätsdiagramm |
| Wie verhält sich ein Objekt oder Dialog in einem Zustand? | Zustandsdiagramm |
| Wer tauscht welche Nachrichten aus? | Sequenzdiagramm |

## Prüfungsrelevant

- Die elf Notationselemente zeichnen und benennen können.
- Entscheidung und Zusammenführung von Fork und Join unterscheiden.
- Den Unterschied zwischen Kontrollfluss und Objektfluss erklären.
- Einen Ablauf mit Schleife und Verzweigung als Aktivitätsdiagramm aufschreiben.
- Die vier Gruppen der Elemente nennen.

Weiter: [[v04-05-klassendiagramme|UML-Klassendiagramme]] · [[v04-00-ueberblick|Überblick V04]]

## Quelle

- Foliensatz: `01_vorlesungen/v04-modellierung-uml/v04-modellierung-uml.pdf`, S. 108–120
- Foliennotizen: `01_vorlesungen/v04-modellierung-uml/notizen.html`, Abschnitte zu den Folien 30 und 31
- Literaturangabe der Folien: Rupp und Queins, 2012, S. 263–327, Siedersleben 2003, S. 52–55
