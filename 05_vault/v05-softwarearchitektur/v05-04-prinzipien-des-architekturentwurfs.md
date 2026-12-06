---
title: "Prinzipien des Architekturentwurfs"
chapter: "v05 · 02 Prinzipien des Architekturentwurfs"
kind: vorlesung
source: "https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v05-softwarearchitektur/ · PDF S. 42–59"
tags: [vorlesung/v05, thema/prinzipien, thema/separation-of-concerns]
updated: 2026-12-06
---

# Prinzipien des Architekturentwurfs

> [!note] Worum es geht
> Neun Prinzipien stehen auf der Übersichtsfolie. Eines davon wird vertieft, die Trennung von Verantwortlichkeiten, samt der Software-Kategorien 0, A, T, AT und R.

## Die neun Prinzipien

PDF S. 43 nennt nach Starke (2015, S. 65 ff.) diese Prinzipien:

| Prinzip | Kurzform |
| --- | --- |
| Strebe nach loser (geringer) Kopplung | wenige, schwache Abhängigkeiten zwischen Bausteinen |
| Strebe nach hoher Kohäsion | was zusammengehört, liegt beisammen |
| Trenne Verantwortlichkeiten und Belange | separation of concerns |
| Zerlege Systeme in Module | Gliederung in überschaubare Einheiten |
| Abstraktion, Kapselung und das Geheimnisprinzip | nur so viel zeigen, wie nötig |
| Konsistenz | gleiche Lösung für gleiche Probleme |
| Vermeide Redundanz (Don't Repeat Yourself, DRY) | keine doppelten Umsetzungen |
| Vermeide zyklische Abhängigkeiten | kein Kreis im Abhängigkeitsgraph |
| Erkläre angemessen | Entwurf und Entscheidungen nachvollziehbar machen |

> [!note] Was die Vorlesung vertieft
> Exemplarisch vertieft wird die Trennung von Verantwortlichkeiten. Die übrigen Prinzipien sind Gegenstand von Selbststudium und Übung. (PDF S. 44)

## Trennung von Verantwortlichkeiten

> [!note] Definition (PDF S. 45)
> Software, die sich mit verschiedenen Dingen gleichzeitig befasst, ist in jeder Hinsicht schlecht. Geben Sie den Bausteinen Ihrer Systeme jeweils spezifische Verantwortlichkeiten, Zuständigkeiten oder Aufgaben. Nennen Sie diese Verantwortlichkeiten beim Namen und beschreiben Sie sie in kurzen, präzisen Sätzen.

Der Albtraum des Programmierers sind zwei Belange, vermischt in wenigen Programmzeilen (Siedersleben 2003, S. 95): Technik, also Returncodes technischer APIs und die Frage „Ist die Datenbank verfügbar?“, und Anwendung, also fachliche Probleme wie „Kann die Buchung noch storniert werden?“.

> [!tip] Der Test nach Starke
> Kommen in der Beschreibung einer Verantwortlichkeit mehrere „und“ vor, könnten Sie versehentlich mehrere Belange vermischt haben. Jede Komponente lässt sich in einem Satz ohne „und“ beschreiben.

## Beispiel: eine Komponente, zwei Belange

PDF S. 46 zeigt die Deckungsprüfung im Schadensystem in der vermischten Form:

```java
Deckung pruefe(Schaden s) {
  Connection c = pool.hole();
  if (c == null) return FEHLER_DB;
  ResultSet r = c.query(SQL_VERTRAG, s.nr());
  if (!r.next()) return FEHLER_SQL;
  if (s.tag().isAfter(r.getDate("ENDE")))
    return NICHT_GEDECKT;
  if (!r.getString("SPARTEN").contains(s.art()))
    return NICHT_GEDECKT;
  return GEDECKT;
}
```

In zwei Zeilen steht beides nebeneinander. Die Regel ist fachlich, liest ihre Daten aber direkt aus Spalten der Tabelle. Ändert sich das Tabellenschema, muss die fachliche Regel angefasst werden. Ändert sich die Regel, steht man mitten im JDBC-Code.

Getrennt sehen die beiden Teile so aus (PDF S. 48):

```java
// Deckungsprüfung · fachlich
// Entscheidet, ob ein Schaden durch den Vertrag gedeckt ist.
Deckung pruefe(Schaden s) {
  Vertrag v = vertraege.finde(s.nr());
  if (!v.giltAm(s.tag())) return NICHT_GEDECKT;
  return v.deckt(s.art()) ? GEDECKT : NICHT_GEDECKT;
}

// Datenhaltung · technisch
// Holt Verträge aus der Datenbank.
Vertrag finde(VertragNr nr) {
  Connection c = pool.hole();
  ResultSet r = c.query(SQL_VERTRAG, nr);
  return VertragMapper.zuVertrag(r);
}
```

Die Deckungsprüfung kennt nur fachliche Begriffe (Vertrag, Schaden, Schadenart) und holt den Vertrag über eine Schnittstelle, ohne zu wissen, wie und wo er gespeichert ist. Die Datenhaltung implementiert diese Schnittstelle und kümmert sich um Verbindung und SQL (Foliennotiz zu PDF S. 48).

## Die Software-Kategorien: 0, A, T, AT, R

Siedersleben (2003, S. 95–97) ordnet die Belange nach Anwendung und Technik. Jede Software-Komponente gehört zu genau einer von vier Kategorien, ihrer „Blutgruppe“. R kommt als fünfte, akzeptable Mischform hinzu (PDF S. 50–56).

| Kategorie | Bedeutung | Beispiel |
| --- | --- | --- |
| 0 | unabhängig von Anwendung und Technik, also neutral | Behälter wie `Liste<E>`, Zustandsmodell, Klassenbibliotheken für Strings und Container |
| A | bestimmt durch die Anwendung, unabhängig von der Technik | Deckungsprüfung |
| T | unabhängig von der Anwendung, bestimmt durch die Technik | SQL-Zugriff, JDBC, ODBC, Express, Socket.IO |
| AT | bestimmt durch Anwendung und Technik | Deckungsprüfung, die selbst SQL absetzt |
| R | Übersetzer zwischen beiden, Repräsentation | `VertragMapper`, `CREATE TABLE` |

### 0-Software

> [!tip] Merksatz
> 0-Software ist ideal wiederverwendbar, für sich alleine aber ohne Nutzen.

0-Software implementiert immer ein abstraktes Konzept, etwa einen assoziativen Array oder ein Zustandsmodell. Man beachte den Unterschied zwischen einer neutralen Bibliothek wie `java.util` und einem technischen API wie JDBC, das den Zugriff speziell auf relationale Datenbanken ermöglicht (PDF S. 51).

```java
class Liste<E> {
  void fuegeAn(E element) { … }
  E hole(int position) { … }
}
class Zustandsmodell<Z, E> {
  void erlaube(Z von, E e, Z nach) { … }
  Z schalte(Z aktuell, E e) { … }
}
```

### A-Software

A-Software lässt sich wiederverwenden, wenn vorhandene Anwendungslogik ganz oder teilweise gebraucht wird. Der Code der fachlichen Klasse ist in allen drei Wegen derselbe: direkt eingebunden, als Bibliothek (JAR, DLL) oder als Dienst per REST (PDF S. 52).

```java
Deckung pruefe(Schaden s, Vertrag v) {
  if (!v.giltAm(s.schadentag()))
    return NICHT_GEDECKT;
  if (!v.deckt(s.schadenart()))
    return NICHT_GEDECKT;
  return GEDECKT;
}
```

### T-Software

T-Software lässt sich wiederverwenden, wenn ein neues System dieselbe technische Komponente einsetzt. Beispiele sind JDBC, ODBC, nodejs/Express oder Socket.IO, und alles, was ein Projekt selbst darauf aufsetzt, solange es keinen Begriff der Anwendung kennt (PDF S. 53).

```java
class SqlZugriff {
  List<Zeile> lese(String sql) {
    Connection c = pool.hole();
    try {
      ResultSet r = c.query(sql);
      return zeilenAus(r);
    } catch (SQLException e) {
      throw new DatenbankFehler(e);
    } finally { pool.gibZurueck(c); }
  }
}
```

### AT-Software

> [!warning] Zu vermeiden
> AT-Software befasst sich mit Technik und Anwendung zugleich. Sie ist schwer zu warten, widersetzt sich Änderungen, kann kaum wiederverwendet werden und ist daher zu vermeiden. (PDF S. 54)

Der Anteil an echter AT-Software, gemessen als Quotient von LoC, ist ein wichtiges Maß für die Qualität der Software-Architektur. Im besten Fall ist er Null, im schlechtesten Eins.

### R-Software

R-Software übersetzt fachliche Objekte in externe Repräsentationen (Zeilen einer Tabelle, ein Bildschirmformat, XML) und wieder zurück. Sie entsteht, wo A auf T trifft, und lässt sich häufig aus Metainformationen wie dem Datenmodell generieren (PDF S. 55).

> [!note] Definition (Siedersleben 2003, S. 96)
> R-Software transformiert fachliche Objekte in externe Repräsentationen und wieder zurück. Sie kann häufig aus Metainformationen generiert werden. R-Software ist die einzige akzeptable Art von AT.

```mermaid
flowchart LR
    A["Deckungsprüfung<br/>A-Software<br/>braucht einen Vertrag"] --> V["Vertrag"]
    V --> R["VertragMapper<br/>R-Software<br/>übersetzt"]
    R --> Z["Zeile"]
    Z --> T["SqlZugriff<br/>T-Software<br/>liefert eine Tabellenzeile"]
```

Zur Laufzeit liest der SQL-Zugriff (T) die Zeile und liefert sie als ResultSet. Der Mapper macht daraus einen Vertrag mit fachlichen Datentypen. Die Deckungsprüfung (A) bekommt einen Vertrag und weiß nichts von der Datenbank.

Zur Entwicklungszeit wird nur das Datenmodell mit den fachlichen Datentypen gepflegt, dazu eine kleine Typabbildung. Ein Generator erzeugt Tabelle und Mapper (PDF S. 57–59):

```java
class Generator {
  void erzeugeTabelle(Entitaetstyp e) {
    schreibe("CREATE TABLE ${gross(e.name)} (");
    for (Attribut a : e.attribute)
      schreibe("  ${gross(a.name)} ${sqlTyp(a.typ)},");
    schreibe("  PRIMARY KEY (${gross(e.schluessel)})");
    schreibe(");");
  }
  void erzeugeMapper(Entitaetstyp e) { … }
}
```

> [!tip] Wer was kennt
> Das Datenmodell kennt nur Begriffe der Anwendung. Der Generator kennt SQL und JDBC, aber keinen Vertrag, er ist damit T-Software. Beides zugleich kennt nur die Typabbildung, sie ist selbst R. Was der Generator schreibt, kennt wieder beides und ist R-Software.

## Prüfungsrelevant

- Die neun Prinzipien aufzählen können, mindestens Kopplung, Kohäsion, Trennung der Belange, DRY und zyklische Abhängigkeiten erklären.
- Trennung von Verantwortlichkeiten an einem Codebeispiel zeigen, vorher und nachher.
- Die Kategorien 0, A, T, AT, R definieren und je ein Beispiel zuordnen.
- Begründen, warum AT-Software zu vermeiden und R-Software akzeptabel ist.
- Den Zusammenhang zwischen R-Software und Generierung erklären.

## Quelle

- Foliensatz: `01_vorlesungen/v05-softwarearchitektur/v05-softwarearchitektur.pdf`, S. 42–59
- Foliennotizen: `01_vorlesungen/v05-softwarearchitektur/notizen.html` (Folie 24–32)
- Kursseite: <https://carstenlucke.github.io/thm_wk-1208_softwaretechnik/v05-softwarearchitektur/>

Weiter: [[v05-00-ueberblick|Überblick v05]] · [[v05-05-architekturmuster|Architekturmuster]]
