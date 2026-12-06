---
title: "Übung 6 — Überblick: Modellieren von Hand und mit dem Agenten"
chapter: "ue06"
kind: index
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ue06-modellierung/ · 02_uebungen/ue06-modellierung/seite.html"
tags: [index, uebung/ue06, thema/uml]
updated: 2026-12-06
---

# Übung 6 — Überblick: Modellieren von Hand und mit dem Agenten

> [!note] Worum es geht
> Vier Diagrammarten der UML werden auf den Terminplaner für die THM angewendet, jede auf zwei Wegen: zuerst mit Bleistift auf Papier, danach mit einem Agenten in einer textbasierten Notation. Die eigene Zeichnung ist der Maßstab, an dem gemessen wird, was der Agent liefert.

## Die vier Aufgaben

| Aufgabe | Diagramm | Notation | Rolle des Agenten | Zeit |
| --- | --- | --- | --- | --- |
| 1 | Use-Case-Diagramm des Terminplaners | PlantUML | Er zeichnet nach einer Beschreibung | 20 min |
| 2 | Aktivitätsdiagramm „Zeitfenster buchen“ | PlantUML | Er ändert ein bestehendes Modell | 20 min |
| 3 | Klassendiagramm als Datenmodell | Mermaid | Er arbeitet nach Regeln, die man ihm gibt | 25 min |
| 4 | Zustandsdiagramm eines Zeitfensters | Mermaid | Er prüft ein Modell, das man selbst geschrieben hat | 20 min |

Die Aufteilung der Notationen ist nicht beliebig. Mermaid bietet Use-Case-Diagramme erst ab Version 12 und nur als Beta, statt des Aktivitätsdiagramms nur ein Flussdiagramm. Dafür stellt GitHub Mermaid in Markdown-Dateien unmittelbar als Bild dar, eine `.puml`-Datei bleibt dort Text.

## Der Fall

Der Terminplaner ist derselbe wie in den Übungen 2 und 3, siehe [[ue02-00-ueberblick|Übung 2 — Projektmodell]] und [[ue03-00-ueberblick|Übung 3 — Anforderungen]]. Im Übungsrepository liegt er als `ue06/fall.md` mit vier Beschreibungen, die auch im Blatt stehen:

| Beschreibung | Inhalt | Aufgabe |
| --- | --- | --- |
| 1 | Was der Terminplaner leistet: Sprechstunden anlegen, Zeitfenster buchen, stornieren, Warteliste, absagen, benachrichtigen, iCal, Anmeldung über den Anmeldedienst, Sekretariate | 1 |
| 2 | Ein Zeitfenster buchen, Schritt für Schritt, mit Prüfung und dreierlei Folgen zugleich | 2 |
| 3 | Die Daten: Personen, Lehrende, Studierende, Sprechstunde, Zeitfenster, Buchung, Sekretariat | 3 |
| 4 | Die Zustände eines Zeitfensters: frei, gebucht, gesperrt, abgesagt, wahrgenommen, verfallen | 4 |

Der Agent liest die Beschreibungen aus der Datei. Er wird im Wurzelverzeichnis des Klons gestartet, von dort lautet der Pfad `ue06/fall.md`. `fall.md` wird nur gelesen, nicht geändert, dasselbe gilt für `_vorlage/`.

## Von Hand heißt

- Bleistift und Papier, ein Radiergummi und, wer mag, ein Lineal. Diagramme werden selten im ersten Anlauf richtig.
- Die Folien der Vorlesung 4 dürfen daneben liegen, die Notation muss man nicht auswendig können. Kein Sprachmodell, keine Suche im Netz, kein Modellierungswerkzeug.
- Erst die Zeichnung, dann der Agent. Die Zeichnung wird fotografiert, bevor der Agent gefragt wird, und danach nicht mehr nachgebessert. Was beim Vergleich auffällt, gehört in die Notizen.
- Jede Aufgabe in einer neuen Sitzung, in opencode mit `/new`. Sonst steht noch im Kontext, was der Agent in der Aufgabe davor gelesen hat, und er modelliert danach statt nach der Beschreibung, um die es gerade geht.

