---
title: "Übung 3 — Lösungsskizze am Terminplaner"
chapter: "ue03 · Lösungsskizze"
kind: uebung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ue03-anforderungen/ · 02_uebungen/ue03-anforderungen/seite.html"
tags: [uebung/ue03, thema/anforderungen, thema/loesungsskizze]
updated: 2026-12-06
---

# Übung 3 — Lösungsskizze am Terminplaner

> [!note] Worum es geht
> Eine durchgerechnete Skizze für die drei Ergebnisdateien. Sie zeigt die Form, nicht die einzig richtige Antwort. Wer die Übung bearbeitet, formuliert die Inhalte selbst und ohne Hilfsmittel.

> [!warning] Eigene Ausarbeitung, keine Musterlösung des Kurses
> Die Tabellen unten sind aus dem Fall und den Kontrollfragen des Blatts gebaut. Der Kurs liefert keine Lösung. Zahlen wie drei Schritte, 2.000 Personen und zwei Sekunden stammen aus den Kontrollantworten des Blatts. Alles andere ist Beispielinhalt und muss an der eigenen Gesprächsnotiz geprüft werden.

## Stakeholder in `kontext.md`

Sechs Stakeholder mit je einem Satz zum Einfluss. Die Liste zeigt das Muster, nicht eine vollständige Erhebung.

| Stakeholder | Worauf hat er Einfluss? |
| --- | --- |
| Lehrende | Sie bieten Sprechstunden und Prüfungstermine an, bestimmen also Dauer, Ort und Wiederholung der angebotenen Termine. |
| Studierende | Sie buchen Termine, bestimmen damit die Anforderungen an den Buchungsablauf und an die Sichtbarkeit freier Termine. |
| Sekretariate der Fachbereiche | Sie brauchen den Überblick über gebuchte Termine und beeinflussen Berichte, Auswertungen und Auskünfte. |
| Rechenzentrum der THM | Es stellt das Hochschulkonto bereit und soll das System betreiben, daraus folgen Anforderungen an Anmeldung, Betrieb und Sicherheit. |
| Datenschutzbeauftragte oder Datenschutzbeauftragter | Die Person beeinflusst, welche Daten sichtbar sind und wie lange sie gespeichert werden. |
| Prüfungsamt | Es kennt die Regeln für Prüfungstermine und beeinflusst Fristen sowie die Zuordnung von Terminen zu Prüfungen. |
| Studiengangsleitung | Sie beeinflusst, welche Terminarten je Studiengang vorgesehen sind und wer sie anlegen darf. |

## Systemkontext in `kontext.md`

Fünf Aspekte mit Art und Begründung, wieder in der SOLL-Perspektive.

| Aspekt | Art | Warum gehört er zum Kontext? |
| --- | --- | --- |
| Hochschulkonto und Anmeldedienst | System im Betrieb | Das System muss sich gegen diesen Dienst authentifizieren und darf kein eigenes Passwort führen. |
| E-Mail-Adressen der Beteiligten | Dokument | Bestätigungen und Einladungen gehen an diese Adressen, das System muss sie also kennen. |
| iCal-Datei als Ausgabe | Dokument | Die erste Ausbaustufe stellt Termine so bereit, das Format schränkt die Ausgabe ein. |
| Prüfungsordnung und Fristen | Dokument | Fristen und Regeln für Prüfungstermine kommen von außen und sind nicht verhandelbar. |
| Semesterkalender der THM | Prozess | Vorlesungszeit und Prüfungszeit bestimmen, in welchen Zeiträumen Termine überhaupt liegen dürfen. |

```mermaid
flowchart LR
    subgraph Kontext
        HK[Hochschulkonto]
        MAIL[E-Mail-Adressen]
        ORD[Prüfungsordnung]
        SEM[Semesterkalender]
        ICAL[iCal-Ausgabe]
    end
    TP[Terminplaner]
    L[Lehrende] --> TP
    S[Studierende] --> TP
    SEK[Sekretariate] --> TP
    TP --> HK
    TP --> MAIL
    TP --> ORD
    TP --> SEM
    TP --> ICAL
```

**Irrelevante Umgebung.** Zwei Beispiele mit Begründung.

- Mensa-Speiseplan. Der Terminplaner bucht keine Essenszeiten und schneidet keine Termine mit dem Mensabetrieb, der Speiseplan berührt die Anforderungen nicht.
- Bibliothekskatalog. Er verwaltet Medien, nicht Termine, eine Verbindung ist weder vorgesehen noch nötig.

