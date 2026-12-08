# Makerspace Raumplaner

Maßstäblicher Grundriss des Makerspace Leipzig (Bauteil C, Erdgeschoss) zum Verschieben von Zonen und Möbeln.

Seite: https://sebbenjamin.github.io/makerspace-raumplaner/

## Eigene Szenarien

- Änderungen bleiben im Browser der jeweiligen Person. Es gibt keinen gemeinsamen Speicherstand.
- Unter „Eigenes Szenario“ lässt sich eine Kopie der offenen Variante unter eigenem Namen anlegen.

## Teilen und importieren

- „Link kopieren“ erzeugt einen Link, der die gerade offene Variante enthält. Wer ihn öffnet, bekommt sie als zusätzliche Variante.
- „Als Datei exportieren“ speichert die offene Variante als `.json`-Datei. „Datei importieren“ liest sie wieder ein.
- Ein Import fügt nur hinzu. Vorhandene Varianten bleiben unverändert, und ein schon vorhandenes Szenario wird nicht doppelt angelegt.

## Die Seite selbst

- Die Seite ist eine einzelne Datei: `index.html`. Sie braucht keinen Server.
- „Als Datei speichern“ erzeugt eine neue HTML-Datei mit allen Varianten. Diese Datei kann hier als neue `index.html` hochgeladen werden und lässt sich auch über „Datei importieren“ einlesen.

Raumgrenzen und Wandmaße stammen aus dem Grundriss 1:50. Die Lage vieler Zonen ist geschätzt.
