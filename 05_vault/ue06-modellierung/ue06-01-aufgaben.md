---
title: "Übung 6 — Aufgaben"
chapter: "ue06 · Aufgaben"
kind: uebung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ue06-modellierung/ · 02_uebungen/ue06-modellierung/seite.html"
tags: [uebung/ue06, thema/uml]
updated: 2026-12-06
---

# Übung 6 — Aufgaben

> [!note] Worum es geht
> Jede Aufgabe zeichnet dasselbe System aus einer anderen Sicht. Der Agent übernimmt dabei eine andere Rolle: nachzeichnen, ändern, Regeln befolgen, prüfen. Jede Aufgabe schließt mit Kontrollfragen.

## Aufgabe 0 — Vorbereiten

1. Fork und Rechner auf den neuen Stand bringen, wie in Übungsblatt 1 unter „Vor der nächsten Übung“ beschrieben: Sync fork im Browser, danach `git switch main` und `git pull`. Danach gibt es das Verzeichnis `ue06/`.
2. Einen eigenen Branch anlegen, mit dem eigenen GitHub-Benutzernamen in Kleinbuchstaben:

   ```bash
   git switch -c ue06-mmustermann
   ```

3. Die Vorlage kopieren, die Vorlage selbst bleibt unverändert:

   ```bash
   cp -r ue06/_vorlage ue06/mmustermann
   ```

4. Darstellung einrichten. Ein Diagramm als Text wird erst durch ein Programm zum Bild:
   - Mermaid in VS Code mit der Erweiterung `Markdown Preview Mermaid Support` von Matt Bierner, danach zeigt die Vorschau einer Markdown-Datei Mermaid-Blöcke als Diagramm. Ohne Installation geht es im Browser unter <https://mermaid.live>, GitHub stellt Mermaid in Markdown-Dateien ohnehin dar.
   - PlantUML im Browser unter <https://www.plantuml.com/plantuml/uml/>, Text einfügen und `Submit` klicken. In VS Code die Erweiterung `PlantUML` von jebbs, mit `plantuml.render` auf `PlantUMLServer`, sonst verlangt sie eine lokale Java-Installation.

   > [!warning] Fremder Server
   > Beide Wege im Browser schicken das Diagramm an einen fremden Server. Für den Terminplaner ist das unbedenklich. Für Modelle aus einem echten Projekt wäre vorher zu klären, ob man das darf.

5. Papier und Bleistift bereitlegen. In `ue06/mmustermann/` liegt `vergleich.md`, dort hinein kommen die Beobachtungen aus allen Aufgaben. Die Fotos und Diagramme kommen in den Aufgaben hinzu. Eine Ebene darüber liegt `ue06/fall.md` mit den vier Beschreibungen, aus denen der Agent liest.

## Aufgabe 1 — Use-Case-Diagramm: Der Agent zeichnet nach einer Beschreibung

Aus Übung 3 sind Stakeholder und Systemkontext des Terminplaners bekannt. Jetzt geht es um seine Funktionalität aus der Sicht derer, die ihn benutzen.

### Beschreibung 1 — Was der Terminplaner leistet

> Lehrende bieten im Terminplaner Sprechstunden an. Eine Sprechstunde legen sie mit Datum, Beginn, Ende und Ort an, der Terminplaner teilt sie dabei in Zeitfenster zu 15 Minuten. Studierende buchen ein freies Zeitfenster und können ihre Buchung wieder stornieren. Ist eine Sprechstunde ausgebucht, können sie sich beim Buchen auf eine Warteliste setzen lassen. Lehrende können eine Sprechstunde absagen, der Terminplaner benachrichtigt dann alle, die ein Zeitfenster gebucht haben. Storniert jemand eine Buchung, benachrichtigt er die Lehrperson. Wer bucht, storniert, anlegt oder absagt, meldet sich zuvor mit dem Hochschulkonto an, ob die Anmeldung gilt, prüft der Anmeldedienst des Rechenzentrums. Sekretariate legen Sprechstunden für die Lehrenden an, welche sie betreuen. Jede Buchung lässt sich als iCal-Datei herunterladen.

