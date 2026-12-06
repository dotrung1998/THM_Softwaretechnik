---
title: "Übung 3 — Aufgaben"
chapter: "ue03 · Aufgaben"
kind: uebung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ue03-anforderungen/ · 02_uebungen/ue03-anforderungen/seite.html"
tags: [uebung/ue03, thema/anforderungen, thema/systemkontext]
updated: 2026-12-06
---

# Übung 3 — Aufgaben

> [!note] Worum es geht
> Fünf Aufgaben führen vom Abgleich des Forks bis zum Pull Request. Dazwischen liegen drei Ergebnisse: Stakeholder und Systemkontext, die Zuordnung von Sätzen zu Anforderungsarten und eine eigene Anforderungstabelle. Jede Aufgabe schließt mit Kontrollfragen zur Selbstkontrolle.

## Aufgabe 0 — Vorbereiten

Rechner und Browser, 10 Minuten.

1. Fork und Rechner auf den neuen Stand bringen, wie in Übungsblatt 1 unter „Vor der nächsten Übung“ beschrieben. Danach gibt es das Verzeichnis `ue03/`.
2. Einen eigenen Branch anlegen, `mmustermann` durch den eigenen GitHub-Benutzernamen in Kleinbuchstaben ersetzen.

```bash
git switch -c ue03-mmustermann
```

3. Die Vorlage kopieren. Die Vorlage selbst bleibt unverändert.

```bash
cp -r ue03/_vorlage ue03/mmustermann
```

In `ue03/mmustermann/` liegen danach `kontext.md` und `anforderungen.md`. Die dritte Datei, `zuordnung.md`, entsteht erst in Aufgabe 2.

> [!tip] Warum die Datei aus Übung 2 fehlen kann
> `main` im eigenen Fork folgt allein dem Stand des Originalrepositorys. Die Dateien aus Übung 2 liegen dort erst, wenn der Pull Request gemergt ist. Bis dahin gibt es sie nur auf dem Branch `ue02-mmustermann`. Der neue Branch zweigt von `main` ab und enthält sie daher ebenfalls nicht. Ein Blick in den eigenen Fork auf den alten Branch genügt.

## Aufgabe 1 — Stakeholder und Systemkontext

Allein, auf dem Rechner, 20 Minuten. Ergebnis ist `kontext.md` mit drei Teilen.

**Stakeholder.** Ein Stakeholder ist eine Person oder Organisation, die direkt oder indirekt Einfluss auf die Anforderungen des Systems hat. Mindestens sechs Stakeholder sind in die Tabelle einzutragen, je mit einem Satz dazu, worauf sie Einfluss haben. Das Blatt mahnt ausdrücklich, nicht nur an die zu denken, welche später Termine anbieten oder buchen.

**Systemkontext.** Mindestens fünf Aspekte, mit denen das System umgehen muss, ohne dass sie Teil des Systems sind. Anzugeben ist jeweils die Art, also Person, System im Betrieb, Prozess, Ereignis oder Dokument, dazu ein Satz, warum der Aspekt zum Kontext gehört.

**Irrelevante Umgebung.** Zwei Dinge, welche es an der THM gibt, die für den Terminplaner aber keine Rolle spielen, je mit kurzer Begründung.

> [!warning] Perspektive
> Abzugrenzen ist in der SOLL-Perspektive, also für den Terminplaner, wie er künftig arbeiten soll, nicht für die heutige Lage. Der DFN-Terminplaner und Listen an der Bürotür gehören in der SOLL-Perspektive nicht zum Systemkontext, denn der neue Terminplaner soll sie ablösen. Als Systeme in Betrieb bleiben sie trotzdem eine Quelle von Anforderungen.

Die Kontrollfragen des Blatts zielen auf drei Punkte. Das Rechenzentrum ist Stakeholder, weil es das Hochschulkonto bereitstellt und das System betreiben soll, ohne dass dort jemand eine Sprechstunde bucht. Die Grenze zwischen Systemkontext und irrelevanter Umgebung legt fest, wie weit die Ermittlung reicht. Eine zu enge Grenze lässt Anforderungen fehlen, eine zu weite erzeugt Aufwand für Dinge, welche das System nicht berühren.

## Aufgabe 2 — Anforderung oder Lösung?

Allein, im Browser, 15 Minuten. Ergebnis ist `zuordnung.md`.

Im Stapel liegen Sätze, wie sie in einem frühen Entwurf der Spezifikation des Terminplaners stehen könnten. Jeder Satz wird der Art von Anforderung zugeordnet, welche er beschreibt. Nicht jeder Satz ist eine Anforderung. Manche beschreiben bereits, wie das System gebaut werden soll. Diese gehören in das vierte Fach, also in die Systemkonstruktion.

- Karten lassen sich ziehen oder nacheinander anklicken. Zurück in den Stapel geht es auf demselben Weg.
- Bei unsicheren Karten wird das Fragezeichen angeklickt. Die markierten Karten erscheinen im gelben Kasten unter den Fächern, dort ist zu jeder in einem Satz festzuhalten, was abgewogen wurde.
- Danach wird der GitHub-Benutzername eingetragen und `zuordnung.md` heruntergeladen. Die Datei gehört in das eigene Verzeichnis.
- Der Browser merkt sich den Stand, die Seite lässt sich zwischendurch schließen. Eine Auswertung erfolgt nicht, die Zuordnungen greift die Vorlesung wieder auf.

