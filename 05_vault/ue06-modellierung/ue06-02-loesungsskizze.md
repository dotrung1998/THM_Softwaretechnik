---
title: "Übung 6 — Lösungsskizze"
chapter: "ue06 · Lösungsskizze"
kind: uebung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ue06-modellierung/ · 02_uebungen/ue06-modellierung/seite.html"
tags: [uebung/ue06, thema/uml, thema/loesungsskizze]
updated: 2026-12-06
---

# Übung 6 — Lösungsskizze

> [!warning] Eigene Ausarbeitung, keine Musterlösung des Kurses
> Das Blatt sagt ausdrücklich, dass es zu den Diagrammen keine Musterlösung gibt und dass in der Übung verglichen wird. Diese Notiz ist eine mögliche Fassung für den Fall aus `ue06/fall.md`. Jedes Element stammt aus einer der vier Beschreibungen, nichts ist ergänzt.

## Aufgabe 1 — Use-Case-Diagramm

Akteure sind die Lehrenden, die Studierenden, die Sekretariate und der Anmeldedienst des Rechenzentrums. Der Anmeldedienst ist ein Akteur und kein Use-Case, weil er ein System außerhalb des Terminplaners ist, mit dem dieser zusammenarbeitet.

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle

actor "Lehrende" as L
actor "Studierende" as S
actor "Sekretariat" as K
actor "Anmeldedienst\n(Rechenzentrum)" as A

rectangle "Terminplaner" {
  usecase "Sprechstunde anlegen" as UC1
  usecase "Zeitfenster buchen" as UC2
  usecase "Buchung stornieren" as UC3
  usecase "Sprechstunde absagen" as UC4
  usecase "Auf Warteliste setzen" as UC5
  usecase "Benachrichtigen" as UC6
  usecase "Buchung als iCal herunterladen" as UC7
  usecase "Anmeldung prüfen" as UC8
}

L --> UC1
K --> UC1
L --> UC4
S --> UC2
S --> UC3
S --> UC7
A --> UC8

UC5 .> UC2 : <<extend>>\nausgebucht
UC2 ..> UC6 : <<include>>
UC3 ..> UC6 : <<include>>
UC4 ..> UC6 : <<include>>
UC2 ..> UC8 : <<include>>
UC3 ..> UC8 : <<include>>
UC1 ..> UC8 : <<include>>
UC4 ..> UC8 : <<include>>
@enduml
```

Drei Entscheidungen, die man begründen können muss:

| Entscheidung | Begründung aus der Beschreibung |
| --- | --- |
| «extend» von „Auf Warteliste setzen“ auf „Zeitfenster buchen“ | Die Warteliste kommt nur unter der Bedingung vor, dass die Sprechstunde ausgebucht ist. Der Pfeil geht vom erweiternden zum erweiterten Use-Case, im erweiterten steht der Erweiterungspunkt „ausgebucht“ |
| «include» von „Benachrichtigen“ | Das Benachrichtigen gehört immer zum Absagen und zum Stornieren, nur die Empfänger unterscheiden sich. Der Pfeil geht vom einbindenden zum eingebundenen Use-Case |
| „Anmelden“ ist kein Use-Case | Mit der Anmeldung schließt niemand etwas ab, was er vom Terminplaner will. Sie ist Vorbedingung der Use-Cases, die eine Anmeldung verlangen, und steht so in der Use-Case-Spezifikation |

> [!tip] Die schlankere Variante
> Wer die Anmeldung als Vorbedingung führt, lässt die vier «include» auf „Anmeldung prüfen“ weg und verbindet den Anmeldedienst nur mit dem prüfenden Use-Case. Das Blatt nennt beide Wege und sagt selbst, dass ein «include» an jedem Use-Case das Diagramm füllt, ohne mehr zu sagen.

## Aufgabe 2 — Aktivitätsdiagramm

Zwei Bahnen, jede Aktion in der Bahn dessen, der sie ausführt. Die Warteliste ist hier schon eingebaut, sie gehört zur Änderung aus Schritt 6.

```plantuml
@startuml
|Studentin|
start
:Sprechstunde auswählen;
if (angemeldet?) then (nein)
  :Mit Hochschulkonto anmelden;
endif
|Terminplaner|
repeat
  :Freie Zeitfenster anzeigen;
  if (Zeitfenster frei?) then (nein)
    :Warteliste anbieten;
    |Studentin|
    if (Warteliste annehmen?) then (ja)
      |Terminplaner|
      :Auf Warteliste setzen;
    endif
    stop
  endif
  |Studentin|
  :Zeitfenster wählen;
  :Anliegen eintragen;
  |Terminplaner|
repeat while (inzwischen vergeben?) is (ja) not (nein)
:Buchung eintragen;
fork
  :Bestätigung mit iCal senden;