1. **Von Hand, 10 Minuten.** Das Use-Case-Diagramm des Terminplaners zeichnen: Systemgrenze, Akteure, Use-Cases und ihre Beziehungen. Für jede Beziehung zwischen Use-Cases prüfen, ob sie immer gilt oder nur unter einer Bedingung. Wo ein «extend» gezeichnet wird, den Erweiterungspunkt nennen.
2. **Fotografieren.** Das Foto als `ue06/mmustermann/hand-usecase.jpg` ablegen, `.png` geht ebenso.
3. **Den Agenten zeichnen lassen.** opencode im Wurzelverzeichnis des Klons starten und schicken: „Lies Beschreibung 1 in ue06/fall.md und erstelle daraus ein UML-Use-Case-Diagramm in PlantUML. Speichere es als ue06/mmustermann/usecase.puml (mein Benutzername ist mmustermann).“
4. **Darstellen.** `usecase.puml` als Bild zeigen lassen. Meldet PlantUML einen Fehler, die Meldung an den Agenten zurückgeben.
5. **Vergleichen.** Das Foto neben das Bild legen und in `vergleich.md` unter „Aufgabe 1“ festhalten, was auffällt, vor allem: Erfundenes und Fehlendes, Use-Case oder nur ein Schritt („Zeitfenster auswählen“), «include» und «extend» mit Pfeilrichtung und Erweiterungspunkt, und die Rolle des Anmeldedienstes.
6. **Eine Korrektur selbst vornehmen.** Die Stelle suchen, die am wenigsten gefällt, und sie selbst im Text von `usecase.puml` ändern, nicht über den Agenten. Die Syntax lässt sich am Text des Agenten ablesen, Einzelheiten unter <https://plantuml.com/de/use-case-diagram>. In `vergleich.md` notieren, was geändert wurde und warum.
7. **Festhalten.** Einen Commit anlegen, übertragen wird er erst in Aufgabe 5.

## Aufgabe 2 — Aktivitätsdiagramm: Der Agent ändert ein Modell

Ein Use-Case-Diagramm nennt nur, welche Use-Cases es gibt. Wie ein Use-Case abläuft, zeigt ein Aktivitätsdiagramm. Hier geht es um „Zeitfenster buchen“ aus Aufgabe 1.

### Beschreibung 2 — Ein Zeitfenster buchen

> Die Studentin wählt eine Sprechstunde aus. Ist sie noch nicht angemeldet, meldet sie sich zuerst mit ihrem Hochschulkonto an. Der Terminplaner zeigt ihr die freien Zeitfenster der Sprechstunde, sie wählt eines aus und trägt ihr Anliegen ein. Der Terminplaner prüft, ob das Zeitfenster noch frei ist, denn andere buchen zur selben Zeit. Ist es inzwischen vergeben, zeigt er ihr erneut die freien Zeitfenster. Ist es frei, trägt er die Buchung ein. Danach geschieht dreierlei zugleich: Der Terminplaner schickt der Studentin eine Bestätigung mit iCal-Datei, benachrichtigt die Lehrperson und vermerkt das Zeitfenster als gebucht. Sind alle drei erledigt, ist die Buchung abgeschlossen.

1. **Von Hand, 10 Minuten.** Das Aktivitätsdiagramm mit zwei Bahnen (Partitionen) zeichnen, „Studentin“ und „Terminplaner“. Jede Aktion steht in der Bahn dessen, der sie ausführt. Auf Start- und Endknoten achten, auf Verzweigung und Zusammenführung sowie auf Gabelung und Vereinigung.
2. **Fotografieren.** Das Foto als `ue06/mmustermann/hand-aktivitaet.jpg` ablegen.
3. **Den Agenten zeichnen lassen.** Mit `/new` eine neue Sitzung beginnen, denn aus Aufgabe 1 kennt der Agent die Warteliste noch, und Beschreibung 2 nennt sie mit Absicht nicht. Schicken: „Lies Beschreibung 2 in ue06/fall.md und erstelle daraus ein UML-Aktivitätsdiagramm in PlantUML, mit den Bahnen „Studentin“ und „Terminplaner“. Speichere es als ue06/mmustermann/aktivitaet.puml (mein Benutzername ist mmustermann).“
4. **Darstellen und vergleichen.** Das Diagramm zeigen lassen und mit dem Foto vergleichen. Prüfen: Wird jede Verzweigung wieder zusammengeführt? Führt der Rückweg „ist inzwischen vergeben“ an die richtige Stelle? Ist „zugleich“ als Gabelung mit Vereinigung gezeichnet? Das Ergebnis in `vergleich.md` unter „Aufgabe 2“ festhalten.
5. **Den Stand festhalten.** Einen Commit anlegen, ehe das Modell geändert wird, so lässt sich die Änderung danach genau ablesen.
6. **Eine Änderung beauftragen.** Beschreibung 2 schweigt dazu, was geschieht, wenn gar kein Zeitfenster mehr frei ist, Aufgabe 1 hat die Antwort, die Warteliste. Schicken: „Ergänze ue06/mmustermann/aktivitaet.puml: Ist beim Anzeigen kein Zeitfenster mehr frei, bietet der Terminplaner der Studentin die Warteliste an. Nimmt sie an, setzt er sie auf die Warteliste, und der Ablauf endet. Ändere sonst nichts am Diagramm.“
7. **Die Änderung lesen.** Mit `git diff` nachsehen, was der Agent geändert hat. Hat er nur ergänzt, was der Auftrag verlangt, oder auch an anderen Stellen etwas umgestellt? Ist die neue Verzweigung korrekt eingefügt und endet der Weg über die Warteliste in einem Endknoten? In `vergleich.md` notieren.
8. **Festhalten.**

