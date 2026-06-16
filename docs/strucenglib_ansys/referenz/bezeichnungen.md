# Bezeichnungen (Referenz)

Diese Seite ist die **verbindliche Referenz** für alle sichtbaren Bezeichnungen
(Symbole, Tool-Labels) des ANSYS-Werkzeugs und dieses Wikis. Grundlage ist die
**SIA 262 (2025)**, ergänzt durch **Seelhofer (2009)** für die plattenspezifischen
Grössen, die die Norm nicht vollständig führt.

!!! info "Single Source of Truth"
    Tool und Wiki übernehmen ihre Symbole/Labels aus dieser Tabelle. Quelle der
    Tabelle: `eth_usermat_ACT/poc/docs/bezeichnungen_sia262.md` (verifiziert gegen
    SIA 262 (2025), Seelhofer Diss. 2009, Seelhofer/Marti 2006).

## 1. Konventionen

- **Flächentragwerke (Platten/Schalen/Scheiben): Bewehrung \(a_s\) (klein)
  [mm²/mm].** Das Werkzeug bemisst Flächentragwerke, bei denen die Bewehrung je
  Längeneinheit angegeben wird. SIA 262 verwendet \(A_s\) (gross) [mm²] nur für
  **Balken** (Gesamtquerschnittsfläche); \(A_s\) wird hier **nicht** verwendet.
- **Lagen oben/unten: \(o\) = oben, \(u\) = unten** (Seelhofer), z. B.
  \(a_{sxo}\) / \(a_{sxu}\). Keine `inf`/`sup`-Indizes, keine SIA-gestrichenen
  Symbole für die Lagen.
- **Orthogonaler Fall: Richtungen \(x, y\).**
- **Schiefwinkliger Fall: schiefe Koordinaten \(\xi\) (= \(x\), 1. Lage) und
  \(\eta\) (2., schiefe Lage)** — nicht \(\eta/\zeta\). Layer-Index der schiefen
  Lage: \(n\) (z. B. \(a_{sno}\) / \(a_{snu}\)). Bewehrungswinkel zwischen den
  Richtungen: \(\psi\) (orthogonaler Grenzfall \(\psi = 90^\circ\)).
- **Stahlfliessgrenze (Bemessung): \(f_{yd}\)** (SIA Tab. 9). Die ältere
  Schreibweise mit Index `sd` (\(f_{sd}\)) wird **nicht** mehr verwendet.
- **Einheiten** sind nicht Teil des Symbols. Norm-Einheit der Bewehrung
  \(a_s\) = mm²/mm; Anzeige im Werkzeug wählbar (z. B. cm²/m). Kräfte z. B.
  \(v_0\) [kN/m], Momente \(m_x\) [kNm/m].
- **Winkel (nicht verwechseln):** \(\psi\) = Bewehrungswinkel =
  Scharzwischenwinkel (schief), durchgängig \(\psi\); \(\varphi\) wird hierfür
  **nicht** verwendet (SIA 262: \(\varphi\) = Kriechzahl). Ausnahme:
  \(\varphi_0\) = Hauptquerkraftrichtung. \(\theta\) = Neigung der
  Beton-Hauptdruckspannung \(\sigma_{c3}\); \(\vartheta\) = Winkel Hauptbewehrung
  ↔ Hauptrichtung Querkraft (SIA); \(\alpha\) = Druckfeldneigung.

!!! note "Tool-Label = ASCII"
    Die Spalte **Tool-Label** enthält ausschliesslich ASCII (für die Verwendung in
    der Extension / IronPython). Sonderzeichen (\(\xi, \eta, \psi, \tau, \sigma,
    \vartheta, \theta, \rho\), Striche, Indizes) erscheinen nur in der Spalte
    **Symbol**.

## 2. Symboltabelle

### Bewehrung

