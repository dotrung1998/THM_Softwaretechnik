---
title: "UML-Use-Case-Diagramme"
chapter: "v04 · 01 Use-Case-Diagramme"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v04-modellierung-uml/ · PDF S. 14–104"
tags: [vorlesung/v04, thema/uml, thema/use-case]
updated: 2026-12-06
---

# UML-Use-Case-Diagramme

Das Use-Case-Diagramm zeigt aus der Nutzungssicht, welche Funktionen ein System anbietet, wer sie auslöst und wie sie zusammenhängen. Es gibt den Überblick, nicht den Ablauf.

> [!note] Worum es geht
> Ein Use-Case-Diagramm beantwortet die Frage, was das System für wen tut. Ein einzelner Use-Case wird erst durch seine textuelle Spezifikation verständlich, siehe [[v04-03-use-case-spezifikation|Die Use-Case-Spezifikation]]. Aus der Spezifikation V03 ist das der Baustein F2 »Anwendungsfälle«, die UML liefert die Notation dazu.

## Der Use-Case

> [!tip] Anwendungsfall (Use-Case)
> Ein Anwendungsfall ist die Spezifikation einer Reihe von Aktionen, die von einem System ausgeführt werden und zu einem beobachtbaren Ergebnis führen, das in der Regel für einen oder mehrere Akteure oder andere Interessengruppen des Systems von Wert ist.

Die Folie hält vier Eigenschaften fest:

- Ein Use-Case wird von einem Akteur ausgelöst oder instanziiert (Trigger) und führt zu einem fachlichen Ergebnis, etwa: das Buch ist an den Kunden verliehen.
- Die Bezeichnung spiegelt die Sicht des Akteurs wider, zum Beispiel »Buch ausleihen«.
- Ein Use-Case darf mehrfach instanziiert werden. Hinter fünf Ellipsen im Diagramm können Hunderte realer Abläufe gleichzeitig stehen.
- Im Diagramm steht die Art des Ablaufs, nicht der einzelne Ablauf.

### Notation

In aller Regel wird ein Use-Case als Ellipse gezeichnet, der Name steht innerhalb oder unterhalb. Da ein Use-Case im Metamodell ein verhaltensspezifischer Classifier ist, ist auch die Rechtecksnotation der Klassen erlaubt.

```plantuml
@startuml
left to right direction
usecase "Buch ausleihen" as Ellipse
rectangle "Buch ausleihen" as Rechteck
@enduml
```

> [!warning] Name und Richtung
> Der Name nennt die Sicht des Akteurs, also die Tätigkeit, nicht das Objekt. »Buch ausleihen« ist ein Use-Case, »Buch« nicht.

## Zwei Bestandteile

Die Beschreibung von Use-Cases besteht aus zwei Teilen.

| Bestandteil | Was er leistet |
| --- | --- |
| Use-Case-Diagramm | Überblick über die Anwendungsfälle eines Systems, ihre Akteure und ihre Beziehungen |
| Use-Case-Spezifikation | Textliche Beschreibung jedes einzelnen Anwendungsfalls |

Siedersleben gewichtet die beiden Teile deutlich: Ein Use-Case-Diagramm sage nicht viel, auf den Text komme es an, denn er definiere den Funktionsumfang. Auch die feine Unterscheidung zwischen «include» und «extend» hält er für Anwender eher verwirrend. Das Diagramm ersetzt die Spezifikation also nicht, es ordnet sie.

## Die Bestandteile des Diagramms

Ein Use-Case-Diagramm enthält die grafische Darstellung

- des Systems,
- der Use-Cases,
- der Akteure außerhalb des Systems,
- der Beziehungen zwischen Akteur und Use-Case oder zwischen Use-Cases untereinander,
- der Generalisierungen von Akteuren.

```plantuml
@startuml
left to right direction
actor "Bankkunde" as Kunde
rectangle "Online-Banking-System" {
  usecase "Webseite anzeigen" as Webseite
  usecase "Berechtigung prüfen" as Pruefen
  usecase "Kontostand anzeigen" as Anzeigen
  usecase "Kontostand drucken" as Drucken
}
Kunde -- Webseite
Kunde -- Anzeigen
Webseite ..> Pruefen : <<include>>
Anzeigen ..> Pruefen : <<include>>
Drucken ..> Anzeigen : <<extend>>
note right of Anzeigen
  extension points:
  Ausdruck
end note
@enduml
```

In der Abbildung der Folie gehören nur die durchgezogenen Linien zur Notation, also die Assoziationen. Die grünen Beschriftungen »Anfrage/Trigger« und »Ergebnis« sind Erläuterung und werden nicht gezeichnet.

