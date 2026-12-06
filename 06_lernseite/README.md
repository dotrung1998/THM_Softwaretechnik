# Softwaretechnik · Lernserver

Eine Lernseite zur Veranstaltung **WK_1208 Softwaretechnik** (THM, Campus Friedberg, Fachbereich MND, Prof. Dr. Carsten Lucke), gebaut als einzelne HTML-Datei im Stil eines Discord-Servers. Alles läuft lokal, ohne Netz und ohne Konto.

## Öffnen

Doppelklick auf `index.html` im Finder. Die Seite öffnet sich im Standardbrowser. Es gibt keinen Server, keine Installation und keine Abhängigkeit nach außen, auch keine externen Schriften oder Skripte.

Wenn der Browser die Datei aus einem anderen Ordner öffnet, funktionieren die Links auf die Foliensätze nicht mehr. Deshalb muss der Ordner `06_lernseite/` im Arbeitsverzeichnis der Veranstaltung bleiben, also neben `01_vorlesungen/` und `02_uebungen/`.

## Aufbau

Ein Server, 18 Kanäle, 111 Nachrichten. Jeder Kanal ist ein Kapitel oder eine Aufgabe, jede Nachricht hat Autor, Rolle, Zeitstempel und am Fuß eine Quellenangabe mit Folie und Link ins PDF.

| Gruppe | Kanal | Inhalt |
| --- | --- | --- |
| Start | `#willkommen-&-regeln` | Legende, Aufbau des Servers, Bedienung, Regeln, Quellenstand |
| Start | `#00-organisatorisches` | Wochenplan, Bonuspunkte, Abgabeweg, Leseaufträge, Dateipfade |
| Vorlesung | `#v01-einfuehrung` | Softwarebegriff, Komplexitätsarten, sieben Veränderungen mit Bilanz 2026, Zeitstrahlen, Status quo |
| Vorlesung | `#v02-projektmodell` | Projektbegriff, sechs Phasen, Rollen, Kunde und IT-Bereich, Stufen und Iterationen, Cognitive Debt |
| Vorlesung | `#v03-systemspezifikation` | Ziele, Lesergruppen, WAS und WIE, alle 17 Bausteine von P1 bis E2, Leitsätze |
| Vorlesung | `#v04-modellierung-uml` | Modellbegriff nach Stachowiak, Use-Case, Aktivität, Klasse, Zustand, Werkzeuge und Diagramme als Text |
| Vorlesung | `#v05-softwarearchitektur` | Außen- und Innensicht, Komponentenmerkmale, Sichten, Prinzipien, Blutgruppen, Client/Server, n-Tier, arc42 |
| Vorlesung | `#v90-ki-agenten` | LLM, Chatbot gegen Agent, Harness und Schleife, Kontext, MCP, Berechtigungen, Agentic Coding, Triple Debt |
| Übungen | `#ue01-git-github` | Fork, Branch, Commit, Pull Request, Sync vor der nächsten Übung |
| Übungen | `#ue02-projektmodell` | Fall Terminplaner, Markdown, 24 Tätigkeiten zu sechs Phasen, Gliederungsentwurf |
| Übungen | `#ue03-anforderungen` | Stakeholder und Systemkontext, 16 Sätze zu FA, QA, RB und Lösung, eigene Anforderungen |
| Übungen | `#ue04-coding-agent` | opencode einrichten, AGENTS.md, Sitzung exportieren und auswerten |
| Übungen | `#ue05-skills-werkzeuge` | Skill für das Corporate Design, Steckbrief-Verzeichnis, eigener Agent mit Werkzeug |
| Übungen | `#ue06-modellierung` | Vier UML-Diagramme je von Hand und als Text, PlantUML und Mermaid |
| Werkzeuge | `#glossar` | 51 Begriffe alphabetisch, dazu der Spickzettel mit Zahlen, Faustregeln und Prüfsteinen |
| Werkzeuge | `#quiz` | 14 Fragen mit Begründung und Quelle |
| Werkzeuge | `#lernfortschritt` | die zwölf Kapitel, gemerkte Nachrichten, Zurücksetzen |
| Werkzeuge | `#changelog` | Umfang, Herkunft, was fehlt und warum, technische Hinweise |

