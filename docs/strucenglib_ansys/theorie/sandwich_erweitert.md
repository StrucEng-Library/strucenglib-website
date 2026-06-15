# Erweitertes Sandwichmodell

## Zweck & Grenzzustand

Das erweiterte Sandwichmodell bemisst die erforderliche Biege- **und**
Schubbewehrung von Stahlbeton-Flächentragwerken im **Grenzzustand der
Tragsicherheit (GZ Typ 2, plastisch)**. Es baut auf dem
[einfachen Sandwichmodell](sandwich_einfach.md) auf, ergänzt es jedoch um den
**Querkraftnachweis des Kerns** (mit Schubbewehrung und Zusatz-Deckelkräften bei
gerissenem Kern), den normbasierten **Betonnachweis** (\( k_c \cdot f_{cd} \)),
die **Mindestbewehrung** und die **Druckzoneniteration** der Deckeldicken. Damit
deckt es auch Beanspruchungen ab, die ausserhalb der Gültigkeitsgrenze des
einfachen Modells liegen.

## Annahmen & Gültigkeitsbereich

- Sandwichmodell als Gleichgewichtslösung (statische Methode, unterer Grenzwert
  der Traglast): Bemessung auf Grundlage zweier einachsiger Betondruckfelder
  konstanter Richtung am unteren und oberen Elementrand.
- Bewehrung vorerst orthogonal (zwei Lagen je Deckel in x- und y-Richtung);
  schiefe Bewehrung über die Scharwinkel \( \alpha \) und \( \psi \) abgedeckt.
- Bemessung so, dass die Bewehrung auf Zug fliesst, **bevor** der Beton die
  effektive Druckfestigkeit \( f_c \) erreicht (Fliessregime 1).
- Näherung: die resultierenden Membrankräfte der Betondruckfelder und der
  Bewehrungslagen je Elementrand wirken vereinfachend in derselben Ebene; beide
  Ebenen im Abstand \( d_v/2 \) zur Mittelebene.
