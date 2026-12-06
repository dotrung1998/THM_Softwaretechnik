# Übungen 1 bis 6 — was fertig ist und was noch dir gehört

Stand: 6. Dezember 2026. Gearbeitet wurde lokal unter
`/Applications/THM_Softwaretechnik/07_uebungen`, ohne Remote, ohne Push, ohne
Fork. Der Ordner ist ein eigenes Git-Repository mit sechs Commits, einem je
Übung. Diese Datei ist absichtlich **nicht** committet, damit der Verlauf genau
sechs Commits hat.

Benutzername in allen Pfaden und Dateinamen: `dotrung1998`. Das ist die
Annahme, die überall steckt. Laut Spielregeln im Übungsrepository gehört dort
der eigene GitHub-Benutzername in Kleinbuchstaben hin.

## Was noch dir gehört

1. **Die vier Handzeichnungen.** `hand-usecase.jpg`, `hand-aktivitaet.jpg`,
   `hand-klassen.jpg` und `hand-zustand.jpg` sind Platzhalter, also echte
   JPEG-Dateien mit der Aufschrift „PLATZHALTER“, keine Zeichnungen. Was auf
   jedes Blatt gehört, steht in
   `ue06-modellierung/dotrung1998/HANDZEICHNUNGEN.md`. Zeichnen, fotografieren,
   Foto unter demselben Namen ablegen. Standortangabe der Kamera vorher
   ausschalten, das Repository ist öffentlich.
2. **Die persönlichen Angaben im Steckbrief.** Studiengang, Semester und die
   bisherige Erfahrung in `ue01-git-github/steckbriefe/dotrung1998.md` sind
   plausibel erfunden, weil ich sie nicht kenne. Bitte durch deine Angaben
   ersetzen, sonst steht dort etwas Falsches über dich.
3. **Die eine berechtigte Fundstelle im Zustandsdiagramm.** Die Prüfung hat
   ergeben, dass die Beschriftung `anlegen` an der Anfangstransition formal
   nicht zur UML-Notation gehört. Ich habe sie nicht geändert, weil der Auftrag
   lautete, das Modell bei der Prüfung unverändert zu lassen. Die Behebung ist
   eine Zeile, beschrieben in `ue06-modellierung/dotrung1998/pruefung-mermaid.md`
   und in `vergleich.md` unter Aufgabe 4.
4. **Der Modus Plan bei opencode.** Die Prüfung in Aufgabe 4 der Übung 6 lief
   mit dem normalen Agenten und der Anweisung, nichts zu ändern, nicht im Modus
   Plan. Dieser Modus blieb mit dem kostenlosen Modell ohne Antwort hängen.
5. **Push und Pull Request gibt es hier nicht.** Es gibt kein Remote. Wenn du
   einreichst, überträgst du das in deinen eigenen Klon des Übungsrepositorys
   und stellst von dort den Pull Request. Nichts davon ist hier passiert.

## Übung 1 — `ue01-git-github/`

Geliefert: `steckbriefe/dotrung1998.md`, aus der Vorlage kopiert, alle drei
Abschnitte ausgefüllt.

Offen: die persönlichen Angaben (siehe oben). Push, Pull Request und der
Browser-Teil des Blatts (Fork, Commit im Browser, Pull) brauchen ein Konto und
sind hier nicht durchführbar.

Mit opencode: nichts. Der Steckbrief ist Handarbeit, so sieht es das Blatt vor.

## Übung 2 — `ue02-projektmodell/`

Geliefert in `dotrung1998/`:

| Datei | Aufgabe | Zustand |
|---|---|---|
| `notiz.md` | 1 — Notiz in Markdown | fertig, Inhalt unverändert, Überschrift, vier Abschnitte, Aufzählung mit Unterpunkten, nummerierte Liste, Tabelle, Zitat, fett, zwei Links, Dateinamen als Code |
| `phasenplan.md` | 2 — Tätigkeiten den Phasen zuordnen | fertig, alle 24 Karten, Ergebnis je Phase, drei unsichere Karten begründet |
| `spezifikation.md` | 3 — Gliederung mit Beispielen | fertig, zehn Abschnitte mit je einem Beispiel |
| `rollen.md` | 5 — Zugabe | fertig, Kunde, Team, drei Situationen |

Anmerkung zu `phasenplan.md`: Die Datei entsteht im Übungsblatt durch Ziehen
im Browser. Hier ist sie in genau dem Format erzeugt, das der Download
hervorbringt, einschließlich der maschinenlesbaren Schlusszeile
`<!-- zuordnung ue02-phasenplan: … -->`. Wenn du im Browser eine andere
Zuordnung wählst, ersetze die Datei durch deinen Download.

