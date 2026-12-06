---
title: "Übung 4 — Aufgaben"
chapter: "ue04 · Aufgaben"
kind: uebung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ue04-coding-agent/ · 02_uebungen/ue04-coding-agent/seite.html"
tags: [uebung/ue04, thema/coding-agent, thema/opencode]
updated: 2026-12-06
---

# Übung 4 — Aufgaben

> [!note] Worum es geht
> Vier Aufgaben führen von der Wahl des Modellzugangs bis zum Pull Request. Ergebnis sind zwei Dateien: `einrichtung.md` mit dem Aufbau der Installation und `sitzung.md` mit dem Export der ersten Sitzung. Jede Aufgabe schließt mit Kontrollfragen.

## Aufgabe 0 — Einrichten

Auf dem Rechner, 30 Minuten.

opencode läuft im Terminal. Unter macOS und Linux ist das Terminal von VS Code gemeint, unter Windows ebenfalls, und zwar nativ. Gelingt die Einrichtung unter Windows nicht, gibt es mit WSL einen Ausweg. Wichtig ist, dass opencode in Aufgabe 2 im Wurzelverzeichnis des Repositorys gestartet wird.

### 1. Modellzugang wählen

Drei Wege nennt das Blatt.

- **GitHub Copilot über das Student Developer Pack.** Für Studierende kostenlos, im Umfang begrenzt. Die Prüfung dauert einige Tage, deshalb rät das Blatt, das Pack jetzt zu beantragen und bis zur Freischaltung den Übergang über OpenCode Zen zu nehmen.
- **Ein vorhandenes Abo, etwa ChatGPT Plus.** Die Nutzung in opencode zählt auf das Kontingent des Abos, zusätzliche Kosten entstehen nicht.
- **Übergang ohne Abo: die kostenlosen Modelle von OpenCode Zen.** Sie stehen in opencode ohne Anmeldung bereit, allerdings nur auf Zeit, und welche Modelle kostenlos sind, wechselt.

Ein Claude-Abo lässt sich in opencode nicht verwenden. Es bliebe nur ein API-Schlüssel, und dann kostet jede Anfrage Geld.

### 2. opencode installieren

Die Übung setzt opencode 2 voraus. Die Anleitung unter `https://opencode.ai/docs` installiert opencode 1, deshalb verweist das Blatt auf `https://opencode.ai/v2/docs`.

```bash
# macOS und Linux
curl -fsSL https://opencode.ai/v2/install | bash

# macOS mit Homebrew
brew install anomalyco/tap/opencode-v2

# Windows, nach Installation von Node.js LTS
npm install -g @opencode/cli
```

Unter Windows danach ein neues Terminal öffnen, damit der Befehl gefunden wird.

### 3. Anmelden

```bash
opencode auth login
```

Wer die kostenlosen Modelle von Zen nutzt, überspringt diesen Schritt. Bei GitHub Copilot wird GitHub.com gewählt, nicht Enterprise. opencode zeigt einen Code, der unter `https://github.com/login/device` eingegeben wird. Bei ChatGPT folgt OpenAI und danach „Sign in with ChatGPT“. `opencode auth list` zeigt danach, womit opencode verbunden ist.

### 4. Prüfen

```bash
opencode --version
```

Die Nummer darf abweichen, muss aber mit 2 beginnen. Danach opencode starten, mit `/models` ein Modell wählen und einen ersten Prompt schicken:

```text
Sag Hallo und nenne dein Modell.
```

Beendet wird mit `/exit`.

> [!tip] Zwei Prüfungen, zwei Aussagen
> `opencode --version` prüft, ob das Programm installiert ist, ob das Terminal es findet und ob die Version stimmt. Der Prompt prüft den ganzen Weg: Anmeldung, Verbindung zum Anbieter und Modell. Ein installiertes opencode ohne gültigen Modellzugang tut nichts. Umgekehrt nützt der Zugang nichts, wenn das Terminal das Programm nicht findet.

> [!warning] Läuft opencode nicht, wird trotzdem eingereicht
> Zuerst wird versucht, was unter „Wenn es nicht läuft“ steht. Hilft das nicht, geht es mit Aufgabe 1 weiter, denn sie braucht kein opencode. In `einrichtung.md` steht dann bei „Läuft der Agent?“ nein oder teilweise, unter „Wenn es nicht läuft“ der Schritt, der scheitert, der Befehl samt Ausgabe im Wortlaut und was bereits versucht wurde. Aufgabe 2 entfällt, in Aufgabe 3 wird nur `einrichtung.md` eingereicht. Mit Beleg gibt es auch so den Bonuspunkt.