## Anforderungen in `anforderungen.md`

Acht Anforderungen, mindestens zwei je Art. Die Nummern folgen der Vorlage.

| Nr. | Anforderung | Stakeholder | Art |
| --- | --- | --- | --- |
| A01 | Lehrende legen Sprechstundentermine mit Datum, Uhrzeit, Dauer und Ort an. | Lehrende | FA |
| A02 | Studierende sehen die freien Termine einer oder eines Lehrenden und buchen einen davon. | Studierende | FA |
| A03 | Sekretariate rufen je Fachbereich alle gebuchten Termine eines Zeitraums ab. | Sekretariate | FA |
| A04 | Das System stellt die gebuchten Termine einer Person als iCal-Datei zum Herunterladen bereit. | Studierende | FA |
| A05 | Die Anmeldung erfolgt über das Hochschulkonto, ein eigenes Passwort führt das System nicht. | Rechenzentrum | RB |
| A06 | Eine Buchung ist für Studierende in höchstens drei Schritten abgeschlossen. | Studierende | QA |
| A07 | Bei 2.000 gleichzeitig angemeldeten Personen antwortet die Terminliste in höchstens zwei Sekunden. | Studierende | QA |
| A08 | Das System läuft im Rechenzentrum der THM. | Rechenzentrum | RB |

> [!tip] Warum die Art zählt
> A01 bis A04 beschreiben Fähigkeiten des Systems, also funktionale Anforderungen. A06 und A07 beschreiben Qualitäten, die prüfbar formuliert sind, also Qualitätsanforderungen. A05 und A08 schränken den Lösungsraum ein, ohne eine Funktion zu beschreiben, also Randbedingungen. A05 wäre eine Lösung, wenn das Projekt die Anmeldung selbst gestalten dürfte. Sie ist Randbedingung, weil das Hochschulkonto vorgegeben ist.

**Die implizite Anforderung.** A09: Studierende sehen die Buchungen anderer Studierender nicht, nur die eigene Buchung. Niemand hat das im Gespräch genannt, weil Sichtbarkeit von Fremdbuchungen als selbstverständlich gilt. Genau deshalb fehlt sie leicht in der Spezifikation, und was fehlt, ist bei der Abnahme nicht geschuldet.

## Was die Skizze an Aufgabe 2 zeigt

Die Karte „Eine Buchung ist für Studierende in höchstens drei Schritten abgeschlossen“ ist eine Qualitätsanforderung, weil drei Schritte bei der Abnahme zählbar sind. Der Satz „Das Buchen soll einfach sein“ betrifft dieselbe Qualität, ist aber nicht prüfbar, weil jede Person unter „einfach“ etwas anderes versteht.

Die Karte „Die API nimmt Anfragen als REST-Aufrufe entgegen und antwortet in JSON“ beschreibt eine Lösung, solange das Projekt die API selbst gestaltet. Sie wird zur Randbedingung, wenn die THM REST und JSON vorgibt, etwa weil die KI-Agenten der Hochschule nur diesen Weg unterstützen. Ob ein Satz Anforderung oder Lösung ist, hängt damit auch daran, woher er kommt.

## Prüfungsrelevant

- Stakeholder und Systemkontext sind vor der Ermittlung zu klären, beide in der SOLL-Perspektive.
- Funktionale Anforderung, Qualitätsanforderung und Randbedingung sind über den Inhalt zu trennen, nicht über die Länge des Satzes.
- Prüfbare Qualitätsanforderungen nennen Maß und Bedingung.
- Die implizite Anforderung ist die Lücke, welche die Abnahme teuer macht.

## Quelle

- Übungsblatt: <https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ue03-anforderungen/> (`02_uebungen/ue03-anforderungen/seite.html`), Aufgaben 1 bis 3 samt Kontrollfragen.
- Fall: `02_uebungen/ue02-projektmodell/seite.html`, Abschnitt „Der Fall“.
- Vorlagen: `03_repo_material/thm_wk-1208_softwaretechnik-uebungen/ue03/_vorlage/kontext.md` und `anforderungen.md`.
- Vorlesung: [[v03-03-requirements-engineering|Requirements Engineering]], [[v03-11-nichtfunktionale-anforderungen|Nichtfunktionale Anforderungen]].
