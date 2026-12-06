---
title: "Agenten live erleben"
chapter: "v90 · 02 Agenten live erleben"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v90-ki-agenten/ · PDF S. 54–78"
tags: [vorlesung/v90, thema/demo, thema/halluzination]
updated: 2026-12-06
---

# Agenten live erleben

> [!note] Worum es geht
> Drei Demos zeigen mehrere Agenten bei einer gemeinsamen Aufgabe. Die Aufgabe ist bewusst einfach, damit man auf das Zusammenspiel schaut und nicht auf das Ergebnis. Jede Demo endet mit derselben Frage, wie gut die KI eigentlich war.

## Woher die Demos stammen

Die Demos stammen aus der Schnuppervorlesung „Vom Chatbot zum KI-Agenten“, die sich an Schülerinnen und Schüler richtet. Die Folien stehen auf GitHub Pages unter carstenlucke.github.io/schnupper, der Quellcode aller drei Demos im Repository github.com/carstenlucke/schnupper. Alle Demos laufen auf dem eigenen Rechner, die README des Repositorys beschreibt den Start.

| Demo | Worum es geht | Verzeichnis |
| --- | --- | --- |
| Ship It! | fünf Agenten bringen ein Produkt auf den Markt, bis zur fertigen Website | `ship-it/` |
| The Counting Agents | fünf Agenten zählen gemeinsam, man sieht ihnen bei der Arbeit zu | `the-counting-agents/` |
| Agent Party | eine Gesprächsrunde, an jedem Platz sitzt eine KI | `agent-party/` |

## Ship It!: fünf Agenten, ein Produktlaunch

Fünf Agenten arbeiten wie Abteilungen in einem Unternehmen. Jeder hat eine eigene Rolle und liefert seinen Teil.

| Agent | Aufgabe |
| --- | --- |
| Zielgruppen-Analyst | Wer kauft das Produkt, Personas erstellen |
| Marketing-Experte | Name, Slogan, Werbetexte |
| Social-Media-Manager | Posts für Instagram, LinkedIn, TikTok |
| Controller | Preiskalkulation und Preisstrategie |
| Web-Entwickler | Produkt-Website mit HTML, CSS, JavaScript |

Der Web-Entwickler fällt aus der Reihe. Er schreibt nicht nur Texte, sondern baut etwas, das man im Browser öffnen kann.

```mermaid
flowchart LR
    P[Produktidee] --> Z[Zielgruppen-Analyst]
    P --> K[Controller]
    Z --> M[Marketing-Experte]
    M --> S[Social-Media-Manager]
    Z --> W[Web-Entwickler]
    M --> W
    K --> W
```

Zielgruppe und Kalkulation starten sofort und gleichzeitig, sie brauchen nur die Produktbeschreibung. Alle anderen warten auf Ergebnisse. Die Website kommt zuletzt, weil sie die Ergebnisse der anderen zusammensetzt.

> [!tip] Verbindung zu V02
> Wer das Projektmodell kennt, erkennt die Abhängigkeiten eines Projektplans wieder. Was nicht voneinander abhängt, kann parallel laufen.

Die Agenten sind nicht programmiert, sondern beschrieben. Jeder Agent ist eine Markdown-Datei, oben stehen Modell und Werkzeuge, darunter die Aufgabe in ganz normalem Deutsch.

> [!warning] Was bei der Bewertung auffällt
> Die Zahlen in der Kalkulation klingen plausibel, sind aber teils fragwürdig, weil die KI sie sich ausgedacht hat. Das ist eine Halluzination. Außerdem ging die Produktidee an einen Cloud-Dienst, damit stellt sich die Frage nach dem Datenschutz.

## The Counting Agents: fünf Agenten zählen gemeinsam

Zählen kann jeder Taschenrechner. Die Aufgabe ist absichtlich banal, damit man beobachtet, wer auf wen wartet, wer hinterherhinkt und wer Fehler macht.

| Agent | Aufgabe |
| --- | --- |
| Zähler | erzeugt fortlaufend Zahlen 1, 2, 3 … |
| Ungerade | sammelt die Zahlen ein, prüft jede auf ungerade |
| Gerade | sammelt die Zahlen ein, prüft jede auf gerade |
| Primzahlen | sammelt die Zahlen ein, prüft jede auf prim |
| Steuerung | pausiert, setzt fort, startet neu |

