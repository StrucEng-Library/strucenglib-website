# Ermüdungsnachweis (GZ Typ 4)

## Zweck & Grenzzustand

Der Ermüdungsnachweis (**GZ Typ 4**) prüft die Bewehrung auf
**Spannungsschwingbreiten** unter wiederholter Belastung. Die maßgebende Grösse
ist die Schwingbreite der Stahlspannung

$$ \Delta\sigma_s = \sigma_s(\text{Oberlast}) - \sigma_s(\text{Unterlast}) \qquad [\text{N/mm}^2], $$

die anschliessend mit den Grenzwerten der Norm verglichen wird. Der Nachweis ist
Teil des **elastischen Pfads** und baut unmittelbar auf den
[elastischen Spannungen im Zustand II](elastische_spannungen.md) auf: Die
Stahlspannungen \( \sigma_s \) werden für die zwei Lastzustände (Ober- und
Unterlast) berechnet und voneinander abgezogen.

Die Bibliothek liefert die Schwingbreite \( \Delta\sigma_s \) (bzw. die
erforderliche Bewehrung im Bemessungsmodus); der **Grenzwertvergleich** nach
[SIA 262 (2025)](literatur.md#sia262) erfolgt nachgelagert in der Anwendung (siehe
[Grenzzustände](../anwendung/grenzzustaende.md)).

## Annahmen & Gültigkeitsbereich

- Gilt der **gerissene Zustand II** (Betonzug vernachlässigt, linear-elastisch);
  es gelten alle Annahmen der [elastischen Spannungen](elastische_spannungen.md).
