---
title: "Übung 5 — Lösungsskizze"
chapter: "ue05 · Lösungsskizze"
kind: uebung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ue05-skills-werkzeuge/ · 02_uebungen/ue05-skills-werkzeuge/seite.html"
tags: [uebung/ue05, thema/skills, thema/loesungsskizze]
updated: 2026-12-06
---

# Übung 5 — Lösungsskizze

> [!warning] Eigene Ausarbeitung, keine Musterlösung des Kurses
> Das Blatt sagt ausdrücklich, dass es zu den Diagrammen keine Musterlösung auf der Seite gibt und dass in der Übung verglichen wird. Diese Notiz ist eine mögliche Fassung, gebaut nur aus den Angaben des Blatts: den Farbwerten der Tabelle, den Regeln zur Lesbarkeit und dem Aufbau einer `SKILL.md`.

## Der Skill thm-cd

Kern der Aufgabe ist die `description`, denn nur sie sieht das Modell vor dem Laden. Sie muss die Wörter enthalten, mit denen jemand das Anliegen tatsächlich äußert, also Corporate Design, Farben, Erscheinungsbild, THM und Hochschule.

```markdown
---
name: thm-cd
description: Corporate Design der Technischen Hochschule Mittelhessen (THM)
  für Webseiten und Dokumente. Verwenden, wenn eine Seite, eine Tabelle oder
  eine Grafik im Corporate Design, in den Farben oder im Erscheinungsbild
  der THM entstehen soll, auch wenn nur von „unserer Hochschule“ die Rede ist.
---

# Corporate Design der THM

## Farben

| Name | Hex | RGB | Rolle |
| --- | --- | --- | --- |
| THM Grün | #80BA24 | 128 / 186 / 36 | Hauptfarbe |
| THM Grau | #4A5C66 | 74 / 92 / 102 | Hauptfarbe |
| THM Rot | #9C132E | 156 / 19 / 46 | Sekundärfarbe |
| THM Gelb | #F4AA00 | 244 / 170 / 0 | Sekundärfarbe |
| THM Hellblau | #00B8E4 | 0 / 184 / 228 | Sekundärfarbe |
| THM Blau | #002878 | 0 / 40 / 120 | Sekundärfarbe |

## Regeln

- Nur diese sechs Werte verwenden, keinen weiteren Farbton.
- Alle Farben einmal am Anfang der Datei als CSS-Variablen definieren.
  Im übrigen Stylesheet steht kein Hex-Wert.
- Fließtext in THM Grau #4A5C66 auf Weiß, nicht in THM Grün: Grün erreicht
  auf Weiß rund 2,3 : 1, lesbarer Text braucht mindestens 4,5 : 1.
- THM Grün und THM Grau tragen Flächen, Rahmen und Überschriften.
- Rot, Gelb, Hellblau und Blau nur zur Hervorhebung einzelner wichtiger
  Angaben, nicht flächig.
- Keine Verläufe, keine Schatten, keine zusätzlichen Farbtöne, keine
  Farben aus einer Bibliothek.
- Vor der Abgabe in der Datei nach `#` suchen: Jeder Treffer muss einer der
  sechs Werte oben sein.
```

> [!tip] Warum Hex-Werte und keine Farbnamen
> Ein Sprachmodell schätzt, was plausibel klingt. Aus „das Grün der THM“ macht es irgendein Grün, womöglich jedes Mal ein anderes. Ein Hex-Wert lässt nichts zu schätzen, und er lässt sich im Ergebnis suchen und prüfen. Dieselbe Überlegung macht aus „sieht nach THM aus“ ein prüfbares Kriterium: „in der Datei kommen ausschließlich diese sechs Werte vor, und alle stehen als Variablen am Anfang“.

## Wie der Skill wirkt

```mermaid
flowchart TD
    A[Agent startet] --> B[Katalog: Name und description jedes Skills]
    B --> C{ Passt die Aufgabe zur description? }
    C -- nein --> D[Agent arbeitet ohne Skill und schätzt die Werte]
    C -- ja --> E[SKILL.md wird geladen, Aufruf des Werkzeugs skill]
    E --> F[Farbwerte und Regeln stehen im Kontext]
    F --> G[Agent baut die Seite]
    G --> H{ Nur Skill-Farben, Text lesbar? }
    H -- nein --> I[SKILL.md nachschärfen, Kopie erneuern, neue Sitzung]
    I --> E
    H -- ja --> J[Commit, nichts übertragen]
```

Der Katalog kostet bei jeder Anfrage nur einige Dutzend Wörter. Der teure Teil, der Text der `SKILL.md`, kommt erst in den Kontext, wenn die Aufgabe passt.

## Der Agent primzahl.md

Der Kopf bleibt schmal, die Rechte stehen im Kopf und nicht im Prompt:

```markdown
---
description: Prüft, ob eine Zahl eine Primzahl ist
mode: primary
permissions:
  - action: "*"
    resource: "*"
    effect: deny
  - action: shell
    resource: "*"
    effect: ask
