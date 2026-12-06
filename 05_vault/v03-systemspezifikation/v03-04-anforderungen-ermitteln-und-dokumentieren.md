---
title: "Anforderungen ermitteln und dokumentieren"
chapter: "v03 · 03 Requirements Engineering"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v03-systemspezifikation/ · PDF S. 35–59"
tags: [vorlesung/v03, thema/requirements-engineering, thema/ermittlung]
updated: 2026-12-06
---

# Anforderungen ermitteln und dokumentieren

> [!note] Worum es geht
> Der praktische Teil des Requirements Engineering. Er zeigt, wie man das System abgrenzt, woher Anforderungen kommen, in welcher Form man sie festhält und wo die Spezifikation endet und die Konstruktion beginnt.

## Die Beispiele noch einmal

Die sechs Anforderungen aus [[v03-03-requirements-engineering]] werden hier aufgelöst. Das Ergebnis, damit es beim Wiederholen sitzt:

| Anforderung | Art |
| --- | --- |
| Das System muss barrierefrei nutzbar sein | Qualitätsanforderung |
| Das System muss den rechtlichen Bestimmungen zum Datenschutz nach EU-DSGVO genügen | Randbedingung |
| Das System muss dem Nutzer die Möglichkeit bieten, Artikel in den Warenkorb zu legen | funktionale Anforderung |
| Die Entwicklung des Systems darf maximal 200 PT in Anspruch nehmen | Randbedingung |
| Der Kampfpanzer muss in der Lage sein, Daten von der Drohne zu empfangen | funktionale Anforderung |
| Das Sturmgewehr muss bei Schnellfeuer auch nach 150 Schuss Ziele über 300 bis 400 Meter ohne Abweichung treffen | Qualitätsanforderung |

## System und Systemkontext abgrenzen

> [!tip] Definition
> Systeme stehen in der Regel nicht für sich alleine, sondern interagieren mit anderen Systemen. Zur Ermittlung der Anforderungen muss daher abgegrenzt werden, was zum System und seiner Umgebung (Systemkontext) gehört und was nicht. (nach Pohl und Rupp, 2021)

Die Folie nennt drei Regeln:

- Die Abgrenzung ist in der SOLL-Perspektive vorzunehmen, nicht in der IST-Perspektive.
- Im Systemkontext können sich Personen, Systeme im Betrieb, Prozesse, Ereignisse und Dokumente befinden.
- Erste Anforderungen ergeben sich durch diese Aspekte und müssen immer im jeweiligen Kontext definiert werden.

```mermaid
flowchart TB
    subgraph U["Irrelevante Umgebung"]
        subgraph K["Systemkontext"]
            S["System"]
        end
    end
    S --- SG["Systemgrenze"]
    K --- KG["Kontextgrenze"]
```

> [!warning] Drei Grenzen, nicht zwei
> Die Grafik unterscheidet Systemgrenze und Kontextgrenze. Der Systemkontext ist der relevante Ausschnitt der Umgebung, die irrelevante Umgebung bleibt außen vor. Wer beides verwechselt, spezifiziert zu viel.

## Quellen und Techniken der Ermittlung

Die Folie nennt drei Anforderungsquellen und fünf Gruppen von Ermittlungstechniken (nach Pohl und Rupp, 2011).

| Anforderungsquelle | |
| --- | --- |
| Stakeholder | Personen und Organisationen mit Einfluss auf die Anforderungen |
| Dokumente | vorhandene Unterlagen, Formulare, Verträge, Altlasten |
| Systeme in Betrieb | die bestehende Landschaft, die abgelöst oder ergänzt wird |

| Gruppe | Techniken |
| --- | --- |
| Befragungstechniken | Interview, Fragebogen |
| Kreativitätstechniken | Brainstorming, BS paradox, Perspektivenwechsel, Analogietechnik |
| Dokumentenzentrierte Techniken | Systemarchäologie, perspektivenbasiertes Lesen, Wiederverwendung |
| Beobachtungstechniken | Feldbeobachtung, Apprenticing |
| Unterstützende Techniken | Mindmapping, Workshops, Audio- und Videoaufzeichnung, Prototypen, Bildkartenmethode |

> [!note] Apprenticing
> Bei dieser Beobachtungstechnik arbeitet der Spezifikateur eine Zeit lang neben der Fachkraft und lernt die Tätigkeit mit. Die Folie nennt die Technik ohne weitere Erläuterung.

## Repräsentationsformen des Dokumentierens

Pohl und Rupp (2021, S. 51 f.) unterscheiden vier Formen, die Folie ordnet ihnen Beispiele und Siederslebens Kategorien zu.

| Form | Inhalt | Beispiele | Siedersleben |
| --- | --- | --- | --- |
| Natürlichsprachig | Aussagen in natürlicher Sprache, mitunter mit eingeschränktem Wortschatz und Satzbau | Prosa, Einzelanforderungen, Beispiele | »Roman« |
| Vorlagenbasiert | vorgegebene Schablonen legen fest, was und wie dokumentiert wird | Satzschablonen, Use-Case-Schablonen, Gliederungsvorlagen | »Roman«, strukturiert |
| Modellbasiert | grafische Modelle mit festem Zweck und eigener Abstraktion, oft in UML | Klassendiagramme, Aktivitätsdiagramme | »Schnittmuster« |
| Weitere Formen | Prototypen machen Anforderungen erlebbar, daneben Zeichnungen | Wireframes, Mock-ups, native Prototypen | »Prototyp« |

