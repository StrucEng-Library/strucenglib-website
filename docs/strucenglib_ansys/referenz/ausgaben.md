# Ausgaben (Referenz)

Diese Seite beschreibt die Ergebnisgrössen der Bemessung: die erforderliche
Bewehrung, die Status- und Versagensflags, die für die Plots genutzten
Bemessungsmomente bzw. Widerstände sowie die Ermüdungsgrössen. Welche Grössen
verfügbar sind, hängt vom gewählten **Modell** und **Grenzzustand** ab.

!!! note "Vorzeichen und Konvention"
    `inf` = unten (Elementunterseite), `sup` = oben. Zug ist positiv; positive
    Momente erzeugen Zug an der Elementunterseite (inf). Schar 1 / Schar 2
    bezeichnen bei schiefer Bewehrung die beiden Bewehrungsscharen
    (`a_s1_*` / `a_s2_*`), bei orthogonaler Bewehrung die x- bzw. y-Richtung
    (`a_sx_*` / `a_sy_*`).

!!! warning "Flags sind keine Programmfehler"
    Ein gesetztes Flag (`True`) bedeutet, dass eine **mechanische Grenze**
    erreicht oder überschritten ist (z. B. Betondruckbruch, Querkraftgrenze,
    Duktilitätsgrenze) – nicht, dass die Berechnung fehlgeschlagen ist. Die
    Bemessung läuft trotzdem durch und liefert Werte; das Flag weist auf den
    Befund hin.

## Bewehrung (GZ Typ 2)

| Grösse | Bedeutung | Einheit | Modell / Kontext |
|---|---|---|---|
| `a_sx_inf` | Erforderliche Bewehrung unten in x-Richtung (Schar 1). | mm²/mm | Alle Modelle (GZ Typ 2). |
| `a_sy_inf` | Erforderliche Bewehrung unten in y-Richtung (Schar 2). | mm²/mm | Alle Modelle (GZ Typ 2). |
| `a_sx_sup` | Erforderliche Bewehrung oben in x-Richtung (Schar 1). | mm²/mm | Alle Modelle (GZ Typ 2). |
| `a_sy_sup` | Erforderliche Bewehrung oben in y-Richtung (Schar 2). | mm²/mm | Alle Modelle (GZ Typ 2). |
| `a_s1_inf` / `a_s2_inf` | Schar-1- bzw. Schar-2-Bewehrung unten (kanonische Namen bei schiefer Bewehrung; orthogonal = `a_sx_inf` / `a_sy_inf`). | mm²/mm | Alle Modelle. |
| `a_s1_sup` / `a_s2_sup` | Schar-1- bzw. Schar-2-Bewehrung oben (orthogonal = `a_sx_sup` / `a_sy_sup`). | mm²/mm | Alle Modelle. |
| `a_sz` | Querkraft-/Schubbewehrung (vertikal). | mm²/m² | Nur erweitertes Sandwichmodell (aus dem Querkraftnachweis). |
| `rho_z` | Geometrischer Schubbewehrungsgehalt (`a_sz = rho_z · 10⁶`). | – | Nur erweitertes Sandwichmodell. |

!!! note "Bewehrungsschlüssel"
    Die Bibliothek liefert sowohl die kanonischen Schar-Namen `a_s1_*` / `a_s2_*`
    als auch die orthogonalen Aliase `a_sx_*` / `a_sy_*`. In der Oberfläche
    (Feld *Ausgabe: Groesse*) stehen `a_sx_inf`, `a_sy_inf`, `a_sx_sup`,
    `a_sy_sup`, `a_sz` und `status` zur Wahl.

## Status und Flags

| Grösse | Bedeutung (`True` =) | Einheit | Modell / Kontext |
|---|---|---|---|
| `status` | Bemessungsstatus (Sammelgrösse für den Konturplot). | – | Auswahl im Feld *Ausgabe: Groesse*. |
| `flag_betonbruch_inf` | Betondrucknachweis im unteren Deckel verletzt. | bool | Einfaches & erweitertes Sandwichmodell. |
| `flag_betonbruch_sup` | Betondrucknachweis im oberen Deckel verletzt. | bool | Einfaches & erweitertes Sandwichmodell. |
| `flag_dickengrenze` | Drill-/Dickengrenze verletzt – Element zu dünn. | bool | Einfaches & erweitertes Sandwichmodell. |
| `flag_querkraft` | Gültigkeitsgrenze Querkraft des einfachen Modells verletzt (τ₀ ≥ √f_ck/6 oder h ≥ 400 mm) – Modellwechsel/Schubbewehrung nötig. | bool | Nur einfaches Sandwichmodell. |
| `flag_schubbewehrung` | Kern gerissen – Schubbewehrung wird bemessen, Zusatz-Deckelkräfte aktiv. | bool | Nur erweitertes Sandwichmodell. |
| `flag_kernbruch` | Geneigtes Druckfeld im Kern überlastet (`eta_kern > 1`). | bool | Nur erweitertes Sandwichmodell. |
| `eta_v` | Querkraftausnutzung der Grenze ohne Schubbewehrung. | – | Erweitertes Sandwichmodell. |
| `eta_kern` | Ausnutzung des geneigten Druckfelds im Kern. | – | Erweitertes Sandwichmodell. |
| `eta_c_inf` / `eta_c_sup` | Betonausnutzung im unteren / oberen Deckel. | – | Erweitertes Sandwichmodell. |
| `eta_total` | `max(eta_v, eta_c_inf, eta_c_sup)`. | – | Erweitertes Sandwichmodell. |
| `n_c3_inf` / `n_c3_sup` | Betonhauptdruckkraft je Deckel (negativ = Druck). | N/mm | Einfaches Sandwichmodell. |
| `tau_0` | Nominelle Schubspannung im Kern. | N/mm² | Einfaches Sandwichmodell. |
| `fall_inf` / `fall_sup` | Bemessungsfall je Deckel (Fallklassifikation). | – | Einfaches & erweitertes Sandwichmodell. |
| `x_d_1` … `x_d_4` | Bezogene Druckzonenhöhe x/d je Lage 1–4. | – | Nur Normalmomentenfliessbedingung. |
| `flag_xd_1` … `flag_xd_4` | Duktilitätsgrenze x/d > 0,35·435/f_sd der Lage überschritten. | bool | Nur Normalmomentenfliessbedingung. |
| `flag_m_exzess` | Momentenüberschreitung in einer Lage (m > f_cd·d_L²/2). | bool | Nur Normalmomentenfliessbedingung. |
| `k_inf_act` / `k_sup_act` | Tatsächlich verwendeter Koeffizient k unten / oben (0 = keine Bewehrung dieser Seite). | – | Nur Normalmomentenfliessbedingung. |
| `k_inf` / `k_sup` | Verwendeter Drillkoeffizient je Deckel. | – | Erweitertes Sandwichmodell. |

