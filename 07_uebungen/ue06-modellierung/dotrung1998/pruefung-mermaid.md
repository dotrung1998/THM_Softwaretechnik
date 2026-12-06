# Prüfung der Mermaid-Dateien durch einen Agenten

Diese Notiz ist eine Prüfung, keine Änderung. Die geprüften Dateien
`klassen.md`, `klassen-regeln.md` und `zustand.md` sind unverändert. Ein
Mermaid-Diagramm ist Text, und ein Bild hätte dieselbe Prüfung nur als Ganzes
erlaubt. Deshalb steht das Ergebnis hier und nicht als Bemerkung am Diagramm.

## Wie geprüft wurde

- Auftrag an opencode: das Diagramm gegen die Beschreibung aus `fall.md` und
  gegen die Notation prüfen, jede Abweichung einzeln mit der Stelle nennen,
  nichts ändern.
- Prüfer war das Modell `DeepSeek V4.1 Flash Free` über OpenCode Zen, gestartet
  mit `opencode run` im Wurzelverzeichnis dieses Repositories.
- Der Modus Plan (`opencode run --agent plan`) ließ sich nicht verwenden. In
  diesem Modus blieb der Lauf ohne Antwort hängen, dreimal hintereinander und
  jeweils nach mehreren Minuten. Die Prüfung lief daher mit dem normalen
  Agenten und der Anweisung, nichts zu schreiben. Dass die Dateien unverändert
  geblieben sind, ist nach dem Lauf geprüft worden.
- Das Urteil zu jeder Meldung stammt von mir. Der Agent liefert Behauptungen
  im Ton einer Prüfung, auch wenn sie falsch sind, deshalb ist jede Meldung
  gegen die Beschreibung und die Notation nachgeschlagen worden.

## Zustandsdiagramm (`zustand.md`)

Gemeldet und bewertet:

| Meldung des Agenten | Urteil | Begründung |
|---|---|---|
| Beschriftung `anlegen` an der Anfangstransition, die in der UML triggerlos ist | berechtigt | Formal richtig. Die Transition aus dem Startknoten wird beim Anlegen genommen und hat keinen Auslöser. Verbreitete Praxis, aber nicht Teil der Notation. |
| „Beginn erreicht“ sei als Ereignis missbraucht, die Bedingung sei Prosa | nicht berechtigt | Die UML kennt Zeitereignisse als Auslöser. Ein Wächter darf ein beliebiger boolescher Ausdruck sein, auch in Worten. |
| `angeboten --> abgesagt` gelte auch aus `verfallen` | nicht berechtigt | `verfallen` liegt außerhalb des Oberzustands. Der Übergang gilt nur aus frei, gebucht und gesperrt, so wie die Beschreibung es sagt. |
| Unterzustands-Transitions zum Endknoten umgingen einen Endzustand des Oberzustands | nicht berechtigt | Eine Transition aus einem Unterzustand darf direkt in den Endzustand der Maschine führen. |

Eine von vier Meldungen war berechtigt. Die behebbare Stelle ist eine Zeile,
`[*] --> angeboten : anlegen` wird zu `[*] --> angeboten`, dazu ein Kommentar
über den Zustand. Angewendet ist sie in dieser Fassung nicht, weil dieser
Durchlauf das Modell unverändert lassen sollte.

## Klassendiagramm ohne Regeln (`klassen.md`)

Geprüft gegen Beschreibung 3 und gegen die Spielregeln für Datenmodelle.

- Alle 15 Attribute tragen technische Typen: `String`, `Date`, `Time`,
  `DateTime`, `ZeitfensterStatus`. Fachliche Typen fehlen vollständig.
- Drei Angaben am `Zeitfenster` sind erfunden, nämlich `beginn`, `ende` und
  `status`. Beschreibung 3 sagt über die Angaben eines Zeitfensters nichts,
  `status` stammt aus Beschreibung 4.
- `<<abstract>>` an `Person` ist eine Annotation, kein UML-Schlüsselwort. Die
  Generalisierung selbst ist richtig, sie steht als `Person <|-- Lehrende`.
- `direction LR` ist eine Mermaid-Anweisung und kein Modellelement. Sie ändert
  das Bild, nicht das Modell.
- Die Multiplizitäten sind an allen vier Assoziationen gesetzt und stimmen mit
  den Sätzen überein. Die Komposition Sprechstunde zu Zeitfenster ist mit `*--`
  an der richtigen Seite gezeichnet.
- Die Klassenliste deckt sich mit der Beschreibung. Keine Klasse erfunden,
  keine fehlt, keine Operation vorhanden.

## Klassendiagramm mit Regeln (`klassen-regeln.md`)

- Alle Typen sind jetzt fachlich. `Zeitfenster` bleibt ohne Attribute, wie es
  die Beschreibung verlangt, und wird als `class Zeitfenster` ohne Rumpf
  notiert. Das ist gültiges Mermaid, ergibt aber einen leeren Kasten. Wer die
  Klasse sichtbar machen will, schreibt einen Kommentar hinein.
- Der Dateiname täuscht: Die Datei heißt `klassen-regeln.md`, enthält aber ein
  Diagramm und darunter Erläuterungen. Die Regeln selbst stehen in
  `vergleich.md`, so verlangt es das Übungsblatt.
- Ein Punkt bleibt offen: Die Assoziation `Studierende "1" -- "0..*" Buchung :
  nennt` ist vom falschen Ende benannt. Die Buchung nennt die Person. Meine
  Regeln deckten das nicht ab.
- `Sekretariat "0..1" -- "1..*" Lehrende` liest „mehrere Lehrende“ als
  mindestens einen. Strenger wäre `2..*`, denn „mehrere“ heißt mehr als eine.
  Die Erläuterung in der Datei benennt diese Lesart selbst.
- Dachzeile, Klassen, Multiplizitäten und die Komposition sind sonst
  unverändert richtig.

## Zur Syntax

Beide Klassendiagramme benutzen nur `classDiagram`, `class … { … }`,
`<|--`, `*--`, `--` mit Multiplizität in Anführungszeichen und `: Beschriftung`.
Das sind die Formen, die Mermaid in `classDiagram` kennt. Kein Attribut enthält
ein Semikolon oder einen Zeilenumbruch, der den Block zerlegen würde.

Das Zustandsdiagramm benutzt `stateDiagram-v2`, den Start- und Endknoten `[*]`,
einen zusammengesetzten Zustand `state angeboten { … }` und Übergänge in der
Form `A --> B : Ereignis [Bedingung]`. Auch das sind die Formen aus der
Mermaid-Dokumentation, und sie entsprechen dem Beispiel mit der Tür aus dem
Übungsblatt.

Geprüft ist die Form am Text, nicht das gerenderte Bild. Wer das Bild sehen
will, öffnet die Datei in der Vorschau von VS Code oder legt sie auf
mermaid.live.