- Der Nachweis ist **nur im gerissenen Zustand sinnvoll**: Liegt ein Lastniveau
  unterhalb des Rissmoments (ungerissen, Zustand I), ist der Zustand-II-Ansatz
  unzulässig (siehe [Rissmoment](#rissmoment-zustand-i-grenze)).
- **Default:** zwei getrennte, zustandsgerechte Spannungsanalysen (Oberlast,
  Unterlast), die anschliessend subtrahiert werden. Die beiden Zustände liegen
  typisch als zwei Result-Sets (Lastschritte) einer Static-Structural-Analyse vor.
- Je Modell wird das Schnittgrössenpaar konsistent verarbeitet:
  **Normalmomente** über die elastische Momententransformation in
  Bewehrungsrichtung, **Sandwichdeckel** über die Deckelspannungen (elastische
  CMM).
- Es wird die **reale elastische Beanspruchung** verwendet. Der Biegewiderstand
  aus der plastischen Bemessung ist für Ermüdung nicht anwendbar (Widerstand, keine
  Beanspruchung).
- Reine Biegung (\( N = 0 \)) für den Normalmomenten-Pfad; Kriechen/Schwinden
  (zeitabhängiges \( \alpha_e \)) werden nicht betrachtet und sind für die reine
  Schwingbreite i. d. R. vernachlässigbar.

## Gleichungen

### Normalmomente — \( \Delta\sigma_s \) je Bewehrungsrichtung

Je Lastzustand \( z \in \{\text{Oberlast}, \text{Unterlast}\} \) und
Bewehrungsrichtung \( \alpha \) wird das Plattenmoment elastisch transformiert und
die Stahlspannung im Zustand II berechnet:

$$
\begin{aligned}
m_{\alpha,z} &= m_{x,z}\cos^2\alpha + m_{y,z}\sin^2\alpha + 2\,m_{xy,z}\sin\alpha\cos\alpha, \\
\sigma_{s,z} &= \sigma_s\bigl(b = 1,\ d,\ a_s,\ m_{\alpha,z},\ \alpha_e\bigr) \quad (\text{Zustand II, reine Biegung}), \\
\Delta\sigma_s &= \sigma_{s,\text{Ober}} - \sigma_{s,\text{Unter}}.
\end{aligned}
$$

- \( m_{x,z}, m_{y,z}, m_{xy,z} \) — Schnittgrössen des Zustands \( z \) [Nmm/mm]
- \( a_s \) — Ist-Bewehrung je Laufmeter [mm²/mm]; \( d \) — statische Höhe [mm]
- \( \alpha_e \) — Modularverhältnis [-]; \( \alpha \) — Bewehrungswinkel [rad]

### Sandwichmodell — \( \Delta\sigma_s \) je Deckel

Die elastische CMM arbeitet in Deckel-Membranspannungen und Bewehrungsgraden.
Diese folgen aus der **geometrischen** (lastunabhängigen) Deckeldicke des einfachen
Sandwichmodells, \( t = 2\,d' \), und dem Hebelarm
\( d_v = h - d'_{inf} - d'_{sup} \). Je Lastzustand \( z \) werden die Deckelkräfte
aus der Statik gebildet (vgl. [Einfaches Sandwichmodell](sandwich_einfach.md)) und
in Membranspannungen umgerechnet:

$$
\sigma_x = \frac{n^{deck}_x}{t},\quad
\sigma_y = \frac{n^{deck}_y}{t},\quad
\tau_{xy} = \frac{n^{deck}_{xy}}{t};
\qquad
\rho_x = \frac{a_{sx}}{t},\quad
\rho_y = \frac{a_{sy}}{t}.
$$

Daraus liefert die [elastische CMM](elastische_spannungen.md) je Zustand die
Stahlspannungen \( \sigma_{sx,z},\ \sigma_{sy,z} \), und die Schwingbreite folgt
richtungsweise:

$$
\Delta\sigma_{sx} = \sigma_{sx,\text{Ober}} - \sigma_{sx,\text{Unter}},
\qquad
\Delta\sigma_{sy} = \sigma_{sy,\text{Ober}} - \sigma_{sy,\text{Unter}}
$$

(unterer und oberer Deckel jeweils analog).

!!! note "Geometrische Deckeldicke"
    Die Deckeldicke \( t = 2\,d' \) ist die geometrische Deckeldicke des
    **einfachen** Sandwichmodells; sie geht über \( \rho = a_s/t \) in die
    CMM-Steifigkeit ein (\( \sigma_{sx} \) ist nicht trivial \( t \)-invariant).
    Das erweiterte Sandwichmodell (iterierte Druckzonen-Deckeldicke) ist hier nicht
    Gegenstand.

### Rissmoment / Zustand-I-Grenze {#rissmoment-zustand-i-grenze}

Der Nachweis setzt den gerissenen Zustand II voraus. Unterschreitet ein
Lastniveau das Rissmoment (ungerissen), wird ein **Warn-Flag** gesetzt — nicht
sperrend, die Zustandszuordnung verbleibt beim Anwender.

**Normalmomente** (Bruttoquerschnitt, konservativ ohne Bewehrungsanteil):

$$
W = \frac{b\,h^2}{6},
\qquad
M_{cr} = f_{ctm}\,W,
\qquad
f_{ctm} = 0{,}3\,f_{ck}^{2/3};
$$

Warnung *ungerissen*, falls \( \lvert m_{\alpha,z}\rvert < M_{cr} \).

**Sandwichdeckel** (grösste Hauptzugspannung am Deckel):

$$
\sigma_1 = \frac{\sigma_x + \sigma_y}{2} + \sqrt{\left(\frac{\sigma_x - \sigma_y}{2}\right)^2 + \tau_{xy}^2};
$$

Warnung *ungerissen*, falls \( \sigma_1 < f_{ctm} \) (Deckel reisst nicht).

### Bemessungsmodus — erforderliche \( a_s \)

Im **Bemessungsmodus** wird die inverse Aufgabe gelöst: gesucht ist die
erforderliche Bewehrung, sodass eine vorgegebene zulässige Schwingbreite
\( \Delta\sigma_{s,adm} \) gerade eingehalten wird.

**Normalmomente — 1D.** \( \lvert\Delta\sigma_s\rvert \) ist **streng monoton
fallend** in \( a_s \) (mehr Bewehrung → grössere Druckzonenhöhe → grösseres
\( I_{II} \) → kleinere Stahlspannung). Die Lösung ist daher eindeutig und wird
über **Bisektion** bestimmt:

$$ \text{Finde } a_s \text{ mit } \lvert\Delta\sigma_s(a_s)\rvert = \Delta\sigma_{s,adm}. $$

**Sandwichmodell — 2D.** \( \Delta\sigma_{sx} \) fällt monoton mit \( \rho_x \),
\( \Delta\sigma_{sy} \) mit \( \rho_y \); die Kreuzkopplung ist **günstig** (mehr
Bewehrung in einer Richtung senkt auch die andere Schwingbreite). Gelöst wird als
**2D-Fixpunkt** mit abwechselnder 1D-Bisektion, beide Richtungen auf das Limit:

$$
\text{Finde } (\rho_x, \rho_y) \text{ mit } \Delta\sigma_{sx} = \Delta\sigma_{sy} = \Delta\sigma_{s,adm},
\qquad
a_{sx} = \rho_x\,t,\quad a_{sy} = \rho_y\,t.
$$

Ist die Vorgabe innerhalb der zulässigen Bewehrungsgrenzen nicht erreichbar, wird
der Fall als Fehler ausgewiesen. Mindest- und konstruktive Bewehrungsgrenzen sind
nicht eingebaut und gesondert zu prüfen.

## Varianten

| Aspekt | Default / Standard | Option / Variante |
|---|---|---|
| Lastzustände | zwei getrennte Analysen (Ober-/Unterlast), subtrahieren | dedizierter Delta-Lastfall (Differenz-Schnittgrössen) — nur unter Bedingungen exakt |
| Modell Normalmomente | reine Biegung Zustand II je Bewehrungsrichtung | — |
| Modell Sandwich | Deckelspannungen je Deckel (elastische CMM) | — |
| Modus | Nachweis: \( \Delta\sigma_s \) aus gegebener \( a_s \) | Bemessung: \( a_s \) aus zulässiger \( \Delta\sigma_{s,adm} \) |

### Dedizierter Delta-Lastfall (Option)

Optional lässt sich \( \Delta\sigma_s \) direkt aus den **Differenz-Schnittgrössen**
(ein einzelner Delta-Lastfall) berechnen. Da die Stahlspannung im gerissenen
Zustand i. A. **nichtlinear** in der Last ist, ist dies nur unter engen
Bedingungen exakt:

| Fall | Delta-Lastfall direkt zulässig? |
|---|---|
| Reine Biegung Zustand II | **exakt** (Druckzonenhöhe \( x \) ist momentenunabhängig) |
| Biegung + Normalkraft | nur **proportional** (\( M/N \) konstant → \( e_d \) konstant) |
| Sandwichdeckel (CMM) | nur **proportional** (\( \sigma_x : \sigma_y : \tau_{xy} \) konstant → \( \theta_r \) konstant); Schub-Reversal kritisch |
| Unterlast ungerissen (Zustand I) | **nie** zulässig (nichtlinearer Rissübergang) |

Die Option rechnet stets, gibt aber ein **Warn-Flag** aus, wenn die Voraussetzung
nicht nachweisbar erfüllt ist. Geprüft wird die Proportionalität der beiden
Lastzustände (\( e_{d,\text{Ober}} \approx e_{d,\text{Unter}} \) bzw.
\( (\sigma_x : \sigma_y : \tau_{xy})_{\text{Ober}} \approx (\dots)_{\text{Unter}} \)).
Der sichere Default bleibt der Zwei-Analysen-Pfad.

## Bezug zur Anwendung

- Eingabefelder (Result-Set Oberlast / Unterlast, Ist-Bewehrung \( a_{sx}/a_{sy} \),
  zulässige Schwingbreite \( \Delta\sigma_{s,adm} \), Material):
  [Eingaben (Referenz)](../referenz/eingaben.md).
- Ergebnisgrössen (\( \Delta\sigma_s \), `delta_sigma_max`, `delta_sigma_sx`,
  `delta_sigma_sy`, erforderliche Bewehrung `a_sx_erf`/`a_sy_erf`,
  Rissmoment-Flags): [Ausgaben (Referenz)](../referenz/ausgaben.md).
- Nachweis- vs. Bemessungsmodus und Einordnung in den Ermüdungspfad:
  [Grenzzustände](../anwendung/grenzzustaende.md).
- Grundlage der Spannungsrechnung:
  [Elastische Spannungen (Zustand II)](elastische_spannungen.md).

## Quellen

- [SIA 262 (2025)](literatur.md#sia262) — Ermüdungsnachweis und Grenzwerte der
  Spannungsschwingbreite (Ziff. 4.5.6); Betonzugfestigkeit \( f_{ctm} \) für das
  Rissmoment.
- [Seelhofer (2009)](literatur.md#seelhofer2009) — elastische Spannungsrechnung im
  Zustand II (Plattenquerschnitt und Scheibe), Grundlage der Schwingbreite.
