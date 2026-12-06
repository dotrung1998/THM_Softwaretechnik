# THM Softwaretechnik, lokale Arbeitskopie

Arbeitskopie der Veranstaltung **Softwaretechnik** der THM, Campus Friedberg,
Fachbereich MND, Vorlesung von Carsten Lucke. Kurskürzel `thm_wk-1208`.

Gebaut aus zwei öffentlichen Quellen: der Kursseite
<https://carstenlucke.github.io/thm_wk-1208_softwaretechnik> und dem
Übungsrepository des Dozenten. Dazu eigene Notizen und eigene Lösungen.

Das ist Lernmaterial. Keine Abgabe, kein Fork, kein offizieller Kursbestand.
Die Rechte an Folien und Übungsblättern liegen beim Dozenten.

## Ordner

| Ordner | Inhalt |
| --- | --- |
| `00_site` | Offline-Spiegelung der Kursseite. 12 Inhaltseiten, also 6 Vorlesungen und 6 Übungen, dazu die Startseite und 6 Notizseiten, zusammen 19 HTML-Dateien. Dazu `offline-starten.command`. |
| `01_vorlesungen` | 6 Foliensätze als PDF, `v01` bis `v05` und `v90`, je in einem eigenen Ordner. |
| `02_uebungen` | 6 Übungsblätter als `seite.html`, `ue01` bis `ue06`. |
| `03_repo_material` | Schreibgeschützte Spiegelung des Übungsrepositorys, 966 Dateien. Enthält die Einreichungen anderer Studierender, dazu das ZIP. Nur lesen. |
| `04_quellen` | 79 externe Quellen der Kursseite als Markdown, dazu `00_index.md`. |
| `05_vault` | Obsidian-Vault, 153 Notizen. Einstieg über [START-HERE.md](05_vault/START-HERE.md). |
| `06_lernseite` | Lernseite im Stil eines Discord-Servers, eine einzige Datei `index.html`, 18 Kanäle, 111 Nachrichten. |
| `07_uebungen` | Die eigenen sechs gelösten Übungen, Benutzername `dotrung1998`. Stand und Restarbeit in [REPORT.md](07_uebungen/REPORT.md). |
| `DOWNLOADS.md` | Ladeliste, was von wo geholt wurde, 2353 Dateien, 79 MB. |

## Starten

### Kursseite

```bash
cd /Applications/THM_Softwaretechnik
open 00_site/offline-starten.command
```

Das Skript startet `python3 -m http.server 8765 --bind 127.0.0.1` im Ordner
`00_site` und öffnet
`http://127.0.0.1:8765/thm_wk-1208_softwaretechnik/`. Beenden mit `Strg+C`,
danach ist der Port wieder frei.

Der Server ist nötig, weil die sechs Foliensätze Slidev-Builds sind. Sie
laden ihre Dateien über absolute Pfade wie
`/thm_wk-1208_softwaretechnik/v01-einfuehrung/assets/index-ESCGFcR2.js`.
Über `file://` ist das Wurzelverzeichnis der lokale Ordner, der Pfad zeigt ins
Leere, und die Folien bleiben weiß.

Ohne Server, per Doppelklick, funktionieren 13 der 19 Seiten: die Startseite
`00_site/thm_wk-1208_softwaretechnik/index.html`, die sechs Übungsseiten
`ue01` bis `ue06` und die sechs Notizseiten `notizen.html`. Die sechs
Foliensätze `v01` bis `v05` und `v90` brauchen den Server. Die Links von einer
Notizseite auf eine Folie führen ebenfalls in den Foliensatz, also auch dorthin
nur mit Server.

### Vault

In Obsidian **Open folder as vault** wählen, Ordner
`/Applications/THM_Softwaretechnik/05_vault`. Kein Community-Plugin nötig und
keins installiert. `05_vault/.obsidian/` enthält keine `plugins/` und keine
`community-plugins.json`, nur Kernplugins. `app.json` setzt
`newLinkFormat: shortest` und `useMarkdownLinks: false`, die Notizen sind also
auf Wikilinks gebaut. `templates.json` zeigt den Vorlagenordner auf `vorlagen`.