## Bemessungsmomente / Widerstände (Plots)

| Grösse | Bedeutung | Einheit | Modell / Kontext |
|---|---|---|---|
| `bm_xd` | Bemessungsmoment in x-Richtung (Moment der Deckelkräfte um die Mittelebene). | Nmm/mm | Einfaches & erweitertes Sandwichmodell. |
| `bm_yd` | Bemessungsmoment in y-Richtung. | Nmm/mm | Einfaches & erweitertes Sandwichmodell. |
| `bm_xyd` | Drillmoment-Anteil der Deckelkräfte. | Nmm/mm | Einfaches & erweitertes Sandwichmodell. |
| `m_wd1_inf` / `m_wd2_inf` | Erforderlicher Biegewiderstand unten, Schar 1 / Schar 2. | Nmm/mm | Nur Normalmomentenfliessbedingung. |
| `m_wd1_sup` / `m_wd2_sup` | Erforderlicher Biegewiderstand oben, Schar 1 / Schar 2. | Nmm/mm | Nur Normalmomentenfliessbedingung. |

## Ermüdung (GZ Typ 4)

Im Ermüdungsnachweis werden zwei Lastzustände (Ober-/Unterlast) verglichen und die
Spannungsschwingbreite des Bewehrungsstahls ausgewertet. Verfügbar im Feld
*Ausgabe (Typ 4)*:

| Grösse | Bedeutung | Einheit | Modell / Kontext |
|---|---|---|---|
| `delta_sigma_max` | Massgebende (grösste) Spannungsschwingbreite Δσ_s. | N/mm² | Modus *Nachweis*. |
| `delta_sigma_sx` | Spannungsschwingbreite Δσ_s in x-Richtung. | N/mm² | Modus *Nachweis*. |
| `delta_sigma_sy` | Spannungsschwingbreite Δσ_s in y-Richtung. | N/mm² | Modus *Nachweis*. |
| `a_sx_erf` | Erforderliche Bewehrung in x-Richtung aus Δσ_s,adm. | mm²/mm | Modus *Bemessung*. |
| `a_sy_erf` | Erforderliche Bewehrung in y-Richtung aus Δσ_s,adm. | mm²/mm | Modus *Bemessung*. |

!!! note "Schlüsselnamen im Ermüdungsmodul"
    Die Ermüdungs-Routinen geben intern `delta_sigma_sx` / `delta_sigma_sy`
    (Nachweis) bzw. `a_sx` / `a_sy` (Bemessung) zurück. Die Oberflächen-Grössen
    `delta_sigma_max`, `a_sx_erf` und `a_sy_erf` sind die daraus abgeleiteten,
    je Element aggregierten Ausgabegrössen.

## Ausgabe-Einheiten der Bewehrung

Die Bewehrung wird intern in mm²/mm geführt und über das Feld *Ausgabe: Einheit*
in die gewählte Anzeigeeinheit umgerechnet:

| Option | Bedeutung | Umrechnung aus mm²/mm |
|---|---|---|
| `cm2_m` | cm² je Laufmeter. | × 10 |
| `mm2_m` | mm² je Laufmeter. | × 1000 |
| `mm2_mm` | mm² je Laufmillimeter (interne Einheit). | × 1 |

Die Schubbewehrung `a_sz` wird in mm²/m² geführt und von dieser Umrechnung **nicht**
erfasst (eigene Einheit). Details zu den Einheitenebenen siehe
[Datenfluss & Einheiten](datenfluss.md).

## Weiter

- [Eingaben (Referenz)](eingaben.md)
- [Datenfluss & Einheiten](datenfluss.md)
- [Grenzzustände](../anwendung/grenzzustaende.md)
