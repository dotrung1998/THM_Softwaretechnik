---
title: "Übung 1 — Die Aufgaben im Wortlaut"
chapter: "ue01 · Aufgaben"
kind: uebung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ue01-git-github/ · 02_uebungen/ue01-git-github/seite.html"
tags: [uebung/ue01, thema/git-workflow]
updated: 2026-12-06
---

# Die Aufgaben im Wortlaut

> [!note] Worum es geht
> Aufgabe 0 richtet den Rechner ein. Aufgabe 1 bis 4 führen einmal durch den ganzen Weg einer Änderung. Aufgabe 5 ist eine Zugabe. Die Aufgaben stehen hier in der Reihenfolge und mit den Bedingungen des Blatts.

`mmustermann` steht im Blatt für den Benutzernamen von Max Mustermann. Überall den eigenen GitHub-Benutzernamen in Kleinbuchstaben einsetzen.

## Aufgabe 0 — Einrichten

Auf dem Rechner, 15 Minuten. Wer bereits alles eingerichtet hat, prüft mit Schritt 4, ob Git richtig konfiguriert ist.

### 1. Konto bei GitHub anlegen

> [!tip] Bestehendes Konto genügt
> Ein vorhandenes Konto nehmen, gleich wie lange es besteht und auch dann, wenn es nicht mit der THM-Adresse angelegt ist. Ein zweites Konto ist nicht nötig. Es kommt allein darauf an, dass der GitHub-Benutzername im Moodle-Kurs steht.

Ohne Konto: <https://github.com> öffnen, auf Sign up klicken, E-Mail-Adresse, Passwort und Benutzername angeben, die Adresse über den Code bestätigen. Der Benutzername ist öffentlich sichtbar und Teil der Repository-Adressen.

GitHub Education ist freiwillig und kostenlos für Studierende. Es liefert GitHub Pro, Copilot im Studierendentarif und das Student Developer Pack. Für die Übungen und die Bonuspunkte ist es nicht nötig.

### 2. Git installieren

| System | Weg |
| --- | --- |
| Windows | Installationsprogramm von <https://gitforwindows.org>, vorgeschlagene Einstellungen übernehmen. Der Git Credential Manager kommt mit. |
| macOS | Im Terminal `xcode-select --install` eingeben und den Dialog bestätigen. |
| Linux | Über die Paketverwaltung, unter Ubuntu und Debian etwa `sudo apt install git`. |

### 3. Visual Studio Code installieren

VS Code von <https://code.visualstudio.com> laden und installieren. Das Programm ist Editor, Git-Oberfläche und Terminal in einem. Das Terminal öffnet sich über Terminal → New Terminal. War VS Code beim Installieren von Git bereits offen, einmal neu starten.

### 4. Git prüfen und einrichten

```bash
$ git --version
git version 2.51.0
$ git config --global user.name "Max Mustermann"
$ git config --global user.email "max@example.org"
$ git config --global --list
user.name=Max Mustermann
user.email=max@example.org
```

Die Versionsnummer darf abweichen. Die letzte Ausgabe muss den eigenen Namen und die eigene Adresse zeigen.

> [!warning] Name und Adresse sind öffentlich
> Beide stehen in jedem Commit und sind in öffentlichen Repositories für alle lesbar. Wer die Adresse nicht veröffentlichen will, trägt die Ersatzadresse `…@users.noreply.github.com` ein, die GitHub unter Settings → Emails bereitstellt, und setzt dort den Haken bei „Keep my email addresses private“.

**Abgabe:** nichts. Schritt 4 muss Name und Adresse zeigen.

## Aufgabe 1 — Ein Repository lesen

Im Browser, 10 Minuten.

1. Das Übungsrepository öffnen: <https://github.com/carstenlucke/thm_wk-1208_softwaretechnik-uebungen>
2. Die `README.md` lesen, GitHub zeigt sie unterhalb der Dateiliste.
3. Den Ordner `ue01` öffnen und dessen `README.md` lesen.
4. Oberhalb der Dateiliste auf Commits klicken. Die Historie erscheint, der neueste Commit zuoberst.
5. Den Commit „Spielregeln präzisieren, Abgleich vor jeder Übung beschreiben“ öffnen. Hinzugefügte Zeilen sind grün und beginnen mit `+`, entfernte sind rot und beginnen mit `-`.
6. Zur Startseite zurückkehren, oben rechts auf Fork klicken, danach auf Create fork.

