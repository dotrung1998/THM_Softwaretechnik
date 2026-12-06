---
title: "Übung 2 — Die Aufgaben im Wortlaut"
chapter: "ue02 · Aufgaben"
kind: uebung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ue02-projektmodell/ · 02_uebungen/ue02-projektmodell/seite.html"
tags: [uebung/ue02, thema/projektmodell, thema/markdown]
updated: 2026-12-06
---

# Die Aufgaben im Wortlaut

> [!note] Worum es geht
> Alle Aufgaben beziehen sich auf einen Fall. Aufgabe 0 richtet Branch und Verzeichnis ein. Aufgabe 1 und 2 füllen die ersten beiden Dateien. Aufgabe 3 entwirft die Gliederung der Spezifikation. Aufgabe 4 reicht ein. Aufgabe 5 ist die Zugabe.

## Der Fall

Sie haben mit Kommilitoninnen und Kommilitonen eine kleine Firma für Softwareentwicklung und Beratung gegründet. Ihr erster Kunde ist die THM.

Die Hochschule möchte eine Software zur Planung und Vereinbarung von Terminen. Lehrende bieten Sprechstunden und Prüfungstermine an, Studierende buchen sie, und die Sekretariate behalten den Überblick. Bisher erfolgt die Vereinbarung per E-Mail, über Listen an der Bürotür oder mit Werkzeugen wie dem DFN-Terminplaner oder Doodle.

Die neue Software soll über das Hochschulkonto bedienbar sein. In einer ersten Ausbaustufe stellt sie Termine als iCal-Datei zum Herunterladen bereit. Eine Integration in die Kalender der Beteiligten kann später folgen. Zudem soll das System eine Programmierschnittstelle erhalten, über welche es sich auch durch KI-Agenten steuern lässt.

## Aufgabe 0 — Vorbereiten

Rechner und Browser, 10 Minuten.

1. Fork und Rechner auf den neuen Stand bringen, wie in Übung 1 unter „Vor der nächsten Übung“ beschrieben: Sync fork im Browser, danach lokal `git switch main` und `git pull`. Anschließend gibt es das Verzeichnis `ue02/`.
2. Einen eigenen Branch anlegen:

   ```bash
   $ git switch -c ue02-mmustermann
   ```

3. Das Verzeichnis `ue02/_vorlage` nach `ue02/mmustermann` kopieren:

   ```bash
   $ cp -r ue02/_vorlage ue02/mmustermann
   ```

In `ue02/mmustermann/` liegen danach `notiz.md` und `spezifikation.md`. Die dritte Datei, `phasenplan.md`, entsteht erst in Aufgabe 2.

> [!tip] Warum der Branch erst nach dem Pull
> Ein neuer Branch beginnt bei dem Commit, auf dem Sie gerade stehen. Wer vor `git pull` abzweigt, hat auf dem Branch das Verzeichnis `ue02/` nicht und arbeitet von Beginn an auf einem veralteten Stand.

**Abgabe:** Branch `ue02-<benutzername>` mit dem kopierten Verzeichnis.

## Aufgabe 1 — Eine Notiz in Markdown

Allein, auf dem Rechner, 15 Minuten. Die Datei `ue02/mmustermann/notiz.md` liegt unformatiert im Verzeichnis. Sie soll in Form gebracht werden, ohne am Inhalt etwas zu ändern.

1. Die Datei öffnen und daneben die Vorschau (Open Preview to the Side).
2. Eine Überschrift der ersten Ebene setzen und mit Überschriften der zweiten Ebene in die vier Teile gliedern.
3. Aus dem, was heute benutzt wird, eine Aufzählung machen, die beiden Werkzeuge im Netz als Unterpunkte.
4. Aus den nächsten Schritten eine nummerierte Liste machen.
5. Aus den offenen Punkten eine Tabelle mit drei Spalten machen.
6. Die beiden Werkzeuge als Links setzen, die Dateinamen als Code, den Satz der THM als Zitat. Den einen Satz, auf den es ankommt, fett hervorheben.
7. Den Kommentar am Kopf der Datei löschen und in der Vorschau prüfen, ob alles erscheint wie beabsichtigt.
8. Die Notiz als Commit festhalten:

   ```bash
   $ git add ue02/mmustermann/notiz.md
   $ git commit -m "Gesprächsnotiz für mmustermann in Form bringen"
   ```

