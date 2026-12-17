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

## Ohne Werkzeug schieben (seit v12)

Ein zweiter Tipp auf das gewählte Werkzeug wählt es ab. Ohne Werkzeug verschiebt ein Finger (oder die Maus) das Blatt, Abdeckungen lassen sich weiter antippen. Zwei Finger zoomen und schieben wie bisher. Ein Tafelbild, das über einen Link geöffnet wird, startet ohne Werkzeug, damit beim Aufdecken und Schieben keine versehentlichen Striche entstehen. Ohne Link startet die Tafel wie bisher mit dem Stift.

Einzelne Aufgaben als eigene Tafel (MA-8c, 17.12.): `?tafelbild=8c-2026-12-17-2a` (Dreieck DEF), `…-2a-loesung`, `?tafelbild=8c-2026-12-17-2b` (Dreieck KLM), `…-2b-loesung`. Das zweiseitige `8c-2026-12-17-teil2` bleibt erhalten.

## An der Kante in beide Richtungen zeichnen und Einrasten auf Kästchenkreuze (seit v15)

Eine Linie am Lineal oder Geodreieck kann irgendwo an der Kante beginnen, auch in der Mitte. Hin und her ziehen verlängert sie in beide Richtungen, zurückziehen verkürzt sie nicht. Der Knopf „Einrasten“ lässt beim Verschieben den Nullpunkt von Lineal und Geodreieck und die Zirkelnadel auf das nächste Kästchenkreuz springen. Die Einstellung merkt sich jedes Gerät selbst, sie steht nicht in den Tafelbildern.

## Ganze Folie als PDF (seit v17)

Ein Tafelbild kann einen Folienrahmen haben (`"frame": {x, y, w, h}` in cm). Dann zeigt die Tafel die ganze Folie mit der A4-Seite darin, und **PDF** speichert die ganze Folie im Folienformat (960 × 540 pt, 16:9) statt nur der A4-Seite. So lässt sich in OneNote der Ausdruck der Folie direkt ersetzen. Die Tafeln `8c-2026-12-17-2a` und `-2b` (mit und ohne Lösung) zeigen links die Rechnung mit Lösung.

v16 (Hr. Pape, MA-7c): Lineal und Geodreieck rasten beim Drehen bei allen Vielfachen von 45° ein (±0,5°), die Gradanzeige zeigt nie „360°“. In v17 enthalten.
