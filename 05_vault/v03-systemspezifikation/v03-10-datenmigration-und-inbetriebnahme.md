---
title: "Datenmigration und Inbetriebnahme"
chapter: "v03 · 04 Bausteine der Spezifikation"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v03-systemspezifikation/ · PDF S. 151–166"
tags: [vorlesung/v03, thema/migration, thema/inbetriebnahme]
updated: 2026-12-06
---

# Datenmigration und Inbetriebnahme

> [!note] Worum es geht
> Die Ablösung eines Altsystems hat zwei Bausteine. S2 beschreibt, wie die Daten hinüberkommen, S3, wie der Übergang beim Kunden abläuft.

## S2 · Warum migriert wird

| Grund | Erläuterung |
| --- | --- |
| Bestand | Verträge und Schadenfälle werden nach der Umstellung weiter gebraucht |
| Struktur | sie liegen im Modell des Altsystems vor, nicht im neuen Datenmodell (D1) |
| Zeit | bis zum Stichtag ändert sich der Bestand weiter |

Im Beispiel des Schadensystems stehen rund 1,2 Mio. abgeschlossene Fälle, rund 8.000 laufende Fälle und rund 300 fehlerhafte Sätze gegenüber dem neuen Datenmodell. Die Mengen sind Beispielwerte.

> [!tip] Definition
> Der Baustein S2 beschreibt, wie bei der Ablösung des Altsystems die Daten in das neue System überführt werden.

### Was festzulegen ist

| Aufgabe | Inhalt |
| --- | --- |
| Transformation | alte Daten auf das neue Datenmodell abbilden |
| Begonnene Fälle | Halbfabrikate zu Ende führen, notfalls mit einem provisorischen Anwendungsfall »Altfall abschließen« |
| Nacharbeit | von Hand oder mit eigenen Skripten, die Fälle werden einzeln geprüft |
| Stufen | auf einmal oder in mehreren Schritten |
| Laufzeit | das Zeitfenster, in dem die Übernahme stattfinden muss |

> [!warning] Halbfabrikate
> Zum Übernahmezeitpunkt gibt es im Altsystem eine ganze Reihe begonnener Anwendungsfälle, die im neuen System zu einem guten Ende zu führen sind. Oft ist nicht klar, ob diese Halbfabrikate dort überhaupt unterzubringen sind. Manchmal sind provisorische Anwendungsfälle erforderlich, um die Altlasten nach und nach abzuarbeiten.

> [!warning] Laufzeit früh prüfen
> Obwohl es noch um die Spezifikation geht, sollte beim Entwurf der Datenübernahme vom ersten Moment an die technische Frage der Laufzeit betrachtet werden. Ein Konzept ist wertlos, wenn sich herausstellt, dass die Datenübernahme mehrere Monate Rechenzeit benötigt, aber nur ein Wochenende zur Verfügung steht.

> [!note] Oft ein eigenes Projekt
> Die Datenmigration erwächst häufig zu einem eigenen Projekt, mit eigener Planung, eigenen Tests und eigenen Probeläufen.

### Die Abbildungstabelle

Sie hält fest, wie die Daten des Altsystems in das neue Datenmodell überführt werden. Siedersleben schlägt fünf Spalten vor.

| Spalte | Inhalt |
| --- | --- |
| alter Entitätstyp | Name im Altsystem |
| altes Attribut | Name im Altsystem |
| Transformationsregel und Anmerkung | wie der Wert umgerechnet oder aufgeteilt wird |
| neuer Entitätstyp | Ziel im neuen Datenmodell (D1) |
| neues Attribut | Zielattribut |

> [!example] Warum die Analyse so wichtig ist
> Gefragt ist nicht nur, welche Tabellen und Felder es gibt, sondern was tatsächlich darin steht: ein Datumsfeld mit zweistelliger Jahreszahl, ein Status mit neun Codes, von denen niemand mehr alle kennt, ein Kennzeichen ohne Trennzeichen, Beträge in D-Mark aus der Zeit vor 2002.

Die Abbildung ist selten eins zu eins. Ein altes Attribut verteilt sich auf mehrere neue, mehrere alte Felder landen in einem neuen Entitätstyp, und manchen Entitätstyp gibt es nur im neuen Modell, etwa der Gutachter, der im Altsystem nur als Freitext stand.

> [!warning] Die Regeln brauchen den Fachbereich
> Nur er weiß, was der Status 4 bedeutet und ob die Fälle mit Status 5 bis 8 überhaupt noch bearbeitet werden. Was keine Regel erfasst, geht in die manuelle Nacharbeit, etwa ein Kennzeichen, das sich nicht eindeutig zerlegen lässt.

## S3 · Inbetriebnahme

> [!tip] Definition
> Inbetriebnahme ist der Übergang des neuen Systems in den produktiven Betrieb. Ab dem Stichtag arbeitet der Fachbereich mit dem System, im Beispiel werden damit Schäden gemeldet, Zahlungen geleistet und Schreiben verschickt.

