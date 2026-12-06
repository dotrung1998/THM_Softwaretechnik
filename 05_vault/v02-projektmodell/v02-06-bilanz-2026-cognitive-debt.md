---
title: "Bilanz 2026 · Cognitive Debt"
chapter: "v02 · Bilanz"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v02-projektmodell/ · PDF S. 78–80"
tags: [vorlesung/v02, thema/ki, thema/cognitive-debt, thema/bilanz]
updated: 2026-12-06
---

# Bilanz 2026 · Cognitive Debt

> [!note] Worum es geht
> Siedersleben beschreibt den Stand von 2003. Die Bilanz prüft, was am Projektmodell unter Coding Agents noch gilt, und ergänzt es um eine neue Schuldenart.

## Vier Verschiebungen

Die Gegenüberstellung von 2003 und heute [eigene Einschätzung, Stand 10/2026, PDF S. 79].

| Stelle | 2003 | Heute |
| --- | --- | --- |
| Teamgebirge | Das Team ist in der Implementierung am größten. | Der Gipfel wird flacher. Der Engpass wandert in Spezifikation, Review und Integration. |
| Team und Rollen | Bis 5, bis 15, ab 50 Mitarbeiter. Der Entwickler „macht die eigentliche Arbeit“. | Kleinere Teams. Entwickler steuern und prüfen Agenten, die Verantwortung bleibt. |
| Spezifikation | Fachkonzept als Dokument für Fachbereich und IT-Team. | Klickbare Prototypen statt Mockups. Dritter Leser der Spezifikation: der Agent. |
| Iterationen | Für größere Projekte kein kurz-iteratives Vorgehen. | Iterationen kosten einen Bruchteil. Evolutionäre Entwicklung wird zum Normalfall. |

Der Schluss der Folie:

> Die Arbeit verteilt sich neu, das Modell bleibt: Phasen, Rollen als Verantwortung und die Abnahme als juristischer Akt gelten weiter.

> [!tip] Merksatz
> Verschoben hat sich die Verteilung der Arbeit, nicht die Ordnung des Vorgehens. Phasen, Verantwortung und Abnahme tragen weiter.

## Belege hinter der Bilanz

Die Foliennotiz zur Bilanz sammelt die Belege, Stand Oktober 2026 [notizen.html, Folie 36].

| Bereich | Befund der Notiz |
| --- | --- |
| Teamgebirge | Faros AI 2025, Hersteller-Telemetrie mit 10.000 Entwicklern in 1.255 Teams: Teams mit hoher KI-Nutzung mergen 98 % mehr Pull Requests, die Review-Zeit steigt aber um 91 %. Auf Organisationsebene keine messbare Verbesserung der Liefermetriken. |
| Stabilität | DORA 2025: KI wirkt als Verstärker, höhere Instabilität. |
| Tempo | METR 2025: erfahrene Entwickler 19 % langsamer. Folgestudie 02/2026 schätzt 18 % schneller bei den ursprünglichen Teilnehmern und 4 % schneller bei neuen, beides nicht signifikant und laut METR unzuverlässig. |
| Team und Rollen | Vilas Boas et al. 2026: ein Staff Engineer mit vier Agenten liefert ein für vier Personen geplantes Vorhaben in der halben Zeit. Grenze sind Qualität der Spezifikation und Wissen über das Unternehmen, nicht das Modell. Gegenposition: Koordinationsaufwand nach Brooks gilt auch für Agenten. |
| Spezifikation | Prototypen ersetzen das Fachkonzept nicht, sie schärfen es. Skepsis gegenüber Spec-Driven Development bei Böckeler: viel Vorab-Spezifikation, Agenten halten sich nicht zuverlässig daran. Ein Prototyp wirkt fertig und zeigt keine nicht-funktionalen Anforderungen. |
| Iterationen | Die Verschiebung stammt aus der agilen Bewegung, KI verstärkt sie nur. DORA 2025: kleine Arbeitspakete werden mit KI wichtiger, nicht unwichtiger. |
| Unverändert | Phasen, Kunde mit Fachbereich und IT-Bereich, Abnahme als juristischer Akt. |

> [!warning] Typische Stolperfalle
> Ein klickbarer Prototyp sieht fertig aus. Er zeigt weder die nicht-funktionalen Anforderungen noch die Entscheidungen, die ein Fachkonzept festhält.

