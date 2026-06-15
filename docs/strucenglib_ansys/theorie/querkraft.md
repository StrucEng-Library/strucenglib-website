# Querkraftnachweis

## Zweck & Grenzzustand

Der Querkraftnachweis prüft im **Grenzzustand der Tragsicherheit (GZ Typ 2)**, ob
ein Flächentragwerk die Hauptquerkraft ohne Querkraftbewehrung aufnehmen kann, und
bemisst andernfalls die erforderliche Schubbewehrung. Massgebend ist der
**normative Nachweis der Plattenquerkraft nach SIA 262** (Thoma, Plattenvorlesung
Kap. 5.3, Gl. 5.7–5.14). Reisst der Kern, bildet sich ein geneigtes Betondruckfeld
unter dem Winkel \( \theta_v \), das vertikale Querkraftbewehrung und
Zusatz-Membrankräfte in den Deckeln erfordert (siehe
[Erweitertes Sandwichmodell](sandwich_erweitert.md)). Zusätzlich zur Ausnutzung der
schubbewehrungsfreien Grenze (\( \eta_v \)) wird stets der Nachweis des geneigten
Kern-Druckfelds (\( \eta_{kern} \)) geführt.

## Annahmen & Gültigkeitsbereich

- Normativer Nachweis nach dem Ansatz des kritischen Schubrisses (Muttoni); in
  Platten wird der Nachweis auf die **Hauptquerkraft** \( v_0 \) und deren Richtung
  \( \varphi_0 \) transformiert geführt.
- Nachweisschnitt im Abstand \( d_v/2 \) vom Auflagerrand bzw. von der Einleitstelle
  einer Einzellast; zusätzlich an Bewehrungsabstufungen.
- Die Druckfeldneigung muss im offenen Intervall \( 0 < \theta_v < \pi/2 \) liegen
  (sonst Eingabefehler); für die Querkraftbewehrung gilt \( 30^\circ \le \theta_{c3}
  \le 45^\circ \).
- Mechanisches Versagen setzt Flags (`flag_kernbruch`), bricht aber nicht ab;
  unsinnige oder unvollständige Eingaben werfen einen Fehler.
- Ebenes Stahlbeton-Flächentragwerk konstanter Dicke; kleine Verformungen; monotone,
  (quasi-)statische Belastung; ausreichende Mindestbewehrung. Für \( h \ge 400 \) mm
  ist allgemein eine konstruktive Mindestschubbewehrung vorzusehen.
- Durchstanzen (konzentrierte Krafteinleitung) ist **nicht** Teil dieses Nachweises
  (eigenes SIA-Kapitel).

!!! note "Verfügbarkeit der Verfahren in der Oberfläche"
    Das Querkraftverfahren ist **modell-gebunden**, nicht frei wählbar: Die
    Normalmomentenfliessbedingung führt auf das normkonforme Verfahren `sia262`
    (Kap. 5.3), das Sandwichmodell auf `vereinfacht` (Kern-Riss-Check). Ein Mischen
    der Verfahren ist nicht vorgesehen (siehe Abschnitt *Umsetzungsstand*).

!!! note "Notation"
    \(x, y\) liegen in der Plattenmittelebene; **u** = unten, **o** = oben; Index `d`
    = Bemessungswert. \( \varphi_{0d} \) = Richtung der Hauptquerkraft;
    \( \theta_v \) = Neigung des Kern-Druckfelds; \( \theta_{c3} \) = Druckfeldneigung
    der Querkraftbewehrung. Einheiten: \(v\) [N/mm], \(m\) [Nmm/mm], \(f,\tau,\sigma\)
    [N/mm²], \(a_{sz}\) [mm²/m²], \( \rho_z \) [–], Längen [mm], Winkel [rad]. Alle
    Symbole: [Bezeichnungen](../referenz/bezeichnungen.md).

## Nachweisformat

Ohne Querkraftbewehrung (Gl. 5.7; SIA 262 Formel 35, Ziff. 4.3.3.2):

$$ v_{Rd} = k_d\,\tau_{cd}\,d_v \ge v_d, \qquad d_v \le \frac{d_{sx} + d_{sy}}{2}. $$

In Platten wird der Nachweis auf die Hauptquerkraft transformiert geführt (Gl. 5.8):

$$ v_{Rd}(\varphi_{0d}) = k_d(\varphi_{0d})\,\tau_{cd}\,d_v \ge v_{0d}. $$