`spezifikation.md` bleibt dabei unter Changes stehen und wird erst später committet.

**Abgabe:** `notiz.md` in Form gebracht, ein Commit.

## Aufgabe 2 — Der Phasenplan

Allein, im Browser, 20 Minuten. Im Stapel liegen Tätigkeiten aus dem Projekt „Terminplaner“.

1. Jede Tätigkeit der Phase zuordnen, in welcher sie nach dem Projektmodell ihren Schwerpunkt hat. Ziehen oder erst die Karte und dann die Phase anklicken.
2. Bei jeder Phase eintragen, welches Ergebnis an ihrem Ende steht.
3. Bei unsicheren Karten das Fragezeichen anklicken. Die markierten Karten erscheinen im gelben Kasten. Dort zu jeder in einem Satz festhalten, was abgewogen wurde.
4. Den GitHub-Benutzernamen eintragen und `phasenplan.md` herunterladen.
5. Die Datei in `ue02/mmustermann/` legen.

Der Browser merkt sich den Stand, die Seite lässt sich zwischendurch schließen. Eine Auswertung erfolgt dort nicht, die Zuordnungen werden in der Übung gemeinsam verglichen.

**Abgabe:** `phasenplan.md` im eigenen Verzeichnis.

## Aufgabe 3 — Was gehört in eine Spezifikation?

Allein oder in einer Gruppe bis vier Personen, ohne Hilfsmittel, 30 Minuten. Die THM hat entschieden: Ihre Firma erstellt zunächst nur die Spezifikation des Terminplaners. Konstruktion und Implementierung übernimmt danach ein Entwicklerteam der Hochschule, das bei keinem Gespräch dabei war und ausschließlich auf das Dokument angewiesen ist.

Ohne Hilfsmittel heißt: kein Lehrbuch, keine Suche im Netz, kein Sprachmodell und keine Folien der kommenden Vorlesungen.

1. **Allein, 5 Minuten.** Notieren, was das Entwicklerteam wissen muss, um den Terminplaner zu bauen, ohne nachzufragen.
2. **Gliederung.** In der Gruppe die Notizen zusammenlegen, Abschnitte und Unterabschnitte in einer begründbaren Reihenfolge bilden.
3. **Ein Beispiel je Abschnitt.** Zu jedem Abschnitt an einem Beispiel aus dem Terminplaner zeigen, wie der Sachverhalt dort festgehalten wird, als Text, Tabelle, Liste oder beschriebene Skizze. Zwei bis drei Zeilen genügen.
4. **Festhalten.** Gliederung und Beispiele in `ue02/mmustermann/spezifikation.md` eintragen, die Abschnitte als Überschriften, das Beispiel darunter.
5. **Wer mitgearbeitet hat, steht im Kopf.** Dort die GitHub-Benutzernamen aller Beteiligten eintragen, auch bei Einzelarbeit nur den eigenen.

Eingereicht wird dennoch einzeln. In der Gruppe legt jedes Mitglied die gemeinsame Datei im eigenen Verzeichnis ab und stellt einen eigenen Pull Request.

Ein Richtig oder Falsch gibt es hier nicht. Die Vorlesung greift die Entwürfe wieder auf.

**Abgabe:** `spezifikation.md` mit Gliederung, einem Beispiel je Abschnitt und den Namen im Kopf.

## Aufgabe 4 — Einreichen

Rechner und Browser, 10 Minuten.

1. Nachsehen, was sich geändert hat:

   ```bash
   $ git status
   ```

   Unter Changes stehen `phasenplan.md` und `spezifikation.md`. Steht dort etwas anderes, etwa eine Datei aus `_vorlage`, wurde die Vorlage verändert statt der eigenen Kopie.

2. Commit anlegen:

   ```bash
   $ git add ue02/mmustermann
   $ git commit -m "Ergebnisse der Übung 2 für mmustermann"
   ```

3. Branch übertragen:

   ```bash
   $ git push -u origin ue02-mmustermann
   ```

4. Pull Request stellen. Im Fork auf Compare & pull request klicken, die Richtung prüfen (links Originalrepository mit `main` als base, rechts eigener Fork mit `ue02-mmustermann` als compare), als Titel „Übung 2: Ergebnisse von mmustermann“ angeben und Create pull request klicken.

