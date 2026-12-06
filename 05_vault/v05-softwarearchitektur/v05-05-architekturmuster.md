---
title: "Architekturmuster"
chapter: "v05 · 03 Architekturmuster"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v05-softwarearchitektur/ · PDF S. 60–100"
tags: [vorlesung/v05, thema/architekturmuster, thema/client-server]
updated: 2026-12-06
---

# Architekturmuster

> [!note] Worum es geht
> Der Abschnitt trennt Architekturmuster von Programmiermustern, führt das Client/Server-Modell mit seinen vier Interaktionsformen ein und leitet daraus die mehrstufigen Architekturen 2-Tier, 3-Tier und n-Tier ab.

## Zwei Ebenen von Mustern

In der Softwarearchitektur finden sich Muster auf zwei Ebenen (PDF S. 61):

| | Architekturmuster | Programmiermuster (design patterns) |
| --- | --- | --- |
| Was | typische Konstellationen und Interaktionen verschiedener Komponenten | Lösungen für wiederkehrende Entwurfsprobleme innerhalb von Komponenten |
| Beispiele | Pipes & Filter, Client/Server-Modell, Schichtenarchitektur, mehrstufige Architekturen | Muster nach Gamma et al. (2001), etwa Fassade |
| Sichtbarkeit | prägt die Struktur des Systems | mit wenigen Ausnahmen auf der Architekturebene nicht oder nur ansatzweise sichtbar |

> [!tip] Merksatz
> In den meisten realen Systemen findet man drei, vier oder sogar alle Architekturmuster nebeneinander. (PDF S. 61, nach Shaw und Garlan 1996)

## Sechs Architekturansätze verteilter Systeme

PDF S. 62 nennt sechs Ansätze:

- **Client/Server-Modell**: das grundlegende Modell verteilter Systeme.
- **Objektorientiertes Modell**: Weiterentwicklung des Client/Server-Modells.
- **Komponentenbasiertes Modell**: Komponentenorientierung bezogen auf verteilte Systeme, etwa separation of concerns.
- **Dienstorientiertes Modell**: stellt Dienste (Services) als Bausteine verteilter Systeme in den Mittelpunkt.
- **Mehrstufige Architekturkonzepte** und kombinierte Architekturansätze, als kaskadierte Anwendung des Client/Server-Modells.
- **Peer-to-peer (P2P)**: Verteilung der Verarbeitung auf gleichrangige Partner und Rechnerknoten.

> [!note] Schwerpunkt
> Im Fokus stehen das Client/Server-Modell und die mehrstufigen Architekturen. (PDF S. 63)

## Client/Server-Modell

Das C/S-Modell ist der traditionelle Ansatz zur Strukturierung verteilter Systeme. Solange der Server-Prozess läuft, steht er für Client-Anfragen zur Verfügung. Charakteristik: ein kurzlebiger Client-Prozess kommuniziert mit einem langlebigen Server-Prozess (PDF S. 64).

> [!note] Definition
> Client ist der Dienstnutzer, Server der Diensterbringer. Ein Systembestandteil kann eine, aber auch beide Rollen einnehmen, etwa wenn ein Server weitere Diensterbringer einbezieht (Kaskadierung).

Client und Server sind also keine Arten von Rechnern oder Programmen, sondern Rollen in einer Interaktion (Foliennotiz zu PDF S. 77). Wer an einer Stelle Server ist, kann an einer anderen selbst Client sein.

### Request und Response

Die Kommunikation läuft in drei Schritten je Seite (PDF S. 65):

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>C: Anfrage formulieren und abschicken
    C->>S: Request
    S->>S: Request annehmen und ausführen
    S-->>C: Response
    C->>C: Ergebnis empfangen und verarbeiten
```

Client und Server liegen in getrennten Adressräumen. Die Kommunikation ist meist synchron.

### Rollen statt Rechner: das Beispiel

PDF S. 72 zeigt einen Onlinehändler und einen Zulieferer. Der Web Server ist Server für die Clients der Kundinnen und Kunden und zugleich Client des Application Servers, der die Bestellvorgänge vorverarbeitet. Dieser ist wiederum Client der Application Server für Lagerverwaltung und Kundendaten sowie, über einen Web Service, des Application Servers beim Zulieferer.

```mermaid
flowchart LR
    K["Client<br/>(Kundinnen und Kunden)"] --> WS["Web Server"]
    WS --> AS1["Application Server<br/>Bestellvorgänge"]
    AS1 --> AS2["Application Server<br/>Lagerverwaltung"]
    AS1 --> AS3["Application Server<br/>Kundendaten"]
    AS2 --> DB1[("Lagertabellen")]
    AS3 --> DB2[("Kundenstammdaten")]
    AS1 --> WSVC["Web Service"] --> AS4["Application Server<br/>beim Zulieferer"]
    AS4 --> DB3[("Datenbank")]
