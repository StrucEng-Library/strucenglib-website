# Querkraftnachweis

## Zweck & Grenzzustand

Der Querkraftnachweis prüft im **Grenzzustand der Tragsicherheit (GZ Typ 2)**, ob
der Kern eines Flächentragwerks die Hauptquerkraft ohne Querkraftbewehrung
aufnehmen kann, und bemisst andernfalls die erforderliche Schubbewehrung. Er
gehört zum erweiterten Sandwichmodell: Reisst der Kern, bildet sich ein geneigtes
Betondruckfeld unter dem Winkel \( \theta_v \), das vertikale Querkraftbewehrung
und Zusatz-Membrankräfte in den Deckeln erfordert. Die Anwendung führt den
Nachweis über eine **Verfahrens-Registry** aus, in der das gewünschte Verfahren
ausgewählt wird; alle Verfahren liefern dieselbe Ergebnis-Signatur. Zusätzlich
zur reinen Ausnutzung der schubbewehrungsfreien Grenze (\( \eta_v \)) wird stets
der Nachweis des geneigten Kern-Druckfelds (\( \eta_{kern} \)) geführt.

## Annahmen & Gültigkeitsbereich

- Querkraftbetrachtung nach dem Vorschlag von Marti anhand einer
  Querschnittsbetrachtung des Kerns; einachsiges Druckfeld konstanter Neigung
  \( \theta_v \).
- Beide implementierten Verfahren (`vereinfacht`, `sia262`) gehen vom selben
  Eingabesatz aus: Querkräfte \( v_x, v_y \), Geometrie und Material; intern wird
  die Hauptquerkraft \( v_0 = \sqrt{v_x^2 + v_y^2} \) gebildet.
- Die Druckfeldneigung muss im offenen Intervall \( 0 < \theta_v < \pi/2 \)
  liegen (sonst Eingabefehler). Die Norm empfiehlt für das Druckfeld den Bereich
  25–45°.
- Mechanisches Versagen setzt Flags (`flag_kernbruch`), bricht aber nicht ab;
  unsinnige oder unvollständige Eingaben werfen einen Fehler.
- Es gilt das ebene Stahlbeton-Flächentragwerk konstanter Dicke; kleine
  Verformungen; monotone, (quasi-)statische Belastung; ausreichende
  Mindestbewehrung.
- Der Nachweis des geneigten Kern-Druckfelds (\( \eta_{kern} \)) wird stets als
  Kontrollgrösse berechnet — auch wenn der Kern als ungerissen eingestuft wird;
  in diesem Fall ist er nur informativ.

!!! note "Verfügbarkeit der Verfahren in der Oberfläche"
    In der ANSYS-Oberfläche steht im Feld **Querkraftnachweis**
    (`Querkraftverfahren`) derzeit ausschliesslich das Verfahren **`vereinfacht`**
    zur Auswahl. Das SIA-262-basierte Verfahren (`sia262`) ist in der Bibliothek
    bereits implementiert und liefert dieselbe Ergebnis-Signatur; es ist als
    künftig wählbare Option vorgesehen, kann aber aktuell **nicht** über die
    Oberfläche ausgewählt werden. Die folgende Theorie beschreibt beide Verfahren.

!!! note "Notation"
    \(x, y\) liegen in der Plattenmittelebene; **u** = unten, **o** = oben.
    Einheiten: \(v\) [N/mm], \(f, \tau\) [N/mm²], \(a_{sz}\) [mm²/m²],
    \( \rho_z \) [–], Längen [mm], Winkel [rad]. \( \theta_v \) ist die Neigung
    des Kern-Druckfelds. Die durchgängige Konvention legt die
    [Theorie-Übersicht](uebersicht.md) fest. Alle Symbole:
    [Bezeichnungen](../referenz/bezeichnungen.md).

## Gleichungen

### Hauptquerkraft und nominelle Schubspannung

$$ v_0 = \sqrt{v_x^2 + v_y^2}, \qquad \tau_0 = \frac{v_0}{d_v} $$

