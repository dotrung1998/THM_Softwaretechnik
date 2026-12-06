---
title: "Übung 3 · Überblick — Anforderungen an den Terminplaner"
chapter: "ue03"
kind: index
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ue03-anforderungen/ · 02_uebungen/ue03-anforderungen/seite.html"
tags: [index, uebung/ue03]
updated: 2026-12-06
---

# Übung 3 · Überblick — Anforderungen an den Terminplaner

> [!note] Worum es geht
> Die Übung wendet den ersten Teil der Vorlesung 3 auf den Terminplaner der THM an. Am Ende liegen drei Dateien im eigenen Verzeichnis des Übungsrepositorys, eingereicht als Pull Request. Eine Übungssitzung gibt es nicht, die Übung ist eine Hausaufgabe und wird allein bearbeitet.

## Die Übung in einem Blick

| Teil | Inhalt | Wie | Zeit |
| --- | --- | --- | --- |
| Aufgabe 0 | Auf den neuen Stand kommen, Branch und Verzeichnis anlegen | Rechner und Browser | 10 min |
| Aufgabe 1 | Stakeholder und Systemkontext des Terminplaners bestimmen | Rechner | 20 min |
| Aufgabe 2 | Sätze den Arten von Anforderungen zuordnen oder der Lösung | im Browser | 15 min |
| Aufgabe 3 | Eigene Anforderungen formulieren und einordnen | Rechner, ohne Hilfsmittel | 25 min |
| Aufgabe 4 | Ergebnisse einreichen | Rechner und Browser | 10 min |
| Vor der nächsten Vorlesung | Das Kapitel zu den Bausteinen der Spezifikation lesen | zu Hause | — |

Das Übungsblatt setzt den ersten Teil der Vorlesung voraus: was eine Anforderung ist, wer Stakeholder ist, wie sich System und Systemkontext abgrenzen und welche Arten von Anforderungen es gibt. Die Bausteine der Spezifikation behandelt erst der zweite Teil. Modelle und Diagramme kommen in dieser Übung deshalb nicht vor, alles steht in Tabellen und Listen.

## Was einzureichen ist

Einzureichen ist ein Verzeichnis `ue03/<benutzername>/` mit drei Dateien, als Pull Request vom Branch `ue03-<benutzername>`. Gemeint ist der GitHub-Benutzername in Kleinbuchstaben.

| Datei | Aufgabe | Woher |
| --- | --- | --- |
| `kontext.md` | 1 — Stakeholder und Systemkontext | aus `_vorlage/` |
| `zuordnung.md` | 2 — Anforderung oder Lösung? | entsteht im Übungsblatt und wird dort heruntergeladen |
| `anforderungen.md` | 3 — Eigene Anforderungen | aus `_vorlage/` |

Die Vorlage `_vorlage/` bleibt unverändert. Die Gesprächsnotiz aus Übung 2 wird nur gelesen.

> [!warning] Bonuspunkt
> Für die Übung gibt es 1 Bonuspunkt, also 1 Prozentpunkt auf das Klausurergebnis. Diesen erhält nur, wer bis zur Frist im Moodle-Kurs selbst einen Pull Request mit Inhalten gestellt hat. Eine formale Abgabe ohne Inhalt zählt nicht.

## Der Fall

Grundlage ist der Terminplaner der THM aus Übung 2. Die Hochschule möchte eine Software zur Planung und Vereinbarung von Terminen. Lehrende bieten Sprechstunden und Prüfungstermine an, Studierende buchen sie, die Sekretariate behalten den Überblick. Bisher läuft das per E-Mail, über Listen an der Bürotür oder mit Werkzeugen wie dem DFN-Terminplaner oder Doodle. Das System soll über das Hochschulkonto bedienbar sein, in einer ersten Ausbaustufe Termine als iCal-Datei bereitstellen und eine API erhalten, über die es sich auch durch KI-Agenten steuern lässt.

## Notizen dieser Übung

| Notiz | Inhalt |
| --- | --- |
| [[ue03-01-aufgaben\|Aufgaben]] | Die Aufgaben 0 bis 4 im Wortlaut, mit Ergebnissen und Formalien |
| [[ue03-02-loesungsskizze\|Lösungsskizze]] | Eigene Ausarbeitung am Terminplaner, kein Kursmaterial |

## Verbindungen

- Vorlesung: [[v03-00-ueberblick|V03 · Systemspezifikation und Bausteine der Spezifikation]].
- Der Fall: [[ue02-00-ueberblick|Übung 2 — Das Projektmodell am Fall]].
- Begriffe: [[glossar]].
- Prüfung: [[pruefungsvorbereitung]].
- Einstieg in den Vault: [[START-HERE]].

## Quelle

- Übungsblatt: <https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ue03-anforderungen/> (`02_uebungen/ue03-anforderungen/seite.html`).
- Repository-Handout: `03_repo_material/thm_wk-1208_softwaretechnik-uebungen/ue03/README.md` und `ue03/_vorlage/`.