> [!tip] Die Probe für eine Lösung
> Als Probe taugt die Frage, ob der Fachbereich den Satz verstehen und bei der Abnahme beurteilen kann. Ob ein Termin nicht doppelt gebucht werden kann, beurteilt jedes Sekretariat. Wie die Komponenten „Buchung“ und „Kalender“ zusammenarbeiten, beurteilt es nicht. Hinter einer Lösung steht in der Regel eine Anforderung, die in die Spezifikation gehört, die Lösung selbst nicht.

## Aufgabe 3 — Eigene Anforderungen

Allein, auf dem Rechner, ohne Hilfsmittel, 25 Minuten. Ergebnis ist `anforderungen.md`.

Grundlage ist die Gesprächsnotiz aus Übung 2, also `ue02/mmustermann/notiz.md`, und die Beschreibung des Falls in Übungsblatt 2. Was dort nicht steht, darf angenommen werden, solange es zum Fall passt.

1. Mindestens acht Anforderungen in die Tabelle eintragen, davon mindestens zwei je Art. Jede steht in einem Satz, dazu der Stakeholder, von dem sie stammt, und die Art, also FA, QA oder RB. Keine Karte aus Aufgabe 2 darf wörtlich übernommen werden.
2. Mindestens eine implizite Anforderung aufnehmen, also eine, die im Gespräch niemand ausspricht, weil sie selbstverständlich erscheint. Unter der Tabelle ist in ein bis zwei Sätzen zu begründen, warum sie niemand genannt hat.
3. Die Datei als Commit festhalten, ehe weitergearbeitet wird.

```bash
git add ue03/mmustermann/anforderungen.md
git commit -m "Anforderungen für mmustermann"
```

> [!warning] Ohne Hilfsmittel
> Keine Suche im Netz und kein Sprachmodell. Der Grund ist praktisch: In einer späteren Übung prüft ein KI-Agent genau diese Datei, und der Vergleich mit der eigenen Fassung lohnt nur, wenn die Fassung die eigene ist. Der eigene Commit hält sie in genau dieser Fassung fest, spätere Änderungen zeigt Git Zeile für Zeile.

Die Datei enthält die dritte der drei Bedeutungen von Anforderung, also die dokumentierte Repräsentation. Das Bedürfnis liegt beim Stakeholder, die Fähigkeit soll später das System haben. Nur die Darstellung lässt sich prüfen, abstimmen und versionieren, und sie kann vom Bedürfnis abweichen.

## Aufgabe 4 — Einreichen

Rechner und Browser, 10 Minuten. Der Ablauf entspricht Übung 2.

```bash
git status
git add ue03/mmustermann
git commit -m "Ergebnisse der Übung 3 für mmustermann"
git push -u origin ue03-mmustermann
```

Danach im eigenen Fork auf „Compare & pull request“ klicken. Die Richtung prüfen: links das Originalrepository mit `main` als base, rechts der eigene Fork mit `ue03-mmustermann` als compare. Titel: „Übung 3: Ergebnisse von mmustermann“.

> [!warning] Was nicht in den Commit gehört
> Steht in `git status` eine Datei aus `_vorlage` oder aus `ue02/`, wurde etwas geändert, was nicht geändert werden sollte. Diese Änderungen bleiben außen vor.

## Vor der nächsten Vorlesung

Leseauftrag: das Kapitel zu den Bausteinen der Spezifikation in Siedersleben (2003), S. 49–63. Die Vorlesung setzt die Lektüre voraus. Beim Lesen liegt die eigene Gliederung aus Übung 2 bereit, `ue02/mmustermann/spezifikation.md`. Interessant ist, wo die eigenen Abschnitte in den Bausteinen wieder auftauchen und was dort vorkommt, woran nicht gedacht wurde.

## Prüfungsrelevant

- Stakeholder ist, wer Einfluss auf die Anforderungen hat, nicht wer das System benutzt.
- Systemkontext wird in der SOLL-Perspektive abgegrenzt, die irrelevante Umgebung darf außer Acht bleiben.
- Anforderung und Lösung sind über die Beurteilbarkeit durch den Fachbereich zu trennen, nicht allein am Wortlaut.
- Qualitätsanforderungen sind prüfbar zu formulieren, etwa mit Zahlen statt mit „einfach“.
- Eine implizite Anforderung fehlt leicht in der Spezifikation und wird dann zur Nachforderung.

## Quelle

- Übungsblatt: <https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/ue03-anforderungen/> (`02_uebungen/ue03-anforderungen/seite.html`), Abschnitte „Worum es geht“ bis „Zum Weiterlesen“.
- Repository: `03_repo_material/thm_wk-1208_softwaretechnik-uebungen/ue03/README.md`, `ue03/_vorlage/kontext.md`, `ue03/_vorlage/anforderungen.md`.
- Vorlesung: [[v03-00-ueberblick|V03 · Systemspezifikation]].
