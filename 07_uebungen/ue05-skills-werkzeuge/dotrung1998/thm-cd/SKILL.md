---
name: thm-cd
description: Corporate Design der Technischen Hochschule Mittelhessen (THM) für Webseiten, HTML-Seiten, Dokumente und Grafiken. Verwenden, wenn eine Seite oder ein Dokument im Corporate Design der THM, in den Farben der Hochschule oder nach dem CD-Manual gestaltet werden soll. Nicht verwenden für Projekte anderer Auftraggeber oder für Designfragen ohne Bezug zur THM.
---

# Corporate Design der THM

Alle Farbwerte stehen im CD-Manual der THM (3. Auflage, Januar 2019,
https://go.thm.de/cd). Rate keine Farben und erfinde keine Zwischentöne.

## Farben

| Name | Hex | RGB | Rolle |
|---|---|---|---|
| THM Grün | `#80BA24` | 128 / 186 / 36 | Hauptfarbe |
| THM Grau | `#4A5C66` | 74 / 92 / 102 | Hauptfarbe |
| THM Rot | `#9C132E` | 156 / 19 / 46 | Sekundärfarbe |
| THM Gelb | `#F4AA00` | 244 / 170 / 0 | Sekundärfarbe |
| THM Hellblau | `#00B8E4` | 0 / 184 / 228 | Sekundärfarbe |
| THM Blau | `#002878` | 0 / 40 / 120 | Sekundärfarbe |

## Wofür welche Farbe

- Fließtext: `#4A5C66` auf Weiß. Das ist die einzige Farbe für längeren Text.
- Überschriften und Flächen: `#80BA24` für Akzente, Balken und Rahmen.
- Links: `#002878`, unterstrichen.
- Schaltflächen: `#80BA24` als Fläche mit weißer Schrift.
- Hervorhebungen und Warnungen: `#9C132E` sparsam, etwa für Fehlermeldungen.
- Tabellenköpfe: `#4A5C66` als Fläche mit weißer Schrift.
- Hintergrund: Weiß. Höchstens eine Fläche in `#F4AA00` oder `#00B8E4` je Seite.

## Lesbarkeit

`#80BA24` hat auf Weiß nur rund 2,3 : 1 Kontrast und ist damit für Text zu
hell. Nie grüner Text auf weißem Grund, nie weiße Schrift auf `#F4AA00` oder
`#00B8E4`. Für Text auf farbiger Fläche nimm `#4A5C66` auf Weiß oder Weiß auf
`#4A5C66` und `#002878`.

## Form

- Alle Farben stehen als CSS-Variablen am Anfang der Datei, im Selektor
  `:root`. Im übrigen Stylesheet steht kein Hex-Wert und kein `rgb(`.
- Schreibe die sechs Variablen genau so: `--thm-gruen`, `--thm-grau`,
  `--thm-rot`, `--thm-gelb`, `--thm-hellblau`, `--thm-blau`.
- Verwende danach ausschließlich `var(--thm-…)`, dazu Weiß, `#FFFFFF`,
  für Flächen und `transparent`.

## Was du lassen sollst

- Keine Farbverläufe, keine Schatten, keine weiteren Farbtöne, kein Grau
  außer `#4A5C66`.
- Keine schwarze Schrift und keinen schwarzen Rahmen.
- Keine fremden Schriftarten aus dem Netz, keine Bibliotheken von CDNs.
- Keine Logos, die du selbst zeichnest. Wenn ein Logo nötig wäre, weise
  darauf hin, dass es aus dem CD-Manual kommt.

## Prüfen, ehe du abgibst

1. Zähle die Hex-Werte in der Datei. Es dürfen nur die sechs Werte oben
   vorkommen, jeder genau einmal, nämlich in `:root`.
2. Prüfe, dass Fließtext in `var(--thm-grau)` steht.
3. Nenne am Ende der Antwort diese drei Punkte mit dem Ergebnis.