## Das System und seine Grenze

Das System wird als rechteckiger Kasten abgebildet. Seine Kanten sind die Systemgrenzen, der Name steht innerhalb des Kastens.

> [!tip] System
> Es ist nicht zwingend notwendig, das System zu modellieren. Ein Use-Case-Diagramm ist auch ohne Angabe der Einheit, die den Use-Case realisiert, vollständig.

Diese Freiheit hat einen Grund: Ein Diagramm beschreibt zuerst, welches Verhalten es gibt. Welche Einheit dieses Verhalten realisiert, ist eine zweite Frage, die man oft erst später beantworten kann oder will. Wer die Zuordnung später vornimmt, zieht zuerst die Systemgrenze und verteilt dann die Use-Cases auf Subsysteme. Ein Subsystem ist ein Teil des Systems mit eigener Verantwortung, im Diagramm ein Rechteck mit dem Stereotyp «subsystem» innerhalb des Systems.

```plantuml
@startuml
left to right direction
actor Buerger
actor Verbrecher
rectangle "Sondereinsatzkräfte" {
  rectangle "«subsystem» Feuerwehr" as FW {
    usecase "Brand löschen" as Brand
    usecase "Verschüttete retten" as Retten
  }
  rectangle "«subsystem» Rettungsdienst" as RD {
    usecase "Verletzte transportieren" as Transport
    usecase "Erste Hilfe leisten" as Hilfe
  }
  rectangle "«subsystem» Polizei" as Pol {
    usecase "Verbrecher jagen" as Jagen
  }
}
Buerger --> Brand
Buerger --> Hilfe
Verbrecher --> Jagen
@enduml
```

> [!example] Nicht jeder Use-Case gehört in ein Subsystem
> »Einsatz koordinieren« betrifft Feuerwehr, Rettungsdienst und Polizei zugleich und gehört deshalb zum Gesamtsystem. Dieser Use-Case ist gegenüber dem Beispiel bei Rupp und Queins ergänzt.

## Der Akteur

Die gebräuchlichste Notation ist das Strichmännchen, der Name steht oberhalb oder unterhalb. Die UML erlaubt den Namen auch rechts oder links, vorgeschrieben ist nur, dass er in der Umgebung des Strichmännchens steht. Alternativ ist die Rechtecksnotation mit dem Stereotyp «actor» möglich.

Ein Akteur ist eine Rolle außerhalb des Systems, nicht notwendig ein Mensch. Auch ein Nachbarsystem oder ein Zeitpunkt kann einen Use-Case anstoßen, etwa der nächtliche Mahnlauf einer Bibliothek. Die Zeit wird dabei oft als eigener Akteur gezeichnet.

```plantuml
@startuml
left to right direction
actor Kunde
rectangle "«actor»\nKunde" as KundeRechteck
@enduml
```

> [!warning] Akteure stehen außerhalb
> Wenn Sie das System modellieren, müssen Sie die Akteure immer außerhalb der Systemgrenze anbringen.

## Akteur und Use-Case: die Assoziation

In einem Use-Case-Diagramm interagiert ein Akteur mit einem Use-Case, indem er dessen Ausführung anstößt oder an der Ausführung aktiv oder passiv beteiligt ist. Zwischen Use-Case und Akteur findet ein wechselseitiger Austausch von Signalen und Daten statt. Ein Pfeil an der Assoziation schränkt ihn auf eine Richtung ein.

Die Assoziation muss binär sein: An ihr sind genau zwei Partner beteiligt, ein Akteur und ein Use-Case.

Die Assoziation sagt nur, dass der Akteur beteiligt ist. Ob er den Use-Case anstößt oder nur mitwirkt und was am Ende herauskommt, zeigt sie nicht. Auslöser und Ergebnis stehen in der Use-Case-Spezifikation, dort in den Abschnitten 09 »Auslösendes Ereignis«, 12 »Nachbedingung« und 13 »Ergebnis«.

Die gerichtete Assoziation zeigt den Informationsfluss: Im Beispiel erhält das Gericht Information aus »Testament erstellen«, liefert aber selbst nichts in den Use-Case hinein. Der Erblasser ist ohne Pfeil angebunden, dort gilt der beidseitige Austausch.

```plantuml
@startuml
left to right direction
actor Notar
actor Erblasser
actor Gericht
usecase "Testament erstellen" as Testament
Notar -- Testament
Erblasser -- Testament
Testament --> Gericht
note bottom of Testament
  ohne Pfeil: Austausch in beide Richtungen
  mit Pfeil: Information fließt nur zum Gericht
end note
@enduml
```

