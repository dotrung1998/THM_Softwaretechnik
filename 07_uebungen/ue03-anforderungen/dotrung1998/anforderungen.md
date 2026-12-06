# Anforderungen — Terminplaner für die THM

| Nr. | Anforderung | Stakeholder | Art |
|---|---|---|---|
| A01 | Studierende buchen ein freies Zeitfenster einer Sprechstunde und erhalten danach eine Bestätigung mit iCal-Datei. | Studierende | FA |
| A02 | Lehrende legen eine Sprechstunde mit Datum, Beginn, Ende und Ort an, und der Terminplaner teilt sie dabei in Zeitfenster zu 15 Minuten. | Lehrende | FA |
| A03 | Storniert jemand eine Buchung, benachrichtigt der Terminplaner die betroffene Lehrperson. | Lehrende | FA |
| A04 | Ist eine Sprechstunde ausgebucht, setzt der Terminplaner die Person auf Wunsch auf eine Warteliste. | Studierende | FA |
| A05 | Sekretariate legen Sprechstunden für die Lehrenden an, welche sie betreuen. | Sekretariate | FA |
| A06 | Eine Buchung ist für Studierende in höchstens drei Schritten abgeschlossen. | Studierende | QA |
| A07 | Bei 2.000 gleichzeitigen Zugriffen zeigt der Terminplaner eine Seite in weniger als zwei Sekunden an. | Rechenzentrum der THM | QA |
| A08 | Die Buchungsseite ist mit einem Screenreader vollständig bedienbar. | Studierende | QA |
| A09 | Die Anmeldung erfolgt ausschließlich über das Hochschulkonto, dessen Gültigkeit der Anmeldedienst des Rechenzentrums prüft. | Rechenzentrum der THM | RB |
| A10 | Personenbezogene Daten werden nach den Vorgaben der EU-DSGVO verarbeitet und nach dem Ende des Semesters gelöscht. | Datenschutzbeauftragte oder Datenschutzbeauftragter | RB |
| A11 | Die erste Ausbaustufe geht zum Sommersemester 2027 in Betrieb. | Fachbereich MND | RB |
| A12 | Der Terminplaner wird im Rechenzentrum der THM betrieben. | Rechenzentrum der THM | RB |
| A13 | Studierende sehen nur ihre eigenen Buchungen und nicht, wer sonst ein Zeitfenster gebucht hat. | Studierende | FA |

## Eine Anforderung, die niemand ausgesprochen hat

A13. Im Gespräch war nur davon die Rede, dass Studierende buchen und
stornieren, und für alle Beteiligten war selbstverständlich, dass niemand
fremde Buchungen sieht. Genau deshalb steht sie in keiner Notiz. Sie
entscheidet aber darüber, was die Buchungsseite anzeigen darf, und ein
Entwicklerteam ohne diesen Satz könnte die Namen aller Buchenden mitliefern,
ohne gegen eine ausgesprochene Anforderung zu verstoßen.