**Abgabe:** der Fork des Übungsrepositorys im eigenen Konto.

## Aufgabe 2 — Klonen, Branch anlegen, erster Commit

Auf dem Rechner, 15 Minuten. Die Adresse des Forks steht auf dessen Startseite unter Code → HTTPS.

```bash
$ git clone https://github.com/<ihr-konto>/thm_wk-1208_softwaretechnik-uebungen.git
$ cd thm_wk-1208_softwaretechnik-uebungen
$ git switch -c steckbrief-mmustermann
$ git status
$ git add ue01/steckbriefe/mmustermann.md
$ git commit -m "Steckbrief für mmustermann anlegen"
$ git log --oneline
```

Die Schritte im Einzelnen:

1. **Fork klonen.** Das lokale Repository enthält dieselben Commits wie der Fork. `HEAD` steht auf `main`.
2. **Branch anlegen.** Der neue Branch beginnt dort, wo `main` steht, `HEAD` wechselt auf ihn.
3. **Steckbrief anlegen.** `ue01/steckbriefe/_vorlage.md` nach `ue01/steckbriefe/mmustermann.md` kopieren, in der Überschrift `<benutzername>` ersetzen, den ersten Abschnitt ausfüllen (Studiengang und Semester). Die Vorlage bleibt unverändert.
4. **Änderung vormerken.** `git status` führt die Datei zuerst rot unter Untracked files, nach `git add` grün unter Changes to be committed.
5. **Commit anlegen.** Der Branch rückt mit, `main` bleibt stehen. Der Fork erfährt nichts.
6. **Ergebnis ansehen.** `git log --oneline` zeigt dieselbe Kette, der oberste Commit trägt `origin/main` und `main`.

> [!tip] Zwei Schritte, ein Commit
> `add` merkt vor, was in den nächsten Commit gehört. `commit` hält es fest. Warum Git das trennt, erklärt Vorlesung 7.

**Abgabe:** Branch `steckbrief-<benutzername>` mit einem Commit und dem ausgefüllten ersten Abschnitt.

## Aufgabe 3 — Push und Pull

Rechner und Browser, 10 Minuten.

1. **Branch in den Fork übertragen.**

   ```bash
   $ git push -u origin steckbrief-mmustermann
   ```

   `origin` ist der Name des Forks. `-u` verknüpft den lokalen Branch einmalig mit seinem Gegenstück, danach genügt `git push`.

2. **Im Browser ändern.** Im Fork über das Branch-Menü von `main` auf `steckbrief-mmustermann` wechseln, den Steckbrief öffnen, das Stift-Symbol wählen, den zweiten Abschnitt ausfüllen (Erfahrung mit Softwareentwicklung), auf Commit changes… klicken. Die Vorgabe „Commit directly to the steckbrief-mmustermann branch“ bleibt stehen.

3. **Den neuen Commit holen.**

   ```bash
   $ git pull
   ```

**Abgabe:** der Branch im Fork und beide Seiten wieder auf demselben Stand.

## Aufgabe 4 — Einen Pull Request stellen

Rechner und Browser, 15 Minuten.

1. Lokal den dritten Abschnitt ausfüllen (Erwartungen an die Veranstaltung), dann:

   ```bash
   $ git add ue01/steckbriefe/mmustermann.md
   $ git commit -m "Erwartungen im Steckbrief ergänzen"
   $ git push
   ```

2. Im Fork auf Compare & pull request klicken. Fehlt der Hinweis, über Pull requests → New pull request gehen.
3. Die Richtung prüfen: links das Originalrepository mit `main` (base), rechts der eigene Fork mit `steckbrief-mmustermann` (compare).
4. Titel und kurze Beschreibung angeben. Der Titel sagt, was sich ändert, die Beschreibung, warum.
5. Create pull request klicken.

