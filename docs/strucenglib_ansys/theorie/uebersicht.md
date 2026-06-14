# Theorie — Übersicht & Notation

Diese Seite legt die durchgängige Notation, die Vorzeichen- und Einheitenkonvention
sowie die Grenzzustands-Trennung fest, die in allen Theorie-Seiten gilt. Die
detaillierten Formeln, Annahmen und Quellenbelege stehen auf den einzelnen
Modellseiten; diese verweisen ihrerseits auf das [Literaturverzeichnis](literatur.md).

## Koordinaten und Indizes

- **x, y** liegen in der Plattenmittelebene; **z** steht normal dazu.
- **inf** = unten (bottom, Seite +z), **sup** = oben (top, Seite −z).
- Winkel in der Plattenebene werden von der lokalen x-Achse zur y-Achse hin
  positiv gemessen.

## Vorzeichenkonvention

- **Zug positiv** (Membrankräfte und Stahlspannungen positiv bei Zug).
- **Momente positiv = Zug an der Unterseite (inf).**

!!! note "Ausnahme im elastischen Querschnittsnachweis"
    Im Querschnittsnachweis Zustand II (Normalmomente, elastischer Pfad) wird für
    die innere Spannungsrechnung lokal *Druck positiv* gezählt; dies ist auf der
    Seite [Elastische Spannungen](elastische_spannungen.md) eigens ausgewiesen und
    berührt die hier festgelegte äussere Schnittgrössenkonvention (Zug positiv)
    nicht.

## Einheiten

| Grösse | Symbol | Einheit |
|---|---|---|
| Membrankräfte (Laufmeter) | n | N/mm |
| Biege-/Drillmomente (Laufmeter) | m | Nmm/mm |
| Querkräfte (Laufmeter) | v | N/mm |
| Festigkeiten / Spannungen / E-Moduln | f, σ | N/mm² |
| Bewehrungsquerschnitt (Laufmeter) | a_s | mm²/mm |
| Längen | h, d, c | mm |
| Winkel in Formeln | α, φ, θ | rad |

In der Benutzeroberfläche werden Winkel in **Grad** eingegeben und angezeigt; in
den Formeln dieser Theorie-Seiten stehen sie in **rad**.

## Strikte Grenzzustands-Trennung

Die Bemessung trennt zwei Pfade, die nicht vermischt werden dürfen:

- **GZ Typ 2 (plastisch, Tragsicherheit):** starr-ideal plastische Bemessung —
  Normalmomenten-Fliessbedingung und Sandwich-Membranbemessung.
- **Elastischer Pfad (GZG / Ermüdung):** elastische Spannungsbegrenzung im
  gerissenen Zustand (Zustand II), für Gebrauchstauglichkeit und Ermüdung.

GZG bezeichnet die **Gebrauchstauglichkeit** (Grenzzustand der
Gebrauchstauglichkeit).

!!! note "Bezeichnung des Ermüdungszweigs"
    Die Benutzeroberfläche beschriftet den Ermüdungszweig mit
    „Ermuedung (GZG Typ 4)". In diesem Wiki wird im Fliesstext „GZ Typ 4
    (Ermüdung)" geschrieben — gemeint ist dasselbe.

## Glossar

| Begriff | Symbol | Bedeutung |
|---|---|---|
| Membrankräfte | n_x, n_y, n_xy | Membran-Normalkräfte (x, y) und Membran-Schubkraft je Laufmeter [N/mm] |
| Biege-/Drillmomente | m_x, m_y, m_xy | Biegemomente (x, y) und Drillmoment je Laufmeter [Nmm/mm] |
| Querkräfte | v_x, v_y | Plattenquerkräfte in x- bzw. y-Richtung je Laufmeter [N/mm] |
| Hebelarm | d_v | innerer Hebelarm der Querkraftübertragung [mm] |
| Plattenseiten | inf / sup | unten (bottom) / oben (top) |
| Scharwinkel | α | Winkel der 1. Bewehrungsschar zur lokalen x-Achse [rad] |
| Scharzwischenwinkel | φ | Winkel zwischen 1. und 2. Bewehrungsschar (Schar 2 unter α + φ) [rad] |
| Bewehrungsquerschnitt | a_s | erforderlicher Bewehrungsquerschnitt je Laufmeter [mm²/mm] |
| Stahlspannung | σ_s | Spannung in der Bewehrung [N/mm²] |
| Betonspannung | σ_c | Spannung im Beton (Druck) [N/mm²] |
| Spannungsschwingbreite | Δσ_s | Schwingbreite der Stahlspannung (Ermüdung) [N/mm²] |
| Abminderungsbeiwert Beton | k_c | Beiwert der effektiven Betondruckfestigkeit [-] |
| Betonfestigkeiten | fcd, fck | Bemessungs- bzw. charakteristische Betondruckfestigkeit [N/mm²] |
| Stahlfestigkeit | fsd | Bemessungswert der Stahlfliessgrenze [N/mm²] |
| Zustand II | — | gerissener Querschnitts-/Scheibenzustand (Betonzug vernachlässigt) |
| CMM | — | Cracked Membrane Model (gerissenes Membranmodell, [Kaufmann 1998](literatur.md#kaufmann1998)) |

## Modelle, Grenzzustände und Theorie-Seiten

| Modell | Grenzzustand | Theorie-Seite |
|---|---|---|
| Einfaches Sandwichmodell | GZ Typ 2 (plastisch) | [Einfaches Sandwichmodell](sandwich_einfach.md) |
| Erweitertes Sandwichmodell | GZ Typ 2 (plastisch) | [Erweitertes Sandwichmodell](sandwich_erweitert.md) |
| Normalmomenten-Fliessbedingung | GZ Typ 2 (plastisch) | [Normalmomente](normalmomente.md) |
| Querkraftnachweis | GZ Typ 2 (plastisch) | [Querkraft](querkraft.md) |
| Elastische Spannungen (Zustand II) | GZG / elastischer Pfad | [Elastische Spannungen](elastische_spannungen.md) |
| Ermüdungsnachweis | GZ Typ 4 (Ermüdung) | [Ermüdung](ermuedung.md) |

Die detaillierten Formeln, Annahmen und Quellenbelege stehen auf den einzelnen
Modellseiten; diese verweisen für die vollständigen Literaturangaben auf das
[Literaturverzeichnis](literatur.md).