- \( v_{Rd} \) — Querkraftwiderstand ohne Querkraftbewehrung [N/mm]
- \( \tau_{cd} \) — Bemessungswert der Schubspannungsgrenze [N/mm²], Standard
  \( \tau_{cd} = 0{,}3\,\sqrt{f_{ck}}/\gamma_c \) (mit \( \gamma_c = 1{,}5 \))
- \( d_v \) — wirksame statische Höhe für die Querkraft [mm]; von der gestützten
  Fläche bis zur mittleren Höhe der beiden Zugbewehrungslagen, \( d_v \le (d_{sx}+d_{sy})/2 \)

## Hauptquerkraft

$$ v_{0d} = \sqrt{v_{xd}^2 + v_{yd}^2}, \qquad \varphi_{0d} = \arctan\!\frac{v_{yd}}{v_{xd}}. $$

Senkrecht zur Richtung der Hauptquerkraft wird keine Querkraft abgetragen.

## Verfahren `sia262` — Widerstand ohne Querkraftbewehrung (Gl. 5.9–5.12)

$$ k_d = \frac{1}{1 + \varepsilon_v\,d_v\,k_g\,\zeta} \qquad (\text{Gl. 5.9; SIA 262 Formel 36}) $$

$$ k_g = \frac{48}{16 + D_{max}\,\min\!\bigl(1;\,(60/f_{ck})^2\bigr)} \qquad (\text{volle SIA-Form}) $$

$$ \zeta = \frac{1}{\sin^4\varphi_{0d} + \cos^4\varphi_{0d}} \qquad (\text{SIA 262 Ziff. 4.3.3.2.4}) $$

- \( k_d \) — Querkraftbeiwert [–] (\( \varepsilon_v \) dimensionslos, \( d_v \) in mm)
- \( k_g \) — Grösstkornbeiwert [–]; für Normalfestbeton (\( f_{ck} \le 60 \)) wird der
  min-Term = 1, also \( k_g = 48/(16 + D_{max}) \) (Skript Formel 37). \( D_{max} \) =
  Grösstkorn [mm], Default 32.
- \( \zeta \) — Richtungsabminderung [–]; \( \zeta = 1 \) bei \( \varphi_{0d}=0^\circ/90^\circ \),
  max. \( \zeta = 2 \) bei \( 45^\circ \). Reduziert \( v_{Rd} \), wenn die
  Hauptbewehrungsrichtungen stark von der Hauptquerkraftrichtung abweichen.

### Bezugsdehnung \( \varepsilon_v \) (drei Fälle)

**(a) Endauflager** (Gl. 5.10; SIA 262 Formel 38):

$$ \varepsilon_v = \frac{f_{yd}}{E_s}\cdot\frac{m_{nd}(\varphi_{0d})}{m_{nRd}(\varphi_{0d})}, $$

mit dem Moment bzw. Biegewiderstand in Hauptquerkraftrichtung

$$
\begin{aligned}
m_{nd}  &= m_{xd}\cos^2\varphi_{0d} + m_{yd}\sin^2\varphi_{0d} + 2\,m_{xyd}\sin\varphi_{0d}\cos\varphi_{0d}, \\
m_{nRd} &= m_{xRd}\cos^2\varphi_{0d} + m_{yRd}\sin^2\varphi_{0d}.
\end{aligned}
$$

**(b) Einzellasten / Zwischenauflager** (Gl. 5.11; SIA 262 Formel 39):

$$ \varepsilon_v = 1{,}5\,\frac{f_{yd}}{E_s} $$

(dort ist wegen Eigenspannungszuständen mit plastischen Deformationen zu rechnen).

**(c) Mit Normalkraft** (Gl. 5.12; SIA 262 Ziff. 4.3.3.2.5):

$$ \varepsilon_v = \frac{f_{yd}}{E_s}\cdot\frac{m_{nd}(\varphi_{0d}) - m_{Dd}}{m_{nRd}(\varphi_{0d}) - m_{Dd}}, \qquad m_{Dd} = n_d\Bigl(\frac{h}{2}-\frac{d}{3}\Bigr) \approx n_d\,\frac{h}{6}. $$

\( n_d \) wirkt in Hauptquerkraftrichtung; eine Zugnormalkraft \( n_d^{(+)} \) ist zu
berücksichtigen, eine Drucknormalkraft \( n_d^{(-)} \) darf (günstig wirkend)
vernachlässigt werden. Bei Ansatz von Normalkräften sind Zwangsbeanspruchungen gemäss
SIA 260 zu berücksichtigen. \( E_s \) = E-Modul Betonstahl.

