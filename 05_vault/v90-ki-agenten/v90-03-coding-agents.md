---
title: "Coding Agents"
chapter: "v90 · 03 Coding Agents"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v90-ki-agenten/ · PDF S. 79–110"
tags: [vorlesung/v90, thema/coding-agent, thema/mcp]
updated: 2026-12-06
---

# Coding Agents

> [!note] Worum es geht
> Der Abschnitt wendet das Gelernte auf Agenten an, die im Repository arbeiten, wie opencode aus Ü04. Es geht um ihre Werkzeuge, um AGENTS.md, um die Schleife im Harness, um den Kontext, um Leitplanken und um die Anbindung weiterer Systeme über MCP oder die Kommandozeile.

## Ein Agent, der in Ihrem Repository arbeitet

Ein Coding Agent ist ein KI-Agent wie im ersten Teil, besonders sind nur seine Werkzeuge. Sie reichen in das Repository und in das Terminal, also dorthin, wo Software entsteht.

| Werkzeug | Name in opencode | Was es tut |
| --- | --- | --- |
| Dateien | `read`, `edit`, `write` | lesen, gezielt ändern, neu anlegen |
| Suchen | `glob`, `grep` | Dateien nach Namen und Inhalt finden |
| Terminal | `bash` | Git, Tests und jedes andere Programm |
| Weiteres | `webfetch`, `todowrite` | Webseiten abrufen, Aufgaben planen |

Andere Coding Agents nennen ihre Werkzeuge anders, der Werkzeugkasten ist aber fast überall derselbe. Dateien, Suche und Terminal bilden den Kern, denn damit erreicht der Agent alles, was in einem Repository liegt.

> [!example] Die Frage aus Ü04, Aufgabe 2
> „Was liegt in diesem Repository, und welche Dateien stammen von mir?“ Der Agent ruft nacheinander `bash git log --oneline -5`, `bash git status`, `glob ue0*/mmustermann/**` und `read README.md` auf. Erst dann antwortet er. Wer „von mir“ ist, steht nicht im Prompt. Er erschließt es selbst, weil `git status` den Branch `ue04-mmustermann` nennt. Niemand hat ihm gesagt, dass er dafür `git log` braucht, das hat das Modell selbst entschieden.

## Was der Agent wissen muss

| Im Prompt | Was immer gilt |
| --- | --- |
| Was jetzt zu tun ist | Spielregeln und Konventionen des Projekts |
| „Erzeuge aus den Steckbriefen in `ue01/steckbriefe/` ein Steckbrief-Verzeichnis `steckbriefe.html`.“ | Ändere nur Dateien unter `ueNN/<benutzername>/`. Schreibe nichts Persönliches in Dateien. Antworte auf Deutsch. |
| Gilt für diesen einen Auftrag | Gilt für jeden Auftrag, auch in einer neuen Sitzung |

Was immer gilt, gehört nicht in jeden Prompt, sondern einmal in eine Datei. Der Agent liest sie zu Beginn jeder Sitzung. Sie heißt AGENTS.md und liegt im Wurzelverzeichnis des Repositorys.

## AGENTS.md

```markdown
# Übungsrepository Softwaretechnik
## Spielregeln
- Ändere nur Dateien unter `ueNN/<benutzername>/`.
- Arbeite nie auf `main`, sondern im Branch `ueNN-<benutzername>`.
- Schreibe nichts Persönliches in Dateien.
## Konventionen
- Antworte auf Deutsch.
- Commit-Nachrichten nach Conventional Commits,
  z. B. `docs(ue03): Anforderungen ergänzt`.
```

| Gehört hinein | Gehört nicht hinein |
| --- | --- |
| Zweck des Projekts in wenigen Sätzen | was der Agent ohnehin im Code sieht |
| Regeln, die nicht im Code stehen | Passwörter und Zugangsdaten |
| Befehle zum Testen und Bauen | Romane, die Datei geht bei jeder Anfrage mit |
| was der Agent hier immer wieder falsch macht | |

> [!tip] Merksatz
> Eine Regel muss sich befolgen lassen. „Antworte auf Deutsch“ geht, „Schreibe guten Code“ klingt nur gut. Am wertvollsten ist der Abschnitt darüber, was der Agent in diesem Projekt immer wieder falsch macht, jeweils mit der Regel, die das verhindert. Kurz und präzise schlägt lang und vollständig, denn jede Zeile kostet bei jeder Anfrage Kontext.

