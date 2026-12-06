---
title: "Übung 4 — Lösungsskizze: Einrichtung und Sitzung"
chapter: "ue04 · Lösungsskizze"
kind: uebung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ue04-coding-agent/ · 02_uebungen/ue04-coding-agent/seite.html"
tags: [uebung/ue04, thema/coding-agent, thema/loesungsskizze]
updated: 2026-12-06
---

# Übung 4 — Lösungsskizze: Einrichtung und Sitzung

> [!note] Worum es geht
> Eine Skizze der beiden Dateien, welche die Übung verlangt: `einrichtung.md` mit dem Aufbau der Installation und `sitzung.md` als Export der ersten Sitzung. Dazu die Frage, woran eine gute Antwort des Agenten zu erkennen ist.

> [!warning] Eigene Ausarbeitung, keine Musterlösung des Kurses
> Die Belegung der Tabelle unten ist ein Beispiel. Der Kurs gibt keine Lösung vor. Werkzeugversion und Modellname müssen zu dem passen, was auf dem eigenen Rechner läuft, und sind aus der Ausgabe des Terminals zu übernehmen, nicht aus dieser Notiz.

## `einrichtung.md`: der Aufbau

Die Vorlage gibt sechs Zeilen und drei Textabschnitte vor. Die Überschriften bleiben stehen, jedes `…` wird ersetzt.

| Angabe | Beispiel |
| --- | --- |
| Läuft der Agent? | ja |
| Werkzeug | opencode |
| Version | opencode v2.2.4 |
| Betriebssystem | macOS |
| Modellzugang | GitHub Copilot |
| Modell | so, wie es in der Auswahl unter `/models` heißt |

Für „Läuft der Agent?“ gibt es drei Werte. `ja` heißt, alles läuft. `teilweise` heißt, opencode startet, aber ein Schritt danach scheitert, etwa die Anmeldung oder der Export. `nein` heißt, der Agent startet nicht. Bei `teilweise` und `nein` tritt an die Stelle der geprüften Antwort der Beleg unter „Wenn es nicht läuft“.

````markdown
## Wenn es nicht läuft

**Schritt, an dem es scheitert:** Anmeldung bei GitHub Copilot

**Befehl und Ausgabe:**

```text
$ opencode auth login
… wörtliche Ausgabe aus dem Terminal
```

**Bereits versucht:** Student Developer Pack beantragt, kostenlose Modelle von Zen gewählt
````

Der Befehl wird wörtlich aus dem Terminal kopiert, samt Ausgabe. Eine Umschreibung hilft bei der Bewertung nicht, weil sich der Fehler nur an der Ausgabe erkennen lässt.

## `sitzung.md`: was der Export enthält

Der Export ist kein selbst geschriebener Text, sondern die Sitzung, wie opencode sie führt. Drei Teile gehören erkennbar hinein.

| Teil | Inhalt |
| --- | --- |
| Frage | der Prompt im Wortlaut: „Was liegt in diesem Repository, und welche Dateien stammen von mir?“ |
| Befehle | jeder Befehl, welchen der Agent selbst ausgeführt hat, etwa `git log` und `git status`, samt Ausgabe |
| Antwort | die Antwort des Agenten, in der er die gefundenen Dateien und deren Herkunft benennt |

Was nicht hineingehört, ist der Name des Kontos auf dem Rechner und alles, was nach E-Mail-Adresse aussieht. Diese Stellen werden vor dem Commit ersetzt oder gelöscht.

> [!tip] Warum der Export ausgerechnet diese Frage belegt
> Die Antwort ist am eigenen Wissen prüfbar, ohne dass die Übung Fachwissen abfragt. Der Steckbrief aus Übung 1, die Verzeichnisse aus den Übungen 2 und 3 und das neue Verzeichnis `ue04/mmustermann/` sind bekannt. Damit lässt sich beurteilen, ob der Agent gründlich gelesen, etwas Fremdes für eigenes gehalten oder etwas erfunden hat.

## Wie der Agent dabei vorgeht

Die Sitzung zeigt die Schleife, welche die Vorlesung später begrifflich fasst. Der Agent zerlegt die Frage nicht in einem Zug, er arbeitet Schritt für Schritt mit Werkzeugen.

```mermaid
flowchart TD
    F[Frage im Terminal] --> M[Modell schlägt nächsten Schritt vor]
    M --> W[Werkzeug im Repository: git log, git status, Dateien lesen]
    W --> A[Ausgabe geht zurück in den Kontext]
    A --> M
    M --> E[Antwort mit Befund]
    E --> X["/export → sitzung.md"]
```

Weil jeder Werkzeugschritt samt Ausgabe im Transkript bleibt, lässt sich hinterher nachvollziehen, worauf die Antwort beruht. Genau das macht den Export zum Beleg, und genau deshalb muss er vor der Veröffentlichung durchgesehen werden.

## „Antwort des Agenten geprüft“: was dort steht

Der Abschnitt verlangt zwei bis drei Sätze zu drei Fragen. Ob der Agent alle eigenen Dateien gefunden hat, ob er etwas Fremdes für eigenes hielt und ob er etwas erfunden hat.

Ein Beispiel für die Form, nicht für den Inhalt:

> Der Agent hat meinen Steckbrief und die Verzeichnisse aus Übung 2 und 3 gefunden und richtig zugeordnet, weil er `git log` und `git status` gelesen hat. Das neue Verzeichnis `ue04/mmustermann/` hat er als noch nicht committet erkannt. Eine Datei aus `ue03/` hat er mir zugeschrieben, obwohl sie zu einem anderen Kürzel gehört, erfunden hat er nichts.

Der Abschnitt ist die eigentliche Prüfleistung der Übung. Wer nur schreibt, es habe funktioniert, hat den Punkt verfehlt.

## Prüfungsrelevant

- `einrichtung.md` belegt die Installation, `sitzung.md` belegt die Sitzung. Beide sind getrennt zu halten.
- Ein Beleg für einen Fehlschlag ist genauso gültig wie ein Beleg für Erfolg, er braucht Schritt, Befehl und Ausgabe.
- Das Transkript enthält lokale Pfade und fremde Namen aus `git log`, deshalb wird es vor dem Commit geprüft.
- Die Sitzung zeigt die Agentenschleife: Frage, Werkzeug, Ausgabe, nächster Schritt.

## Quelle

- Übungsblatt: <https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ue04-coding-agent/> (`02_uebungen/ue04-coding-agent/seite.html`), Aufgaben 0 bis 3.
- Vorlage: `03_repo_material/thm_wk-1208_softwaretechnik-uebungen/ue04/_vorlage/einrichtung.md`.
- Vorlesung: [[v90-01-vom-chatbot-zum-ki-agenten|Vom Chatbot zum KI-Agenten]], [[v90-03-coding-agents|Coding Agents]].