## Bedienung

- **Suche:** `Strg` + `K` (auf dem Mac `Cmd` + `K`) oder `/` durchsucht alle Kanäle, mit Tastatur auswählbar, `Esc` schließt.
- **Blättern:** `j` und `k` oder `Alt` + Pfeiltasten wechseln den Kanal, oben rechts gibt es zusätzlich Knöpfe.
- **Adressen:** jeder Kanal hat eine Adresse wie `#v03-systemspezifikation`, Zurück und Vorwärts des Browsers funktionieren.
- **Gelesen:** ein Kapitel zählt erst, wenn man in ihm ganz unten angekommen ist. Wer nur kurz hineinsieht, verändert den Zähler nicht. Oben rechts lässt sich der Haken von Hand setzen oder wieder abwählen. Der Zähler steht in der Seitenleiste, `0/12` bis `12/12`.
- **Sprache:** jede Nachricht trägt oben die Tabs `DE` und `VI`. `DE` ist der Originaltext, `VI` die vietnamesische Fassung mit derselben Gliederung, denselben Tabellen und derselben Reihenfolge der Absätze. Fachbegriffe stehen beim ersten Vorkommen zusätzlich auf Deutsch in Klammern, weil die Klausur deutsch ist. Die Wahl bleibt je Nachricht gespeichert (`swt.lang.v1`), die Suche findet beide Fassungen.
- **Threads:** oben rechts öffnet `Threads` die Notizen des Kanals. Jeder Thread steht danach unter seinem Kanal in der Seitenleiste und als Karte im Kanal, bei der Nachricht, aus der er entstanden ist. Die Karte öffnet den Thread im Panel rechts, mit Datum, Notizen und Eingabefeld. `Enter` schickt eine Notiz ab, `Umschalt` + `Enter` macht eine neue Zeile. Wer das Feld verlässt, dessen Text wird ebenfalls als Notiz gespeichert, ein Entwurf geht also nicht verloren. Auf eine Notiz zeigen und `löschen` klicken entfernt sie, auf einem Gerät ohne Maus steht der Knopf dauerhaft sichtbar. Alles bleibt lokal (`swt.threads.v1`).
- **Thread aus einer Nachricht:** auf eine Nachricht zeigen und `#` klicken. Der Titel wird aus der Nachricht vorbelegt und lässt sich vor dem Anlegen ändern. Ab 1200 Pixel Breite rückt das Panel den Kanal zusammen, darunter legt es sich darüber.
- **Merken:** auf eine Nachricht zeigen, `★` klicken. Die Liste steht in `#lernfortschritt`.
- **Profile:** rechts ein Profil wählen, um nur dessen Nachrichten zu sehen.
- **Quiz:** eine Antwort anklicken, die Begründung erscheint sofort, der Punktestand bleibt gespeichert.
- **Schmal:** unter 900 Pixel Breite wird die Kanalliste zum ausklappbaren Menü, unter 1180 Pixel verschwinden die Profile.

Der Fortschritt liegt im `localStorage` des Browsers unter den Schlüsseln `swt.read.v2`, `swt.bookmarks.v2`, `swt.quiz.v2`, `swt.lang.v1` und `swt.threads.v1`. Es gibt keine Übertragung und kein Konto.

Die Werkzeugkanäle `#glossar` und `#quiz` bleiben deutsch. Dort stehen Begriffe und Prüfungsfragen, die im Wortlaut der Klausur gebraucht werden, deshalb gibt es dort keine zweite Fassung.

## Quellenstand

