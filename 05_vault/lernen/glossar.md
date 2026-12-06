---
title: "Glossar — Softwaretechnik"
chapter: "Glossar"
kind: glossar
source: "Foliensätze V01–V05, V90 · Definitionen aus den Notizen, je mit Foliensatz und Seite verlinkt"
tags: [glossar, softwaretechnik]
updated: 2026-12-06
---

# Glossar — Softwaretechnik

Die Begriffe des Kurses, jeweils in der Fassung des Materials. Jeder Eintrag nennt die Notiz, in der die Definition steht und belegt ist. Begriffe, die im Material nicht vorkommen, stehen am Ende in einem eigenen Abschnitt, statt hier mit einer fremden Definition zu erscheinen.

## Grundbegriffe

**Software.** Sammelbezeichnung für Programme zusammen mit der zugehörigen Dokumentation und den Daten. Software ist damit ein umfassenderer Begriff als Programm. Siehe [[v01-01-was-software-ist|Was Software ist]].

**Systemsoftware.** Programme, die den Betrieb eines Rechensystems ermöglichen, etwa Betriebssysteme und Werkzeuge. Abzugrenzen von Anwendungssoftware, die fachliche Aufgaben löst. Siehe [[v01-01-was-software-ist|Was Software ist]].

**Softwareintensives System.** System, dessen wesentliche Eigenschaften durch eingebettete Software entstehen, etwa Fahrzeug, Medizingerät oder Anlage. Siehe [[v01-01-was-software-ist|Was Software ist]].

**Softwaretechnik.** Zielorientierte Bereitstellung und systematische Verwendung von Prinzipien, Methoden und Werkzeugen für die arbeitsteilige, ingenieurmäßige Entwicklung und Anwendung umfangreicher Softwaresysteme. Zielorientiert heißt Kosten, Zeit und Qualität. Siehe [[v01-05-softwaretechnik-als-disziplin|Softwaretechnik als Disziplin]].

**Softwarekrise.** Der Anlass der NATO-Konferenz 1968 in Garmisch: Software wurde als Kunststück Einzelner gebaut, nicht ingenieurmäßig. Der Tagungsbericht von 1969 prägte den Begriff. Siehe [[v01-06-geschichte-der-softwaretechnik|Geschichte der Softwaretechnik]].

**Vorgehensmodell.** Geordnete Folge von Phasen mit definierten Ergebnissen. Das Projektmodell nach Siedersleben ist das Modell dieses Kurses. Siehe [[v02-02-struktur-des-vorgehens|Struktur des Vorgehens]].

## Projekt und Vorgehen

**Projekt.** Vorhaben nach DIN 69901-5, gekennzeichnet unter anderem durch Einmaligkeit der Bedingungen. Die Einmaligkeit ist das Merkmal, das Projekt und Linienaufgabe trennt. Siehe [[v02-01-projektbegriff|Der Projektbegriff]].

**Projektmodell.** Ordnung des Erstellungsprozesses in drei Bestandteilen: Beteiligte und Rollen, Phasen mit Aktivitäten und Ergebnissen, Reihenfolge und Verschränkung der Phasen. Die Architektur ordnet die Software, das Projektmodell ordnet den Prozess. Siehe [[v02-02-struktur-des-vorgehens|Struktur des Vorgehens]].

**Phase.** Abschnitt des Vorgehens mit definiertem Ergebnis. Der Kurs zählt sechs: Studie, Systemspezifikation, Systemkonstruktion, Implementierung, Systemintegration und Systemeinführung, Wartung. Siehe [[v02-04-phasen-und-ergebnisse|Phasen und Ergebnisse]].

**Stufe.** Ein Release, kein Arbeitsschritt. Jede Stufe durchläuft das ganze Modell und endet mit einem produktiv nutzbaren Teilsystem. Siehe [[v02-05-stufen-und-iterationen|Stufen und Iterationen]].

**Iteration.** Wiederholung eines Abschnitts, um ein Zwischenergebnis schrittweise zu verbessern. Im kurz-iterativen Vorgehen laufen Spezifikations- und Realisierungsstrang versetzt. Siehe [[v02-05-stufen-und-iterationen|Stufen und Iterationen]].

