# Phasenplan — Terminplaner für die THM

GitHub-Benutzername: dotrung1998

## Studie

**Ergebnis der Phase:** Ein Angebot mit Aufwand, Kosten und einem groben Meilensteinplan. Auf seiner Grundlage entscheidet die THM, ob das Projekt startet.

- Die heutige Lage aufnehmen: wie Sprechstunden und Prüfungstermine bisher vereinbart werden und wo es hakt
- Aufwand schätzen und einen Meilensteinplan vorschlagen

## Systemspezifikation

**Ergebnis der Phase:** Die mit der THM abgestimmte Spezifikation: Abläufe, Daten und Anforderungen, so aufgeschrieben, dass die THM sie abnehmen kann.

- Mit Lehrenden und Sekretariaten Schritt für Schritt beschreiben, wie ein Sprechstundentermin gebucht wird
- Festlegen, welche Vorgänge ein KI-Agent über die API auslösen darf — z.B. freie Termine abfragen und buchen, aber keine Prüfungstermine absagen
- Bildschirmskizzen der Buchungsseite mit Studierenden durchgehen
- Festlegen, welche Angaben zu einem Termin gehören und wie Termine, Personen und Räume zusammenhängen
- Beschreiben, welche Termindaten mit dem Kalendersystem der Hochschule ausgetauscht werden
- Testfälle formulieren, an denen sich später zeigt, ob das System leistet, was vereinbart wurde

## Systemkonstruktion

**Ergebnis der Phase:** Der konstruktive Entwurf: das System in Komponenten mit ihren Schnittstellen, die gewählte Technik, der Entwurf der Datenhaltung.

- Eigenentwicklung, Anpassung einer Open-Source-Lösung und Kauf nebeneinanderstellen und nach Kosten und Nutzen bewerten
- Das System in Komponenten zerlegen — z.B. Terminverwaltung, Benachrichtigung, Anmeldung — und deren Schnittstellen festlegen
- Datenbank, Programmiersprache und Web-Framework auswählen
- Die API entwerfen: Endpunkte, Datenformat und die Anmeldung der KI-Agenten festlegen
- Mit einem technischen Prototyp prüfen, ob die Anmeldung über das Hochschulkonto funktioniert
- Festlegen, in welcher Reihenfolge die Komponenten gebaut werden und welche Zwischenziele gelten

## Implementierung

**Ergebnis der Phase:** Die fertig programmierten und einzeln getesteten Komponenten im Repository.

- Die Komponente „Benachrichtigung“ programmieren
- Die fertige Komponente „Terminverwaltung“ für sich testen, ehe sie mit anderen zusammenkommt

## Integration & Einführung

**Ergebnis der Phase:** Das integrierte, gegen die Testfälle geprüfte und von der THM abgenommene System im Betrieb.

- Die THM installiert das System in ihrer eigenen Umgebung und prüft es in eigener Verantwortung
- Terminverwaltung und Benachrichtigung zusammenführen und ihr Zusammenspiel gegen Testfälle prüfen
- Das System als Ganzes unter Federführung des Qualitätsbeauftragten gegen die Testfälle prüfen
- Mit einem KI-Agenten prüfen, ob sich ein Sprechstundentermin vollständig über die API buchen lässt
- Probebetrieb mit einem Fachbereich, ehe die ganze Hochschule umsteigt

## Wartung

**Ergebnis der Phase:** Behobene Fehler und umgesetzte Change Requests. Das System bleibt im Betrieb und wird gepflegt.

- Einen Fehler bei der Zeitumstellung beheben, den ein Sekretariat gemeldet hat
- Eine Hotline für Fragen der Anwenderinnen und Anwender besetzen
- Eine Warteliste für ausgebuchte Termine nachrüsten, die sich die Lehrenden nach einem Semester wünschen

## Bei welchen Karten waren Sie unsicher — und was haben Sie abgewogen?

- **Festlegen, in welcher Reihenfolge die Komponenten gebaut werden und welche Zwischenziele gelten** (Systemkonstruktion): Die Reihenfolge der Komponenten und die Zwischenziele ließen sich auch als Projektplanung der Studie zuschlagen. Ich habe mich für die Systemkonstruktion entschieden, weil dort erst feststeht, welche Komponenten es gibt und welche auf welche wartet.
- **Beschreiben, welche Termindaten mit dem Kalendersystem der Hochschule ausgetauscht werden** (Systemspezifikation): Der Datenaustausch mit dem Kalendersystem ist eine Schnittstelle nach außen. Welche Termindaten fachlich ausgetauscht werden, kann der Fachbereich beurteilen, das Format nicht. Deshalb steht die Karte in der Spezifikation, das Format gehörte in die Konstruktion.
- **Testfälle formulieren, an denen sich später zeigt, ob das System leistet, was vereinbart wurde** (Systemspezifikation): Testfälle kann man auch beim Systemtest schreiben. Ich habe sie zur Spezifikation gelegt, weil sie aus den Anforderungen folgen und schon dort zeigen, was sich überprüfen lässt.

<!-- zuordnung ue02-phasenplan: k01=implementierung k02=konstruktion k03=integration k04=spezifikation k05=wartung k22=spezifikation k06=konstruktion k07=studie k08=integration k09=konstruktion k10=spezifikation k11=wartung k12=implementierung k23=konstruktion k13=studie k14=spezifikation k15=konstruktion k16=integration k17=wartung k18=konstruktion k19=spezifikation k24=integration k20=integration k21=spezifikation | unsicher: k18 k19 k21 -->
