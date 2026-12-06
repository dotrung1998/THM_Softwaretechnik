---
title: "Geschichte der Softwaretechnik"
chapter: "v01 · 03 Was ist Softwaretechnik"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v01-einfuehrung/ · PDF S. 54–57"
tags: [vorlesung/v01, thema/geschichte, thema/agil]
updated: 2026-12-06
---

# Geschichte der Softwaretechnik

> [!note] Worum es geht
> Drei Zeitstrahlen ordnen die Geschichte des Fachs. Der erste führt von 1968 bis 1998, der zweite von 1999 bis 2016, der dritte von 2017 bis 2026. Die Details zu jeder Marke stehen in den Foliennotizen und sind hier mit übernommen.

## Die Softwarekrise von 1968

Der Ausgangspunkt ist eine Lage, keine Erfindung. Programmsysteme der 60er Jahre wurden zunehmend komplexer, aber es gab

- keine geeigneten Programmiersprachen,
- keine geeigneten Methoden und Vorgehensweisen,
- keine geeigneten Werkzeuge.

Die Folie zeigt dazu zwei Diagramme. Das erste stellt die Entwicklung des Kostenverhältnisses von Software und Hardware gegenüber, mit einem steigenden Anteil der Software und darin der Pflege und Wartung. Das zweite zeigt Tendenzen im Wachstum der Software-Kosten als jährliche Kosten in Milliarden Dollar, Quelle Boehm (1987).

## 1968 bis 1998: Methoden und Modelle

Leitgedanke der Epoche: Software soll nicht länger als Kunststück Einzelner entstehen, sondern ingenieurmäßig, mit Methoden, Modellen und geplantem Vorgehen.

| Jahr | Marke | Was sie einführte |
| --- | --- | --- |
| 1968 | NATO-Konferenz zur Software-Krise | Der Begriff Software Engineering entsteht |
| 1968 | Dijkstra über die GOTO-Anweisung | strukturierte Programmierung |
| 1970 | Wasserfallmodell von Winston Royce | Phasenmodell |
| 1971 | David Parnas, Information Hiding | Kapselung hinter Schnittstellen |
| 1978 | Structured Analysis and System Specification | Anforderungen als Modell, nicht als Prosa |
| 1988 | Spiralmodell von Barry Boehm | Risiko steuert das Vorgehen |
| 1993 | Komponentenbasierte Entwicklung | Software aus Bausteinen |
| 1994 | Design Patterns, Gamma et al. | gemeinsames Vokabular für Entwürfe |
| 1997 | Unified Modeling Language | eine Notation für Modelle |

### Was die Foliennotizen ergänzen

- **NATO-Konferenz:** 7. bis 11. Oktober 1968 in Garmisch, veranstaltet vom NATO Science Committee, rund 50 Fachleute aus Industrie und Hochschule. Der Titel Software Engineering war bewusst provokant gewählt, maßgeblich von Friedrich L. Bauer. Software solle so verlässlich gebaut werden wie Brücken. Der Tagungsbericht von Naur und Randell (1969) prägte auch den Begriff Softwarekrise. 1969 folgte eine zweite Konferenz in Rom.
- **Dijkstra:** Leserbrief in den Communications of the ACM im März 1968. Die Überschrift „Go To Statement Considered Harmful“ stammt vom Herausgeber Niklaus Wirth, Dijkstras eigener Titel lautete „A Case against the GO TO Statement“. Kernaussage: Sprünge zerreißen den Zusammenhang zwischen Programmtext und Ablauf. Daraus entsteht die strukturierte Programmierung mit Sequenz, Verzweigung und Schleife.
- **Royce:** „Managing the Development of Large Software Systems“. Royce verwendet das Wort Wasserfall nicht und hält die rein sequenzielle Abfolge sogar für riskant. Er empfiehlt Rückkopplungen und einen Vorab-Durchlauf, „do it twice“. Der Name kam erst 1976 auf. Bekannt wurde ausgerechnet die Form, vor der Royce warnte.
- **Parnas:** zunächst als Bericht der Carnegie Mellon University, 1972 in den Communications of the ACM als „On the Criteria To Be Used in Decomposing Systems into Modules“. Ein Modul verbirgt eine Entwurfsentscheidung, die sich ändern kann, hinter einer Schnittstelle. Darauf beruhen Kapselung, Schnittstellen und später die Objektorientierung.
- **Strukturierte Analyse:** Tom DeMarco. Datenflussdiagramme, Data Dictionary und Mini-Spezifikationen, schrittweise verfeinert. Die Methode beherrschte die Analyse bis zur Objektorientierung der 1990er Jahre.
- **Spiralmodell:** IEEE Computer, Mai 1988. Entwickelt wird in Umläufen. Jeder beginnt mit Zielen und Alternativen, bewertet die Risiken und entscheidet erst dann über den nächsten Schritt.
- **Komponenten:** 1993 erscheint Microsofts Component Object Model (COM), 1991 bereits CORBA, 1997 folgen die JavaBeans. Doug McIlroy forderte „Mass Produced Software Components“ schon 1968.
- **Design Patterns:** 23 Entwurfsmuster in drei Gruppen, Erzeugung, Struktur, Verhalten. Wichtiger als die einzelnen Muster ist das gemeinsame Vokabular.
- **UML:** Grady Booch, James Rumbaugh und Ivar Jacobson führen bei Rational ihre drei Methoden zusammen. Im November 1997 nimmt die Object Management Group UML 1.1 als Standard an. UML 2.0 folgt 2005, aktuell ist Version 2.5.1 von 2017. UML ist eine Notation, kein Vorgehen.

