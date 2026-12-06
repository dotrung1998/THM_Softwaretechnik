---
title: "Benutzerschnittstelle, Batch und Druckausgaben"
chapter: "v03 · 04 Bausteine der Spezifikation"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v03-systemspezifikation/ · PDF S. 107–139"
tags: [vorlesung/v03, thema/dialog, thema/batch]
updated: 2026-12-06
---

# Benutzerschnittstelle, Batch und Druckausgaben

> [!note] Worum es geht
> Die drei Bausteine B1, B2 und B3. Sie beschreiben, was der Anwender am Bildschirm sieht und tut, was ohne ihn zeitgesteuert läuft und was das System auf Papier oder als PDF erzeugt.

## B1 · Grundbegriffe des Dialogs

> [!tip] Definition
> Ein Dialog ist die Bearbeitungseinheit des Anwenders, also zusammenhängende Daten und Funktionen an einem Ort. Jeder Dialog besitzt ein oder mehrere Formulare, gleichbedeutend mit Maske oder Fenster. Ein Dialog unterstützt einen oder mehrere Anwendungsfälle und bringt sie auf den Bildschirm.

Die Dialog-Benutzerschnittstelle ist die Gesamtheit der Dialoge eines Systems.

> [!warning] Dialog und Anwendungsfall stehen nicht eins zu eins zueinander
> Ein Dialog kann mehrere Anwendungsfälle unterstützen, im Beispiel »Schadenfall anlegen«, »Deckung klären« und »Dokumente ablegen«. Umgekehrt kann ein Anwendungsfall über mehrere Dialoge laufen. Die Spezifikation hält fest, welcher Dialog welchen Anwendungsfall unterstützt.

> [!tip] Gestaltung ist ein kreativer Akt
> Gute Dialoge entstehen durch Entwurf, Prototyp und Erprobung mit den Anwendern, nicht durch Ableitung aus den Anforderungen. Die Spezifikation schreibt nicht vor, wie man zu einem guten Dialog kommt, sie hält fest, was entschieden wurde.

### Die Dialoglandkarte

Die Landkarte beantwortet drei Fragen: Welche Dialoge gibt es? Von wo nach wo kann man wechseln? Welches Ereignis löst den Wechsel aus?

```mermaid
flowchart LR
    A["Anmeldung"] -->|Knopf| B["Arbeitskorb"]
    B -->|Menü Suchen| C["Schadenfall suchen"]
    C -->|Doppelklick auf Treffer| D["Schadenfall bearbeiten"]
    B -->|Knopf Neuer Schaden| D
    D -->|Knopf Gutachter| E["Gutachter beauftragen"]
    E -->|Schließen| D
    D -->|Reiter Rechnungen| F["Rechnung prüfen"]
    F -->|Knopf Freigeben| G["Zahlung freigeben"]
    G -->|Fertig| B
    H["Sitzung abgelaufen<br/>Systemereignis"] -.-> A
```

> [!note] Ereignisse und Notation
> Die meisten Wechsel löst der Benutzer aus, mit Knopf, Menü, Doppelklick oder Reiter. Manche kommen vom System, etwa die abgelaufene Sitzung, die aus jedem Dialog zur Anmeldung führt. Eine feste Notation gibt es nicht, üblich sind Kästen und beschriftete Pfeile. Strenger wird es als Zustandsdiagramm, in Gestaltungswerkzeugen heißt dieselbe Übersicht oft User Flow.

## Statik des Dialogs

Die Statik beschreibt, welche Elemente der Dialog hat und was für jedes Feld gilt. Sie besteht aus zwei Teilen.

| Teil | Inhalt |
| --- | --- |
| Formular | welche Elemente der Dialog hat und wo sie stehen, oft Teil des Prototyps oder schon in der Zielsprache gebaut |
| Feldliste | was für jedes Feld gilt, Datentyp, Vorbelegung, Muss oder Kann, Bezug zum Datenmodell, Prüfungen |

> [!warning] Ohne beides lässt sich kein Dialog programmieren

Die Elemente eines Formulars:

- Beschriftung, statischer Text wie Feldnamen, Überschriften und Spaltenköpfe.
- Eingabefeld, hier erfasst der Benutzer Daten.
- Anzeigefeld, zeigt Daten, die das System liefert oder ermittelt.
- Bedienelement, löst eine Aktion aus, was es bewirkt, beschreibt die Dynamik.

Auszug aus der Feldliste zu »Schadenfall bearbeiten«:

| Feld | Datentyp (D2) | Vorbelegung | Muss/Kann | Datenmodell (D1) |
| --- | --- | --- | --- | --- |
| Schadennummer | Schadennummer, beim Anlegen | – | nur Anzeige | Schadenfall.Schadennummer |
| Kennzeichen | Kfz-Kennzeichen | – | Muss | Vertrag.Kennzeichen, zum Kennzeichen muss ein Vertrag bestehen |
| Vertrag | Vertragsnummer aus dem Kennzeichen | – | nur Anzeige | Vertrag, Versicherungsnehmer |
| Schadentag | Datum, nicht in der Zukunft | heute | Muss | Schadenfall.Schadentag |
| Hergang | Freitext, höchstens 2.000 Zeichen | – | Kann | Schadenfall.Hergang |

