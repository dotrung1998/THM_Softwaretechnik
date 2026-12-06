# Stakeholder und Systemkontext — Terminplaner für die THM

## Stakeholder

| Stakeholder | Worauf hat er Einfluss? |
|---|---|
| Lehrende | Sie legen Sprechstunden an, entscheiden über Ort, Dauer und Anzahl der Zeitfenster und sagen Termine ab. Damit bestimmen sie den größten Teil der fachlichen Anforderungen. |
| Studierende | Sie buchen und stornieren und sind die häufigsten Nutzer. Ihre Zahl und ihr Verhalten zur Prüfungszeit bestimmen die Anforderungen an Bedienbarkeit und Last. |
| Sekretariate | Sie legen Sprechstunden für betreute Lehrende an und brauchen den Überblick über Prüfungstermine. Sie bringen Anforderungen an Übersichten und Rechte mit. |
| Rechenzentrum der THM | Es stellt das Hochschulkonto und den Anmeldedienst bereit und soll das System betreiben. Daraus folgen Anforderungen an Anmeldung, Betrieb und Sicherheit. |
| Datenschutzbeauftragte oder Datenschutzbeauftragter der THM | Prüft, welche personenbezogenen Daten gespeichert werden dürfen und wie lange. Ohne Zustimmung zu Anliegen und Buchungshistorie ist das System nicht einführbar. |
| Prüfungsamt | Kennt die Regeln für Prüfungstermine und Anmeldefristen. Es bestimmt mit, wie Prüfungstermine im System erscheinen dürfen und wer sie sehen darf. |
| Fachbereich MND als Auftraggeber | Er finanziert das Projekt und entscheidet über Umfang, Einführungstermin und Abnahme. Er ist der Adressat jeder Nachforderung. |

## Systemkontext

| Aspekt | Art | Warum gehört er zum Kontext? |
|---|---|---|
| Anmeldedienst des Rechenzentrums | System im Betrieb | Der Terminplaner prüft die Anmeldung nicht selbst, sondern fragt diesen Dienst. Er muss mit ihm umgehen, ohne ihn zu enthalten. |
| Hochschulkonto der Beteiligten | Dokument | Aus ihm stammen Kennung und Name der Personen. Ohne diese Angaben lässt sich keine Buchung einer Person zuordnen. |
| Kalender der Beteiligten (iCal) | System im Betrieb | Der Terminplaner liefert Termine als iCal-Datei an diese Kalender. Das Format der Datei ist eine Schnittstelle nach außen. |
| Semester- und Vorlesungszeiten | Dokument | Sie legen fest, wann Sprechstunden stattfinden und wann die Lastspitze zur Prüfungsanmeldung auftritt. Das System muss diese Zeiten kennen, ohne sie zu verwalten. |
| Raumverwaltung der THM | Prozess | Sprechstunden brauchen Orte, und die Vergabe von Räumen läuft außerhalb des Terminplaners. Konflikte darum muss das System anzeigen, nicht lösen. |
| Prüfungsanmeldung | Ereignis | Zu Beginn der Prüfungsanmeldung buchen bis zu 2.000 Personen zugleich. Dieses Ereignis bestimmt die Anforderung an die Last. |
| Vorgaben des Datenschutzes | Dokument | Sie schränken ein, welche Daten gespeichert und wie lange sie aufbewahrt werden dürfen. Das System muss sich daran halten, ändern kann es sie nicht. |

## Irrelevante Umgebung

- Mensa-Speiseplan und Raumbelegung der Cafeteria — der Terminplaner bietet nur Sprechstunden an, und für Verpflegung gibt es kein Anliegen, das eine Buchung auslöst.
- Bibliothekssystem und Ausleihfristen — sie betreffen Studierende, aber keine Terminvereinbarung zwischen Lehrenden und Studierenden, und es gibt keine Schnittstelle dorthin.
