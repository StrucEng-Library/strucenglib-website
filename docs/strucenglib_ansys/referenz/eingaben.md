# Eingaben (Referenz)

Diese Seite listet alle Eingabefelder des Bemessungsresultats **StrucEngLib
Bemessung** vollständig auf: die globalen Eigenschaftsfelder sowie die Spalten der
Arbeitstabelle (Worksheet) **Bereiche**. Die Captions sind wortwörtlich aus der
Extension übernommen; sichtbar werden die Felder je nach gewähltem Analysetyp,
Modell und Grenzzustand.

!!! note "Einheiten in der Oberfläche"
    Alle Felder werden in praxisüblichen SI-/Ingenieureinheiten eingegeben
    (Längen in mm, Kräfte/Festigkeiten in N/mm², Winkel in Grad). Die interne
    Umrechnung in das Rechenmodell (N/mm, Nmm/mm, rad) beschreibt die Seite
    [Datenfluss & Einheiten](datenfluss.md).

!!! tip "Bereichsweise Werte"
    Jedes globale Geometrie-, Material- und Bewehrungsfeld kann über die
    Worksheet-Tabelle **Bereiche** je Named Selection überschrieben werden
    (siehe [Bereiche & Material](../anwendung/bereiche.md)).

## Allgemein / Modellwahl

| Feld | Caption (UI) | Typ | Default | Bedeutung / Optionen |
|---|---|---|---|---|
| `Geometry` | Geometrie (Scope) | Scoping | – | Geometrieauswahl (Bodies / Named Selections), auf die das Resultat wirkt. |
| `Analysetyp` | Analysetyp | Auswahl | `Linear-elastisch` | `Linear-elastisch`, `NLFEM CMM-Usermat`. Die nachfolgenden Bemessungsfelder sind nur bei `Linear-elastisch` sichtbar. |
| `Modell` | Fliessbedingung / Modell | Auswahl | `Einfaches Sandwichmodell` | `Einfaches Sandwichmodell`, `Erweitertes Sandwichmodell`, `Normalmomentenfliessbedingung`. |
| `Grenzzustand` | Grenzzustand (global) | Auswahl | `Tragsicherheit (GZ Typ 2)` | `Tragsicherheit (GZ Typ 2)`, `Ermuedung (GZG Typ 4)`. Wird global pro Lauf gewählt (siehe [Grenzzustände](../anwendung/grenzzustaende.md)). |
| `Querkraftverfahren` | Querkraftnachweis | Auswahl | `vereinfacht` | `vereinfacht`. Theorie: [Querkraftnachweis](../theorie/querkraft.md). |

!!! note "Querkraftverfahren ist modell-gebunden"
    Das tatsächlich gerechnete Verfahren hängt vom gewählten **Modell** ab und ist
    nicht frei kombinierbar: Normalmomentenfliessbedingung → `sia262`,
    Sandwichmodell → `vereinfacht`. Die Feldauswahl steuert das Verfahren also nicht
    unabhängig vom Modell (siehe [Querkraftnachweis](../theorie/querkraft.md)).

!!! note "Schreibweise des Grenzzustands"
    Die Option lautet in der Oberfläche wortwörtlich `Ermuedung (GZG Typ 4)`. In
    den übrigen Wiki-Seiten wird sie verkürzt als „Ermüdung / GZ Typ 4“
    geschrieben.

## Geometrie

| Feld | Caption (UI) | Typ | Default | Einheit | Bedeutung |
|---|---|---|---|---|---|
| `h` | Plattendicke h [mm] | Float | `300.0` | mm | Plattendicke. |
| `cu` | Deckung unten cu [mm] | Float | `30.0` | mm | Betondeckung unten (unten). |
| `co` | Deckung oben co [mm] | Float | `30.0` | mm | Betondeckung oben (oben). |
| `d1` | Stabdurchmesser Lage 1 (unten) [mm] | Float | `20.0` | mm | Stabdurchmesser Lage 1 (unten, aussen). |
| `d2` | Stabdurchmesser Lage 2 (unten) [mm] | Float | `20.0` | mm | Stabdurchmesser Lage 2 (unten, innen). |
| `d3` | Stabdurchmesser Lage 3 (oben) [mm] | Float | `20.0` | mm | Stabdurchmesser Lage 3 (oben, innen). |
| `d4` | Stabdurchmesser Lage 4 (oben) [mm] | Float | `20.0` | mm | Stabdurchmesser Lage 4 (oben, aussen). |

