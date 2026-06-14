# Datenfluss & Einheiten

Diese Seite beschreibt den Weg der Daten vom FE-Solver bis zur Bemessung: welche
Schnittgrössen ANSYS als SMISC-Ergebnis liefert, welche Vorzeichenkonvention
gilt und wie die Einheiten zwischen Oberfläche, Rechenkern und Ausgabe umgerechnet
werden.

## SMISC-Mapping (SHELL181, keyopt(8)=2)

Die Schnittgrössen werden je Element als **SMISC-Ergebnis** des Schalenelements
**SHELL181** (mit `keyopt(8)=2`, „Store data for all layers") ausgegeben. Die
Bemessung liest die folgenden SMISC-Indizes:

### Membranschnittgrössen und Momente

| SMISC | Grösse | Bedeutung | Einheit |
|---|---|---|---|
| 1 | `nx` | Normalkraft in x-Richtung | N/mm (intern) |
| 2 | `ny` | Normalkraft in y-Richtung | N/mm |
| 3 | `nxy` | Schubkraft in der Scheibenebene | N/mm |
| 4 | `mx` | Biegemoment um die y-Achse | Nmm/mm |
| 5 | `my` | Biegemoment um die x-Achse | Nmm/mm |
| 6 | `mxy` | Drillmoment | Nmm/mm |
| 7 | `vx` | Querkraft in der xz-Ebene | N/mm |
| 8 | `vy` | Querkraft in der yz-Ebene | N/mm |

### Membrandehnungen und Krümmungen (optional)

| SMISC | Grösse | Bedeutung | Einheit |
|---|---|---|---|
| 9 | `eps_x` | Membrandehnung in x | – |
| 10 | `eps_y` | Membrandehnung in y | – |
| 11 | `gamma_xy` | Membranschubverzerrung | – |
| 12 | `kappa_x` | Krümmung um die y-Achse | 1/mm |
| 13 | `kappa_y` | Krümmung um die x-Achse | 1/mm |
| 14 | `kappa_xy` | Drillkrümmung | 1/mm |

!!! note "Querkräfte optional"
    `vx`/`vy` (SMISC 7/8) werden gelesen, sofern vorhanden. Fehlen sie im
    Ergebnisfile, läuft das einfache Sandwichmodell mit `v_0 = 0` weiter (kein
    Abbruch). Die Dehnungs-/Krümmungs-Indizes 9–14 sind für die Bemessung
    optional.

## Vorzeichenkonvention

- **Normalkräfte:** Zug ist positiv.
- **Momente:** positive Momente erzeugen **Zug an der Elementunterseite** (`inf` /
  bot) und Druck an der Oberseite (`sup` / top).
- **Koordinatensystem:** Element-Koordinatensystem (lokal). Bei SHELL181 ohne ESYS
  entspricht es dem globalen Koordinatensystem.

## Einheitenebenen

Es gibt drei Einheitenebenen: die **Oberfläche/Solver-Ebene** (SI bzw.
praxisübliche Eingaben), die **interne Rechenebene** (N/mm) und die
**Ausgabeebene** (wählbare Anzeigeeinheit). Mechanical liefert SI (N/m, N·m/m, m),
die Bibliothek rechnet in N und mm. Alle Umrechnungen laufen durch eine einzige
Konversionsschicht, um Faktor-1000-Fehler zu vermeiden.

### SI → intern (Eingang der Bemessung)

| Grösse | Von (SI) | Nach (intern) | Faktor / Richtung |
|---|---|---|---|
| Normalkraft `n` (nx, ny, nxy) | N/m | N/mm | ÷ 1000 |
| Querkraft `v` (vx, vy) | N/m | N/mm | ÷ 1000 |
| Moment `m` (mx, my, mxy) | N·m/m | Nmm/mm | × 1,0 (numerisch identisch) |
| Länge | m | mm | × 1000 |
| Winkel | Grad | rad | `radians()` |

!!! note "Moment-Faktor 1,0"
    N·m/m und Nmm/mm sind numerisch identisch: N·m/m = N·1000 mm / 1000 mm =
    N·mm/mm. Das Moment wird daher mit Faktor 1,0 durchgereicht – keine
    Skalierung.

### Intern → Ausgabe (Anzeigeeinheit der Bewehrung)

Die erforderliche Bewehrung wird intern in mm²/mm berechnet und über das Feld
*Ausgabe: Einheit* umgerechnet:

| Anzeigeeinheit | Von (intern) | Nach | Faktor |
|---|---|---|---|
| `cm2_m` | mm²/mm | cm²/m | × 10 |
| `mm2_m` | mm²/mm | mm²/m | × 1000 |
| `mm2_mm` | mm²/mm | mm²/mm | × 1 |

!!! note "Schubbewehrung a_sz"
    Die Schubbewehrung `a_sz` des erweiterten Modells wird in mm²/m² geführt und
    **nicht** durch diese Bewehrungs-Umrechnung erfasst – sie wird unverändert
    durchgereicht.

## Verlauf im Überblick

1. **Solver (ANSYS):** SHELL181 schreibt die Schnittgrössen als SMISC 1–8 in SI.
2. **Reader:** liest SMISC je Element; `vx`/`vy` optional.
3. **Konversionsschicht:** SI → N/mm, N·m/m → Nmm/mm, m → mm, Grad → rad.
4. **Bemessungskern:** rechnet in N/mm und mm; Ergebnis in mm²/mm.
5. **Ausgabe:** Umrechnung in die gewählte Anzeigeeinheit, Darstellung als
   Konturplot je Element.

!!! warning "SMISC-Ausgabe muss aktiviert sein"
    Ohne aktivierte SMISC-Ausgabe (General Miscellaneous = Yes) schreibt der
    Solver keine Schnittgrössen, und die Bemessung erhält keine Eingangsdaten.
    Wie die Ausgabe aktiviert wird, beschreibt die Seite
    [Voraussetzungen](../installation/voraussetzungen.md).

## Weiter

- [Eingaben (Referenz)](eingaben.md)
- [Ausgaben (Referenz)](ausgaben.md)
- [Voraussetzungen](../installation/voraussetzungen.md)