> [!warning] Pfeil am Use-Case
> Die Pfeilspitze ist dieselbe wie die Navigierbarkeit im Klassendiagramm. Am Use-Case liest sie sich als Richtung des Informationsflusses. Wer auslöst und was genau übergeben wird, zeigt sie nicht.

## Generalisierung von Akteuren

Die Generalisierung zwischen Akteuren zeichnet man wie zwischen Klassen: als Linie mit hohlem Dreieck, das auf den allgemeineren Akteur zeigt. Gelesen wird sie als »ein Vorgesetzter ist ein Mitarbeiter«.

Der spezialisierte Akteur erbt die Assoziationen des allgemeinen. Ein Vorgesetzter kann also wie jeder Mitarbeiter »Urlaub beantragen«, ohne dass diese Linie ein zweites Mal gezeichnet wird. Dazu kommen seine eigenen Use-Cases. Umgekehrt gilt das nicht: Ein Mitarbeiter ohne Führungsaufgabe nimmt an den Use-Cases des Vorgesetzten nicht teil.

```plantuml
@startuml
left to right direction
actor Mitarbeiter
actor Vorgesetzter
usecase "Urlaub beantragen" as Beantragen
usecase "Urlaub genehmigen" as Genehmigen
usecase "Personen einstellen" as Einstellen
Mitarbeiter -- Beantragen
Vorgesetzter -- Genehmigen
Vorgesetzter -- Einstellen
Mitarbeiter <|-- Vorgesetzter
@enduml
```

Die Generalisierung lohnt sich, wenn mehrere Rollen einen gemeinsamen Kern von Use-Cases haben. Ohne sie müsste jede gemeinsame Assoziation an jedem Akteur einzeln stehen, und das Diagramm würde unübersichtlich.

## Generalisierung von Use-Cases

Auch Use-Cases lassen sich generalisieren. Die spezialisierten Use-Cases erben das Verhalten des allgemeinen und treten an dessen Stelle.

```plantuml
@startuml
left to right direction
actor Benutzer
usecase "Standardauthentifizierung" as Standard
usecase "Chipkartenauthentifizierung" as Chip
usecase "Fingerabdruckauthentifizierung" as Finger
Benutzer -- Standard
Chip --|> Standard
Finger --|> Standard
@enduml
```

Die Schritte der drei Varianten auf der Folie:

| Standardauthentifizierung | Chipkartenauthentifizierung | Fingerabdruckauthentifizierung |
| --- | --- | --- |
| 1. Authentifizierung starten | 1. Authentifizierung starten | 1. Authentifizierung starten |
| 2. Benutzername eingeben | 2. Chipkarte durchziehen | 2. Benutzername eingeben |
| 3. Identifizierung starten | 3. Chip ID verifizieren | 3. Fingerabdruck scannen |
| 4. Identifizierung bestätigen | 4. – | 4. – |

## Die «include»-Beziehung

> [!tip] Include
> Eine Include-Beziehung definiert, dass ein Anwendungsfall das in einem anderen Anwendungsfall definierte Verhalten enthält.

Eine «include»-Beziehung verhält sich wie ein Funktionsaufruf: Use-Case A ruft an einer bestimmten Stelle seines Ablaufs Use-Case B auf.

| Schritt | Was geschieht |
| --- | --- |
| A1, A2 | A läuft bis zur Aufrufstelle |
| B() | Aufruf von B |
| B1, B2, B3 | B läuft vollständig ab |
| A3, A4 | A setzt hinter dem Aufruf fort |

Ausgeführt wird damit eine einzige Folge: A1, A2, B1, B2, B3, A3, A4. B läuft innerhalb der Ausführung von A, genau an der Stelle des Aufrufs, nicht neben A und nicht danach. Wo der Aufruf steht, legt der einbindende Use-Case fest, das Diagramm zeigt diese Stelle nicht.

Der Pfeil zeigt vom einbindenden Use-Case A zum eingebundenen Use-Case B, also in Richtung des Aufrufs. A ist ohne B nicht vollständig.

### Verschachtelte Einbindung

```plantuml
@startuml
left to right direction
actor Passagier
actor Grenzpolizist
rectangle "Flugreise" {
  usecase "ins Flugzeug einsteigen" as Einsteigen
  usecase "Personenkontrolle durchlaufen" as Kontrolle
  usecase "am Schalter einchecken" as Einchecken
}
Passagier -- Einsteigen
Passagier -- Kontrolle
Passagier -- Einchecken
Grenzpolizist -- Kontrolle
Einsteigen ..> Kontrolle : <<include>>
Kontrolle ..> Einchecken : <<include>>
@enduml
```

