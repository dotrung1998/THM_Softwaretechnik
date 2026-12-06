---
title: "Der Architekturbegriff"
chapter: "v05 · Einstieg"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v05-softwarearchitektur/ · PDF S. 3–15"
tags: [vorlesung/v05, thema/architekturbegriff]
updated: 2026-12-06
---

# Der Architekturbegriff

> [!note] Worum es geht
> Der Einstieg klärt, was mit „Architektur“ gemeint ist, woher das Wort kommt und warum dieselbe Architektur von verschiedenen Beteiligten unterschiedlich beurteilt wird.

## Zwei Bedeutungen in einem Satz

> [!tip] Merksatz
> Jedes Software-System besitzt eine Struktur, das ist seine Architektur. Gleichzeitig bedeutet Software-Architektur auch die Lehre vom Software-Entwurf. (PDF S. 3, zitiert nach Siedersleben 2003)

Der Begriff meint also das Ergebnis und die Tätigkeit zugleich.

## Herkunft des Begriffs

Die ursprüngliche Herkunft liegt im Bauwesen. Das lateinische Wort „architectura“ meint sowohl die Tätigkeit des Bauens als auch das Gebäude selbst (PDF S. 4).

> [!warning] Häufige Verkürzung
> Oft wird nur der Stil oder die Funktionalität eines Bauwerks als dessen Architektur betrachtet. Die Etymologie des Begriffs subsumiert jedoch die Tätigkeit und das Ergebnis.

## Bewertung hängt vom Standpunkt ab

Schon bei Gebäuden ist die Bewertung der Architektur nicht immer klar. Manche Häuser sind vorn schön und hinten hässlich. Der Bewohner freut sich über die geglückte Raumaufteilung, den Kaminkehrer stört der schwer zugängliche Kamin. Und wenn sich der Statiker verrechnet hat, wird auch der schönste Neubau einstürzen (PDF S. 5).

Dasselbe gilt für Softwaresysteme. Der Anwender braucht das System für seine tägliche Arbeit, der Systembetreiber garantiert die tägliche Verfügbarkeit, der Programmierer wartet die Software, entwickelt sie weiter oder will sie in anderen Projekten wiederverwenden (PDF S. 6).

> [!tip] Merksatz
> Eine Architektur ist nicht absolut gut oder schlecht. Sie ist es bezogen auf den Standpunkt dessen, der sie beurteilt.

## Der Zyklus von IST über PLAN zu SOLL

Die Folien übertragen ein Modell aus dem Architektur-Management auf Software (PDF S. 7–14). Architektinnen und Architekten bilden einen IST-Zustand auf Zwischenschritte ab und führen ihn zu einer Zielvorstellung, dem SOLL.

```mermaid
flowchart LR
    IST["IST<br/>Abbildung"] --> P1["PLAN 1"]
    P1 --> Pn["… PLAN n"]
    Pn --> SOLL["SOLL<br/>Zielvorstellung"]
    IST -.-> AB["Architekturbeschreibung"]
    SOLL -.-> SYS["System mit Architektur"]
```

Die Tätigkeiten dazu heißen Planen, Erschaffen und Pflegen. Auf der Seite der Architekturbeschreibung stehen Erstellen, Aktuell halten und Analysieren (PDF S. 9).

Die Folie stellt die Begriffe des Bauwesens und des Softwaresystems nebeneinander:

| Bauwesen | Softwaresystem |
| --- | --- |
| Architektinnen und Architekten, die Gebäude entwerfen und den Bau begleiten | Softwarearchitektinnen und -architekten, die Softwarestrukturen entwerfen und Entwurfsentscheidungen treffen |
| ein Gebäude aus Räumen, Wänden, Leitungen | ein Softwaresystem aus Komponenten, ihren Beziehungen und seiner Umgebung |
| Grundrisse, Ansichten, Schnitte | Datenmodelle, Bausteine und Komponenten, Schnittstellen, Verteilung |

## Was in einer Architekturbeschreibung steht

> [!note] Definition
> Die Architekturbeschreibung hält den Entwurf in Dokumenten fest. Im Bauwesen sind das Grundrisse, Ansichten und Schnitte. Im Softwaresystem sind es Datenmodelle, Bausteine und Komponenten, Schnittstellen und die Verteilung (PDF S. 14).

Der Begriff „Architektur-Management“ auf denselben Folien meint die Steuerung dieses Zyklus, also das Planen, Erschaffen und Pflegen über die Zeit.

## Prüfungsrelevant

- Doppelbedeutung von Architektur: Struktur des Systems und Lehre vom Entwurf.
- Herkunft aus dem Bauwesen, „architectura“ umfasst Tätigkeit und Ergebnis.
- Perspektivenabhängigkeit der Bewertung, Beispiel Anwender, Betreiber, Programmierer.
- Der Management-Zyklus IST, PLAN, SOLL und die drei Tätigkeiten Planen, Erschaffen, Pflegen.
- Inhalt einer Architekturbeschreibung: Datenmodelle, Bausteine, Schnittstellen, Verteilung.

## Quelle

- Foliensatz: `01_vorlesungen/v05-softwarearchitektur/v05-softwarearchitektur.pdf`, S. 3–15
- Foliennotizen: `01_vorlesungen/v05-softwarearchitektur/notizen.html`
- Kursseite: <https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v05-softwarearchitektur/>

Weiter: [[v05-00-ueberblick|Überblick v05]] · [[v05-02-was-ist-softwarearchitektur|Was ist Softwarearchitektur?]]
