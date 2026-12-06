---
title: "Übung 4 · Überblick — Einen Coding Agent einrichten"
chapter: "ue04"
kind: index
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ue04-coding-agent/ · 02_uebungen/ue04-coding-agent/seite.html"
tags: [index, uebung/ue04]
updated: 2026-12-06
---

# Übung 4 · Überblick — Einen Coding Agent einrichten

> [!note] Worum es geht
> Ein Coding Agent ist ein Programm, welches ein Sprachmodell nicht nur antworten, sondern auch handeln lässt. Er liest Dateien, führt Befehle aus und ändert Dateien im Projekt. Diese Übung richtet ihn ein und setzt ihn einmal im eigenen lokalen Repository ein. Damit beginnt Übung 5 nicht mit der Installation.

## Die Übung in einem Blick

| Teil | Inhalt | Wie | Zeit |
| --- | --- | --- | --- |
| Aufgabe 0 | Modellzugang wählen, opencode installieren und anmelden | Rechner | 30 min |
| Aufgabe 1 | Auf den neuen Stand kommen, Branch und Verzeichnis anlegen | Rechner und Browser | 5 min |
| Aufgabe 2 | Den Agenten im eigenen Repository fragen, was dort liegt, und die Sitzung exportieren | Rechner | 20 min |
| Aufgabe 3 | Transkript durchsehen, Ergebnis einreichen | Rechner und Browser | 15 min |
| Wenn es nicht läuft | Häufige Fehler und der Ausweg über WSL | nach Bedarf | — |

Die Übung beginnt in der Sitzung. Was dort nicht fertig wird, wird zu Hause bis zur Frist im Moodle-Kurs bearbeitet. Alle Aufgaben werden allein bearbeitet.

## Was einzureichen ist

Einzureichen ist ein Verzeichnis `ue04/<benutzername>/` mit zwei Dateien, als Pull Request vom Branch `ue04-<benutzername>`.

| Datei | Aufgabe | Woher |
| --- | --- | --- |
| `einrichtung.md` | 1 und 2 — Aufbau, geprüfte Antwort, gegebenenfalls Fehlerbeleg | aus `_vorlage/` |
| `sitzung.md` | 2 — Export der Sitzung mit dem Agenten | entsteht in opencode über `/export` |

Läuft der Agent nicht, entfällt `sitzung.md`. Dann wird nur `einrichtung.md` eingereicht, mit Beleg, woran es scheitert.

> [!warning] Bonuspunkt
> Für die Übung gibt es 1 Bonuspunkt, also 1 Prozentpunkt auf das Klausurergebnis. Diesen erhält nur, wer bis zur Frist im Moodle-Kurs selbst einen Pull Request mit Inhalten gestellt hat. Läuft opencode nicht, wird trotzdem eingereicht, mit Beschreibung des Scheiterns.

## Werkzeug und Modell sind getrennt

opencode ist das Werkzeug, das Sprachmodell kommt von einem Anbieter. Das Blatt beschreibt opencode, schreibt es aber nicht vor. Wer schon mit einem anderen Agenten arbeitet, darf bei ihm bleiben, sofern er im Klon des Übungsrepositorys arbeitet. In `einrichtung.md` steht dann unter „Werkzeug“ der eigene Agent. Mit einem Claude-Abo bleibt es bei Claude Code, denn Anthropic untersagt die Nutzung des Abos in fremden Werkzeugen.

> [!warning] Was im Prompt steht, geht an den Anbieter
> Das gilt für alles, was eingetippt wird, und ebenso für alles, was der Agent liest: Dateien, Ausgaben von Befehlen, die Historie des Repositorys. Passwörter, Zugangsdaten und personenbezogene Daten anderer gehören nicht hinein.

## Wo die Übung in der Vorlesung steht

Wie Sprachmodell, Werkzeuge und Kontext zusammenspielen, behandelt erst der Exkurs zu KI-Agenten. Die Übung setzt davon nichts voraus. Sie richtet das Werkzeug ein und sieht ihm einmal bei der Arbeit zu. Die Begriffe der Vorlesung helfen anschließend, das Gesehene einzuordnen.

## Notizen dieser Übung

| Notiz | Inhalt |
| --- | --- |
| [[ue04-01-aufgaben\|Aufgaben]] | Die Aufgaben 0 bis 3 im Wortlaut, mit Befehlen und Formalien |
| [[ue04-02-loesungsskizze\|Lösungsskizze]] | Eigene Ausarbeitung: Aufbau der beiden Dateien und die Sitzung als Beleg |

## Verbindungen

- Vorlesung: [[v90-00-ueberblick|V90 · KI-Agenten und Coding Agents]], insbesondere [[v90-03-coding-agents|Coding Agents]].
- Modellierung im Hintergrund: [[v04-00-ueberblick|V04 · Modellierung mittels UML]].
- Nächste Übung: [[ue05-00-ueberblick|Übung 5 — Skills und Werkzeuge für Agenten]].
- Begriffe: [[glossar]].
- Prüfung: [[pruefungsvorbereitung]].
- Einstieg in den Vault: [[START-HERE]].

## Quelle

- Übungsblatt: <https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ue04-coding-agent/> (`02_uebungen/ue04-coding-agent/seite.html`).
- Repository: `03_repo_material/thm_wk-1208_softwaretechnik-uebungen/ue04/_vorlage/einrichtung.md` und `AGENTS.md` an der Wurzel.