Alle Inhalte stammen aus den veröffentlichten Unterlagen der Veranstaltung. Es gibt keine erfundenen Zahlen und keine Platzhalter.

| Quelle | Ort | Verwendung |
| --- | --- | --- |
| Sechs Foliensätze, 61 bis 199 Seiten | `01_vorlesungen/` | Inhalt der sechs Vorlesungskanäle, je Nachricht mit Foliennummer und Seitensprung im PDF |
| Foliennotizen zu ausgewählten Folien | `01_vorlesungen/<vXX>/notizen.html` | Zahlen, Studien und Einordnungen, vor allem in V01, V02 und V90 |
| Sechs Übungsblätter | `02_uebungen/<ueXX>/seite.html` | Aufgaben, Zeiten, Abgaben, Kontrollfragen, Kartensätze k01 bis k24 und k01 bis k16 |
| Offline-Spiegel der Veranstaltungsseite | `00_site/` | Wochenplan, Fallbeschreibungen, Formulierungen |
| Externe Belege, 79 Notizen | `04_quellen/` | Siedersleben 2003, Pohl und Rupp 2021, Stachowiak 1973, Balzert 2009, arc42, Glinz 2020, Robertson und Robertson 2012 |

Bei Widersprüchen gilt die Folie, nicht diese Seite. Wo eine Folie nur ein Bild zeigt, steht hier die Aussage des Bildes als Text und ist als Beschreibung gekennzeichnet.

### Was fehlt, und warum

- **Termine und Fristen:** stehen in keinem der Dokumente. Verbindlich ist der Moodle-Kurs.
- **Die Live-Demos aus V90:** Ship It!, The Counting Agents und Agent Party brauchen einen Modellzugang und laufen nicht offline. Sie sind beschrieben, nicht nachgebaut.
- **Die animierten Abbildungen der Übungsblätter:** sie sind Schrittfolgen im Browser. Hier stehen Standbilder mit Beschreibung.
- **Musterlösungen der Betreuung:** gibt es zu den Diagrammen nicht. Die Skizzen in den Übungskanälen sind aus Aufgabe und Kontrollfragen hergeleitet und als Skizze gekennzeichnet.

## Ändern

Alles steht in `index.html`, ohne Build-Schritt. Die Kanäle sind Abschnitte der Form `<section class="view" id="kanalname" data-name="…" data-topic="…" data-chapter="…" hidden>`, die Nachrichten darin `<article class="msg" data-author="CL" id="m-…">`. Die Navigation in der Seitenleiste steht oben in der Datei, die Kanalliste im Skript unter `CHAPTERS` und in den `data-target`-Attributen der Kanalknöpfe.

Ein neuer Kanal braucht vier Dinge: einen Abschnitt, einen Knopf in der Seitenleiste, einen Eintrag in `CHAPTERS`, falls er zum Lernfortschritt zählen soll, und einen Link in `#willkommen-&-regeln`. Diagramme sind handgeschriebenes Inline-SVG oder CSS-Kästen mit Pfeilen, keine Bilddateien.

Die zweisprachigen Fassungen liegen gesammelt im Block `<div id="i18n" hidden>` am Ende des Rumpfes, je Nachricht ein `<div class="lang-vi" data-msg="m-…">`. Beim Laden verschiebt das Skript den Block in die Nachricht und legt die Tabs `DE` und `VI` an. Wer eine Übersetzung ändert, ändert dort den Text und lässt die Tag-Struktur unverändert, sonst brechen Tabellen und Diagramme.

Threads liegen nicht im HTML, sondern in `localStorage` unter `swt.threads.v1`, je Kanal eine Liste aus `{id, msgId, title, at, posts, draft}`. Die Karten im Kanal und die Einträge in der Seitenleiste werden beim Laden und nach jeder Änderung aus diesem Speicher neu gezeichnet.

Stand: 06.12.2026, Fassung 1.1.
