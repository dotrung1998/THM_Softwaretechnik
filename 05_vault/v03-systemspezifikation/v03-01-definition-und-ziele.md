---
title: "Definition und Ziele der Spezifikation"
chapter: "v03 · 01 Definition und Ziele"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v03-systemspezifikation/ · PDF S. 4–15"
tags: [vorlesung/v03, thema/spezifikation, thema/lastenheft]
updated: 2026-12-06
---

# Definition und Ziele der Spezifikation

> [!note] Worum es geht
> Warum Softwareprojekte trotz guter Absicht scheitern, was eine Spezifikation ist und welche drei Rollen sie im Projekt spielt. Am Ende steht die Frage, für wen das Dokument eigentlich geschrieben wird.

## Der Einstieg: Anwender und Entwickler verstehen sich nicht

Die Folie zitiert die Karikatur »Was der Anwender wollte« nach Siedersleben (2003, S. 21). Sie zeigt sechs Stationen vom Wunsch bis zum Ergebnis.

| Station | Was sie zeigt |
| --- | --- |
| Was der Anwender wollte | die ursprüngliche Vorstellung |
| Wie es der Anwender dem Programmierer sagte | die mündliche Beschreibung |
| Was der Programmierer verstanden hat | das Missverständnis |
| Was der Programmierer bauen wollte | der erste Entwurf |
| Was der Programmierer tatsächlich gebaut hat | die Umsetzung |
| Was der Anwender tatsächlich gebraucht hätte | der reale Bedarf |

> [!note] Herkunft
> Die Abbildung ist eine Spielart des »Tree Swing«-Cartoons, der seit etwa 1970 in vielen Fassungen kursiert.

## Wie häufig Projekte scheitern

Die Zahlen der Standish Group (CHAOS 2020) teilen Softwareprojekte in drei Gruppen.

| Anteil | Ergebnis |
| --- | --- |
| ca. 30 % | erfolgreich abgeschlossen im Zeit- und Kostenrahmen, mit zufriedenstellendem Ergebnis |
| ca. 50 % | im Großen und Ganzen abgeschlossen, aber Aufwand oder Termin überschritten oder Qualitätsziele nicht erreicht |
| ca. 20 % | nicht erfolgreich oder abgebrochen |

> [!warning] Der Anlass der Vorlesung
> Nur rund ein Drittel der Projekte erreicht das Ziel ohne Abstriche. Die Spezifikation ist der Hebel, an dem sich das ändern lässt.

## Vier Erfolgsfaktoren

Nach Siedersleben (2003, S. 22) sind die wichtigsten Erfolgsfaktoren für ein Softwareprojekt:

1. Die Stabilität der Anforderungen über den Projektzeitraum hinweg.
2. Die Disziplin beim Änderungs-Management.
3. Das Maß, in dem die Projektbeteiligten die Projektziele verstehen.
4. Das Maß, in dem die Anwender und Kunden an der Projektarbeit beteiligt werden.

> [!tip] Merksatz
> Alle vier Faktoren betreffen die Anforderungen, nicht die Technik. Wer die Anforderungen stabil hält und Änderungen diszipliniert führt, gewinnt den größten Teil der Erfolgschance.

## Was eine Systemspezifikation ist

Das Zitat von Denert und Siedersleben (1991) auf der Abschnittsfolie:

> Die Systemspezifikation eines Informationssystems definiert dessen Schnittstellen zur Umwelt, d. h. zu seinen menschlichen Benutzern und meist auch zu anderen (Nachbar-) Systemen. […] Sie ist das wichtigste Projektdokument, denn sie legt fest, was die Anwender (Auftraggeber) bekommen sollen bzw. was die Entwickler (Auftragnehmer) zu realisieren haben.

## Anforderungsspezifikation, Lastenheft, Pflichtenheft

Die Folie stellt drei Begriffe nebeneinander. Alle drei sind Anforderungsspezifikationen.

