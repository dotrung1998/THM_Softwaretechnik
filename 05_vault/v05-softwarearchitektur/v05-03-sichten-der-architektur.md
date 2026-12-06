---
title: "Sichten der Architektur"
chapter: "v05 · 01 Was ist Softwarearchitektur?"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v05-softwarearchitektur/ · PDF S. 30–41"
tags: [vorlesung/v05, thema/sichten, thema/arc42]
updated: 2026-12-06
---

# Sichten der Architektur

> [!note] Worum es geht
> Die Innensicht wird in Sichten zerlegt. Die Vorlesung stellt fünf Sichten nach Siedersleben und drei Sichten nach arc42 gegenüber und zeigt für jede, was sie zeigt, wie man sie darstellt und für wen sie gedacht ist.

## Warum überhaupt Sichten

Eine Sicht zeigt das System aus einer bestimmten Perspektive und lässt weg, was für sie keine Rolle spielt (PDF S. 32). Der Vergleich stammt aus dem Hausbau: Der wichtigste Plan zeigt den Grundriss mit Räumen und Türen. Wer die Heizung einbaut, braucht einen anderen Plan (Foliennotiz zu PDF S. 32).

## Fünf Sichten nach Siedersleben

PDF S. 30 listet die Innensicht nach Siedersleben (2003, S. 90–92):

| Sicht | Worum es geht |
| --- | --- |
| Komponentensicht | Fachliche und technische Komponenten: was sie leisten, wie man sie aufruft, welche Fehler sie behandeln |
| Laufzeitsicht | Prozesse, Threads und Dateien zur Laufzeit: wie sie kommunizieren, sich starten und beenden |
| Physische Sicht | Geräte, die das System allein oder mit anderen nutzt: Rechner, Bildschirme, Drucker, Leitungen |
| Erstellungssicht | Technische Einheiten (Quellen, Bibliotheken, Skripte), aus denen das System entsteht, und ihre Verteilung |
| Betreibersicht | Betrieb: installieren, starten und anhalten, Instanzen, Zwischenfälle, Datensicherung |

> [!tip] Merksatz
> Die Sichten sind Leitlinie bei der Analyse und Aufgabenliste beim Entwurf. Verantwortlich ist der Architekt für alle.

Die Betreibersicht fragt zum Beispiel, wie man das System installiert, ob es mehrfach in unterschiedlich parametrierten Instanzen läuft, was bei Ausfall eines Rechners zu tun ist und wie Datensicherungen eingespielt werden (Foliennotiz zu PDF S. 31).

## Zuordnung zu arc42

PDF S. 31 legt die Sichten nebeneinander. Für Betreiber- und Erstellungssicht kennt arc42 keine eigene Sicht, ihre Themen liegen dort bei den querschnittlichen Konzepten.

| Siedersleben | arc42 |
| --- | --- |
| Komponentensicht | Kap. 5 Bausteinsicht |
| Laufzeitsicht | Kap. 6 Laufzeitsicht |
| Physische Sicht | Kap. 7 Verteilungssicht |
| Erstellungssicht | Kap. 7 Verteilungssicht, Kap. 8 Konzept Build |
| Betreibersicht | Kap. 8 Konzept Betrieb |

> [!note] Einordnung
> Die Bausteinsicht entspricht weitgehend der Komponentensicht, die Verteilungssicht der physischen Sicht. Die Laufzeitsicht heißt in beiden gleich, zeigt in arc42 aber Abläufe zwischen Bausteinen an ausgewählten Szenarien statt einer Liste von Prozessen. (Foliennotiz zu PDF S. 31)

## Die drei Sichten nach arc42

Mit der Kontextabgrenzung als Ausgangspunkt bilden drei Sichten den Kern der Architekturdokumentation (PDF S. 32). Ausgangspunkt ist das System als Blackbox in seiner Umgebung.