> [!tip] Die Zuordnung nach Lesergruppe
> Fachbereich: Prosa, Übersichtsbilder, Prototyp. Entwicklungsteam: Diagramme, Pseudocode. Daraus folgt die Faustregel der Folie, dass ein Dokument zu verstehen nicht heißt, es beurteilen zu können.

Zur Rolle des Prototyps hält die Foliennotiz fest: Er lässt sich nicht zum genauen Studium mit nach Hause nehmen und eignet sich nicht als verbindliche Dokumentation, weil er nicht die Grundlage eines Vertrags ist. In der Praxis werden die Formen deshalb kombiniert.

## Der Kreislauf des Verstehens

Der Kreislauf nach Siedersleben (2003, S. 33 f.) hat fünf Schritte.

```mermaid
flowchart LR
    E["1 · Erzählen"] --> N["2 · Niederschreiben"]
    N --> U["3 · Übersetzen"]
    U --> Z["4 · Zeigen"]
    Z --> V["5 · Verbessern"]
    V --> N
```

| Schritt | Was geschieht |
| --- | --- |
| 1 · Erzählen | der Fachbereich erzählt dem Spezifikateur, wie er sich eine neue Funktion vorstellt |
| 2 · Niederschreiben | der Spezifikateur schreibt das Verstandene in seiner Darstellung nieder, also Objekt-Beziehungsbilder, Ablaufdiagramme, Pseudocode, dabei strukturiert er die Vorstellungen, erkennt Komplexität und sichert die Konsistenz |
| 3 · Übersetzen | seinen Lösungsvorschlag übersetzt er in die Darstellung des Fachbereichs, etwa in eine Dialog-Beschreibung |
| 4 · Zeigen | er zeigt das Dokument oder den Oberflächen-Prototypen und stellt überrascht fest, dass er vieles falsch verstanden hat |
| 5 · Verbessern | am Dokument für den Fachbereich werden Änderungen, Verbesserungen und Erweiterungen vorgenommen, dann geht es mit Schritt 2 weiter |

> [!tip] Zweck
> Verständigung verbessern, Missverständnissen vorbeugen und rasch eine tragfähige Lösung finden. Siedersleben nennt den Kreislauf den Schlüssel zu einer erfolgreichen Spezifikation.

Zur Praxis hält die Foliennotiz fest, dass der Kreislauf in der Arbeitssitzung gelebt wird, in der Spezifikateure und Fachbereich zusammenkommen. Die Spezifikateure sollten zu zweit auftreten, weil einer allein die Informationen kaum zugleich aufnehmen, mitschreiben und hinterfragen kann. Ein formelles Protokoll ist nicht nötig, das Ergebnis dokumentiert sich im Fortschritt der Spezifikation.

## Wo die Spezifikation endet

Das Beispiel ist die Anforderung an den Warenkorb, in vier Stufen verfeinert (nach Siedersleben, 2003, S. 43 f.).

| Stufe | Inhalt | Gehört zu |
| --- | --- | --- |
| Anforderung | der Nutzer kann Artikel in den Warenkorb legen | Spezifikation |
| Fachliches Detail | Menge, Preis und Summe, vergriffene Artikel sind gesperrt | Spezifikation |
| Fachliche Lösung | die Komponente Warenkorb fragt die Komponente Lager nach dem Bestand | Systemkonstruktion |
| Technische Lösung | Warenkorb als JSON in der Session, Bestand per GET /lager/{id} | Systemkonstruktion |

> [!warning] Vier Gefahren, wenn die Lösung in der Spezifikation steht
> 1. Die Spezifikation nimmt zu viele Gedanken zur technischen Umsetzung auf.
> 2. Die Spezifikationsdokumente werden zu umfangreich.
> 3. Die Verständlichkeit leidet, weil der Fachbereich Komponenten und Datenformate nicht beurteilen kann.
> 4. Die Konstruktion entscheidet anders, weil sie mehr über Technik und Rahmenbedingungen weiß. Die Spezifikation ist dann an dieser Stelle falsch und veraltet.

Im Beispiel schneidet die Konstruktion anders: Den Bestand liefert eine eigene Komponente Verfügbarkeit, und der Warenkorb liegt in der Datenbank statt in der Session. Beide Entscheidungen erfüllen die Anforderung weiterhin.

> [!tip] Vorschlag zur Abgrenzung
> Dinge, die der Endanwender oder Fachbereich des Systems verstehen und für die Abnahme beurteilen muss, beschreiben das WAS. Alles, was den Fachbereich nicht interessiert, gehört zum WIE. Damit sind die Abgrenzungskriterien von der Spezifikation selbst auf die Lesergruppen verlagert.

## Prüfungsrelevant

- Die Abgrenzung in der SOLL-Perspektive begründen können.
- Die fünf Gruppen von Ermittlungstechniken mit je zwei Beispielen nennen.
- Die vier Repräsentationsformen den drei Kategorien Siederslebens zuordnen.
- Den Kreislauf des Verstehens in fünf Schritten zeichnen und seinen Zweck erklären.
- Die vier Gefahren einer zu weit gehenden Spezifikation aufzählen.
- Die WAS-und-WIE-Grenze an den Lesergruppen festmachen, nicht an der Technik.

## Quelle

- Foliensatz: `01_vorlesungen/v03-systemspezifikation/v03-systemspezifikation.pdf`, S. 35–59
- Foliennotizen: `01_vorlesungen/v03-systemspezifikation/notizen.html`, Folie 29, 30 und 31
- Vorher: [[v03-03-requirements-engineering]], weiter: [[v03-05-bausteine-der-spezifikation]]
- Übung dazu: [[ue03-00-ueberblick]]
