# Normalmomenten-Fliessbedingung

## Zweck & Grenzzustand

Die Normalmomenten-Fliessbedingung bemisst die erforderliche Biegebewehrung von
auf Biegung und Drillung beanspruchten Stahlbetonplatten im **Grenzzustand der
Tragsicherheit (GZ Typ 2, plastisch)**. Sie beruht auf der Theorie der
Fliessgelenklinien: Versagen tritt entlang plastischer Gelenklinien ein, in denen
nur das zur Linie senkrechte Biegemoment \( m_n \) Dissipation leistet. Aus den
Biege- und Drillmomenten \( m_x,\, m_y,\, m_{xy} \) werden je Plattenseite und je
Bewehrungsschar die erforderlichen plastischen Biegewiderstände bestimmt; diese
werden anschliessend über den Spannungsblock des Querschnitts in eine
erforderliche Bewehrung \( a_s \) je Lage umgerechnet. Das Verfahren liefert einen
**oberen Grenzwert der Traglast** (kinematische Methode), während die Überlagerung
der plastischen Lagenmomente einen unteren Grenzwert der Lagenwiderstände bildet.

## Annahmen & Gültigkeitsbereich

- Starr-ideal plastisches Verhalten von Beton und Bewehrung; Betonzugfestigkeit
  vernachlässigt; Bewehrung mit einachsigem Spannungszustand in Stabrichtung.
- Reine Biege- und Drillbeanspruchung (\( m_x, m_y, m_{xy} \)); keine
  Membrankräfte. Querkraft- und Durchstanznachweise werden separat geführt.
- Fliessgelenklinien als Diskontinuitäten des Verschiebungsfelds; Dissipation nur
  durch das Moment \( m_n \) senkrecht zur Linie, Membrankraft \( n_n = 0 \) und
  relative Gleitung gleich null gesetzt.
- Überlagerung der plastischen Lagenmomente in Bewehrungsrichtung (Näherung). Bei
  orthogonaler Bewehrung wird die Betonfliessbedingung dabei nicht verletzt; die
  Näherung liefert einen unteren Grenzwert der plastischen Momente.
- Anwendbar für Platten mit nicht zu grossen Drillmomenten und orthogonal (oder
  schief, aber geradlinig) verlaufenden Bewehrungen. Weicht die Richtung der
  Hauptbeanspruchung deutlich von der Hauptbewehrung ab, ist dies gesondert zu
  berücksichtigen.
- Querschnittsbemessung je Lage mit rechteckigem Spannungsblock der Höhe
  \( 0{,}85\,x \) und Spannung \( f_{cd} \); **keine Druckbewehrung**.
- Vier Bewehrungslagen: Lage 1/2 unten, Lage 3/4 oben (Lage 1 und 4 aussen). Die
  beiden äusseren Lagen (1, 4) verlaufen in derselben Richtung, die inneren (2, 3)
  in der jeweils anderen.
- Schiefe Bewehrung: ein Scharzwischenwinkel \( \varphi \) je Plattenseite, Schar
  1 unter \( \alpha \), Schar 2 unter \( \alpha + \varphi \); \( 0 < \varphi < \pi \).
- **Duktilität / plastische Umlagerung** ohne rechnerischen Verformungsnachweis
  nur zulässig, solange die bezogene Druckzonenhöhe je Lage die
  Duktilitätsgrenze einhält (siehe unten).

!!! note "Notation"
    \(x, y\) liegen in der Plattenmittelebene; **u** = unten, **o** = oben.
    **Zug positiv**; Momente positiv = Zug an der Unterseite (unten). Schar 1 (= ξ)
    verläuft unter \( \alpha \), Schar 2 (= η) unter \( \alpha + \varphi \) zur
    x-Achse. Einheiten: \(m\) [Nmm/mm], \(f\) [N/mm²], \(a_s\) [mm²/mm],
    Längen [mm], Winkel [rad]. Die durchgängige Konvention legt die
    [Theorie-Übersicht](uebersicht.md) fest. Alle Symbole:
    [Bezeichnungen](../referenz/bezeichnungen.md).

## Gleichungen

### Momententransformation und Hauptmomente

In eine um \( \varphi \) gedrehte Richtung transformieren sich die Momente nach

$$
\begin{aligned}
m_n  &= m_x\cos^2\varphi + m_y\sin^2\varphi + 2\,m_{xy}\sin\varphi\cos\varphi, \\
m_t  &= m_x\sin^2\varphi + m_y\cos^2\varphi - 2\,m_{xy}\sin\varphi\cos\varphi, \\
m_{tn} &= (m_y - m_x)\sin\varphi\cos\varphi + m_{xy}\,(\cos^2\varphi - \sin^2\varphi).
\end{aligned}
$$