## Aufgabe 3 — Klassendiagramm: Der Agent folgt Ihren Regeln

Die Vorlesung 3 hat das Datenmodell (Baustein D1) mit seinen Spielregeln eingeführt, die Vorlesung 4 das Klassendiagramm, mit dem es sich aufschreiben lässt. Dort stand auch, was generierte Entwürfe gern falsch machen, siehe [[v03-07-bausteingruppe-daten|Bausteingruppe Daten]] und [[v04-05-klassendiagramme|UML-Klassendiagramme]].

### Beschreibung 3 — Die Daten des Terminplaners

> Jede Person im Terminplaner hat ein Hochschulkonto mit Kennung und Namen. Lehrende führen zusätzlich einen Titel, Studierende einen Studiengang. Eine Lehrperson bietet beliebig viele Sprechstunden an, jede Sprechstunde gehört zu genau einer Lehrperson. Eine Sprechstunde hat ein Datum, einen Beginn, ein Ende und einen Ort und besteht aus mindestens einem Zeitfenster. Ein Zeitfenster gehört zu genau einer Sprechstunde und wird mit ihr gelöscht. Für jedes Zeitfenster gibt es höchstens eine Buchung. Eine Buchung nennt die Studentin oder den Studenten, welche gebucht haben, den Zeitpunkt der Buchung und das Anliegen. Ein Sekretariat hat eine Bezeichnung und einen Raum und betreut mehrere Lehrende, jede Lehrperson wird von höchstens einem Sekretariat betreut.

1. **Von Hand, 12 Minuten.** Das Klassendiagramm als Datenmodell zeichnen: Klassen mit Attributen und fachlichen Datentypen, Assoziationen mit Multiplizitäten an beiden Enden, wo es passt Generalisierung und Komposition. Operationen gehören nicht in ein Datenmodell.
2. **Fotografieren.** Das Foto als `ue06/mmustermann/hand-klassen.jpg` ablegen.
3. **Ohne Regeln generieren lassen.** Mit `/new` eine neue Sitzung beginnen und schicken: „Lies Beschreibung 3 in ue06/fall.md und erstelle daraus ein UML-Klassendiagramm in Mermaid. Speichere es als Mermaid-Block in ue06/mmustermann/klassen.md (mein Benutzername ist mmustermann).“
4. **Prüfen.** Die Vorschau von `klassen.md` öffnen und das Diagramm an der eigenen Zeichnung und an den Spielregeln für Datenmodelle prüfen. In `vergleich.md` unter „Aufgabe 3“ zählen, wie oft es dagegen verstößt:
   - künstliche Schlüssel wie `id`, welche die Beschreibung nicht nennt,
   - technische Typen wie `string`, `int` oder `date` statt fachlicher Datentypen wie Kennung, Uhrzeit oder Raum,
   - Attribute, Klassen oder Operationen, von denen die Beschreibung nichts sagt,
   - Multiplizitäten, die fehlen oder vom Text abweichen,
   - eine einfache Assoziation, wo die Beschreibung ein Ganzes und seine Teile nennt, die mit ihm gelöscht werden.
