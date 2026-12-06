---
title: "Übung 2 — Lösungsskizze"
chapter: "ue02 · Lösungsskizze"
kind: uebung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ue02-projektmodell/ · 02_uebungen/ue02-projektmodell/seite.html"
tags: [uebung/ue02, thema/projektmodell, thema/rollen]
updated: 2026-12-06
---

# Lösungsskizze

> [!warning] Eigene Ausarbeitung, keine Musterlösung des Kurses
> Der Kurs vergleicht die Zuordnungen in der Übung gemeinsam und nennt kein Richtig oder Falsch. Diese Skizze zeigt eine begründbare Einordnung am Fall des Terminplaners. Sie stützt sich auf die Phasenergebnisse, die der Phasenplan des Blatts selbst mitliefert, und auf die Rollen aus der Vorlesung.

> [!note] Worum es geht
> Drei Dinge werden hier durchgespielt: die Zuordnung der Tätigkeiten zu den sechs Phasen, die Besetzung der Rollen im Vier-Personen-Team und der Umgang mit den drei Situationen aus Aufgabe 5.

## Der Phasenplan

Das Blatt liefert zu jeder Phase das Ergebnis mit, das an ihrem Ende steht. Daran lässt sich jede Tätigkeit prüfen.

| Phase | Ergebnis am Ende | Tätigkeiten am Fall Terminplaner |
| --- | --- | --- |
| Studie | Studie mit Ist-Analyse, bewerteten Lösungsvarianten und Projektvorschlag (Aufwand, Meilensteine) | Ist-Lage aufnehmen: wie Sprechstunden und Prüfungstermine heute vereinbart werden und wo es hakt. Eigenentwicklung, Anpassung einer Open-Source-Lösung und Kauf nebeneinanderstellen und bewerten. Aufwand schätzen und einen Meilensteinplan vorschlagen. |
| Systemspezifikation | Systemspezifikation: Anwendungsfälle, Datenmodell, Dialoge, Schnittstellen zu Nachbarsystemen und Testfälle | Mit Lehrenden und Sekretariaten beschreiben, wie ein Sprechstundentermin gebucht wird. Festlegen, welche Vorgänge ein KI-Agent über die API auslösen darf. Bildschirmskizzen der Buchungsseite durchgehen. Beschreiben, welche Termindaten mit dem Kalendersystem ausgetauscht werden. Testfälle formulieren. |
| Systemkonstruktion | Systemkonstruktion: Architektur mit Komponenten und Schnittstellen, gewählte Technik und Implementierungsplan | Das System in Komponenten zerlegen, etwa Terminverwaltung, Benachrichtigung, Anmeldung, und deren Schnittstellen festlegen. Datenbank, Programmiersprache und Web-Framework auswählen. Die API entwerfen: Endpunkte, Datenformat, Anmeldung der Agenten. Mit einem technischen Prototyp die Anmeldung über das Hochschulkonto prüfen. |
| Implementierung | Programmierte und einzeln getestete Komponenten | Die Komponente „Benachrichtigung“ programmieren. Die fertige Komponente „Terminverwaltung“ für sich testen. |
| Integration und Einführung | Integriertes, getestetes und vom Kunden abgenommenes System im Betrieb | Terminverwaltung und Benachrichtigung zusammenführen und ihr Zusammenspiel gegen Testfälle prüfen. Das System als Ganzes prüfen. Die THM installiert und prüft in eigener Verantwortung. Probebetrieb mit einem Fachbereich vor dem Umstieg der ganzen Hochschule. |
| Wartung | Laufendes System mit behobenen Fehlern und neuen Versionen | Einen Fehler bei der Zeitumstellung beheben. Eine Hotline besetzen. Eine Warteliste für ausgebuchte Termine nachrüsten. |

```mermaid
flowchart LR
    S["Studie"] --> SP["Systemspezifikation"]
    SP --> SK["Systemkonstruktion"]
    SK --> I["Implementierung"]
    I --> IE["Integration und Einführung"]
    IE --> W["Wartung"]
    SK -. "Prototyp wirkt zurück" .-> SP
    W -. "Change Request" .-> SP
```

> [!tip] Die Probe für Spezifikation gegen Konstruktion
> Kann der Fachbereich die Tätigkeit beurteilen? Den Ablauf einer Buchung ja, die Wahl des Web-Frameworks nicht. Bei der API gilt dieselbe Probe: Welche Vorgänge ein Agent auslösen darf, ist fachlich und gehört in die Spezifikation. Endpunkte und Datenformat sind technisch und gehören in die Konstruktion.

## Die Rollen

