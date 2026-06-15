# Einfaches Sandwichmodell

## Zweck & Grenzzustand

Das einfache Sandwichmodell bemisst die erforderliche Biegebewehrung von
Stahlbeton-Flächentragwerken im **Grenzzustand der Tragsicherheit (GZ Typ 2,
plastisch)**. Die Platte wird gedanklich in zwei dünne, bewehrte Deckel (unten =
u, oben = o) und einen dazwischenliegenden Kern zerlegt. Die Biege- und
Drillmomente sowie die Membrankräfte werden als Kräftepaar auf die beiden Deckel
aufgeteilt und dort als ebener Scheibenzustand bemessen; der Kern überträgt die
Querkräfte. Das Verfahren ist eine Gleichgewichtslösung (statische Methode,
unterer Grenzwert der Traglast).

## Annahmen & Gültigkeitsbereich

- Starr-ideal plastisches Verhalten von Beton und Bewehrung; Beton **ohne
  Zugfestigkeit**, Fliessbedingung \( -f_c \le \sigma_c \le 0 \).
- Bewehrung als fein verteilte Fasern mit einachsigem Spannungszustand in
  Faserrichtung und starrem Verbund zum Beton.
- Ebenes Stahlbeton-Flächentragwerk konstanter Dicke; kleine Verformungen
  (Theorie 1. Ordnung); monotone, (quasi-)statische Belastung; ausreichende
  Mindestbewehrung (kein Versagen bei Erstrissbildung).
- Bemessung im **Fliessregime 1**: alle massgebenden Bewehrungslagen fliessen auf
  Zug, der Beton erreicht die effektive Druckfestigkeit nicht; keine
  Druckbewehrung.
- Die Deckel werden als Scheibenelemente (homogener ebener Spannungszustand über
  die Deckeldicke) behandelt und nach der Membranbemessung bewehrt.
- Der Hebelarm \( d_v \) (Abstand der Deckel-Mittelflächen) wird als **konstant**
  vorausgesetzt.
- Neigung des Betondruckfelds beschränkt: \( 0{,}5 \le k \le 2 \) bzw.
  \( 0{,}5 \le \cot\theta \le 2 \).
