---
title: "Charakteristika von Software"
chapter: "v01 · 02 Warum ist Software so schwer zu entwickeln"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v01-einfuehrung/ · PDF S. 25–33"
tags: [vorlesung/v01, thema/softwarebegriff, thema/qualitaet]
updated: 2026-12-06
---

# Charakteristika von Software

> [!note] Worum es geht
> Der Abschnitt beantwortet die Frage, wodurch sich Software von anderen technischen Produkten unterscheidet. Sechs Eigenschaften erklären, warum Software schwer zu entwickeln, zu messen und zu warten ist.

## Die Ausgangsfrage

Die Folie stellt die Frage an die Teilnehmer:innen: Durch welche Charakteristika, also Eigenarten oder Merkmale, unterscheidet sich Software von anderen technischen Produkten?

Die Antwort baut sich über sechs Folien auf. Jede Folie fügt eine Eigenschaft zum Raster hinzu, sodass am Ende ein Sechser-Feld entsteht. Quelle ist Balzert (2009, S. 9 f.).

## Das Raster

```text
Software ist ein          Software unterliegt        Software altert
immaterielles Produkt     keinem Verschleiß

Für Software gibt         Software ist leichter      Software ist schwer
es keine Ersatzteile      und schneller änderbar     zu »vermessen«
                          als ein technisches
                          Produkt
```

### Immaterielles Produkt

- Software kann man nicht anfassen und nicht sehen.
- Die Dokumentation stimmt oft nicht hundertprozentig mit dem lauffähigen Code überein.
- Der Entwicklungsfortschritt ist nicht objektiv zu ermitteln.

> [!warning] Falle im Projekt
> Aus „zu 80 Prozent fertig“ wird kein belastbarer Statusbericht. Der Fortschritt lässt sich an der immateriellen Software nicht ablesen.

### Kein Verschleiß

- Technische Produkte nutzen sich im Laufe der Zeit ab.
- Software kann beliebig oft ablaufen, ohne dass Abnutzungserscheinungen auftreten.
- Eine klassische Wartung, bei der verschlissene Teile ausgetauscht werden, ist nicht notwendig.

### Software altert

- Die Umgebung, in der eine Software eingesetzt wird, ändert sich ständig.
- Software, die nicht ständig an die sich ändernde Umgebung angepasst wird, altert und ist irgendwann veraltet.
- Beispiel: Sie läuft auf einer neuen Hardware-Plattform nicht mehr, oder sie kann nicht über das Web benutzt werden.

> [!tip] Merksatz
> Software verschleißt nicht, sie altert. Der Auslöser liegt außerhalb der Software, in ihrer Umgebung.

### Keine Ersatzteile

- Bei technischen Produkten werden fehlerhafte Teile ausgetauscht und durch in der Regel vorproduzierte Ersatzteile ersetzt.
- Für Software geht das nicht. Es würde bedeuten, Software-Komponenten mehrfach zu entwickeln.
- Tritt ein Fehler in einer Komponente auf, müsste man darauf hoffen, dass in der ausgetauschten Komponente nicht zufällig derselbe Fehler auftaucht.

### Leichter und schneller änderbar

- Um technische Produkte zu ändern, müssen oft erst neue Werkzeuge hergestellt werden.
- Ist Software gut strukturiert und modularisiert, dann können Änderungen schnell und einfach durchgeführt werden.

> [!warning] Die Bedingung im Satz
> Die Leichtigkeit gilt nur für gut strukturierte und modularisierte Software. Dieselbe Eigenschaft macht unstrukturierte Software zur Falle, weil sich Änderungen dann unkontrolliert ausbreiten. Siehe dazu [[v05-04-prinzipien-des-architekturentwurfs|Prinzipien des Architekturentwurfs]].

### Schwer zu vermessen

- Technische Produkte kann man mit Messgeräten vermessen, Vergleiche sind möglich.
- Bei Software ist das nur bedingt möglich.
- Erstens ist die Qualität für Software schwer definierbar und quantifizierbar.
- Zweitens ist die Korrelation zwischen dem, was man messen kann, und dem, was als Qualität gefordert ist, nicht oder nur in Ansätzen bekannt.

## Zusammenfassung

| Eigenschaft | Folge für die Entwicklung |
| --- | --- |
| Immateriell | kein Anschauen, kein objektiver Fortschritt, Dokumentation und Code laufen auseinander |
| Kein Verschleiß | Wartung heißt nicht Teile tauschen |
| Altert | ständige Anpassung an die Umgebung ist Pflicht |
| Keine Ersatzteile | Fehler werden im Code behoben, nicht durch Austausch |
| Leichter änderbar | Änderungen sind schnell, wenn die Struktur stimmt |
| Schwer zu vermessen | Qualität ist schwer zu definieren, Kennzahlen bilden sie nur begrenzt ab |

## Prüfungsrelevant

- Alle sechs Charakteristika mit ihrer Begründung nennen können.
- Der Unterschied zwischen „verschleißt nicht“ und „altert“ ist eine typische Prüfungsfrage.
- „Keine Ersatzteile“ erklärt, warum Fehlerbehebung in Software anders funktioniert als Instandhaltung.
- „Schwer zu vermessen“ begründet, warum Qualität als Prozessziel behandelt wird. Siehe [[v01-03-sieben-veraenderungen|Sieben Veränderungen]].
- Der Abschnitt liefert die Grundlage für die sieben Veränderungen im nächsten Teil.

## Quelle

- Foliensatz: `01_vorlesungen/v01-einfuehrung/v01-einfuehrung.pdf`, S. 25–33
- Foliennotizen: `01_vorlesungen/v01-einfuehrung/notizen.html`
- Zurück zum Überblick: [[v01-00-ueberblick|V01 · Überblick]]