5. **Die Regeln aufschreiben.** In `vergleich.md` steht unter „Aufgabe 3“ der Abschnitt `### Meine Regeln für Datenmodelle`. Dort als Liste die Regeln eintragen, nach denen der Agent hätte arbeiten sollen, so knapp und eindeutig, dass er sie befolgen kann. Gute Regeln nennen, was er tun soll, nicht nur, was er lassen soll. In den Abschnitt gehören allein die Regeln, die Beobachtungen stehen darüber.
6. **Mit Regeln generieren lassen.** Mit `/new` eine neue Sitzung beginnen, damit der Agent den ersten Versuch nicht kennt, und denselben Auftrag mit den Regeln und einer neuen Datei schicken: „Lies Beschreibung 3 in ue06/fall.md und erstelle daraus ein UML-Klassendiagramm in Mermaid. Halte dich dabei an die Regeln im Abschnitt „Meine Regeln für Datenmodelle“ in ue06/mmustermann/vergleich.md. Speichere es als Mermaid-Block in ue06/mmustermann/klassen-regeln.md (mein Benutzername ist mmustermann).“
7. **Vergleichen.** Die Verstöße erneut zählen. Was haben die Regeln behoben, was nicht? Wo der Agent eine Regel nicht befolgt hat: Ist die Regel unklar, oder hat er sie übergangen? In `vergleich.md` festhalten.
8. **Festhalten.**

## Aufgabe 4 — Zustandsdiagramm: Der Agent prüft Ihr Modell

Diesmal sind die Rollen getauscht: Das Diagramm wird selbst geschrieben, der Agent prüft es, ohne etwas zu ändern.

### Beschreibung 4 — Die Zustände eines Zeitfensters

> Ein Zeitfenster ist nach dem Anlegen frei. Bucht jemand, ist es gebucht, wird die Buchung storniert, ist es wieder frei. Stornieren lässt sich nur bis zwei Stunden vor Beginn. Lehrende können ein freies Zeitfenster sperren und wieder freigeben. Solange ein Zeitfenster angeboten wird, d.h. frei, gebucht oder gesperrt ist, kann die Lehrperson die ganze Sprechstunde absagen, das Zeitfenster ist dann abgesagt. Ist der Beginn erreicht, gilt ein gebuchtes Zeitfenster als wahrgenommen, ein freies oder gesperrtes verfällt. Abgesagte, wahrgenommene und verfallene Zeitfenster ändern sich nicht mehr.

1. **Von Hand, 8 Minuten.** Das Zustandsdiagramm eines Zeitfensters zeichnen. Zusammenfassen, was zusammengehört, an jeden Übergang sein Ereignis schreiben und, wo nötig, eine Bedingung in eckigen Klammern.
2. **Fotografieren.** Das Foto als `ue06/mmustermann/hand-zustand.jpg` ablegen.
3. **Selbst in Mermaid schreiben**, ohne Agenten, in die Datei `ue06/mmustermann/zustand.md`. Als Vorlage dient das Zustandsdiagramm einer Tür, es enthält alle Elemente der Syntax, die für das Zeitfenster gebraucht werden:

   ```mermaid
   stateDiagram-v2
       [*] --> benutzbar
       state benutzbar {
           [*] --> geschlossen
           geschlossen --> offen : öffnen
           offen --> geschlossen : schließen
           geschlossen --> verriegelt : abschließen [Schlüssel passt]
           verriegelt --> geschlossen : aufschließen
       }
       benutzbar --> defekt : Schloss bricht
       defekt --> [*]
   ```

   `[*]` ist Start- und Endknoten, `state … { … }` ein zusammengesetzter Zustand mit Unterzuständen, und was nach dem Doppelpunkt steht, ist die Beschriftung des Übergangs. Ein Übergang vom zusammengesetzten Zustand gilt aus jedem seiner Unterzustände. In der Vorschau prüfen, ob das Diagramm wie die Zeichnung aussieht.
4. **Prüfen lassen, im Modus Plan.** Mit `/new` eine neue Sitzung beginnen und mit `Umschalt + Tab` in den Modus Plan schalten, dort ändert der Agent keine Dateien. Schicken: „Prüfe das Zustandsdiagramm in ue06/mmustermann/zustand.md gegen Beschreibung 4 in ue06/fall.md und gegen die Notation der UML. Ändere nichts. Nenne jede Abweichung einzeln, jeweils mit der Stelle in der Beschreibung oder der Regel der Notation, gegen die sie verstößt. Was du für richtig hältst, brauchst du nicht zu nennen.“
5. **Urteilen.** Die Abweichungen einzeln durchgehen und selbst entscheiden: berechtigt oder nicht? In `vergleich.md` unter „Aufgabe 4“ jede eintragen, mit Urteil und einem Satz Begründung. Berechtigte selbst in `zustand.md` beheben, Zeichnung und Foto bleiben, wie sie sind.
6. **Festhalten.**