**Rolle.** Bündel aus Verantwortung, Gestaltungsspielraum und Schnittstellen, besetzt durch eine Person. Rolle und Person sind nicht dasselbe. Siehe [[v02-03-beteiligte-und-rollen|Beteiligte und Rollen]].

**Lastenheft.** Anforderungsspezifikation, in der der Auftraggeber fordert. Siehe [[v03-01-definition-und-ziele|Definition und Ziele der Spezifikation]].

**Pflichtenheft.** Anforderungsspezifikation, in der der Auftragnehmer mit seiner Lösung antwortet. Siehe [[v03-01-definition-und-ziele|Definition und Ziele der Spezifikation]].

**Fachkonzept.** Ergebnis der Systemspezifikation aus Sicht des IT-Teams, Gegenstück zum Lastenheft des Fachbereichs. Siehe [[v02-04-phasen-und-ergebnisse|Phasen und Ergebnisse]].

## Anforderungen

**Anforderung.** Das Wort trägt drei Bedeutungen: das Warum beim Menschen, das Was beim System, die Form auf dem Papier. Siehe [[v03-03-requirements-engineering|Requirements Engineering]].

**Stakeholder.** Person oder Organisation, die direkt oder indirekt Einfluss auf die Anforderungen des betrachteten Systems hat, nach Pohl und Rupp 2021. Siehe [[v03-03-requirements-engineering|Requirements Engineering]].

**Requirements Engineering.** Systematischer und disziplinierter Ansatz zur Spezifikation und zum Management von Anforderungen, mit dem Ziel, die Wünsche der Stakeholder zu verstehen und die Gefahr zu mindern, am Bedarf vorbei auszuliefern. Siehe [[v03-03-requirements-engineering|Requirements Engineering]].

**Funktionale Anforderung.** Sagt, was das System tun soll. Siehe [[v03-03-requirements-engineering|Requirements Engineering]].

**Qualitätsanforderung.** Sagt, wie gut das System etwas tun soll, etwa Antwortzeit oder Verfügbarkeit. Sie prägt die Architektur stärker als die funktionalen Anforderungen. Siehe [[v03-11-nichtfunktionale-anforderungen|Nichtfunktionale Anforderungen]].

**Randbedingung.** Sagt, in welchem Rahmen die Lösung entstehen muss, etwa Technik, Recht oder Budget. Siehe [[v03-11-nichtfunktionale-anforderungen|Nichtfunktionale Anforderungen]].

**Nichtfunktionale Anforderung (NFA).** Sammelbegriff für Qualitätsanforderungen und Randbedingungen. Siehe [[v03-11-nichtfunktionale-anforderungen|Nichtfunktionale Anforderungen]].

**Prüfkriterium.** Festlegung, woran eine Anforderung messbar geprüft wird. Erst das Prüfkriterium macht eine Anforderung prüfbar. Siehe [[v03-11-nichtfunktionale-anforderungen|Nichtfunktionale Anforderungen]].

**Systemkontext.** Abgrenzung, was zum System gehört und was zu seiner Umgebung, nach Pohl und Rupp 2021. Siehe [[v03-04-anforderungen-ermitteln-und-dokumentieren|Anforderungen ermitteln und dokumentieren]].

**Geschäftsprozess.** Zeitliche und logische Folge von Arbeitsschritten, die Dinge erstellen, verändern oder weitergeben, nach Siedersleben 2003. Siehe [[v03-06-ablaeufe-und-funktionen|Abläufe und Funktionen]].

**Anwendungsfall (Use Case).** Folge von Interaktionen zwischen Akteuren und System, die das sichtbare Verhalten in der Sprache des Anwenders beschreibt und ein benutzbares Ergebnis liefert, nach Siedersleben 2003. Anwendungsfälle sind kontextfrei: derselbe Fall kann im Dialog, im Batch oder von einem Nachbarsystem gerufen werden. Siehe [[v03-06-ablaeufe-und-funktionen|Abläufe und Funktionen]] und [[v04-02-use-case-diagramme|UML-Use-Case-Diagramme]].

**Anwendungsfunktion.** Ausgelagerter fachlicher Algorithmus, auf den mehrere Anwendungsfälle verweisen, damit eine Regel nicht dreimal geschrieben wird. Siehe [[v03-06-ablaeufe-und-funktionen|Abläufe und Funktionen]].

