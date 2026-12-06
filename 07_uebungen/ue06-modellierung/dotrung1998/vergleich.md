# Von Hand und mit dem Agenten — Terminplaner für die THM

## Aufgabe 1 — Use-Case-Diagramm

- Der Agent hat „Mit Hochschulkonto anmelden“ als eigenen Use-Case gezeichnet
  und per `«include»` an vier Use-Cases gehängt. Ich hatte die Anmeldung nicht
  als Use-Case, weil niemand mit der Anmeldung etwas abschließt, was er vom
  Terminplaner will. Sie ist eine Vorbedingung.
- Der Erweiterungspunkt fehlte im Modell: „Auf Warteliste setzen“ zeigte mit
  `«extend»` auf „Zeitfenster buchen“, aber der erweiterte Use-Case nannte
  keinen Erweiterungspunkt. Der Hinweis stand nur in einer Notiz neben dem
  Diagramm, nicht am Use-Case.
- „Anmeldung prüfen“ stand als Use-Case innerhalb der Systemgrenze, obwohl die
  Prüfung beim Anmeldedienst des Rechenzentrums liegt. Der Dienst ist als
  Akteur gezeichnet, die Prüfung gehört damit zu ihm und nicht in den
  Terminplaner.
- Der iCal-Download hing nur an den Studierenden. Die Beschreibung sagt „jede
  Buchung lässt sich als iCal-Datei herunterladen“, das gilt auch für
  Lehrende.
- Richtig und vollständig waren die vier Akteure, alle Use-Cases der
  Beschreibung, die Richtung beider `«extend»`- und `«include»`-Pfeile und die
  Entscheidung, nichts zu erfinden. Ein „Profil bearbeiten“ oder eine
  Benutzerverwaltung, die ein Modell gern ergänzt, fehlt zu Recht.

**Meine Korrektur in `usecase.puml`:** Ich habe am erweiterten Use-Case
„Zeitfenster buchen“ den Erweiterungspunkt `ausgebucht` eingetragen und den
`«extend»`-Pfeil damit beschriftet. Das Übungsblatt verlangt, dass das
`«extend»` den Erweiterungspunkt nennt, und eine Notiz neben dem Diagramm ist
nicht Teil des Modells. Die Anmeldung als Use-Case habe ich gelassen, obwohl
ich sie anders zeichne: Sie ist vertretbar, und eine zweite Änderung hätte den
Vergleich mit meiner Zeichnung unübersichtlich gemacht.

## Aufgabe 2 — Aktivitätsdiagramm

- Der Agent hat den Rückweg „ist inzwischen vergeben“ als `repeat`-Schleife um
  den ganzen Block gezeichnet, nicht als Verzweigung mit Zusammenführung. Der
  Rücksprung trifft die richtige Stelle, nämlich vor das Anzeigen der freien
  Zeitfenster, aber die Form ist eine andere als in meiner Zeichnung.
- Die Zusammenführung nach „ist sie noch nicht angemeldet?“ ist nur implizit
  (`endif`). In PlantUML ist das richtig so, in meiner Zeichnung stand ein
  eigener Zusammenführungsknoten.
- Richtig war die Gabelung: „Bestätigung mit iCal-Datei“, „Lehrperson
  benachrichtigen“ und „Zeitfenster als gebucht vermerken“ laufen als `fork`
  mit `end fork` zusammen, und jede Aktion steht in der Bahn dessen, der sie
  ausführt.
- Verbessern musste ich nichts. Ich habe die Schleife und das fehlende
  Zusammenführungsknoten-Symbol als Unterschied zu meiner Zeichnung notiert,
  nicht als Fehler.

**Die Änderung um die Warteliste:** Der Agent hat die Prüfung „ist noch ein
Zeitfenster frei?“ vor das Auswählen gesetzt und die drei vorhandenen Aktionen
dafür eingerückt. Das ist mehr als eine Ergänzung am Rand, denn der Auftrag
lautete „ändere sonst nichts am Diagramm“. Inhaltlich war die Einrückung aber
nötig, weil die Warteliste nur greifen kann, wenn die Prüfung vor dem Auswählen
steht. Der Weg über die Warteliste endet in einem `stop`, der Weg „nimmt sie
nicht an“ ebenfalls. Damit enden beide neuen Zweige in einem Endknoten, und der
bestehende Ablauf bleibt unverändert.

## Aufgabe 3 — Klassendiagramm

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0 | 0 |
| technische statt fachlicher Datentypen | 15 von 15 Attributen | 0 |
| Erfundenes (Attribute, Klassen, Operationen) | 3 | 0 |
| fehlende oder abweichende Multiplizitäten | 0 | 0 |
| Assoziation statt Komposition | 0 | 0 |