> [!tip] Der Kreis zu den Daten
> Der Datentyp stammt aus dem Datentypenverzeichnis, das Kennzeichen erbt Format und Prüfung. Der Bezug zum Datenmodell nennt das Attribut. Was dort schon steht, wiederholt die Feldliste nicht, sie ergänzt, was für dieses Feld zusätzlich gilt.

## Dynamik des Dialogs

Benutzeraktion ist alles, was der Benutzer tun kann: ein Feld bearbeiten, eine Taste drücken, ein Bedienelement anklicken. Auch das Verlassen eines Feldes ist eine Aktion, wenn das System darauf reagiert.

| Wirkung | Beispiel |
| --- | --- |
| nur Dialog | Tabelle sortieren, blättern, Dialog wechseln, die Wechsel stehen zugleich in der Landkarte |
| Anwendungsfall beginnen oder fortsetzen | Kennzeichen verlassen sucht den Vertrag, »Deckung prüfen« ruft die Anwendungsfunktion, »Anlegen« schließt den Anwendungsfall ab |
| Standardaktion | Bestätigen, Abbrechen, Hilfe, einmal für alle Dialoge beschrieben |

> [!warning] Fehlt der Bezug, entstehen zwei Lücken
> Bedienelemente, hinter denen keine spezifizierte Funktion steht, und Anwendungsfälle, die über keinen Dialog erreichbar sind.

Die Aktionsliste des Dialogs »Schadenfall bearbeiten«:

| Nr. | Auslöser | Wirkung | Bezug |
| --- | --- | --- | --- |
| 1 | Feld Kennzeichen verlassen | sucht den Vertrag zum Kennzeichen und zeigt ihn an | Anwendungsfall Schadenfall anlegen, fortsetzen |
| 2 | Klick auf Spaltenkopf Name | sortiert die Beteiligten, zweiter Klick umgekehrt | nur Dialog |
| 3 | Knopf Gutachter beauftragen oder Alt+G | wechselt in den Dialog Gutachter beauftragen, nur im Zustand Deckung bestätigt | nur Dialog, Dialogwechsel |
| 4 | Knopf Deckung prüfen | ruft die Anwendungsfunktion Deckung prüfen und zeigt ihr Ergebnis | Anwendungsfall Schadenfall anlegen, fortsetzen |
| 5 | Knopf Anlegen oder Strg+S | legt den Schadenfall an und vergibt die Schadennummer | Anwendungsfall Schadenfall anlegen, abschließen |

> [!note] Zustand des Dialogs
> Oft hängt das Verhalten vom Zustand ab. Knopf 3 wirkt erst, wenn die Deckung bestätigt ist, ändert der Benutzer danach das Kennzeichen, ist die Deckung wieder offen. Hat ein Dialog mehr als zwei, drei Zustände, lohnt ein Zustandsdiagramm.

```mermaid
stateDiagram-v2
    [*] --> DeckungOffen
    DeckungOffen --> Gedeckt: Deckung prüfen
    Gedeckt --> DeckungOffen: Kennzeichen geändert
    Gedeckt --> DeckungBestaetigt: Deckung prüfen
    DeckungBestaetigt --> DeckungBestaetigt: Gutachter beauftragen
```

## B2 · Batch

> [!tip] Definition
> Ein Batch (Stapelverarbeitung) ist eine eigenständige Verarbeitung ohne direkten Benutzereingriff während des Ablaufs. Die Sätze werden gesammelt und gemeinsam in einem Lauf bearbeitet. Der Start erfolgt nach Zeitplan oder auf Anforderung, nicht durch eine Eingabe. Ein Batch führt einen Anwendungsfall ganz aus oder leistet einen Beitrag dazu.

| | Dialog | Batch |
| --- | --- | --- |
| Auslöser | Benutzer | Zeitplan oder Anforderung |
| Umfang | ein Fall nach dem anderen | alle Sätze eines Laufs |
| Fehler | der Benutzer sieht ihn sofort | zunächst sieht ihn niemand |

> [!warning] Die Unterscheidung fällt in der Spezifikation
> Sie legt fest, wer eine Verarbeitung auslöst, wie viele Fälle sie umfasst und wer einen Fehler bemerkt. Das ist keine Frage der Technik.

> [!example] Derselbe Anwendungsfall auf beiden Wegen
> Die Sachbearbeitung tippt eine Papierrechnung im Dialog ein, die Partnerwerkstätten schicken eine Datei, die der Batch stündlich verarbeitet. Beide führen »Rechnung erfassen« aus und wenden dieselben Regeln an. Die Regeln stehen deshalb einmal im Anwendungsfall oder in einer Anwendungsfunktion.

Batchläufe sind vielfältig: eine Datei verarbeiten, Daten mit Nachbarsystemen austauschen, Ausgaben erzeugen, Daten reorganisieren und archivieren.

