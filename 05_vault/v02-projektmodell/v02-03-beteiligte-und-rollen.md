---
title: "Beteiligte und ihre Rollen"
chapter: "v02 · 02"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v02-projektmodell/ · PDF S. 40–45"
tags: [vorlesung/v02, thema/rollen, thema/projektorganisation]
updated: 2026-12-06
---

# Beteiligte und ihre Rollen

> [!note] Worum es geht
> Jedes Projekt hat zwei Seiten: den Kunden mit Fachbereich und IT-Bereich und das Projektteam mit seinen Rollen. Die Folien trennen beide Seiten sauber, weil die Aufgaben und die Verantwortlichkeiten verschieden sind.

## Zwei Seiten des Projekts

Jedes Projekt hat einen Auftraggeber, den Kunden, der ein bestimmtes anwendungsfachliches Ziel mit dem Projektergebnis verfolgt [Siedersleben, 2003, S. 7].

```mermaid
flowchart LR
    K[Kunde] --> P[Projektteam]
    subgraph Kunde
        FB[Fachbereich]
        IT[IT-Bereich]
    end
```

## Bereiche des Kunden

Der Kunde zerfällt in zwei Bereiche mit unterschiedlichen Aufgaben [Siedersleben, 2003, S. 7, PDF S. 42].

| Bereich | Aufgaben auf der Folie |
| --- | --- |
| Fachbereich | Die Abteilung oder Gruppe, deren Ziele durch das Projekt erreicht werden sollen, also der eigentliche Auftraggeber. Beschafft Budget und Ressourcen. Trifft grundsätzliche Entscheidungen und koordiniert das Projekt aus Auftraggebersicht. Hier sitzen die Endanwender. |
| IT-Bereich | Ist Auftragnehmer des Fachbereichs. Macht zum Teil Anwendungsentwicklung. Betrieb der produktiven Systeme, an ihn wird das im Projekt erstellte System übergeben. Sorgt auch für die Bereitstellung der Systembasis (Hardware, Netze, Systemsoftware). |

> [!warning] Typische Stolperfalle
> Der Kunde ist nicht eine Person und nicht eine Abteilung. Fachbereich und IT-Bereich stehen zueinander im Verhältnis Auftraggeber zu Auftragnehmer, beide zusammen sind der Kunde des Projekts.

## Das Projektteam

Kleine Projekte haben bis zu 5, mittlere bis zu 15, große 50 oder mehr Mitarbeiter. Teamarbeit ist in jedem Fall notwendig [Siedersleben, 2003, S. 8–9].

Rollen beschreiben die unterschiedlichen Aufgaben im Projekt. Für jede Rolle gibt es eine klare Verantwortung, klare Gestaltungsspielräume und klare Schnittstellen. Die Zuordnung von Mitarbeitern zu Rollen wird im Projekthandbuch festgehalten [PDF S. 44].

```mermaid
flowchart TD
    PM[Projektmanager] --> PL[Projektleiter]
    PM --> QB[Qualitätsbeauftragter]
    PL --> EN[Entwickler]
    PL --> AR[Softwarearchitekt]
```

## Die Rollen im Einzelnen

| Rolle | Verantwortung auf der Folie |
| --- | --- |
| Projektmanager (PM) | Gesamtverantwortung für das Projekt. Stellt notwendige Ressourcen zur Verfügung: Mitarbeiter, Budget, Räume. Verantwortung für die Besetzung der Projektrollen. |
| Projektleiter (PL) | Trägt Verantwortung für die Qualität der Ergebnisse. Leitet das Projektteam. Berichtet dem PM über den Projektfortschritt in Form von Statusberichten. |
| Chefdesigner (FCD, TCD) / Softwarearchitekt | Trägt technische und fachliche Verantwortung im Projekt. Verantwortlich für die Anwendungs- und Systemarchitektur. |
| Entwickler | Macht die eigentliche Arbeit, das heißt die Erstellung aller Bestandteile des Softwaresystems. |
| Qualitätsbeauftragter | Verantwortlich für die Qualitätssicherung. Erstellt den Qualitätsmanagementplan. Überwacht die Durchführung der qualitätssichernden Maßnahmen. |

> [!note] Weitere Rollen
> Je nach Projektkonstellation gibt es weitere oder andere Rollen. Die Aufzählung ist ein üblicher Satz, keine abschließende Liste.

## Rollen und Projektgröße

Die Zahl der Personen bestimmt, wie viele Rollen eine Person trägt [Siedersleben, 2003, S. 8–9, PDF S. 44]:

| Projektgröße | Aufteilung der Rollen |
| --- | --- |
| Klein | Eine Person erfüllt mehrere Rollen. |
| Mittel | Zwei oder drei Teilprojekte, jeweils mit Projektleiter und Chefdesigner. Der Projektmanager wird dann in Vollzeit für dieses eine Projekt eingesetzt. |
| Groß | Es kann sogar mehrere Projektmanager mit einem Gesamtverantwortlichen geben. |

## Prüfungsrelevant

- Fachbereich und IT-Bereich unterscheiden können, mit Auftraggeber- und Auftragnehmerrolle.
- Die fünf Rollen und je eine Verantwortung nennen können.
- PM und PL auseinanderhalten: Gesamtverantwortung und Ressourcen gegen Ergebnisqualität und Teamleitung.
- Die Zuordnung von Rollen zu Personen hängt an der Projektgröße und steht im Projekthandbuch.
- Drei Merkmale einer Rolle: klare Verantwortung, klare Gestaltungsspielräume, klare Schnittstellen.

## Quelle

- Foliensatz: `01_vorlesungen/v02-projektmodell/v02-projektmodell.pdf`, S. 40–45
- Foliennotizen: `01_vorlesungen/v02-projektmodell/notizen.html`
- [[v02-00-ueberblick|Überblick V02]] · [[v02-02-struktur-des-vorgehens|Struktur des Vorgehens]] · [[v02-04-phasen-und-ergebnisse|Phasen und Ergebnisse]]
