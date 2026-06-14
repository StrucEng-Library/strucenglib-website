# Arbeitsablauf

Diese Seite beschreibt den End-to-End-Ablauf von der ANSYS-Berechnung bis zur
ausgewerteten Bewehrungsbemessung. Sie führt die einzelnen Schritte in der
Reihenfolge auf, in der sie in ANSYS Mechanical durchlaufen werden; die
fachlichen Details verlinken jeweils auf die zugehörigen Seiten.

## Schritte

### 1. Modell mit Schalenelementen aufbauen

Erstellen Sie eine statisch-mechanische Analyse (Static Structural) mit
**Schalenelementen** (z. B. SHELL181). Aktivieren Sie in den **Analysis Settings**
unter **Output Controls** die Ausgabe **General Miscellaneous = Yes**, damit der
Solver die Element-Schnittgrössen als SMISC schreibt. Die vollständigen
Vorbedingungen fasst die Seite [Voraussetzungen](../installation/voraussetzungen.md)
zusammen.

!!! note "Screenshot folgt"
    Analysis Settings → Output Controls mit *General Miscellaneous = Yes*.

### 2. Berechnung lösen

Lösen Sie das Modell. Nach erfolgreichem Solve liegen die inneren Kräfte und
Momente als SMISC-Grössen vor (`nx`, `ny`, `nxy`, `mx`, `my`, `mxy`, `vx`, `vy`).
Welche Grössen gelesen und wie sie in die Bemessung überführt werden, beschreibt
der [Datenfluss](../referenz/datenfluss.md).

!!! note "Screenshot folgt"
    Gelöstes Modell mit verfügbaren Schnittgrössen (User Defined Result `SMISC4`).

### 3. Bemessung einfügen

Wählen Sie in der Symbolleiste **StrucEngLib** den Eintrag **Bemessung einfügen**.
Dadurch wird im Lösungszweig ein Resultat-Objekt *StrucEngLib Bemessung* angelegt,
in dem alle Bemessungseingaben gesetzt werden.

!!! note "Screenshot folgt"
    Symbolleiste *StrucEngLib* mit dem Eintrag *Bemessung einfügen*.

### 4. Eingaben festlegen

Verknüpfen Sie die Geometrie über das Scope-Feld (Named Selections) und wählen Sie
**Analysetyp**, **Modell / Fliessbedingung** sowie den **Grenzzustand**. Der
Grenzzustand gilt global für den gesamten Lauf und entscheidet über den
Bemessungspfad (siehe [Grenzzustände](grenzzustaende.md)). Material- und
Geometriekennwerte können entweder global in den Eigenschaften oder je Named
Selection über die Bereiche-Tabelle gesetzt werden (siehe
[Bereiche & Material](bereiche.md)). Eine vollständige Liste aller Eingabefelder
führt die [Eingaben-Referenz](../referenz/eingaben.md).

!!! note "Screenshot folgt"
    Eigenschaften des Bemessungsresultats mit Scope, Analysetyp, Modell und
    Grenzzustand.

### 5. Bemessung auswerten

Werten Sie das Resultat aus (Evaluate). Die Extension liest je Element die
Schnittgrössen, ordnet sie der zutreffenden Bereichskonfiguration zu und berechnet
die gewählte Ausgabegrösse. Das Ergebnis erscheint als elementweise Kontur im
Viewport. Welche Ausgabegrössen und Einheiten zur Verfügung stehen, beschreibt die
[Ausgaben-Referenz](../referenz/ausgaben.md).

!!! note "Screenshot folgt"
    Elementweise Bemessungs-Kontur im Mechanical-Viewport.

### 6. Plots exportieren

Über den Symbolleisten-Eintrag **Resultat-Export (Plots)** werden die
Schnittgrössen und Elementkoordinaten für die externe Plot-Aufbereitung
exportiert. Die weiterführenden Auswertungen (geglättete Kontur,
Hauptmomenten-Trajektorien, Querkraft-Streamslice) sind auf der Seite
[Resultate, Plots & Export](resultate.md) beschrieben.

!!! note "Screenshot folgt"
    Symbolleisten-Eintrag *Resultat-Export (Plots)*.

## Weiter

- [Bereiche & Material je Named Selection](bereiche.md)
- [Grenzzustände](grenzzustaende.md)
- [Resultate, Plots & Export](resultate.md)