## 1999 bis 2016: Agil, Cloud, DevOps

Leitgedanke der Epoche: nicht mehr der große Plan, sondern kurze Rückkopplungsschleifen, erst im Team, dann bis in den Betrieb.

| Jahr | Marke | Was sie einführte |
| --- | --- | --- |
| 1999 | Extreme Programming, Kent Beck | Test-First, Pair Programming, kurze Iterationen |
| 2001 | Manifest für Agile Softwareentwicklung | der Begriff agile Softwareentwicklung |
| 2003 | Domain-Driven Design, Eric Evans | Fachsprache und Modell als Kern des Entwurfs |
| 2005 | Git, Linus Torvalds | verteilte Versionsverwaltung, ab 2008 GitHub |
| 2006 | Amazon Web Services | Cloud Computing, Infrastruktur auf Abruf |
| 2009 | erste DevOpsDays in Gent | der Begriff DevOps |
| 2010 | Continuous Delivery, Humble und Farley | jederzeit auslieferbare Software, dazu der erste Scrum Guide |
| 2013 | Docker | Container, ab 2014 Kubernetes |
| 2014 | Microservices, Lewis und Fowler | kleine, fachlich geschnittene Dienste |

### Was die Foliennotizen ergänzen

- **XP:** hervorgegangen aus dem Chrysler-Projekt C3 ab 1996. Bewährte Praktiken werden ins Extreme getrieben: Tests vor dem Code, Programmieren zu zweit, fortlaufende Integration, Refactoring, kleine Releases. Viele dieser Praktiken sind heute Alltag.
- **Agiles Manifest:** 11. bis 13. Februar in Snowbird, Utah, 17 Unterzeichner, vier Wertepaare und zwölf Prinzipien. Die Wertepaare: Individuen und Interaktionen vor Prozessen und Werkzeugen, funktionierende Software vor umfassender Dokumentation, Zusammenarbeit mit dem Kunden vor Vertragsverhandlung, Reagieren auf Veränderung vor dem Befolgen eines Plans. Scrum selbst ist älter, Schwaber und Sutherland, OOPSLA 1995.
- **DDD:** Fachleute und Entwickler sprechen dieselbe Sprache, die Ubiquitous Language, und sie gilt jeweils in einem abgegrenzten Bereich, dem Bounded Context. Dieser Zuschnitt wird später zur Vorlage für Microservices.
- **Git:** geschrieben im April 2005 für die Entwicklung des Linux-Kerns, nachdem BitKeeper nicht mehr kostenlos verfügbar war. Verteilt heißt, jeder Klon enthält die vollständige Historie.
- **AWS:** im März 2006 startet S3, im August EC2. Infrastruktur wird per API bestellt und nach Verbrauch bezahlt, statt gekauft und aufgestellt. Das ist die Voraussetzung für DevOps und Continuous Delivery.
- **DevOps:** John Allspaw und Paul Hammond von Flickr zeigen im Juni 2009 auf der Velocity-Konferenz „10+ Deploys per Day“. Im Oktober veranstaltet Patrick Debois die ersten DevOpsDays in Gent, aus dem Namen der Tagung wird der Begriff.
- **Continuous Delivery:** jede Änderung durchläuft eine automatisierte Pipeline aus Bauen, Testen und Ausliefern. Der erste Scrum Guide erscheint im selben Jahr, aktuelle Fassung 2020.
- **Docker und Kubernetes:** Docker im März 2013, Kubernetes von Google im Juni 2014 verteilt und überwacht viele Container über viele Rechner.
- **Microservices:** März 2014, eine Anwendung als Verbund kleiner Dienste, jeder für sich auslieferbar. Der Preis ist die Komplexität eines verteilten Systems.

