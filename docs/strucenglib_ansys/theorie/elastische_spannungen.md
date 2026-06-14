# Elastische Spannungen (Zustand II)

## Zweck & Grenzzustand

Dieses Modell liefert die **elastischen Spannungen** in Bewehrung und Beton im
**gerissenen Zustand (Zustand II)** — die Stahlspannung \( \sigma_s \) und die
Betondruckspannung \( \sigma_c \). Es bildet den **elastischen Pfad** der
Bemessung (Grenzzustand der Gebrauchstauglichkeit, GZG, sowie Grundlage des
[Ermüdungsnachweises](ermuedung.md), GZ Typ 4). Behandelt werden zwei
Querschnittssituationen:

- **(A) Plattenquerschnitt unter Normalmomenten** — elastische Stahl- und
  Betonspannung eines (einfach oder doppelt bewehrten) Rechteckquerschnitts unter
  Biegung, optional mit Normalkraft.
- **(B) Deckschicht / Scheibe** — elastische Spannungen einer gerissenen
  Stahlbetonscheibe (Sandwichdeckel) im ebenen Spannungszustand über die
  elastische Form des Cracked Membrane Model (CMM).

Ausgabe sind **ausschliesslich Spannungen** (\( \sigma_s, \sigma_c \)). Der
Vergleich mit Grenzwerten — Spannungsbegrenzung im GZG bzw.
Schwingbreitengrenzen bei Ermüdung — erfolgt nachgelagert (siehe
[Ermüdung](ermuedung.md) und [Grenzzustände](../anwendung/grenzzustaende.md)).

!!! warning "Strikte Trennung vom plastischen Pfad (GZ Typ 2)"
    Dieses Modell ist der **elastische** Nachweispfad (GZG / Ermüdung). Es ist
    **strikt getrennt** vom plastischen Tragsicherheitsnachweis (GZ Typ 2), der
    über die [Normalmomenten-Fliessbedingung](normalmomente.md) und die
    [Sandwichmodelle](sandwich_einfach.md) geführt wird. Die beiden Pfade beruhen
    auf unterschiedlichen Materialannahmen (linear-elastisch vs. starr-ideal
    plastisch) und dürfen **nicht vermischt** werden.

## Annahmen & Gültigkeitsbereich

Gemeinsame elastische Grundlage beider Abschnitte:

- **Ebenbleiben der Querschnitte** (Bernoulli-Hypothese) bzw. Verträglichkeit der
  mittleren Verzerrungen der Scheibe.
- **Zustand II** (vollständig gerissen): die **Betonzugfestigkeit wird
  vernachlässigt**; unterhalb der Nulllinie überträgt der Beton keine Spannung.
- **Linear-elastisches Verhalten** von Druckbeton (\( \sigma_c = E_c\,\varepsilon_c \))
  und Bewehrungsstahl (\( \sigma_s = E_s\,\varepsilon_s \)).
- Keine plastischen Reserven, **kein Tension-Stiffening**, keine Langzeiteffekte
  (Kriechen, Schwinden). Der elastische Grenzfall ist konservativ für die
  Spannungsbegrenzung und exakt für die Ermüdung (Spannungsschwingbreiten). Bei
  Bedarf lässt sich Kriechen über einen effektiven Modul
  \( E_{c,\text{eff}} = E_{cm}/(1+\varphi) \) (verändertes \( \alpha_e \))
  berücksichtigen.
- Maßgebend ist der **Mittelwert-Elastizitätsmodul** \( E_{cm} \) des Betons
  (nicht der abgeminderte Bemessungswert), zusammengefasst im Modularverhältnis
  \( \alpha_e \) (siehe unten).
