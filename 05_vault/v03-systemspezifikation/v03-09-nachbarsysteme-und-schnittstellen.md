---
title: "Nachbarsysteme und ihre Schnittstellen"
chapter: "v03 · 04 Bausteine der Spezifikation"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v03-systemspezifikation/ · PDF S. 140–150"
tags: [vorlesung/v03, thema/schnittstellen, thema/systemkontext]
updated: 2026-12-06
---

# Nachbarsysteme und ihre Schnittstellen

> [!note] Worum es geht
> S1 beschreibt die Systeme im Betrieb, mit denen das neue System Daten austauscht. Der Baustein hängt am Systemkontext aus dem Requirements Engineering und an der Liste aus dem Architekturüberblick.

## Anknüpfung an den Systemkontext

Beim Requirements Engineering wurde abgegrenzt, was zum System gehört und was zu seiner Umgebung. Im Systemkontext liegen Personen, Systeme im Betrieb, Prozesse, Ereignisse und Dokumente. S1 greift einen dieser Aspekte heraus, nämlich die Systeme im Betrieb.

> [!tip] Definition Nachbarsystem
> Ein Nachbarsystem ist ein System im Betrieb, mit dem das neue System Daten austauscht, das aber nicht zum Projekt gehört. Es besteht schon, es bleibt bestehen, und es wird von einer anderen Stelle verantwortet, meist von einer anderen Organisationseinheit, manchmal von einem anderen Unternehmen.

> [!warning] Nachbarsystem ist nicht Altsystem
> Das Altsystem wird durch das neue System abgelöst. Mit ihm werden auf Dauer keine Daten ausgetauscht, seine Daten werden einmal übernommen (S2), die Ablösung selbst ist Gegenstand der Inbetriebnahme (S3).

> [!tip] Definition Nachbarsystemschnittstelle
> Eine Nachbarsystemschnittstelle ist die Stelle an der Systemgrenze, über die Daten zwischen dem neuen System und einem Nachbarsystem fließen. Zu ihr gehören der Inhalt, die Richtung, das Format und der Takt.

Jede Schnittstelle hat zwei Enden. Das eine liegt am neuen System, das andere am Nachbarsystem. Das Vertragssystem muss eine Abfrage von Vertrag und Deckung anbieten, der Zahlungsverkehr muss Zahlungen annehmen können. Für diese Gegenstelle ist die Stelle zuständig, die das Nachbarsystem verantwortet.

> [!note] Der Mensch ist keine Nachbarsystemschnittstelle
> Die Sachbearbeitung steht ebenfalls im Systemkontext, erreicht das System aber über Dialoge. Die Schnittstelle zum Menschen ist die Benutzerschnittstelle B1.

## Zwei Schritte der Dokumentation

```mermaid
flowchart LR
    P2["P2 Architekturüberblick<br/>alle Nachbarsysteme und<br/>der grobe Datenfluss"] --> S1["S1 Steckbrief je Schnittstelle<br/>fünf Angaben plus Inhalt<br/>und Richtung"]
```

Im Beispiel nennt der Architekturüberblick diese Partner:

| Nachbarsystem | Richtung | Daten |
| --- | --- | --- |
| Vertragssystem | ← | Vertrag, Deckung |
| Zahlungsverkehr | → ← | Zahlungen hin, Rückmeldungen zurück |
| Dokumentenarchiv | → | Schreiben |
| Gutachterbüros | → ← | Aufträge hin, Gutachten zurück |
| Partnerwerkstätten | ← | Rechnungen |
| Kundenportal | → ← | Bearbeitungsstand hin, Schadenmeldungen zurück |

## Der Steckbrief je Schnittstelle

Nach Siedersleben sind für jedes Nachbarsystem fünf Angaben erforderlich, zusammen mit Inhalt und Richtung der Daten.

| Angabe | Frage | Beispiel Zahlungsverkehr |
| --- | --- | --- |
| Daten und Richtung | was fließt wohin? | Zahlungen mit Empfänger, IBAN, Betrag und Schadennummer hin, je Zahlung eine Rückmeldung zurück |
| Zuständigkeit | wer ist auf der anderen Seite? | Abteilung Zahlungsverkehr, stellt Testdaten und Zugänge, stimmt Termine und Änderungen ab |
| Anpassungen | was muss sich dort ändern? | die Rückmeldung muss die Schadennummer mitliefern, sonst ist sie keinem Schadenfall zuzuordnen |
| Kopplung | eng oder lose? | lose, steht der Zahlungsverkehr, geht die Schadenbearbeitung weiter, die Zahlungen warten |
| Datentransformation | Format und Konsistenz? | Betrag (D2) in Cent, IBAN geprüft, jede Zahlung genau einmal, Summe je Datei abgeglichen |
| Frequenz und Art | wie oft, auf welchem Weg? | täglich als Datei aus dem Zahlungslauf (B2), Rückmeldungen am nächsten Morgen |

> [!warning] Anpassungen liegen in fremder Hand
> Eine Anpassung des Nachbarsystems kann das Projekt nicht selbst vornehmen. Sie muss bei der zuständigen Organisationseinheit beauftragt werden, die sie in ihre eigene Planung aufnimmt. Solche Anpassungen gehören früh in die Spezifikation, weil sie Termine des Projekts von fremden Terminen abhängig machen.

> [!warning] Die Kopplung ist eine fachliche Entscheidung
> Ob eng oder lose gekoppelt wird, sieht nach Technik aus, hat aber fachliche Folgen. Bei loser Kopplung geht die Schadenbearbeitung weiter, wenn der Zahlungsverkehr nicht erreichbar ist. Bei enger Kopplung stünde mit dem Zahlungsverkehr auch die Sachbearbeitung still. Der Fachbereich muss deshalb wissen, was ein Ausfall für seine Arbeit bedeutet.

## Bezüge zu anderen Bausteinen

- Die Schnittstelle zum Zahlungsverkehr wird vom Batch »Zahlungslauf« (B2) bedient.
- Der Betrag ist ein fachlicher Datentyp (D2), dessen Format für den Austausch umgesetzt wird.
- Die Liste der Nachbarsysteme stammt aus dem Architekturüberblick (P2).

## Prüfungsrelevant

- Nachbarsystem, Altsystem und Nachbarsystemschnittstelle sauber unterscheiden.
- Die fünf Angaben des Steckbriefs aufzählen und am Zahlungsverkehr erklären.
- Begründen, warum Anpassungen an Nachbarsystemen früh geklärt werden müssen.
- Die fachliche Folge von enger und loser Kopplung beschreiben.

## Quelle

- Foliensatz: `01_vorlesungen/v03-systemspezifikation/v03-systemspezifikation.pdf`, S. 140–150
- Foliennotizen: `01_vorlesungen/v03-systemspezifikation/notizen.html`, Folie 55 und 56
- Vorher: [[v03-08-benutzerschnittstelle]], weiter: [[v03-10-datenmigration-und-inbetriebnahme]]
- Übersicht: [[v03-00-ueberblick]]
