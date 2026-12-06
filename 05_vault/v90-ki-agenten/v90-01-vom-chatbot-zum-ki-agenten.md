---
title: "Vom Chatbot zum KI-Agenten"
chapter: "v90 · 01 Vom Chatbot zum KI-Agenten"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v90-ki-agenten/ · PDF S. 5–53"
tags: [vorlesung/v90, thema/llm, thema/ki-agent]
updated: 2026-12-06
---

# Vom Chatbot zum KI-Agenten

> [!note] Worum es geht
> Der Abschnitt klärt, was hinter ChatGPT und Co. steckt, worin sich ein Chatbot von einem KI-Agenten unterscheidet und aus welchen Teilen ein Agent besteht. Am Ende stehen die Begriffe Modell, Harness, Werkzeuge und Schleife, die der Rest des Exkurses braucht.

## Was hinter ChatGPT und Co. steckt

Hinter den Apps steht ein Large Language Model, kurz LLM. Die drei Buchstaben beschreiben, was es ist.

| Teil | Bedeutung | Was dahinter steckt |
| --- | --- | --- |
| L | Large, groß | Milliarden Parameter, trainiert auf Billionen Tokens |
| L | Language, Sprache | Text wird in Tokens zerlegt, Wörter oder Wortteile, zum Beispiel „An forder ungs analyse“ |
| M | Model, Modell | berechnet für jedes mögliche nächste Token eine Wahrscheinlichkeit |

Der Kern ist erstaunlich einfach. Das Modell berechnet für jedes Token, das es kennt, die Wahrscheinlichkeit, dass es als Nächstes kommt, mathematisch P(nächstes Token | Text davor). Dann wird ein Token ausgewählt, angehängt, und das Ganze beginnt von vorn. Weil nicht immer das wahrscheinlichste Token genommen wird, kann derselbe Prompt zu unterschiedlichen Antworten führen.

> [!example] Beispiel aus der Vorlesung
> „Nach der Vorlesung gehe ich noch schnell zum …“ und darunter die Fortsetzungen Bäcker 34 %, Training 22 %, Supermarkt 17 %, Arzt 9 %, Mond unter 1 %. Die Zahlen sind ausgedacht und ergeben zusammen nicht 100 %, weil sich der Rest auf alle anderen Tokens verteilt.

Modelle und Apps sind zwei Reihen. Die Modelle sind das Gehirn, die Apps das Fenster, in dem man mit ihnen redet.

| Reihe | Einträge der Folie |
| --- | --- |
| Modelle | GPT-6.1 Sol und Terra, Claude Opus, Fable und Mythos, Gemini, Mistral, Llama, DeepSeek |
| Apps | ChatGPT, Claude, Gemini, Copilot, Le Chat |

Copilot ist ebenfalls eine App, darin arbeiten vor allem GPT-Modelle. Le Chat ist die App von Mistral. Claude und Gemini heißen als App und als Modell gleich. Llama von Meta, Mistral und DeepSeek gibt es auch zum Herunterladen, sie laufen dann auf dem eigenen Rechner. Die Namen hinter einem Modell, etwa Sol und Terra bei GPT-6.1, sind Varianten, größer und klüger oder kleiner und schneller.

Die Unterscheidung kehrt bei den Coding Agents wieder. In opencode wird das Modell selbst gewählt, die App drumherum bleibt dieselbe.

## Vom Code zur Sprache

Die Folien zeigen drei Beispiele dafür, wie sich die Arbeit verschoben hat. Früher brauchte man eine Programmiersprache, heute reicht natürliche Sprache.

| Früher | Heute |
| --- | --- |
| `SELECT * FROM kunden WHERE alter > 18` | „Zeig mir alle Kunden über 18 Jahre“ |
| OpenSCAD-Code für einen Quader mit Zylinder | Skizze fotografieren, „Mach aus meiner Skizze ein 3D-Modell, das ich ausdrucken kann.“ |
| HTML und JavaScript für einen Antwortknopf | „Mach aus meinen Notizen zur Vorlesung ein Quiz mit zehn Fragen, das ich auf dem Handy spielen kann.“ |

> [!tip] Merksatz
> Programmieren wird nicht überflüssig. Es verschiebt sich, was die Arbeit ausmacht. Wer einen Agenten beauftragt, muss sagen können, was entstehen soll. Das ist der Kern der Systemspezifikation aus V03.

## Was ChatGPT kann und wo es aufhört