!!! note "Stabdurchmesser ist eine Anfangsschätzung — iterativer Bemessungsablauf"
    Die Stabdurchmesser `d1`–`d4` legen über den Bewehrungsschwerpunkt die **statische
    Höhe** (Hebelarm) jeder Lage fest und gehen damit direkt ins Ergebnis ein:

    $$ d_{L1} = h - c_u - \tfrac{d_1}{2}, \quad d_{L2} = h - c_u - d_1 - \tfrac{d_2}{2}
       \quad (\text{Lagen 3/4 oben analog mit } c_o). $$

    Ein **grösserer** Durchmesser rückt den Schwerpunkt nach innen → **kleinere**
    statische Höhe → **mehr** erforderliche Bewehrung. Das gilt für alle Modelle
    (Sandwich einfach/erweitert, Normalmomente).

    Zu Beginn der Analyse ist der Durchmesser daher eine **Schätzung**. Nach dem Lauf
    die gewählte reale Bewehrung (Durchmesser/Abstand) festlegen und prüfen, ob der
    **angenommene** Durchmesser mit dem **gewählten** übereinstimmt. Bei nennenswerter
    Abweichung die Analyse mit den aktualisierten Durchmessern **erneut** durchführen.

## Scharwinkel

| Feld | Caption (UI) | Typ | Default | Einheit | Bedeutung |
|---|---|---|---|---|---|
| `alpha_u` | Scharwinkel alpha unten [Grad] | Float | `0.0` | Grad | Scharwinkel α der 1. Bewehrungslage unten zur lokalen x-Achse. |
| `psi_u` | Scharzwischenwinkel psi unten [Grad] | Float | `90.0` | Grad | Scharzwischenwinkel ψ unten (Winkel zwischen Schar 1 und Schar 2). |
| `alpha_o` | Scharwinkel alpha oben [Grad] | Float | `0.0` | Grad | Scharwinkel α der 1. Bewehrungslage oben. |
| `psi_o` | Scharzwischenwinkel psi oben [Grad] | Float | `90.0` | Grad | Scharzwischenwinkel ψ oben. |

!!! note "Bedeutung von α und ψ"
    `alpha` ist der **Scharwinkel der 1. Lage** (Richtung von Schar 1 gegenüber der
    lokalen x-Achse), `psi` der **Scharzwischenwinkel** (Winkel zwischen Schar 1 und
    Schar 2). Orthogonale Bewehrung entspricht `alpha = 0` und `psi = 90°` (Schar 1
    parallel x, Schar 2 parallel y).

<figure>
<svg viewBox="0 0 470 290" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Scharwinkel alpha ist die Richtung der ersten Bewehrungsschar zur lokalen x-Achse; Scharzwischenwinkel psi ist der Winkel zwischen Schar 1 und Schar 2, die zweite Schar liegt bei alpha plus psi.">
  <defs>
    <marker id="swa0" markerWidth="9" markerHeight="9" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="currentColor"/></marker>
    <marker id="swa1" markerWidth="9" markerHeight="9" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="#3b82f6"/></marker>
    <marker id="swa2" markerWidth="9" markerHeight="9" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="#ef4444"/></marker>
  </defs>
  <line x1="120" y1="235" x2="120" y2="55" stroke="currentColor" stroke-width="1.2" stroke-dasharray="4 4" opacity="0.55"/>
  <text x="107" y="52" fill="currentColor" font-family="system-ui,sans-serif" font-size="14" font-weight="600">y</text>
  <line x1="120" y1="235" x2="320" y2="235" stroke="currentColor" stroke-width="1.6" marker-end="url(#swa0)"/>
  <text x="326" y="240" fill="currentColor" font-family="system-ui,sans-serif" font-size="14" font-weight="600">x</text>
  <line x1="120" y1="235" x2="283" y2="159" stroke="#3b82f6" stroke-width="3.4" marker-end="url(#swa1)"/>
  <text x="289" y="157" fill="#3b82f6" font-family="system-ui,sans-serif" font-size="15" font-weight="600">Schar 1</text>
  <line x1="120" y1="235" x2="136" y2="56" stroke="#ef4444" stroke-width="3.4" marker-end="url(#swa2)"/>
  <text x="96" y="48" fill="#ef4444" font-family="system-ui,sans-serif" font-size="15" font-weight="600">Schar 2</text>
  <path d="M 160 235 A 40 40 0 0 0 156 218" fill="none" stroke="currentColor" stroke-width="1.5"/>
  <text x="166" y="228" fill="currentColor" font-family="system-ui,sans-serif" font-size="17" font-weight="700">α</text>
  <path d="M 182 206 A 68 68 0 0 0 126 167" fill="none" stroke="currentColor" stroke-width="1.5"/>
  <text x="149" y="196" fill="currentColor" font-family="system-ui,sans-serif" font-size="17" font-weight="700">ψ</text>
  <circle cx="120" cy="235" r="3.2" fill="currentColor"/>