**Bausteine der Spezifikation.** Gliederung nach Siedersleben in Gruppen: Projektgrundlagen (P), Abläufe und Funktionen (F, E), Daten (D), Benutzerschnittstelle (B), Nachbarsysteme (S) und nichtfunktionale Anforderungen (N). Siehe [[v03-05-bausteine-der-spezifikation|Bausteine der Spezifikation]].

**Querschnittskonzept.** Festlegung, die für viele Bausteine gilt, etwa Leseanleitung, Glossar oder Fehlerbehandlung. Siehe [[v03-12-querschnittskonzepte-und-leitsaetze|Querschnittskonzepte und Leitsätze]].

**Datenmodell.** Modell der Daten ohne Operationen, abzugrenzen vom Klassenmodell. Siehe [[v03-07-bausteingruppe-daten|Bausteingruppe Daten]].

## Modellierung und UML

**Modell.** Verkürzte, zweckbezogene Abbildung eines Originals, nach Stachowiak mit drei Merkmalen. Siehe [[v04-01-modellbegriff|Der Modellbegriff]].

**UML.** Unified Modeling Language, eine Notation und keine Methode. Sie sagt, wie ein Modell gezeichnet wird, nicht in welcher Reihenfolge vorzugehen ist. Siehe [[v04-00-ueberblick|V04 — Überblick]].

**Use-Case-Diagramm.** Bild der Akteure, Use Cases und ihrer Beziehungen innerhalb einer Systemgrenze. Siehe [[v04-02-use-case-diagramme|UML-Use-Case-Diagramme]].

**Akteur.** Rolle außerhalb der Systemgrenze, die mit dem System interagiert, als Person oder als fremdes System. Siehe [[v04-02-use-case-diagramme|UML-Use-Case-Diagramme]].

**«include» und «extend».** Zwei gerichtete Beziehungen zwischen Use Cases. «include» ruft einen Pflichtteil auf, «extend» ergänzt unter einer Bedingung an einem Erweiterungspunkt. Die Richtung des Pfeils und die Bedingung unterscheiden sie. Siehe [[v04-02-use-case-diagramme|UML-Use-Case-Diagramme]].

**Aktivitätsdiagramm.** Ablauf mit Aktionen, Entscheidungen, Zusammenführungen, Fork und Join, Kontrollfluss und Objektfluss. Siehe [[v04-04-aktivitaetsdiagramme|UML-Aktivitätsdiagramme]].

**Klassendiagramm.** Klassen mit Attributen und Operationen, Assoziationen mit Multiplizitäten, Generalisierung sowie Aggregation und Komposition. Siehe [[v04-05-klassendiagramme|UML-Klassendiagramme]].

**Multiplizität.** Anzahl der Objekte, die an einem Assoziationsende stehen dürfen, etwa `1`, `0..1`, `*`. Siehe [[v04-05-klassendiagramme|UML-Klassendiagramme]].

**Aggregation und Komposition.** Zwei Formen der Teil-Ganzes-Beziehung, unterschieden an der Raute. Die Komposition bindet den Teil stärker an das Ganze. Siehe [[v04-05-klassendiagramme|UML-Klassendiagramme]].

**Zustandsdiagramm.** Automat aus Zuständen und Übergängen. Ein Übergang trägt Ereignis, Bedingung und Effekt. Hierarchie und Nebenläufigkeit teilen einen Zustand auf verschiedene Weise. Siehe [[v04-06-zustandsdiagramme|UML-Zustandsdiagramme]].

**PlantUML und Mermaid.** Zwei Formate, in denen Diagramme als Text geschrieben werden. Der Kurs behandelt sie im Abschnitt Modellierungswerkzeuge als Alternative zum Zeichenwerkzeug. Siehe [[v04-07-modellierungswerkzeuge|Modellierungswerkzeuge]].

## Architektur

**Softwarearchitektur.** Struktur eines Systems aus Komponenten, ihren Beziehungen und den Prinzipien für Entwurf und Entwicklung, nach ISO/IEC/IEEE 42010. Das Wort trägt außerdem die Bedeutung der Lehre vom Entwurf. Siehe [[v05-02-was-ist-softwarearchitektur|Was ist Softwarearchitektur]] und [[v05-01-architekturbegriff|Der Architekturbegriff]].

