---
title: "Modellierungswerkzeuge"
chapter: "v04 · 05 Modellierungswerkzeuge"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v04-modellierung-uml/ · PDF S. 156–185"
tags: [vorlesung/v04, thema/modellierungswerkzeug]
updated: 2026-12-06
---

# Modellierungswerkzeuge

Diagramme lassen sich als Text schreiben oder in einem Werkzeug zeichnen. Beides hat seinen Platz, und die Wahl hängt davon ab, wozu man modelliert.

> [!note] Worum es geht
> Text ist nah am Quellcode und gut mit Git zu vergleichen, kennt aber kein gemeinsames Modell hinter den Dateien. Ein Werkzeug hält ein Modell und mehrere Sichten darauf, verlangt dafür Einarbeitung und eine eigene Projektdatei.

## Diagramme als Text

In Übung 6 stehen die Diagramme als Text in Dateien, in Mermaid oder PlantUML. Drei Dateien beschreiben dasselbe System, und der Name »Leihobjekt« steht in allen dreien.

```mermaid
classDiagram
  class Leihobjekt {
    Bezeichnung
    Freigabealter
    Genre
  }
  Leihobjekt <|-- Buch
  Leihobjekt <|-- DVD
```

```plantuml
@startuml
start
:Leihobjekt identifizieren;
:Leihobjekt; <<object>>
:Verfügbarkeit prüfen;
stop
@enduml
```

```mermaid
---
title: Leihobjekt
---
stateDiagram-v2
  [*] --> ausleihbar
  ausleihbar --> ausgeliehen
  ausgeliehen --> ausleihbar
```

Wird die Klasse in der ersten Datei von »Leihobjekt« in »Medium« umbenannt, heißt sie in der zweiten und dritten Datei weiterhin »Leihobjekt«. Jede Datei kennt nur sich selbst. Ob der Name überall geändert ist, stellt niemand sicher.

### Was diese Form leistet

- Ein Sprachmodell kann die Diagramme schreiben.
- Git vergleicht sie Zeile für Zeile.
- Jeder Editor genügt.

### Was sie nicht leistet

Für Mermaid und PlantUML sind die Namen gleich lautende Zeichenfolgen in drei Dateien, kein gemeinsames Element. Wird eine geändert, bleiben die anderen, wie sie sind, und kein Programm meldet den Widerspruch.

Suchen und Ersetzen oder ein Coding Agent können alle Stellen ändern. Beide arbeiten aber am Text: Sie müssen jede Schreibweise finden (Leihobjekt, Leihobjekte, Leihobjekts) und richtig entscheiden, ob dort wirklich dasselbe gemeint ist. Ob es vollständig geschehen ist, muss man nachprüfen, etwa mit `git diff`.

> [!warning] Kein Modell hinter dem Text
> Der gleiche Name in mehreren Dateien ist noch kein gemeinsames Element. Diese Prüfung kann nur ein Werkzeug leisten, das ein Modell kennt.

## Projekt, Modell und Diagramme

Modellierungswerkzeuge wie Visual Paradigm ordnen ihre Inhalte in drei Ebenen.

| Ebene | Bedeutung | Beispiel in Visual Paradigm |
| --- | --- | --- |
| Projekt | Der Rahmen für alles, was zu einem Vorhaben gehört. Gespeichert wird immer das ganze Projekt | Project > New |
| Modell | Der Bestand der Elemente: Klassen, Akteure, Use-Cases, Aktivitäten, Beziehungen. Der Modellbaum zeigt sie unabhängig von den Diagrammen | Model Explorer, Beziehungen erst nach Rechtsklick > Show Relationships |
| Diagramm | Eine Sicht auf einen Teil des Modells. Ein Projekt kann beliebig viele Diagramme enthalten, auch mehrere derselben Art | Diagram > New, dann Diagrammart und Name |

Die Bezeichnungen können je nach Version abweichen.

> [!tip] Ein Element, viele Sichten
> Wer in einem Diagramm eine neue Klasse zeichnet, legt zugleich ein Element im Modell an. Wer dieselbe Klasse in einem zweiten Diagramm braucht, zeichnet sie nicht neu, sondern zieht sie aus dem Modellbaum hinein. Sonst stehen zwei Klassen mit gleichem Namen im Modell.

## Die Auswahl an Diagrammarten ist groß

Die UML 2.5.1 unterscheidet 14 Diagrammarten: sieben Strukturdiagramme, welche zeigen, woraus ein System besteht, und sieben Verhaltensdiagramme, welche zeigen, was darin geschieht. Vier der Verhaltensdiagramme fasst die UML als Interaktionsdiagramme zusammen.

