# Klassendiagramm nach meinen Regeln — Terminplaner der THM

Modell zu Beschreibung 3 („Die Daten des Terminplaners“) aus
`03_repo_material/thm_wk-1208_softwaretechnik-uebungen/ue06/fall.md`,
gezeichnet nach den Regeln aus `vergleich.md`.

```mermaid
classDiagram
    direction LR

    class Person {
        <<abstract>>
        -kennung : Kennung
        -name : Name
    }

    class Lehrende {
        -titel : Titel
    }

    class Studierende {
        -studiengang : Studiengang
    }

    class Sekretariat {
        -bezeichnung : Bezeichnung
        -raum : Raum
    }

    class Sprechstunde {
        -datum : Datum
        -beginn : Uhrzeit
        -ende : Uhrzeit
        -ort : Ort
    }

    class Zeitfenster

    class Buchung {
        -zeitpunkt : Zeitpunkt
        -anliegen : Anliegen
    }

    Person <|-- Lehrende
    Person <|-- Studierende

    %% Eine Lehrperson bietet beliebig viele Sprechstunden an;
    %% jede Sprechstunde gehoert zu genau einer Lehrperson.
    Lehrende "1" -- "0..*" Sprechstunde : bietet an

    %% Eine Sprechstunde besteht aus mindestens einem Zeitfenster;
    %% ein Zeitfenster gehoert zu genau einer Sprechstunde und wird mit ihr geloescht.
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus

    %% Fuer jedes Zeitfenster gibt es hoechstens eine Buchung.
    Zeitfenster "1" -- "0..1" Buchung

    %% Eine Buchung nennt die Studentin oder den Studenten, welche gebucht haben.
    Studierende "1" -- "0..*" Buchung : nennt

    %% Ein Sekretariat betreut mehrere Lehrende;
    %% jede Lehrperson wird von hoechstens einem Sekretariat betreut.
    Sekretariat "0..1" -- "1..*" Lehrende : betreut
```

**Hinweise zur Modellierung**

- `Person` ist die Verallgemeinerung von `Lehrende` und `Studierende`, weil die
  Beschreibung beiden die gemeinsamen Angaben `kennung` und `name` zuschreibt;
  der Titel steht in der Oberklasse nicht, sondern nur bei `Lehrende`.
  `Sekretariat` ist keine Person, sondern hat eigene Angaben (`bezeichnung`,
  `raum`) und erbt deshalb nicht.
- `Zeitfenster` hat in Beschreibung 3 keine eigenen Angaben und bleibt leer;
  `beginn`/`ende` stehen dort nur bei der Sprechstunde, ein Status stammt erst
  aus Beschreibung 4 und wurde nicht übernommen.
- Sprechstunde–Zeitfenster ist eine Komposition (gefüllte Raute an der
  Sprechstunde), weil ein Zeitfenster mit seiner Sprechstunde gelöscht wird.
- Multiplizitäten aus den Sätzen: „beliebig viele“ → `0..*`, „genau einer“ →
  `1`, „mindestens eines“ → `1..*`, „höchstens eines/eine“ → `0..1`.
  „betreut mehrere Lehrende“ ist als mindestens einer gelesen (`1..*`).
  Für die Studierenden-Seite der Buchung nennt die Beschreibung keine Grenze,
  daher `0..*`.
- Die Assoziation Zeitfenster–Buchung bleibt unbeschriftet, weil der Satz kein
  Beziehungsverb nennt.
- Keine künstlichen Schlüssel, keine technischen Datentypen und keine
  Operationen; alle Typen sind fachliche Typen aus der Beschreibung.
