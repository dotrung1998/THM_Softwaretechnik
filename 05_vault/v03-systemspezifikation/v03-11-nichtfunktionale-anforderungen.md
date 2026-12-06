---
title: "Nichtfunktionale Anforderungen"
chapter: "v03 · 04 Bausteine der Spezifikation"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v03-systemspezifikation/ · PDF S. 167–182"
tags: [vorlesung/v03, thema/nichtfunktional, thema/pruefkriterium]
updated: 2026-12-06
---

# Nichtfunktionale Anforderungen

> [!note] Worum es geht
> Der Baustein N1. Er sammelt, was sich keinem einzelnen Anwendungsfall zuordnen lässt, und prägt gerade deshalb die Architektur. Am Ende steht die Frage, wie man eine solche Anforderung prüfbar macht.

## Was eine nichtfunktionale Anforderung ist

> [!tip] Definition
> Das IREB-Glossar (Glinz, 2020) bestimmt die nichtfunktionale Anforderung als eine Qualitätsanforderung oder eine Randbedingung. Der Begriff fasst also die beiden Arten zusammen, die neben den funktionalen Anforderungen stehen.

| Art | Aussage |
| --- | --- |
| funktionale Anforderung | was das System tun soll |
| Qualitätsanforderung | wie gut es das tun soll |
| Randbedingung | in welchem Rahmen es das tun soll |

Siedersleben (2003, S. 63) nennt als Beispiele Performance, Datenqualität, Flexibilität und Robustheit, alle vier sind Qualitätsanforderungen. Rahmenbedingungen des Projekts wie Termine, Budget und Ausgrenzungen beschreibt bei ihm schon der Baustein P1. In N1 stehen die Anforderungen an das System selbst, darunter Randbedingungen wie die vorgegebene Betriebsumgebung.

> [!warning] Warum ein eigener Baustein
> Nichtfunktionale Anforderungen lassen sich selten einem einzelnen Anwendungsfall zuordnen und werden deshalb leicht vergessen. Zugleich prägen sie die Architektur stärker als die funktionalen (Pohl und Rupp, 2021, S. 3–5). Ob ein Schadenfall nach zwei oder nach zwanzig Sekunden auf dem Bildschirm steht, entscheidet über Datenhaltung, Verteilung und Hardware. Wer sie spät entdeckt, findet die Architektur womöglich schon festgelegt.

## Gliederung nach Volere

Die Volere-Schablone von Suzanne und James Robertson (2012, Anhang A) hat 27 Abschnitte in fünf Teilen: Projekttreiber, Projektrandbedingungen, funktionale Anforderungen, nichtfunktionale Anforderungen und Projektthemen. Acht Abschnitte betreffen die nichtfunktionalen Anforderungen.

| Nr. | Abschnitt | Inhalt |
| --- | --- | --- |
| 10 | Look and Feel | Aussehen und Anmutung, Erscheinungsbild und Stil |
| 11 | Usability and Humanity | Benutzbarkeit, Erlernbarkeit, Verständlichkeit, Barrierefreiheit |
| 12 | Performance | Antwortzeiten, Genauigkeit, Verfügbarkeit, Robustheit, Kapazität, Skalierbarkeit |
| 13 | Operational and Environmental | die Umgebung, in der das System betrieben wird, und das Zusammenspiel mit anderen Systemen |
| 14 | Maintainability and Support | Wartbarkeit, Anpassbarkeit, Unterstützung im Betrieb |
| 15 | Security | Zugriff, Integrität, Datenschutz |
| 16 | Cultural | kulturelle Anforderungen, etwa Sprache und Konventionen der Benutzer |
| 17 | Compliance | rechtliche Anforderungen und Normen |

> [!note] Randbedingungen stehen bei Volere vorn
> Sie sind nicht Teil der nichtfunktionalen Anforderungen, sondern Abschnitt 3, Mandated Constraints. Sie gelten, bevor man über Anforderungen spricht, und schränken den Lösungsraum von Anfang an ein.

> [!tip] Andere Gliederungen
> ISO/IEC 25010 ordnet Qualitätsanforderungen nach Qualitätsmerkmalen wie Leistungseffizienz, Zuverlässigkeit, Sicherheit und Wartbarkeit, IEEE 830 nach Performance und Softwaresystemattributen. Welche Gliederung man wählt, ist zweitrangig. Sie dient vor allem als Checkliste, damit man mit den Stakeholdern über jede Art von nichtfunktionaler Anforderung spricht.

## Eine nichtfunktionale Anforderung beschreiben