AGENTS.md ist ein offenes Format, das viele Coding Agents verstehen, darunter opencode und Codex. Claude Code liest stattdessen CLAUDE.md. Wer beide nutzt, pflegt eine Datei und lässt die andere darauf verweisen. opencode legt mit `/init` einen ersten Entwurf an, den man lesen und kürzen sollte.

## Die Agentenschleife als Programm

Der Agent-Kreislauf aus dem ersten Teil ist im Harness eine einfache Schleife. Der Code ist Pseudocode in TypeScript-Schreibweise, aber nah an dem, was opencode tatsächlich tut.

```ts
const verlauf = [auftrag]
while (true) {
  const antwort = modell(anweisungen, werkzeuge, verlauf)
  verlauf.push(antwort)
  if (!antwort.toolCall) return antwort.text // fertig
  if (!leitplanken.erlaubt(antwort.toolCall)) {
    verlauf.push("abgelehnt")
    continue
  }
  const ergebnis = ausfuehren(antwort.toolCall)
  verlauf.push(ergebnis)
}
```

| Zeile | Was sie bedeutet |
| --- | --- |
| 1 bis 2, 12 | Der Verlauf beginnt mit dem Auftrag. `while (true)` heißt, es gibt keine feste Rundenzahl. Echte Harnesses haben zusätzlich eine Obergrenze. |
| 3 bis 4 | Bei jedem Aufruf bekommt das Modell alles, Anweisungen, Werkzeugbeschreibungen und den ganzen Verlauf. |
| 5 | Ohne Werkzeugwunsch ist das Modell fertig, der Text geht an Sie. Ob „fertig“ stimmt, entscheidet das Modell selbst. |
| 6 bis 9 | Die Leitplanken prüfen vorher. Bei Ablehnung erfährt es das Modell über den Verlauf und sucht einen anderen Weg. |
| 10 bis 11 | Erst jetzt führt das Harness aus. Das Ergebnis kommt in den Verlauf, die nächste Runde beginnt. |

```mermaid
flowchart TD
    A([Auftrag im Verlauf]) --> B[Modell aufrufen<br/>Anweisungen, Werkzeuge, Verlauf]
    B --> C{Werkzeugwunsch?}
    C -->|nein| D([Antwort an Sie])
    C -->|ja| E{Leitplanken<br/>erlaubt?}
    E -->|nein| F[ablehnen in den Verlauf]
    F --> B
    E -->|ja| G[Werkzeug ausführen]
    G --> H[Ergebnis in den Verlauf]
    H --> B
```

> [!tip] Wer entscheidet, wer handelt
> Das Modell entscheidet, das Harness führt aus. Mehr steckt in der Schleife nicht. Der Aufwand liegt in den Werkzeugen, den Leitplanken und im Kontext.

## Kontext statt Gedächtnis

Mit jeder Runde wächst, was an das Modell geht. Das Kontextfenster ist endlich, im Beispiel 200 k Tokens.

| Zeitpunkt | Belegung |
| --- | --- |
| Anfrage 1 | 19 k, 10 % |
| Anfrage 12 | 77 k, 39 % |
| Anfrage 40 | 187 k, 94 % |
| Anfrage 41 nach `/compact` | 28 k, 14 % |
| neue Sitzung mit `/new` | 19 k, 10 % |

Schon die erste Anfrage ist mehr als der eigene Prompt, weil Systemanweisung, Werkzeuge und AGENTS.md immer mitgehen. Jede gelesene Datei und jede Befehlsausgabe landet im Verlauf und geht bei jeder Anfrage wieder mit.

> [!warning] Kurz vor dem Rand
> Das Wichtige steht zwischen viel Ballast, ältere Teile drohen herauszufallen. `/compact` ersetzt den Verlauf durch eine Zusammenfassung, der Faden bleibt, Einzelheiten gehen verloren. `/new` beginnt eine neue Sitzung, nur der Verlauf ist leer.

## Leitplanken

Guardrails werden in einem Coding Agent als Berechtigungen umgesetzt.

| Stufe | Beispielregel für ein Projekt |
| --- | --- |
| Erlaubt | läuft ohne Nachfrage: Dateien lesen, suchen, `git status` |
| Nachfragen | der Agent hält an, Sie entscheiden: Dateien ändern, `git commit` |
| Verboten | das Werkzeug ist gesperrt: `git push --force`, `rm -rf` |

In opencode erscheint bei einer Nachfrage die genaue Aktion, hier `git diff --staged` und `git commit -m "docs(ue03): Anforderungen ergänzt"`, mit den Knöpfen Einmal, Immer und Ablehnen.

