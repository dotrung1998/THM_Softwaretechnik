---
title: "Sieben Veränderungen in der historischen Entwicklung"
chapter: "v01 · 02 Warum ist Software so schwer zu entwickeln"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v01-einfuehrung/ · PDF S. 34–47"
tags: [vorlesung/v01, thema/softwarekrise, thema/markt]
updated: 2026-12-06
---

# Sieben Veränderungen in der historischen Entwicklung

> [!note] Worum es geht
> Balzert beschreibt sieben Veränderungen, die die Softwareentwicklung seit den 1960er Jahren schwieriger gemacht haben. Die Vorlesung geht sie einzeln durch und prüft am Ende, welche davon 2026 noch gelten. Die Prüfung steht in [[v01-04-bilanz-2026|Bilanz 2026]].

## Übersicht

| Nr. | Veränderung | Kernaussage |
| --- | --- | --- |
| 01 | Zunehmende Bedeutung | Software ist der fundamentale Werkstoff des Informationszeitalters |
| 02 | Wachsende Komplexität | Umfang und Aufgaben wachsen immer schneller |
| 03 | Zunehmende Qualitätsanforderungen | Markterfolg verlangt Qualitätszusicherungen aus dem Prozess |
| 04 | Nachfragestau und Engpassfaktor | Ausbildung hält mit dem Bedarf nicht Schritt |
| 05 | Mehr Standardsoftware | Individualsoftware wird unbezahlbar, Anpassung wird wichtiger |
| 06 | Zunehmend Altlasten | alte Systeme bleiben, werden eingepackt statt ersetzt |
| 07 | Zunehmend Außer-Haus-Entwicklung | ein großer Teil der Arbeit wird extern vergeben |

Quelle der sieben Punkte: Balzert (2009, S. 11–15).

## 01 Zunehmende Bedeutung

Das Zitat auf der Folie stammt aus dem Manifest „Strategische Bedeutung des Software Engineering in Deutschland“ `[BJN+06, S. 210]`.

> [!quote]
> Software ist der fundamentale Werkstoff des Informationszeitalters. Innovative Produkte und Dienstleistungen sind ohne Software nicht mehr denkbar. Die Wettbewerbsfähigkeit der deutschen Wirtschaft hängt entscheidend von der Fähigkeit ab, Software-intensive Produkte und Dienstleistungen höchster Qualität zu erstellen. […] Software wird in der Zukunft integrierter, in vielen Fällen sogar dominierender Teil großer komplexer Systeme sein.

Als Beleg zeigt die Folie das Marktvolumen von Software im Automobilbereich für das Jahr 2003 mit einer Prognose für 2015 (nach Balzert, 2009).

## 02 Wachsende Komplexität

Die Bedeutung der Software hat auch deshalb zugenommen, weil Software in immer neuen Anwendungsgebieten eingesetzt wird und immer schwierigere Aufgaben unterstützt. Komplexere Aufgaben erfordern komplexere und umfangreichere Software.

- In den 70er und 80er Jahren verdoppelte sich der Umfang nach 5 bis 7 Jahren.
- Heute verdoppelt sich der Umfang bereits alle 2 bis 4 Jahre.
- Die Verdopplungsrate hat sich also selbst verdoppelt.

Die Folie zeigt dazu den Umfang der Software für Raumfahrt, Vermittlungssysteme, eingebettete Systeme und Betriebssysteme.

## 03 Zunehmende Qualitätsanforderungen

> [!quote] `[BJN+06, S. 212]`
> Für die Wertschöpfung im Produktionsgüter- und Dienstleistungsbereich ist Software Engineering die „Produktionstechnik des 21. Jahrhunderts“. […] Die künftigen neuen Produkte werden ohne hochgradige Qualitätszusicherungen, die nur durch qualitätsorientierte Entwicklungs- und Produktionsprozesse erreicht werden, nicht erfolgreich sein.

> [!tip] Zwei Aussagen in einem Zitat
> Erstens steht Softwaretechnik dort, wo im 20. Jahrhundert die Fertigungstechnik stand. Zweitens entsteht Qualität im Prozess, nicht durch Prüfung am Ende. Testen findet Fehler, es verhindert sie nicht.

Die Foliennotiz ergänzt: Qualität ist keine Zugabe mehr, sondern Voraussetzung für den Markterfolg. Sie lässt sich nicht nachträglich in ein Produkt hineinprüfen.

## 04 Nachfragestau und Engpassfaktor

Der historische Stand: geschätzte 385.000 benötigte Softwareentwickler in Deutschland im Jahr 2002 `[BJN+06, S. 215 f.]`. Ausbildung und Weiterbildung halten nicht Schritt.

| Beobachtung | Zahl |
| --- | --- |
| Bedarf an Informatikabsolventen laut BITKOM | etwa 20.000 pro Jahr |
| Absolventen eines Informatikstudiums 2006 | 15.400 |
| Jährliche Lücke | rund 25 Prozent |
| Akademisierungsgrad der IT-Fachleute | ein Drittel mit Hochschulabschluss |
| Teilzeitquote in der Informatik | 7 Prozent, gegenüber 17 Prozent bei allen Beschäftigten (2006) |
| Beschäftigte in der IT 2009 | 820.000, zwei Drittel davon Hochschulabsolventen |
| Fehlende IT-Fachleute 2009 | 45.000 |