Das Diagramm verkettet zwei «include»-Beziehungen. Der Ablauf ist verschachtelt: E1, dann P1, dann das ganze Einchecken (C1 bis C3), dann der Rest der Personenkontrolle (P2, P3), zuletzt der Rest des Einsteigens (E2, E3). Jeder eingebundene Use-Case läuft vollständig ab, bevor der aufrufende hinter dem Aufruf fortsetzt.

> [!note] Angenommenes Beispiel
> Die Schritte unter dem Diagramm sind ein angenommenes Beispiel, die Literatur zeigt nur das Diagramm.

## Die «extend»-Beziehung

Bei «extend» spielen zwei Use-Cases verschiedene Rollen, und die Begriffe »erweitert« und »erweiternd« sind leicht zu verwechseln. Eine Merkhilfe: Der erweiterte Use-Case ist der, mit dem etwas geschieht, er wird erweitert. Der erweiternde ist der, der etwas tut.

| Rolle | Bedeutung | Beispiel |
| --- | --- | --- |
| Erweiterter Use-Case | Der Grundablauf, für sich vollständig, läuft auch ohne Erweiterung | Personenkontrolle durchlaufen |
| Erweiterungspunkt | Eine benannte Stelle im Ablauf, an der zusätzliches Verhalten eingefügt werden darf | Festnahme |
| Erweiternder Use-Case | Das zusätzliche Verhalten, läuft nur bei erfüllter Bedingung und dann am Erweiterungspunkt | Passagier festnehmen |

Der Erweiterungspunkt ist der Schlüssel: Er ist eine benannte Stelle im Ablauf, kein eigener Ablauf. Der erweiterte Use-Case sagt damit nur »hier darf etwas hinzukommen«, nicht was. Die Erweiterungspunkte stehen mit Namen im Abschnitt »extension points« der Ellipse.

```plantuml
@startuml
left to right direction
actor Passagier
actor Grenzpolizist
usecase "Personenkontrolle durchlaufen" as Kontrolle
usecase "Passagier festnehmen" as Festnehmen
Passagier -- Kontrolle
Grenzpolizist -- Kontrolle
Festnehmen ..> Kontrolle : <<extend>>
note right of Kontrolle
  extension points:
  Festnahme
end note
note bottom of Festnehmen
  {Passagier wird gesucht}
end note
@enduml
```

> [!warning] Pfeilrichtung bei «extend»
> Der Pfeil zeigt vom erweiternden zum erweiterten Use-Case. Das wirkt verkehrt herum, folgt aber aus der Verteilung des Wissens: Die Festnahme weiß, in welche Kontrolle und an welche Stelle sie gehört. Die Personenkontrolle kennt nur ihre Erweiterungspunkte, nicht die Use-Cases, die dort einsetzen. Bei «include» ist es umgekehrt, dort ruft der einbindende Use-Case den eingebundenen ausdrücklich auf.

### Ablauf mit und ohne Erweiterung

Die Personenkontrolle besteht aus P1 »Bordkarte vorzeigen«, P2 »Ausweis vorzeigen« und P3 »Kontrolle abschließen«. Dazwischen liegt der Erweiterungspunkt »Festnahme«, die Bedingung {Passagier wird gesucht} hängt als Notiz an dieser Stelle.

| Durchlauf | Bedingung | Ausführung |
| --- | --- | --- |
| 1 | nicht erfüllt | P1, P2, P3 |
| 2 | erfüllt | P1, P2, F1 »Passagier anhalten«, F2 »Passagier abführen«, P3 |

In beiden Fällen ist die Personenkontrolle ein vollständiger Ablauf, die Festnahme kommt nur hinzu, wenn es nötig ist.

### Bedingung und Erweiterungspunkt

In einem zweiten Beispiel steht die Bedingung als Notiz an der «extend»-Beziehung und nennt den Erweiterungspunkt: {Koffer enthält Sprengstoff} am Punkt Gepäckprüfung. Die Personenkontrolle hat weitere Erweiterungspunkte, etwa Leibesvisitation und Metalldetektion, an denen in diesem Diagramm keine Erweiterung hängt.

> [!warning] Welcher Punkt?
> Die «extend»-Kante selbst zeigt nicht, welchen Erweiterungspunkt sie bedient, sie endet nur am Rand des Use-Case. Das steht allein in der Notiz (extension point: Gepäckprüfung) und muss dort mit einem Eintrag in der Liste des erweiterten Use-Case übereinstimmen.

### Beispielmodell: beide Beziehungen zusammen