- Gute Näherung, wenn die Schichtdicken etwa dem doppelten Randabstand der
  Bewehrungslagen entsprechen — daher der Startwert \( t_j = 2\,d'_j \).
- Drillkoeffizient je Deckel beschränkt: \( 0{,}5 \le k_j \le 2 \).
- Querkräfte vereinfachend über eine Querschnittsbetrachtung; bei kleiner
  Querkraft (Kern ungerissen) keine Schubbewehrung, darüber Druckfeld im Kern
  unter \( \theta_v \) mit Schubbewehrung und Zusatz-Deckelkräften.
- Begrenzung der Deckeldicken: \( t_{o} + t_{u} \le h \).
- Ebenes Flächentragwerk konstanter Dicke; kleine Verformungen; monotone,
  (quasi-)statische Belastung; ausreichende Mindestbewehrung.

!!! note "Notation"
    \(x, y\) liegen in der Plattenmittelebene; **u** = unten, **o** = oben.
    **Zug positiv**; Momente positiv = Zug an der Unterseite (unten). Einheiten:
    \(n\) [N/mm], \(m\) [Nmm/mm], \(v\) [N/mm], \(f, \sigma\) [N/mm²],
    \(a_s\) [mm²/mm], \(a_{sz}\) [mm²/m²], Längen [mm], Winkel [rad]. Die
    durchgängige Konvention legt die [Theorie-Übersicht](uebersicht.md) fest.
    Alle Symbole: [Bezeichnungen](../referenz/bezeichnungen.md).

## Gleichungen

### Startdicke und Hebelarm

Die Deckeldicken werden zunächst aus dem Randabstand des
Bewehrungsschwerpunkts geschätzt und im Lauf der Druckzoneniteration ggf.
vergrössert:

$$ t_{u,\,\text{start}} = 2\,d'_{u}, \qquad t_{o,\,\text{start}} = 2\,d'_{o} $$

$$ d_v = h - \frac{t_{u}}{2} - \frac{t_{o}}{2} $$

- \( d'_j \) — Randabstand des Schwerpunkts beider Bewehrungslagen des Deckels
  \(j\) [mm]
- \( t_{u}, t_{o} \) — Deckeldicken [mm]
- \( d_v \) — innerer Hebelarm [mm]; wird nach jeder Dickenänderung neu berechnet

### Deckelkräfte und Querkraft-Zusatz-Deckelkräfte

Die Schnittgrössen werden wie im einfachen Modell auf die beiden Deckel
aufgeteilt:

$$
\begin{aligned}
n_x^{u}  &= \frac{n_x}{2}  + \frac{m_x}{d_v},   & n_x^{o}  &= \frac{n_x}{2}  - \frac{m_x}{d_v}, \\
n_y^{u}  &= \frac{n_y}{2}  + \frac{m_y}{d_v},   & n_y^{o}  &= \frac{n_y}{2}  - \frac{m_y}{d_v}, \\
n_{xy}^{u} &= \frac{n_{xy}}{2} + \frac{m_{xy}}{d_v}, & n_{xy}^{o} &= \frac{n_{xy}}{2} - \frac{m_{xy}}{d_v}.
\end{aligned}
$$

Ist der Kern gerissen, erfordert das geneigte Druckfeld (Neigung \( \theta_v \))
zusätzliche Membrankräfte in Hauptquerkraftrichtung. Diese werden **hälftig**
beiden Deckeln zugeschlagen (\( j \in \{u, o\} \), gleiches Vorzeichen):

$$
\begin{aligned}
\Delta n_x^{j}  &= \frac{v_x^2\,\cot\theta_v}{2\,v_0}, &
\Delta n_y^{j}  &= \frac{v_y^2\,\cot\theta_v}{2\,v_0}, &
\Delta n_{xy}^{j} &= \frac{v_x\,v_y\,\cot\theta_v}{2\,v_0}.
\end{aligned}
$$

- \( v_x, v_y \) — Plattenquerkräfte [N/mm]; \( v_0 = \sqrt{v_x^2 + v_y^2} \)
  Hauptquerkraft [N/mm]
- \( \theta_v \) — Neigung des Druckfelds im Kern [rad], gültig
  \( 0 < \theta_v < \pi/2 \) (Empfehlungsbereich 25°–45°)

Die so ergänzten Deckelkräfte werden anschliessend je Deckel als Scheibenelement
bemessen.

### Membranbemessung der Deckel (schiefe Bewehrung)

Die Deckelkräfte werden zunächst um den Scharwinkel \( \alpha \) gedreht
(\( x' = \) Richtung Schar 1) und dann in die schiefen Komponenten transformiert
(\( \psi \)):

$$
\begin{aligned}
\sigma_\xi    &= \sigma_{x'}\sin\psi + \sigma_{y'}\cos\psi\,\cot\psi - 2\,\tau_{x'y'}\cos\psi, \\
\sigma_\eta   &= \frac{\sigma_{y'}}{\sin\psi}, \\
\tau_{\xi\eta} &= \tau_{x'y'} - \sigma_{y'}\,\cot\psi.
\end{aligned}
$$

Damit lauten die Bemessungsgleichungen (Fliessregime 1) je Deckel:

$$
\begin{aligned}
\rho_1 \cdot f_{yd} &\ge \frac{\sigma_\xi  + k\,\lvert \tau_{\xi\eta}\rvert}{\sin\psi}, \\
\rho_2 \cdot f_{yd} &\ge \frac{\sigma_\eta + \tfrac{1}{k}\,\lvert \tau_{\xi\eta}\rvert}{\sin\psi},
\end{aligned}
\qquad k = \lvert \cos\psi + \sin\psi\,\cot\theta\rvert,\ \ 0{,}5 \le k \le 2.
$$

- \( \xi, \eta \) — Richtungen von Schar 1 bzw. Schar 2
- \( \rho_1, \rho_2 \) — geometrischer Bewehrungsgehalt der Scharen [-]; die
  absolute Bewehrung folgt aus \( a_{s} = \rho \cdot t_j \) [mm²/mm]
- \( \psi \) — Scharzwischenwinkel [rad]; \( k \) — Drillkoeffizient,
  üblich \( k = 1 \)

Für \( \alpha = 0,\ \psi = 90^\circ \) gehen diese Gleichungen exakt in die
orthogonale Form des [einfachen Modells](sandwich_einfach.md) über
(\( \sigma_\xi = \sigma_x',\ \sigma_\eta = \sigma_y',\ \tau_{\xi\eta} = \tau_{x'y'} \)).

### Betonnachweis und effektive Druckfestigkeit

Die Betondruckspannung im Deckel (Spurform mit den tatsächlich fliessenden
Bewehrungen) darf die effektive Druckfestigkeit nicht überschreiten:

$$ -\sigma_{c3} = (\rho_1 + \rho_2)\,f_{yd} - (\sigma_{x'} + \sigma_{y'}) \;\le\; f_c $$

Die **effektive Druckfestigkeit** folgt aus dem Norm-Bemessungswert:

$$ f_c = k_c \cdot f_{cd} $$

- \( f_{cd} \) — Bemessungswert der Betondruckfestigkeit [N/mm²]
- \( f_{ctm} = 0{,}3\,f_{ck}^{2/3} \) — mittlere Betonzugfestigkeit [N/mm²]
  (für die Mindestbewehrung)
- \( k_c \) — Abminderungsbeiwert des Druckfelds [-]

Der Beiwert \( k_c \) wird je Bemessungsfall zugeordnet:

$$
k_c =
\begin{cases}
0{,}55 & \text{Fälle 1, 2, 4 (Bewehrung schief zur Druckrichtung)}, \\
1{,}0  & \text{Fall 3 (ungestörter Druckspannungszustand)}.
\end{cases}
$$

### Mindestbewehrung längs

Bei aktivierter Mindestbewehrung gilt je Schar und Deckel eine Untergrenze, die
sich aus der Rissbeanspruchung des Deckels ableitet:

$$ \rho_{min} = \frac{f_{ctm}}{f_{yd}}, \qquad a_{s,\,min}^{j} = \rho_{min}\cdot 2\,d'_j $$

Die Bezugsdicke ist die Start-/Mindestdeckeldicke \( 2\,d'_j \) (nicht die
iterierte Dicke). Die Schar-Bewehrung wird auf diesen Wert angehoben:
\( a_{s} = \max(a_{s,\,\text{Bemessung}},\, a_{s,\,min}^{j}) \).

### Druckzoneniteration

Verletzt ein Deckel im **Fall 3** (zweiachsiger Druck) den Betonnachweis, wird
seine Dicke schrittweise vergrössert, der Hebelarm \( d_v \) neu bestimmt und der
gesamte Durchlauf wiederholt:

$$ \text{wenn}\quad -\sigma_{c3} > k_c f_{cd}\ \wedge\ \text{Fall} = 3\ \wedge\ t_j \le \tfrac{h}{2} - 10\,\text{mm}: \quad t_j \leftarrow t_j + 0{,}01\,h $$

Konvergiert der Nachweis nicht (oder liegt Betonbruch in den Fällen 1, 2, 4 vor),
wird `flag_betonbruch_j` gesetzt. Die Iteration terminiert, weil \( t_j \) monoton
wächst, bis der Nachweis erfüllt ist oder \( t_j > h/2 - 10\,\text{mm}\)
erreicht wird.

!!! note "Querkraft / Schubbewehrung"
    Der Querkraftnachweis des Kerns bestimmt, ob der Kern reisst, und liefert die
    vertikale Schubbewehrung \( \rho_z \) und \( a_{sz} = \rho_z \cdot 10^6 \)
    [mm²/m²]. Das Verfahren ist **modell-gebunden**, nicht frei wählbar: Das
    erweiterte Sandwichmodell nutzt `vereinfacht` (Kern-Riss-Check), die
    Normalmomentenfliessbedingung nutzt `sia262`; ein Mischen ist nicht vorgesehen.
    Die Formeln und Grenzwerte beider Verfahren — sowie der reduzierte
    Umsetzungsstand von `sia262` — sind auf der Seite
    [Querkraftnachweis](querkraft.md) ausgeführt.

## Fallunterscheidungen

Bezugsgrössen je Deckel \( j \): \( \sigma_\xi, \sigma_\eta, \tau_{\xi\eta} \)
(nach Drehung um \( \alpha \) und schiefer Transformation). Die Fall-Nummerierung
entspricht der internen Zählung; in Klammern der gleichbedeutende Fall des
[einfachen Modells](sandwich_einfach.md#fallunterscheidungen).

| Fall | Bedingung | Konsequenz | \( k_c \) |
|---|---|---|---|
| **4** (= einfach Fall 1) — beide Scharen Zug | \( \sigma_\xi + \lvert\tau_{\xi\eta}\rvert > 0 \) und \( \sigma_\eta + \lvert\tau_{\xi\eta}\rvert > 0 \) | \( k = 1 \); \( \rho_1, \rho_2 \) aus den Bemessungsgleichungen | 0,55 |
| **1** (= einfach Fall 2b) — Schar 2 entfällt | \( \sigma_\xi + \lvert\tau_{\xi\eta}\rvert > 0 \), \( \sigma_\eta + \lvert\tau_{\xi\eta}\rvert \le 0 \) | \( k = -\dfrac{\lvert\tau_{\xi\eta}\rvert}{\sigma_\eta} \); \( \rho_2 = 0 \); \( \rho_1 \) mit neuem \( k \) | 0,55 |
| **2** (= einfach Fall 2a) — Schar 1 entfällt | \( \sigma_\xi + \lvert\tau_{\xi\eta}\rvert \le 0 \), \( \sigma_\eta + \lvert\tau_{\xi\eta}\rvert > 0 \) | \( k = -\dfrac{\sigma_\xi}{\lvert\tau_{\xi\eta}\rvert} \); \( \rho_1 = 0 \); \( \rho_2 \) mit \( 1/k \) | 0,55 |
| **3** (= einfach Fall 3) — keine Bewehrung | \( \sigma_\xi + \lvert\tau_{\xi\eta}\rvert \le 0 \) und \( \sigma_\eta + \lvert\tau_{\xi\eta}\rvert \le 0 \) | \( \rho_1 = \rho_2 = 0 \); Betonnachweis über die Hauptspannungen | 1,0 |

!!! warning "Betonbruch und Querkraft"
    Wird \( -\sigma_{c3} > k_c f_{cd} \) und greift die Druckzoneniteration nicht
    (Fall ≠ 3 oder Dickenmarge ausgeschöpft), wird `flag_betonbruch_j` gesetzt
    und \( \eta_{c,j} = -\sigma_{c3}/(k_c f_{cd}) > 1 \). Reisst der Kern
    (Querkraftgrenze überschritten), wird `flag_schubbewehrung` gesetzt und die
    Schubbewehrung \( a_{sz} \) bemessen.

## Bezug zur Anwendung

- Eingabefelder (Geometrie, Scharwinkel, Material, Option *Mindestbewehrung*,
  Querkraftverfahren): [Eingaben (Referenz)](../referenz/eingaben.md).
- Ergebnisgrössen — zusätzlich zum einfachen Modell hier auch \( a_{sz} \) und
  \( \rho_z \) (Schubbewehrung), \( \eta_v, \eta_{kern}, \eta_{c}^{u/o},
  \eta_{total} \), `flag_schubbewehrung`, `flag_kernbruch`:
  [Ausgaben (Referenz)](../referenz/ausgaben.md).
- Querkraftnachweis (Verfahren, Grenzwerte, \( \rho_z \), Zusatzkräfte):
  [Querkraftnachweis](querkraft.md).
- Modellwahl und Einordnung in den Tragsicherheitsnachweis:
  [Grenzzustände](../anwendung/grenzzustaende.md).

## Quellen

- [Seelhofer (2009)](literatur.md#seelhofer2009) — massgebende Quelle des
  Sandwichmodells (Deckelkräfte, Querkraft-Zusatzterme, Membranbemessung,
  Betonnachweis, exaktes Modell der Deckeldicken).
- [SIA 262 (2025)](literatur.md#sia262) — normbasierte Bemessungswerte
  (\( f_{cd}, f_{ctm}, \tau_{cd}, k_c, v_{Rd} \)) und Mindestbewehrung.
- [Seelhofer & Marti (2006)](literatur.md#seelhofer-marti2006) — schief geführte
  Bewehrung und Querkraftgrenze.
