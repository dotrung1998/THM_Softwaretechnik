# Klassendiagramm — Terminplaner der THM

Modell zu Beschreibung 3 („Die Daten des Terminplaners“) aus
`03_repo_material/thm_wk-1208_softwaretechnik-uebungen/ue06/fall.md`.

```mermaid
classDiagram
    direction LR

    class Person {
        <<abstract>>
        -kennung : String
        -name : String
    }

    class Lehrende {
        -titel : String
    }

    class Studierende {
        -studiengang : String
    }

    class Sekretariat {
        -bezeichnung : String
        -raum : String
    }

    class Sprechstunde {
        -datum : Date
        -beginn : Time
        -ende : Time
        -ort : String
    }

    class Zeitfenster {
        -beginn : Time
        -ende : Time
        -status : ZeitfensterStatus
    }

    class Buchung {
        -zeitpunkt : DateTime
        -anliegen : String
    }

    Person <|-- Lehrende
    Person <|-- Studierende

    %% Jede Sprechstunde gehoert zu genau einer Lehrperson;
    %% eine Lehrperson bietet beliebig viele Sprechstunden an.
    Lehrende "1" -- "0..*" Sprechstunde : bietet an

    %% Eine Sprechstunde besteht aus mindestens einem Zeitfenster;
    %% ein Zeitfenster gehoert zu genau einer Sprechstunde und wird mit ihr geloescht.
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus

    %% Fuer jedes Zeitfenster gibt es hoechstens eine Buchung.
    Zeitfenster "1" -- "0..1" Buchung : hat

    %% Eine Buchung nennt die Studentin bzw. den Studenten, der gebucht hat.
    Studierende "1" -- "0..*" Buchung : bucht

    %% Ein Sekretariat betreut mehrere Lehrende;
    %% jede Lehrperson wird von hoechstens einem Sekretariat betreut.
    Sekretariat "0..1" -- "1..*" Lehrende : betreut
```

**Hinweise zur Modellierung**

- `Person` ist abstrakt und fasst das Hochschulkonto (Kennung, Name) zusammen;
  `Lehrende` ergänzt den Titel, `Studierende` den Studiengang.
- Die Beziehung Sprechstunde–Zeitfenster ist eine Komposition, weil ein
  Zeitfenster mit seiner Sprechstunde gelöscht wird.
- `status` am Zeitfenster (frei, gebucht, gesperrt, abgesagt, wahrgenommen,
  verfallen) stammt aus Beschreibung 4 und ist hier nur als Attribut vermerkt;
  die Zustandsmodellierung erfolgt separat.