- **Querkraft klein**: die nominelle Schubspannung \( \tau_0 = v_0/d_v \) bleibt
  unter dem Grenzwert nach [Querkraft](#querkraft-gultigkeitsgrenze) — sonst ist
  das einfache Modell nicht mehr gültig.
- Deckeldicken so gewählt, dass Betonbruch nicht massgebend wird; es gilt
  \( t_{u} + t_{o} \le h \). Gute Näherung, wenn die Deckeldicke etwa dem
  doppelten Randabstand des Bewehrungsschwerpunkts entspricht.

!!! note "Notation"
    \(x, y\) liegen in der Plattenmittelebene; **u** = unten, **o** = oben.
    **Zug positiv**; Momente positiv = Zug an der Unterseite (unten). Einheiten:
    \(n\) [N/mm], \(m\) [Nmm/mm], \(v\) [N/mm], \(f, \sigma\) [N/mm²],
    \(a_s\) [mm²/mm], Längen [mm], Winkel [rad]. Die durchgängige Konvention legt
    die [Theorie-Übersicht](uebersicht.md) fest. Alle Symbole:
    [Bezeichnungen](../referenz/bezeichnungen.md).

## Gleichungen

### Hebelarm und Deckeldicken

Der innere Hebelarm ist der Abstand der beiden Deckel-Mittelflächen:

$$ d_v = h - \frac{t_{o}}{2} - \frac{t_{u}}{2} $$

- \( d_v \) — Hebelarm der inneren Kräfte [mm]
- \( h \) — Plattendicke [mm]
- \( t_{u},\, t_{o} \) — Dicke des unteren bzw. oberen Sandwichdeckels [mm]

Für eine Erstschätzung der Deckeldicke gilt \( t \approx 0{,}2\,h \) oder
\( t_j \approx 2\,c_j \), wobei \( c_j \) der Randabstand des
Bewehrungsschwerpunkts des Deckels \(j\) ist [mm]. Mit \( t_j = 2\,c_j \) folgt
\( d_v = h - c_{u} - c_{o} \). Nach der Bemessung wird die Dicke über den
[Betonnachweis](#betonnachweis-im-deckel) kontrolliert und gegebenenfalls
korrigiert.

### Deckelkräfte

Die Schnittgrössen werden als Kräftepaar auf die beiden Deckel aufgeteilt. Der
untere Deckel erhält die halbe Membrankraft **plus** den Momentenanteil
\( m/d_v \), der obere Deckel die halbe Membrankraft **minus** diesen Anteil:

$$
\begin{aligned}
n_x^{u}  &= \frac{n_x}{2}  + \frac{m_x}{d_v},   & n_x^{o}  &= \frac{n_x}{2}  - \frac{m_x}{d_v}, \\
n_y^{u}  &= \frac{n_y}{2}  + \frac{m_y}{d_v},   & n_y^{o}  &= \frac{n_y}{2}  - \frac{m_y}{d_v}, \\
n_{xy}^{u} &= \frac{n_{xy}}{2} + \frac{m_{xy}}{d_v}, & n_{xy}^{o} &= \frac{n_{xy}}{2} - \frac{m_{xy}}{d_v}.
\end{aligned}
$$

- \( n_x, n_y, n_{xy} \) — Membrankräfte der Platte [N/mm]
- \( m_x, m_y, m_{xy} \) — Biege- und Drillmomente der Platte [Nmm/mm]
- \( n_x^{j}, n_y^{j}, n_{xy}^{j} \) — Membrankräfte im Deckel \( j \in \{u, o\} \) [N/mm]

Jeder Deckel wird anschliessend **separat** als Scheibenelement
(Membranbemessung) bewehrt.

### Membranbemessung des Deckels (orthogonale Bewehrung)

Für orthogonale Bewehrung (\( \alpha = 0,\ \varphi = 90^\circ \)) und Fliessregime
1 (beide Scharen fliessen auf Zug) gilt je Deckel \( j \):

$$
\begin{aligned}
a_{sx}^{j} \cdot f_{yd} &\ge n_x^{j} + k\,\lvert n_{xy}^{j}\rvert, \\
a_{sy}^{j} \cdot f_{yd} &\ge n_y^{j} + \tfrac{1}{k}\,\lvert n_{xy}^{j}\rvert.
\end{aligned}
$$

- \( a_{sx}^{j}, a_{sy}^{j} \) — erforderliche Bewehrung je Laufmeter in x- bzw.
  y-Richtung im Deckel \(j\) [mm²/mm]
- \( f_{yd} \) — Bemessungswert der Stahlfliessgrenze [N/mm²]
- \( k \) — frei wählbarer Drillkoeffizient (\( k = \cot\theta \) im
  Scheibenfall), Beschränkung \( 0{,}5 \le k \le 2 \); üblich \( k = 1 \)
- \( \theta \) — Neigung des Betondruckfelds [rad]

Die Wahl \( k = 1 \) minimiert den Gesamtbewehrungsaufwand und die
Betonbeanspruchung. Wird die rechte Seite einer Gleichung negativ, ist in dieser
Richtung Druck zu erwarten und keine Bewehrung erforderlich; dann greifen die
[Fallunterscheidungen](#fallunterscheidungen).

### Betonnachweis im Deckel

Die Betondruckfestigkeit des Deckels darf nicht überschritten werden
(Regime-1-Grenze):

$$ \bigl(a_{sx}^{j} + a_{sy}^{j}\bigr)\,f_{yd} - \bigl(n_x^{j} + n_y^{j}\bigr) \le f_c \cdot t_j $$

Bei Bemessung mit Gleichheit ist dies gleichbedeutend mit
\( \lvert n_{c3}^{j}\rvert \le f_c \cdot t_j \), wobei \( n_{c3}^{j} \) die
Betonhauptdruckkraft im Deckel ist (negativ = Druck) [N/mm]. Ist der Nachweis
nicht erfüllt, sind die Deckeldicken zu vergrössern (Iteration, \( d_v \) wird
kleiner) oder die Beanspruchung liegt ausserhalb des einfachen Modells.

Die **effektive Betondruckfestigkeit** \( f_c \) [N/mm²] folgt in der Anwendung
aus dem Norm-Bemessungswert \( f_c = k_c \cdot f_{cd} \) (Abminderungsbeiwert
\( k_c \), Default 0,55). Für Traglastvergleiche dient der Bruchwert
\( f_c = 1{,}6\,f_{ck}^{2/3} \le 0{,}6\,f_{ck} \).

### Querkraft: Gültigkeitsgrenze {#querkraft-gultigkeitsgrenze}

Mit der Hauptquerkraft \( v_0 = \sqrt{v_x^2 + v_y^2} \) [N/mm] ergibt sich die
nominelle Schubspannung im Kern zu \( \tau_0 = v_0 / d_v \) [N/mm²]. Auf
Querkraftbewehrung darf in der Regel verzichtet werden (Kern ungerissen,
Deckelkräfte unbeeinflusst), solange **beide** Bedingungen erfüllt sind:

$$ \tau_0 < \frac{\sqrt{f_{ck}}}{6}\ \,[\text{N/mm}^2] \qquad\text{und}\qquad h < 400\ \text{mm} $$

- \( f_{ck} \) — charakteristische Betondruckfestigkeit (Zylinderdruckfestigkeit)
  des Betons [N/mm²]

Ist mindestens eine Bedingung verletzt (\( \tau_0 \ge \sqrt{f_{ck}}/6 \) oder
\( h \ge 400 \) mm), reisst der Kern: dann sind Schubbewehrung und
Zusatz-Deckelkräfte erforderlich, und das einfache Modell allein genügt nicht.
Dieser Fall wird über das [erweiterte Sandwichmodell](sandwich_erweitert.md) und
den [Querkraftnachweis](querkraft.md) abgedeckt.

!!! warning "Drill-/Dickengrenze"
    Das Element muss für die Drill-/Schubbeanspruchung ausreichend dick sein:

    $$ h \ge \frac{2}{f_c}\,\sqrt{n_{xy}^2 + 2\,f_c\,\lvert m_{xy}\rvert} $$

    Für \( n_{xy} = 0 \) entspricht dies \( \lvert m_{xy}\rvert \le f_c\,h^2/8 \).
    Wird die Grenze unterschritten, ist das Element zu dünn (Betonbruch
    massgebend).

## Fallunterscheidungen

Bezugsgrössen je Deckel \( j \): \( n_x^{j}, n_y^{j}, n_{xy}^{j} \). Die Tabelle
ist für \( k = 1 \) ausgewertet. **Fall 3** (zweiachsiger Druck) ist zuerst zu
prüfen — er hat Vorrang vor 2a und 2b.

| Fall | Bedingung | Konsequenz |
|---|---|---|
| **1** — beide Scharen Zug | \( n_x^{j} + \lvert n_{xy}^{j}\rvert > 0 \) und \( n_y^{j} + \lvert n_{xy}^{j}\rvert > 0 \) | \( a_{sx}^{j} f_{yd} \ge n_x^{j} + \lvert n_{xy}^{j}\rvert \); \( a_{sy}^{j} f_{yd} \ge n_y^{j} + \lvert n_{xy}^{j}\rvert \); \( n_{c3}^{j} = -2\lvert n_{xy}^{j}\rvert \) |
| **2a** — x-Richtung ohne Bewehrung | \( n_x^{j} \le -\lvert n_{xy}^{j}\rvert \), und nicht Fall 3 | \( a_{sx}^{j} = 0 \); \( a_{sy}^{j} f_{yd} \ge n_y^{j} - \dfrac{(n_{xy}^{j})^2}{n_x^{j}} \); \( n_{c3}^{j} = n_x^{j} + \dfrac{(n_{xy}^{j})^2}{n_x^{j}} \) |
| **2b** — y-Richtung ohne Bewehrung | \( n_y^{j} \le -\lvert n_{xy}^{j}\rvert \), und nicht Fall 3 | \( a_{sy}^{j} = 0 \); \( a_{sx}^{j} f_{yd} \ge n_x^{j} - \dfrac{(n_{xy}^{j})^2}{n_y^{j}} \); \( n_{c3}^{j} = n_y^{j} + \dfrac{(n_{xy}^{j})^2}{n_y^{j}} \) |
| **3** — zweiachsiger Druck | \( n_x^{j} + n_y^{j} \le 0 \) und \( n_x^{j}\,n_y^{j} \ge (n_{xy}^{j})^2 \) | keine Bewehrung; Betonnachweis \( (n_{xy}^{j})^2 \le (n_x^{j} + f_c t_j)(n_y^{j} + f_c t_j) \), \( n_x^{j}, n_y^{j} \ge -f_c t_j \) |

!!! note "Schiefe Bewehrung"
    Bei schief geführter Bewehrung (\( \alpha \ne 0 \) oder \( \varphi \ne 90^\circ \))
    werden die Deckelkräfte zuerst um \( \alpha \) gedreht und in die schiefen
    Komponenten \( n_\xi, n_\eta, n_{\xi\eta} \) (Schar 1 / Schar 2) transformiert;
    die Bemessungs- und Fallgleichungen gelten dann mit \( /\sin\varphi \) und
    \( k = \lvert \cos\varphi + \sin\varphi\,\cot\theta\rvert \) sinngemäss. Für
    \( \varphi = 90^\circ \) gehen sie exakt in die orthogonale Form über. Die
    vollständige schiefe Formulierung ist beim
    [erweiterten Modell](sandwich_erweitert.md) ausgeführt.

## Bezug zur Anwendung

- Eingabefelder (Geometrie \(h\), Deckungen, Stabdurchmesser, Scharwinkel,
  Material \(f_{cd}/f_{ck}\), \(k_c\)): [Eingaben (Referenz)](../referenz/eingaben.md).
- Ergebnisgrössen (\( a_{sxu}, a_{syu}, a_{sxo}, a_{syo} \),
  \( n_{c3}^{u}/n_{c3}^{o} \), \( \tau_0 \), `flag_betonbruch_*`,
  `flag_querkraft`, `flag_dickengrenze`): [Ausgaben (Referenz)](../referenz/ausgaben.md).
- Modellwahl und Einordnung in den Tragsicherheitsnachweis:
  [Grenzzustände](../anwendung/grenzzustaende.md).

## Quellen

- [Seelhofer (2009)](literatur.md#seelhofer2009) — massgebende Quelle der
  Deckelkräfte, Membranbemessung, Fallunterscheidungen und Betonnachweis.
- [Seelhofer & Marti (2006)](literatur.md#seelhofer-marti2006) — Deckeldicken,
  Hebelarm und Querkraftgrenze, insbesondere bei schief geführter Bewehrung.
- [Marti et al. (1999)](literatur.md#marti1999) — Grundlagen des Sandwichmodells
  und der Scheibenbemessung (Tragverhalten von Stahlbeton).
