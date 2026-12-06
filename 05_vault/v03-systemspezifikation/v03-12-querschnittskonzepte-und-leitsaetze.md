---
title: "Querschnittskonzepte, Leseanleitung und Leitsätze"
chapter: "v03 · 04 Bausteine der Spezifikation"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v03-systemspezifikation/ · PDF S. 183–196"
tags: [vorlesung/v03, thema/querschnitt, thema/leitsaetze]
updated: 2026-12-06
---

# Querschnittskonzepte, Leseanleitung und Leitsätze

> [!note] Worum es geht
> Die letzten drei Bausteine und die Regeln, die über allen stehen. Sie beantworten, was für das ganze System gilt, wer was liest und wie lang ein Papier sein darf.

## N2 · Querschnittskonzepte

> [!tip] Definition
> Querschnittskonzepte (Siedersleben, 2003, S. 63) fassen die Konzepte zusammen, die bestimmte Aspekte des Verhaltens oder Aussehens des gesamten Systems betreffen.

Querschnittlich heißt: Sie gehören nicht zu einem einzelnen Anwendungsfall, Dialog oder Batch, sondern gelten in allen. Würde man sie in jedem Baustein für sich regeln, entstünden Widersprüche. Deshalb werden sie einmal für das ganze System festgelegt, und die übrigen Bausteine verweisen darauf. Sofern der Umfang es erfordert, entsteht für ein Querschnittskonzept ein eigenes Dokument, etwa ein Berechtigungskonzept.

| Konzept | Inhalt |
| --- | --- |
| Mandantenfähigkeit | ein System bedient mehrere Mandanten, etwa die Gesellschaften eines Konzerns, die Daten bleiben getrennt |
| Berechtigungen | wer welche Funktionen ausführen und welche Daten sehen darf |
| Historisierung | Änderungen überschreiben den alten Stand nicht, sondern legen einen neuen mit Gültigkeitszeitraum an |
| Nachweisbarkeit | fachlich wichtige Vorgänge bleiben für Revision und Prüfer nachweisbar, gemeint ist die fachliche Anforderung, nicht die technische Protokollierung |
| Datenschutz | für personenbezogene Daten ist einheitlich geregelt, wozu sie dienen, wer sie einsehen darf und wann sie gelöscht werden |
| Mehrsprachigkeit | Texte, Datums- und Betragsformate richten sich nach Benutzer oder Empfänger |
| Datenintegrität | Daten sind überall nach denselben Regeln vor unbefugter oder versehentlicher Änderung geschützt |

> [!warning] Was bewusst nicht hierher gehört
> Sammlungen aus der Softwarearchitektur wie die querschnittlichen Konzepte von arc42, etwa Logging, Persistenz und Ausnahmebehandlung. Sie beschreiben, wie ein Konzept technisch umgesetzt wird, und gehören in die Systemkonstruktion. Die Spezifikation legt fest, was fachlich verlangt ist.

## E1 · Die Leseanleitung

> [!tip] Definition
> Die Leseanleitung enthält Empfehlungen für die verschiedenen Lesergruppen: Wer sollte was in welcher Reihenfolge lesen?

Nötig ist sie aus drei Gründen:

1. Die Lesergruppen sind heterogen. Der Fachbereich will wissen, ob seine Arbeit richtig beschrieben ist, das Entwicklungsteam, was es bauen soll, die Qualitätssicherung, woran sie die Abnahme prüft, das Management, was das Projekt kostet und wann es fertig ist.
2. Die Spezifikation ist umfangreich. Siedersleben beschreibt 17 Bausteine, allein die Anwendungsfälle dürfen 100 Seiten umfassen. Ohne Hinweis liest jeder entweder alles oder nach Gefühl.
3. Siedersleben stellt seinen Bausteinen die Regel voran, dass nur Papiere erstellt werden, die auch ihren Leser finden. Die Leseanleitung macht diese Regel sichtbar. Findet sich für einen Baustein in keiner Spalte ein Leser, ist das ein Hinweis, dass er entbehrlich ist.

Sie erklärt außerdem die grafischen Notationen der Spezifikation und gibt eine Übersicht über die Namenskonventionen des Projekts.

### Vier Lesewege im Beispiel

- Projektleitung und Management: zuerst P1, dann P2, in S3 stehen Stichtag und point of no return, in S2 der Aufwand, von N1 genügen die unabdingbaren Anforderungen.
- Fachbereich: P1, dann F1 und F2, Dialoge B1 und Druckausgaben B3, die Batches B2, S3 sagt, was sich am Stichtag ändert, unbekannte Begriffe stehen im Glossar.
- Design- und Entwicklungsteam: P1, P2, dann N1 und N2, weil sie die Architektur prägen, dann F2 und F3, dann D1 und D2, darauf beziehen sich B1, B2 und S1.
- Qualitätsbeauftragte: P1, dann N1, deren Prüfkriterien sind die Abnahmekriterien, dann F2 und F3 für die Testfälle, die Fehlerfälle von B2, S2 und S3 für die Tests im Ernstfall.

> [!note] Zwei Lehren aus dem Beispiel
> Die Lesereihenfolge ist nicht die Reihenfolge des Dokuments und keine feste Regel. Auch die Gründlichkeit gehört dazu, manches genügt zu überfliegen. Und kein Baustein bleibt ohne Leser.

## E2 · Das Glossar

> [!tip] Definition
> Das Glossar enthält Definitionen der wichtigen Begriffe des Anwendungsbereichs, in fachlicher und oder alphabetischer Ordnung. (Siedersleben, 2003, S. 63)