**Komponente.** Baustein der Architektur mit definierten Merkmalen. Der Kurs nennt 5+1 Merkmale und weist darauf hin, dass es keine allgemein akzeptierte Definition gibt. Siehe [[v05-02-was-ist-softwarearchitektur|Was ist Softwarearchitektur]].

**Sicht.** Ausschnitt der Architektur für einen bestimmten Leserkreis. arc42 kennt Baustein-, Laufzeit- und Verteilungssicht, Siedersleben fünf Sichten. Siehe [[v05-03-sichten-der-architektur|Sichten der Architektur]].

**Architekturprinzip.** Regel für den Entwurf, etwa Trennung von Verantwortlichkeiten, geringe Kopplung und hohe Kohäsion. Siehe [[v05-04-prinzipien-des-architekturentwurfs|Prinzipien des Architekturentwurfs]].

**Architekturmuster.** Muster auf Systemebene, abzugrenzen vom Programmiermuster auf Codeebene. Siehe [[v05-05-architekturmuster|Architekturmuster]].

**Client/Server.** Rollenverteilung: der Client fragt an, der Server antwortet. Beide können sich kaskadieren, ein Server ist zugleich Client eines weiteren. Siehe [[v05-05-architekturmuster|Architekturmuster]].

**Schichtenarchitektur.** Mehrstufiger Aufbau, in der einfachsten Form mit Präsentation, Logik und Datenhaltung. Siehe [[v05-05-architekturmuster|Architekturmuster]].

**arc42.** Vorlage für Architekturbeschreibungen mit zwölf Kapiteln und zwei Leitfragen. Die Bausteinsicht gilt als wichtigste Sicht. Siehe [[v05-06-arc42|arc42]].

## KI-Agenten

**Large Language Model (LLM).** Modell, das das nächste Token vorhersagt. Es rechnet nicht, es schätzt Wahrscheinlichkeiten. Siehe [[v90-01-vom-chatbot-zum-ki-agenten|Vom Chatbot zum KI-Agenten]].

**KI-Agent.** System aus Modell und Harness, das in einem Kreislauf versteht, plant, handelt und prüft. Ein Chatbot antwortet, ein Agent handelt. Siehe [[v90-01-vom-chatbot-zum-ki-agenten|Vom Chatbot zum KI-Agenten]].

**Harness.** Die Software um das Modell herum, die Werkzeugwünsche prüft und ausführt. Das Modell selbst kann nichts anfassen. Siehe [[v90-01-vom-chatbot-zum-ki-agenten|Vom Chatbot zum KI-Agenten]].

**Tool Call.** Werkzeugwunsch des Modells, den das Harness gegen die Leitplanken prüft und dann ausführt. Siehe [[v90-01-vom-chatbot-zum-ki-agenten|Vom Chatbot zum KI-Agenten]].

**Coding Agent.** KI-Agent mit Werkzeugen für Dateien, Suche und Terminal, der im Repository arbeitet. Siehe [[v90-03-coding-agents|Coding Agents]].

**AGENTS.md.** Datei im Repository, die bei jedem Start gelesen wird und festhält, was für jeden Auftrag gilt. Siehe [[v90-03-coding-agents|Coding Agents]].

**MCP (Model Context Protocol).** Schnittstelle zwischen Modellen und Werkzeugen. Sie ersetzt M mal N Anbindungen durch M plus N, kostet dafür Kontext. Siehe [[v90-03-coding-agents|Coding Agents]].

**Leitplanken.** Berechtigungen des Agenten in drei Stufen: erlaubt, nachfragen, verboten. Siehe [[v90-03-coding-agents|Coding Agents]].

**Vibe Coding.** Programmieren ohne den Code zu lesen, geprägt von Andrej Karpathy 2025. Siehe [[v90-04-agentic-coding|Agentic Coding]].

**Agentic Coding.** Arbeiten mit Agenten mit prüfbarem Auftrag, Plan und Kontrolle des Ergebnisses. Siehe [[v90-04-agentic-coding|Agentic Coding]].