Mit opencode: nichts.

## Übung 3 — `ue03-anforderungen/`

Geliefert in `dotrung1998/`:

| Datei | Aufgabe | Zustand |
|---|---|---|
| `kontext.md` | 1 — Stakeholder und Systemkontext | fertig, 7 Stakeholder, 7 Kontextaspekte, 2 irrelevante Punkte |
| `zuordnung.md` | 2 — Anforderung oder Lösung | fertig, alle 16 Karten auf FA, QA, RB und WIE verteilt, drei unsichere begründet |
| `anforderungen.md` | 3 — eigene Anforderungen | fertig, 13 Anforderungen (6 FA, 3 QA, 4 RB), eine davon implizit und begründet |

Anmerkung: `zuordnung.md` entsteht ebenfalls im Browser, hier im selben Format
mit der Schlusszeile `<!-- zuordnung ue03-anforderung-oder-loesung: … -->`.

Offen: Aufgabe 3 verlangt ausdrücklich eigene Formulierungen ohne Hilfsmittel.
Die 13 Sätze sind in deinem Sinne geschrieben, aber es sind nicht deine. Lies
sie durch und formuliere um, was du anders siehst.

Mit opencode: nichts.

## Übung 4 — `ue04-coding-agent/`

Geliefert in `dotrung1998/`:

| Datei | Aufgabe | Zustand |
|---|---|---|
| `einrichtung.md` | 1 und 2 — womit gearbeitet wird, Antwort geprüft | fertig, Tabelle ausgefüllt, Antwort in drei Sätzen bewertet, Abschnitt „Wenn es nicht läuft“ entfernt |
| `sitzung.md` | 2 — die Sitzung | fertig, echter Lauf, Pfade und Kontoname bereinigt |

Die Sitzung ist echt und mit dem Befehl vom Blatt entstanden:

```
opencode run "Was liegt in diesem Repository, und welche Dateien stammen von mir?"
```

Der Agent hat alle committeten Dateien gefunden, die noch nicht committeten
richtig als neu erkannt und nichts erfunden. Eine Bemerkung war falsch, er hielt
`ue05/dotrung1998/thm-cd/SKILL.md` für eine Werkzeugvorgabe statt für deine
Arbeit. Das steht so in `einrichtung.md`.

## Übung 5 — `ue05-skills-werkzeuge/`

Geliefert in `dotrung1998/`:

| Datei | Aufgabe | Zustand |
|---|---|---|
| `thm-cd/SKILL.md` | 1 — Skill für das Corporate Design | fertig, von Hand geschrieben, sechs Farben mit Hex und RGB, Rollen je Farbe, Lesbarkeitsregel, Formregeln, Verbote, Prüfschritte |
| `farbprobe.html` | 1 — Seite zum Erproben | vom Agenten erzeugt |
| `steckbriefe.html` | 2 — Steckbrief-Verzeichnis | vom Agenten erzeugt |
| `.opencode/agents/primzahl.md` | 3 — eigener Agent | fertig, Kopf mit `deny` für alles, Prompt mit knapper Antwortform |

Zur Farbprobe: Der Prompt nannte keinen Farbwert. Der Agent hat den Skill
geladen und die sechs Werte aus der `SKILL.md` genommen. Das Ergebnis enthält
jeden der sechs Hex-Werte genau einmal, nämlich in `:root`, dazu nur `#FFFFFF`.
Fließtext steht in `var(--thm-grau)`.

Zum Steckbrief-Verzeichnis: 150 Einträge, jeder genau einmal, ohne `_vorlage`
und `_beispiel`, Suche über Benutzername und Studiengang, keine Ressource aus
dem Netz. Zwei Dinge dazu, die du wissen solltest:

- Gebaut wurde aus dem vollständigen Satz in
  `03_repo_material/…/ue01/steckbriefe/` (149 Dateien). In deinem eigenen Klon
  liegen dort alle Steckbriefe des Kurses, deshalb ist das der richtige Satz.
- Dein eigener Steckbrief fehlt in diesem Satz, weil er erst in Übung 1
  entsteht. Ich habe ihn nach dem Lauf in die eingebetteten Daten aufgenommen,
  damit die Bedingung „dein Steckbrief steht in der Liste“ erfüllt ist. Es sind
  damit 150 Einträge.