```

> [!tip] Kaskadierung
> Wird das Client/Server-Modell so hintereinander angewandt, spricht man von Kaskadierung. Sie ist die Grundlage der mehrstufigen Architekturen.

## Vier Interaktionsformen

PDF S. 79 stellt vier Formen gegenüber. Sie unterscheiden sich darin, was der Client nach dem Request tut (Foliennotiz zu PDF S. 79).

| Form | Verhalten des Clients | Wie die Antwort ankommt |
| --- | --- | --- |
| Synchrone Kommunikation | wartet auf den Reply und ist blockiert | direkt als Rückgabewert des Aufrufs |
| Zurückgestellte synchrone Kommunikation (deferred synchronous) | arbeitet weiter, prüft zyklisch einen Platzhalter | im Future, bis eine Prüfung es abholt |
| Asynchrone Kommunikation | arbeitet weiter, fragt nicht nach | über einen vorher registrierten Callback |
| Ein-Weg-Kommunikation (One-Way) | arbeitet weiter, Antwort wird nicht benötigt | keine Antwort |

### Synchron

Der Client übergibt seinen Kontrollfluss beim Absetzen des Aufrufs und wartet in blockiertem Zustand, bis sich der Server mit dem Ergebnis zurückmeldet. Einfach und gut beherrschbar, aber Parallelisierung ist nicht möglich. Deshalb werden entfernte Prozeduraufrufe typischerweise um asynchrone, nicht blockierende Aufrufmechanismen erweitert (PDF S. 78).

### Zurückgestellt synchron

> [!note] Future
> Ein Future (auch Promise) ist ein Platzhalter für ein Ergebnis, das es noch nicht gibt. Der Aufruf liefert ihn sofort zurück. Erzeugt wird er von der Middleware auf der Seite des Clients, dem Stub. Trifft der Reply ein, legt sie das Ergebnis hinein. Der Server merkt davon nichts, für ihn ist es ein gewöhnlicher Request. (Foliennotiz zu PDF S. 83)

Der Client arbeitet weiter und prüft das Future zyklisch, ohne zu blockieren. Die Prüfungen sind lokal, sie sind keine neuen Requests an den Server. Das zyklische Nachfragen heißt auch Polling. Hängt man an ein Future einen Callback, wird aus der zurückgestellten synchronen eine asynchrone Kommunikation.

### Asynchron

Der Client registriert vorab einen Callback und arbeitet weiter. Liegt das Ergebnis vor, ruft der Server die registrierte Funktion auf oder löst ein Ereignis aus. Der Client fragt also nicht nach, er wird benachrichtigt (PDF S. 86–88).

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Request + Callback ƒ
    C->>C: arbeitet weiter
    S->>S: bearbeitet Request
    S->>C: ruft ƒ auf
```

> [!warning] Callback über Adressräume
> Liegen Client und Server in getrennten Adressräumen, lässt sich keine Funktion übergeben. Der Client übergibt stattdessen eine Adresse, unter der er erreichbar ist, etwa eine Objektreferenz (Java RMI, CORBA) oder eine URL (Webhook). Für den Rückruf wird der Server damit selbst zum Client. Der Client muss dafür vom Server aus erreichbar sein, was Firewalls oft verhindern. (Foliennotiz zu PDF S. 86)

### Ein-Weg

Der Client arbeitet weiter, eine Antwort wird nicht benötigt, etwa beim Versand einer Protokollmeldung oder einer Benachrichtigung. Schill und Springer (2007) halten fest, dass Ein-Weg-Aufrufe nicht genügen, sobald der Client später doch ein Ergebnis braucht.

## 2-Tier-Architektur

2-Tier-Architekturen gehörten zu den ersten Verteilungsmodellen für Client/Server-Anwendungen, bekannt geworden mit 4GL-Sprachen und Stored Procedures. Die Anwendungslogik liegt in einer von drei Varianten (PDF S. 93–97):

| Variante | Wo die Anwendungslogik liegt | Konsequenz |
| --- | --- | --- |
| Fat Client | ganz beim Client, der direkt per ODBC oder JDBC auf die Datenbank zugreift | jede Änderung muss auf alle Clients |
| Verteilte Logik | teils beim Client, teils als Stored Procedures in der Datenbank | spart Netzverkehr, aber die Logik liegt an zwei Orten |
| Thin Client | ganz beim Server, in der 2-Tier-Architektur also in der Datenbank | zentral änderbar, aber an das Datenbankprodukt gebunden |

> [!warning] Grenze der 2-Tier-Architektur
> Zu wenig Flexibilität: Die Logik hängt am Client oder an der Datenbank, sie ist weder austauschbar noch replizierbar. (PDF S. 97, nach Hammerschall 2005)

## 3-Tier-Architektur

Durchgesetzt haben sich Architekturen mit drei oder mehr Stufen. Die drei Stufen sind (PDF S. 92):

