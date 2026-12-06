---
title: "Agentic Coding"
chapter: "v90 · 04 Agentic Coding"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v90-ki-agenten/ · PDF S. 111–127"
tags: [vorlesung/v90, thema/agentic-coding, thema/cognitive-debt]
updated: 2026-12-06
---

# Agentic Coding

> [!note] Worum es geht
> Der letzte Abschnitt fragt, wie man mit einem Coding Agent arbeitet. Was Vibe Coding vom Entwickeln mit Agenten unterscheidet, wie ein brauchbarer Auftrag aussieht, wie Plan und Build zusammenspielen und wie man mit `git diff` prüft, was der Agent geändert hat. Am Ende steht, welche Schulden dabei entstehen.

## Vibe Coding

Andrej Karpathy hat den Begriff am 3. Februar 2025 in einem Beitrag auf X geprägt.

> „There's a new kind of coding I call vibe coding, where you fully give in to the vibes, embrace exponentials, and forget that the code even exists.“

Er beschreibt gleich mit, was das heißt. Er nimmt immer „Accept All“, liest die Diffs nicht mehr, kopiert Fehlermeldungen kommentarlos hinein und umgeht Fehler, die bleiben, statt sie zu beheben. Sein eigenes Urteil lautet, für Wegwerfprojekte am Wochenende sei das nicht schlecht, und es sei „not really coding“.

> [!warning] Der Begriff ist inzwischen verwässert
> Vibe Coding wird oft für jede Arbeit mit KI verwendet. Das verwischt den Unterschied, um den es hier geht, ob jemand den Code noch liest und verantwortet oder nicht.

## Vibe Coding oder Entwickeln mit Agenten

Beide Seiten können mit demselben Agenten und demselben Modell arbeiten. Verschieden ist die Haltung.

| Vibe Coding | Entwickeln mit Agenten, Agentic Coding |
| --- | --- |
| Wunsch eintippen, Ergebnis ansehen | Auftrag mit Kriterium für „fertig“ |
| Fehler, Meldung zurückkopieren | Plan prüfen, Diff lesen, testen |
| Den Code liest niemand | Sie verantworten, was Sie committen |

One-Shotting ist die Zuspitzung, eine ganze Anwendung aus einem einzigen Prompt, ohne Rückfrage und ohne Nacharbeit. Für einen Prototyp genügt das. Ob das Ergebnis tut, was es soll, hat dabei niemand geprüft.

> [!tip] Wann Vibe Coding seinen Platz hat
> Beim Prototyp, um eine Idee auszuprobieren, bei einem kleinen Werkzeug nur für einen selbst, bei einem Spiel für den Abend. Sobald andere mit der Software arbeiten, ihre Daten anvertrauen oder sie weiterentwickeln müssen, reicht das nicht. Dann zählt, was die Softwaretechnik seit Jahrzehnten verlangt, prüfbare Anforderungen, ein Entwurf, den jemand versteht, und Code, für den jemand geradesteht.

Wer Code übernimmt, den er nicht gelesen hat, übernimmt auch dessen Fehler und Sicherheitslücken, ohne sie zu kennen. Erzeugter Code ist davon nicht ausgenommen, er fällt nur weniger auf, weil er ordentlich aussieht.

## Vom Wunsch zum Auftrag

| Wunsch | Auftrag |
| --- | --- |
| „Mach mir aus den Steckbriefen ein schönes Verzeichnis.“ | Ziel, Rahmen und Prüfkriterium, siehe unten |
| Welche Angaben? Suchen wonach? Gehören Vorlage und Beispiel dazu? Der Agent muss raten. | Der Agent kann arbeiten und selbst prüfen |

| Teil des Auftrags | Inhalt aus der Folie |
| --- | --- |
| Ziel | aus `ue01/steckbriefe/` die Seite `ue01/mmustermann/steckbriefe.html` erzeugen, durchsuchbare Liste der Benutzernamen, daneben der gewählte Steckbrief mit Link aufs GitHub-Profil |
| Rahmen | nur diese eine Datei, Steckbriefe darin eingebettet, ohne Bibliotheken aus dem Netz, nichts an den Steckbriefen ändern |
| Fertig, wenn | jeder Steckbrief genau einmal in der Liste steht, ohne Vorlage und Beispiel, die Suche nach Benutzername und Studiengang filtert, die Seite ohne Fehler im Browser öffnet |