Gezählt habe ich je Attribut, nicht je Klasse. Ohne Regeln stand an jedem der
15 Attribute ein technischer Typ (`String`, `Date`, `Time`, `DateTime`,
`ZeitfensterStatus`). Erfunden waren drei Angaben am Zeitfenster, nämlich
`beginn`, `ende` und `status`: Beschreibung 3 sagt über die Angaben eines
Zeitfensters nichts, und der Status stammt aus Beschreibung 4.

**Was die Regeln behoben haben und was nicht:** Die Regeln haben alle drei
Verstoßarten beseitigt. Jedes Attribut trägt jetzt einen fachlichen Typ aus der
Beschreibung (Kennung, Name, Titel, Studiengang, Bezeichnung, Raum, Datum,
Uhrzeit, Ort, Zeitpunkt, Anliegen), und `Zeitfenster` bleibt ohne Attribute,
weil die Beschreibung ihm keine zuschreibt. Was die Regeln nicht behoben haben:
Die Assoziation zwischen Buchung und Studierenden heißt „nennt“ und ist damit
vom falschen Ende her gelesen, denn die Buchung nennt die Person und nicht
umgekehrt. Diese Regel hatte ich nicht, und der Agent hat sie sich auch nicht
selbst gegeben. Die Multiplizitäten und die Komposition hat er in beiden
Läufen richtig gesetzt, die Regeln waren dafür nicht nötig.

### Meine Regeln für Datenmodelle

- Modelliere nur Klassen, die die Beschreibung nennt. Für jede Klasse gilt: ihr
  Name steht in der Beschreibung, oder sie entsteht durch Verallgemeinerung von
  Klassen, die dort stehen.
- Vergib keine künstlichen Schlüssel. Eine Person wird durch ihre Kennung
  bestimmt. Attribute wie `id`, `uuid` oder `schluessel` sind verboten.
- Schreibe zu jedem Attribut einen fachlichen Datentyp aus der Beschreibung:
  Kennung, Name, Titel, Studiengang, Datum, Uhrzeit, Ort, Raum, Bezeichnung,
  Zeitpunkt, Anliegen. Technische Typen wie `String`, `int`, `Date`,
  `DateTime`, `Time` oder `boolean` sind verboten.
- Nimm nur Attribute auf, die die Beschreibung dem Element zuschreibt. Übernimm
  nichts aus einer anderen Beschreibung, und erfinde nichts, was bei Systemen
  dieser Art üblich ist.
- Setze an jedes Ende jeder Assoziation eine Multiplizität und leite sie aus dem
  Satz ab: „genau einer“ wird 1, „beliebig viele“ wird 0..*, „höchstens eines“
  wird 0..1, „mindestens eines“ wird 1..*.
- Zeichne Ganzes und Teil als Komposition mit gefüllter Raute am Ganzen, wenn
  die Beschreibung sagt, dass der Teil mit dem Ganzen gelöscht wird. Sonst eine
  einfache Assoziation.
- Zeichne eine Generalisierung nur, wenn die Beschreibung gemeinsame Angaben
  mehrerer Klassen nennt, und schreibe die gemeinsamen Angaben in die
  Oberklasse.
- Schreibe keine Operationen. Ein Datenmodell zeigt Daten, nicht Verhalten.
- Beschrifte jede Assoziation mit einem kurzen Verb aus der Beschreibung und
  lasse die Beschriftung weg, wenn der Satz keines nennt.
- Schreibe Attribute klein und ohne Sonderzeichen, die Sichtbarkeit als `-`, und
  nenne jede Klasse in der Einzahl.

## Aufgabe 4 — Zustandsdiagramm

Die Prüfung lief mit dem normalen Agenten und der ausdrücklichen Anweisung,
nichts zu ändern. `zustand.md` ist danach unverändert. Der Modus Plan ließ sich
nicht nutzen, weil opencode in diesem Modus mit dem kostenlosen Modell ohne
Antwort hängen blieb, siehe `pruefung-mermaid.md`.

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| Die Beschriftung `anlegen` steht an der Anfangstransition, und die ist in der UML triggerlos. | berechtigt | Die UML sieht an der Transition aus dem Startknoten keinen Auslöser vor, denn sie wird beim Anlegen des Objekts genommen. Die Beschriftung ist verbreitete Praxis, aber formal nicht Teil der Notation. |
| „Beginn erreicht“ sei als Ereignis missbraucht, weil es eine Zeitbedingung ist, und `[mehr als zwei Stunden vor Beginn]` sei Prosa statt eines booleschen Ausdrucks. | nicht berechtigt | Die UML kennt Zeitereignisse als Auslöser. „Beginn erreicht“ ist genau das. Eine Wächterbedingung darf ein beliebiger boolescher Ausdruck sein, und „mehr als zwei Stunden vor Beginn“ ist einer, nur in Worten statt in Formelschreibweise. |
| Der Übergang `angeboten --> abgesagt` gelte aus jedem Unterzustand, auch aus `verfallen`. | nicht berechtigt | `verfallen` liegt außerhalb des Oberzustands `angeboten`, der Übergang gilt dort gerade nicht. Die Beschreibung sagt selbst „solange ein Zeitfenster angeboten wird“, also nur aus frei, gebucht und gesperrt. |
| Die Unterzustands-Transitions zum Endknoten umgingen einen eigenen Endzustand des Oberzustands. | nicht berechtigt | Die UML erlaubt einer Transition aus einem Unterzustand, direkt in den Endzustand der Maschine zu führen. Einen zusätzlichen Endzustand im Oberzustand verlangt sie nicht. |

