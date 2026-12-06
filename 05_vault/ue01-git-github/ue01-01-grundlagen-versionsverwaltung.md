---
title: "Übung 1 — Grundlagen der Versionsverwaltung"
chapter: "ue01 · Grundlagen"
kind: uebung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ue01-git-github/ · 02_uebungen/ue01-git-github/seite.html"
tags: [uebung/ue01, thema/versionsverwaltung, thema/git]
updated: 2026-12-06
---

# Grundlagen der Versionsverwaltung

> [!note] Worum es geht
> Der Abschnitt „Grundlagen in Kürze“ des Übungsblatts erklärt die Begriffe, die in allen Aufgaben wiederkehren: Repository, Commit, Branch und Remote. Er beschreibt außerdem den Weg, auf dem eine fremde Änderung in ein Repository kommt.

## Wozu Versionsverwaltung?

Eine Versionsverwaltung hält fest, wie ein Projekt zu jedem Zeitpunkt aussah, wer es geändert hat und warum. Daraus ergeben sich vier Dinge, die ohne sie mühsam oder unmöglich sind:

- eine lückenlose Historie,
- das Zurückgehen auf einen früheren Stand,
- die Zusammenarbeit mehrerer Personen an denselben Dateien,
- die Nachvollziehbarkeit jeder einzelnen Änderung.

## Git und GitHub

| Begriff | Was er meint |
| --- | --- |
| Git | Das Werkzeug, ein Programm zur Versionsverwaltung. Es läuft lokal auf dem Rechner und arbeitet auch ohne Netzverbindung. |
| GitHub | Eine Plattform, die Git-Repositories im Netz bereithält und um das ergänzt, was man für Zusammenarbeit braucht, vor allem den Pull Request. |

GitHub ist ein Anbieter unter mehreren. GitLab und andere arbeiten nach demselben Muster.

## Vier Begriffe

| Begriff | Bedeutung |
| --- | --- |
| Repository | Das Projektverzeichnis samt seiner gesamten Historie. |
| Commit | Ein festgehaltener Stand des Projekts mit Nachricht, Urheber und Zeitpunkt. Jeder Commit kennt seinen Vorgänger, so entsteht eine Kette. |
| Branch | Eine Abzweigung, auf der Sie arbeiten, ohne den Hauptstand zu berühren. Der Hauptstand heißt `main`. |
| Remote | Die Gegenstelle eines lokalen Repositorys im Netz. Die Gegenstelle, von der Sie geklont haben, heißt `origin`. |

> [!tip] Die vier Begriffe in einem Satz
> Ein Repository ist das Projekt mit Historie, ein Commit ein festgehaltener Stand darin, ein Branch eine Abzweigung daneben, und ein Remote ist dieselbe Sammlung auf einem Server.

## Der Weg eines Beitrags

In ein fremdes Repository dürfen Sie nicht schreiben. Beiträge laufen daher über eine eigene Kopie, den Fork.

### 1. Fork

Der Fork ist Ihre eigene Kopie auf GitHub, samt der gesamten Historie. In diese Kopie dürfen Sie schreiben.

### 2. Clone

Der Clone holt den Fork auf Ihren Rechner, dort entsteht das lokale Repository. `HEAD` zeigt, auf welchem Branch Sie stehen. Mit einem Pull holen Sie später, was im Fork neu hinzugekommen ist.

### 3. Commit

Commits entstehen lokal, hier auf einem eigenen Branch. Weder der Fork noch das Originalrepository wissen davon.

### 4. Push

Erst der Push überträgt Branch und Commit in Ihren Fork.

### 5. Pull Request

Mit dem Pull Request bitten Sie darum, die Commits Ihres Branches in das Originalrepository zu übernehmen. Noch liegen sie jedoch nur im Fork.

### 6. Merge

Wird der Pull Request angenommen, führt ein Merge Ihren Branch im Originalrepository mit `main` zusammen. Dabei entsteht ein weiterer Commit. Darüber entscheidet die Betreuung.

> [!warning] Drei Punkte, an denen der Stand überrascht
> Ein Commit ist zunächst nur lokal. Der Fork erfährt erst durch den Push davon. Und das Originalrepository erst durch den angenommenen Pull Request.

## Bezug zur Vorlesung

Das Blatt nennt den Bezug selbst: Die Übung greift der Vorlesung 7 (Versionskontrolle mit Git) nicht vor. Wer die Handgriffe kennt, kann dort den inneren Aufbau von Git einordnen. Zur Einordnung der Veranstaltung siehe [[v01-00-ueberblick|V01 — Einführung]].

Weiter im Text: [[ue01-02-aufgaben|Die Aufgaben im Wortlaut]], [[ue01-03-loesungsskizze|Lösungsskizze]], [[ue01-00-ueberblick|Überblick Übung 1]]. Begriffe: [[glossar]]. Klausur: [[pruefungsvorbereitung]].

## Quelle

- Übungsblatt: `02_uebungen/ue01-git-github/seite.html`, Abschnitt „Grundlagen in Kürze“
- Kursseite: <https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ue01-git-github/>