| Strukturdiagramme | Verhaltensdiagramme |
| --- | --- |
| Klassendiagramm | Use-Case-Diagramm |
| Objektdiagramm | Aktivitätsdiagramm |
| Paketdiagramm | Zustandsdiagramm |
| Komponentendiagramm | Sequenzdiagramm |
| Kompositionsstrukturdiagramm | Kommunikationsdiagramm |
| Verteilungsdiagramm | Timing-Diagramm |
| Profildiagramm | Interaktionsübersichtsdiagramm |

Für diese Vorlesung und die Übung sind vier davon relevant: Use-Case-, Aktivitäts-, Klassen- und Zustandsdiagramm. Die übrigen muss man nicht kennen, um mit einem Werkzeug zu arbeiten. Ihre Zahl erklärt aber, warum der Auswahldialog beim Anlegen eines Diagramms so lang ist.

Werkzeuge bieten über die UML hinaus weitere Notationen an, etwa BPMN für Geschäftsprozesse, Entity-Relationship-Diagramme für Datenbanken oder SysML für technische Systeme.

## Ein Modellelement, mehrere Sichten

Diagramme zeigen ein System aus verschiedenen Perspektiven. Was im Datenmodell eine Klasse ist, begegnet einem in anderen Diagrammen wieder.

| Sicht | Frage | Was sie zeigt |
| --- | --- | --- |
| Datenmodell | Welche Daten kennt das System? | Die Klasse Leihobjekt mit ihren Attributen und Beziehungen |
| Ausschnitt | Wie hängt das Leihobjekt mit seinen Spezialisierungen zusammen? | Dieselbe Klasse in einem zweiten Klassendiagramm, nur die Generalisierung zu Buch, DVD und Zeitschrift |
| Objektfluss | Welche Daten wandern zwischen Aktionen? | Der Objektknoten zwischen »Leihobjekt identifizieren« und »Verfügbarkeit prüfen« |
| Zustände | Welchen Lebenslauf hat ein Objekt? | Der Zustandsautomat des Leihobjekts, hier auf zwei Zustände verkürzt |

Der Ausschnitt ist kein zweites Leihobjekt, sondern eine kleinere Sicht auf dasselbe.

> [!tip] Die Sichten prüfen einander
> Taucht im Objektfluss ein Typ auf, den das Datenmodell nicht kennt, sollte man prüfen, ob er dort erfasst werden muss. Kennt das Zustandsdiagramm den Zustand »ausgeliehen«, muss sich dieser aus den Daten ergeben, etwa aus einem Attribut oder aus einer offenen Ausleihe.

## Modell und Diagramm ändern

Jedes Element steht einmal im Modell. Diagramme enthalten keine Kopien davon, sondern zeigen es an.

| Aktion | Was geschieht |
| --- | --- |
| Umbenennen | Der Name ist eine Eigenschaft des Elements. Er wird einmal geändert, und jedes Diagramm zeigt den neuen Namen |
| Freier Text | Der Name der Aktion »Leihobjekt identifizieren« enthält zwar das Wort, verweist aber auf nichts. Er bleibt stehen und muss von Hand angepasst werden |
| Entfernen | Wird das Element nur aus einem Diagramm entfernt, bleibt es im Modell und in allen übrigen Diagrammen erhalten |
| Löschen | Wird es aus dem Modell gelöscht, verschwindet es aus allen Diagrammen, mit ihm seine Beziehungen |

Beim Löschen bleibt der Objektknoten im Aktivitätsdiagramm stehen, seine Klasse gibt es im Modell aber nicht mehr. Visual Paradigm zeigt ihren Namen am Knoten weiter an, jedoch nur noch als Text ohne Verknüpfung: Das Diagramm sieht unversehrt aus. Andere Werkzeuge können sich hier anders verhalten.

Der Zustandsautomat ist ein eigenes Element und hat einen eigenen Namen. Gehört er der Klasse als Verhalten, wird er mit ihr gelöscht. Ob das Werkzeug seinen Namen beim Umbenennen der Klasse mitführt, zeigt der Versuch.

> [!warning] Entfernen und Löschen liegen nah beieinander
> Vor dem Löschen lohnt der Blick, welches von beiden das Werkzeug anbietet. Nur das Entfernen lässt das Element im Modell bestehen.

Verknüpft ist der Objektknoten nur, wenn seine Klasse als Typ eingetragen ist. Ein Objektknoten, dem man lediglich den Namen »Leihobjekt« gibt, ist wieder nur freier Text. Mermaid und PlantUML kennen diesen Zusammenhang nicht: Dort gibt es kein Element hinter dem Namen, also auch nichts, was nachziehen könnte.