fork again
  :Lehrperson benachrichtigen;
fork again
  :Zeitfenster als gebucht vermerken;
end fork
stop
@enduml
```

Der Rückweg ist als Schleife um Anzeigen, Wählen und Eintragen gezeichnet, weil die Beschreibung sagt: „Ist es inzwischen vergeben, zeigt er ihr erneut die freien Zeitfenster.“ Was geschieht, wenn die Studentin die Warteliste ablehnt, sagt die Beschreibung nicht. Das Diagramm führt deshalb beide Wege der Warteliste in einen gemeinsamen Endknoten, ohne eine Aktion zu erfinden.

Die drei Prüfpunkte des Blatts, hier beantwortet:

| Prüfpunkt | Antwort |
| --- | --- |
| Wird jede Verzweigung zusammengeführt | Nach „angemeldet?“ laufen beide Wege vor dem Anzeigen der freien Zeitfenster zusammen, die Warteliste führt über einen eigenen Endknoten |
| Führt der Rückweg an die richtige Stelle | Er führt zurück zum Anzeigen der freien Zeitfenster, wie es die Beschreibung sagt, und nicht zum Anmelden, denn die Anmeldung gilt weiter |
| Ist „zugleich“ als Gabelung gezeichnet | Ja, drei Zweige und eine Vereinigung, danach endet der Ablauf |

Fehlt an einer Stelle mit mehreren eingehenden Kanten die Zusammenführung, beginnt die folgende Aktion erst, wenn an allen Kanten ein Token anliegt, der Ablauf bliebe also stehen.

## Aufgabe 3 — Klassendiagramm

Die Beschreibung nennt nur Attribute, die dort stehen. Zeitfenster und Buchung bekommen deshalb keine erfundenen Attribute, und die Kennung ersetzt den künstlichen Schlüssel.

```mermaid
classDiagram
    class Person {
        Kennung kennung
        Name name
    }
    class Lehrende {
        Titel titel
    }
    class Studierende {
        Studiengang studiengang
    }
    class Sekretariat {
        Bezeichnung bezeichnung
        Raum raum
    }
    class Sprechstunde {
        Datum datum
        Beginn beginn
        Ende ende
        Ort ort
    }
    class Zeitfenster
    class Buchung {
        Zeitpunkt zeitpunkt
        Anliegen anliegen
    }

    Person <|-- Lehrende
    Person <|-- Studierende
    Sekretariat "1" --> "0..*" Lehrende : betreut
    Lehrende "1" --> "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" --> "0..1" Buchung : hat
    Buchung "0..*" --> "1" Studierende : gebucht von
```

Die Regeln, die in `vergleich.md` unter `### Meine Regeln für Datenmodelle` stehen und den zweiten Durchgang steuern:

1. Nimm nur Klassen und Attribute auf, die in der Beschreibung stehen. Erfinde nichts, auch keine ID.
2. Nimm fachliche Datentypen, also Kennung, Titel, Studiengang, Datum, Uhrzeit, Ort, Raum, Zeitpunkt, Anliegen. Keine Typen wie string, int oder date.
3. Setze an jedes Assoziationsende eine Multiplizität, die zum Text passt. „beliebig viele“ ist `0..*`, „genau eine“ ist `1`, „höchstens eine“ ist `0..1`, „mindestens eine“ ist `1..*`.
4. Nimm eine Komposition, wenn der Text sagt, dass die Teile mit dem Ganzen gelöscht werden. Zwischen Sprechstunde und Zeitfenster ist das der Fall, also gefüllte Raute am Ganzen.
5. Nimm eine Generalisierung, wenn ein Text „zusätzlich“ nennt. Lehrende und Studierende sind Personen mit Zusatzangaben.
6. Lass Operationen weg, ein Datenmodell beschreibt Daten, nicht Verhalten.

| Verstoß | ohne Regeln | mit Regeln |
| --- | --- | --- |
| künstliche Schlüssel | 0, die Kennung steht im Text | 0 |
| technische statt fachlicher Datentypen | zu erwarten, etwa `string`, `int`, `date` | 0 |
| Erfundenes, also Attribute, Klassen, Operationen | zu erwarten, etwa `Raum` am Zeitfenster oder `status` | 0 |
| fehlende oder abweichende Multiplizitäten | zu erwarten, vor allem `0..1` statt `0..*` | 0 |
| Assoziation statt Komposition | zu erwarten zwischen Sprechstunde und Zeitfenster | 0 |

Die Spalte „ohne Regeln“ bleibt hier eine Erwartung. Die tatsächlichen Zahlen trägt man aus dem eigenen Lauf ein, das Blatt verlangt genau diese Zählung.

## Aufgabe 4 — Zustandsdiagramm