## Verfahren `sia262` — mit Querkraftbewehrung (Gl. 5.13/5.14)

Reicht \( v_{Rd} \) nicht aus (\( v_{Rd} < v_{0d} \)), wird Querkraftbewehrung bemessen:

$$ \rho_z = \frac{v_{0d}\,\tan\theta_{c3}}{d_v\,f_{yd}} \ge \rho_{z,min}, \qquad \rho_{z,min} \ge 0{,}001\,\sqrt{\frac{f_{ck}}{30}}\,\frac{500}{f_{yk}}, $$

$$ v_{Rd,s} = \rho_z\,d_v\,f_{yd}\,\cot\theta_{c3} \ge v_{0d}, \qquad a_{sz} = \rho_z\cdot 10^6. $$

Nachweis der Betondruckdiagonale (Gl. 5.14; SIA 262 Formel 45):

$$ v_{Rd,c} = k_c\,f_{cd}\,d_v\,\sin\theta_{c3}\,\cos\theta_{c3}. $$

- \( 30^\circ \le \theta_{c3} \le 45^\circ \), **gleicher** \( \theta_{c3} \) in Gl. 5.13 und 5.14
- \( a_{sz} \) — vertikale Schubbewehrung je m² Grundrissfläche [mm²/m²]
- \( f_{yk} \) — charakteristische Stahlfliessgrenze [N/mm²]; \( k_c \) — Beiwert Betondruckdiagonale

## Nachweis des geneigten Kern-Druckfelds (Sandwichmodell)

Unabhängig vom Verfahren wird der Bruch des geneigten Druckfelds im Kern geprüft. Der
Querkraftwiderstand des Druckfelds je mm Breite beträgt

$$ v_{Rd,kern} = d_v\,k_{c,kern}\,f_{cd}\,\sin\theta_v\,\cos\theta_v, \qquad \eta_{kern} = \frac{v_{0d}}{v_{Rd,kern}}. $$

- \( k_{c,kern} \) — Abminderungsbeiwert des Kern-Druckfelds [–] (Default 0,55)

Ist \( \eta_{kern} > 1 \), wird `flag_kernbruch` gesetzt: das Druckfeld ist überlastet,
eine reine Erhöhung der Schubbewehrung genügt nicht. Die aus dem geneigten Kern-Druckfeld
in die Deckel einzuleitenden **Zusatz-Membrankräfte** (\( \propto v_0\cot\theta_v \))
sind im [Erweiterten Sandwichmodell](sandwich_erweitert.md) beschrieben.

## Verfahren `vereinfacht` (Screening — nicht Kap. 5.3)

!!! warning "Grobe Vorab-Abschätzung"
    Das Verfahren `vereinfacht` ist **nicht** Teil von SIA 262 Kap. 5.3, sondern eine
    grobe, konservative Faustregel zur schnellen Vorab-Einschätzung. Der normkonforme
    Nachweis ist `sia262` (Gl. 5.7–5.14).

Der Kern bleibt ungerissen (keine Schubbewehrung), solange die nominelle Schubspannung
\( \tau_0 = v_0/d_v \) unter der Grenze bleibt **und** die Plattendicke unter 400 mm liegt:

$$ \tau_0 \le \frac{\sqrt{f_{ck}}}{6}\ [\text{N/mm}^2] \quad\text{und}\quad h < 400\ \text{mm}. $$

Andernfalls (und für \( v_0 \ne 0 \)) reisst der Kern; bemessen wird mit

$$ \rho_z = \frac{v_0}{f_{yd}\,d_v\,\cot\theta_v}, \qquad a_{sz} = \rho_z\cdot 10^6, \qquad \eta_v = \frac{\tau_0}{\tau_{cd}}. $$

## Mapping Gl. 5.7–5.14 → SIA 262