Die Agenten reden nicht direkt miteinander, sie legen Nachrichten in gemeinsamen Dateien ab.

```mermaid
flowchart LR
    Z[Zähler] -->|schreibt| D[(Zahlen-Datei)]
    ST[Steuerung] -->|schreibt| B[(Befehls-Datei)]
    D -->|lesen| U[Sammler ungerade]
    D -->|lesen| G[Sammler gerade]
    D -->|lesen| PR[Sammler Primzahlen]
    B -.->|schauen zuerst nach| U
    B -.->|schauen zuerst nach| G
    B -.->|schauen zuerst nach| PR
```

Jede Datei ist wie ein schwarzes Brett. Einer hängt etwas aus, die anderen lesen nach, jeder in seinem eigenen Takt. Niemand wartet auf eine Antwort, jeder merkt sich, bis wohin er gelesen hat. Die Dateien enthalten normalen Text, man kann sie mit `cat` mitlesen. Fachlich ist das ein Append-only-Event-Log, Einträge werden nur angehängt, nie geändert.

Was ein Agent kann, bestimmt sein Werkzeugkasten. Alle fünf nutzen dasselbe Modell, verschieden sind Aufgabe und Werkzeuge.

| Werkzeug | Wer es hat |
| --- | --- |
| `bus_publish` Zahlen veröffentlichen | nur der Zähler |
| `bus_read` Zahlen lesen | die drei Sammler |
| `control_send` Befehle schicken | nur die Steuerung |
| `control_read` Befehle lesen | die Agenten, die auf Pause und Neustart reagieren |
| `state_write` eigenen Stand merken | jeder Agent für sich |
| `bash`, `read`, `write` und andere allgemeine Werkzeuge | keiner, sie werden beim Start entzogen |

> [!warning] Prinzip der geringsten Rechte
> Ein Sammler kann nicht in den Bus schreiben, nicht weil es ihm verboten ist, sondern weil ihm das Werkzeug fehlt. Die allgemeinen Werkzeuge werden den Agenten beim Start weggenommen. Ein Verbot im Aufgabentext wäre schwächer, dann wären die Werkzeuge noch da. Ein Agent ohne Shell kann auch keinen gefährlichen Befehl ausführen.

### Was die Demo zeigt

| Beobachtung | Erklärung |
| --- | --- |
| Der Primzahl-Agent hinkt hinterher | alle haben denselben Takt von drei Sekunden, aber nur er darf pro Durchlauf eine Zahl prüfen und dabei nachdenken, Nachdenken kostet Zeit |
| Eine Kachel wird rot | ein Sammler hat eine Zahl eingesammelt, die nicht zu ihm gehört, meist hält der Primzahl-Agent eine Zahl für prim, die keine ist, etwa 51 = 3·17 oder 91 = 7·13 |
| Eine Primzahl bleibt unentdeckt | dann wird nichts rot, der Ring an der Kachel bleibt nur hohl, das Modell rechnet nicht, es schätzt |
| Rund 90 Anfragen pro Minute | ein Durchlauf besteht aus etwa fünf Anfragen, vier Agenten mit 4,5 Durchläufen pro Minute, jede Anfrage kostet Geld, Strom und Zeit |

Dass die Kachel rot wird, liegt am Dashboard. Es rechnet selbst nach. Das ist eine automatische Prüfung, dieselbe Rolle, die bei Coding Agents automatisierte Tests übernehmen.

> [!tip] Braucht man dafür überhaupt eine KI?
> Nein. Aufgaben mit genau einer richtigen Antwort erledigt ein normales Programm fehlerfrei und kostenlos. Spannend wird derselbe Aufbau, wenn statt Zahlen E-Mails ankommen und die Agenten sie nach Beschwerde, Bestellung und Frage sortieren. KI lohnt sich, wo Sprache, Urteil und Unschärfe ins Spiel kommen.

## Agent Party: wenn KI-Agenten miteinander reden

Hier redet nicht der Mensch mit der KI, sondern die KIs reden miteinander. Jeder Agent ist ein Sprachmodell mit einer eigenen Rolle, alle bekommen dasselbe Thema und sprechen reihum.