| Sicht | Kapitel | Frage | Charakter |
| --- | --- | --- | --- |
| Bausteinsicht | Kap. 5 | Wie ist das System intern aufgebaut? | statisch |
| Laufzeitsicht | Kap. 6 | Wie läuft das System ab? | dynamisch |
| Verteilungssicht | Kap. 7 | In welcher Umgebung läuft das System ab? | technisch |

Zur Kontextabgrenzung (Kap. 3) gehören die Schnittstellen zu Nachbarsystemen, die Interaktionen mit wichtigen Stakeholdern und die wesentlichen Teile der umgebenden Infrastruktur (Foliennotiz zu PDF S. 32).

## Bausteinsicht

Die Bausteinsicht zeigt die statische Struktur: Bausteine mit Verantwortung, Schnittstellen und Abhängigkeiten (PDF S. 33).

| Gegenstand | Darstellung | Für wen |
| --- | --- | --- |
| die statische Struktur, Bausteine mit Verantwortung, Schnittstellen und Abhängigkeiten | Top-down in Ebenen, Black- und Whitebox im Wechsel, UML-Komponenten- und Paketdiagramm | Entwicklung und Test, die Projektleitung plant danach Arbeitspakete |

Die Verfeinerung beginnt mit der Kontextabgrenzung als Ebene 0. Ebene 1 zeigt das Gesamtsystem als Whitebox, jede weitere Ebene öffnet ausgewählte Blackboxes der vorigen (PDF S. 33–35).

- **Blackbox**: nur durch Verantwortlichkeit und externe Schnittstellen beschrieben, das Innenleben bleibt verborgen.
- **Whitebox**: eine geöffnete Blackbox, mit Übersichtsdiagramm, enthaltenen Bausteinen, deren Beziehungen und den Entwurfsentscheidungen, die zu dieser Struktur geführt haben.

```plantuml
@startuml
package "Ebene 0 · Kontextabgrenzung" {
  [Schadensystem] as SYS
}
actor "Sachbearbeitung" as SB
[Vertragssystem] as VS
[Zahlungsverkehr] as ZV
SB --> SYS
SYS --> VS
SYS --> ZV

package "Ebene 1 · Whitebox Schadensystem" {
  [Schadenerfassung] as SE
  [Schadenverwaltung] as SV
  [Deckungsprüfung] as DP
  [Regulierung] as RG
  [Datenhaltung (technisch)] as DH
}
SE ..> SV : «use»
SV ..> DP : «use»
SV ..> RG : «use»
SE ..> DH : «use»
SV ..> DH : «use»
@enduml
```

Das Beispiel ist angenommen, ein Schadensystem einer Kfz-Versicherung (Foliennotiz zu PDF S. 33). Die Ports am Rand der Whitebox stehen für die Außenschnittstellen aus der Kontextabgrenzung. Die gestrichelten Pfeile sind Abhängigkeiten mit dem Stereotyp «use».

> [!warning] Nicht beliebig tief verfeinern
> Für die Architektur genügt es, bis zu den Komponenten zu verfeinern, und auch das nur dort, wo es nötig ist. Klassen liegen so nah am Quellcode, dass ihre Beschreibung mit jeder Codeänderung nachgezogen werden müsste.

## Laufzeitsicht

Die Laufzeitsicht zeigt das Zusammenwirken der Bausteine zur Laufzeit, untereinander und mit Nachbarsystemen (PDF S. 36).

| Gegenstand | Darstellung | Für wen |
| --- | --- | --- |
| das Zusammenwirken der Bausteine zur Laufzeit, untereinander und mit Nachbarsystemen | wenige Szenarien, die für die Architektur zählen, UML-Sequenz-, Aktivitätsdiagramm oder Liste | Entwicklung, Test sowie Betrieb und Administration |

> [!tip] Merksatz
> Nur was für die Architektur zählt. Meist genügen zwei bis drei Szenarien.

Bewährte Szenarien sind die wichtigsten fachlichen Anwendungsfälle im Erfolgs- und Ausnahmefall, die Zusammenarbeit mit Nachbarsystemen samt Protokollen, der Systemstart, die Behandlung von Fehlersituationen und Abläufe mit Transaktionskontrolle (Foliennotiz zu PDF S. 36).

