# Spezifikation des Terminplaners — Gliederung und Beispiele

Mitgearbeitet haben (GitHub-Benutzernamen, auch bei Einzelarbeit): @dotrung1998

## 1 Ziel und Abgrenzung

Wozu das System da ist und was es ausdrücklich nicht leistet. Beispiel: "Der
Terminplaner vereinbart Sprechstunden zwischen Lehrenden und Studierenden. Er
ersetzt weder das Prüfungsverwaltungssystem noch die Raumvergabe, sondern
verweist für Räume auf die bestehende Raumplanung."

## 2 Beteiligte und Rollen

Wer mit dem System arbeitet und wer es betreibt, je mit den Rechten. Beispiel
als Tabelle: Lehrende (Sprechstunde anlegen, absagen, sperren), Studierende
(buchen, stornieren), Sekretariat (Sprechstunden für betreute Lehrende
anlegen), Rechenzentrum (betreiben, anbinden).

## 3 Systemkontext und Schnittstellen

Was außerhalb des Systems liegt und mit ihm zusammenarbeitet. Beispiel: "Der
Anmeldedienst des Rechenzentrums prüft das Hochschulkonto. Der Terminplaner
speichert keine Passwörter, sondern übernimmt nur die Kennung der
angemeldeten Person."

## 4 Funktionale Anforderungen

Die Leistungen, die das System erbringen soll, als Use-Cases mit Vorbedingung,
Ablauf und Ergebnis. Beispiel für "Zeitfenster buchen": Vorbedingung ist die
Anmeldung, der Ablauf steht als nummerierte Schrittfolge da, das Ergebnis ist
eine Buchung mit Bestätigung als iCal-Datei.

## 5 Daten und Datenmodell

Welche Angaben das System hält und wie sie zusammenhängen. Beispiel: "Eine
Sprechstunde hat Datum, Beginn, Ende und Ort und besteht aus mindestens einem
Zeitfenster zu 15 Minuten. Zu einem Zeitfenster gehört höchstens eine Buchung."

## 6 Qualitätsanforderungen

Eigenschaften, die messbar sein müssen. Beispiel: "Bei 2.000 gleichzeitigen
Buchungen zeigt das System eine Seite in weniger als zwei Sekunden an. Eine
Buchung ist in höchstens drei Schritten abgeschlossen."

## 7 Randbedingungen

Vorgaben, die das Projekt nicht ändern kann. Beispiel: "Die Anmeldung erfolgt
ausschließlich über das Hochschulkonto. Das System wird im Rechenzentrum der
THM betrieben. Personenbezogene Daten werden nach DSGVO verarbeitet."

## 8 Benachrichtigungen

Wer wann welche Nachricht bekommt. Beispiel als Tabelle: Absage einer
Sprechstunde (alle mit Buchung, sofort), Stornierung (die Lehrperson, sofort),
Buchungsbestätigung (die buchende Person, mit iCal-Datei).

## 9 Abnahmekriterien

Woran die THM bei der Abnahme erkennt, dass das System leistet, was vereinbart
war. Beispiel: "Abgenommen ist, wenn sich ein Sprechstundentermin vollständig
über die Oberfläche und über die API buchen und wieder stornieren lässt und
die Benachrichtigungen nachweisbar ankommen."

## 10 Glossar

Die Begriffe, die im Dokument eine feste Bedeutung haben. Beispiel:
"Sprechstunde ist der angebotene Termin einer Lehrperson an einem Datum.
Zeitfenster ist der kleinste buchbare Abschnitt einer Sprechstunde."
