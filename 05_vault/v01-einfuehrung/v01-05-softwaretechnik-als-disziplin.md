---
title: "Softwaretechnik als Disziplin"
chapter: "v01 · 03 Was ist Softwaretechnik"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v01-einfuehrung/ · PDF S. 51–53"
tags: [vorlesung/v01, thema/softwaretechnik, thema/definition]
updated: 2026-12-06
---

# Softwaretechnik als Disziplin

> [!note] Worum es geht
> Der Abschnitt beantwortet die dritte Leitfrage der Vorlesung. Drei Definitionen aus der Literatur und ein Satz von Balzert legen fest, was Softwaretechnik ist. Danach ordnet die Vorlesung das Fach in die Informatik ein.

## Drei Definitionen

| Quelle | Definition |
| --- | --- |
| Fachgruppe Softwaretechnik der Gesellschaft für Informatik `[GI08]` | Die Ingenieurwissenschaft, die die kosteneffiziente Entwicklung von qualitativ hochwertiger Software behandelt |
| IEEE Standard Glossary `[IEEE90]` | The application of a systematic, disciplined, quantifiable approach to the development, operation, and maintenance of software. That is, the application of engineering to software. The study of approaches as in the first sentence |
| Brockhaus 2008 `[Broc08]` | Teilgebiet der Informatik, das sich mit Methoden und Werkzeugen für das ingenieurmäßige Entwerfen, Herstellen und Implementieren von Software befasst |

Alle drei Zitate sind nach Balzert (2009, S. 17) übernommen.

> [!tip] Der tragende Satz
> Softwaretechnik ist die zielorientierte Bereitstellung und systematische Verwendung von Prinzipien, Methoden und Werkzeugen für die arbeitsteilige, ingenieurmäßige Entwicklung und Anwendung von umfangreichen Softwaresystemen.
>
> Zielorientiert bedeutet die Berücksichtigung von Kosten, Zeit und Qualität.

> [!warning] Was in der Definition steckt
> Vier Bestandteile werden gern übersehen: Prinzipien, Methoden und Werkzeuge, die Arbeitsteilung, der Umfang der Systeme und die Ziele Kosten, Zeit, Qualität. Eine Definition, die nur „Software bauen“ sagt, greift zu kurz.

## Softwaretechnik als Teilgebiet der Informatik

Die Softwaretechnik ist eine Teildisziplin der Informatik. Die Kerninformatik gliedert sich in drei Bereiche. Die Softwaretechnik zählt zur Praktischen Informatik.

```mermaid
graph TD
    K[Kerninformatik] --> T[Theoretische Informatik]
    K --> P[Praktische Informatik]
    K --> TI[Technische Informatik]
    P --> S1[Softwaremanagement]
    P --> S2[Softwareentwicklung]
    P --> S3[Softwarequalitätsmanagement]
    S2 -.enthält.-> ST[Softwaretechnik]
```

Quelle der Gliederung: Balzert (2009, S. 18).

> [!note] Einordnung
> Die Vorlesung behandelt schwerpunktmäßig die Softwareentwicklung. Softwaremanagement und Softwarequalitätsmanagement stehen daneben als eigene Felder der Praktischen Informatik.

## Bezug zu den anderen Vorlesungen

Die drei Bereiche der Praktischen Informatik tauchen im Kurs wieder auf.

- Softwaremanagement und Projektstruktur: [[v02-02-struktur-des-vorgehens|Struktur des Vorgehens]].
- Anforderungen und Spezifikation: [[v03-01-definition-und-ziele|Definition und Ziele der Spezifikation]].
- Anforderungen und Prüfbarkeit: [[v03-03-requirements-engineering|Requirements Engineering]].

## Prüfungsrelevant

- Die drei Definitionen mit ihrer Quelle grob wiedergeben können.
- Den Balzert-Satz vollständig: zielorientiert, Prinzipien, Methoden, Werkzeuge, arbeitsteilig, ingenieurmäßig, umfangreiche Systeme.
- Zielorientiert heißt Kosten, Zeit, Qualität.
- Softwaretechnik gehört zur Praktischen Informatik, neben Softwaremanagement und Softwarequalitätsmanagement.
- Der Abschnitt schließt an [[v01-02-charakteristika-von-software|Charakteristika von Software]] an: Die Definition antwortet auf die Schwierigkeiten aus Teil 02.

## Quelle

- Foliensatz: `01_vorlesungen/v01-einfuehrung/v01-einfuehrung.pdf`, S. 51–53
- Foliennotizen: `01_vorlesungen/v01-einfuehrung/notizen.html`
- Zurück zum Überblick: [[v01-00-ueberblick|V01 · Überblick]]