| ChatGPT antwortet | Getan wird es von Ihnen |
| --- | --- |
| Texte schreiben, Ausarbeitungen, E-Mails, Zusammenfassungen | Bleibt in seinem Fenster, kommt nicht an Ihre Dateien und Programme |
| Fragen beantworten, Erklärungen, Hilfe beim Lernen | Wartet auf Sie, nach jeder Antwort ist Schluss |
| Code schreiben, Fehlermeldungen erklären | Hat nur, was eingebaut ist, Ihre Systeme kann es nicht bedienen |
| Ideen entwickeln, Brainstorming, Konzepte | Sieht das Ergebnis nicht, ob es geklappt hat, erfährt es nur von Ihnen |

Die Grenze verschwimmt, weil die Anbieter laufend Werkzeuge einbauen. Der Unterschied liegt nicht im Wissen, sondern darin, wer den nächsten Schritt macht und wie weit die Hände reichen.

## Der Alltag mit Chatbots: Copy und Paste

1. Sie markieren Absatz 3 im Referat, kopieren ihn und fügen ihn in den Chat ein.
2. ChatGPT ist nur die App. Sie schickt die Eingabe an das Modell dahinter, nur diesen einen Absatz.
3. Das Modell schreibt eine kürzere Fassung, die App zeigt sie an.
4. Sie kopieren die Antwort zurück ins Referat. Ob sie wirklich unter 1000 Zeichen liegt, müssen Sie selbst nachzählen.
5. Mit dem nächsten Absatz geht alles von vorn los.

> [!warning] Die Engstelle
> Sie sind die Brücke. Das Modell sieht nur den Schnipsel, den Sie hineinkopieren, nicht die ganze Arbeit. Beim Programmieren ist es dasselbe, wer Code zwischen Chat und Editor kopiert, gibt dem Modell nur den Ausschnitt, den er für wichtig hält.

## Chatbot und KI-Agent

| Chatbot | KI-Agent |
| --- | --- |
| Ein Experte am Telefon | Ein Experte bei Ihnen im Büro |
| Weiß viel, kann aber nichts anfassen | Weiß viel und legt direkt los |
| Umsetzen müssen Sie alles selbst | Liest Dateien, schreibt Ergebnisse, nutzt Werkzeuge |

## Wie ein KI-Agent arbeitet

Ein Chatbot gibt eine Antwort. Ein Agent arbeitet iterativ, Runde um Runde, bis die Aufgabe erledigt ist.

```mermaid
flowchart TD
    A[Auftrag] --> B[01 Verstehen<br/>Aufgabe lesen]
    B --> C[02 Planen<br/>Schritte festlegen]
    C --> D[03 Handeln<br/>Werkzeuge nutzen, Dateien schreiben]
    D --> E[04 Prüfen<br/>Ergebnis kontrollieren]
    E -->|nicht gut genug| C
    E -->|fertig| F[Ergebnis an Sie]
```

Bei einem Coding Agent ist das Prüfen oft handfest. Er startet die Tests oder das Programm und liest die Ausgabe. Schlägt etwas fehl, ist das der Anlass für die nächste Runde.

## Ein Agent bei der Arbeit

Das Beispiel ist dasselbe Referat wie beim Copy und Paste, diesmal erledigt ein Agent die Arbeit. In neun Schritten läuft ein Auftrag einmal durch.

```mermaid
sequenceDiagram
    actor Sie
    participant H as Harness
    participant M as Modell
    participant W as Werkzeuge
    Sie->>H: Auftrag, Absatz 3 auf unter 1000 Zeichen kürzen
    H->>M: Auftrag, Anweisungen, Werkzeugliste
    M-->>H: Tool Call, Datei lesen
    Note over H: Leitplanken prüfen, lesen ist erlaubt
    H->>W: read
    W-->>H: Text des Referats
    H->>M: Verlauf mit Ergebnis
    M-->>H: Tool Call, Datei schreiben
    H->>W: write
    W-->>H: gespeichert, 870 Zeichen
    H->>M: Verlauf mit Ergebnis
    M-->>H: keine Werkzeuge mehr, fertig
    H-->>Sie: Gekürzt, 870 statt 1400 Zeichen
```

> [!tip] Zwei verschiedene Prüfungen
> Die Leitplanken prüfen vorher, ob ein Werkzeug erlaubt ist. Im Kreislauf prüft das Modell hinterher, ob das Ergebnis zum Auftrag passt. Beides ist nötig und nicht dasselbe.

Der Agent kann nichts anfassen. Er schreibt nur auf, welches Werkzeug er braucht. Dieser Wunsch heißt in der Fachsprache Tool Call. Danach geht alles wieder ans Modell, Anweisungen, Werkzeuge und der ganze bisherige Verlauf. Das Modell merkt sich nichts.

Fertig erkennt das Harness daran, dass kein Werkzeugwunsch mehr kommt. Das geht nur, weil der Auftrag sagt, woran man fertig erkennt. Hätte er nur „mach den Absatz besser“ gelautet, müsste das Modell raten.

