# Rollen — Terminplaner für die THM

Mitgearbeitet haben (GitHub-Benutzernamen, auch bei Einzelarbeit): @dotrung1998

## Der Kunde

| Bereich | Wer ist das an der THM? | Woran machen Sie es fest? |
|---|---|---|
| Fachbereich (eigentlicher Auftraggeber) | Der Fachbereich MND, vertreten durch die Lehrenden und Sekretariate, welche die Sprechstunden anbieten und verwalten | Er hat das Bedürfnis geäußert, stellt die Anwender und entscheidet, was das System leisten soll und ob es abgenommen wird |
| IT-Bereich | Das Rechenzentrum der THM | Es stellt das Hochschulkonto und die Systembasis bereit und soll den Betrieb übernehmen, gibt damit aber nicht vor, welche Sprechstunden das System verwalten muss |

## Das Projektteam

Vier Personen: A, B, C und D.

| Rolle | Wer |
|---|---|
| Projektmanager | A |
| Projektleiter | B |
| Chefdesigner | B |
| Entwickler | C und D |
| Qualitätsbeauftragter | D |

Diese Rollen haben wir zusammengelegt, da eine Person mit vier Beteiligten
mehrere Rollen tragen muss. Projektleiter und Chefdesigner liegen bei B, weil
der Entwurf im Alltag ohnehin von der Person kommt, welche das Team führt.
Entwickler und Qualitätsbeauftragter liegen bei D, weil C sonst allein
entwickelte und niemand die Arbeit des anderen prüfte.

Diese Rollen halten wir getrennt, da Projektmanager und Projektleiter
verschiedene Verantwortung tragen. A entscheidet über Personal, Budget und
Termine, B verantwortet die Qualität der Ergebnisse und berichtet an A. Wäre
beides dieselbe Person, meldete sich niemand den eigenen Bedarf.

## Drei Situationen

| Situation | Wer entscheidet? | Wer muss davon erfahren? |
|---|---|---|
| Ein Sekretariat wünscht sich während der Implementierung zusätzlich eine Raumbuchung. | Der Projektmanager gemeinsam mit dem Fachbereich, denn es ist eine Erweiterung des Auftrags mit Folgen für Aufwand und Termin | Projektleiter (plant die Umsetzung), Qualitätsbeauftragter (neue Testfälle), das Sekretariat als Antragsteller |
| Der Systemtest zeigt, dass Benachrichtigungen bei vielen gleichzeitigen Buchungen erst nach Minuten ankommen. | Der Projektleiter entscheidet über die technische Abhilfe, der Qualitätsbeauftragte bewertet, ob die Anforderung weiter verletzt ist | Projektmanager (Termin und Aufwand), Fachbereich, wenn die Ursache in einer Anforderung liegt |
| Um den Einführungstermin zu halten, braucht das Projekt zwei weitere Entwickler. | Der Projektmanager, denn er stellt Personal und Budget bereit | Projektleiter (Kapazität im Team), Qualitätsbeauftragter (Einarbeitung und Testlast), Fachbereich, wenn sich der Termin dadurch nicht halten lässt |
