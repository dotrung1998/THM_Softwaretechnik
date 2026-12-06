---
title: "Übung 5 — Aufgaben"
chapter: "ue05 · Aufgaben"
kind: uebung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ue05-skills-werkzeuge/ · 02_uebungen/ue05-skills-werkzeuge/seite.html"
tags: [uebung/ue05, thema/skills, thema/opencode]
updated: 2026-12-06
---

# Übung 5 — Aufgaben

> [!note] Worum es geht
> Erst wird ein Skill geschrieben, eingerichtet und erprobt, dann baut er das Steckbrief-Verzeichnis aus der Vorlesung, und zuletzt bekommt ein eigener Agent ein Werkzeug. Jede Aufgabe schließt mit Kontrollfragen zur Selbstkontrolle.

## Aufgabe 0 — Vorbereiten

Zuerst den Fork und den Rechner auf den neuen Stand bringen, wie in Übungsblatt 1 unter „Vor der nächsten Übung“ beschrieben: Sync fork im Browser, danach lokal `git switch main` und `git pull`. Unter `ue01/steckbriefe/` liegen dann die Steckbriefe aller, die in Aufgabe 2 gebraucht werden.

Dann einen eigenen Branch anlegen, mit dem eigenen GitHub-Benutzernamen in Kleinbuchstaben anstelle von `mmustermann`:

```bash
git switch -c ue05-mmustermann
```

In VS Code geht das über den Branchnamen unten links, `Create new branch…` und `ue05-mmustermann`.

Im Übungsrepository entsteht alles in `ue05/mmustermann/`. Das Verzeichnis wird in Aufgabe 1 mit der ersten Datei angelegt.

> [!tip] Wozu der Branch, wenn nichts eingereicht wird
> `main` des Forks folgt allein dem Stand des Originalrepositorys, nur so lässt er sich vor der nächsten Übung abgleichen. Zudem verlangt die AGENTS.md des Übungsrepositorys vom Agenten, auf `main` nichts zu ändern. Auf dem Branch lässt sich dagegen lokal committen, ohne Push bleibt alles auf dem eigenen Rechner, und jeder frühere Stand ist wiederherstellbar, wenn der Agent etwas verdirbt.

## Skills in Kürze

### Was ein Skill ist

Ein Skill ist ein Verzeichnis mit einer Datei `SKILL.md`. Darin steht in gewöhnlichem Markdown, was ein Agent für eine bestimmte Art von Aufgabe wissen und wie er vorgehen soll. Neben der `SKILL.md` dürfen weitere Dateien liegen, auf die sie verweist: Skripte (`scripts/`), Nachschlagetexte (`references/`), Vorlagen und Bilder (`assets/`).

Das Format heißt Agent Skills, stammt von Anthropic, ist offen beschrieben unter <https://agentskills.io> und wird inzwischen von vielen Agenten gelesen, unter anderem von opencode, Claude Code, Codex und GitHub Copilot.

### Wie ein Skill in den Kontext kommt

Ein Skill geht mit dem begrenzten Kontextfenster sparsam um, weil er in Stufen geladen wird:

1. Beim Start liest der Agent von jedem Skill nur Name und Beschreibung, einige Dutzend Wörter. Sie gehen mit jeder Anfrage an das Modell.
2. Passt eine Aufgabe zur Beschreibung, lädt das Modell den Skill. Der Text der `SKILL.md` kommt in den Kontext. In opencode erscheint das als Aufruf des Werkzeugs `skill`.
3. Weitere Dateien des Skills liest der Agent erst, wenn die `SKILL.md` ihn dorthin schickt.

Daraus folgt der Unterschied zu den beiden anderen Mitteln aus der Vorlesung:

