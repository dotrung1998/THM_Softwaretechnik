---
title: "Die Bausteine der Spezifikation"
chapter: "v03 · 04 Bausteine der Spezifikation"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v03-systemspezifikation/ · PDF S. 60–74"
tags: [vorlesung/v03, thema/bausteine, thema/projektgrundlagen]
updated: 2026-12-06
---

# Die Bausteine der Spezifikation

> [!note] Worum es geht
> Der Baukasten, aus dem eine Spezifikation besteht. Die Vorlesung leitet ihn aus dem Aufbau betrieblicher Informationssysteme ab und stellt die erste Bausteingruppe vor, die Projektgrundlagen.

## Erst von außen, dann von innen

Betriebliche Informationssysteme, also Warenwirtschaft, Kontoführung, Vertragsverwaltung oder Studierendenverwaltung, sind bei aller Vielfalt immer wieder gleich aufgebaut. An dieser Struktur orientiert sich der Aufbau der Spezifikation.

```mermaid
flowchart TB
    subgraph AUSSEN["Sicht von außen"]
        B1["B1 Dialoge"]
        B3["B3 Druckausgaben"]
        B2["B2 Batch"]
        S1["S1 Nachbarsystem-Schnittstellen"]
        S2["S2 Datenmigration"]
        S3["S3 Inbetriebnahme"]
    end
    subgraph INNEN["Anwendungskern und Subsysteme"]
        F2["F2 Anwendungsfälle"]
        F3["F3 Anwendungsfunktionen"]
        D1["D1 Datenmodell"]
        D2["D2 Datentypen"]
        N1["N1 Nichtfunktionale Anforderungen"]
    end
    AUSSEN --> INNEN
```

> [!note] Die Formen der Grafik
> Knoten stehen für Systeme, die als Ganzes in Betrieb sind, Altsysteme sind gestrichelt, weil das neue System sie ablöst. Die Komponente ist ein abgeschlossener Softwarebaustein mit Schnittstellen, der Anwendungsfall eine Ellipse wie in der UML, die Anwendungsfunktion trägt das Zeichen für ein Unterprogramm, der Zylinder steht für einen Datenbestand.

> [!tip] Von außen nach innen
> Vom Anwender her hat das System Dialoge (B1) und Druckausgaben (B3), Batch-Läufe (B2) laufen zeitgesteuert ohne Anwender, etwa der nächtliche Zinslauf. Mit Nachbarsystemen werden Daten ausgetauscht (S1), Altsysteme werden abgelöst (S2 Datenübernahme, S3 Übergang).

## Der Baukasten

Jeder Baustein ist eine Anleitung für einen bestimmten Teil der Spezifikation. Welche Bausteine verwendet werden, entscheidet jedes Projekt selbst (Siedersleben, 2003, S. 50 f.).

| Gruppe | Bausteine |
| --- | --- |
| Projektgrundlagen | P1 Ziele und Rahmenbedingungen, P2 Architekturüberblick |
| Abläufe und Funktionen | F1 Geschäftsprozesse, F2 Anwendungsfälle, F3 Anwendungsfunktionen |
| Daten | D1 Datenmodell, D2 Datentypenverzeichnis |
| Benutzerschnittstelle | B1 Dialogspezifikation, B2 Batch, B3 Druckausgaben |
| Schnittstellen zu Alt- und Nachbarsystemen | S1 Nachbarsystem-Schnittstellen, S2 Datenmigration, S3 Inbetriebnahme |
| Ergänzende Bausteine | E1 Leseanleitung, E2 Glossar |
| Übergreifendes | N1 Nichtfunktionale Anforderungen, N2 Querschnittskonzepte |

> [!warning] Zwei Geltungsbereiche
> Die Gruppen P, E und N beziehen sich auf das Gesamtsystem und werden für ein Teilprojekt nur bei Bedarf präzisiert. Alle anderen Bausteine, also F, D, B und S, erstellt man je Teilsystem. Große Projekte sind erst machbar, wenn sie in überschaubare Teilprojekte aufgeteilt sind, Projekte über etwa sieben Personenjahre sollte man aufteilen.

## Andere Gliederungen, dieselben Aspekte

Neben Siedersleben gibt es weitere Gliederungsvorschläge. Die Vorlesung vergleicht sie Aspekt für Aspekt.