- \( v_0 \) — Hauptquerkraft [N/mm]; \( v_x, v_y \) — Querkräfte [N/mm]
- \( \tau_0 \) — nominelle Schubspannung im Kern [N/mm²]
- \( d_v \) — wirksamer Hebelarm bzw. statische Höhe [mm]

### Verfahren `vereinfacht`

Der Kern bleibt ungerissen (keine Schubbewehrung), solange \( \tau_0 \) unter der
Grenze bleibt **und** die Plattendicke unter 400 mm liegt. Die Anwendung verwendet
als Grenzwert standardmässig

$$ \tau \le \frac{\sqrt{f_{ck}}}{6}\ \,[\text{N/mm}^2] \qquad\text{und}\qquad h < 400\ \text{mm}. $$

Erreicht \( \tau_0 \) die Grenze oder gilt \( h \ge 400 \) mm (und ist
\( v_0 \ne 0 \)), reisst der Kern und es ist Schubbewehrung erforderlich:

$$ \rho_z = \frac{v_0}{f_{yd}\,d_v\,\cot\theta_v}, \qquad a_{sz} = \rho_z \cdot 10^6. $$

- \( f_{ck} \) — charakteristische Betondruckfestigkeit [N/mm²]
- \( \rho_z \) — geometrischer Schubbewehrungsgehalt [–]
- \( a_{sz} \) — vertikale Schubbewehrung je m² Grundrissfläche [mm²/m²]
- \( f_{yd} \) — Bemessungswert der Stahlfliessgrenze [N/mm²]

Die Ausnutzung der schubbewehrungsfreien Grenze wird mit dem Bemessungswert
\( \tau_{cd} = 0{,}3\,\sqrt{f_{ck}}/\gamma_c \) (mit \( \gamma_c = 1{,}5 \))
gemessen:

$$ \eta_v = \frac{\tau_0}{\tau_{cd}}. $$

!!! note "Grenzwert vs. Ausnutzung"
    Die Grenze für den Verzicht auf Schubbewehrung beträgt \( \sqrt{f_{ck}}/6
    \approx 0{,}167\,\sqrt{f_{ck}} \). Der Ausnutzungsgrad \( \eta_v \) bezieht
    sich dagegen auf \( \tau_{cd} \). \( \eta_v \) allein ist als
    Versagensindikator nicht ausreichend, weil er das geneigte Druckfeld nicht
    erfasst — dafür dient \( \eta_{kern} \) (siehe unten).

### Verfahren `sia262`

Dieses Verfahren nach SIA 262 (2025) bestimmt den Querkraftwiderstand ohne
Querkraftbewehrung über den Dehnungsbeiwert \( k_d \):

$$
\begin{aligned}
v_{Rd} &= k_d\,\tau_{cd}\,d, &
k_d &= \frac{1}{1 + \varepsilon_v\,d\,k_g}, \\[2pt]
\varepsilon_v &= \frac{1{,}5\,f_{yd}}{E_s}, &
k_g &= \frac{48}{16 + D_{max}\,\min\!\bigl(1;\,(60/f_{ck})^2\bigr)} \ge 1{,}2.
\end{aligned}
$$

mit \( E_s = 200\,000 \) N/mm², \( D_{max} \) = Grösstkorn (Default 32 mm) und
der statischen Höhe \( d = \min(h - d'_{u},\ h - d'_{o}) \).

- \( v_{Rd} \) — Querkraftwiderstand ohne Schubbewehrung [N/mm]
- \( k_d \) — Dehnungsbeiwert [–]; \( \varepsilon_v \) — Bezugsdehnung [–]
- \( k_g \) — Grösstkornbeiwert [–] (untere Schranke 1,2)
- \( d'_{u}, d'_{o} \) — Randabstand der Bewehrungsschwerpunkte [mm]

Übersteigt die Hauptquerkraft den Widerstand (\( v_0 > v_{Rd} \)), wird mit dem
Hebelarm \( z = 0{,}9\,d \) Schubbewehrung bemessen:

$$ \rho_z = \frac{v_0}{z\,f_{yd}\,\cot\theta_v}, \qquad a_{sz} = \rho_z \cdot 10^6, \qquad \eta_v = \frac{v_0}{v_{Rd}}. $$