---

Du bist ein Primzahl-Prüfer. Nenne in der ersten Zeile das Urteil, in der
zweiten eine kurze Begründung: Ist die Zahl zerlegbar, nenne einen Teiler.
Hast du ein Werkzeug, mit dem sich rechnen lässt, rechnest du nach, statt zu
schätzen.
```

Die zweite Zeile der Antwort ist der Grund, warum der Prompt nicht jede Erklärung verbietet: Sonst könnte der Agent die Frage „Welche Werkzeuge hast du?“ nicht beantworten.

## Was sich mit dem Werkzeug ändert

```mermaid
sequenceDiagram
    participant U as Nutzer
    participant M as Modell
    participant O as opencode
    participant S as Shell
    U->>M: 91
    M->>O: Werkzeug shell aufrufen
    O->>U: Befehl anzeigen, effect ask
    U->>O: zustimmen
    O->>S: Befehl ausführen
    S-->>O: Ergebnis
    O->>M: Ergebnis als neue Anfrage
    M-->>U: 91 ✗ nicht prim, 7 mal 13
```

Ohne Werkzeug entsteht die Antwort in einer Anfrage, und bei bekannten Zahlen ist sie meist richtig, ohne dass man sieht, wie sie zustande kam. Mit Werkzeug stehen Befehl und Ergebnis in der Sitzung, die Antwort ist nachprüfbar, und jede Antwort kostet mindestens eine Anfrage mehr.

| Frage | Ohne Werkzeug | Mit Werkzeug |
| --- | --- | --- |
| Wer entscheidet über die Primzahleigenschaft | das Modell, durch Schätzen | das Kommando, das Modell wählt es nur aus |
| Woran ist Rechnen zu erkennen | gar nicht | am Befehl und seinem Ergebnis in der Sitzung |
| Schritte bis zur Antwort | einer | mindestens zwei, je Werkzeugaufruf einer mehr |
| Was sonst noch möglich ist | nichts außer Text | alles, was sich als Befehl schreiben lässt, deshalb `ask` |

## Entwurf für ein eigenes Werkzeug

Die Fragen des Blatts, hier beantwortet für den Primzahl-Prüfer:

| Frage | Entscheidung | Begründung |
| --- | --- | --- |
| Ein Werkzeug oder mehrere | eines, `zahl_pruefen`, das gerade, ungerade und prim in einem Aufruf nennt | Die Sammler der Demo brauchen je Arbeitsschritt eine Antwort, mehrere Werkzeuge kosteten je Zahl mehrere Anfragen |
| Eine Zahl oder viele | eine Zahl je Aufruf, wie der Primzahl-Agent der Demo | Der Agent bearbeitet eine Zahl je Durchlauf, die Sammler arbeiten mit Stapeln |
| Was kommt zurück | ein Objekt mit drei Wahrheitswerten und dem kleinsten Teiler | Damit bleibt für das Modell nur die Formulierung der Antwort |
| Name und Beschreibung | `zahl_pruefen`, Beschreibung nennt Zahlbereich und Rückgabe | Die Beschreibung ist für das Modell geschrieben, an ihr erkennt es, wann das Werkzeug passt |
| Die Ränder | 1 und 0 sind keine Primzahlen, negative Zahlen und 2,5 werden abgelehnt | Ohne diese Regel entscheidet das Modell von Fall zu Fall anders |

## Checkliste vor dem Schluss

- `ue05/mmustermann/thm-cd/SKILL.md` existiert, `name` lautet wie das Verzeichnis, `description` nennt Anlass und Wörter der Bitte.
- Die Kopie unter `~/.agents/skills/thm-cd/SKILL.md` ist aktuell, opencode wurde neu gestartet.
- `farbprobe.html` und `steckbriefe.html` enthalten nur die sechs Werte, der Fließtext steht in THM Grau.
- `primzahl.md` hat beide Regeln im Kopf, der Prompt nennt den Werkzeugeinsatz.
- Beide Commits sind lokal, nichts wurde übertragen, es gibt keinen Pull Request.
- Die Kontrollfragen aller drei Aufgaben lassen sich ohne Nachsehen beantworten.

## Weiter im Vault

- [[ue05-01-aufgaben|Aufgaben im Wortlaut]]
- [[v90-00-ueberblick|V90 — KI-Agenten]] für Kontext, Werkzeuge und MCP
- [[v90-03-coding-agents|Coding Agents]] für AGENTS.md und Leitplanken
- [[glossar|Glossar]], [[pruefungsvorbereitung|Prüfungsvorbereitung]]

## Quelle

- Übungsblatt: `02_uebungen/ue05-skills-werkzeuge/seite.html`, Aufgaben 1 bis 3 und die Kontrollfragen
- Handout: `03_repo_material/thm_wk-1208_softwaretechnik-uebungen/ue05/README.md`
- Farben und Kontrastwerte: Tabelle und Lesbarkeitsregel im Übungsblatt, CD-Manual <https://go.thm.de/cd>