## 2017 bis 2026: Sprachmodelle und Coding Agents

Leitgedanke der Epoche: Die Maschine vervollständigt erst Zeilen (2021), beantwortet dann Fragen (2022) und bearbeitet schließlich ganze Aufgaben selbstständig (ab 2024/25).

| Jahr | Marke | Was sie einführte |
| --- | --- | --- |
| 2017 | Transformer, Vaswani et al. | Grundlage der Large Language Models |
| 2021 | GitHub Copilot | ein Sprachmodell vervollständigt Code im Editor |
| 2022 | ChatGPT | generative KI für alle, Programmieren im Dialog |
| 2023 | SWE-bench | echte GitHub-Issues als Benchmark, anfangs unter 2 Prozent gelöst |
| 2024 | autonome Coding Agents, MCP | Devin und SWE-agent, Model Context Protocol |
| 2025 | Coding Agents im Terminal und Repository | Claude Code, Codex, der Begriff Vibe Coding |
| 2025 | Agentic AI Foundation | MCP und AGENTS.md werden offene Standards |
| 2026 | stundenlange Selbstständigkeit | Spec-Driven Development |
| 2026 | Agenten rekonstruieren Software | Spiele dekompiliert, Adobe-Suite nachgebaut |

### Was die Foliennotizen ergänzen