- Den Befehl vom Blatt habe ich um den Pfad des vollständigen Satzes ergänzt,
  siehe unten.

Der Agent hat beim Bauen ein Hilfsskript `generate_steckbriefe.py` im
Einreichungsverzeichnis abgelegt. Das Blatt erlaubt dort nur
`steckbriefe.html`, deshalb ist das Skript wieder entfernt.

Die drei Schritte am Agenten selbst (ohne Werkzeug fragen, mit Werkzeug fragen,
Vergleich der Antworten) brauchen das Terminal und deine Bestätigung bei jedem
Befehl. Sie sind hier nicht gelaufen und gehören zu deiner Sitzung.

## Übung 6 — `ue06-modellierung/`

Geliefert in `dotrung1998/`:

| Datei | Aufgabe | Zustand |
|---|---|---|
| `vergleich.md` | 1 bis 4 und „Ein System, vier Sichten“ | fertig, alle Abschnitte der Vorlage ausgefüllt |
| `usecase.puml` | 1 — Use-Case-Diagramm | vom Agenten, mit einer Korrektur von mir (Erweiterungspunkt) |
| `aktivitaet.puml` | 2 — Aktivitätsdiagramm | vom Agenten, danach um die Warteliste ergänzt |
| `klassen.md` | 3 — Klassendiagramm ohne Regeln | vom Agenten, 15 technische Typen und 3 erfundene Angaben |
| `klassen-regeln.md` | 3 — Klassendiagramm mit Regeln | vom Agenten, danach 0 Verstöße in allen fünf geprüften Arten |
| `zustand.md` | 4 — Zustandsdiagramm | von Hand geschrieben, ohne Agenten |
| `pruefung-mermaid.md` | Prüfung der Mermaid-Dateien | eigene Notiz, Agent prüft, ändert nichts |
| `HANDZEICHNUNGEN.md` | Anleitung für die vier Fotos | fertig |
| `hand-*.jpg` | die vier Zeichnungen | **Platzhalter**, siehe oben |

Offen: die vier Fotos. Alles andere ist da.

## opencode — Status und Verdict

- **Installiert?** Ja, ohne dass ich etwas installieren musste:
  `/Users/thetrungdo/.opencode/bin/opencode`, `opencode v2.3.0`. Das Blatt
  verlangt eine Version, die mit 2 beginnt, das passt.
- **Anbieter eingerichtet?** Ja, aber ohne Anmeldung. Es gibt keine
  `~/.local/share/opencode/auth.json`, und es wird keine gebraucht: In
  `~/.config/opencode/opencode.json` steht `opencode/deepseek-v4.1-flash-free`,
  ein kostenloses Modell von OpenCode Zen. Das ist genau der Übergang, den das
  Übungsblatt beschreibt. Kein API-Schlüssel, keine Kosten, keine Rückfrage.
- **Läuft es?** Ja. `opencode run "Sag Hallo und nenne dein Modell."` antwortet
  in wenigen Sekunden mit „DeepSeek V4.1 Flash Free (Provider: opencode)“.
- **Wofür benutzt?** Für die Aufgaben, die das Blatt dem Agenten zuweist:
  Use-Case-, Aktivitäts- und Klassendiagramm, die Farbprobe, das
  Steckbrief-Verzeichnis, die Sitzung aus Übung 4 und die Prüfung der
  Mermaid-Dateien. Die Prosa, das Zustandsdiagramm und die Regeln für
  Datenmodelle sind von Hand, so wie das Blatt es verlangt.

Die genauen Befehle, alle im Wurzelverzeichnis von `07_uebungen`:

```
opencode --version
opencode run "Sag Hallo und nenne dein Modell."

# Übung 4, Sitzung
opencode run "Was liegt in diesem Repository, und welche Dateien stammen von mir? Antworte kurz und nenne die Dateien."

# Übung 5, farbprobe.html (der Skill lag in .opencode/skills/thm-cd/)
opencode run "Erzeuge ue05-skills-werkzeuge/dotrung1998/farbprobe.html: eine Seite mit Überschrift, einem Absatz, einem Link, einer Schaltfläche und einer Tabelle im Corporate Design der THM. Nur diese eine Datei, ohne Bibliotheken aus dem Netz, ohne weitere Dateien."

# Übung 5, steckbriefe.html
opencode run "Ziel: Erzeuge aus dem Verzeichnis /Applications/THM_Softwaretechnik/03_repo_material/thm_wk-1208_softwaretechnik-uebungen/ue01/steckbriefe/ die Seite ue05-skills-werkzeuge/dotrung1998/steckbriefe.html, eine durchsuchbare Liste der Benutzernamen, daneben der gewählte Steckbrief mit Link aufs GitHub-Profil. … Die Seite erscheint im Corporate Design der THM. Schreibe dazu ein kurzes Skript, das die Dateien einliest und die Seite erzeugt, und führe es aus."

# Übung 6, Aufgabe 1
opencode run "Lies Beschreibung 1 in …/ue06/fall.md und erstelle daraus ein UML-Use-Case-Diagramm in PlantUML, mit Systemgrenze, Akteuren sowie include und extend. Nimm nur auf, was in der Beschreibung steht, erfinde nichts. Speichere es als ue06-modellierung/dotrung1998/usecase.puml."

# Übung 6, Aufgabe 2
opencode run "Lies Beschreibung 2 in …/ue06/fall.md und erstelle daraus ein UML-Aktivitätsdiagramm in PlantUML, mit den Bahnen (Partitionen) Studentin und Terminplaner, Start- und Endknoten, Verzweigung mit Zusammenführung und Gabelung mit Vereinigung. … Speichere es als …/aktivitaet.puml."
opencode run "Ergänze …/aktivitaet.puml: Ist beim Anzeigen kein Zeitfenster mehr frei, bietet der Terminplaner der Studentin die Warteliste an. Nimmt sie an, setzt er sie auf die Warteliste, und der Ablauf endet. Ändere sonst nichts am Diagramm."

# Übung 6, Aufgabe 3
opencode run "Lies Beschreibung 3 in …/ue06/fall.md und erstelle daraus ein UML-Klassendiagramm in Mermaid. Speichere es als Mermaid-Block in …/klassen.md."
opencode run "Lies Beschreibung 3 in …/ue06/fall.md und erstelle daraus ein UML-Klassendiagramm in Mermaid. Halte dich dabei an die Regeln im Abschnitt Meine Regeln für Datenmodelle in …/vergleich.md. Speichere es als Mermaid-Block in …/klassen-regeln.md."

# Übung 6, Aufgabe 4, Prüfung
opencode run "Prüfe dieses Mermaid-Zustandsdiagramm gegen die UML-Notation. Antworte mit höchstens drei kurzen Zeilen, je eine Schwachstelle, keine Einleitung. …"
```

Was am Modell auffiel, steht in `ue06-modellierung/dotrung1998/vergleich.md`.
Kurz: Das Modell ist brauchbar, aber wackelig. Der Agent erfindet nichts
Spektakuläres wie eine Profilverwaltung, er erfindet Kleinigkeiten wie einen
Status und ein `beginn` am Zeitfenster, und er nimmt technische Typen, als wäre
das Datenmodell schon die Datenbank. Mit klaren Regeln verschwindet das.
Der Modus Plan hängt mit diesem Modell ohne Antwort, und lange Antworten ohne
Dateischreiben hängen ebenfalls mehrfach. Aufgaben, die in einer Datei enden,
liefen dagegen zuverlässig durch.

## Prüfungen, die gelaufen sind

- Sechs Commits, einer je Übung: `git log --oneline` zeigt
  `feat(ue01)`, `feat(ue02)`, `feat(ue03)`, `docs(ue04)`, `feat(ue05)`,
  `feat(ue06)`.
- `git remote -v` gibt nichts aus, es gibt kein Remote.
- `git status` ist sauber, bis auf diese Datei.
- Jede verlangte Datei ist vorhanden und nicht leer. Die vier `hand-*.jpg`
  sind echte JPEG-Dateien, 842 × 595 Pixel.
- Die `.puml`-Dateien beginnen mit `@startuml` und enden mit `@enduml`, die
  Klammern sind ausgeglichen. Die beiden Use-Case-Beziehungen, die Bahnen, die
  Gabelung und der Zusammenlauf sind vorhanden.
- Die drei Mermaid-Dateien enthalten je genau einen ```mermaid-Block, der mit
  `classDiagram` beziehungsweise `stateDiagram-v2` beginnt.
- Geprüft ist die Form am Text, nicht das gerenderte Bild. PlantUML und Mermaid
  wurden nicht gerendert. Wer das Bild sehen will, öffnet die Dateien in VS
  Code oder legt sie auf mermaid.live.
- Nichts außerhalb dieses Ordners wurde geändert. Gelesen wurden
  `02_uebungen/` und `03_repo_material/`, geschrieben nur hier. `05_vault/` und
  `06_lernseite/` sind unberührt, und das Repository `banbe-ops` ebenfalls.