## Aufgabe 1 — Auf den neuen Stand kommen

Rechner und Browser, 5 Minuten.

1. Fork und Rechner auf den neuen Stand bringen, wie in Übungsblatt 1 beschrieben. Danach gibt es das Verzeichnis `ue04/` und an der Wurzel die Datei `AGENTS.md`.
2. Branch anlegen.

```bash
git switch -c ue04-mmustermann
```

3. Vorlage kopieren.

```bash
cp -r ue04/_vorlage ue04/mmustermann
```

In `ue04/mmustermann/` liegt danach `einrichtung.md`. Die Tabelle unter „Aufbau“ wird gleich ausgefüllt. „Läuft der Agent?“ kennt drei Werte: ja, teilweise oder nein. Teilweise heißt, dass opencode startet, aber ein Schritt danach scheitert, etwa die Anmeldung oder der Export. Bei teilweise und nein wird unter „Wenn es nicht läuft“ belegt, woran es scheitert. `sitzung.md` entsteht erst in Aufgabe 2.

> [!tip] Warum der Branch nach dem Abgleich entsteht
> Ein neuer Branch beginnt dort, wo `main` gerade steht. Vor dem Abgleich fehlen dort `ue04/` und `AGENTS.md`. Ein Branch von diesem Stand enthielte beides nicht, und die Vorlage ließe sich nicht kopieren.

> [!warning] Ab dieser Übung der GitHub-Benutzername
> Bis Übung 3 trugen Dateien und Branches ein selbst gewähltes Kürzel. Ab hier wird der GitHub-Benutzername in Kleinbuchstaben verwendet, weil manche Kürzel mehrfach vergeben waren. Die bisherigen Dateien bleiben, wie sie sind.

## Aufgabe 2 — Erster Kontakt im eigenen Repository

Auf dem Rechner, 20 Minuten. Läuft opencode nicht, entfällt die Aufgabe.

Der Agent arbeitet zum ersten Mal in einem Projekt, im lokalen Klon des Übungsrepositorys. Die Frage ist so gewählt, dass die Antwort selbst bekannt ist. So lässt sich prüfen, ob der Agent richtig liegt.

1. Den Klon in VS Code öffnen, das Terminal starten. Es beginnt im Wurzelverzeichnis des Repositorys.
2. `opencode` starten und mit `/models` ein Modell wählen.
3. Die Frage stellen:

```text
Was liegt in diesem Repository, und welche Dateien stammen von mir?
```

4. Zusehen, wie der Agent vorgeht. Ehe er antwortet, führt er selbst Befehle aus, etwa `git log` und `git status`. opencode zeigt jeden davon samt Ausgabe an, gefragt wird dabei nicht.
5. Die Sitzung exportieren: `/export` eingeben und bestätigen. Im Fenster „Export session“ bleiben Markdown und beide Haken stehen, dann „Copy“ wählen und bestätigen. Die ganze Sitzung liegt in der Zwischenablage, also die Frage, die Befehle samt Ausgabe und die Antwort.
6. opencode mit `/exit` beenden.
7. In `ue04/mmustermann/` die Datei `sitzung.md` anlegen und die Sitzung dort einfügen.
8. Prüfen. Die Antwort in `sitzung.md` mit dem eigenen Wissen vergleichen: Steckbrief aus Übung 1, Verzeichnisse aus den Übungen 2 und 3, das neue Verzeichnis `ue04/mmustermann/`. Hat der Agent alle Dateien gefunden, etwas Fremdes für eigenes gehalten oder etwas erfunden? Das Ergebnis kommt in zwei bis drei Sätzen in `einrichtung.md`, unter die Überschrift „Antwort des Agenten geprüft“.

> [!warning] Grenze dieser Übung
> Der Agent wird um nichts weiter gebeten, insbesondere nicht um Änderungen an Dateien. Das ist Gegenstand von Übung 5. Auch `einrichtung.md` wird selbst ausgefüllt.

> [!tip] Warum das Wurzelverzeichnis
> opencode arbeitet in dem Verzeichnis, in dem er gestartet wird. Dort liest er Dateien, dort führt er Befehle aus. Im Wurzelverzeichnis findet er das ganze Repository und liest beim Start `AGENTS.md`, welche ihm die Spielregeln des Übungsrepositorys nennt. In einem anderen Verzeichnis sähe er weder das eine noch das andere.

