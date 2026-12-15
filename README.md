# Geometrie-Tafel

Digitale Tafel zum Konstruieren mit Stift, Lineal, Geodreieck und Zirkel für den Mathematikunterricht.

Die Tafel ist eine einzige HTML-Datei (`index.html`) ohne Nachladen aus dem Internet. Zeichnungen werden nur im Browser des jeweiligen Geräts gespeichert.

Aufruf: https://dmf2803.github.io/geometrie-tafel/

## Tafelbilder über einen Link öffnen (seit v10)

Tafelbilder liegen im Ordner `tafelbilder/` als `.json` der Tafel. Der Link `https://dmf2803.github.io/geometrie-tafel/?tafelbild=<Name>` öffnet die Tafel und lädt `tafelbilder/<Name>.json` direkt. Erlaubt sind im Namen nur Buchstaben, Ziffern, `-` und `_`. Die Tafelbilder enthalten keine personenbezogenen Daten.

| Link | Inhalt |
|---|---|
| `?tafelbild=8c-2026-12-17-teil2` | MA-8c, 17.12.2026, Grundlage 2a und 2b (Konstruieren mit Hypotenuse und Kathete) |
| `?tafelbild=8c-2026-12-17-teil2-loesung` | dasselbe mit Lösung |

## Freihand in Form (seit v11)

Mit dem Werkzeug „Form“ wird eine Skizze beim Loslassen zu einer Strecke, einem Dreieck, einem Viereck oder einem Kreis. Fast rechte Winkel werden zu rechten Winkeln, fast waagerechte Seiten werden waagerecht. Wird nichts erkannt, bleibt die Freihandlinie.