| Stufe | Inhalt | Tier |
| --- | --- | --- |
| Präsentationsschicht | Benutzerschnittstelle und ggf. einige Vorverarbeitungsfunktionen auf dem Client | Client-Tier |
| Verarbeitungsschicht | Ebene der Anwendungslogik mit der eigentlichen serverseitigen Verarbeitung | Middle-Tier |
| Persistenzschicht | Datenebene mit der Verwaltung persistenter Datenbestände | Server-Tier |

```mermaid
flowchart TB
    subgraph Client-Tier
        P["Präsentationslogik"]
    end
    subgraph Middle-Tier
        A["Anwendungslogik"]
    end
    subgraph Server-Tier
        D["Datenhaltung"]
    end
    P --> A --> D
```

Nach Schill und Springer (2007, S. 23) lassen sich eindeutige Schnittstellen zwischen den Stufen festlegen, die eine unabhängige Modifikation der Stufen ermöglichen, etwa den Austausch der Datenbank. Die Anwendungsfunktionalität auf der mittleren Ebene ist leicht replizierbar, weil sie systematisch von Client- und Datenebene getrennt ist und meist keine längerfristigen Zustandsinformationen hält.

## 4-Tier- und n-Tier-Architektur

4- und n-Tier-Architekturen unterscheiden sich im Verhalten nicht mehr wesentlich von 3-Tier-Architekturen. Neben der Middle-Tier werden weitere Schichten zwischen Client- und Server-Schicht eingezogen, hier ein Web-Tier in der DMZ (PDF S. 98).

```mermaid
flowchart TB
    C["Client-Tier<br/>Webclient (Browser)"] --> F1{{Firewall}}
    F1 --> W["Web-Tier<br/>Webserver · DMZ"]
    W --> F2{{Firewall}}
    F2 --> A["Application-Tier<br/>Anwendungsserver"]
    A --> I["weitere Tiers<br/>z. B. Integration-Tier"]
    I --> D["Data-Tier<br/>Datenbankserver"]
```

> [!note] DMZ
> Die DMZ ist ein eigenes Netzsegment zwischen Internet und Intranet für Server, die von außen erreichbar sein müssen. Die äußere Firewall lässt aus dem Internet nur freigegebene Dienste hinein, die innere nur die Verbindungen ins Intranet, die der Webserver braucht. Wird ein Server in der DMZ übernommen, steht der Angreifer noch nicht im Intranet. (Foliennotiz zu PDF S. 98)

## Vergleich der Stufen

PDF S. 100 stellt die drei Formen gegenüber:

| | 2-Tier | 3-Tier | n-Tier |
| --- | --- | --- | --- |
| Aufbau | Client und Datenbank | Client, Anwendungsserver, Datenbank | weitere Stufen, etwa Web- und Integration-Tier |
| Vorteile | einfach aufgebaut, wenige Bausteine, schnell entwickelt mit 4GL und direktem Datenbankzugriff | klare Schnittstellen, Stufen unabhängig änderbar, mittlere Stufe replizierbar (Skalierbarkeit, Fehlertoleranz), Logik zentral | Stufen einzeln skalierbar und absicherbar (Firewall, DMZ), jede Stufe mit eigener Aufgabe und eigener Technik |
| Nachteile | Logik an Client oder Datenbank gebunden, skaliert schlecht, jeder Client hält eine eigene Verbindung | braucht Middleware, meist einen Application Server, ein Netzsprung mehr kostet Laufzeit und Entwicklungsaufwand | jeder Netzsprung kostet Laufzeit und ist eine Fehlerquelle, aufwendig in Betrieb, Verteilung und Fehlersuche |

> [!tip] Merksatz
> Jede weitere Stufe bringt Flexibilität und Skalierbarkeit und kostet Komplexität und Laufzeit. Die Zahl der Stufen ist eine Abwägung, so viele wie nötig, nicht so viele wie möglich.

## Prüfungsrelevant

- Architekturmuster und Programmiermuster unterscheiden, mit je einem Beispiel.
- Client und Server als Rollen erklären, Kaskadierung am Beispiel Onlinehändler und Zulieferer.
- Vier Interaktionsformen mit dem Verhalten des Clients beschreiben, Future und Callback erklären.
- 2-Tier in drei Varianten und 3-Tier in drei Schichten darstellen.
- Vor- und Nachteile der Stufen gegeneinander abwägen.

## Quelle

- Foliensatz: `01_vorlesungen/v05-softwarearchitektur/v05-softwarearchitektur.pdf`, S. 60–100
- Foliennotizen: `01_vorlesungen/v05-softwarearchitektur/notizen.html` (Folie 36–45)
- Kursseite: <https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v05-softwarearchitektur/>

Weiter: [[v05-00-ueberblick|Überblick v05]] · [[v05-03-sichten-der-architektur|Sichten der Architektur]] · [[v05-06-arc42|Die arc42-Methode]]
