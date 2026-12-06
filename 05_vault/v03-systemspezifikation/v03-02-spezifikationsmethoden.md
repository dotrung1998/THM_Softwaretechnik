---
title: "Spezifikationsmethoden"
chapter: "v03 · 02 Spezifikationsmethoden"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v03-systemspezifikation/ · PDF S. 16–25"
tags: [vorlesung/v03, thema/methoden, thema/uml]
updated: 2026-12-06
---

# Spezifikationsmethoden

> [!note] Worum es geht
> Zwei Zeitstrahlen zeigen, wie aus dem seitenlangen Prosa-Dokument strukturierte Methoden wurden und wie die agile Welle den Schwerpunkt vom Dokument zum Gespräch verschob.

## Der »Victorian Novel«

Ed Yourdon schreibt in seinem Buch Modern Structured Analysis sarkastisch, dass es vor der Strukturierten Analysis lediglich den Viktorianischen Roman als Dokumentationsmethode für System-Anforderungen gab.

Tatsächlich gibt es viele Beispiele für derartige Spezifikations-Konvolute. Die zugehörigen Realisierungsprojekte erzählen die Geschichte von chaotischen Projekt-Situationen, von ausufernden Kosten und von Projektabbrüchen.

> [!warning] Im Klartext
> Anforderungen als seitenlanger Fließtext lassen sich kaum überblicken und prüfen. Solche Projekte geraten aus dem Ruder. Deshalb braucht es strukturierte Methoden.

## Zeitstrahl der Spezifikationsmethoden nach Siedersleben (2003)

```mermaid
timeline
    title Spezifikationsmethoden bis 1997
    vor 1978 : Victorian Novel
    1978 : Structured Analysis (Tom DeMarco)
    1988 : Sachbearbeiter-Modell (sd&m, Johannes Siedersleben)
    1991 : Objektorientierte Analyse (Booch, Rumbaugh)
    1992 : Geschäftsprozess-Modell, Use Cases (Ivar Jacobson)
    1996 : Unified Modeling Language (Booch, Rumbaugh, Jacobson)
    1997 : Analysis Patterns (Martin Fowler)
```

Die Methoden im Einzelnen:

| Methode | Kern |
| --- | --- |
| Victorian Novel | Anforderungen als langer Fließtext ohne feste Struktur, kein Ansatz im eigentlichen Sinn, sondern der Zustand, gegen den sich die Methoden richten |
| Structured Analysis (DeMarco, 1978) | das System als Netz von Prozessen, die Daten umformen, mit Datenflussdiagrammen, Data Dictionary und Mini-Specs, vom Kontextdiagramm schrittweise verfeinert |
| Sachbearbeiter-Modell (sd&m, Siedersleben, 1988) | beschreibt, was die Sachbearbeiter am System sehen und tun, also Datenmodell, Anwendungsfälle, Dialoge und Batches, aus dieser Linie stammen die Bausteine dieser Vorlesung |
| Objektorientierte Analyse (Booch, Rumbaugh, 1991) | die Fachwelt als Objekte, die Daten und Verhalten bündeln, gruppiert in Klassen mit Beziehungen, Rumbaughs Fassung heißt OMT |
| Use Cases (Jacobson, 1992) | ein Anwendungsfall beschreibt, wie ein Akteur mit dem System ein für ihn nützliches Ergebnis erreicht, Ausgangspunkt sind Abläufe aus Sicht der Nutzer |
| UML (Booch, Rumbaugh, Jacobson, ab 1996) | die drei vereinheitlichen ihre Notationen, 1997 wird die UML Standard der OMG |
| Analysis Patterns (Fowler, 1997) | bewährte fachliche Modelle zum Wiederverwenden, etwa für Parteien, Messungen oder Buchungen |

> [!tip] Merksatz
> Die UML ist eine Notation, keine Methode. Sie sagt, wie man ein Modell zeichnet, nicht, in welcher Reihenfolge man vorgeht.

Zur Structured Analysis nennt die Folie drei Merkmale: die Gliederung in logische Komponenten (Datenflüsse, Speicher, Prozesse), die Darstellung in genau definierten grafischen Modellen und die Verfeinerung, also erst grob beschreiben und dann mit denselben Modellen detaillieren. Zur objektorientierten Analyse hält sie fest, dass Lehrbücher gern ein überaus optimistisches Bild zeichnen, nämlich das der Spezifikationsmethode schlechthin für alle Aufgaben.