| Mittel | Was es ist | Wann es im Kontext steht |
| --- | --- | --- |
| AGENTS.md | Anweisungen für dieses eine Repository | ganz, bei jeder Anfrage |
| Skill | Wissen und Vorgehen für eine Art von Aufgabe | Name und Beschreibung bei jeder Anfrage, der Rest erst, wenn die Aufgabe passt |
| Werkzeug | Code, den der Agent aufrufen kann | Name, Beschreibung und Parameter bei jeder Anfrage, ausgeführt wird es außerhalb des Modells |

### Wie eine SKILL.md aufgebaut ist

Die Datei beginnt mit einem Kopf zwischen zwei Zeilen `---` (Frontmatter), darunter folgt die Anleitung:

```markdown
---
name: commit-nachricht
description: Formuliert Commit-Nachrichten für das Übungsrepository der
  Veranstaltung Softwaretechnik. Verwenden, wenn ein Commit angelegt oder
  eine Commit-Nachricht vorgeschlagen, geprüft oder verbessert werden soll.
---

# Commit-Nachrichten im Übungsrepository

## Regeln

- Eine Zeile, höchstens 60 Zeichen, auf Deutsch, ohne Punkt am Ende.
- Die Nachricht nennt den Gegenstand der Änderung und endet mit dem Verb
  im Infinitiv: „Steckbrief für mmustermann anlegen“.
- Allgemeine Nachrichten wie „Dateien geändert“ oder „Update“ sind nicht
  zulässig: An ihnen lässt sich nicht ablesen, was im Commit steht.
- Der GitHub-Benutzername der Person steht in der Nachricht.

## Vorgehen

1. Mit `git diff --staged` nachsehen, was im Commit steht.
2. Steht dort mehr als ein Anliegen, darauf hinweisen und vorschlagen,
   den Commit zu teilen.
3. Die Nachricht vorschlagen und erst nach Zustimmung committen.
```

- `name` ist der Name des Skills, Kleinbuchstaben, Ziffern und Bindestriche, höchstens 64 Zeichen, und zwar genau so wie der Name des Verzeichnisses, in dem die `SKILL.md` liegt.
- `description` ist das Einzige, was das Modell vor dem Laden sieht, höchstens 1024 Zeichen. Daran entscheidet es, ob der Skill passt. Sie sagt deshalb beides: was der Skill leistet und wann er zu verwenden ist, mit den Wörtern, die in einer passenden Bitte vorkommen. „Hilft bei Commits.“ genügt dafür nicht.
- Die Anleitung darunter ist frei. Bewährt haben sich klare Regeln, ein Vorgehen in Schritten, Beispiele und was der Agent lassen soll. Als Richtwert nennt die Spezifikation höchstens 500 Zeilen.

### Wo Skills liegen

Jeder Agent sucht Skills in einem persönlichen Verzeichnis, das für alle Projekte gilt, und in einem des Projekts, das mit dem Repository weitergegeben wird.

| Agent | Persönlich | Im Projekt |
| --- | --- | --- |
| opencode | `~/.config/opencode/skills/`, zudem `~/.agents/skills/` und `~/.claude/skills/` | `.opencode/skills/`, zudem `.agents/skills/` und `.claude/skills/` |
| Codex | `~/.agents/skills/` | `.agents/skills/` |
| GitHub Copilot | `~/.copilot/skills/` oder `~/.agents/skills/` | `.github/skills/`, zudem `.agents/skills/` und `.claude/skills/` |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |

`~` steht für das Benutzerverzeichnis. Für die Übung genügt eine Regel: `~/.agents/skills/` lesen alle außer Claude Code, wer mit Claude Code arbeitet, nimmt `~/.claude/skills/`. Maßgeblich ist die Dokumentation des eigenen Agenten, die Tabelle gibt den Stand vom November 2026 wieder.

### Wie ein Skill ausgelöst wird

Im Normalfall von selbst: Das Modell lädt ihn, wenn die Aufgabe zur Beschreibung passt. Ausdrücklich verlangen geht auch, in opencode mit `@thm-cd`, in Codex mit `$thm-cd`, in Claude Code und GitHub Copilot mit `/thm-cd` am Anfang der Eingabe.