> [!tip] Warum Pfad und Benutzername ausdrücklich im Auftrag stehen
> Die AGENTS.md des Übungsrepositorys erlaubt Änderungen nur unter `ueNN/<benutzername>/` und verlangt nachzufragen, statt den Namen zu raten. Mit „in meinem Verzeichnis“ allein hält der Agent an und fragt. Das ist richtig, kostet aber eine Runde, die ein genauer Auftrag spart.

Der Auftrag ist nicht länger, weil er höflicher ist, sondern weil vorher jemand darüber nachgedacht hat, was er eigentlich will. Er ist eine kleine Spezifikation.

## Erst planen, dann bauen

Viele Coding Agents kennen Modi, einen zum Untersuchen und Vorschlagen, einen zum Umsetzen. In opencode heißen sie Plan und Build, in Claude Code gibt es den Plan Mode, in GitHub Copilot und Cursor Ask, Plan und Agent.

```mermaid
flowchart LR
    A[Auftrag] --> P[Plan-Modus<br/>nur untersuchen]
    P --> V[Vorschlag lesen<br/>und korrigieren]
    V -->|Umschalt und Tab| B[Build-Modus<br/>umsetzen]
    B --> D[git diff prüfen]
    D -->|passt nicht| V
    D -->|passt| C[Commit]
```

| | Plan | Build |
| --- | --- | --- |
| Modell, Werkzeuge, Schleife | dieselben | dieselben |
| Zusatzanweisung | „Du bist im Plan-Modus. Ändere keine Dateien.“ | keine, es gilt allein die Systemanweisung |
| Berechtigungen | Dateien ändern verboten, Befehle nachfragen | Dateien ändern und Befehle nach den Leitplanken, ohne eigene Regel meist erlaubt |
| Ergebnis | ein Vorschlag, den Sie prüfen | geänderte Dateien, die Sie prüfen |

> [!tip] Zusatzanweisung und Berechtigung sind nicht dasselbe
> Die Zusatzanweisung bittet das Modell nur. Die Berechtigungen setzt das Harness durch. Wünscht sich das Modell trotzdem eine Änderung, lehnt das Harness ab, gleich was das Modell geschrieben hat.

Technisch ist ein Modus ein eigener Agent im Harness. Deshalb lassen sich in opencode eigene Agenten anlegen, im Abschnitt `agent` der `opencode.json` oder als Markdown-Datei unter `.opencode/agent/`. GitHub Copilot kennt dasselbe als `.agent.md`-Dateien.

> [!tip] Die Faustregel
> Den Plan zu prüfen ist billiger als den Code. Ein Fehler im Vorschlag kostet einen Satz, ein Fehler im Code eine Runde Aufräumen.

## Was sich bewährt hat

1. Sauber starten, oft committen. Vor dem Auftrag meldet `git status` keine offenen Änderungen, dann zeigt `git diff` genau die Arbeit des Agenten.
2. Erst planen, dann bauen. Im Plan-Modus einen Vorschlag holen und korrigieren, dann mit Umschalt und Tab nach Build. Schrittweise bauen, erst ein klickbarer Prototyp, dann der Durchstich mit Backend.
3. Definition of Done mitgeben. Mit klaren Prüfkriterien sieht der Agent selbst, ob er fertig ist.
4. Parallel arbeiten mit Git Worktrees. Mehrere Agenten im selben Verzeichnis überschreiben sich, ein Worktree ist ein eigenes Arbeitsverzeichnis mit eigenem Branch, etwa `git worktree add ../projekt-suche -b suche`.
5. Mehrere Agenten im Blick. Ein Terminal-Multiplexer wie tmux oder Rex teilt das Fenster in Sitzungen, Umgebungen wie Herdr oder Warp zeigen mehrere Agenten nebeneinander.
6. Jede Änderung ein Pull Request. Der Diff lässt sich Zeile für Zeile prüfen, die Liste der geänderten Dateien zeigt vorher, wo die Änderung wirkt.
7. Erst ein Agent, dann Sie. Ein Coding Agent kann einen Pull Request prüfen, am besten mit einem anderen Modell als dem, das ihn geschrieben hat. Die Prüfung durch einen Agenten ersetzt die eigene nicht.

> [!warning] Die Verantwortung bleibt
> Was in Ihrem Verzeichnis eingereicht wird, gilt als Ihre Arbeit, auch wenn ein Agent es geschrieben hat.

## Cognitive Debt

