# Analoge Uhr

Eine kleine, rein front-end basierte analoge Uhr (HTML/CSS/JS). Die Zeiger werden aus der lokalen Systemzeit berechnet und jede Sekunde aktualisiert. Das Zifferblatt nutzt das Bild `clock.png`, der Seitenhintergrund ist transparent.

## Features
- Live-Zeit aus der lokalen Systemzeit
- Aktualisierung im 1-Sekunden-Takt
- Kompaktes Layout (Standard: 150x150 px)
- Anpassbare Farben ueber CSS-Variablen
- Optionaler Klick-Link um die Uhr (Anchor in `index.html`)

## Struktur
- `index.html` Startseite mit Markup der Uhr
- `style.css` Styling, Farben, Layout und Zeiger
- `script.js` Zeitberechnung und Rotation der Zeiger
- `clock.png` Hintergrundgrafik des Zifferblatts

## Nutzung
1. Projekt herunterladen/klonen.
2. `index.html` im Browser oeffnen.

Es ist kein Build-Schritt oder Server notwendig.

## Anpassung
- Linkziel aendern: In `index.html` den `href` der `<a>`-Klammer anpassen.
- Farben aendern: In `style.css` unter `:root` die CSS-Variablen setzen.
- Groesse aendern: In `style.css` die Werte fuer `.container .clock` und die Laengen der `.hand`-Elemente anpassen.
- Hintergrund: In `body` die `background`-Farbe auf transparent lassen oder auf eine feste Farbe setzen.

## Hinweis
Die Zeiger werden pro Sekunde aktualisiert (kein fliessendes Sekunden-Sweep). Falls gewuenscht, kann das Intervall in `script.js` veraendert werden.