Zwei Plugins sind in `core-plugins.json` aktiv und werden gebraucht: `graph`
für den Graphen und `templates` für die Vorlagen. Mermaid läuft als Kernplugin,
34 Notizen nutzen es. Zehn Notizen haben ```plantuml-Blöcke, die bleiben ohne
zusätzliches PlantUML-Plugin reiner Text.

### Lernseite

```bash
open 06_lernseite/index.html
```

Eine Datei, kein Server, keine externen Schriften oder Skripte. Der Ordner muss
neben `01_vorlesungen` und `02_uebungen` liegen, weil die Quellenlinks auf die
PDFs dort zeigen. Bedienung: `Cmd+K` sucht, `j` und `k` blättern.

### Eigene Übungen

Die sechs Lösungen liegen in `07_uebungen/ue01-git-github` bis
`ue06-modellierung`. `ue01` hat `steckbriefe/dotrung1998.md`, die anderen
`dotrung1998/`.

`07_uebungen` war ein eigenes Git-Repository mit sechs Commits. Sein Git-Ordner
liegt jetzt als `.git-inner`, damit das äußere Repository ihn nicht als
eingebettetes Repository führt. Die Zeile `.git-inner/` in `.gitignore` hält
ihn draußen, die sechs Commits sind also nicht Teil dieses Repositorys.

Lesen lässt sich der Verlauf ohne Umbenennen:

```bash
cd /Applications/THM_Softwaretechnik/07_uebungen
git --git-dir=.git-inner --work-tree=. log --oneline
```

Zurückholen, wenn dort wieder gearbeitet wird:

```bash
cd /Applications/THM_Softwaretechnik/07_uebungen
mv .git-inner .git
git log --oneline
git status
```

Danach ist der Ordner wieder ein normales Repository. Vorher prüfen, ob das
gewünscht ist, denn ein `git add` im äußeren Repository sieht den Ordner dann
wieder als eigenes Repository.

## Git

Das Repository ist privat, es gehört `dotrung1998`. Ziel ist
`git@github.com:dotrung1998/THM_Softwaretechnik.git`.

Auf diesem Mac laufen Pushes trotzdem über HTTPS. `.git/config` enthält eine
lokale Umschreibung:

```ini
[url "https://github.com/"]
	insteadOf = git@github.com:
```

Git macht aus der SSH-Adresse also `https://github.com/...`. Die Anmeldung
kommt aus dem gh-Helper in der globalen Konfiguration,
`credential.https://github.com.helper = !gh auth git-credential`. Deshalb zeigt
`git remote -v` die HTTPS-Adresse.

Diese Umschreibung liegt nur in diesem Arbeitsverzeichnis. Ein neuer Rechner
braucht eigene, funktionierende Zugangsdaten, entweder `gh auth login` für
HTTPS oder einen eigenen SSH-Schlüssel. Ein frischer Klon über SSH hat die
Umschreibung nicht und braucht deshalb den Schlüssel.

## Noch offen

- **Handzeichnungen.** Die vier Dateien `hand-usecase.jpg`, `hand-aktivitaet.jpg`,
  `hand-klassen.jpg` und `hand-zustand.jpg` in
  `07_uebungen/ue06-modellierung/dotrung1998/` sind Platzhalter, echte JPEGs mit
  der Aufschrift „PLATZHALTER“. Sie müssen durch Fotos der eigenen Zeichnungen
  unter genau denselben Namen ersetzt werden. Was auf jedes Blatt gehört, steht
  in [HANDZEICHNUNGEN.md](07_uebungen/ue06-modellierung/dotrung1998/HANDZEICHNUNGEN.md).
- **Steckbrief.** Studiengang, Semester und Erfahrung in
  `07_uebungen/ue01-git-github/steckbriefe/dotrung1998.md` sind erfunden, also
  Platzhalter. Sie müssen durch die eigenen Angaben ersetzt werden.
- **Begriffslücke.** `SOLID`, `MVC` und `Dependency Injection` kommen im
  gesamten Material nicht vor, weder in den Foliensätzen noch in den Notizen
  oder Übungen. `Observer` steht genau einmal da, als Name in der
  Design-Patterns-Geschichte von V01, aber ohne Definition. Das
  [Glossar](05_vault/lernen/glossar.md) führt alle vier als Lücke, für
  `Observer` ist der Eintrag „kein Treffer“ damit zu streng.
- **UML-Diagramme.** Die PDFs enthalten nur gerenderte Bilder, im HTML steht
  kein PlantUML- oder Mermaid-Quelltext. Alle Diagramme im Vault sind aus den
  Beschriftungen der Folien rekonstruiert, nicht aus dem Original übernommen.
  Das steht so in `05_vault/lernen/changelog.md`.
- Zwei kleinere Punkte aus der Übung 6 stehen in
  [REPORT.md](07_uebungen/REPORT.md): die Beschriftung `anlegen` an der
  Anfangstransition und der nicht getestete Modus Plan bei opencode.