```mermaid
sequenceDiagram
    participant SB as Sachbearbeitung
    participant SE as Schadenerfassung
    participant SV as Schadenverwaltung
    participant DP as Deckungsprüfung
    participant VS as Vertragssystem
    participant DH as Datenhaltung

    SB->>SE: Schaden melden
    SE->>SV: anlegen(Schadenfall)
    SV->>DP: prüfen(Vertrag, Tag)
    DP->>VS: Vertrag lesen
    VS-->>DP: Vertrag
    DP-->>SV: gedeckt
    SV->>DH: speichern(Schadenfall)
    DH-->>SV: Schadennummer
    SV-->>SE: Bestätigung
    SE-->>SB: Bestätigung
```

Jeder Baustein und jede Schnittstelle, die in einem Szenario vorkommen, muss auch in der Bausteinsicht existieren.

## Verteilungssicht

Die Verteilungssicht verortet die Bausteine auf der technischen Infrastruktur aus Knoten und Kanälen (PDF S. 40).

| Gegenstand | Darstellung | Für wen |
| --- | --- | --- |
| die Verortung der Bausteine auf der technischen Infrastruktur aus Knoten und Kanälen | UML-Verteilungsdiagramm je Umgebung: Entwicklung, Test, Produktion | Betrieb, Hardwarearchitektur, Entwicklung, Projektleitung |

Ihre Elemente sind Knoten (Rechner, Firewalls, Router), Verteilungsartefakte (Instanzen von Bausteinen auf einem Knoten) und Kanäle (physische oder logische Verbindungen). Rechner und Leitungen allein ergeben noch keine Verteilungssicht, sondern einen Netzplan. Läuft ein System nur auf einem Rechner, kann die Sicht entfallen.

```plantuml
@startuml
node "Arbeitsplatz-PC × 120" as PC {
  [Webbrowser]
}
node "Anwendungsserver × 2 · Linux\nJava-Laufzeit" as APP {
  artifact "schaden-app.jar" {
    [Schadenerfassung]
    [Schadenverwaltung]
    [Deckungsprüfung]
    [Regulierung]
    [Datenhaltung]
  }
}
node "Datenbankserver\nPostgreSQL" as DB {
  database "Schadendatenbank"
}

PC --> APP : HTTPS · Intranet
APP --> DB : JDBC
APP --> [Vertragssystem] : REST
APP --> [Zahlungsverkehr] : SFTP · Datei
@enduml
```

Das Beispiel ist angenommen. Die Arbeitsplätze brauchen nur einen Webbrowser, installiert wird allein auf den Anwendungsservern und dem Datenbankserver (Foliennotiz zu PDF S. 40).

## Prüfungsrelevant

- Fünf Sichten nach Siedersleben mit je einem Satz Inhalt nennen können.
- Zuordnung Siedersleben zu arc42, inklusive der beiden Sichten ohne eigenes Gegenstück.
- Die drei arc42-Sichten mit Frage, Gegenstand, Darstellung und Leserkreis.
- Blackbox und Whitebox unterscheiden und die Ebenen der Bausteinsicht erklären.
- Warum die Laufzeitsicht aus Szenarien besteht und wie viele genügen.
- Elemente der Verteilungssicht: Knoten, Artefakt, Kanal.

## Quelle

- Foliensatz: `01_vorlesungen/v05-softwarearchitektur/v05-softwarearchitektur.pdf`, S. 30–41
- Foliennotizen: `01_vorlesungen/v05-softwarearchitektur/notizen.html` (Folie 17–21)
- Kursseite: <https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v05-softwarearchitektur/>

Weiter: [[v05-00-ueberblick|Überblick v05]] · [[v05-06-arc42|Die arc42-Methode]] · [[v05-04-prinzipien-des-architekturentwurfs|Prinzipien des Architekturentwurfs]]