| Skript | Inhalt | SIA 262 |
|---|---|---|
| Gl. 5.7 | \( v_{Rd}=k_d\,\tau_{cd}\,d_v \ge v_d \) | Formel 35 / Ziff. 4.3.3.2 |
| Gl. 5.8 | Transformation auf Hauptquerkraft \( v_{0d} \) | Ziff. 4.3.6.2.1 (\(d_v\)) |
| Gl. 5.9 | \( k_d = 1/(1+\varepsilon_v d_v k_g \zeta) \) | Formel 36 |
| Gl. 5.9 | \( k_g = 48/(16+D_{max}) \) | Formel 37 |
| Gl. 5.9 | \( \zeta = 1/(\sin^4+\cos^4) \) | Ziff. 4.3.3.2.4 |
| Gl. 5.10 | \( \varepsilon_v = (f_{yd}/E_s)(m_{nd}/m_{nRd}) \) | Formel 38 |
| Gl. 5.11 | \( \varepsilon_v = 1{,}5\,f_{yd}/E_s \) | Formel 39 |
| Gl. 5.12 | \( \varepsilon_v \) mit \( m_{Dd} \) | Ziff. 4.3.3.2.5 |
| Gl. 5.13 | \( \rho_z,\ v_{Rd,s} \) | Formel 43 / Ziff. 5.5.3.4 |
| Gl. 5.14 | \( v_{Rd,c} \) (Druckdiagonale) | Formel 45 |

## Fallunterscheidungen

| Verfahren | Schubbewehrung erforderlich, wenn | Hebelarm | \( \eta_v \) |
|---|---|---|---|
| `sia262` | \( v_{0d} > v_{Rd} \) (strikt) | \( d_v \) | \( v_{0d}/v_{Rd} \) |
| `vereinfacht` | \( \tau_0 \ge \sqrt{f_{ck}}/6 \) **oder** \( h \ge 400 \) mm (und \( v_0 \ne 0 \)) | \( d_v \) | \( \tau_0/\tau_{cd} \) |

| Ergebnis | Bedingung | Konsequenz |
|---|---|---|
| Kern ungerissen | Widerstand/Grenze nicht überschritten | \( \rho_z = 0 \), keine Schubbewehrung; \( \eta_{kern} \) informativ |
| Kern gerissen | Widerstand/Grenze überschritten | \( \rho_z, a_{sz} \) bemessen; `shearcrack = True` |
| Druckfeldbruch | \( \eta_{kern} > 1 \) | `flag_kernbruch = True`; Druckfeld überlastet |

!!! note "Umsetzungsstand (Norm-Treue)"
    Die Bibliotheks-Umsetzung von `sia262` folgt Gl. 5.7–5.14; die Doku führt die
    Norm-Form. Stand:
    (B1) **umgesetzt** — die ζ-Richtungsabminderung ist explizit in \( k_d \) geführt
    (kernel-intern \( \varphi_0 = \operatorname{atan2}(v_y, v_x) \)).
    (B2) **umgesetzt** — der \( \varepsilon_v \)-Fall (a)
    \( (f_{yd}/E_s)\cdot m_{nd}/m_{nRd} \) ist im Kernel realisiert und wird im
    Normalmomenten-Pfad mit \( m_{nRd} \) aus den Biegewiderständen gespeist;
    Fallback (b) \( 1{,}5\,f_{yd}/E_s \) (ohne \( m_{nRd} \)).
    (B4) Das Verfahren ist **modell-gebunden**: Normalmomentenfliessbedingung
    → `sia262`, Sandwichmodell → `vereinfacht` (Kern-Riss-Check); kein Mischen.
    (B5) **umgesetzt** — \( \theta_v \) ist UI-Property (Default 45°).
    Details: Spec `2026-06-15-querkraft-code-nachzug-design.md`; Backlog **T1b**.

## Bezug zur Anwendung

- Eingabefelder (Querkraftverfahren, Geometrie \( h \), Material \( f_{ck}/f_{cd}/f_{yd} \),
  Druckfeldneigung \( \theta_v \)): [Eingaben (Referenz)](../referenz/eingaben.md).
- Ergebnisgrössen (`a_sz`, `rho_z`, `eta_v`, `eta_kern`, `flag_kernbruch`, `eta_total`):
  [Ausgaben (Referenz)](../referenz/ausgaben.md).
- Zusatz-Deckelkräfte und Kern-Druckfeld im Modell:
  [Erweitertes Sandwichmodell](sandwich_erweitert.md).
- Modellwahl und Einordnung: [Grenzzustände](../anwendung/grenzzustaende.md).

## Quellen

- **Thoma, *Bemessung von Stahlbetonplatten mit FEM* (HSLU), Kap. 5.3, Gl. 5.7–5.14** —
  massgebende Quelle des normativen Querkraftnachweises.
- [SIA 262 (2025)](literatur.md#sia262) — Formeln 35–39, 43, 45; Ziff. 4.3.3.2.x, 5.5.x.
- [SIA 269/2 (2025)](literatur.md#sia269-2) — Querkraftnachweis bestehender Tragwerke.