Volere beschreibt jede einzelne Anforderung auf einem Formular, der »Snow Card«. Siedersleben (2003, S. 63) übernimmt den Standardaufbau: Kurzbeschreibung, Quelle, Prüfkriterium, Priorisierung, Abhängigkeiten und Konflikte. Volere ergänzt unter anderem Begründung, Hinweise auf weiteres Material und die Historie.

Die Felder beantworten fünf Fragen:

| Frage | Feld |
| --- | --- |
| Was ist gefordert? | Nummer, Typ (Abschnitt der Schablone, etwa 12 Performance), Bezug auf Ereignis oder Anwendungsfall, Beschreibung in einem Satz |
| Warum, und wer will es? | Begründung und Quelle, an die Quelle richten sich Rückfragen |
| Woran wird sie geprüft? | Prüfkriterium (Fit Criterion), das die Beschreibung messbar macht |
| Wie wichtig ist sie? | Zufriedenheit bei Erfüllung und Unzufriedenheit bei Nichterfüllung, je auf einer Skala von 1 bis 5, bei Siedersleben vor allem die Einteilung in unabdingbar und alle anderen |
| Womit hängt sie zusammen? | Abhängigkeiten und Konflikte |

> [!example] Ein typischer Konflikt
> Die Antwortzeit steht gegen die Sicherheit. Wer bei jedem Öffnen die Zugriffsrechte prüft, verliert Zeit. Solche Konflikte müssen erkannt und entschieden werden, bevor die Architektur steht.

> [!note] Die Form ist frei
> Dieselben Angaben lassen sich als Tabelle, als Abschnitt im Dokument, als Ticket in einem Werkzeug oder in einer Anforderungsdatenbank festhalten. Maßgeblich ist, dass sie vorliegen, vor allem das Prüfkriterium.

## Das Prüfkriterium macht die Anforderung prüfbar

> [!tip] Merksatz
> Jede Anforderung ist messbar. Anforderungen, die man nicht prüfen kann, sind keine. (Siedersleben, 2003, S. 63)

Nichtfunktionale Anforderungen werden im Gespräch fast immer als Wunsch geäußert: schnell, zuverlässig, flexibel, benutzerfreundlich. Solche Wörter sind nicht falsch, aber nicht prüfbar. Jeder versteht darunter etwas anderes, und bei der Abnahme lässt sich nicht entscheiden, ob das System sie erfüllt.

Ein gutes Prüfkriterium hat vier Bestandteile:

```text
Messgröße   Antwortzeit, Anteil unzustellbarer Schreiben, Zeit bis zur Wirkung einer Änderung
Grenzwert    höchstens 2 Sekunden, höchstens 1 %
Bedingungen  300 gleichzeitig angemeldete Benutzer
Verfahren    Lasttest, Auswertung, Test mit abgeschaltetem Nachbarsystem
```

> [!warning] Nicht jede Eigenschaft lässt sich in Zahlen fassen
> Flexibilität und Robustheit prüft man oft über ein Szenario: Was muss geschehen, wenn sich eine Freigabegrenze ändert oder der Zahlungsverkehr ausfällt? Auch ein Szenario ist prüfbar, solange am Ende eindeutig »erfüllt« oder »nicht erfüllt« steht.

> [!note] Unabdingbar oder wünschenswert
> Unabdingbare Anforderungen müssen erfüllt sein, sonst wird das System nicht abgenommen. Alle anderen sind wünschenswert und werden gegeneinander abgewogen. Wer diese Einteilung früh trifft, weiß im Konflikt, welche Anforderung nachgeben muss.

## Prüfungsrelevant

- Nichtfunktionale Anforderung als Qualitätsanforderung oder Randbedingung definieren.
- Begründen, warum N1 ein eigener Baustein ist, Stichwort Architektur und Vergessen.
- Die acht Volere-Abschnitte mindestens gruppieren können.
- Die fünf Fragen des Anforderungsformulars nennen.
- Die vier Bestandteile eines Prüfkriteriums wiedergeben und ein Beispiel formulieren.
- Unabdingbar gegen wünschenswert abgrenzen.

## Quelle

- Foliensatz: `01_vorlesungen/v03-systemspezifikation/v03-systemspezifikation.pdf`, S. 167–182
- Foliennotizen: `01_vorlesungen/v03-systemspezifikation/notizen.html`, Folie 61 bis 64
- Vorher: [[v03-10-datenmigration-und-inbetriebnahme]], weiter: [[v03-12-querschnittskonzepte-und-leitsaetze]]
- Verwandt: [[v03-03-requirements-engineering]]
