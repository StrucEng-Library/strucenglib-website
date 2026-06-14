# Resultate, Plots & Export

Diese Seite beschreibt, wie die Bemessungsergebnisse dargestellt und für
weiterführende Auswertungen exportiert werden.

## Elementweise Kontur

Nach dem Auswerten erscheint das Ergebnis als **elementweise Kontur** im
Mechanical-Viewport: Je Element wird die gewählte Ausgabegrösse als Skalarwert
dargestellt. Welche Grösse abgebildet wird, steuern die Felder *Ausgabe: Grösse*
und *Ausgabe: Einheit* (z. B. erforderliche Bewehrung in cm²/m, mm²/m oder
mm²/mm); im Ermüdungsnachweis sind es die Δσ_s-Komponenten bzw. die erforderliche
Bewehrung. Die vollständige Liste der Ausgabegrössen und Einheiten führt die
[Ausgaben-Referenz](../referenz/ausgaben.md).

!!! note "Screenshot folgt"
    Elementweise Bemessungs-Kontur im Mechanical-Viewport.

## Externe Plots (Postprocessing)

Für die druckfertige Darstellung steht eine externe Auswertung auf Basis von
PyDPF und matplotlib bereit. Sie liest die exportierten Schnittgrössen bzw.
Resultate und erzeugt:

- **Geglättete Kontur** – ein über das Elementraster interpolierter, geglätteter
  Konturplot der Bewehrung bzw. der Schnittgrössen.
- **Hauptmomenten-Trajektorien** – Liniensegmente entlang der Hauptrichtungen, mit
  zum Hauptwert proportionaler Länge; die Farbe unterscheidet Zug und Druck.
- **Querkraft-Streamslice** – Stromlinien des Querkraftflusses, mit zum Betrag
  proportionaler Linienbreite.

!!! note "Screenshot folgt"
    Geglättete Bewehrungs-Kontur und Hauptmomenten-Trajektorien aus dem externen
    Postprocessing.

### Schubfluss-Overlay im Viewport

Ergänzend kann der Querkraft-Schubfluss als farbcodierte Stromlinien direkt im
**Mechanical-Viewport** überlagert werden. Die Färbung folgt der Ausnutzung, die
Linienstärke dem Betrag des Querkraftflusses.

!!! note "Screenshot folgt"
    Schubfluss-Overlay im Mechanical-Viewport.

## Export

Über den Symbolleisten-Eintrag **Resultat-Export (Plots)** werden die je Element
gelesenen Schnittgrössen zusammen mit den Elementschwerpunkten ausgegeben. Diese
Daten bilden die Eingabe für die oben beschriebenen externen Plots.

!!! note "Format in Finalisierung"
    Das Export-Format wird zusammen mit den endgültigen Plot-Anforderungen
    festgelegt. Umfang und Dateiformat der Ausgabe können sich daher noch ändern.

## Weiter

- [Arbeitsablauf](ablauf.md)
- [Grenzzustände](grenzzustaende.md)
- [Ausgaben-Referenz](../referenz/ausgaben.md)