| Aspekt | Siedersleben | Volere | IEEE 830 |
| --- | --- | --- | --- |
| Ziele und Rahmen | P1 | Purpose of the Project, Mandated Constraints | Purpose, Scope, Constraints |
| Umfeld und Nachbarsysteme | P2, S1 | Scope of the Work | Product Perspective, External Interfaces |
| Abläufe und Funktionen | F1, F2, F3 | Scope of the Product, Functional Requirements | Product Functions, Functions |
| Daten | D1, D2 | Business Data Model and Data Dictionary | Logical Database Requirements |
| Benutzerschnittstelle | B1, B2, B3 | Look and Feel, Usability and Humanity | User Interfaces |
| Nichtfunktionales | N1, N2 | Performance, Operational, Security | Software System Attributes |
| Übergang vom Altsystem | S2, S3 | Migration to the New Product | nicht vorgesehen |
| Begriffe | E2 | Naming Conventions and Terminology | Definitions, Acronyms, Abbreviations |

> [!tip] Die Gliederungen unterscheiden sich in Namen, Reihenfolge und Gewichtung, kaum im Inhalt
> Wer die Bausteine nach Siedersleben kennt, findet sich deshalb auch in einer Spezifikation nach Volere oder IEEE 830 zurecht. Unterschiede zeigen sich an den Rändern, etwa beim Übergang vom Altsystem, den IEEE 830 nicht eigens behandelt, und bei der Trennung von Dialog, Batch und Druckausgaben.

## Bausteingruppe Projektgrundlagen

### P1 Ziele und Rahmenbedingungen

Der erste und wichtigste Baustein der Spezifikation. Auf wenigen Seiten beschreibt er vier Dinge.

| Frage | Inhalt |
| --- | --- |
| Warum? | was man sich vom Projekt verspricht, etwa kürzere Durchlaufzeiten oder die Ablösung eines Altsystems |
| Erfolg? | woran der Erfolg gemessen wird, möglichst an prüfbaren Größen |
| Was nicht? | Ausgrenzungen und Provisorien im Übergang |
| Wozu? | eine Vereinbarung, die falsche Erwartungen dämpft und Zuständigkeiten klärt |

> [!warning] Keine Rückzugslinie
> Der Text ist nicht die Rückzugslinie, hinter der sich das Team in Krisen versteckt. Er ist eine Vereinbarung zwischen den beteiligten Parteien. Wer ihn liest, sind Entscheider, deshalb bleibt er kurz, eine Seite, höchstens drei.

### P2 Architekturüberblick

Der Architekturüberblick beschreibt aus Anwendungssicht, wie sich das neue System in die vorhandene Anwendungslandschaft einbettet. Am Beispiel eines neuen Schadensystems einer Kfz-Versicherung:

```mermaid
flowchart LR
    S["Schadensystem<br/>neu"]
    V["Vertragssystem"]
    P["Partnersystem<br/>Kunden und Halter"]
    K["Kundenportal"]
    Z["Zahlungsverkehr"]
    D["Dokumentenarchiv"]
    A["Auskunftei<br/>Bonität"]
    G["Gutachterbüros"]
    W["Partnerwerkstätten"]
    R["Rückversicherer"]
    V --- S
    P --- S
    K --- S
    Z --- S
    D --- S
    A --- S
    G --- S
    W --- S
    R --- S
```

> [!warning] Der vergessene Partner
> Allein die vollständige Aufzählung dieser Systeme ist eine wichtige und keinesfalls zu unterschätzende Aufgabe. Sie gelingt selten auf Anhieb, da manche Verbindung nur einzelnen Fachleuten bekannt ist. Ein vergessener Partner taucht spätestens bei der Integration als ungeplante Schnittstelle wieder auf.

> [!note] Nicht zu verwechseln
> Mit der Softwarearchitektur aus der Systemkonstruktion ist der Architekturüberblick nicht zu verwechseln. Er zeigt das System als Ganzes in seiner Umgebung, nicht seinen inneren Aufbau.

## Prüfungsrelevant

- Die Bausteine mit ihren Kürzeln aufzählen können, das ist die sicherste Prüfungsfrage dieses Abschnitts.
- Die Gruppen P, E und N dem Gesamtsystem zuordnen, F, D, B und S dem Teilsystem.
- Die vier Fragen von P1 nennen.
- P2 gegen die Softwarearchitektur abgrenzen.
- Die drei Gliederungen über ihre Aspekte vergleichen.

## Quelle

- Foliensatz: `01_vorlesungen/v03-systemspezifikation/v03-systemspezifikation.pdf`, S. 60–74
- Foliennotizen: `01_vorlesungen/v03-systemspezifikation/notizen.html`, Folie 33 bis 36
- Vorher: [[v03-04-anforderungen-ermitteln-und-dokumentieren]], weiter: [[v03-06-ablaeufe-und-funktionen]]
- Übersicht: [[v03-00-ueberblick]]