</svg>
<figcaption>Scharwinkel α = Richtung der 1. Schar zur x-Achse; Scharzwischenwinkel ψ = Winkel zwischen Schar 1 und Schar 2 (die 2. Schar liegt bei α+ψ). Orthogonal: α=0, ψ=90°.</figcaption>
</figure>

## Beton

| Feld | Caption (UI) | Typ | Default | Einheit | Bedeutung / Optionen |
|---|---|---|---|---|---|
| `BetonNorm` | Beton: Norm | Auswahl | `sia262` | – | `sia262`, `sia269`. |
| `BetonSorte` | Beton: Sorte | Auswahl | `C30/37` | – | `C30/37`. |
| `fcd` | f_cd [N/mm2] (editierbar) | Float | `20.0` | N/mm² | Bemessungswert der Betondruckfestigkeit (editierbar). |
| `fck` | f_ck [N/mm2] (editierbar) | Float | `30.0` | N/mm² | Charakteristische Betondruckfestigkeit (editierbar). |
| `k_c` | k_c (kc_fcd = k_c * f_cd, nur einfaches Modell) | Float | `0.55` | – | Abminderungsbeiwert der effektiven Druckfeldfestigkeit. Nur das einfache Sandwichmodell verwendet `kc_fcd = k_c · f_cd`. |

## Stahl

| Feld | Caption (UI) | Typ | Default | Einheit | Bedeutung / Optionen |
|---|---|---|---|---|---|
| `StahlNorm` | Stahl: Norm | Auswahl | `sia262` | – | `sia262`, `sia269`. |
| `StahlSorte` | Stahl: Sorte | Auswahl | `B500B` | – | `B500B`. |
| `fyd` | f_yd [N/mm2] (editierbar) | Float | `435.0` | N/mm² | Bemessungswert der Stahlfliessgrenze (editierbar). |

## Optionen

| Feld | Caption (UI) | Typ | Default | Bedeutung / Optionen |
|---|---|---|---|---|
| `Mindestbewehrung` | Mindestbewehrung (erw. Modell) | Auswahl | `Nein` | `Nein`, `Ja`. Wirkt nur im erweiterten Sandwichmodell. |
| `AusgabeGroesse` | Ausgabe: Groesse | Auswahl | `a_sxu` | `a_sxu`, `a_syu`, `a_sxo`, `a_syo`, `a_sz`, `status`. Bestimmt die im Konturplot dargestellte Grösse (Tragsicherheit). |
| `AusgabeEinheit` | Ausgabe: Einheit | Auswahl | `cm2_m` | `cm2_m`, `mm2_m`, `mm2_mm` (siehe [Datenfluss & Einheiten](datenfluss.md)). |

## Ermüdung (GZ Typ 4)

Diese Felder sind nur sichtbar, wenn der Grenzzustand `Ermuedung (GZG Typ 4)`
gewählt ist.

| Feld | Caption (UI) | Typ | Default | Einheit | Bedeutung / Optionen |
|---|---|---|---|---|---|
| `ErmuedungTyp` | Ermuedungsmodell (Typ 4) | Auswahl | `Einfaches Sandwichmodell` | – | `Einfaches Sandwichmodell`, `Normalmomentenfliessbedingung`. |
| `ErmuedungModus` | Modus (Typ 4) | Auswahl | `Nachweis` | – | `Nachweis`, `Bemessung`. |
| `Delta_sigma_adm` | zul. Schwingbreite Delta-sigma_s,adm [N/mm2] | Float | `0.0` | N/mm² | Zulässige Spannungsschwingbreite. Nur im Modus `Bemessung` sichtbar. |
| `Lastfall_Ober` | Result-Set Oberlast (Typ 4) | Integer | `1` | – | Result-Set des Oberlastzustands. |
| `Lastfall_Unter` | Result-Set Unterlast (Typ 4) | Integer | `2` | – | Result-Set des Unterlastzustands. |
| `AusgabeGroesseGZG` | Ausgabe (Typ 4) | Auswahl | `delta_sigma_max` | – | `delta_sigma_max`, `delta_sigma_sx`, `delta_sigma_sy`, `a_sx_erf`, `a_sy_erf`. |