| Rolle | Haltung |
| --- | --- |
| Skeptische Ökonomin | „Klingt gut. Und was kostet das?“ |
| Technik-Optimist | „Stellen Sie sich vor, was damit alles möglich wird!“ |
| Ethikerin | „Wer profitiert und wer zahlt?“ |
| Praktiker | „Schön. Und wer macht das am Montag?“ |
| Advocatus Diaboli | widerspricht grundsätzlich |

Acht Profile sind mitgeliefert, fünf bilden eine Diskussionsrunde, drei spielen ein Vorstellungsgespräch. Ein Zwischenruf ist technisch nur eine Zeile mehr im Verlauf, die beim nächsten Beitrag mitgeschickt wird.

Ein Profil ist eine einzige Textdatei. Der Kopf legt die Technik fest, darunter steht die Rolle.

```yaml
model: gpt-6.1-terra
thinking: low
farbe: hellblau
```

Der Text der Rolle wird wörtlich zum Systemprompt. Wer die Beschreibung ändert, sieht das Verhalten sofort kippen. Dasselbe Prinzip steckt hinter AGENTS.md bei Coding Agents.

> [!example] Vorstellungsgespräch proben
> An drei Plätzen sitzt eine KI: Personalreferentin, Teamleiter IT und Bewerberin. Die Stelle ist erfunden, aber realistisch. Ersetzt man im Profil der Bewerberin „sagst du das ehrlich“ durch „Du übertreibst gern, um gut dazustehen“, bohrt der Teamleiter nach.

### Wie echt war die Diskussion?

Die KI klingt souverän, ganz egal ob das Argument trägt. Wie überzeugend ein Beitrag wirkt, sagt wenig darüber, ob er stimmt. Gleiche Frage, gleiche Besetzung, ein Satz im Profil anders, und die Runde kommt woanders an. Die Meinung bestimmt, wer die Rolle schreibt.

> [!warning] Waren das überhaupt Agenten?
> Eher nicht. Die Profile haben bewusst keine Werkzeuge, sie können nur reden, nicht handeln. Es waren Chatbots mit einer Rolle. Ein Agent würde Quellen nachschlagen oder ein Protokoll schreiben.

## KI gegen KI

Die Zusatzfolie liegt außerhalb des Verlaufs. Bei echten Bewerbungen passiert gerade etwas Ähnliches. KI schreibt die Bewerbung, Hunderte polierte Lebensläufe klingen ähnlich, Arbeitgeber lassen KI aussortieren, was KI geschrieben hat. Zum Üben ja, als Ersatz nein. Die KI darf Fragen stellen, antworten muss man im echten Gespräch selbst. Auch ein Kommentar hat eine Rolle, genau wie die Profile der Demo.

## Was die Demos zeigen

| LLM | Chatbot | KI-Agent |
| --- | --- | --- |
| Das Modell sagt Wörter vorher | Modell und Chatfenster, antwortet | Modell und Harness, handelt |
| Der Auftrag ist Text | Rolle und Aufgabe in normalem Deutsch, kein Code | mehrere Agenten teilen sich eine Aufgabe |
| | | fleißig, nicht fehlerfrei |

Zu den Fehlern kommen zwei weitere Haken. Kosten, weil Agenten viele Tokens verbrauchen. Und Datenschutz, weil alles, was an einen KI-Dienst geht, das Haus verlässt. Agent Party kann alternativ mit einem lokalen Modell in LM Studio laufen.

## Prüfungsrelevant

- Mehrere Agenten koordinieren sich über gemeinsame Dateien, nicht über direkte Aufrufe.
- Der Werkzeugkasten bestimmt, was ein Agent kann. Fehlende Werkzeuge wirken stärker als Verbote im Text, das ist least privilege.
- Halluzination heißt, das Ergebnis klingt sicher und ist falsch, etwa die rote Kachel oder die erfundene Kalkulation.
- Ein Dashboard oder Tests, die nachrechnen, sind Qualitätskontrolle. Das Modell prüft sich nicht zuverlässig selbst.
- Ein Agent ist eine Textdatei mit Rolle und Technik, der Rollentext wird zum Systemprompt.
- Ohne Werkzeuge ist ein Agent nur ein Chatbot mit Rolle.

## Quelle

- Foliensatz: `01_vorlesungen/v90-ki-agenten/v90-ki-agenten.pdf`, S. 54–78
- Foliennotizen: `01_vorlesungen/v90-ki-agenten/notizen.html`, Folien 19 bis 42
- Kursseite: <https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v90-ki-agenten/>