- **Transformer:** „Attention Is All You Need“, NeurIPS 2017. Die Architektur verarbeitet eine Eingabe nicht Wort für Wort, sondern gewichtet über den Attention-Mechanismus alle Teile zugleich. Dadurch lässt sie sich auf sehr großen Textmengen trainieren.
- **Copilot:** Technical Preview im Juni 2021, allgemein verfügbar seit Juni 2022, anfangs auf Grundlage von OpenAI Codex. Das Modell schlägt die nächsten Zeilen vor, der Mensch nimmt an oder verwirft.
- **ChatGPT:** erscheint am 30. November 2022. Aus dem Vervollständigen wird ein Dialog.
- **SWE-bench:** Jimenez et al., Oktober 2023. Der Benchmark stellt echte Issues aus Open-Source-Repositories. Gelöst ist eine Aufgabe, wenn die Tests des Projekts durchlaufen. Das beste Modell löste anfangs 1,96 Prozent. Im September 2026 liegen die Spitzenwerte der Variante SWE-bench Verified bei über 95 Prozent, der Benchmark gilt als gesättigt, schwierigere Nachfolger wie SWE-bench Pro lösen ihn ab.
- **Autonome Agenten 2024:** Devin von Cognition im März, SWE-agent aus Princeton im April. Ein Agent plant selbst, liest Dateien, führt Befehle aus und prüft das Ergebnis in einer Schleife. Im November veröffentlicht Anthropic das Model Context Protocol als Schnittstelle zwischen Modellen und Werkzeugen.
- **2025:** Claude Code, Preview im Februar, allgemein verfügbar im Mai. OpenAI Codex als Cloud-Agent im Mai. Copilot Coding Agent. Vibe Coding prägt Andrej Karpathy im Februar 2025: programmieren, ohne den Code noch zu lesen. Für Wegwerfprojekte gemeint, als Arbeitsweise für Produktivsoftware umstritten.
- **Agentic AI Foundation:** gegründet im Dezember 2025 unter dem Dach der Linux Foundation. Anthropic stiftet MCP, OpenAI AGENTS.md, Block goose. Die Schnittstellen der Agenten gehören damit keinem einzelnen Hersteller mehr.
- **2026:** METR misst die Länge der Aufgaben, die Modelle mit 50 Prozent Erfolgsquote selbstständig lösen. Sie verdoppelt sich seit 2019 etwa alle sieben Monate und liegt Anfang 2026 im Bereich vieler Stunden. Spec-Driven Development, etwa GitHub Spec Kit und Kiro: erst die Spezifikation, dann der Agent. Dazu Context Engineering, also dem Agenten gezielt den Kontext bereitstellen, den er braucht.
- **Dekompilierung:** Chris Lewis führt das Nintendo-64-Spiel „Snowboard Kids“ mit parallel laufenden Coding Agents in 84 Tagen vollständig in lesbares C zurück, 2.145 Funktionen, Bericht vom 26. August 2026. Von Hand geführt brauchte der Nachfolger 596 Tage. Das Verfahren heißt Matching Decompilation: Der zurückgewonnene Code muss mit dem Original-Compiler Byte für Byte dasselbe Maschinenprogramm ergeben. Bei rund 4,8 Prozent der Commits griffen Experten ein.
- **Nachbau:** Das Projekt ArtCraft von Brandon Thomas, erster Commit am 30. September 2026, veröffentlicht sieben Open-Source-Programme in Rust als Gegenstücke zu Photoshop, Illustrator, Premiere und weiteren Adobe-Programmen. Rund 77 Prozent der Commits nennen ein Sprachmodell als Mitautor. Das Projekt bezeichnet sich als Clean-Room-Implementierung. Dass dabei dekompiliert wurde, ist eine öffentliche Vermutung, kein Beleg.
- **Clean-Room-Implementierung:** Nachbau einer Software, ohne ihren Quellcode zu kennen oder zu übernehmen. Ein Team beschreibt allein, was das Original tut. Ein zweites, davon getrenntes Team implementiert nur nach dieser Spezifikation. Das Urheberrecht schützt den Programmtext, nicht die Idee dahinter. Patente bleiben unberührt. Bekanntes Beispiel ist der Nachbau des IBM-PC-BIOS, Compaq 1982, Phoenix 1984.
- **Gemeinsamer Nenner:** Agenten sind dort am stärksten, wo ein maschinell prüfbares Ziel vorliegt. Ein vorhandenes Programm ist seine eigene Spezifikation.

> [!warning] Hinweis der Folie
> Produktnamen stehen als Beispiele ihrer Gattung. Der Markt ändert sich im Monatsrhythmus.

## Prüfungsrelevant

- 1968 NATO-Konferenz in Garmisch, Begriff Software Engineering, dazu die drei fehlenden Mittel: Sprachen, Methoden, Werkzeuge.
- Royce 1970 und die Pointe: Er warnte vor der sequenziellen Form, die später seinen Namen trug.
- Parnas 1971, Information Hiding, als Wurzel von Kapselung und Schnittstellen.
- 2001 agiles Manifest, vier Wertepaare.
- 2005 Git, 2009 DevOps, 2013 Docker, 2014 Microservices.
- 2017 Transformer, 2021 Copilot, 2022 ChatGPT, 2023 SWE-bench, 2024 autonome Agenten und MCP.
- Die drei Leitgedanken der Epochen in einem Satz: ingenieurmäßig, kurze Rückkopplung, selbstständige Agenten.

## Quelle

- Foliensatz: `01_vorlesungen/v01-einfuehrung/v01-einfuehrung.pdf`, S. 54–57
- Foliennotizen: `01_vorlesungen/v01-einfuehrung/notizen.html`, Notizen zu den Folien 48, 50 und 51
- Schaubild Softwarekosten: Boehm (1987), wie auf der Folie angegeben
- Zurück zum Überblick: [[v01-00-ueberblick|V01 · Überblick]]