## Keine Methode dogmatisch fordern

Das Zitat von Siedersleben (2003, S. 29):

> Hat man […] in mehreren Unternehmen in unterschiedlichen Projekten mit verschiedenen Spezifikationsmethoden gearbeitet, und hat man dann noch die Realisierung der spezifizierten Systeme erlebt, dann kommt man […] zu folgender Erkenntnis: Es ist wenig sinnvoll, dogmatisch den Einsatz einer bestimmten Spezifikationsmethode zu fordern. Besser ist es, die Vor- und Nachteile der einzelnen Ansätze zu kennen und bei der Entscheidung für eine Methode Rücksicht auf das Projektumfeld zu nehmen.

## Wie es weiterging: vom Dokument zum Gespräch

Seit der Jahrtausendwende prägt die agile Softwareentwicklung die Spezifikation, also weniger Dokument und Notation und mehr gemeinsames Verständnis durch Gespräch, Beispiele und ausführbare Tests.

```mermaid
timeline
    title Spezifikation nach der Jahrtausendwende
    1999 : User Stories (Kent Beck)
    2003 : Domain-Driven Design (Eric Evans)
    2006 : Behaviour-Driven Development (Dan North)
    2011 : Specification by Example (Gojko Adzic)
    2013 : Event Storming (Alberto Brandolini)
    ab 2025 : Spec-Driven Development (Spec Kit, Kiro)
```

| Ansatz | Was er festhält |
| --- | --- |
| User Stories (Beck, 1999) | eine Anforderung aus Nutzersicht in der Form »Als … möchte ich …, damit …«, die Karte ist Gesprächsanlass und keine fertige Spezifikation, Akzeptanzkriterien sagen, wann sie erfüllt ist |
| Domain-Driven Design (Evans, 2003) | Fachleute und Entwickler sprechen eine gemeinsame Fachsprache, die sich bis in den Code fortsetzt, große Fachwelten werden in Bounded Contexts geschnitten |
| Behaviour-Driven Development (North, 2006) | Verhalten als Szenario im Schema Gegeben, Wenn, Dann in einer Sprache, die Fachbereich und Entwicklung gleichermaßen lesen |
| Specification by Example (Adzic, 2011) | Anforderungen an konkreten Beispielen klären, mit dem Fachbereich, die Beispiele laufen als automatisierte Tests, Ergebnis ist eine lebende Dokumentation |
| Event Storming (Brandolini, 2013) | Workshop-Format, in dem fachliche Ereignisse auf Haftnotizen in zeitlicher Folge an eine Wand geklebt werden |
| Spec-Driven Development (ab 2025) | die Spezifikation ist das führende Artefakt, ein KI-Agent leitet daraus Entwurf, Aufgaben und Code ab, bislang Werkzeugpraxis und keine gefestigte Methode |

> [!note] Einordnung
> Den agilen Ansätzen gemeinsam ist, dass die Spezifikation im Gespräch entsteht und an Beispielen und Tests überprüfbar wird. Spec-Driven Development kehrt ein Stück weit zum Dokument zurück, weil der Agent den Kontext schriftlich braucht, den unter Menschen das Gespräch liefert.

> [!example] Grenze des Spec-Driven Development
> Zur Kritik nennt die Foliennotiz: viel Vorab-Spezifikation, an die sich die Agenten nicht zuverlässig halten, nach Böckeler auf martinfowler.com, 10/2025.

## Prüfungsrelevant

- Die beiden Zeitstrahlen in ihrer Reihenfolge wiedergeben können, 1978 bis 1997 und 1999 bis heute.
- Die UML als Notation und nicht als Methode einordnen.
- Das Siedersleben-Zitat zur Methodenwahl begründen, Projektumfeld statt Dogma.
- User Story, BDD-Szenario und Specification by Example unterscheiden.
- Die agile Wende vom Dokument zum Gespräch erklären und die Rückkehr zum Dokument im Spec-Driven Development benennen.

## Quelle

- Foliensatz: `01_vorlesungen/v03-systemspezifikation/v03-systemspezifikation.pdf`, S. 16–25
- Foliennotizen: `01_vorlesungen/v03-systemspezifikation/notizen.html`, Folie 14 und Folie 16
- Vorher: [[v03-01-definition-und-ziele]], weiter: [[v03-03-requirements-engineering]]
- Übersicht: [[v03-00-ueberblick]]