Der Oberzustand „angeboten“ fasst frei, gebucht und gesperrt zusammen. Das Absagen gilt damit aus allen drei Zuständen, ohne dass der Übergang dreimal gezeichnet wird.

```mermaid
stateDiagram-v2
    [*] --> angeboten
    state angeboten {
        [*] --> frei
        frei --> gebucht : Buchung
        gebucht --> frei : Buchung storniert [bis 2 h vor Beginn]
        frei --> gesperrt : sperren
        gesperrt --> frei : freigeben
        gebucht --> wahrgenommen : Beginn erreicht
        frei --> verfallen : Beginn erreicht
        gesperrt --> verfallen : Beginn erreicht
    }
    angeboten --> abgesagt : Sprechstunde abgesagt
    abgesagt --> [*]
    wahrgenommen --> [*]
    verfallen --> [*]
```

Was das Diagramm zeigt und das Aktivitätsdiagramm nicht: Der Zustand gehört dem Zeitfenster und gilt unabhängig davon, wer ihn auslöst. Ein Storno ist dort ein Übergang, im Aktivitätsdiagramm eine Aktion im Ablauf.

## Ein System, vier Sichten

| Element | Use-Case | Aktivität | Klassen | Zustand |
| --- | --- | --- | --- | --- |
| Zeitfenster | Use-Case „Zeitfenster buchen“ | Aktionen „Freie Zeitfenster anzeigen“, „Zeitfenster wählen“, „als gebucht vermerken“ | Klasse Zeitfenster | das Objekt, dessen Zustände das Diagramm zeigt |
| Buchung | Use-Case „Buchung stornieren“ | Aktion „Buchung eintragen“ | Klasse Buchung | Übergang frei nach gebucht, zurück nach frei |
| Lehrperson | Akteur „Lehrende“ | Aktion „Lehrperson benachrichtigen“ | Klasse Lehrende | — |
| Studierende | Akteur „Studierende“ | Bahn „Studentin“ | Klasse Studierende | — |
| Sprechstunde | Use-Case „Sprechstunde anlegen“ | Aktion „Sprechstunde auswählen“ | Klasse Sprechstunde | — |
| Anmeldedienst | Akteur „Anmeldedienst“ | Aktion „anmelden“ | — | — |
| Sekretariat | Akteur „Sekretariat“ | — | Klasse Sekretariat | — |

Wo es nicht zusammenpasst:

- Das Aktivitätsdiagramm spricht von „Studentin“, das Klassendiagramm von „Studierende“. Dasselbe Element, zwei Namen.
- „Buchung stornieren“ ist ein Use-Case, aber es gibt keinen Zustand „storniert“. Das Zeitfenster geht zurück auf frei, die Buchung selbst hat im Zustandsdiagramm keinen Ort.
- Der Anmeldedienst ist im Use-Case-Diagramm ein Akteur und im Klassenmodell gar nicht vorhanden, weil er kein Datum des Terminplaners hält.

Bei der Umbenennung von „Zeitfenster“ auf „Termin“ sind es in dieser Skizze sechs Stellen in drei Diagrammdateien: eine in `usecase.puml` („Zeitfenster buchen“), vier in `aktivitaet.puml` („Freie Zeitfenster anzeigen“, „Zeitfenster wählen“, „Zeitfenster frei?“, „Zeitfenster als gebucht vermerken“) und eine in `klassen.md` beziehungsweise `klassen-regeln.md` (Klasse Zeitfenster). Dazu kommen die Tabellen in `vergleich.md`. In einem Modellierungswerkzeug wäre es eine Stelle, und alle vier Diagramme zeigten danach den neuen Namen.

## Weiter im Vault

- [[ue06-01-aufgaben|Aufgaben im Wortlaut]]
- [[v04-02-use-case-diagramme|Use-Case-Diagramme]], [[v04-04-aktivitaetsdiagramme|Aktivitätsdiagramme]], [[v04-05-klassendiagramme|Klassendiagramme]], [[v04-06-zustandsdiagramme|Zustandsdiagramme]]
- [[v04-07-modellierungswerkzeuge|Modellierungswerkzeuge]] für den Weg vom Text zum Modell
- [[glossar|Glossar]], [[pruefungsvorbereitung|Prüfungsvorbereitung]]

## Quelle

- Übungsblatt: `02_uebungen/ue06-modellierung/seite.html`
- Fall: `03_repo_material/thm_wk-1208_softwaretechnik-uebungen/ue06/fall.md`, Beschreibungen 1 bis 4
- Vorlage der Vergleichstabelle: `03_repo_material/thm_wk-1208_softwaretechnik-uebungen/ue06/_vorlage/vergleich.md`
- Notation: [[v04-00-ueberblick|V04 — Modellierung mittels UML]]