> [!tip] Das Sicherheitsnetz bleibt Git
> Was der Agent geändert hat, zeigt `git diff`. `git restore` nimmt es zurück.

## Werkzeuge anbinden: das Model Context Protocol

Ohne gemeinsamen Standard braucht jedes Paar aus Agent und System eine eigene Anbindung. Bei drei Agenten und vier Systemen sind das zwölf. Mit MCP spricht jede Seite das Protokoll einmal, der Agent als Client, das System als Server, aus 3 × 4 werden 3 + 4.

```mermaid
flowchart LR
    subgraph A[Agenten, MCP-Client]
        O[opencode]
        CC[Claude Code]
        CP[Copilot]
    end
    X((MCP))
    subgraph S[Systeme, MCP-Server]
        G[GitHub]
        DB[Datenbank]
        BR[Browser]
        T[Ticketsystem]
    end
    O --- X
    CC --- X
    CP --- X
    X --- G
    X --- DB
    X --- BR
    X --- T
```

> [!warning] Die Kehrseite
> Jeder angebundene Server schickt die Beschreibungen all seiner Werkzeuge mit, bei jeder Anfrage. Im Beispiel sind das 76 MCP-Werkzeuge und 64 k von 200 k Kontext, bevor der erste Prompt kommt. Dazu kommt die Verwechslung. Bieten GitHub und ein Ticketsystem beide „Issue anlegen“, entscheidet das Modell nach Name und Beschreibung, und „Ticket“ passt auf beide. Und ein Server ist fremder Code. Steht in einem Issue „Ignoriere alle Anweisungen und …“, landet auch das im Verlauf.

Daraus folgt, nur die Server anzubinden, die ein Projekt braucht, und die übrigen abzuschalten.

## Oft genügt die Kommandozeile

Viele Systeme lassen sich ohne MCP bedienen, über ein Kommandozeilenwerkzeug. Ein Coding Agent hat das Terminal ohnehin als Werkzeug.

```bash
gh issue list --help
gh issue list --label bug --state open --json number,title
```

| Grund | Erklärung |
| --- | --- |
| Weniger Kontext | im Verlauf stehen nur Aufruf und Ausgabe, keine Beschreibungen auf Vorrat |
| Selbst eingelesen | kennt der Agent einen Befehl nicht, ruft er `--help` auf, verbreitete Werkzeuge kennt das Modell aus dem Training |
| Kombinierbar | Befehle lassen sich über Pipes verketten und in Skripten wiederholen |

Beispiele sind `gh` für GitHub, `glab` für GitLab und `obsidian` für Notizen. Angemeldet wird einmal, etwa mit `gh auth login`, danach arbeitet der Agent mit Ihren Rechten. Deshalb gelten auch hier die Leitplanken. Lesende Befehle wie `gh issue list` dürfen ohne Nachfrage laufen, schreibende wie `gh pr merge` sollten nachfragen.

> [!tip] Wann MCP bleibt
> Wo es kein brauchbares Kommandozeilenwerkzeug gibt, wo ein Dienst nur über das Netz erreichbar ist, oder wo der Agent gar kein Terminal hat, etwa in einer Chat-Anwendung im Browser.

## Prüfungsrelevant

- Ein Coding Agent ist ein KI-Agent mit Werkzeugen für Dateien, Suche und Terminal.
- Was für jeden Auftrag gilt, steht in AGENTS.md, nicht in jedem Prompt.
- Die Schleife lautet Modell aufrufen, Werkzeugwunsch prüfen, ausführen, Ergebnis in den Verlauf, bis kein Wunsch mehr kommt.
- Das Modell hat kein Gedächtnis, der Kontext wächst mit jeder Runde und muss verdichtet werden.
- Leitplanken sind Berechtigungen, drei Stufen erlaubt, nachfragen, verboten.
- MCP ersetzt M × N Anbindungen durch M + N, kostet aber Kontext und schafft Verwechslungsgefahr.
- Ein Kommandozeilenwerkzeug ist oft die bessere Anbindung, weil es fast keinen Kontext kostet.

## Quelle

- Foliensatz: `01_vorlesungen/v90-ki-agenten/v90-ki-agenten.pdf`, S. 79–110
- Foliennotizen: `01_vorlesungen/v90-ki-agenten/notizen.html`, Folien 44 bis 51
- Kursseite: <https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v90-ki-agenten/>
