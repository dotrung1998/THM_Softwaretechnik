---
title: "Struktur des Vorgehens"
chapter: "v02 · 01"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v02-projektmodell/ · PDF S. 14–39"
tags: [vorlesung/v02, thema/vorgehensmodell, thema/phasen]
updated: 2026-12-06
---

# Struktur des Vorgehens

> [!note] Worum es geht
> Aus der offenen Frage „Wie gehen Sie vor?“ wird ein Modell: acht Tätigkeiten, sechs Phasen, drei Querschnittsaufgaben. Das Modell stammt von Siedersleben und ist als Ordnungsrahmen gemeint, nicht als starre Reihenfolge.

## Die Ausgangsfrage

Die Folie stellt eine Frage an die Teilnehmer:innen [PDF S. 15]:

> Sie sollen ein umfangreiches Softwareprojekt für einen Auftraggeber durchführen. Wie gehen Sie vor, vom ersten Telefonklingeln bis zur Inbetriebnahme der Software beim Kunden? Was sind Ihre Tätigkeiten?

Die Antwort der Folien sind acht Tätigkeiten [Siedersleben, 2003, PDF S. 16–24]:

| Nr. | Tätigkeit |
| --- | --- |
| 01 | Problem verstehen |
| 02 | Anforderungen erheben und verwalten |
| 03 | System modellieren und spezifizieren |
| 04 | System strukturieren |
| 05 | Code programmieren |
| 06 | System testen |
| 07 | System in Betrieb nehmen |
| 08 | System am Leben erhalten |

> [!tip] Merksatz
> Die acht Tätigkeiten sind Beispiele, nicht das Modell. Das Modell entsteht, indem man sie zu Phasen mit definierten Zwischenergebnissen bündelt.

## Das Projektmodell nach Siedersleben

Die Begründung auf der Folie [Siedersleben, 2003, S. 5]:

> Ein Softwareprojekt im industriellen Maßstab ist ein komplexer Prozess. Notwendig ist eine geordnete Projektdurchführung mit definierten Zwischenergebnissen.

Ein Projektmodell beschreibt demnach drei Dinge [PDF S. 27]:

- die Beteiligten und ihre Rollen,
- die Phasen mit ihren Aktivitäten und deren Ergebnisse,
- die Reihenfolge und Verschränkung von Aktivitäten.

Daraus ergeben sich sechs Phasen [Siedersleben, 2003, S. 5]:

```mermaid
flowchart LR
    A[Studie] --> B[Systemspezifikation]
    B --> C[Systemkonstruktion]
    C --> D[Implementierung]
    D --> E[Integration und Einführung]
    E --> F[Wartung]
```

> [!note] Einordnung
> Der Foliensatz von V02 behandelt Studie und Systemspezifikation ausführlich, weil die folgenden Vorlesungen dort ansetzen. Konstruktion, Implementierung, Integration und Wartung bleiben in dieser Vorlesung Überblick.

## Querschnittsaufgaben

Über alle Phasen hinweg liegen drei Aufgaben [Siedersleben, 2003, S. 5, PDF S. 29]:

- Projektmanagement,
- Qualitätssicherung,
- Konfigurationsmanagement.

> [!warning] Typische Stolperfalle
> Querschnittsaufgaben sind keiner Phase zugeordnet. Wer sie als eigene Phase hinter der Implementierung einplant, plant sie zu spät.

## Stufen: mehrere Releases

Große Systeme werden oft in mehreren Stufen ausgeliefert [Siedersleben, 2003, S. 5, PDF S. 30–36].

| Begriff | Bedeutung auf der Folie |
| --- | --- |
| Stufe | Release |
| Ergebnis jeder Stufe | produktiv genutztes (Teil-)System |
| Verhältnis der Stufen | Stufen können sich zeitlich überlappen |

Die Folie zeigt zwei Varianten. Ohne zeitliche Überlappung folgen die Teilsysteme 1, 2 und 3 nacheinander. Mit zeitlicher Überlappung beginnt Teilsystem 2, während Teilsystem 1 noch läuft, und Teilsystem 3 beginnt, während Teilsystem 2 läuft.

```mermaid
flowchart LR
    subgraph ohne[Ohne zeitliche Überlappung]
        direction LR
        T1a[Teilsystem 1] --> T2a[Teilsystem 2] --> T3a[Teilsystem 3]
    end
    subgraph mit[Mit zeitlicher Überlappung]
        direction LR
        T1b[Teilsystem 1] --> T2b[Teilsystem 2] --> T3b[Teilsystem 3]
        T1b -. läuft weiter .-> T2b
        T2b -. läuft weiter .-> T3b
    end
```

## Verzahnung der Phasen

Die Reihenfolge und die Phasenabgrenzung sind nicht so strikt, wie die Kette der sechs Phasen vermuten lässt [Siedersleben, 2003, S. 5, PDF S. 37–38]:

> Es ist z. B. sinnvoll, Teile der Konstruktion zu beginnen (technische Konstruktion), während (die meisten) Teammitglieder noch mit der Spezifikation beschäftigt sind.

Die Folie unterscheidet dafür zwei Fälle: eine typische Überlappung und eine kaum vorhandene Überlappung zwischen benachbarten Phasen.

> [!tip] Merksatz
> Das Projektmodell ordnet die Phasen, es verbietet die Überlappung nicht. Die Überlappung ist der Normalfall, die Kette ist der Sonderfall.

## Nutzen des Projektmodells

Die Folie nennt vier Nutzen [Siedersleben, 2003, S. 7, PDF S. 39]:

- Klare Zuordnung von Aufgaben, Pflichten und Verantwortung.
- Effiziente Aufbau- und Ablauforganisation.
- Gliederung in Zwischenergebnisse, damit ein Rahmen für Aufwandsschätzung, Projektplanung und Projektverfolgung.
- Begrifflichkeit zur Kommunikation im Projekt und außerhalb.

Dazu die Einordnung: Das Projektmodell ist inspiriert durch praktische Erfahrung aus einer Vielzahl von realen Projekten.

## Prüfungsrelevant

- Die acht Tätigkeiten vom ersten Telefonklingeln bis zum Betrieb nennen können.
- Die drei Bestandteile eines Projektmodells nach Siedersleben: Beteiligte und Rollen, Phasen mit Aktivitäten und Ergebnissen, Reihenfolge und Verschränkung.
- Die sechs Phasen in der richtigen Reihenfolge.
- Die drei Querschnittsaufgaben und warum sie phasenübergreifend sind.
- Stufe als Release, Ergebnis einer Stufe als produktiv genutztes Teilsystem, mögliche zeitliche Überlappung.
- Die vier Nutzen des Projektmodells.

## Quelle

- Foliensatz: `01_vorlesungen/v02-projektmodell/v02-projektmodell.pdf`, S. 14–39
- Foliennotizen: `01_vorlesungen/v02-projektmodell/notizen.html`
- [[v02-00-ueberblick|Überblick V02]] · [[v02-01-projektbegriff|Der Projektbegriff]] · [[v02-03-beteiligte-und-rollen|Beteiligte und ihre Rollen]]