Margaret-Anne Storey beschreibt in „From Technical Debt to Cognitive and Intent Debt“ (2026) ein Team, das in der achten Woche stehenblieb. Zuerst sah es nach technischen Schulden aus. Beim Nachfragen zeigte sich etwas anderes. Niemand im Team konnte erklären, warum bestimmte Entwurfsentscheidungen getroffen worden waren. Das gemeinsame Verständnis, Naurs „Theorie des Systems“, war zerfallen.

| Schuldenart | Wo sie lebt | Was sie erschwert |
| --- | --- | --- |
| Technical Debt | im Code, Abkürzungen und aufgeschobene Entscheidungen | das Ändern |
| Cognitive Debt | in den Köpfen, das gemeinsame Verständnis bröckelt | das Verstehen |
| Intent Debt | in den Artefakten, Ziele und Begründungen fehlen | zu wissen, wofür das System da ist |

> [!tip] Kurzformel aus dem Aufsatz
> Technical debt makes systems harder to change. Cognitive debt makes systems harder to understand. Intent debt makes it difficult to know what the system is actually for.

Die drei verstärken sich gegenseitig. KI verringert vielleicht die technischen Schulden und lässt die beiden anderen schneller wachsen.

### Cognitive Surrender

Wer Code selbst schreibt, baut durch die Mühe nebenbei ein mentales Modell auf. Wer erzeugten Code übernimmt, bekommt es nicht geschenkt.

| Cognitive Offloading | Cognitive Surrender |
| --- | --- |
| eine abgegrenzte Aufgabe an ein Werkzeug geben, Linter, Typprüfung | Ergebnis kaum geprüft übernehmen, „Accept All“ |
| Sie wissen, was es tut | das mentale Modell entsteht nicht |
| eine vernünftige Entscheidung | die Schulden wachsen unbemerkt |

Shaw und Nave fanden außerdem, dass Cognitive Surrender die Zuversicht steigert, auch wenn die KI falsch liegt. Das erklärt, warum die Schulden so lange unsichtbar bleiben. Der Satz „I Accept All always, I don't read the diffs anymore“ ist Cognitive Surrender als Arbeitsweise.

### Was dagegen hilft

| Gegen Cognitive Debt | Gegen Intent Debt |
| --- | --- |
| Code-Review und Pair Programming, nicht nur gegen Fehler | Spezifikation mit Akzeptanzkriterien |
| Walkthrough, Code erklären, den man nicht selbst geschrieben hat | Tests, die den Zweck festhalten, etwa im Stil von BDD |
| Retrospektive, wenn etwas bricht | Entscheidungen samt Begründung, etwa als Architecture Decision Record |
| Neu bauen lassen, ein Agent setzt ein Feature mit anderen Tests noch einmal um, um es wieder zu verstehen | Kontext für den Agenten, etwa die AGENTS.md |

> [!warning] Resist the automation of understanding
> Lässt man die KI neben dem Code auch die Dokumentation schreiben, entsteht der Anschein von Verständnis, ohne dass jemand im Team wirklich versteht. Das macht Cognitive Debt noch schwerer zu erkennen. Verständnis ist ein Ergebnis wie lauffähiger Code, dafür braucht es eingeplante Zeit.

## Prüfungsrelevant

- Vibe Coding und Agentic Coding nutzen dasselbe Werkzeug, verschieden ist die Haltung zum Prüfen und Verantworten.
- Ein brauchbarer Auftrag nennt Ziel, Rahmen und ein prüfbares Kriterium für „fertig“.
- Plan und Build sind zwei Agenten im selben Harness. Die Zusatzanweisung bittet, die Berechtigungen erzwingen.
- Ein Diff zeigt zwei Stände einer Datei, Zeilen mit Minus fallen weg, Zeilen mit Plus kommen hinzu.
- Cognitive Debt ist ein Team- und Projektmerkmal, die Erosion des gemeinsamen Verständnisses über die Zeit.
- Cognitive Offloading ist gezielte Abgabe, Cognitive Surrender ist ungeprüfte Übernahme.
- Gegen Intent Debt hilft, die Absicht festzuhalten, bevor gebaut wird.

## Quelle

- Foliensatz: `01_vorlesungen/v90-ki-agenten/v90-ki-agenten.pdf`, S. 111–127
- Foliennotizen: `01_vorlesungen/v90-ki-agenten/notizen.html`, Folien 52 bis 64
- Karpathy, 3. Februar 2025, <https://x.com/karpathy/status/1886192184808149383>
- Storey, „From Technical Debt to Cognitive and Intent Debt“, 2026
- Kursseite: <https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v90-ki-agenten/>