### Nachweis des geneigten Kern-Druckfelds

Unabhängig vom gewählten Verfahren wird der Bruch des geneigten Druckfelds im
Kern geprüft (Analogie zum Trägersteg, SIA 262 Ziffer 4.3.3.4.6). Der
Querkraftwiderstand des Druckfelds je mm Breite beträgt

$$ v_{Rd,c} = z\,k_{c,kern}\,f_{cd}\,\sin\theta_v\,\cos\theta_v, \qquad \eta_{kern} = \frac{v_0}{v_{Rd,c}}. $$

- \( z \) — Hebelarm des Druckfelds [mm] (\( = d_v \) bzw. \( 0{,}9\,d \))
- \( k_{c,kern} \) — Abminderungsbeiwert des Kern-Druckfelds [–] (Default 0,55)
- \( f_{cd} \) — Bemessungswert der Betondruckfestigkeit [N/mm²]

Ist \( \eta_{kern} > 1 \), wird das Flag `flag_kernbruch` gesetzt: Das Druckfeld
ist überlastet, eine reine Erhöhung der Schubbewehrung genügt nicht.

## Fallunterscheidungen

| Verfahren | Schubbewehrung erforderlich, wenn | Hebelarm | \( \eta_v \) |
|---|---|---|---|
| `vereinfacht` | \( \tau_0 \ge \sqrt{f_{ck}}/6 \) **oder** \( h \ge 400 \) mm (und \( v_0 \ne 0 \)) | \( d_v \) | \( \tau_0/\tau_{cd} \) |
| `sia262` | \( v_0 > v_{Rd} \) (strikt) | \( z = 0{,}9\,d \) | \( v_0/v_{Rd} \) |

| Ergebnis je Verfahren | Bedingung | Konsequenz |
|---|---|---|
| Kern ungerissen | Grenze nicht erreicht | \( \rho_z = 0 \), keine Schubbewehrung; \( \eta_{kern} \) informativ |
| Kern gerissen | Grenze erreicht/überschritten | \( \rho_z, a_{sz} \) bemessen; `shearcrack = True` |
| Druckfeldbruch | \( \eta_{kern} > 1 \) | `flag_kernbruch = True`; Druckfeld überlastet |

!!! note "Unterschiedliche Grenzbehandlung"
    `vereinfacht` löst Schubbewehrung bereits am Erreichen der Grenze aus
    (\( \tau_0 \ge \) Grenze, inklusiv); `sia262` erst bei echter
    Überschreitung des Widerstands (\( v_0 > v_{Rd} \), strikt). Beide Verfahren
    dividieren \( \rho_z \) durch \( \cot\theta_v \) — deshalb ist
    \( \theta_v = 90^\circ \) (Division durch null) ausgeschlossen; gültig ist
    \( 0 < \theta_v < \pi/2 \).

## Bezug zur Anwendung

- Eingabefelder (Querkraftverfahren, Geometrie \( h \), Material \( f_{ck}/f_{cd}/f_{yd} \),
  Druckfeldneigung \( \theta_v \)): [Eingaben (Referenz)](../referenz/eingaben.md).
- Ergebnisgrössen (`a_sz`, `rho_z`, `eta_v`, `eta_kern`, `flag_kernbruch`,
  `eta_total`): [Ausgaben (Referenz)](../referenz/ausgaben.md).
- Modellwahl (erweitertes Sandwichmodell) und Einordnung in den
  Tragsicherheitsnachweis: [Grenzzustände](../anwendung/grenzzustaende.md).

## Quellen

- [SIA 262 (2025)](literatur.md#sia262) — massgebende Quelle des
  Querkraftwiderstands (\( v_{Rd},\, k_d,\, k_g,\, \varepsilon_v \)), der
  Schubbewehrung und des geneigten Druckfeldnachweises im Kern.
- [SIA 269/2 (2025)](literatur.md#sia269-2) — Querkraftnachweis bestehender
  Tragwerke (Erhaltung, Betonbau) als ergänzende Grundlage.