## Ein System, vier Sichten

Vor der nächsten Vorlesung, 10 Minuten. Die vier Diagramme zeigen dasselbe System aus vier Sichten: wer es wofür nutzt, wie ein Ablauf darin verläuft, welche Daten es hält und welche Zustände ein Zeitfenster durchläuft. Sie liegen aber in vier Dateien, die nichts voneinander wissen. In `vergleich.md` den Abschnitt „Ein System, vier Sichten“ ausfüllen, er gehört zur Einreichung:

- **Was kommt mehrfach vor?** In die Tabelle eintragen, welche Elemente in mehr als einem Diagramm vorkommen, etwa das Zeitfenster oder die Lehrperson, und unter welchem Namen und in welcher Form (Akteur, Klasse, Objektknoten und so weiter).
- **Passt es zusammen?** Notieren, wo die Diagramme einander widersprechen oder nicht zueinander passen, etwa ein Use-Case, dessen Ablauf im Aktivitätsdiagramm anders heißt, oder ein Zustand, für den es im Klassendiagramm keinen Ort gibt.
- **Eine Umbenennung.** Der Fachbereich möchte statt „Zeitfenster“ künftig „Termin“ sagen. Zählen, an wie vielen Stellen in wie vielen Dateien das zu ändern wäre.

In der nächsten Vorlesung kommt ein Modellierungswerkzeug dazu. Dort steht jedes Element einmal im Modell, und die Diagramme sind Ansichten darauf. Die Antworten auf die drei Fragen zeigen, wozu das gut ist und was es kostet.

## Aufgabe 5 — Einreichen

> [!warning] Frist und Bonuspunkt
> Für die Übung gibt es 2 Bonuspunkte. Diese erhält nur, wer bis zur Frist im Moodle-Kurs selbst einen Pull Request mit Inhalten gestellt hat.

1. **Nachsehen, ob alles festgehalten ist.** `git status` zeigt, was sich seit dem letzten Commit geändert hat. Steht dort noch `vergleich.md`, einen weiteren Commit anlegen. Steht dort etwas anderes, etwa `ue06/fall.md` oder eine Datei aus `_vorlage`, wurde eine Datei verändert, die unverändert bleiben sollte.
2. **Den Branch übertragen:**

   ```bash
   git push -u origin ue06-mmustermann
   ```

3. **Den Pull Request stellen.** Den Fork im Browser öffnen und `Compare & pull request` wählen. Die Richtung prüfen: links das Originalrepository mit `main` (base), rechts der eigene Fork mit `ue06-mmustermann` (compare). Als Titel `Übung 6: Ergebnisse von mmustermann` angeben und `Create pull request` wählen. Im Reiter `Files changed` erscheinen die beiden Mermaid-Diagramme als Bild, die PlantUML-Dateien als Text.

## Prüfungsrelevant

- Use-Case oder Schritt unterscheiden, «include» gegen «extend» abgrenzen, den Erweiterungspunkt nennen.
- Verzweigung, Zusammenführung, Gabelung und Vereinigung im Aktivitätsdiagramm richtig setzen und begründen, warum eine Aktion ohne Zusammenführung wartet.
- Multiplizitäten, Generalisierung, Aggregation und Komposition aus einer Textbeschreibung ableiten.
- Im Datenmodell fachlich bleiben: keine künstlichen Schlüssel, keine technischen Datentypen, keine Operationen.
- Den Oberzustand im Zustandsdiagramm begründen, weil ein Übergang sonst dreimal nötig wäre.
- Erklären, was ein Modell gegenüber vier einzelnen Diagrammdateien gewinnt und was es kostet.

## Quelle

- Übungsblatt: `02_uebungen/ue06-modellierung/seite.html`, Aufgaben 0 bis 5 und „Ein System, vier Sichten“
- Fall: `03_repo_material/thm_wk-1208_softwaretechnik-uebungen/ue06/fall.md`
- Vorlage: `03_repo_material/thm_wk-1208_softwaretechnik-uebungen/ue06/_vorlage/vergleich.md`
- Handout: `03_repo_material/thm_wk-1208_softwaretechnik-uebungen/ue06/README.md`

Zurück zur Übersicht: [[ue06-00-ueberblick]]