## Vom Absatz zum ganzen Referat

Ein größerer Auftrag zeigt dieselbe Schleife mit 28 Runden und zwei Halten für Sie.

| Phase | Was passiert |
| --- | --- |
| Verstehen | Referat und Aufgabenstellung lesen |
| Recherchieren | jede Zahl im Web nachschlagen, die meisten Runden |
| Sie geben frei | Plan mit vier veralteten Zahlen, eine davon streichen Sie |
| Korrigieren | nur die freigegebenen Zahlen ersetzen, je ein Paar aus Lesen und Schreiben |
| Quellen ergänzen | Beleg zu jeder Zahl, am Ende ein Quellenverzeichnis |
| Kontrolle | Links testen, gegenlesen |
| Sie prüfen | Bericht lesen, was geändert wurde und ob es stimmt |

> [!warning] Wann geprüft wird, legt der Auftrag fest
> Vorher den Plan, am Ende den Bericht, oder beides. Je früher der Eingriff, desto weniger muss hinterher zurückgenommen werden. Coding Agents kennen dafür eigene Modi, einen zum Planen und einen zum Bauen.

## Aufbau eines KI-Agenten

Ein KI-Agent besteht aus zwei Teilen, dem Modell und dem Harness.

```mermaid
flowchart LR
    subgraph H[Harness, alles um das Modell herum]
        W[Werkzeuge<br/>Dateien lesen und schreiben<br/>Programme starten<br/>im Web suchen]
        S[Steuerung]
        S --- L[Schleife]
        S --- A[Anweisungen<br/>Rolle und Aufgabe]
        S --- V[Verlauf<br/>Auftrag, Antworten, Ergebnisse]
        S --- P[Leitplanken<br/>was erlaubt ist]
    end
    M[Modell<br/>denkt, plant, entscheidet] --- H
```

Das englische Wort Harness bedeutet Geschirr, wie beim Pferd. Das Pferd hat die Kraft, das Geschirr macht sie nutzbar. Die Werkzeuge sind Hände und Augen. Welche Werkzeuge ein Agent hat, legt fest, wer das Harness baut. Die Steuerung leistet das Harness selbst.

| Baustein | Aufgabe |
| --- | --- |
| Schleife | zählt die Runden, ruft das Modell immer wieder auf, bis die Aufgabe fertig ist |
| Anweisungen | Rolle und Aufgabe, bei Coding Agents unter anderem die AGENTS.md |
| Verlauf | Auftrag, Antworten und Werkzeugergebnisse, bei Bedarf zusammengefasst, am Sitzungsende weg |
| Leitplanken | was der Agent ohne Nachfrage darf und was nicht |

> [!tip] Merksatz
> Ein mittelmäßiges Modell mit gutem Harness schlägt oft ein besseres Modell mit schlechtem Harness. Das Modell ist wichtig, erst das Harness macht daraus einen Agenten, der etwas erledigt.

## Warum Agenten gerade so gefragt sind

- Von Assistenz zu Autonomie. KI hilft nicht mehr nur beim Schreiben, sondern erledigt ganze Abläufe vom Auftrag bis zum Ergebnis.
- Selbstkorrektur. Agenten prüfen ihre Ergebnisse und bessern nach, vorausgesetzt sie haben einen Maßstab, etwa Tests.
- Skalierbarkeit. Ein Unternehmen kann viele Agenten gleichzeitig arbeiten lassen, rund um die Uhr.

## Prüfungsrelevant

- Ein LLM sagt das nächste Token vorher. Es rechnet nicht, es schätzt Wahrscheinlichkeiten.
- Ein Chatbot antwortet, ein Agent handelt. Der Unterschied ist das Harness, nicht das Wissen.
- Der Agent-Kreislauf besteht aus Verstehen, Planen, Handeln, Prüfen, mit Rücksprung bei ungenügendem Ergebnis.
- Das Modell kann nichts anfassen. Es äußert einen Tool Call, das Harness prüft die Leitplanken und führt aus.
- Das Modell hat kein Gedächtnis. Bei jeder Runde gehen Anweisungen, Werkzeuge und der ganze Verlauf erneut mit.
- Ein prüfbares Kriterium im Auftrag entscheidet, wann der Agent fertig ist.

## Quelle

- Foliensatz: `01_vorlesungen/v90-ki-agenten/v90-ki-agenten.pdf`, S. 5–53
- Foliennotizen: `01_vorlesungen/v90-ki-agenten/notizen.html`, Folien 5 bis 17
- Kursseite: <https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v90-ki-agenten/>
