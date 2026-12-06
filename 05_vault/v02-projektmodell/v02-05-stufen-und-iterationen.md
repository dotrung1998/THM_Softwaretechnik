---
title: "Stufen und Iterationen"
chapter: "v02 · 04"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v02-projektmodell/ · PDF S. 73–77"
tags: [vorlesung/v02, thema/stufen, thema/iterationen]
updated: 2026-12-06
---

# Stufen und Iterationen

> [!note] Worum es geht
> Zwei Antworten auf die Grenzen des reinen Phasenmodells: Stufen liefern ein System in mehreren Releases aus, Iterationen wiederholen Spezifikation bis Integration innerhalb einer Stufe.

## Stufen

Die Folie nennt fünf Aussagen zur Stufung [Siedersleben, 2003, S. 17, PDF S. 74]:

- Ein größeres System wird oft in mehreren Stufen eingeführt.
- Eine Stufe ist ein für sich lauffähiges Teilsystem.
- Oft überlappen sich Projektstufen.
- Jede Stufe hat die auf den vorangehenden Folien beschriebenen Phasen und Ergebnisse.
- Querschnittliche Aufgaben für Projekt- und Qualitätsmanagement werden zusammengefasst.

Die Abbildung zeigt die Teamgröße über die Projektlaufzeit bei drei sich überlappenden Stufen, über rund 36 Monate.

```mermaid
flowchart LR
    subgraph Stufe1[Stufe 1]
        S1S[Spezifikation] --> S1K[Konstruktion] --> S1I[Implementierung] --> S1E[Integration und Einführung]
    end
    subgraph Stufe2[Stufe 2]
        S2S[Spezifikation] --> S2K[Konstruktion] --> S2I[Implementierung] --> S2E[Integration und Einführung]
    end
    subgraph Stufe3[Stufe 3]
        S3S[Spezifikation] --> S3K[Konstruktion] --> S3I[Implementierung] --> S3E[Integration und Einführung]
    end
    S1S -.-> S2S
    S1K -.-> S2K
    S2S -.-> S3S
```

> [!tip] Merksatz
> Eine Stufe ist ein Release, kein Arbeitsschritt. Jede Stufe durchläuft das ganze Modell und endet mit einem produktiv nutzbaren Teilsystem.

## Vor- und Nachteile der Stufung

Die Folie stellt beide Seiten gegenüber [Siedersleben, 2003, S. 17].

| Vorteile der Stufung | Nachteile der Stufung |
| --- | --- |
| Senkung des Risikos | Integration und Abnahme erfolgen mehrfach |
| Sammeln von Erfahrung zur Nutzung in späteren Stufen | Häufig sind Provisorien für die temporäre Anbindung von Teilsystemen an Alt- und Nachbarsysteme erforderlich |
| Zerlegung in beherrschbare Teile | |
| Früher fachlicher Nutzen des ersten Anwendungsteils | |
| Oft wird die Stufung auch zur organisatorischen Gliederung in Teilprojekte genutzt | |

> [!warning] Typische Stolperfalle
> Die Stufung vervielfacht Integration, Abnahme und Provisorien. Wer nur die Vorteile sieht, plant den Aufwand für die Übergänge zu knapp.

## Iterationen

Die Definition der Folie [Siedersleben, 2003, S. 6, PDF S. 76]:

> Iteration: Innerhalb einer Stufe, also ohne Zwischenauslieferung eines produktiven Systems, werden in kurzen Abständen die Phasen Spezifikation bis Integration wiederholt.

Dafür nennt die Folie zwei Ziele.

| Ziel | Formulierung auf der Folie |
| --- | --- |
| A | eine evolutionäre Entwicklung entlang der erst mit dem wachsenden System entstehenden und präzisierbaren fachlichen Anforderungen |
| B | eine Beschleunigung der Projektdurchführung durch systematische Parallelität der n+1-ten Spezifikation mit der n-ten Konstruktion und Implementierung |

## Kurz-iteratives Vorgehen innerhalb der Stufen

Die Übersicht auf S. 77 ordnet Spezifikation und Realisierung einander zu [Siedersleben, 2003, S. 18].

| Strang | Bausteine auf der Folie |
| --- | --- |
| Spezifikation | Releaseplanung, Iterationsplanung, Fachgrobkonzept, mehrere Fachfeinkonzepte, Iterationen 1 bis x, Testvorbereitung, Releasetest und Produktionsübergabe |
| Realisierung | Technologieentscheidung, technische Konstruktion (technische Architektur, Design, SEU, Durchstiche), Anwendungskonstruktion und Implementierung je Iteration, Produktionsvorbereitung, Refactoring |

```mermaid
flowchart LR
    subgraph Spezifikation
        RP[Releaseplanung] --> IP[Iterationsplanung] --> FG[Fachgrobkonzept] --> FF[Fachfeinkonzepte] --> TV[Testvorbereitung] --> RT[Releasetest und Produktionsübergabe]
    end
    subgraph Realisierung
        TE[Technologieentscheidung] --> TK[Technische Konstruktion] --> AK[Anwendungskonstruktion und Implementierung] --> PP[Produktionsvorbereitung]
    end
    FF -.->|übersetzt in| AK
```

> [!note] Einordnung
> Iteration und Stufe sind nicht dasselbe. Die Stufe endet mit einer Auslieferung, die Iteration nicht. Erst eine Stufe liefert ein produktives System.

## Prüfungsrelevant

- Stufe und Iteration definitorisch trennen können.
- Die fünf Aussagen zur Stufung und die Vor- und Nachteile aus der Tabelle.
- Die zwei Ziele von Iterationen.
- Die Zuordnung von Spezifikations- und Realisierungsstrang im kurz-iterativen Vorgehen.

## Quelle

- Foliensatz: `01_vorlesungen/v02-projektmodell/v02-projektmodell.pdf`, S. 73–77
- Foliennotizen: `01_vorlesungen/v02-projektmodell/notizen.html`
- [[v02-00-ueberblick|Überblick V02]] · [[v02-04-phasen-und-ergebnisse|Phasen und Ergebnisse]] · [[v02-06-bilanz-2026-cognitive-debt|Bilanz 2026]]