**Cognitive Debt.** Erosion des gemeinsamen Verständnisses im Team, weil Code schneller entsteht, als das Team ihn versteht. Siehe [[v90-04-agentic-coding|Agentic Coding]] und [[v02-06-bilanz-2026-cognitive-debt|Bilanz 2026]].

**Cognitive Offloading und Cognitive Surrender.** Gezielte Abgabe von Arbeit an den Agenten gegen ungeprüfte Übernahme. Siehe [[v90-04-agentic-coding|Agentic Coding]].

## Historische Marken aus V01

Diese Begriffe erscheinen im Zeitstrahl der Einführung, jeweils als Marke mit Jahreszahl. Die Notiz nennt Quelle und Einordnung.

**Wasserfallmodell.** Royce 1970, der die rein sequenzielle Form selbst für riskant hielt. Siehe [[v01-06-geschichte-der-softwaretechnik|Geschichte der Softwaretechnik]].

**Information Hiding.** Parnas 1971, ein Modul verbirgt eine änderbare Entwurfsentscheidung hinter einer Schnittstelle. Siehe [[v01-06-geschichte-der-softwaretechnik|Geschichte der Softwaretechnik]].

**Spiralmodell.** Boehm 1988, EntwicklungsUmläufe mit Risikobewertung vor jedem Schritt. Siehe [[v01-06-geschichte-der-softwaretechnik|Geschichte der Softwaretechnik]].

**Design Patterns.** Gamma, Helm, Johnson und Vlissides 1994, 23 Muster als gemeinsames Vokabular. Siehe [[v01-06-geschichte-der-softwaretechnik|Geschichte der Softwaretechnik]].

**Scrum.** Rahmenwerk, 1995 von Schwaber und Sutherland auf der OOPSLA vorgestellt, erster Scrum Guide 2010, aktuelle Fassung 2020. Im Material nur als historische Marke genannt. Siehe [[v01-06-geschichte-der-softwaretechnik|Geschichte der Softwaretechnik]].

**Agiles Manifest.** Snowbird 2001, vier Wertepaare und zwölf Prinzipien. Siehe [[v01-06-geschichte-der-softwaretechnik|Geschichte der Softwaretechnik]].

**DevOps.** Allspaw und Hammond 2009 mit „10+ Deploys per Day“, DevOpsDays in Gent im selben Jahr. Siehe [[v01-06-geschichte-der-softwaretechnik|Geschichte der Softwaretechnik]].

**Continuous Delivery.** Humble und Farley 2010, jede Änderung durchläuft eine automatisierte Pipeline. Siehe [[v01-06-geschichte-der-softwaretechnik|Geschichte der Softwaretechnik]].

**Microservices.** Lewis und Fowler 2014, eine Anwendung als Verbund kleiner, einzeln auslieferbarer Dienste. Siehe [[v01-06-geschichte-der-softwaretechnik|Geschichte der Softwaretechnik]].

**Git.** Verteiltes Versionsverwaltungssystem, 2005 von Linus Torvalds für den Linux-Kern geschrieben. Siehe [[ue01-01-grundlagen-versionsverwaltung|Grundlagen der Versionsverwaltung]].

**Pull Request.** Vorschlag, einen Branch in ein anderes Repository zu übernehmen, auf GitHub der übliche Weg für Beiträge. Siehe [[ue01-01-grundlagen-versionsverwaltung|Grundlagen der Versionsverwaltung]].

## Begriffe, die im Material nicht vorkommen

Diese Begriffe stehen in vielen Softwaretechnik-Glossaren. In den sechs Foliensätzen, den Foliennotizen, den Übungsblättern und dem Übungs-Repository dieses Kurses kommen sie nicht vor. Sie sind hier deshalb nicht definiert, eine Definition von außen wäre nicht durch das Material gedeckt.

| Begriff | Befund |
| --- | --- |
| SOLID | kein Treffer in Foliensätzen, Notizen und Übungen |
| MVC | kein Treffer |
| Observer | kein Treffer |
| Dependency Injection | kein Treffer |

Wer diese Begriffe für die Prüfung braucht, sollte das mit der Vorlesung klären. Der Kurs behandelt Architektur über Prinzipien und Muster, nicht über diese Abkürzungen. Siehe [[v05-04-prinzipien-des-architekturentwurfs|Prinzipien des Architekturentwurfs]].