### Der Steckbrief je Batch

Grundlage ist die vollständige Liste aller Batches. Für jeden Batch gelten dieselben Angaben.

| Angabe | Frage | Beispiel Zahlungslauf |
| --- | --- | --- |
| Selektion | welche Sätze? | alle Zahlungen im Status freigegeben, die bis zum Ausführungsdatum fällig sind |
| Ablauf | welche Anwendungsfälle? | schließt Zahlung freigeben ab, Zahlungsdatei an den Zahlungsverkehr |
| Vorbedingungen | wann darf er laufen? | Rechnungen einlesen ist beendet, kein zweiter Zahlungslauf aktiv |
| Frequenz | wie oft? | täglich 22 Uhr, zusätzlich auf Anforderung |
| Parameter | was setzt der Fachbereich? | Ausführungsdatum, Vorgabe nächster Bankarbeitstag |
| Volumen | wie viel, wie lange? | rund 1.500 Zahlungen je Lauf, unter 20 Minuten |
| Fehler | was, wenn es schiefgeht? | Datei abgelehnt, Zahlungen bleiben freigegeben, nie doppelt, die Schadenabteilung erfährt es |

> [!note] Beispielwerte
> Batchliste und Steckbrief sind ein Beispiel für das Schadensystem. Uhrzeiten und Volumen sind erfunden.

> [!warning] Nie das Maschinendatum
> Das wichtigste Beispiel für einen Parameter ist ein Datum. Es ist ausgeschlossen, einfach das Maschinendatum zu nehmen. Das Datum hat rechtliche Bedeutung, und der Fachbereich bestimmt es. Läuft der Zahlungslauf nach einer Störung erst am nächsten Morgen, darf sich das Ausführungsdatum nicht stillschweigend verschieben.

## B3 · Druckausgaben

> [!tip] Definition
> Eine Druckausgabe ist ein Schriftstück, das das System erzeugt, auf Papier, als PDF oder als E-Mail. Niemand gibt darin etwas ein.

Spezifiziert werden alle Druckausgaben durch ein Ausgabeformular und eine Feldliste, ähnlich der Statik eines Dialogs, aber ohne Dynamik.

| Element | Bedeutung |
| --- | --- |
| Beschriftung | fester Text an einem Feld |
| Anzeigefeld | Wert aus dem Datenmodell (D1) |
| Textbaustein | fester Text, vom Fachbereich formuliert |
| berechnetes Feld | ermittelt eine Anwendungsfunktion (F3) |

> [!warning] Keine Eingabefelder, keine Bedienelemente
> Eine Druckausgabe hat keine Dynamik.

Die Feldliste des Abrechnungsschreibens:

| Feld | Herkunft | Regel |
| --- | --- | --- |
| Anschrift | Versicherungsnehmer.Anschrift | Postanschrift, nicht die Unfallstelle |
| Datum | Parameter des Laufs (B2) | setzt der Fachbereich, nie das Maschinendatum |
| Schadennummer | Schadenfall.Schadennummer | – |
| Reparaturkosten | Rechnung.Rechnungsbetrag | Summe der geprüften Rechnungen |
| Selbstbeteiligung | Vertrag.Selbstbeteiligung | Zeile entfällt, wenn 0 € |
| Auszahlung | berechnet (F3) | Reparaturkosten minus Selbstbeteiligung |

> [!note] Erzeugen, Empfänger, Verbleib
> Das Abrechnungsschreiben erzeugt der Batch »Abrechnungen drucken« nach dem Zahlungslauf, im Einzelfall auch der Dialog »Zahlung freigeben«. Empfänger ist der Versicherungsnehmer, per Post oder als PDF im Kundenportal. Eine Kopie geht ins Dokumentenarchiv, ein Nachbarsystem.

> [!warning] Rechtlich verbindliche Schreiben
> Viele Druckausgaben sind rechtlich verbindliche Schreiben an Kunden. Ihr Inhalt ist Sache des Fachbereichs, nicht der Entwicklung.

## Prüfungsrelevant

- Dialog, Formular und Feldliste unterscheiden, Statik und Dynamik trennen.
- Die drei Fragen der Dialoglandkarte nennen.
- Die vier Formularelemente aufzählen.
- Batch gegen Dialog abgrenzen, mit Auslöser, Umfang und Fehlerwahrnehmung.
- Die sieben Angaben des Batch-Steckbriefs wiedergeben.
- Die vier Elemente einer Druckausgabe nennen und begründen, warum sie keine Dynamik hat.

## Quelle

- Foliensatz: `01_vorlesungen/v03-systemspezifikation/v03-systemspezifikation.pdf`, S. 107–139
- Foliennotizen: `01_vorlesungen/v03-systemspezifikation/notizen.html`, Folie 47 bis 54
- Vorher: [[v03-07-bausteingruppe-daten]], weiter: [[v03-09-nachbarsysteme-und-schnittstellen]]
- Übersicht: [[v03-00-ueberblick]]