## Drei Arten von Schulden

Die Folie stellt drei Schuldenarten nebeneinander [Storey, 2026, PDF S. 80]:

| Schuldenart | Wo sie sitzt | Was sie beschreibt |
| --- | --- | --- |
| Technical Debt | im Code | Entscheidungen, die das System schwerer änderbar machen. |
| Cognitive Debt | in den Köpfen | Das gemeinsame Verständnis vom System erodiert, auch bei lesbarem Code. |
| Intent Debt | in den Dokumenten | Ziele und Begründungen sind nirgends festgehalten, weder für Menschen noch für Agenten. |

> [!tip] Merksatz
> Code entsteht schneller, als das Team ihn versteht. Das ist der Kern der Cognitive Debt.

## Was dagegen hilft

Die Folie nennt zwei Stellen [PDF S. 80].

- In der Implementierung: Mindestens ein Mensch versteht jede KI-erzeugte Änderung, bevor sie ausgeliefert wird. Festhalten, warum sich etwas ändert.
- Im Review: Nicht nur Fehlersuche, sondern der Kontrollpunkt, an dem das Team sein gemeinsames Verständnis wiederherstellt.

Der Schluss der Folie: Tempo ohne Verständnis trägt nicht. Definierte Zwischenergebnisse halten die Absicht fest, das Projektmodell wirkt gegen Intent Debt.

## Hintergrund aus der Foliennotiz

Die Notiz zur Folie Cognitive Debt nennt den Ursprung und die Warnzeichen [notizen.html, Folie 37]:

- Cognitive Debt nach Margaret-Anne Storey (University of Victoria), Blogbeitrag 09.02.2026 und arXiv 2603.22106 („Triple Debt Model“, konzeptioneller Rahmen, kein Experiment).
- Ausgangspunkt: Peter Naur, „Programming as Theory Building“ (1985). Ein Programm ist eine Theorie in den Köpfen der Entwickler, verteilt über das Team.
- Anekdote: Studierendenteams bauen ein Semester lang ein Produkt. In Woche 7 oder 8 kann ein Team keine einfache Änderung mehr machen, ohne etwas zu zerbrechen. Vermutet wurde Technical Debt, tatsächlich konnte niemand mehr erklären, warum Entscheidungen getroffen wurden und wie die Teile zusammenhängen.
- Warnzeichen: Zögern vor Änderungen aus Angst vor Nebenwirkungen, Wissen hängt an ein oder zwei Personen, das System wird zur Blackbox.
- Mehr Agenten heißt mehr Koordination und mehr unsichtbare Entscheidungen. Agenten können Änderungen zusammenfassen, die menschliche Aufnahmefähigkeit bleibt die Grenze.
- Anthropic 01/2026, randomisiert mit rund 50 Entwicklern an einer unbekannten Python-Bibliothek: Die KI-Gruppe erreichte im Verständnistest etwa 50 % gegenüber 67 %, der größte Rückstand lag beim Debugging. Wer die KI nach Konzepten fragte statt Code erzeugen zu lassen, schnitt gut ab. Die Zahlen stammen aus Sekundärquellen.

> [!note] Einordnung
> Der Merksatz der Vorlesung, Zwischenergebnisse wirkten gegen Intent Debt, ist die Lesart dieser Vorlesung, nicht Storeys Aussage.

## Prüfungsrelevant

- Die vier Stellen der Verschiebung mit je einem 2003- und einem Heute-Satz.
- Was unverändert bleibt: Phasen, die zwei Bereiche des Kunden, die Abnahme als juristischer Akt.
- Die drei Schuldenarten und wo sie sitzen.
- Die zwei Gegenmaßnahmen, in der Implementierung und im Review.
- Cognitive Debt von Technical Debt unterscheiden können.

## Quelle

- Foliensatz: `01_vorlesungen/v02-projektmodell/v02-projektmodell.pdf`, S. 78–80
- Foliennotizen: `01_vorlesungen/v02-projektmodell/notizen.html`, Folie 36 und Folie 37
- [[v02-00-ueberblick|Überblick V02]] · [[v02-05-stufen-und-iterationen|Stufen und Iterationen]] · [[pruefungsvorbereitung|Prüfungsvorbereitung]]
