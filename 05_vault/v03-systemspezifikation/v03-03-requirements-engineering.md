---
title: "Requirements Engineering"
chapter: "v03 · 03 Requirements Engineering"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v03-systemspezifikation/ · PDF S. 26–34"
tags: [vorlesung/v03, thema/requirements-engineering, thema/anforderung]
updated: 2026-12-06
---

# Requirements Engineering

> [!note] Worum es geht
> Die Vorlesung wechselt vom Dokument zur Tätigkeit. Sie definiert Anforderung, Stakeholder und Requirements Engineering und ordnet Anforderungen in drei Arten, die in der Prüfung sicher unterschieden werden müssen.

## Drei Bedeutungen von »Anforderung«

Nach Pohl und Rupp (2021, S. 1), übersetzt aus dem IREB-Glossar (Glinz, 2020), ist eine Anforderung dreierlei:

| Nr. | Bedeutung | Wo sie liegt |
| --- | --- | --- |
| 1 | ein notwendiges Bedürfnis eines Stakeholders | beim Stakeholder |
| 2 | eine Fähigkeit oder Eigenschaft, die ein System erfüllen muss | im System |
| 3 | eine dokumentierte Repräsentation eines Bedürfnisses, einer Fähigkeit oder Eigenschaft | im Dokument |

> [!tip] Die drei Teile sind keine Merkmale
> Die Definition nennt drei Bedeutungen desselben Wortes, wie ein Wörterbucheintrag, nicht drei Bedingungen, die zusammen erfüllt sein müssen. Kurz gesagt: das Warum beim Menschen, das Was beim System, die Form auf dem Papier.

> [!warning] Zwei Folgerungen
> Eine Anforderung gibt es auch, wenn sie niemand aufgeschrieben hat, und gerade die implizite wird leicht vergessen. Die Dokumentation kann vom Bedürfnis abweichen, davon handelt die Karikatur »Was der Anwender wollte« aus [[v03-01-definition-und-ziele]].

## Stakeholder

> [!tip] Definition
> Ein Stakeholder eines Systems ist eine Person oder Organisation, die (direkt oder indirekt) Einfluss auf die Anforderungen des betrachteten Systems hat. (Pohl und Rupp, 2021)

## Definition Requirements Engineering

> [!tip] Definition
> Das Requirements Engineering ist ein systematischer und disziplinierter Ansatz zur Spezifikation und zum Management von Anforderungen mit dem Ziel, die Wünsche und Bedürfnisse der Stakeholder zu verstehen und die Gefahr zu minimieren, ein System auszuliefern, das diese Wünsche und Bedürfnisse nicht erfüllt.

Die Folie zerlegt den Satz in drei Teile:

- Wie: systematisch und diszipliniert, also ein geplantes Vorgehen mit erprobten Techniken statt Anforderungen nebenbei einsammeln.
- Was: Spezifikation und Management, also nicht nur einmal festhalten, sondern über die Lebensdauer pflegen, ändern und nachverfolgen.
- Wozu: verstehen, was die Stakeholder wollen, und das Risiko senken, am Bedarf vorbeizuliefern.

## Aktivitäten des Requirements Engineering

Die Folie zeigt einen Ablauf von der allgemeinen Idee zu konkreten Anforderungen (nach Pohl und Rupp, 2021).

```mermaid
flowchart LR
    A["Systemvision und<br/>Kontextanalyse"] --> B["Ermitteln"]
    B --> C["Dokumentieren"]
    C --> D["Prüfen und<br/>abstimmen"]
    D --> E["Verwalten"]
    E --> C
    A -.->|Anforderungen allgemein:<br/>Ideen, Ziele| B
    C -.->|Anforderungen konkret:<br/>abgestimmt und realisierbar| D
```

> [!note] Lesart der Grafik
> Links stehen die Anforderungen allgemein als Ideen und Ziele, rechts die abgestimmten und realisierbaren Anforderungen. Die Zeitachse läuft von links nach rechts, das Verwalten wirkt auf den ganzen Bestand.

## Arten von Anforderungen

Nach Pohl und Rupp (2021, S. 3–6) gibt es drei Arten.

| Art | Definition | Rolle |
| --- | --- | --- |
| Funktionale Anforderung | Anforderung bezüglich des Ergebnisses oder des Verhaltens, das von einer Funktion des Systems bereitgestellt werden soll | legt fest, was das System leisten soll, gegliedert in Funktions-, Verhaltens- und Strukturanforderungen |
| Qualitätsanforderung | Anforderung, die sich auf ein Qualitätsmerkmal bezieht, das nicht durch funktionale Anforderungen abgedeckt wird | legt fest, wie gut das System es leisten soll, etwa Performance, Verfügbarkeit, Zuverlässigkeit, prägt oft die Architektur |
| Randbedingung | Anforderung, die den Lösungsraum jenseits dessen einschränkt, was notwendig ist, um die funktionalen Anforderungen und die Qualitätsanforderungen zu erfüllen | für die Projektbeteiligten nicht beeinflussbar, wird nicht umgesetzt, sondern begrenzt System oder Entwicklungsprozess |

> [!tip] Merkhilfe
> Die funktionale Anforderung sagt, was das System tun soll. Die Qualitätsanforderung sagt, wie gut. Die Randbedingung sagt, in welchem Rahmen.

## Sechs Beispiele zum Einordnen

Die Vorlesung stellt sechs Anforderungen zur Klassifikation und löst sie auf den Folgeseiten auf. Die Auflösung:

| Anforderung | FA | QA | RB |
| --- | :-: | :-: | :-: |
| Das System muss barrierefrei nutzbar sein |  | ✓ |  |
| Das System muss den rechtlichen Bestimmungen zum Datenschutz nach EU-DSGVO genügen |  |  | ✓ |
| Das System muss dem Nutzer die Möglichkeit bieten, Artikel in den Warenkorb zu legen | ✓ |  |  |
| Die Entwicklung des Systems darf maximal 200 PT in Anspruch nehmen |  |  | ✓ |
| Der Kampfpanzer muss in der Lage sein, Daten von der Drohne zu empfangen | ✓ |  |  |
| Das Sturmgewehr muss bei Schnellfeuer auch nach 150 Schuss Ziele in einer Entfernung über 300 bis 400 Meter ohne Abweichung treffen |  | ✓ |  |

> [!warning] Zwei beliebte Fehlgriffe
> »Barrierefrei nutzbar« klingt nach Funktion, ist aber eine Qualität. Eine terminliche oder budgetäre Grenze wie 200 PT ist eine Randbedingung und keine Qualitätsanforderung.

## Prüfungsrelevant

- Die drei Bedeutungen von Anforderung mit ihrem Ort nennen können.
- Stakeholder und Requirements Engineering wörtlich wiedergeben können.
- Die fünf Aktivitäten in ihrer Reihenfolge zeichnen können.
- Die drei Arten sicher an Beispielen unterscheiden, das ist die typische Prüfungsaufgabe.
- Wissen, dass Qualitätsanforderungen die Architektur stärker prägen als funktionale.

## Quelle

- Foliensatz: `01_vorlesungen/v03-systemspezifikation/v03-systemspezifikation.pdf`, S. 26–34
- Foliennotizen: `01_vorlesungen/v03-systemspezifikation/notizen.html`, Folie 19, 22 und 24
- Vorher: [[v03-02-spezifikationsmethoden]], weiter: [[v03-04-anforderungen-ermitteln-und-dokumentieren]]
- Begriffe: [[glossar]]