Quellen auf der Folie: Hohn (2007) und Computer Zeitung vom 12.01.2009, S. 21.

> [!note] Foliennotiz
> Das Vollzitat aus `[BJN+06, S. 215 f.]` betont den Bedarf an kontinuierlicher Weiterbildung und die steigende Nachfrage nach Zertifizierung von Software-Engineering-Kompetenzen.

## 05 Mehr Standardsoftware

Der Nachfragestau bei Software und die hohen Kosten der Individualsoftware haben dazu geführt, dass der Anteil der Standardsoftware ständig zunimmt.

| Für Standardsoftware spricht | Für Individualsoftware spricht |
| --- | --- |
| sinnvoll, wo Anforderungen weitgehend standardisiert sind, etwa im Rechnungswesen oder in der Finanzbuchhaltung | Anpassungskosten übersteigen deutlich die Kosten der Standardsoftware, meist wird das Unternehmen an die Software angepasst statt umgekehrt |
| mit konventionellen Werkzeugen entwickelte Individualsoftware ist nicht mehr bezahlbar | vorhandene Anwendungen lassen sich nur schwer in die Standardsoftware integrieren |
| Individualsoftware ist in der Regel fehleranfällig, weil sie zum ersten Mal eingesetzt wird | manche Branchen sind zu klein für Standardlösungen |

> [!tip] Trend laut Folie
> Der Anteil der Individualsoftware sinkt auf etwa fünf Prozent. Zunehmend wichtiger werden Anpassungen. Die Foliennotiz ergänzt: Solche Individualsoftware können sich nur große Firmen leisten.

## 06 Zunehmend Altlasten

- In den letzten Jahrzehnten wurde viel Software entwickelt. Anwendungssoftware wird oft 20 Jahre und länger eingesetzt.
- Da sich die Einsatzumgebung ständig ändert, muss diese Software ständig angepasst werden.
- Diese permanenten Anpassungsprozesse verursachen oft zwei Drittel aller Software-Kosten.
- Bei diesen Altlasten stellt sich immer wieder die Frage, ob eine weitere Sanierung möglich und ökonomisch sinnvoll ist oder ob eine Ablösung durch ein neues Softwaresystem erforderlich ist.
- Die Idee, sämtliche alte Software durch neue zu ersetzen, hat sich aus Kostengründen als nicht realisierbar herausgestellt.
- Oft wird alte Software daher in eine neue Programmierschnittstelle eingepackt, genannt Wrapping. So lassen sich moderne Benutzungsoberflächen realisieren, der alte Kern wird weiter benutzt.

> [!tip] Merksatz
> Die Softwareprodukte von heute sind die Altlasten von morgen.

## 07 Zunehmend Außer-Haus-Entwicklung

- Früher entwickelten größere Firmen Software in eigenen Software-Abteilungen.
- Seit einigen Jahren geht der Trend zum Fremdbezug, also Outsourcing an Software-Häuser im In- und Ausland.
- Von den Softwareprodukten und den zugehörigen Dienstleistungen werden generell etwa 55 Prozent intern und 45 Prozent extern erbracht.
- Durch die zunehmende Produktintegration von Software wird der Anteil intern erstellter Software nicht drastisch zurückgehen.

Die Folie zitiert zwei Aussagen aus der Computer Zeitung vom 11.03.2009, S. 11. Mehr als 90 Prozent der Unternehmen setzen heimische Software ein. In typischen Global-Sourcing-Projekten sind Kostensenkungen von 30 Prozent erreichbar, vor allem bei Projekten mit mindestens sechs Monaten Laufzeit und zehn gebundenen Mitarbeitern.

## Prüfungsrelevant

- Alle sieben Veränderungen in der richtigen Reihenfolge mit je einer Zahl oder einem Beispiel nennen können.
- Verdopplungsrate: 5 bis 7 Jahre in den 70er und 80er Jahren, 2 bis 4 Jahre heute.
- Qualität entsteht im Prozess, nicht durch Testen am Ende.
- Altlasten: zwei Drittel der Kosten durch permanente Anpassung, Wrapping als typische Antwort.
- 55 Prozent intern, 45 Prozent extern als Größenordnung der Außer-Haus-Entwicklung.
- Die Bewertung dieser sieben Punkte für 2026 steht in [[v01-04-bilanz-2026|Bilanz 2026]] und ist der prüfungsnächste Teil.

## Quelle

- Foliensatz: `01_vorlesungen/v01-einfuehrung/v01-einfuehrung.pdf`, S. 34–47
- Foliennotizen: `01_vorlesungen/v01-einfuehrung/notizen.html`
- Zitate nach Balzert (2009, S. 11–15)
- Zurück zum Überblick: [[v01-00-ueberblick|V01 · Überblick]]
