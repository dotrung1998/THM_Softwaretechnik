---
title: "V90 · Überblick: KI-Agenten und Coding Agents"
chapter: "v90"
kind: index
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v90-ki-agenten/ · PDF S. 2–4"
tags: [index, vorlesung/v90]
updated: 2026-12-06
---

# V90 · Überblick: KI-Agenten und Coding Agents

> [!note] Worum es geht
> Der Foliensatz ist ein Exkurs innerhalb der Softwaretechnik. Er führt vom Sprachmodell über den Chatbot zum KI-Agenten und schließlich zum Coding Agent, der im Repository Dateien liest, schreibt und Befehle ausführt.

## Vorab: ein Exkurs

Die Folie „Ein Exkurs“ sagt ausdrücklich, was dieser Teil nicht ist. Jedes der angesprochenen Themenfelder hätte den Umfang einer eigenen Vorlesung. Weil wir in der Softwaretechnik sind, werden sie nur grob eingeführt. Der Exkurs klärt damit auch, was hinter Werkzeugen wie opencode steckt, mit denen seit Ü04 gearbeitet wird.

Der Mittelteil zeigt Agenten live. Welche der drei Demos gezeigt wird, entscheidet sich in der Vorlesung. Im Foliensatz stehen alle drei.

## Agenda

| Abschnitt | Notiz | Folien |
| --- | --- | --- |
| 01 Vom Chatbot zum KI-Agenten | [[v90-01-vom-chatbot-zum-ki-agenten\|Vom Chatbot zum KI-Agenten]] | S. 6–53 |
| 02 Agenten live erleben | [[v90-02-agenten-live-erleben\|Agenten live erleben]] | S. 54–78 |
| 03 Coding Agents | [[v90-03-coding-agents\|Coding Agents]] | S. 79–110 |
| 04 Agentic Coding | [[v90-04-agentic-coding\|Agentic Coding]] | S. 111–127 |

## Der rote Faden

```mermaid
flowchart LR
    A[LLM<br/>sagt Wörter vorher] --> B[Chatbot<br/>Modell und Chatfenster]
    B --> C[KI-Agent<br/>Modell und Harness]
    C --> D[Coding Agent<br/>Harness im Repository]
    D --> E[Agentic Coding<br/>Auftrag, Plan, Diff]
```

Jede Stufe behält das Modell und baut mehr darum herum. Der Chatbot bekommt ein Fenster, der Agent ein Harness mit Werkzeugen und Schleife, der Coding Agent zusätzlich Zugriff auf ein Repository und ein Terminal.

## Bezug zu den Übungen

| Übung | Titel | Bezug |
| --- | --- | --- |
| [[ue04-00-ueberblick\|Übung 4 — Coding Agent einrichten]] | opencode im eigenen Repository | Der Exkurs erklärt, was opencode technisch ist, und greift die Frage aus Ü04 auf |
| [[ue05-00-ueberblick\|Übung 5 — Skills und Werkzeuge]] | Skills und Werkzeuge für Agenten | Setzt AGENTS.md, Werkzeuge und Leitplanken aus Abschnitt 03 voraus |

## Weiter im Vault

- [[START-HERE|Startseite]]
- [[glossar|Glossar]] für LLM, Harness, Tool Call, MCP und Cognitive Debt
- [[pruefungsvorbereitung|Prüfungsvorbereitung]]

## Quelle

- Foliensatz: `01_vorlesungen/v90-ki-agenten/v90-ki-agenten.pdf`, S. 2–4 (Vorab, Agenda, Darstellungskonventionen), Inhalt S. 5–127
- Foliennotizen: `01_vorlesungen/v90-ki-agenten/notizen.html`
- Kursseite: <https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v90-ki-agenten/>