Der Kunde zerfällt in zwei Seiten. Der Fachbereich ist der Auftraggeber, bei ihm sitzen die Endanwender, also Lehrende, Studierende und Sekretariate. Der IT-Bereich, an der THM das Rechenzentrum, betreibt das System und stellt die Systembasis bereit. Er ist selbst Auftragnehmer des Fachbereichs.

```mermaid
flowchart TB
    subgraph K["Kunde THM"]
        FB["Fachbereich<br/>Auftraggeber<br/>Lehrende, Studierende, Sekretariate"]
        IT["IT-Bereich / Rechenzentrum<br/>Betrieb und Systembasis"]
    end
    subgraph T["Projektteam der Firma"]
        PM["Projektmanager<br/>Personal, Budget, Räume, Rollen"]
        PL["Projektleiter<br/>Qualität der Ergebnisse, Teamalltag"]
        CD["Chefdesigner"]
        EN["Entwickler"]
        QB["Qualitätsbeauftragter"]
    end
    FB -- "beauftragt" --> T
    FB -- "ist Auftraggeber von" --> IT
    PL -- "berichtet" --> PM
    PM -- "entscheidet über Ressourcen" --> FB
```

Bei vier Personen bleibt mindestens eine Doppelrolle. Zwei Rollen sollten getrennt bleiben: Entwickler und Qualitätsbeauftragter. Wer das eigene Ergebnis prüft, übersieht eher die eigenen Fehler, und unter Termindruck wird die Prüfung als Erstes gekürzt.

Projektmanager und Projektleiter lassen sich dagegen in einem kleinen Team zusammenlegen, wenn klar bleibt, wer was entscheidet. Der Projektmanager trägt die Gesamtverantwortung und stellt Personal, Budget und Räume bereit. Der Projektleiter verantwortet die Qualität der Ergebnisse und leitet das Team im Alltag.

## Die drei Situationen

| Situation | Wer entscheidet | Wer muss davon erfahren |
| --- | --- | --- |
| Ein Sekretariat wünscht während der Implementierung zusätzlich eine Raumbuchung | Der Auftraggeber, also der Fachbereich, über die Aufnahme. Der Projektleiter bewertet den Aufwand. | Das Entwicklungsteam, weil sich Umfang und Termin ändern. |
| Der Systemtest zeigt Verzögerungen bei Benachrichtigungen | Der Projektleiter mit dem Qualitätsbeauftragten und den Entwicklern, über die Behebung. | Der Auftraggeber, wenn der Termin betroffen ist, und der Projektmanager im Statusbericht. |
| Für den Einführungstermin werden zwei weitere Entwickler gebraucht | Der Projektmanager, denn er stellt Personal und Budget bereit. | Der Auftraggeber, weil zusätzliche Kosten entstehen, und das Team, das die neuen Personen einarbeitet. |

> [!warning] Die häufigste Verwechslung
> Der Projektleiter meldet den Bedarf, der Projektmanager entscheidet über die Ressource. Wer beides in eine Person legt, muss diese Trennung ausdrücklich festhalten.

## Typische Fehler

- Die Vorlage `_vorlage` bearbeitet statt der eigenen Kopie. `git status` zeigt es, ehe der Pull Request es zeigt.
- Den Branch vor dem `git pull` abgezweigt. Dann fehlt `ue02/` auf dem Branch.
- Die Zugabe in den Pull Request vergessen. Ein Push auf denselben Branch genügt, der Pull Request folgt dem Branch.
- Bei der Spezifikation eine fertige Gliederung abgeschrieben. Die Aufgabe verlangt den eigenen Entwurf, ohne Hilfsmittel.
- Beim Phasenplan die unsicheren Karten ohne Begründung gelassen. Der gelbe Kasten ist Teil der Aufgabe.
- In der Gruppe nur eine Person einreichen lassen. Der Bonuspunkt hängt am eigenen Pull Request.

## Quelle

- Übungsblatt: `02_uebungen/ue02-projektmodell/seite.html`, „Der Fall“, Aufgabe 2, 3 und 5 mit Kontrollfragen und Musterantworten
- Phasenergebnisse und Tätigkeitskarten: `03_repo_material/thm_wk-1208_softwaretechnik-uebungen/ue02/kraz/phasenplan.md`, wie vom Blatt heruntergeladen
- Repository-Handout: `03_repo_material/thm_wk-1208_softwaretechnik-uebungen/ue02/README.md`
- Vorlesung: [[v02-04-phasen-und-ergebnisse|Die sechs Phasen]], [[v02-03-beteiligte-und-rollen|Beteiligte und Rollen]]
- Kursseite: <https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ue02-projektmodell/>

Siehe auch [[ue02-01-aufgaben|Aufgaben]], [[ue02-00-ueberblick|Überblick Übung 2]], [[pruefungsvorbereitung]].