> [!warning] Ein fremder Skill ist eine fremde Anweisung
> Was in einer `SKILL.md` steht, befolgt der Agent, und ein Skill kann Skripte mitbringen, die er ausführt. Nur Skills einrichten, deren Herkunft man kennt, und sie vorher lesen, wie jedes Programm, das man installiert.

## Aufgabe 1 — Ein Skill für das Corporate Design der THM

Die THM hat ein Corporate Design, seine Farben stehen im CD-Manual (3. Auflage, Januar 2019, <https://go.thm.de/cd>):

| Farbe | Hex | RGB | Rolle |
| --- | --- | --- | --- |
| THM Grün | `#80BA24` | 128 / 186 / 36 | Hauptfarbe |
| THM Grau | `#4A5C66` | 74 / 92 / 102 | Hauptfarbe |
| THM Rot | `#9C132E` | 156 / 19 / 46 | Sekundärfarbe |
| THM Gelb | `#F4AA00` | 244 / 170 / 0 | Sekundärfarbe |
| THM Hellblau | `#00B8E4` | 0 / 184 / 228 | Sekundärfarbe |
| THM Blau | `#002878` | 0 / 40 / 120 | Sekundärfarbe |

Die beiden Hauptfarben prägen das Erscheinungsbild. Die Sekundärfarben dienen der Hervorhebung besonders wichtiger Informationen und sind für Infografiken vorgesehen. Für Webseiten kommt eine Regel der Lesbarkeit hinzu: THM Grün ist auf Weiß zu hell für Fließtext (Kontrast rund 2,3 : 1, als Untergrenze gelten 4,5 : 1), THM Grau trägt ihn dagegen gut (rund 7 : 1).

Ein Sprachmodell kennt diese Werte nicht verlässlich. Sie werden ihm deshalb als Skill mitgegeben, so dass er sie von selbst heranzieht, sobald eine Aufgabe nach dem Corporate Design der THM verlangt.

1. **Vorher fragen.** opencode im Wurzelverzeichnis des Klons starten und fragen: „Welche Farben schreibt das Corporate Design der THM vor? Nenne die Hex-Werte.“ Die Antwort mit der Tabelle vergleichen: Was stimmt, was ist geraten, und woran hätte man das ohne die Tabelle erkannt? Danach mit `/exit` beenden.
2. **Den Skill schreiben.** Die Datei `ue05/mmustermann/thm-cd/SKILL.md` anlegen und die erste Fassung selbst schreiben, ohne Agenten. Der Skill heißt `thm-cd`. Was hineingehört, entscheidet man selbst, geleitet von diesen Fragen: Wann soll der Skill greifen, welche Wörter fallen in einer passenden Bitte? Was braucht der Agent, um nicht zu raten? Wofür steht welche Farbe, welche Kombination ist ausgeschlossen? In welcher Form sollen die Farben in die Seite, damit sie an einer Stelle stehen und sich prüfen lassen? Was soll der Agent lassen, denn ein Modell greift gern zu Verläufen, Schatten und weiteren Farbtönen.
3. **Den Skill einrichten.** Der Agent sucht Skills nicht im Verzeichnis im Übungsrepository, sondern im persönlichen Skill-Verzeichnis. Mit Claude Code steht in beiden Befehlen `~/.claude/skills/` statt `~/.agents/skills/`:

   ```bash
   mkdir -p ~/.agents/skills/thm-cd
   cp ue05/mmustermann/thm-cd/SKILL.md ~/.agents/skills/thm-cd/
   ```

   Die Fassung im eigenen Verzeichnis ist die Quelle, die im persönlichen Verzeichnis die eingerichtete Kopie. Nach jeder Änderung den zweiten Befehl wiederholen und eine neue Sitzung beginnen.
4. **Prüfen, ob der Agent den Skill kennt.** opencode neu starten und fragen: „Welche Skills stehen dir zur Verfügung?“ In der Antwort sollte `thm-cd` mit der eigenen Beschreibung stehen.
5. **Nachher fragen.** Dieselbe Frage wie in Schritt 1. Lädt der Agent den Skill, ehe er antwortet? Stimmen die Werte jetzt?
6. **Erproben, ob der Skill von selbst greift.** Der folgende Prompt nennt den Skill nicht: „Erzeuge ue05/mmustermann/farbprobe.html (mein Benutzername ist mmustermann): eine Seite mit Überschrift, einem Absatz, einem Link, einer Schaltfläche und einer Tabelle im Corporate Design der THM. Nur diese eine Datei, ohne Bibliotheken aus dem Netz.“ Danach die Seite im Browser und die Datei in VS Code öffnen, mit Edit → Find nach `#` suchen: Kommen nur Farbwerte vor, die der Skill nennt? Steht der Text in einer Farbe, die sich lesen lässt? Hat der Agent etwas getan, was der Skill ausschließen sollte?
7. **Nachschärfen.** Die `SKILL.md` dort verbessern, wo das Ergebnis von der Absicht abweicht, erneut kopieren und Schritt 6 in einer neuen Sitzung wiederholen. Zwei Durchgänge genügen.
8. **Festhalten.** Einen Commit anlegen, übertragen wird er nicht:

   ```bash
   git add ue05/mmustermann
   git commit -m "Skill thm-cd mit Farbprobe für mmustermann anlegen"
   ```

> [!tip] Wenn der Skill nicht erscheint
> Die Datei heißt genau `SKILL.md` in Großbuchstaben und liegt in einem Verzeichnis `thm-cd/`, nicht unmittelbar in `skills/`. Der Kopf beginnt in der ersten Zeile mit `---` und endet mit einer Zeile `---`, `name` lautet wie das Verzeichnis. Die Kopie liegt im Verzeichnis, das der Agent liest, `ls ~/.agents/skills/thm-cd` zeigt es. Der Agent wurde nach dem Kopieren neu gestartet. Greift er trotzdem nicht von selbst, liegt es an der `description`, zur Gegenprobe den Skill ausdrücklich verlangen.

## Aufgabe 2 — Das Steckbrief-Verzeichnis im Corporate Design

In der Vorlesung hat opencode aus den Steckbriefen der Übung 1 ein Verzeichnis als Webseite erzeugt. Dieses Verzeichnis wird nun selbst gebaut, mit einer Anforderung mehr: Es soll im Corporate Design der THM erscheinen, und zwar deshalb, weil der Agent den Skill verwendet, nicht weil die Farbwerte im Auftrag stehen.

Der Auftrag aus der Vorlesung, mit dem Pfad dieser Übung:

```text
Ziel: Erzeuge aus ue01/steckbriefe/ die Seite ue05/mmustermann/steckbriefe.html
(mein Benutzername ist mmustermann): eine durchsuchbare Liste der
Benutzernamen, daneben der gewählte Steckbrief mit Link aufs GitHub-Profil.

Rahmen: Nur diese eine Datei, die Steckbriefe darin eingebettet, ohne
Bibliotheken aus dem Netz; ändere nichts an den Steckbriefen.

Fertig, wenn: jeder Steckbrief genau einmal in der Liste steht, ohne Vorlage
und Beispiel, die Suche nach Benutzername und Studiengang filtert und die
Seite ohne Fehler im Browser öffnet.
```

1. **Den Auftrag ergänzen.** Den Auftrag in einen Editor kopieren und um das Corporate Design ergänzen. Überlegen, an welche der drei Stellen die Ergänzung gehört, und vor allem, wie sich „sieht nach THM aus“ unter „Fertig, wenn“ so fassen lässt, dass der Agent es selbst prüfen kann. Farbwerte stehen nicht im Auftrag.
2. **Planen lassen.** opencode im Wurzelverzeichnis starten, mit `Umschalt + Tab` in den Modus Plan schalten und den Auftrag abschicken. Den Plan lesen: Hat der Agent den Skill geladen? Nennt er, welche Farbe wofür steht? Was er falsch verstanden hat, jetzt korrigieren, nicht nach dem Bauen.
3. **Bauen lassen.** Mit `Umschalt + Tab` nach Build schalten und den Plan umsetzen lassen. Fragt der Agent, ob er einen Befehl ausführen darf, den Befehl lesen, ehe man zustimmt.
4. **Prüfen.** Dem Bericht des Agenten nicht ungeprüft glauben. Die Seite per Doppelklick im Browser öffnen: Steht der eigene Steckbrief in der Liste, fehlen Vorlage und Beispiel, filtert die Suche? In der Datei nach `#` suchen: Kommen nur Farbwerte des Skills vor? Mit `git status` nachsehen, was sich geändert hat, neu sein darf allein `ue05/mmustermann/steckbriefe.html`.
5. **Nachbessern, und zwar an der richtigen Stelle.** Weicht das Ergebnis ab, zuerst fragen, woran es liegt: am Auftrag, am Skill oder am Agenten? Eine falsche Farbe wird nicht von Hand in der Seite geändert. Fehlt die Regel im Skill, dort ergänzen, erneut einrichten und die Seite in einer neuen Sitzung überarbeiten lassen.
6. **Festhalten.** Einen Commit anlegen, auch er bleibt lokal.

## Aufgabe 3 — Ein eigener Agent und sein Werkzeugkasten

In der Demo The Counting Agents aus der Vorlesung hatte jeder Agent seine Aufgabe und seinen Werkzeugkasten. Ein solcher Agent ist eine Textdatei: oben ein Kopf mit den Einstellungen, darunter der Prompt in normalem Deutsch. opencode kennt dieselbe Form. Es entsteht ein Primzahl-Prüfer wie der der Demo, erst ohne Werkzeug, dann mit einem, und dazwischen wird verglichen.

1. **Die Agentendatei anlegen**, im Klon des Übungsrepositorys auf dem Branch dieser Übung:

   ```bash
   mkdir -p ue05/mmustermann/.opencode/agents
   ```

   Die Datei ist `ue05/mmustermann/.opencode/agents/primzahl.md`. Den Kopf übernimmt man so:

   ```markdown
   ---
   description: Prüft, ob eine Zahl eine Primzahl ist
   mode: primary
   permissions:
     - action: "*"
       resource: "*"
       effect: deny
   ---
   ```

   `description` sagt, wozu der Agent da ist. `mode: primary` macht ihn wählbar wie Plan und Build. `permissions` ist sein Werkzeugkasten als Liste von Regeln, passen mehrere, gilt die letzte. Hier steht eine einzige: alles ist verweigert. Der Agent kann damit weder Dateien lesen oder ändern noch Befehle ausführen. Ein Modell nennt der Kopf nicht, der Agent rechnet mit dem Modell, das in opencode gewählt ist.
2. **Den Prompt schreiben**, von Hand und in der Anrede „du“. Drei Teile genügen: wer der Agent ist, was er mit einer Zahl tut und wie seine Antwort aussieht, etwa eine Zeile wie `7 ✓ prim` oder `8 ✗ nicht prim`. Vorbild ist der Primzahl-Agent der Demo (`agents/prime.md`). Bus, Merken und Neustart braucht man nicht. Die knappe Form gilt nur für die Antwort auf eine Zahl, denn im nächsten Schritt wird dem Agenten auch eine Frage gestellt, und ein Prompt, der jede Erklärung verbietet, kann sie nicht beantworten.
3. **Den Agenten ohne Werkzeug fragen.** opencode im Verzeichnis `ue05/mmustermann/` starten, nur von dort findet es die Agentendatei. Mit `Umschalt + Tab` weiter schalten, bis unter dem Eingabefeld `Primzahl` steht. Nacheinander eingeben: `91`, `97`, `8633`, `2147483647`, `10967535067`, die Antworten notieren. Danach fragen: „Welche Werkzeuge hast du? Nenne nur die Namen.“ Dieselbe Frage dem Agenten Build stellen und vergleichen. Leer muss die Liste nicht sein, nennt er `skill`, kann man ihn bitten, den eigenen Skill `thm-cd` zu laden.
4. **Dem Agenten ein Werkzeug geben.** opencode beenden und im Kopf unter der vorhandenen Regel eine zweite ergänzen:

   ```markdown
   permissions:
     - action: "*"
       resource: "*"
       effect: deny
     - action: shell
       resource: "*"
       effect: ask
   ```

   Die Shell ist damit erlaubt, allerdings nur auf Nachfrage (`ask`). Im Prompt kommt ein Satz dazu, wann der Agent sie benutzt, etwa: „Hast du ein Werkzeug, mit dem sich rechnen lässt, rechnest du nach, statt zu schätzen.“
5. **Den Agenten mit Werkzeug fragen.** opencode erneut starten, `Primzahl` wählen und dieselben fünf Zahlen eingeben. Der Agent will nun einen Befehl ausführen, opencode fragt vorher. Den Befehl lesen, bevor man zustimmt, das Modell hat ihn selbst geschrieben. Bei einer der Zahlen ablehnen und zusehen, was der Agent dann tut.
6. **Vergleichen.** Für beide Fassungen festhalten: Wer hat entschieden, ob die Zahl prim ist? Woran ist zu erkennen, ob gerechnet oder geschätzt wurde? Wie viele Schritte brauchte der Agent bis zur Antwort? Was könnte der Agent mit seinem Werkzeugkasten außerdem tun?
7. **Ein eigenes Werkzeug entwerfen, auf Papier.** Die Shell ist ein allgemeines Werkzeug, wer sie hat, kann fast alles. Die Demo gibt ihren Agenten deshalb eigene, enge Werkzeuge. Entworfen wird ein Werkzeug, das eine Zahl prüft, gerade, ungerade, Primzahl. Bauen muss man es nicht. Leitfragen: Ein Werkzeug oder mehrere? Eine Zahl oder viele? Was kommt zurück? Wie heißen Werkzeug und Beschreibung? Was gilt für 1, für 0, für negative Zahlen, für 2,5?
8. **Festhalten.** Nach dem Beenden von opencode zurück ins Hauptverzeichnis wechseln und committen, auch dieser Commit bleibt lokal:

   ```bash
   cd ../..
   git add ue05/mmustermann
   git commit -m "Primzahl-Agent für mmustermann anlegen"
   ```

> [!tip] Zu Hause vertiefen
> Den Skill ausbauen und Einzelheiten nach `references/` auslagern, die Spezifikation von Agent Skills und die Dokumentation von opencode, Claude Code, Codex und GitHub Copilot lesen, den Kopf einer Agentendatei mit eigenen Modellen und Regeln für einzelne Dateien nachlesen, die Demo The Counting Agents im Repository `carstenlucke/schnupper` unter `the-counting-agents/` ansehen.

## Prüfungsrelevant

- Die zwei Erweiterungen eines Agenten unterscheiden: Skill ist Text und ändert, was der Agent weiß, Werkzeug ist Code und ändert, was er kann.
- Die drei Stufen des Ladens nennen und begründen, warum der Skill den Kontext spart.
- Die Felder `name` und `description` einer `SKILL.md` erklären, besonders die Rolle der `description` für das Auslösen.
- `effect: deny` gegen einen Satz im Prompt abgrenzen: Was nicht geschehen darf, gehört in den Werkzeugkasten.
- Begründen, warum ein Werkzeugaufruf mindestens eine weitere Anfrage an das Modell kostet.

## Quelle

- Übungsblatt: `02_uebungen/ue05-skills-werkzeuge/seite.html`
- Handout: `03_repo_material/thm_wk-1208_softwaretechnik-uebungen/ue05/README.md`
- Kursseite: <https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ue05-skills-werkzeuge/>

Zurück zur Übersicht: [[ue05-00-ueberblick]]