**Abgabe:** der Pull Request mit beiden Commits.

## Aufgabe 5 — Zugabe: Rollen besetzen

Allein oder in einer Gruppe bis vier Personen, nach Bedarf. `ue02/_zugabe/rollen.md` nach `ue02/mmustermann/rollen.md` kopieren und in dieser Kopie arbeiten. Im Kopf die Benutzernamen aller Beteiligten eintragen.

1. **Der Kunde.** Die Vorlesung unterscheidet beim Kunden den Fachbereich, also den eigentlichen Auftraggeber, und den IT-Bereich. Beides für den Terminplaner an der THM eintragen und je in einem Satz begründen, woran es festgemacht wird.
2. **Das Projektteam.** Die Firma besteht aus vier Personen. Die Rollen Projektmanager, Projektleiter, Chefdesigner, Entwickler und Qualitätsbeauftragter besetzen. Da mindestens eine Person mehrere Rollen trägt, entscheiden, welche Rollen zusammengelegt und welche getrennt bleiben.
3. **Drei Situationen.** Zu jeder festhalten, wer entscheidet und wer davon erfahren muss:
   - Während der Implementierung wünscht sich ein Sekretariat zusätzlich eine Raumbuchung.
   - Der Systemtest zeigt, dass Benachrichtigungen bei vielen gleichzeitigen Buchungen erst nach Minuten ankommen.
   - Um den Einführungstermin zu halten, braucht das Projekt zwei weitere Entwickler.

Die Datei mit einem weiteren Commit in den Pull Request aufnehmen. Der Push genügt, der Pull Request folgt dem Branch:

```bash
$ git add ue02/mmustermann/rollen.md
$ git commit -m "Zugabe: Rollen für mmustermann"
$ git push
```

**Abgabe:** `rollen.md`, freiwillig.

## Markdown in Kürze

| Sie schreiben | Es erscheint |
| --- | --- |
| `# Titel` | Überschrift der ersten Ebene, eine je Datei |
| `## Abschnitt`, `### Unterabschnitt` | Überschriften der zweiten und dritten Ebene |
| `**wichtig**` | **wichtig** |
| `*betont*` | *betont* |
| `` `phasenplan.md` `` | `phasenplan.md`, für Dateinamen, Befehle, Code |
| `[THM](https://www.thm.de)` | [THM](https://www.thm.de) |
| `- Punkt` | Punkt einer Aufzählung, vier Leerzeichen eingerückt ergibt einen Unterpunkt |
| `1. Schritt` | Punkt einer nummerierten Liste, die Nummern setzt die Darstellung |
| `> Hinweis` | Zitat oder eingerückter Hinweis |
| `![Skizze](skizze.png)` | das Bild, der Text in eckigen Klammern beschreibt es |
| `<!-- Notiz -->` | nichts, ein Kommentar, der nur in der Datei steht |

Drei Regeln ersparen die meisten Überraschungen:

1. Eine Leerzeile trennt. Absätze, Listen, Tabellen und Überschriften brauchen davor und danach eine Leerzeile.
2. Nach dem Zeichen kommt ein Leerzeichen: `# Titel`, `- Punkt`, `1. Schritt`.
3. Die Vorschau zeigt, was ankommt. Nachsehen statt annehmen.

> [!tip] Warum Markdown und nicht Word
> Git kann bei reinem Text Zeile für Zeile zeigen, was sich geändert hat, und ein Pull Request lässt sich lesen und kommentieren. Bei einer Word- oder PDF-Datei sieht man nur, dass sie sich geändert hat. Sprachmodelle und Coding Agents arbeiten ebenfalls in Markdown.

## Quelle

- Übungsblatt: `02_uebungen/ue02-projektmodell/seite.html`, „Der Fall“, „Markdown in Kürze“, Aufgabe 0 bis 5
- Repository-Handout: `03_repo_material/thm_wk-1208_softwaretechnik-uebungen/ue02/README.md`, `_vorlage/notiz.md`, `_vorlage/spezifikation.md`
- Kursseite: <https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ue02-projektmodell/>

Siehe auch [[ue02-02-loesungsskizze|Lösungsskizze]], [[ue02-00-ueberblick|Überblick Übung 2]], [[v02-04-phasen-und-ergebnisse|Die sechs Phasen]].