```plantuml
@startuml
left to right direction
actor Benutzer
rectangle "«subsystem» Multimediasystem" {
  usecase "Musik-CD erstellen" as Erstellen
  usecase "Musik-CD brennen" as Brennen
  usecase "Booklet erstellen" as Booklet
  usecase "CD beschriften" as Beschriften
  Erstellen ..> Brennen : <<include>>
  Erstellen ..> Booklet : <<include>>
  Beschriften ..> Erstellen : <<extend>>
}
Benutzer -- Erstellen
note right of Erstellen
  extension points:
  Beschriftung
end note
note bottom of Beschriften
  {Benutzer wünscht Beschriftung}
end note
@enduml
```

»Musik-CD erstellen« bindet »Musik-CD brennen« und »Booklet erstellen« per «include» ein, beide laufen bei jeder Ausführung mit. »CD beschriften« erweitert »Musik-CD erstellen« am Erweiterungspunkt »Beschriftung«, und zwar nur unter der Bedingung {Benutzer wünscht Beschriftung}.

Der Ablauf: »Musik-CD erstellen« hat selbst nur M1 »Titel auswählen«. Ohne Beschriftung läuft M1, dann Brennen, dann Booklet. Mit Beschriftung läuft nach dem Brennen am Erweiterungspunkt »CD beschriften« ein (C1 »Text eingeben«, C2 »CD bedrucken«), danach geht es mit dem Booklet weiter.

## Verhalten am Use-Case

Das Use-Case-Diagramm zeigt, dass es einen Use-Case gibt. Wie er abläuft, zeigt es nicht. Die UML erlaubt, eine Verhaltensbeschreibung an den Use-Case zu hängen: Im Beispiel steht das Verhalten von »Benutzerauthentifizierung« als Aktivitätsdiagramm in einem Rahmen, dessen Kopf »usecase Benutzerauthentifizierung« sagt, wessen Verhalten der Rahmen beschreibt. Die gestrichelten Linien zum Use-Case sind nur Veranschaulichung, sie zeigen, dass der Rahmen den Use-Case gleichsam aufklappt.

```plantuml
@startuml
start
:Auth. starten;
:Benutzername eingeben;
:Passwort eingeben;
:Eingabe bestätigen;
stop
@enduml
```

> [!note] Rekonstruktion
> Die PDF-Datei enthält nur das gerenderte Bild. Die vier Aktionen stehen so auf der Folie, ihre Reihenfolge ist aus der Anordnung der Beschriftungen gelesen.

Wann sich das lohnt: Für einen kurzen, geradlinigen Ablauf genügt der Text der Use-Case-Spezifikation. Hat ein Use-Case viele Schritte, Verzweigungen, Wiederholungen oder parallele Abläufe, wird der Text unübersichtlich, dann hilft eine grafische Beschreibung zusätzlich. Am häufigsten ist dafür das Aktivitätsdiagramm, das in dieser Vorlesung direkt folgt. Hängt das Verhalten vor allem von Zuständen ab, eignet sich ein Zustandsdiagramm. Geht es um den Nachrichtenaustausch zwischen Akteur und System, ein Sequenzdiagramm.

Das Diagramm ergänzt die Use-Case-Spezifikation, es ersetzt sie nicht: Vorbedingungen, Auslöser, Ergebnis oder Qualitätsanforderungen stehen weiterhin dort.

## Prüfungsrelevant

- Die Definition des Use-Case und die beiden Bestandteile nennen.
- Die Bestandteile eines Use-Case-Diagramms aufzählen und zeichnen.
- Akteure außerhalb der Systemgrenze platzieren und die Richtung einer Assoziation erklären.
- Generalisierung von Akteuren und von Use-Cases unterscheiden.
- «include» und «extend» in Richtung, Bedingung und Erweiterungspunkt unterscheiden. Das ist die häufigste Prüfungsfrage dieses Abschnitts.
- Den Ablauf mit «include» in der richtigen Reihenfolge aufschreiben.

Weiter: [[v04-03-use-case-spezifikation|Die Use-Case-Spezifikation]] · [[v04-04-aktivitaetsdiagramme|UML-Aktivitätsdiagramme]] · [[v04-00-ueberblick|Überblick V04]]

## Quelle

- Foliensatz: `01_vorlesungen/v04-modellierung-uml/v04-modellierung-uml.pdf`, S. 14–104
- Foliennotizen: `01_vorlesungen/v04-modellierung-uml/notizen.html`, Abschnitte zu den Folien 9, 11, 14, 15, 17, 18, 20, 21, 22, 24 und 25
- Literaturangabe der Folien: Rupp und Queins, 2012, S. 241–262