## Bereichs-Tabelle (Worksheet *Bereiche*)

Worksheet **Bereiche (Material/Geometrie/Bewehrung je Named Selection)**, eine
Zeile je Region. Die Werte überschreiben die entsprechenden globalen Felder für
alle Elemente der zugeordneten Named Selection (siehe
[Bereiche & Material](../anwendung/bereiche.md)).

| Spalte | Caption (UI) | Typ | Default | Einheit | Bedeutung |
|---|---|---|---|---|---|
| `ns_bereich` | Named Selection | Auswahl | – | – | Named Selection, für die die Zeile gilt. |
| `t_beton_sorte` | Betonsorte | Auswahl | `C30/37` | – | Betonsorte der Region. |
| `t_stahl_sorte` | Stahlsorte | Auswahl | `B500B` | – | Stahlsorte der Region. |
| `t_fcd` | f_cd [N/mm2] | Float | `20.0` | N/mm² | Bemessungswert Betondruckfestigkeit. |
| `t_fck` | f_ck [N/mm2] | Float | `30.0` | N/mm² | Charakteristische Betondruckfestigkeit. |
| `t_fyd` | f_yd [N/mm2] | Float | `435.0` | N/mm² | Bemessungswert Stahlfliessgrenze. |
| `t_h` | h [mm] | Float | `300.0` | mm | Plattendicke. |
| `t_cu` | cu [mm] | Float | `30.0` | mm | Deckung unten. |
| `t_co` | co [mm] | Float | `30.0` | mm | Deckung oben. |
| `t_d1` | d1 [mm] | Float | `20.0` | mm | Stabdurchmesser Lage 1. |
| `t_d2` | d2 [mm] | Float | `20.0` | mm | Stabdurchmesser Lage 2. |
| `t_d3` | d3 [mm] | Float | `20.0` | mm | Stabdurchmesser Lage 3. |
| `t_d4` | d4 [mm] | Float | `20.0` | mm | Stabdurchmesser Lage 4. |
| `t_alpha_u` | alpha unten [Grad] | Float | `0.0` | Grad | Scharwinkel α unten. |
| `t_psi_u` | psi unten [Grad] | Float | `90.0` | Grad | Scharzwischenwinkel ψ unten. |
| `t_alpha_o` | alpha oben [Grad] | Float | `0.0` | Grad | Scharwinkel α oben. |
| `t_psi_o` | psi oben [Grad] | Float | `90.0` | Grad | Scharzwischenwinkel ψ oben. |
| `t_k_c` | k_c | Float | `0.55` | – | Abminderungsbeiwert (einfaches Modell). |
| `t_as_x` | a_sx Ist [mm2/mm] (Typ 4) | Float | `0.0` | mm²/mm | Ist-Bewehrung in x-Richtung. Nur für den Ermüdungsnachweis (GZ Typ 4). |
| `t_as_y` | a_sy Ist [mm2/mm] (Typ 4) | Float | `0.0` | mm²/mm | Ist-Bewehrung in y-Richtung. Nur für den Ermüdungsnachweis (GZ Typ 4). |

!!! note "Tabellenwerte haben Vorrang"
    Die Spaltenwerte der Bereiche-Tabelle überschreiben die globalen
    Eigenschaftsfelder pro Region. Bleibt die Tabelle leer, wird mit der globalen
    Einzelkonfiguration bemessen. Die Zuordnungs- und Prioritätsregeln stehen auf
    der Seite [Bereiche & Material](../anwendung/bereiche.md).

## Weiter

- [Ausgaben (Referenz)](ausgaben.md)
- [Datenfluss & Einheiten](datenfluss.md)
- [Bereiche & Material je Named Selection](../anwendung/bereiche.md)