## Dokumentation am Modellelement

Ein Diagramm zeigt immer nur einen Teil dessen, was das Modell weiß. Wählt man ein Element aus, führt das Werkzeug seine Eigenschaften auf, jeweils mit ihrer Ausprägung: Name, Sichtbarkeit, abstrakt oder nicht, bei Attributen den Datentyp, bei Assoziationsenden die Multiplizität.

Zu den Eigenschaften gehört eine Beschreibung. Darin steht, was mit dem Element gemeint ist und wovon es sich abgrenzt. Beschreiben lassen sich nicht nur Klassen, sondern auch Attribute, Beziehungen, Akteure, Use-Cases und ganze Diagramme. Was am Element steht, gilt überall, wo es vorkommt, und geht bei einer Umbenennung nicht verloren.

In Visual Paradigm öffnet man die Eigenschaften mit einem Rechtsklick auf das Element über Open Specification, für den Text gibt es zusätzlich den Bereich Description. Andere Werkzeuge nennen dieselben Felder anders, etwa Properties, Documentation oder Notes.

> [!tip] Bezug zur Spezifikation
> Die Beschreibung einer Klasse ist das, was im Glossar (E2) als Definition steht. Die Beschreibung eines Datentyps gehört ins Datentypenverzeichnis (D2). Die Beschreibung eines Use-Case kann auf seine Use-Case-Spezifikation verweisen.

Eine Notiz im Diagramm ist etwas anderes: Sie steht als Zeichen in dieser einen Sicht und erläutert, was der Betrachter gerade dort wissen soll.

## Text oder Modellierungswerkzeug?

Die Frage ist nicht, welches Mittel besser ist, sondern wozu man modelliert.

| Kriterium | Text: Mermaid, PlantUML | Modellierungswerkzeug |
| --- | --- | --- |
| Ein Element, mehrere Diagramme | Gleicher Name in mehreren Dateien | Ein Element, viele Sichten |
| Umbenennen, löschen | Je Fundstelle, danach prüfen | Einmal am Modellelement, wirkt in seinen Sichten |
| Dokumentation | Kommentar oder Text daneben | Beschreibung am Element |
| Diagrammarten | Einige der UML, Use-Case-Diagramme in Mermaid erst ab Version 12 als Beta | Nahezu alle der UML, dazu etwa BPMN |
| Versionieren und vergleichen | Mit Git, Zeile für Zeile | Meist eigene Projektdatei |
| Mit Sprachmodell oder Agent | Unmittelbar, Text genügt | Nur über Import oder Schnittstelle |

Text eignet sich für einzelne Diagramme, die nah am Quellcode liegen und mit ihm geändert werden: eine Skizze in der README, ein Ablauf in einem Pull Request, ein Entwurf, den ein Sprachmodell liefert. Der Vergleich über Git ist dort ein großer Vorteil.

Ein Modellierungswerkzeug lohnt sich, sobald mehrere Diagramme dasselbe System beschreiben und zusammenpassen müssen, etwa in einer Spezifikation mit Geschäftsprozessen, Anwendungsfällen und Datenmodell.

Auch Siedersleben zählt zu den Spielregeln des Datenmodells, dass das Werkzeug wichtig sei: Datenmodelle sind in der Praxis so groß, dass sich ihre Informationen nicht von Hand zusammenhalten lassen.

> [!tip] Merksatz
> Text für das einzelne Diagramm nah am Quellcode, ein Werkzeug für das zusammenhängende Modell eines Systems.

## Prüfungsrelevant

- Vor- und Nachteile von Diagrammen als Text und im Werkzeug gegenüberstellen.
- Projekt, Modell und Diagramm voneinander abgrenzen.
- Den Unterschied zwischen Entfernen und Löschen erklären.
- Erklären, was ein Objektknoten braucht, um mit der Klasse verknüpft zu sein.
- Die Zahl der UML-Diagrammarten und die vier relevanten nennen.

Zurück: [[v04-06-zustandsdiagramme|UML-Zustandsdiagramme]] · [[v04-00-ueberblick|Überblick V04]] · [[ue06-00-ueberblick|Übung 6]]

## Quelle

- Foliensatz: `01_vorlesungen/v04-modellierung-uml/v04-modellierung-uml.pdf`, S. 156–185
- Foliennotizen: `01_vorlesungen/v04-modellierung-uml/notizen.html`, Abschnitte zu den Folien 50 bis 56
- Literaturangabe der Folien: OMG, 2017, Rupp und Queins, 2012