- **Voraussetzung gerissener Zustand:** Liegt das Lastniveau unterhalb des
  Rissmoments (ungerissen, Zustand I), ist der Zustand-II-Ansatz unzulässig (vgl.
  [Ermüdung — Rissmoment](ermuedung.md#rissmoment-zustand-i-grenze)).
- Abschnitt A: Rechteckquerschnitt, Zugbewehrung im Abstand \( d \) vom
  Druckrand, optionale Druckbewehrung im Abstand \( d_2 \); keine Vorspannung.
- Abschnitt B: gerissene Scheibe mit **orthogonaler** Bewehrung
  (Standardfall \( \psi_x = 0,\ \psi_y = 90^\circ \)); fiktive, drehbare,
  spannungsfreie Risse, einachsiger Betondruck parallel zur Rissrichtung.

!!! note "Vorzeichenkonvention — lokal *Druck positiv* in Abschnitt A"
    Im Querschnittsnachweis (Abschnitt A) wird für die innere Spannungsrechnung
    lokal **Druck positiv** gezählt: \( \sigma_c > 0 \) am Druckrand, und die
    Stahlspannung der Zugbewehrung ist bei reiner Biegung **negativ**
    (\( \sigma_s < 0 \)). Das weicht von der äusseren Wiki-Konvention
    *Zug positiv* ab (vgl. [Theorie-Übersicht](uebersicht.md)) und ist beim
    Verketten mit anderen Grössen zu beachten. **Abschnitt B** (Scheibe/Deckel)
    verwendet dagegen die übliche Scheiben-/Tensorkonvention **Zug positiv**
    (\( \sigma_{c3} < 0 \) für den Betonhauptdruck). Innerhalb eines Abschnitts ist
    die Konvention konsistent.

### Modularverhältnis

Beide Abschnitte verwenden das Modularverhältnis

$$ \alpha_e = n = \frac{E_s}{E_{cm}} \qquad [-] $$

mit dem Stahlmodul \( E_s \) und dem Mittelwert-Elastizitätsmodul \( E_{cm} \) des
Betons. Für den elastischen Spannungsnachweis ist \( E_{cm} \) maßgebend (nicht der
mit einem Teilsicherheitsbeiwert abgeminderte Bemessungswert). Die Formeln sind
invariant gegenüber \( \alpha_e \); nur dessen Zahlenwert ändert sich mit dem
Materialkatalog.

## Gleichungen

### Abschnitt A — Plattenquerschnitt unter Normalmomenten

Notation: \( b \) Querschnittsbreite (je Laufmeter \( b = 1 \) mm), \( h \) Dicke,
\( A_s \) Zugbewehrung im Abstand \( d \) vom Druckrand, \( A_{s2} \)
Druckbewehrung im Abstand \( d_2 \); \( M \) Biegemoment, \( N \) Normalkraft
(Druck positiv), bezogen auf die Querschnittsmitte \( h/2 \).

#### Reine Biegung (\( N = 0 \))

Die **Druckzonenhöhe** \( x \) folgt aus dem Kräftegleichgewicht am gerissenen
Querschnitt (erstes Moment aller ideellen Teilflächen um die Nulllinie gleich
null):

$$ \frac{b}{2}\,x^2 + \alpha_e\,(A_s + A_{s2})\,x - \alpha_e\,(A_s\,d + A_{s2}\,d_2) = 0 $$

mit der physikalischen (positiven) Wurzel

$$ x = \frac{-\alpha_e\,(A_s + A_{s2}) + \sqrt{\bigl(\alpha_e\,(A_s + A_{s2})\bigr)^2 + 2\,b\,\alpha_e\,(A_s\,d + A_{s2}\,d_2)}}{b} \qquad [\text{mm}]. $$

Das **Trägheitsmoment** des beton-ideellen Querschnitts im Zustand II beträgt

$$ I_{II} = \frac{b\,x^3}{3} + \alpha_e\,A_s\,(d - x)^2 + \alpha_e\,A_{s2}\,(x - d_2)^2 \qquad [\text{mm}^4]. $$

Damit ergeben sich die Spannungen zu

$$
\begin{aligned}
\sigma_c   &= \frac{M\,x}{I_{II}}, &&\quad (\text{Druck} > 0,\ \text{Druckrand}) \\[2pt]
\sigma_s   &= -\,\frac{\alpha_e\,M\,(d - x)}{I_{II}}, &&\quad (\text{Zug} < 0,\ \text{Zugbewehrung}) \\[2pt]
\sigma_{s2} &= \frac{\alpha_e\,M\,(x - d_2)}{I_{II}}, &&\quad (\text{nur } A_{s2} > 0).
\end{aligned}
$$

Für den einfach bewehrten Querschnitt (\( A_{s2} = 0 \)) gilt mit dem inneren
Hebelarm \( z = d - x/3 \) die Kontrollbeziehung \( \sigma_s = -M/(A_s\,z) \).

- \( x \) — Druckzonenhöhe [mm]; \( I_{II} \) — Trägheitsmoment Zustand II [mm⁴]
- \( \sigma_c \) — Betondruckspannung am Druckrand [N/mm²]
- \( \sigma_s,\ \sigma_{s2} \) — Spannung in Zug- bzw. Druckbewehrung [N/mm²]
- \( M \) — Biegemoment [Nmm] (je Laufmeter [Nmm/mm])

#### Biegung mit Normalkraft (\( M + N \))

Mit der Wirkungslinie der Normalkraft ab Druckrand \( e_d = h/2 - M/N \) [mm] führt
das erste Moment der beton-ideellen Teilflächen um diese Wirkungslinie auf eine
**kubische Gleichung** in \( x \):

$$ \frac{b}{6}\,x^3 - \frac{b\,e_d}{2}\,x^2 + \alpha_e\!\sum_j A_j\,(d_j - e_d)\,x - \alpha_e\!\sum_j A_j\,(d_j - e_d)\,d_j = 0, $$

wobei über die Bewehrungslagen \( j \) (\( A_s \) bei \( d \), \( A_{s2} \) bei
\( d_2 \)) summiert wird. Maßgebend ist die kleinste physikalisch sinnvolle reelle
Wurzel mit \( 0 < x \le h \); die Lösung erfolgt geschlossen (Cardano-Verfahren,
siehe [Lösung der Polynome](#losung-der-polynome)). Mit dem ersten Moment
\( A^\* = \tfrac{b\,x^2}{2} + \alpha_e A_s\,(x - d)\,[+\,\alpha_e A_{s2}\,(x - d_2)] \)
und der Krümmungsgrösse \( E_c\,\kappa = N / A^\* \) ergeben sich die Spannungen:

$$
\begin{aligned}
\sigma_c   &= (E_c\,\kappa)\,x, \\
\sigma_s   &= \alpha_e\,(E_c\,\kappa)\,(x - d), &&\quad (x < d \Rightarrow \text{Zug} < 0) \\
\sigma_{s2} &= \alpha_e\,(E_c\,\kappa)\,(x - d_2), &&\quad (\text{nur } A_{s2} > 0).
\end{aligned}
$$

#### Momenteneingabe in Bewehrungsrichtung

Für die Spannungsrechnung wird das reale Plattenmoment elastisch in die jeweilige
Bewehrungsrichtung \( \alpha \) transformiert (Tensorrotation):

$$ m_\alpha = m_x\cos^2\alpha + m_y\sin^2\alpha + 2\,m_{xy}\sin\alpha\cos\alpha \qquad [\text{Nmm/mm}]. $$

\( m_\alpha \) wird je Bewehrungsrichtung separat als \( M \) eingesetzt (mit
\( b = 1 \) mm, \( A_s = a_s \) [mm²/mm]). Diese Transformation gilt für orthogonale
und schiefe Bewehrung (\( \alpha \) = Scharwinkel) und ist die für den
**Ermüdungsnachweis** maßgebende Variante, da das Schnittgrössenpaar (Ober- und
Unterlast) ohne Drillzuschlag konsistent transformiert wird.

### Abschnitt B — Deckschicht / Scheibe (elastische CMM)

Ein Sandwichdeckel wird als gerissene Stahlbeton-**Scheibe** im ebenen
Spannungszustand behandelt. Eingang sind die Membranspannungen
\( \sigma_x, \sigma_y, \tau_{xy} \) (= Deckelkraft / Deckeldicke) und die
Bewehrungsgrade \( \rho_x, \rho_y \). Die elastische Form des Cracked Membrane
Model liefert in geschlossener Form die Rissrichtung \( \theta_r \), die
Stahlspannungen \( \sigma_{sx}, \sigma_{sy} \) und die Betondruckspannung
\( \sigma_{c3} \).

!!! note "Elastischer Grenzfall des CMM"
    Im elastischen Grenzfall sind das klassische Druckfeldmodell und das gerissene
    Scheibenmodell (Kaufmann/Marti) identisch. Der Unterschied — Rissabstand und
    Tension-Stiffening — betrifft nur die nichtlineare Stufe und ist hier **nicht**
    Gegenstand. Die hier verwendete elastische Form ist doppelt literaturbelegt
    ([Seelhofer 2009](literatur.md#seelhofer2009) Gl. (5.90)–(5.99),
    [Kaufmann 1998](literatur.md#kaufmann1998) Kap. 5.2).

**Grundbausteine.** Mit dem Transformationsvektor
\( \mathbf{t}(\alpha) = \bigl[\cos^2\alpha,\ \sin^2\alpha,\ -\sin\alpha\cos\alpha\bigr] \)
(Voigt-Notation \([xx, yy, xy]\), \( xy = \gamma_{xy} \) Ingenieur-Schubverzerrung)
setzt sich die gerissene Steifigkeit aus einem rang-1-Betonanteil in Rissrichtung
und dem Stahlanteil zusammen:

$$
c^{II}_{c,ij}(\theta_r) = E_c\,t_i(\theta_r)\,t_j(\theta_r),
\qquad
c_{s} = \operatorname{diag}\bigl(E_s\,\rho_x,\ E_s\,\rho_y,\ 0\bigr),
$$

mit dem elastischen Stoffgesetz und seiner Inversion

$$
\sigma_i = \bigl[c^{II}_{c,ij}(\theta_r) + c_{s,ij}\bigr]\,\varepsilon_j,
\qquad
\varepsilon_i = \bigl[c^{II}_{c}(\theta_r) + c_{s}\bigr]^{-1}\,\sigma_j.
$$

**Rissrichtung (orthogonal).** Die Rissrichtung \( \theta_r \) ist statisch
überzählig und folgt für orthogonale Bewehrung aus einer Gleichung 4. Grades in
\( c = \cot\theta_r \):

$$ \rho_y\,(1 + n\,\rho_x)\,c^4 + \rho_y\,\frac{\sigma_x}{\tau_{xy}}\,c^3 - \rho_x\,\frac{\sigma_y}{\tau_{xy}}\,c - \rho_x\,(1 + n\,\rho_y) = 0. $$

Von den vier Wurzeln ist die reelle Wurzel mit
\( \sigma_{c3} = E_c\,\varepsilon_i\,t_i(\theta_r) < 0 \) (Druckfeld) maßgebend; die
Lösung erfolgt geschlossen (Ferrari-Verfahren, siehe
[Lösung der Polynome](#losung-der-polynome)). Zwei analytische Grenzfälle dienen
als Kontrolle:

$$
\text{reiner Schub:}\quad \cot^4\theta_r = \frac{\rho_x\,(1 + n\,\rho_y)}{\rho_y\,(1 + n\,\rho_x)} \approx \frac{\rho_x}{\rho_y},
\qquad
\text{reiner Zug } \sigma_1 \text{ unter } \phi \ (n=0):\quad \cot\theta_r = \left(\frac{\rho_x}{\rho_y}\,\tan\phi\right)^{1/3}.
$$

**Spannungen bei bekanntem \( \theta_r \).** Aus dem inversen Stoffgesetz folgen die
Verzerrungen \( \boldsymbol{\varepsilon} = [\varepsilon_x, \varepsilon_y, \gamma_{xy}] \)
und damit

$$
\begin{aligned}
\varepsilon_3 &= \varepsilon_i\,t_i(\theta_r) &&(\text{Druck} < 0), &
\varepsilon_1 &= \varepsilon_i\,t_i(\theta_r - \tfrac{\pi}{2}) &&(\text{Zug} > 0), \\
\sigma_{c3} &= E_c\,\varepsilon_3 &&(\text{Betonhauptdruck} < 0), &
\sigma_{sx} &= E_s\,\varepsilon_x,\quad \sigma_{sy} = E_s\,\varepsilon_y. &&
\end{aligned}
$$

- \( \sigma_x, \sigma_y, \tau_{xy} \) — Membranspannungen des Deckels [N/mm²]
- \( \rho_x, \rho_y \) — Bewehrungsgrade der Scheibe [-]
- \( \theta_r \) — Rissrichtung [rad]; \( \sigma_{sx}, \sigma_{sy} \) —
  Stahlspannungen [N/mm²]; \( \sigma_{c3} \) — Betonhauptdruckspannung [N/mm²]

### Lösung der Polynome {#losung-der-polynome}

Die Nulllinien- bzw. Rissrichtungsbestimmung führt auf Polynome höheren Grades. Die
**kubische** Gleichung (Biegung mit Normalkraft, Abschnitt A) wird geschlossen über
das **Cardano-Verfahren** gelöst, die **quartische** Gleichung (Rissrichtung der
elastischen CMM, Abschnitt B) über das **Ferrari-Verfahren** (resolvente Kubik).
Die Polynomlösung ist lediglich das numerische **Verfahren** zur Bestimmung von
\( x \) bzw. \( \theta_r \) — die maßgebende Wurzel wird über die physikalischen
Kriterien (\( 0 < x \le h \) bzw. \( \sigma_{c3} < 0 \)) ausgewählt.

## Varianten

| Situation | Modell | Maßgebende Gleichungen | Ausgabe |
|---|---|---|---|
| Plattenquerschnitt, reine Biegung (\( N = 0 \)) | Zustand II, Abschnitt A | quadratische Nulllinie, \( I_{II} \) | \( \sigma_c,\ \sigma_s,\ \sigma_{s2} \) |
| Plattenquerschnitt, Biegung + Normalkraft | Zustand II, Abschnitt A | kubische Nulllinie (Cardano) | \( \sigma_c,\ \sigma_s,\ \sigma_{s2} \) |
| Einfach / doppelt bewehrt | Abschnitt A | \( A_{s2} = 0 \) bzw. \( A_{s2} > 0 \) | zusätzlich \( \sigma_{s2} \) |
| Sandwichdeckel (Scheibe) | elastische CMM, Abschnitt B | Quartik in \( \cot\theta_r \) (Ferrari) | \( \sigma_{sx},\ \sigma_{sy},\ \sigma_{c3} \) |

!!! note "Geltungsbereich der elastischen CMM"
    Abschnitt B ist für **orthogonale** Bewehrung und \( \tau_{xy} > 0 \) umgesetzt.
    Schiefwinklige Bewehrung im elastischen Pfad sowie die volle nichtlineare CMM
    (Tension-Stiffening) sind nicht Gegenstand dieser Seite. Die im rein
    elastischen Modell berechneten Stahlspannungen können rechnerisch über der
    Streckgrenze liegen; eine Fliessgrenzen- bzw. Grenzwertprüfung erfolgt
    nachgelagert.

## Bezug zur Anwendung

- Eingabefelder (Geometrie \( h \), statische Höhe \( d \) bzw. Randabstand,
  Ist-Bewehrung \( a_{sx}/a_{sy} \), Material \( E_s,\ E_{cm} \) bzw. \( f_{ck} \),
  Result-Sets der Lastzustände): [Eingaben (Referenz)](../referenz/eingaben.md).
- Ergebnisgrössen (Stahlspannung \( \sigma_s \), Betondruckspannung
  \( \sigma_c \) bzw. \( \sigma_{c3} \), Rissrichtung \( \theta_r \)):
  [Ausgaben (Referenz)](../referenz/ausgaben.md).
- Einordnung in den elastischen Nachweispfad und Modellwahl
  (Normalmomente vs. Sandwichdeckel): [Grenzzustände](../anwendung/grenzzustaende.md).
- Aufbauend auf diesen Spannungen: [Ermüdungsnachweis](ermuedung.md)
  (Spannungsschwingbreite \( \Delta\sigma_s \)).

## Quellen

- [Seelhofer (2009)](literatur.md#seelhofer2009) — massgebende Quelle der
  elastischen Deckel-/Scheibenspannungen (elastische CMM, Gl. (5.90)–(5.99)) und
  der Momententransformation in Bewehrungsrichtung.
- [Kaufmann (1998)](literatur.md#kaufmann1998) — Originalquelle des Cracked
  Membrane Model (CMM, Kap. 5.2); unabhängige Bestätigung der elastischen Form und
  der Rissrichtung (orthogonaler Druckfeld-Grenzfall).
- [SIA 262 (2025)](literatur.md#sia262) — Materialkennwerte (\( E_s \),
  \( E_{cm} \)) und Grundlage der elastischen Spannungsbegrenzung im GZG.
