# Handzeichnungen — was auf welches Blatt gehört

Die vier Dateien `hand-usecase.jpg`, `hand-aktivitaet.jpg`, `hand-klassen.jpg`
und `hand-zustand.jpg` in diesem Verzeichnis sind **Platzhalter**, keine
Zeichnungen. Auf jedem steht groß „PLATZHALTER“. Sie müssen durch Fotos der
eigenen Bleistiftzeichnungen ersetzt werden, und zwar unter genau demselben
Dateinamen. Ein Agent kann nicht mit dem Bleistift zeichnen, deshalb dieser
Text.

Reihenfolge laut Übungsblatt: erst zeichnen, dann fotografieren, dann den
Agenten fragen. Die Zeichnung wird nach dem Vergleich nicht mehr nachgebessert,
was auffällt, kommt in `vergleich.md`.

## Blatt 1 — `hand-usecase.jpg`

Use-Case-Diagramm des Terminplaners nach Beschreibung 1, Hochformat oder quer,
ein Blatt.

- **Systemgrenze:** ein Rechteck mit der Beschriftung „Terminplaner“. Alle
  Use-Cases stehen darin, alle Akteure draußen.
- **Akteure links:** Studierende, Lehrende, Sekretariate. **Akteur rechts:**
  Anmeldedienst des Rechenzentrums, gezeichnet als System-Akteur mit
  `«system»` oder als Kasten, weil er außerhalb des Terminplaners liegt.
- **Use-Cases im Rechteck:** Sprechstunde anlegen, Zeitfenster buchen, Buchung
  stornieren, Auf Warteliste setzen, Sprechstunde absagen, Gebuchte
  benachrichtigen, Lehrperson benachrichtigen, Buchung als iCal-Datei
  herunterladen.
- **Beziehungen zwischen Use-Cases:** „Auf Warteliste setzen“ mit
  `«extend»`-Pfeil auf „Zeitfenster buchen“, und am erweiterten Use-Case der
  **Erweiterungspunkt** `ausgebucht` angeschrieben. „Sprechstunde absagen“ und
  „Buchung stornieren“ binden je eine Benachrichtigung mit `«include»` ein,
  der Pfeil zeigt vom einbindenden zum eingebundenen Use-Case.
- **Akteur-zu-Use-Case-Linien:** Studierende zu buchen, stornieren und iCal,
  Lehrende zu anlegen und absagen, Sekretariate zu anlegen, Anmeldedienst zu
  „Anmeldung prüfen“.
- **Anmelden** nicht als eigenen Use-Case zeichnen, sondern als Vorbedingung
  an den Rand schreiben, z.B. „Vorbedingung: mit dem Hochschulkonto
  angemeldet“.

## Blatt 2 — `hand-aktivitaet.jpg`

Aktivitätsdiagramm zu „Zeitfenster buchen“ nach Beschreibung 2, quer, zwei
Bahnen.

- **Zwei Bahnen (Partitionen):** links „Studentin“, rechts „Terminplaner“.
  Jede Aktion steht in der Bahn dessen, der sie ausführt.
- **Startknoten** oben, **Endknoten** unten.
- **Verzweigung „angemeldet?“** nach dem Auswählen der Sprechstunde. Der Weg
  „nein“ führt über „mit dem Hochschulkonto anmelden“ wieder zusammen, dafür
  ein **Zusammenführungsknoten** vor dem Anzeigen der freien Zeitfenster.
- **Schleife:** „freie Zeitfenster anzeigen“ → „eines auswählen und Anliegen
  eintragen“ → „prüft, ob das Zeitfenster noch frei ist“. Bei „inzwischen
  vergeben“ zurück an das Anzeigen, mit Zusammenführung an derselben Stelle.
- **Gabelung und Vereinigung:** nach „Buchung eintragen“ drei Zweige zugleich:
  Bestätigung mit iCal-Datei an die Studentin, Lehrperson benachrichtigen,
  Zeitfenster als gebucht vermerken. Danach Vereinigung und Endknoten.
- **Warteliste:** Ist beim Anzeigen kein Zeitfenster mehr frei, bietet der
  Terminplaner die Warteliste an. Nimmt die Studentin an, wird sie
  eingetragen, und der Ablauf endet in einem eigenen Endknoten.

## Blatt 3 — `hand-klassen.jpg`

Klassendiagramm als Datenmodell nach Beschreibung 3, quer.

- **Klassen mit Attributen und fachlichen Datentypen,** keine Operationen:
  Person (Kennung, Name), Lehrende (Titel), Studierende (Studiengang),
  Sekretariat (Bezeichnung, Raum), Sprechstunde (Datum, Beginn, Ende, Ort),
  Zeitfenster (keine eigenen Angaben), Buchung (Zeitpunkt der Buchung,
  Anliegen).
- **Generalisierung:** Lehrende und Studierende erben von Person, Pfeil mit
  nicht gefülltem Dreieck zur Oberklasse.
- **Komposition:** gefüllte Raute an der Sprechstunde, `1` dort, `1..*` am
  Zeitfenster, weil ein Zeitfenster mit der Sprechstunde gelöscht wird.
- **Multiplizitäten an jedem Ende:** Lehrperson `1` zu Sprechstunde `0..*`,
  Zeitfenster `1` zu Buchung `0..1`, Studierende `1` zu Buchung `0..*`,
  Sekretariat `0..1` zu Lehrende `1..*`.
- **Kein `id`, keine technischen Typen** wie String oder Date, keine
  Hilfsklasse und kein Status-Attribut am Zeitfenster.

## Blatt 4 — `hand-zustand.jpg`

Zustandsdiagramm eines Zeitfensters nach Beschreibung 4, quer.

- **Oberzustand „angeboten“** mit den Unterzuständen frei, gebucht und
  gesperrt. Startpfeil in den Oberzustand, darin nach „frei“.
- **Übergänge mit Ereignis und, wo nötig, Bedingung in eckigen Klammern:**
  frei → gebucht (buchen), gebucht → frei (stornieren [mehr als zwei Stunden
  vor Beginn]), frei → gesperrt (sperren), gesperrt → frei (freigeben).
- **Vom Oberzustand aus:** angeboten → abgesagt (Sprechstunde absagen). Der
  Übergang gilt damit aus allen drei Unterzuständen.
- **Beginn erreicht:** gebucht → wahrgenommen, frei → verfallen, gesperrt →
  verfallen.
- **Endzustände:** abgesagt, wahrgenommen und verfallen haben keinen Übergang
  mehr hinaus, jeder endet im Endknoten.

## Beim Fotografieren

- Die Standortangabe der Kamera vorher abschalten, das Übungsrepository ist
  öffentlich. Alternativ ein Bildschirmfoto des Fotos ablegen, darin steht
  kein Standort.
- Quer fotografieren, sodass das Blatt formatfüllend und gerade zu lesen ist.
- Dateiname exakt `hand-usecase.jpg`, `hand-aktivitaet.jpg`, `hand-klassen.jpg`
  oder `hand-zustand.jpg`. `.png` wäre ebenfalls zulässig, dann muss der alte
  Platzhalter gelöscht werden.