In einem Projekt arbeiten Menschen zusammen, die verschiedene Sprachen sprechen. Der Fachbereich sagt »Schaden« und meint mal die Beule am Fahrzeug, mal den Vorgang in der Schadenabteilung. Das Glossar legt fest, welches Wort was bedeutet.

| Was hineingehört | |
| --- | --- |
| Fachbegriffe | des Anwendungsbereichs |
| Alltagswörter | mit besonderer Bedeutung im Kontext |
| Abkürzungen | und Akronyme |
| Synonyme und Homonyme | gekennzeichnet, also verschiedene Wörter mit gleicher Bedeutung und gleiche Wörter mit verschiedener Bedeutung |

Aufbau eines Eintrags:

| Spalte | Inhalt |
| --- | --- |
| Begriff | das Wort |
| Definition | ein Satz in der Sprache des Fachbereichs, ohne IT-Jargon |
| Abgrenzung | Begriffe, mit denen man ihn leicht verwechselt |
| Synonyme | damit man ihn auch unter dem anderen Wort findet, festgelegt wird aber eines |
| Bezug | der Baustein, in dem der Begriff präzisiert wird, etwa D1, D2, F1 oder F3 |

> [!example] Schaden und Schadenfall
> Im Alltag heißt beides »Schaden«. Fachlich ist der Schaden die Beeinträchtigung selbst, der Schadenfall der Vorgang, unter dem die Versicherung ihn bearbeitet. Ein Unfall mit zwei beschädigten Fahrzeugen kann zwei Schadenfälle auslösen.

> [!note] Redundanz zum Datenmodell ist erlaubt
> Das Datenmodell beschreibt Entitätstypen, Attribute und Beziehungen präzise für die Entwicklung, das Glossar erklärt die Begriffe in Sätzen für alle Leser. Es enthält außerdem Begriffe, die im Datenmodell gar nicht vorkommen.

> [!warning] Ein Glossar nützt nur, wenn es gepflegt wird
> Es wird zentral verwaltet, eine Person ist dafür verantwortlich, es wird über das ganze Projekt gepflegt, die Stakeholder stimmen die Definitionen gemeinsam ab, und es ist für alle verbindlich.

## Allgemeine Leitsätze der Spezifikation

Siedersleben stellt sie an den Anfang seines Kapitels über die Bausteine (2003, S. 49). Sie beschreiben einen Mittelweg zwischen zwei Irrwegen.

| Zu wenig | Mittelweg | Zu viel |
| --- | --- | --- |
| gar nicht spezifizieren, ein Irrweg | Wichtiges aufschreiben | Überspezifikation, Berge von Papier, die keiner liest |
| nur Bilder, anfangs übersichtlich, am Ende Chaos | nur Aufgeschriebenes ist verbindlich, und erst beim Schreiben fallen Lücken auf | Papiere, die schon beim Schreiben veralten |

> [!warning] Zu wenig
> Der vollständige Verzicht auf die Spezifikation, wie er um 2000 im Umfeld von Extreme Programming gelegentlich propagiert wurde, ist nach Siedersleben mit Sicherheit ein Irrweg. Auch die Beschränkung auf Bilder ist gefährlich: Bilder sind hilfreich, aber tausend Bilder sagen weniger als hundert Seiten sorgfältig geschriebene Dokumentation. Erst der Text erklärt, was ein Modell bedeutet.

> [!warning] Zu viel
> Viele Projekte haben sich buchstäblich zu Tode spezifiziert und Berge von Dokumenten erstellt, die keiner liest, die unverständlich und schon zum Erstellungszeitpunkt veraltet sind.

Die zwei Regeln des Mittelwegs:

1. Es werden nur Papiere erstellt, die auch ihren Leser finden, denn alles andere ist vertane Zeit. Deshalb sind die Bausteine ein Baukasten, deshalb gibt es für Anwendungsfunktionen keine Standardgliederung, und deshalb gibt es die Leseanleitung.
2. Nur kurze Papiere sind gute Papiere. Was kurz heißt, hängt von der Zielgruppe ab.

| Größe | Richtwert aus der Vorlesung |
| --- | --- |
| Management | eine Seite, höchstens drei |
| Anwendungsfälle | etwa 30 Fälle à 3 Seiten, zusammen rund 90 Seiten |
| Feldliste je Dialog | selten länger als eine Seite |
| Zustände eines Dialogs | als grobe Regel höchstens sieben |

> [!tip] Der Leser ist das Maß
> Ob ein Papier entsteht und wie lang es sein darf, entscheidet seine Lesergruppe. Denselben Gedanken nutzt Siedersleben für die Abgrenzung gegen die Systemkonstruktion: Was der Fachbereich verstehen und für die Abnahme beurteilen muss, gehört zum WAS.

## Prüfungsrelevant

- Querschnittskonzept definieren und drei Beispiele nennen.
- Die drei Gründe für eine Leseanleitung wiedergeben.
- Die Bestandteile eines Glossareintrags nennen und Schaden gegen Schadenfall abgrenzen.
- Die zwei Regeln des Mittelwegs und ihre Begründung erklären.
- Die Richtwerte für die Länge nennen können.

## Quelle

- Foliensatz: `01_vorlesungen/v03-systemspezifikation/v03-systemspezifikation.pdf`, S. 183–196
- Foliennotizen: `01_vorlesungen/v03-systemspezifikation/notizen.html`, Folie 65 bis 70
- Vorher: [[v03-11-nichtfunktionale-anforderungen]]
- Übersicht: [[v03-00-ueberblick]], Prüfung: [[pruefungsvorbereitung]]