Die Arbeit des Kunden läuft dabei weiter. Die Inbetriebnahme ist deshalb ein Eingriff in den laufenden Betrieb, und was dabei schiefgeht, trifft unmittelbar die Kunden.

> [!note] Mit und ohne Altsystem
> Siedersleben beschreibt den Baustein vom häufigsten Fall her, der Ablösung produktiver Altsysteme. Eine Inbetriebnahme gibt es aber auch, wenn bisher mit Papier, mit Tabellen oder gar nicht durch ein System gearbeitet wurde. Die Fragen bleiben dieselben.

### Warum das in die Spezifikation gehört

Wie umgestellt wird, entscheidet nicht das Projektteam allein, sondern der Kunde. Der Fachbereich ist der eigentliche Auftraggeber, der IT-Bereich ist sein Auftragnehmer und betreibt die produktiven Systeme.

| Zeitpunkt | Fachbereich | IT-Bereich |
| --- | --- | --- |
| vorher | schult die Sachbearbeitung, passt die Abläufe an | baut die Zielumgebung auf, fährt einen Probebetrieb |
| am Stichtag | prüft die übernommenen Daten, erteilt die Freigabe | übernimmt die Daten (S2), schaltet die Schnittstellen um (S1) |
| danach | arbeitet mit dem System, meldet Fehler | betreibt das System, unterstützt die Anwender |

> [!warning] Nicht die technische Installation
> Schritt-für-Schritt-Anleitungen für die Installation beschreiben, wie die Software auf einen Rechner kommt. Das ist eine Frage des Wie und entsteht mit Systemkonstruktion und Implementierung. Gemeint ist der Übergang beim Kunden, also eine Frage des Was.

### Strategien der Einführung

| Strategie | Vorteil | Preis |
| --- | --- | --- |
| Stichtag | einfach, vermeidet doppelte Pflege | setzt alles auf eine Karte |
| stufenweise | verteilt das Risiko, jede Stufe lehrt etwas für die nächste | zeitweise zwei Systeme und Schnittstellen dazwischen |
| Parallelbetrieb | Ergebnisse vergleichbar, Rückkehr leicht | doppelte Arbeit und laufender Abgleich |

> [!warning] Stufenweise ist nicht Parallelbetrieb
> Bei der stufenweisen Einführung ist jeder Teil zu jedem Zeitpunkt in genau einem System, die beiden Systeme teilen sich die Arbeit. Im Parallelbetrieb bearbeiten beide dieselben Fälle, die Arbeit wird also doppelt getan.

Welche Strategie gewählt wird, entscheidet der Kunde mit dem Projektteam, sie ist Teil der Spezifikation. Nach Siedersleben wird oft eine gestufte, schrittweise Einführung gewählt. An ihr orientiert sich dann auch das Vorgehen der Entwicklung, was in der ersten Stufe in Betrieb geht, muss zuerst fertig sein.

### Ablauf und point of no return

Im Beispiel wird das Schadensystem zu einem Stichtag eingeführt, alle Sparten an einem Wochenende.

```mermaid
flowchart LR
    A["Freitagabend<br/>Altsystem sperren"] --> B["Datenmigration (S2)"]
    B --> C["Stichproben prüfen<br/>durch den Fachbereich"]
    C --> D["Schnittstellen umschalten (S1)"]
    D --> E["Montagmorgen<br/>Freigabe"]
```

> [!warning] Der point of no return
> Für jeden denkbaren Fehler wird die Reparaturmaßnahme festgelegt, im schlimmsten Fall der Abbruch der Übernahme und die Rückkehr zum Altsystem. Dabei erkennt man oft den point of no return, den Punkt, von dem an es kein Zurück mehr gibt. Im Beispiel ist das die Freigabe. Sobald die Sachbearbeitung im neuen System arbeitet, entstehen dort Daten, die das Altsystem nicht kennt, eine Rückkehr würde sie verlieren.

## Prüfungsrelevant

- Die drei Gründe für eine Migration nennen.
- Die fünf Spalten der Abbildungstabelle wiedergeben.
- Die vier Aufgaben neben der Transformation nennen, begonnene Fälle, Nacharbeit, Stufen, Laufzeit.
- Inbetriebnahme gegen technische Installation abgrenzen.
- Die drei Einführungsstrategien mit Vor- und Nachteil vergleichen.
- Den point of no return am Beispiel erklären.

## Quelle

- Foliensatz: `01_vorlesungen/v03-systemspezifikation/v03-systemspezifikation.pdf`, S. 151–166
- Foliennotizen: `01_vorlesungen/v03-systemspezifikation/notizen.html`, Folie 57 bis 60
- Vorher: [[v03-09-nachbarsysteme-und-schnittstellen]], weiter: [[v03-11-nichtfunktionale-anforderungen]]
- Übersicht: [[v03-00-ueberblick]]
