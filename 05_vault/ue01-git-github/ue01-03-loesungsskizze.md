---
title: "Übung 1 — Lösungsskizze"
chapter: "ue01 · Lösungsskizze"
kind: uebung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ue01-git-github/ · 02_uebungen/ue01-git-github/seite.html"
tags: [uebung/ue01, thema/git-workflow, thema/kommandos]
updated: 2026-12-06
---

# Lösungsskizze

> [!warning] Eigene Zusammenstellung
> Das ist kein Lösungsblatt des Kurses. Es ist der Durchlauf, den das Übungsblatt selbst beschreibt, in eine Reihenfolge gebracht. Maßgeblich bleiben Blatt und Repository-Handout.

> [!note] Worum es geht
> Ein einziger Durchlauf vom Fork bis zum gemergten Pull Request, danach der Abgleich für die nächste Übung. Die Befehle stammen wörtlich aus dem Blatt, nur `mmustermann` ist durch den eigenen Namen zu ersetzen.

## Der Ablauf im Bild

```mermaid
flowchart LR
    O["Originalrepository<br/>main"]
    F["Fork im eigenen Konto"]
    L["Lokales Repository"]
    B["Branch steckbrief-mmustermann"]
    O -- "1 Fork" --> F
    F -- "2 Clone" --> L
    L -- "3 Commit" --> B
    B -- "4 Push" --> F
    F -- "5 Pull Request" --> O
    O -- "6 Merge durch die Betreuung" --> O
```

Der Pfeil von 5 nach 6 ist die Stelle, an der Sie nichts mehr tun. Über den Pull Request entscheidet die Betreuung.

## Der Durchlauf mit Befehlen

```bash
# 1. Fork im Browser anlegen, dann die HTTPS-Adresse des Forks kopieren
$ git clone https://github.com/<ihr-konto>/thm_wk-1208_softwaretechnik-uebungen.git
$ cd thm_wk-1208_softwaretechnik-uebungen

# 2. eigenen Branch abzweigen
$ git switch -c steckbrief-mmustermann

# 3. Steckbrief anlegen und den ersten Abschnitt füllen
$ cp ue01/steckbriefe/_vorlage.md ue01/steckbriefe/mmustermann.md

# 4. vormerken und festhalten
$ git status
$ git add ue01/steckbriefe/mmustermann.md
$ git commit -m "Steckbrief für mmustermann anlegen"

# 5. Branch in den Fork übertragen
$ git push -u origin steckbrief-mmustermann

# 6. zweiten Abschnitt im Browser ergänzen, dann den Commit holen
$ git pull

# 7. dritten Abschnitt lokal ergänzen, festhalten, übertragen
$ git add ue01/steckbriefe/mmustermann.md
$ git commit -m "Erwartungen im Steckbrief ergänzen"
$ git push

# 8. Pull Request im Browser stellen
```

## Der Abgleich vor der nächsten Übung

```bash
$ git switch main
$ git pull
```

Davor im Browser: Sync fork → Update branch. Die Reihenfolge ist wichtig. `git pull` allein genügt nicht, denn es holt aus `origin`, also aus dem Fork, und der Fork kennt den neuen Stand erst nach dem Abgleich mit dem Originalrepository.

## Checkliste vor dem Pull Request

- [ ] Der Branch heißt `steckbrief-<benutzername>`, alles klein geschrieben.
- [ ] Die Datei liegt unter `ue01/steckbriefe/<benutzername>.md`.
- [ ] Die Vorlage `_vorlage.md` ist unverändert.
- [ ] Alle drei Abschnitte sind ausgefüllt, jeder als eigener Commit.
- [ ] base ist das Originalrepository mit `main`, compare der eigene Fork mit dem Steckbrief-Branch.
- [ ] Der Pull Request enthält nur die eigene Datei.
- [ ] Der GitHub-Benutzername steht im Moodle-Kurs.

## Typische Fehler

| Fehler | Woran man ihn erkennt | Was hilft |
| --- | --- | --- |
| Originalrepository statt Fork geklont | Push scheitert mit Permission denied oder Fehler 403 | `git remote -v` prüfen, den Fork klonen |
| Auf `main` statt auf dem Branch gearbeitet | Der Pull Request zeigt fremde Dateien oder gar keine | `git switch -c steckbrief-<benutzername>` vor der ersten Änderung |
| Vorlage statt eigener Kopie bearbeitet | `git status` zeigt `_vorlage.md` | Die Kopie bearbeiten, die Vorlage zurücksetzen |
| Commit ohne Autor | Author identity unknown | `git config --global user.name` und `user.email` setzen |
| Commit nur lokal | Der eigene Commit ist auf GitHub nicht zu sehen | `git push` |
| Browser-Commit lokal unbekannt | `git log` endet vor dem Commit aus dem Browser | `git pull` |
| base und compare vertauscht | Der Pull Request zeigt lauter fremde Änderungen | Richtung in der Kopfzeile prüfen |

> [!tip] Die eine Kontrollfrage, die alles prüft
> „Wo liegt mein Commit jetzt, und wer außer mir kann ihn sehen?“ Nach dem Commit nur lokal. Nach dem Push im Fork. Nach dem Merge im Originalrepository, für alle.

## Quelle

- Übungsblatt: `02_uebungen/ue01-git-github/seite.html`, Aufgaben 0 bis 4, „Vor der nächsten Übung“, „Wenn etwas nicht klappt“, Kontrollfragen mit Musterantworten
- Repository-Handout: `03_repo_material/thm_wk-1208_softwaretechnik-uebungen/ue01/README.md`
- Kursseite: <https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ue01-git-github/>

Siehe auch [[ue01-02-aufgaben|Aufgaben]], [[ue01-01-grundlagen-versionsverwaltung|Grundlagen]], [[ue01-00-ueberblick|Überblick Übung 1]].
