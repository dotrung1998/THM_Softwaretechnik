# Zustandsdiagramm — ein Zeitfenster

Selbst übertragen aus der Zeichnung auf Papier, ohne Agenten. Grundlage ist
Beschreibung 4 in `fall.md`.

```mermaid
stateDiagram-v2
    [*] --> angeboten : anlegen

    state angeboten {
        [*] --> frei
        frei --> gebucht : buchen
        gebucht --> frei : stornieren [mehr als zwei Stunden vor Beginn]
        frei --> gesperrt : sperren
        gesperrt --> frei : freigeben
        gebucht --> wahrgenommen : Beginn erreicht
        frei --> verfallen : Beginn erreicht
        gesperrt --> verfallen : Beginn erreicht
    }

    angeboten --> abgesagt : Sprechstunde absagen
    abgesagt --> [*]
    wahrgenommen --> [*]
    verfallen --> [*]
```

Der Oberzustand `angeboten` fasst frei, gebucht und gesperrt zusammen. Das
Absagen gilt damit aus allen drei Zuständen, so wie die Beschreibung es sagt,
und braucht nur einen Übergang statt drei gleicher.

`abgesagt`, `wahrgenommen` und `verfallen` haben keinen Übergang mehr hinaus.
Sie sind Endzustände, ein Zurück gibt es nicht.