| Begriff | Definition | Herkunft |
| --- | --- | --- |
| Anforderungsspezifikation | eine systematisch dargestellte Sammlung von Anforderungen (typischerweise für ein System oder eine Komponente), die vorgegebenen Kriterien genügt | Pohl und Rupp (2021) |
| Lastenheft | die vom Auftraggeber festgelegte Gesamtheit der Forderungen an die Lieferung und Leistungen eines Auftragnehmers innerhalb eines Auftrags | DIN 69901-5 |
| Pflichtenheft | das vom Auftragnehmer erarbeitete Realisierungsvorhaben aufgrund der Umsetzung des vom Auftraggeber vorgegebenen Lastenhefts | DIN 69901-5 |

> [!tip] Kurz gesagt
> Im Lastenheft fordert der Auftraggeber. Im Pflichtenheft antwortet der Auftragnehmer mit seiner Lösung. Beide sind Anforderungsspezifikationen.

## Drei Ziele der Softwarespezifikation

Nach Siedersleben (2003, S. 23) leistet die Spezifikation dreierlei. Zu jedem Ziel nennt die Vorlesung eine Folge.

| Rolle | Was sie leistet | Was daraus folgt |
| --- | --- | --- |
| Vertrag | legt die fachlichen Anforderungen und Inhalte eines Informationssystems verbindlich fest | Maßstab der Abnahme, was drinsteht, ist geschuldet, was fehlt, wird zur Nachforderung |
| Bauplan | ist die Vorgabe für Systemkonstruktion und Realisierung (Implementierung) | Grundlage der Konstruktion, Lücken füllen sonst die Entwickler nach eigenem Ermessen |
| Dokumentation | ist Bestandteil der Projekt- und Systemdokumentation | Gedächtnis des Systems, gilt über das Projekt hinaus für Test, Wartung und Weiterentwicklung |

> [!warning] Zwei typische Folgen
> Eine fehlende Anforderung wird nicht einfach weggelassen, sie wird zur Nachforderung und damit zum Nachtrag. Eine unklare Anforderung bleibt nicht offen, sie wird von den Entwicklern stillschweigend entschieden.

## Lesergruppen der Spezifikation

Die Spezifikation hat mehrere Lesergruppen mit unterschiedlichen Aufgaben:

- Anwender und Fachbereich
- Design- und Entwicklungsteam
- Qualitätsbeauftragte
- Projektleitung und Projektmanagement

Die Folie zeigt daneben den Weg der Anforderungen aus Vorlesung 2. Der Fachbereich denkt fachlich, das IT-Projektteam denkt technisch, dazwischen liegen das Abstimmen und das Präzisieren.

```mermaid
flowchart LR
    F["Fachbereich<br/>denkt fachlich"] -->|Anforderungen abstimmen| S["Spezifikation"]
    S -->|präzisieren| I["IT-Projektteam<br/>denkt technisch"]
    I --> S
```

> [!warning] Das eigentliche Problem
> Die Heterogenität dieser Lesergruppen ist das eigentliche Problem. Die Menschen, die das Dokument lesen sollen, haben nicht nur verschiedene Aufgaben und damit verschiedene Interessen. Sie sprechen oft unterschiedliche Sprachen, wenn es darum geht, ihre Anforderungen an ein Software-System zu beschreiben und zu diskutieren. Es ist nicht einfach, es allen recht zu machen.

## Prüfungsrelevant

- Drei Ziele der Spezifikation mit ihrer jeweiligen Folge nennen können.
- Lastenheft und Pflichtenheft unterscheiden, beide sind Anforderungsspezifikationen nach DIN 69901-5.
- Die vier Erfolgsfaktoren nach Siedersleben wiedergeben.
- Die Lesergruppen aufzählen und die Heterogenität als Kernproblem benennen.
- Die Standish-Zahlen 30, 50, 20 Prozent als Begründung der Vorlesung einordnen.

## Quelle

- Foliensatz: `01_vorlesungen/v03-systemspezifikation/v03-systemspezifikation.pdf`, S. 4–15
- Foliennotizen: `01_vorlesungen/v03-systemspezifikation/notizen.html`
- Zurück zur Übersicht: [[v03-00-ueberblick]]
- Weiter: [[v03-02-spezifikationsmethoden]]