| Grösse | Symbol | Tool-Label | Quelle |
|---|---|---|---|
| Bewehrung x, unten | \(a_{sxu}\) | `a_sxu` | Seelhofer (Diss Bild 6.6) |
| Bewehrung x, oben | \(a_{sxo}\) | `a_sxo` | Seelhofer (Diss Bild 6.6) |
| Bewehrung y, unten | \(a_{syu}\) | `a_syu` | Seelhofer (Diss Bild 6.6) |
| Bewehrung y, oben | \(a_{syo}\) | `a_syo` | Seelhofer (Diss Bild 6.6) |
| Schiefe 2. Lage \(n\), unten | \(a_{snu}\) | `a_snu` | Seelhofer (Diss Bild 6.6) |
| Schiefe 2. Lage \(n\), oben | \(a_{sno}\) | `a_sno` | Seelhofer (Diss Bild 6.6) |
| Schubbewehrung (vertikal) | \(a_{sz}\) | `a_sz` | Seelhofer (2009) |
| Bewehrungsgehalt Zug-/Druckzone | \(\rho,\ \rho'\) | `rho`, `rho'` | SIA |
| Querkraftbewehrungsgehalt | \(\rho_w,\ \rho_z\) | `rho_w`, `rho_z` | SIA / Seelhofer |
| Mindest-Querkraftbewehrungsgehalt | \(\rho_{z,min}\) | `rho_z_min` | SIA (Ziff. 5.5.2.2) |
| Erforderliche Bewehrungskraft je Länge (\(a_s\,f_{yd}\)) | \(n_{req}\) | `n_req` | Sandwich/Marti |

### Schnittgrössen

| Grösse | Symbol | Tool-Label | Quelle |
|---|---|---|---|
| Biegemoment x / y | \(m_x,\ m_y\) | `m_x`, `m_y` | SIA / Seelhofer |
| Biegemoment (Bem.) x / y | \(m_{xd},\ m_{yd}\) | `m_xd`, `m_yd` | SIA |
| Drillmoment xy | \(m_{xy}\) | `m_xy` | SIA / Seelhofer |
| Drillmoment (Bem.) | \(m_{xyd}\) | `m_xyd` | SIA |
| Biege-/Drillmoment (schief) | \(m_\xi,\ m_\eta,\ m_{\xi\eta}\) | `m_xi`, `m_eta`, `m_xieta` | Seelhofer |
| Normalkraft x / y / xy | \(n_x,\ n_y,\ n_{xy}\) | `n_x`, `n_y`, `n_xy` | Seelhofer |
| Betonhauptdruckkraft je Deckel unten/oben | \(n_{c3u},\ n_{c3o}\) | `n_c3u`, `n_c3o` | Seelhofer |
| Querkraft x / y | \(v_x,\ v_y\) | `v_x`, `v_y` | Seelhofer (SIA: \(v_d\)) |
| Hauptquerkraft | \(v_0\) | `v_0` | Seelhofer (2006) |
| Querkraft pro Länge (Bem.) | \(v_d\) | `v_d` | SIA |
| Querkraftwiderstandsbeiwert (Dehnung) | \(k_d\) | `k_d` | SIA |
| Grösstkornbeiwert | \(k_g\) | `k_g` | SIA |
| Bezugsdehnung Zugbewehrung (Querkraft) | \(\varepsilon_v\) | `eps_v` | SIA |
| Grösstkorn Gesteinskörnung | \(D_{max}\) | `D_max` | SIA |
| Kern-Druckfeldneigung | \(\theta_v\) | `theta_v` | Seelhofer (Kern) |
| Nominelle Kern-Schubspannung (\(= v_0/d_v\)) | \(\tau_0\) | `tau_0` | Seelhofer/Marti (2006) |
| Abminderungsbeiwert geneigtes Kern-Druckfeld | \(k_{c,kern}\) | `kc_kern` | Seelhofer |
| Hauptquerkraftrichtung (nicht Bewehrungswinkel) | \(\varphi_0\) | `phi_0` | Seelhofer/Marti (2006) |
| Moment in Hauptquerkraftrichtung | \(m_{nd}\) | `m_nd` | Thoma/SIA |
| Dekompressionsmoment | \(m_{Dd}\) | `m_Dd` | SIA (Ziff. 4.3.3.2.5) |

### Widerstände

| Grösse | Symbol | Tool-Label | Quelle |
|---|---|---|---|
| Biegewiderstand pro Länge | \(m_{Rd}\) | `m_Rd` | SIA |
| Biegewid. x / y, pos. Moment (unten) | \(m_{x,Rd},\ m_{y,Rd}\) | `m_xRd`, `m_yRd` | SIA (Gl. 34) |
| Biegewid. x / y, neg. Moment (oben) | \(m'_{x,Rd},\ m'_{y,Rd}\) | `m'_xRd`, `m'_yRd` | SIA (Gl. 34) |
| Querkraft-/Durchstanzwiderstand | \(v_{Rd}\) | `v_Rd` | SIA |
| Querkraftwiderstand geneigtes Kern-Druckfeld | \(v_{Rd,c}\) | `v_Rdc` | Seelhofer/SIA |
| Biegewiderstand in Hauptquerkraftrichtung | \(m_{nRd}\) | `m_nRd` | Thoma/SIA |
| Querkraftwiderstand der Bewehrung | \(v_{Rd,s}\) | `v_Rds` | SIA (Formel 43) |

### Material

| Grösse | Symbol | Tool-Label | Quelle |
|---|---|---|---|
| Betondruckfestigkeit (Bem.) | \(f_{cd}\) | `f_cd` | SIA |
| Charakt. Betondruckfestigkeit | \(f_{ck}\) | `f_ck` | SIA |
| Mittlere Betonzugfestigkeit | \(f_{ctm}\) | `f_ctm` | SIA |
| Reduzierte Druckfestigkeit (Scheibe) | \(k_c\,f_{cd}\) | `kc_fcd` | SIA |
| Beiwert Betonfestigkeit | \(k_c\) | `k_c` | SIA |
| Schubspannungsgrenze | \(\tau_{cd}\) | `tau_cd` | SIA |
| Teilsicherheitsbeiwert Beton | \(\gamma_c\) | `gamma_c` | SIA |
| Stahlfliessgrenze (Bem.) | \(f_{yd}\) | `f_yd` | SIA (Tab. 9) |
| Charakt. Stahlfliessgrenze | \(f_{yk}\) | `f_yk` | SIA |
| E-Modul Betonstahl | \(E_s\) | `E_s` | SIA |
| Stahlspannung (Bem.) | \(\sigma_{sd}\) | `sigma_sd` | SIA |
| Spannungsschwingbreite (Ermüdung); zul. \(\Delta\sigma_{s,adm}\) | \(\Delta\sigma_s\) | `delta_sigma_s` | SIA (Ermüdung) |
| Beton-Hauptdruckspannung | \(\sigma_{c3}\) | `sigma_c3` | Seelhofer (2006) |
| Beton-Druckspannung (Kontrolle) | \(\sigma_c\) | `sigma_c` | Seelhofer/Sandwich |

### Geometrie & Winkel

| Grösse | Symbol | Tool-Label | Quelle |
|---|---|---|---|
| Plattendicke / Bauteilhöhe | \(h\) | `h` | SIA |
| Statische Höhe | \(d\) | `d` | SIA |
| Abstand Druckbewehrung v. Druckrand | \(d'\) | `d'` | SIA |
| Wirksame statische Höhe (Querkraft) | \(d_v\) | `d_v` | SIA |
| Hebelarm der inneren Kräfte | \(z\) | `z` | SIA |
| Sandwich-Deckeldicke unten/oben | \(t_u,\ t_o\) | `t_u`, `t_o` | Seelhofer |
| Betonüberdeckung unten/oben | \(c_u,\ c_o\) | `c_u`, `c_o` | SIA |
| Bewehrungswinkel = Scharzwischenwinkel (schief) | \(\psi\) | `psi` | Seelhofer |
| Neigung Beton-Hauptdruckspannung | \(\theta\) | `theta` | Seelhofer |
| Winkel Hauptbewehrung ↔ Querkraft | \(\vartheta\) | `vartheta` | SIA |
| Druckfeldneigung | \(\alpha\) | `alpha` | SIA |
| Schiefe Koordinaten | \(\xi,\ \eta\) | `xi`, `eta` | Seelhofer |
| Ausnutzungsgrad Querkraft (\(\eta\) = Auslastung, nicht schiefe Koordinate) | \(\eta_v\) | `eta_v` | Seelhofer |
| Ausnutzungsgrad geneigtes Kern-Druckfeld | \(\eta_{kern}\) | `eta_kern` | Seelhofer |
| Betonausnutzung je Deckel unten/oben | \(\eta_{c,u},\ \eta_{c,o}\) | `eta_cu`, `eta_co` | Seelhofer |
| Gesamt-Ausnutzungsgrad | \(\eta_{total}\) | `eta_total` | Seelhofer |
| Richtungsabminderung Querkraft | \(\zeta\) | `zeta` | SIA (Ziff. 4.3.3.2.4) |
| Druckfeldneigung Querkraftbewehrung (30–45°) | \(\theta_{c3}\) | `theta_c3` | SIA |

## 3. Schiefwinklige Bewehrung

Bei schief geführter Bewehrung beschreiben die schiefen Koordinaten \(\xi\) und
\(\eta\) die beiden Bewehrungsrichtungen: \(\xi\) fällt mit der lokalen
\(x\)-Achse (1. Lage) zusammen, \(\eta\) ist die 2., schiefe Lage. Der
Bewehrungswinkel \(\psi\) (= Scharzwischenwinkel, durchgängig \(\psi\); \(\varphi\)
wird hierfür **nicht** verwendet, SIA 262: \(\varphi\) = Kriechzahl) liegt zwischen
den Richtungen; der orthogonale Fall ist der Grenzfall \(\psi = 90^\circ\), in dem
\(\xi \to x\) und \(\eta \to y\) übergehen.

- **Bewehrung der schiefen Lage:** Layer-Index \(n\), also \(a_{snu}\) (unten)
  und \(a_{sno}\) (oben). Im orthogonalen Grenzfall gilt \(n \to y\), d. h.
  \(a_{snu} \to a_{syu}\) und \(a_{sno} \to a_{syo}\).
- **Schiefe Schnittgrössen:** Momente \(m_\xi,\ m_\eta,\ m_{\xi\eta}\),
  Spannungen \(\sigma_\xi,\ \sigma_\eta,\ \tau_{\xi\eta}\).
- Herleitung und Transformationen: siehe
  [Normalmomentenfliessbedingung](../theorie/normalmomente.md) und
  [Erweitertes Sandwichmodell](../theorie/sandwich_erweitert.md).

!!! warning "ζ wird nicht als Koordinate verwendet"
    Die schiefen Koordinaten heissen \(\xi/\eta\), **nicht** \(\eta/\zeta\). \(\zeta\)
    wird als Richtungsabminderung der Querkraft (Gl. 5.9) verwendet, nicht als schiefe
    Koordinate.

## 4. Abweichende Symbolbedeutung SIA vs. Seelhofer

Für die plattenspezifischen Grössen folgt diese Referenz **Seelhofer**, da SIA 262
die Plattenbemessungsnotation nicht vollständig führt. Drei Symbole haben in der
SIA eine **andere** Bedeutung; im Werkzeug/Wiki gilt die Seelhofer-Bedeutung:

| Symbol | Bedeutung hier (Seelhofer) | Bedeutung in SIA 262 |
|---|---|---|
| \(\psi\) | Bewehrungswinkel = Scharzwischenwinkel (schiefer Fall) | Plattenrotation |
| \(\xi\) | schiefe Koordinate 1 (= \(x\)) | Verhältnis der Verbundfestigkeiten |
| \(\zeta\) | hier: **Richtungsabminderung der Querkraft** \(1/(\sin^4\varphi_{0d}+\cos^4\varphi_{0d})\) (Gl. 5.9), nicht als schiefe Koordinate | SIA: Verhältnis der Betonstauchungen |
| \(\theta\) | Neigung Beton-Hauptdruckspannung \(\sigma_{c3}\) | Abbiegewinkel des Bewehrungsstabs |
| \(\eta\) | schiefe Koordinate 2 (nur in Transformationsformeln) **und** Ausnutzungsgrad (Ergebnis-Keys `eta_v`/`eta_kern`/`eta_total`; Kontext eindeutig) | Umrechnungs-/Reduktionsfaktor |

Die Doppelbelegung von \(\eta\) ist **bewusst** gewählt: in den Transformationsformeln
des schiefen Falls bezeichnet \(\eta\) die schiefe Koordinate 2 (Achse), in den
Ergebnis-Schlüsseln (`eta_v`, `eta_kern`, `eta_c,u`/`eta_c,o`, `eta_total`) den
Ausnutzungsgrad. Der Kontext (Formel vs. Ergebnis-Schlüssel) trennt beide
Bedeutungen eindeutig.

!!! note "Drei Querkraft-Winkel (\(\theta_v\), \(\theta_{c3}\), \(\vartheta\))"
    Diese drei Winkel sind auseinanderzuhalten:

    - \(\theta_v\) — Neigung des **Kern-Druckfelds** (Seelhofer); im Tool die
      einzige Druckfeldneigung des Querkraftnachweises (UI-Property, Default 45°).
    - \(\theta_{c3}\) — Druckfeldneigung der **Querkraftbewehrung** nach SIA 262
      (Formel 43/45, normativer Bereich 30–45°). Im Tool existiert kein separater
      \(\theta_{c3}\); es gilt \(\theta_{c3} = \theta_v\) (siehe
      [Querkraftnachweis](../theorie/querkraft.md), *Umsetzungsstand*).
    - \(\vartheta\) — SIA-Winkel zwischen **Hauptbewehrung und Hauptrichtung der
      Querkraft**. Diese Richtungsabhängigkeit wird im Tool über die
      Richtungsabminderung \(\zeta\) (Gl. 5.9, gebildet aus \(\varphi_{0d}\))
      erfasst; \(\vartheta\) selbst wird im Querkraftnachweis des Tools **nicht**
      verwendet.

## 5. Umstellung der Bezeichnungen (Legacy → Neu)

Frühere Versionen von Werkzeug und Wiki verwendeten `inf`/`sup` für die Lagen,
`f_sd` für die Stahlfliessgrenze und `a_s1`/`a_s2` für die Bewehrungsscharen.
Diese Bezeichnungen werden auf die SIA-/Seelhofer-Konvention umgestellt
(**die Dokumentation führt; die Schlüssel in Oberfläche/Code ziehen nach**).
Die folgende Tabelle ist die verbindliche Zuordnung.

### Bewehrung & Ausgabegrössen

| Legacy | Neu | Bemerkung |
|---|---|---|
| `a_sx_inf` | `a_sxu` | Verstärkungssymbol, Unterstrich entfällt |
| `a_sy_inf` | `a_syu` | |
| `a_sx_sup` | `a_sxo` | |
| `a_sy_sup` | `a_syo` | |
| `a_s1_inf` | `a_sxu` | Schar 1 = \(\xi\) = x |
| `a_s1_sup` | `a_sxo` | |
| `a_s2_inf` | `a_snu` | Schar 2 = \(n\) (schief); orthogonal = `a_syu` |
| `a_s2_sup` | `a_sno` | orthogonal = `a_syo` |
| `a_sx_erf`, `a_sy_erf` | `a_sx_erf`, `a_sy_erf` | unverändert (Ermüdung, keine Lage) |
| `a_sz`, `rho_z` | `a_sz`, `rho_z` | unverändert (Schubbewehrung) |

### Material

| Legacy | Neu | Bemerkung |
|---|---|---|
| `f_sd` / \(f_{sd}\) | `f_yd` / \(f_{yd}\) | Stahlfliessgrenze (Bem.) |
| `fsd` (Feld) | `fyd` (Feld) | Eingabefeld-Code |
| `t_fsd` (Bereiche) | `t_fyd` (Bereiche) | Worksheet-Spalte |

### Lagen-Index an Code-/Flag-Namen (Unterstrich bleibt, `inf→u`, `sup→o`)

| Legacy | Neu |
|---|---|
| `flag_betonbruch_inf` / `_sup` | `flag_betonbruch_u` / `_o` |
| `eta_c_inf` / `_sup` | `eta_c_u` / `_o` |
| `n_c3_inf` / `_sup` | `n_c3_u` / `_o` |
| `fall_inf` / `_sup` | `fall_u` / `_o` |
| `k_inf` / `_sup`, `k_inf_act` / `k_sup_act` | `k_u` / `_o`, `k_u_act` / `k_o_act` |
| `m_wd1_inf` / `_sup`, `m_wd2_inf` / `_sup` | `m_wd1_u` / `_o`, `m_wd2_u` / `_o` |
| `alpha_inf` / `_sup`, `phi_inf` / `_sup` | `alpha_u` / `_o`, `phi_u` / `_o` |

### Unverändert (kein Lagen-Index oder bereits konform)

`a_sz`, `rho_z`, `eta_v`, `eta_kern`, `eta_total`, `x_d_1…4`, `flag_xd_*`,
`flag_dickengrenze`, `flag_querkraft`, `flag_schubbewehrung`, `flag_kernbruch`,
`flag_m_exzess`, `status`, `delta_sigma_max/sx/sy`, `bm_xd/yd/xyd`, `tau_0`,
`k_c`, `fcd`/`fck`/`fctm`, `cu`/`co` (bereits u/o), `d1…d4`, `n_x/n_y/n_xy`,
`v_x/v_y/v_0`, `m_x/m_y/m_xy`.

## Weiter

- [Eingaben (Referenz)](eingaben.md)
- [Ausgaben (Referenz)](ausgaben.md)
- [Datenfluss & Einheiten](datenfluss.md)
- [Theorie-Übersicht](../theorie/uebersicht.md)
