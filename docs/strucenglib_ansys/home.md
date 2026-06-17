# StrucEngLib (Ansys)

StrucEngLib (Ansys) ist eine ACT-Extension für ANSYS Mechanical, die aus den
Schnittgrössen einer FE-Berechnung die Bewehrung von Stahlbetonplatten nach
SIA 262 / SIA 269 bemisst.

## Funktionsumfang

- **Sandwichmodelle**: einfaches und erweitertes Sandwichmodell (erweitert inkl.
  Querkraftzusatz auf die Deckelkräfte).
- **Normalmomenten-Fliessbedingung**: Bemessung über die Biegewiderstände je
  Scharrichtung (Normalmomente).
- **Querkraftnachweis**: Nachweis der Plattenquerkraft.
- **Elastische Nachweise**: Gebrauchstauglichkeit (GZG) und Ermüdung (GZ Typ 4),
  jeweils als **Nachweis** (Spannungs- bzw. Schwingbreitenkontrolle aus
  vorgegebener Bewehrung) und als **Bemessung** (erforderliche Bewehrung aus einer
  zulässigen Spannung bzw. Schwingbreite).
- **Mehrbereich**: Material, Geometrie und Bewehrung je Named Selection — eine
  Region pro Zeile, Materialwahl pro Bereich.
- **Resultatdarstellung**: Ergebnis-Contour im Mechanical-Viewport sowie
  Trajektorien- und Querkraft-Plots.

!!! note "Einheitenkonvention"
    Schnittgrössen und Bemessungsgrössen werden konsistent in N und mm geführt:
    n [N/mm], m [Nmm/mm], v [N/mm], Festigkeiten [N/mm²], a_s [mm²/mm].

## Wann einsetzen — und wann nicht

**Geeignet für:**

- Platten- und Schalentragwerke (Flächenelemente).
- Orthogonale **und** schiefwinklige Bewehrung.
- Linear-elastisch ermittelte FE-Schnittgrössen.

**Voraussetzung:**

- Eine lineare statische Analyse, aus der die Schnittgrössen über die
  SMISC-Ausgabe gelesen werden.

!!! warning "SMISC-Ausgabe erforderlich"
    Die Extension liest die Schnittgrössen aus den SMISC-Records der Elemente.
    Dazu muss in den Analysis Settings unter Output Controls die
    **General Miscellaneous = Yes** gesetzt sein. Ohne diese Ausgabe stehen der
    Bemessung keine Schnittgrössen zur Verfügung.

**Nicht geeignet für:** nichtlineare Materialmodelle, Volumen- (Solid-)
Vernetzungen oder Tragwerke, deren Schnittgrössen nicht als Flächen-Schnittgrössen
einer linear-elastischen Berechnung vorliegen.

## Abgrenzung zum Rhinoceros-3D-Plugin

Das StrucEngLib-Plugin für Rhinoceros 3D bietet unter „Install for Ansys" eine
Anbindung, bei der ANSYS lediglich als FE-Solver im Hintergrund der
Rhino-/compas_fea-Kette dient.

Die hier beschriebene **StrucEngLib (Ansys)** ist davon unabhängig: eine
eigenständige ACT-Extension, die direkt in ANSYS Mechanical läuft und dort
Eingabe, Bemessung und Resultatdarstellung übernimmt. Es ist keine Rhino- oder
compas_fea-Installation erforderlich.

## Erste Schritte

- [Voraussetzungen](installation/voraussetzungen.md) — benötigte Software und
  Einstellungen vor der Installation.
- [Ablauf](anwendung/ablauf.md) — der Arbeitsablauf von der FE-Analyse bis zur
  Bewehrung.
- [Theorie — Übersicht](theorie/uebersicht.md) — die zugrunde liegenden Modelle
  und Nachweise.

!!! note "Screenshot folgt"
    Eine Abbildung der Symbolleiste bzw. des StrucEngLib-Reiters in ANSYS
    Mechanical wird ergänzt.