## Was eingereicht wird

Einzureichen ist das Verzeichnis `ue06/<benutzername>/` als Pull Request vom Branch `ue06-<benutzername>`. Die Vorlage `_vorlage` wird nach `<benutzername>` kopiert und bleibt selbst unverändert.

| Datei | Aufgabe | Woher |
| --- | --- | --- |
| `hand-usecase.jpg`, `usecase.puml` | 1 — Use-Case-Diagramm | Foto der Zeichnung, PlantUML vom Agenten |
| `hand-aktivitaet.jpg`, `aktivitaet.puml` | 2 — Aktivitätsdiagramm | Foto der Zeichnung, PlantUML vom Agenten |
| `hand-klassen.jpg`, `klassen.md`, `klassen-regeln.md` | 3 — Klassendiagramm | Foto der Zeichnung, Mermaid vom Agenten, einmal ohne und einmal mit Regeln |
| `hand-zustand.jpg`, `zustand.md` | 4 — Zustandsdiagramm | Foto der Zeichnung, Mermaid von einem selbst |
| `vergleich.md` | 1 bis 4 und „Ein System, vier Sichten“ | aus `_vorlage/` |

Statt `.jpg` geht ebenso `.png`. Alle Aufgaben werden allein bearbeitet.

> [!warning] Zwei Bonuspunkte, nur mit eigenem Pull Request
> Für die Übung gibt es 2 Bonuspunkte, also 2 Prozentpunkte auf das Klausurergebnis. Diese erhält nur, wer bis zur Frist im Moodle-Kurs selbst einen Pull Request mit Inhalten gestellt hat.

> [!tip] Fotos ohne Standort
> Viele Smartphones speichern im Foto, wo es aufgenommen wurde, und das Übungsrepository ist öffentlich. Die Standortangabe der Kamera vorher abschalten oder statt des Fotos ein Bildschirmfoto ablegen, darin steht kein Standort.

## Notizen dieser Übung

| Notiz | Inhalt |
| --- | --- |
| [[ue06-01-aufgaben\|Aufgaben]] | Aufgabe 0 bis 5 im Wortlaut, mit den vier Beschreibungen, den Schritten und den Prüfpunkten |
| [[ue06-02-loesungsskizze\|Lösungsskizze]] | Eine eigene Ausarbeitung: alle vier Diagramme als Text, Vergleichstabelle, vier Sichten |

## Weiter im Vault

- [[v04-00-ueberblick|V04 — Modellierung mittels UML]] für die Notation der vier Diagrammarten
- [[v04-02-use-case-diagramme|Use-Case-Diagramme]], [[v04-04-aktivitaetsdiagramme|Aktivitätsdiagramme]], [[v04-05-klassendiagramme|Klassendiagramme]], [[v04-06-zustandsdiagramme|Zustandsdiagramme]]
- [[v05-00-ueberblick|V05 — Softwarearchitektur]] für die vier Sichten, die vor der nächsten Vorlesung gebraucht werden
- [[v03-07-bausteingruppe-daten|Bausteingruppe Daten]] für das Datenmodell D1
- [[START-HERE|Startseite]], [[glossar|Glossar]], [[pruefungsvorbereitung|Prüfungsvorbereitung]]

## Quelle

- Übungsblatt: `02_uebungen/ue06-modellierung/seite.html`
- Fall und Vorlage: `03_repo_material/thm_wk-1208_softwaretechnik-uebungen/ue06/fall.md` und `ue06/_vorlage/vergleich.md`
- Handout: `03_repo_material/thm_wk-1208_softwaretechnik-uebungen/ue06/README.md`
- Kursseite: <https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ue06-modellierung/>