Die Hauptmomente und ihre Richtung (massgebend für die invariante Fallprüfung)
folgen aus

$$
m_{1,2} = \frac{m_x + m_y}{2} \pm \sqrt{\left(\frac{m_x - m_y}{2}\right)^2 + m_{xy}^2},
\qquad
\cot 2\varphi_{1m} = \frac{m_x - m_y}{2\,m_{xy}}.
$$

- \( m_x, m_y \) — Biegemomente, \( m_{xy} \) — Drillmoment [Nmm/mm]
- \( m_n, m_t \) — Biegemoment senkrecht / parallel zur Schnittrichtung [Nmm/mm]
- \( m_1, m_2 \) — grösseres / kleineres Hauptmoment [Nmm/mm]

### Bemessungsgleichungen (orthogonale Bewehrung)

Für orthogonale Bewehrung ergeben sich die erforderlichen plastischen
Biegewiderstände je Plattenseite in Parameterform mit dem frei wählbaren
Drillkoeffizienten \( k \) bzw. \( k' \):

$$
\begin{aligned}
m_{wd1}^{u} &\ge m_x + k\,\lvert m_{xy}\rvert, &
m_{wd2}^{u} &\ge m_y + \tfrac{1}{k}\,\lvert m_{xy}\rvert, \\[2pt]
m_{wd1}^{o} &\ge -m_x + k'\,\lvert m_{xy}\rvert, &
m_{wd2}^{o} &\ge -m_y + \tfrac{1}{k'}\,\lvert m_{xy}\rvert.
\end{aligned}
$$

- \( m_{wd1}^{j}, m_{wd2}^{j} \) — erforderlicher Biegewiderstand der Schar 1 / 2
  auf der Seite \( j \in \{u, o\} \) [Nmm/mm] (orthogonal: x- bzw.
  y-Richtung); positiv definiert
- \( k, k' \) — Drillkoeffizient unten / oben (\( k > 0 \)); \( k = 1 \)
  minimiert die Summe der plastischen Momente. Empfehlung \( 0{,}5 \le k \le 2 \)

Die Form mit \( k = k' = 1 \) entspricht dem Normformat der Fliessbedingungen
\( m_x + \lvert m_{xy}\rvert \le m_{xRd} \) usw.

### Schiefe Bewehrung

Bei schief geführter Bewehrung (\( \varphi \ne 90^\circ \)) werden die Momente
zuerst in die schiefen Komponenten \( m_\xi,\, m_\eta,\, m_{\xi\eta} \) der
Bewehrungsrichtungen transformiert:

$$
\begin{aligned}
m_\xi      &= m_x\sin\varphi + m_y\cos\varphi\,\cot\varphi - 2\,m_{xy}\cos\varphi, \\
m_\eta     &= m_y / \sin\varphi, \\
m_{\xi\eta} &= m_{xy} - m_y\,\cot\varphi.
\end{aligned}
$$

Die Bemessungsgleichungen lauten dann mit dem Faktor \( 1/\sin\varphi \):

$$
\begin{aligned}
m_{wd1}^{u} &\ge \tfrac{1}{\sin\varphi}\bigl( m_\xi  + k\,\lvert m_{\xi\eta}\rvert\bigr), &
m_{wd2}^{u} &\ge \tfrac{1}{\sin\varphi}\bigl( m_\eta + \tfrac{1}{k}\,\lvert m_{\xi\eta}\rvert\bigr), \\[2pt]
m_{wd1}^{o} &\ge \tfrac{1}{\sin\varphi}\bigl(-m_\xi  + k'\,\lvert m_{\xi\eta}\rvert\bigr), &
m_{wd2}^{o} &\ge \tfrac{1}{\sin\varphi}\bigl(-m_\eta + \tfrac{1}{k'}\,\lvert m_{\xi\eta}\rvert\bigr).
\end{aligned}
$$

Für \( \varphi = 90^\circ \) (\( \sin\varphi = 1,\ \cos\varphi = 0 \)) gilt
\( m_\xi = m_x,\ m_\eta = m_y,\ m_{\xi\eta} = m_{xy} \), und die Gleichungen gehen
exakt in die orthogonale Form über.

### Statische Höhen und Lagenzuordnung

Jede der vier Lagen hat eine eigene statische Höhe \( d_L \) (Abstand vom
Druckrand zum Lagenschwerpunkt):

$$
\begin{aligned}
d_{L1} &= h - c_u - d_1/2, & d_{L2} &= h - c_u - d_1 - d_2/2, \\
d_{L3} &= h - c_o - d_4 - d_3/2, & d_{L4} &= h - c_o - d_4/2.
\end{aligned}
$$

- \( h \) — Plattendicke [mm]; \( c_u, c_o \) — Betondeckung unten / oben [mm]
- \( d_1 \dots d_4 \) — Stabdurchmesser der Lagen 1–4 [mm]

Welcher Biegewiderstand welcher Lage zugeordnet wird, steuert die Richtung der
4. Lage; die statische Höhe ist dagegen rein positionsbezogen (Lage 1 und 4
aussen, Lage 2 und 3 innen).

### Erforderlicher Biegewiderstand und MRd-Umkehrung

Der plastische Biegewiderstand einer Lage ohne Druckbewehrung beträgt

$$ m_u = a_s\,f_{yd}\left( d_L - \frac{a_s\,f_{yd}}{2\,f_{cd}} \right). $$

Die Bemessung kehrt diese Beziehung um: aus dem geforderten Biegewiderstand
\( m \) folgt die erforderliche Bewehrung als kleinere (physikalische) Wurzel der
quadratischen Gleichung

$$ a_s = \frac{d_L\,f_{cd}}{f_{yd}} - \sqrt{\left(\frac{d_L\,f_{cd}}{f_{yd}}\right)^2 - \frac{2\,m\,f_{cd}}{f_{yd}^{2}}}. $$

- \( a_s \) — erforderliche Bewehrung der Lage [mm²/mm]
- \( f_{yd} \) — Bemessungswert der Stahlfliessgrenze [N/mm²]
- \( f_{cd} \) — Bemessungswert der Betondruckfestigkeit [N/mm²]
- \( d_L \) — statische Höhe der Lage [mm]

Die bezogene Druckzonenhöhe ergibt sich aus dem Spannungsblock zu

$$ \frac{x}{d} = \frac{a_s\,f_{yd}}{0{,}85\,f_{cd}\,d_L}. $$

### Duktilitätsgrenze und Momentenüberschreitung

Plastische Umlagerung ohne Verformungsnachweis ist nur zulässig, solange je Lage

$$ \frac{x}{d} \le 0{,}35\,\frac{435}{f_{yd}} $$

eingehalten ist (Betonstahl B/C, Beton ≤ C50/60). Für \( f_{yd} = 435 \) N/mm²
(B500B) ist die Grenze genau 0,35. Wird sie überschritten, setzt die Anwendung
das Flag `flag_xd_i` der betreffenden Lage.

Das maximal aufnehmbare Moment des Spannungsblock-Querschnitts ohne
Druckbewehrung beträgt \( f_{cd}\,d_L^2/2 \) (erreicht bei \( 0{,}85\,x = d_L \)).
Bei

$$ m > \frac{f_{cd}\,d_L^2}{2} $$

wird das Wurzelargument der MRd-Umkehrung negativ — der Querschnitt ist zu klein.
Die Anwendung setzt dann das Flag `flag_m_exzess` und markiert \( a_s \) und
\( x/d \) der Lage als ungültig (kein Abbruch). Diese Schranke liegt deutlich
über der \( x/d \)-Grenze; eine Momentenüberschreitung ist daher stets auch eine
Duktilitätsverletzung.

## Fallunterscheidungen

Bezugsgrössen sind je Plattenseite \( m_x, m_y, m_{xy} \) (orthogonal) bzw. nach
Transformation \( m_\xi, m_\eta, m_{\xi\eta} \) (schief). Die Tabelle ist für
\( k = 1 \) formuliert; die orthogonale Form entspricht der schiefen mit
\( \sin\varphi = 1 \) und \( \xi \to x,\ \eta \to y \). Fall **U3** (keine
Bewehrung) ist zuerst zu prüfen — er hat Vorrang vor U2a und U2b. Die obere
Seite (O1 / O2a / O2b / O3) verläuft analog mit \( -m_\xi,\, -m_\eta \) und
\( k' \).

| Fall | Bedingung (unten) | Konsequenz |
|---|---|---|
| **U1** — beide Scharen | \( m_\xi + \lvert m_{\xi\eta}\rvert > 0 \) und \( m_\eta + \lvert m_{\xi\eta}\rvert > 0 \) | \( m_{wd1}^{u}, m_{wd2}^{u} \) nach Parameterform; \( k_{u}^{act} = k \) |
| **U2a** — Schar 1 entfällt | \( m_\xi + \lvert m_{\xi\eta}\rvert \le 0 \), nicht U3 | \( m_{wd1}^{u} = 0 \); \( k = -m_\xi/\lvert m_{\xi\eta}\rvert \); \( m_{wd2}^{u} \ge \tfrac{1}{\sin\varphi}\bigl(m_\eta - m_{\xi\eta}^2/m_\xi\bigr) \) |
| **U2b** — Schar 2 entfällt | \( m_\eta + \lvert m_{\xi\eta}\rvert \le 0 \), nicht U3 | \( m_{wd2}^{u} = 0 \); \( k = \lvert m_{\xi\eta}\rvert/(-m_\eta) \); \( m_{wd1}^{u} \ge \tfrac{1}{\sin\varphi}\bigl(m_\xi - m_{\xi\eta}^2/m_\eta\bigr) \) |
| **U3** — keine Bewehrung | invariant \( m_1 \le 0 \) (hinreichend: beide Ausdrücke \( \le 0 \); nach k-Anpassung: verbleibendes Moment \( \le 0 \)) | \( m_{wd1}^{u} = m_{wd2}^{u} = 0 \); \( k_{u}^{act} = 0 \) |

!!! note "Prüfreihenfolge je Plattenseite"
    1. Schiefe Transformation (falls \( \varphi \ne 90^\circ \)), sonst direkt.
    2. Beide rechten Seiten mit gewähltem \( k \) berechnen.
    3. Beide \( \le 0 \) → Fall U3 / O3 (keine Bewehrung, \( k^{act} = 0 \)).
    4. Genau eine Seite \( < 0 \) → Mischfall: \( k \) anpassen, verbleibendes
       Moment neu berechnen; ist es \( \le 0 \) → ebenfalls U3 / O3
       (Schlussprüfung).
    5. MRd-Umkehrung je Lage mit der Lagenzuordnung; \( x/d \) und Flags setzen.

    Im Sonderfall \( m_{\xi\eta} = 0 \) ist das fallbestimmte \( k \) nicht
    definiert; dann wird direkt mit \( m_{wd1} = \max(m_\xi, 0)/\sin\varphi \) und
    \( m_{wd2} = \max(m_\eta, 0)/\sin\varphi \) bemessen.

| Sonderfall je Lage | Bedingung | Konsequenz |
|---|---|---|
| Duktilitätsgrenze | \( x/d > 0{,}35\cdot 435/f_{yd} \) | `flag_xd_i = True`; plastische Umlagerung nicht ohne Verformungsnachweis zulässig |
| Momentenüberschreitung | \( m > f_{cd}\,d_L^2/2 \) | Wurzelargument \( < 0 \): `flag_m_exzess`; \( a_s,\ x/d \) der Lage ungültig |

## Bezug zur Anwendung

- Eingabefelder (Geometrie \( h \), Deckungen \( c_u/c_o \), Stabdurchmesser
  \( d_1\dots d_4 \), Scharwinkel \( \alpha/\varphi \), Material \( f_{cd}/f_{yd} \)):
  [Eingaben (Referenz)](../referenz/eingaben.md).
- Ergebnisgrössen (erforderliche Bewehrung je Lage \( a_{sxu} \dots \),
  Biegewiderstände `m_wd1_u`/`m_wd2_u`/`m_wd1_o`/`m_wd2_o`, `x_d_1`…`x_d_4`,
  `flag_xd_*`, `flag_m_exzess`, `k_u_act`/`k_o_act`):
  [Ausgaben (Referenz)](../referenz/ausgaben.md).
- Modellwahl und Einordnung in den Tragsicherheitsnachweis:
  [Grenzzustände](../anwendung/grenzzustaende.md).

## Quellen

- [Seelhofer (2009)](literatur.md#seelhofer2009) — massgebende Quelle der
  Normalmomenten-Fliessbedingung, Momententransformation, Bemessungsgleichungen
  und Fallunterscheidungen (Kap. 6.4.2).
- [Amsler (2013)](literatur.md#amsler2013) — Biegewiderstände, MRd-Umkehrung,
  statische Höhen und Lagenbemessung.
- [SIA 262 (2025)](literatur.md#sia262) — normative Fliessbedingungen der Platten,
  Spannungsblock und Duktilitätsgrenze \( x/d \).
