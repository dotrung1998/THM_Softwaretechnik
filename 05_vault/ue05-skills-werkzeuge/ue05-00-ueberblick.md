---
title: "Übung 5 — Überblick: Skills und Werkzeuge für Agenten"
chapter: "ue05"
kind: index
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ue05-skills-werkzeuge/ · 02_uebungen/ue05-skills-werkzeuge/seite.html"
tags: [index, uebung/ue05, thema/skills]
updated: 2026-12-06
---

# Übung 5 — Überblick: Skills und Werkzeuge für Agenten

> [!note] Worum es geht
> Ein Agent ist mehr als sein Sprachmodell. Zum Modell kommt der Harness mit Werkzeugen, Anweisungen, Verlauf und Leitplanken. Was ein Agent weiß und kann, lässt sich deshalb von außen erweitern, ohne das Modell zu wechseln. Die Übung geht zwei Wege: einen Skill schreiben und einem Agenten ein Werkzeug geben.

## Die zwei Wege

| Weg | Was hinzukommt | Was der Agent danach kann | Aufgabe |
| --- | --- | --- | --- |
| Skill | Text, also Wissen und Vorgehen für eine Art von Aufgabe | Er kennt Werte und Regeln, etwa das Corporate Design der THM | 1 und 2 |
| Werkzeug | Code, den der Agent aufruft | Er kann etwas, etwa rechnen | 3 |

Skills kamen in der Vorlesung nicht vor. Was man dafür braucht, steht im Abschnitt „Skills in Kürze“ im Blatt, er gehört zur Übung. Der Exkurs in [[v90-00-ueberblick|V90 — KI-Agenten]] liefert den Rahmen: Modell, Harness, Werkzeuge, Kontext.

## Ablauf des Blatts

| Teil | Inhalt | Wie | Zeit |
| --- | --- | --- | --- |
| Aufgabe 0 | Auf den neuen Stand kommen, Branch anlegen | Rechner und Browser | 5 min |
| Skills in Kürze | Was ein Skill ist, wie er aufgebaut ist, wo er liegt | lesen | 10 min |
| Aufgabe 1 | Einen Skill für das Corporate Design der THM schreiben, einrichten und erproben | Rechner | 30 min |
| Aufgabe 2 | Das Steckbrief-Verzeichnis aus der Vorlesung nachbauen, mit dem Skill | Rechner | 20 min |
| Aufgabe 3 | Einen Agenten für opencode schreiben, ihm ein Werkzeug geben, ein eigenes entwerfen | Rechner | 30 min |
| Zu Hause vertiefen | Den Skill ausbauen, die Demo aus der Vorlesung ansehen | zu Hause | — |

## Keine Einreichung

> [!warning] Kein Pull Request, kein Bonuspunkt für das Blatt
> Zu dieser Übung wird nichts eingereicht. Die Fragen zum Blatt folgen in der nächsten Vorlesung, dort lassen sich Bonuspunkte sammeln. Die Fragen können alle Aufgaben betreffen, also die Skills ebenso wie den eigenen Agenten und seine Werkzeuge. Vorbereitet ist, wer das Blatt bearbeitet hat und die Kontrollfragen aller Aufgaben beantworten kann.

Trotzdem arbeitet man im eigenen Klon des Übungsrepositorys, auf dem Branch `ue05-<benutzername>` im Verzeichnis `ue05/<benutzername>/`. Die Commits bleiben lokal, der Branch wird nicht übertragen.

## Was im Verzeichnis entsteht

| Datei | Aufgabe |
| --- | --- |
| `thm-cd/SKILL.md` | 1 — der Skill für das Corporate Design der THM |
| `farbprobe.html` | 1 — die Seite, an der der Skill erprobt wird |
| `steckbriefe.html` | 2 — das Steckbrief-Verzeichnis im Corporate Design |
| `.opencode/agents/primzahl.md` | 3 — der eigene Agent für opencode |

## Notizen dieser Übung

| Notiz | Inhalt |
| --- | --- |
| [[ue05-01-aufgaben\|Aufgaben]] | Die Aufgaben 0 bis 3 im Wortlaut, mit den Befehlen, dem SKILL.md-Beispiel und dem Kopf der Agentendatei |
| [[ue05-02-loesungsskizze\|Lösungsskizze]] | Eine eigene Ausarbeitung: minimaler Skill, Agentendatei, Ablaufbilder, Checkliste |

## Weiter im Vault

- [[v90-00-ueberblick|V90 — KI-Agenten und Coding Agents]] für Kontext, Werkzeuge, AGENTS.md und MCP
- [[ue04-00-ueberblick|Übung 4 — Coding Agent einrichten]] für die Einrichtung von opencode
- [[START-HERE|Startseite]], [[glossar|Glossar]], [[pruefungsvorbereitung|Prüfungsvorbereitung]]

## Quelle

- Übungsblatt: `02_uebungen/ue05-skills-werkzeuge/seite.html`
- Handout: `03_repo_material/thm_wk-1208_softwaretechnik-uebungen/ue05/README.md`
- Kursseite: <https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ue05-skills-werkzeuge/>