> [!tip] `/export` braucht eine Sitzung mit Inhalt
> Der Befehl erscheint erst, wenn in der Sitzung schon etwas geschehen ist. Nach einem frischen Start ist er nicht in der Auswahl. Dann zuerst die Frage stellen.

## Aufgabe 3 — Einreichen

Rechner und Browser, 15 Minuten.

Das Transkript enthält mehr, als auf den ersten Blick zu sehen ist: die Ausgaben aller Befehle, welche der Agent ausgeführt hat. Darin stehen in der Regel lokale Pfade mit dem Namen des Kontos auf dem Rechner, oft auch dieser Name selbst, etwa in der Ausgabe von `ls`, und aus `git log` die Namen und E-Mail-Adressen aller, die eingereicht haben.

Vor dem Commit wird `sitzung.md` deshalb durchgesehen.

- Nach dem Namen des Kontos auf dem Rechner suchen und ihn überall durch den GitHub-Benutzernamen ersetzen.
- Nach `@` und nach dem eigenen Namen suchen. Namen und E-Mail-Adressen durch `…` ersetzen oder die betreffenden Zeilen löschen.
- Die Datei einmal ganz lesen. Was nicht veröffentlicht werden soll, wird gelöscht. Frage, Befehle und Antwort des Agenten müssen erkennbar bleiben.

```bash
git status
git add ue04/mmustermann
git commit -m "Einrichtung von opencode für mmustermann"
git push -u origin ue04-mmustermann
```

Danach im eigenen Fork auf „Compare & pull request“ klicken, die Richtung prüfen und als Titel „Übung 4: Einrichtung von mmustermann“ eintragen.

> [!warning] Was nicht in den Commit gehört
> Steht in `git status` eine Datei, welche opencode angelegt hat, oder eine geänderte Datei aus `_vorlage`, wird sie nicht aufgenommen.

## Wenn es nicht läuft

| Symptom | Ausweg |
| --- | --- |
| Zeichensalat im Terminal nach einem Absturz | `reset` blind eintippen und bestätigen, oder das Terminal in VS Code schließen und neu öffnen |
| `opencode --version` zeigt eine 1 vorn | opencode 1 entfernen, opencode 2 wie in Aufgabe 0 installieren |
| Windows: Befehl wird nicht gefunden | VS Code neu starten, ein vor der Installation geöffnetes Terminal kennt den Befehl nicht |
| Windows: Skriptausführung deaktiviert | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, danach ein neues Terminal |
| Anmeldung scheitert, Copilot meldet keinen Zugang | Student Developer Pack noch nicht freigeschaltet, bis dahin die kostenlosen Zen-Modelle nutzen |
| Ein Modell antwortet nicht oder meldet ein Limit | mit `/models` ein anderes Modell wählen |
| Sitzung landet nicht in der Zwischenablage | im Fenster „Export session“ „Export“ wählen und die genannte Datei kopieren |

Für Windows nennt das Blatt WSL als Ausweg. Dort werden Git und die Anmeldung bei GitHub ein zweites Mal eingerichtet und das Repository ein zweites Mal geklont. Der Klon gehört in das Ubuntu-Dateisystem, nicht unter `/mnt/c/`.

## Prüfungsrelevant

- Ein Coding Agent verbindet ein Sprachmodell mit Werkzeugen, die im Projekt lesen, ausführen und schreiben.
- Werkzeug und Modell sind getrennt, opencode arbeitet mit verschiedenen Anbietern.
- Der Agent arbeitet im Verzeichnis, in dem er gestartet wird, und liest dort `AGENTS.md`.
- Was der Agent liest und ausgibt, geht an den Anbieter, und was veröffentlicht wird, wird vorher geprüft.
- Ein Transkript ist ein Beleg, und ein Beleg enthält mehr, als der erste Blick zeigt.

## Quelle

- Übungsblatt: <https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ue04-coding-agent/> (`02_uebungen/ue04-coding-agent/seite.html`), Abschnitte „Worum es geht“ bis „Ausweg unter Windows: WSL“.
- Repository: `03_repo_material/thm_wk-1208_softwaretechnik-uebungen/ue04/_vorlage/einrichtung.md`, `AGENTS.md`.
- Vorlesung: [[v90-03-coding-agents|Coding Agents]].