Die eine berechtigte Abweichung habe ich nicht behoben, weil der Auftrag für
diesen Durchlauf lautete, das Modell unverändert zu lassen und die Prüfung als
eigene Notiz abzulegen. Behoben wäre sie in einer Zeile: `[*] --> angeboten :
anlegen` wird zu `[*] --> angeboten`, und der Satz „angelegt von der
Sprechstunde“ kommt als Kommentar darüber.

## Ein System, vier Sichten

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Zeitfenster | Use-Case „Zeitfenster buchen“ | Objekt im Ablauf, Aktion „vermerkt das Zeitfenster als gebucht“ | Klasse `Zeitfenster` | Zustandsobjekt mit Oberzustand `angeboten` |
| Lehrperson | Akteur „Lehrende“ | Aktion „benachrichtigt die Lehrperson“ | Klasse `Lehrende` | — |
| Studierende | Akteur „Studierende“ | Bahn „Studentin“ | Klasse `Studierende` | — |
| Sprechstunde | Use-Cases „Sprechstunde anlegen“ und „Sprechstunde absagen“ | Aktion „wählt eine Sprechstunde aus“ | Klasse `Sprechstunde` | — |
| Buchung | Use-Cases „Zeitfenster buchen“ und „Buchung stornieren“ | Aktionen „trägt die Buchung ein“, „prüft, ob das Zeitfenster noch frei ist“ | Klasse `Buchung` | Zustand `gebucht` |
| Absage | Use-Case „Sprechstunde absagen“ | — | — | Zustand `abgesagt` |
| Benachrichtigung | Use-Cases „Gebuchte benachrichtigen“ und „Lehrperson benachrichtigen“ | Aktionen „schickt eine Bestätigung mit iCal-Datei“, „benachrichtigt die Lehrperson“ | — | — |
| Anmeldedienst | Akteur „Anmeldedienst des Rechenzentrums“ | im Ablauf nur als Aktion „meldet sich mit ihrem Hochschulkonto an“ | — | — |

### Wo passt es nicht zusammen?

- Die Warteliste hat keinen Ort im Datenmodell. Use-Case und
  Aktivitätsdiagramm führen sie, das Klassendiagramm kennt weder einen
  Wartelisteneintrag noch eine Reihenfolge darauf. Wer nach dem Modell baut,
  müsste sie erfinden.
- Der Zustand `gesperrt` ist im Datenmodell nicht ableitbar. Beschreibung 3
  nennt kein Attribut, das eine Sperre hält, und Beschreibung 4 verlangt den
  Zustand. Beide Beschreibungen passen hier nicht zueinander.
- `abgesagt` steht im Zustandsdiagramm am Zeitfenster, die Absage gilt aber der
  ganzen Sprechstunde. Ein Zeitfenster erbt damit einen Zustand von seinem
  Ganzen, was das Zustandsdiagramm nicht ausdrücken kann.
- Dieselbe Person heißt an vier Stellen anders: „Studierende“ im Use-Case,
  „Studentin“ in der Aktivität, `Studierende` in den Klassen. Das ist harmlos,
  solange es niemandem auffällt, und teuer, sobald ein Werkzeug die Elemente
  verbinden soll.
- Der Use-Case „Zeitfenster buchen“ beginnt im Aktivitätsdiagramm mit „wählt
  eine Sprechstunde aus“. Diesen Schritt gibt es im Use-Case-Diagramm nicht,
  dort ist die Sprechstunde nur ein Objekt im Klassendiagramm.
- Die Anmeldung erscheint dreimal verschieden: als Use-Case mit `«include»`,
  als Verzweigung im Ablauf und als Kennung im Klassenmodell. Keine der drei
  Stellen verweist auf die anderen.

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** 31 in 5 Dateien. Dazu kommen die Stellen in `HANDZEICHNUNGEN.md`
und in diesem Text.

Verteilt sind sie so: `usecase.puml` 4, `aktivitaet.puml` 6, `klassen.md` 10,
`klassen-regeln.md` 10, `zustand.md` 1. Gezählt ist jedes Vorkommen des Wortes,
auch in Kommentaren, Beschriftungen und im Oberzustand, nicht nur der
Klassenname. Ein Modellierungswerkzeug mit einem gemeinsamen Modell hätte hier
eine Stelle. Das ist der Preis dafür, dass vier Dateien nichts voneinander
wissen.