Ein guter Pull Request behandelt genau ein Anliegen und ist so klein, dass man ihn in wenigen Minuten prüfen kann.

**Abgabe:** der gestellte Pull Request. Damit ist auch die Leistung für die Bonuspunkte erbracht, sofern er bis zur Frist steht und der Benutzername im Moodle-Kurs eingetragen ist.

## Aufgabe 5 — Zugabe: einen Pull Request prüfen

Im Browser, nach Bedarf. Im Originalrepository unter Pull requests den Pull Request einer Sitznachbarin oder eines Sitznachbarn öffnen, unter Files changed nachsehen, mit der Maus über eine Zeile fahren, auf das blaue `+` klicken und einen Kommentar hinterlassen.

**Abgabe:** freiwillig, ein Kommentar.

## Vor der nächsten Übung

Sobald Pull Requests übernommen sind, ist das Originalrepository weiter als der Fork. Vor Übung 2 und vor jeder weiteren Übung daher:

```bash
$ git switch main
$ git pull
```

Dazwischen im Browser: Sync fork → Update branch. Erst danach ist der Rechner auf dem neuen Stand.

## Spickzettel

| Befehl | Wirkung | VS Code |
| --- | --- | --- |
| `git clone <adresse>` | Repository von GitHub auf den Rechner kopieren | Git: Clone in der Befehlspalette |
| `git status` | zeigen, was sich seit dem letzten Commit geändert hat | Ansicht Source Control |
| `git switch -c <name>` | Branch anlegen und dorthin wechseln | Branchname unten links → Create new branch… |
| `git switch <name>` | auf einen vorhandenen Branch wechseln | Branchname unten links → Branch wählen |
| `git add <datei>` | Änderung für den nächsten Commit vormerken | `+` neben der Datei |
| `git commit -m "<nachricht>"` | vorgemerkte Änderungen als Commit festhalten | Nachricht eintragen → Commit |
| `git log --oneline` | Historie in Kurzform ansehen | Bereich Graph |
| `git push -u origin <name>` | Branch erstmals nach GitHub übertragen | Publish Branch |
| `git push` | weitere Commits übertragen | Sync Changes |
| `git pull` | neue Commits von GitHub holen und einführen | Sync Changes oder … → Pull |

## Wenn etwas nicht klappt

| Meldung oder Beobachtung | Ursache und Abhilfe |
| --- | --- |
| `git: command not found` | Git ist nicht installiert oder VS Code wurde vor der Installation geöffnet. VS Code neu starten. |
| Author identity unknown beim Commit | Name und E-Mail-Adresse fehlen. Die beiden `git config`-Befehle aus Aufgabe 0 ausführen. |
| fatal: not a git repository | Sie stehen nicht im Verzeichnis des Repositorys. Mit `cd` hineinwechseln oder den Ordner in VS Code öffnen. |
| Permission denied oder Fehler 403 beim Push | Das Originalrepository wurde geklont statt des Forks. `git remote -v` zeigt, wohin `origin` weist. |
| Der Push fragt nach einem Passwort | GitHub nimmt kein Kontopasswort an. Im Terminal von VS Code arbeiten und die Anmeldung im Browser bestätigen. |
| Der Pull Request enthält fremde Dateien | Der Branch wurde nicht von `main` abgezweigt oder base und compare sind vertauscht. Richtung prüfen. |

## Quelle

- Übungsblatt: `02_uebungen/ue01-git-github/seite.html`, Aufgabe 0 bis 5, „Vor der nächsten Übung“, „Spickzettel“, „Wenn etwas nicht klappt“. Aufgabentexte sinngemäß im Wortlaut, Befehle wörtlich.
- Repository-Handout: `03_repo_material/thm_wk-1208_softwaretechnik-uebungen/ue01/README.md`
- Kursseite: <https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ue01-git-github/>

Siehe auch [[ue01-01-grundlagen-versionsverwaltung|Grundlagen]], [[ue01-03-loesungsskizze|Lösungsskizze]], [[ue01-00-ueberblick|Überblick Übung 1]].
