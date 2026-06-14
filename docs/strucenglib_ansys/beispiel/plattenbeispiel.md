# Beispiel: Plattenbemessung

Diese Seite führt ein vollständiges Bemessungsbeispiel einer Stahlbetonplatte
durch — vom FE-Modell über die drei Nachweise bis zur Ergebnisdiskussion. Sie
ist als **Vorlage** angelegt: der durchgängige Aufbau ist vorhanden, die
konkreten Werte und Screenshots des realen Modells trägt der Nutzer nach
(siehe [Bereitstellungs-Checkliste](#bereitstellungs-checkliste)). Bis dahin sind
alle modell- und projektabhängigen Stellen mit Platzhaltern markiert.

Der Ablauf folgt dem [Arbeitsablauf](../anwendung/ablauf.md); die fachlichen
Grundlagen verlinken auf die jeweiligen Theorie- und Referenzseiten.

## 1. Aufgabenstellung

Beschrieben wird eine einfeldrige bzw. mehrfeldrige Stahlbetonplatte unter einer
Flächenlast. Geometrie, Auflager, Belastung und Material legen den Bemessungsfall
fest.

!!! note "Vom Nutzer bereitzustellen"
    Folgende Angaben des realen Beispielmodells sind hier einzutragen:

    - **Geometrie** — Spannweite(n) und Plattendicke *h* [mm].
    - **Auflager** — Lagerungsart und -anordnung (z. B. zweiseitig gelenkig,
      umlaufend gelagert, Stütze).
    - **Belastung** — Eigengewicht, Auflasten und Nutzlast; Bemessungslasten für
      die Tragsicherheit, Gebrauchslasten für den GZG, Ober-/Unterlast für die
      Ermüdung.
    - **Beton** — Betonsorte (z. B. C30/37) bzw. *f_ck*, *f_cd*.
    - **Stahl** — Stahlsorte (z. B. B500B) bzw. *f_sd*; Stabdurchmesser und
      Deckung *c_u* / *c_o*.

Beispielhafte Tabellenstruktur (Platzhalterwerte ersetzen):

| Grösse | Symbol | Wert | Einheit |
|---|---|---|---|
| Spannweite | *l* | … | m |
| Plattendicke | *h* | … | mm |
| Auflager | – | … | – |
| Bemessungslast (GZ Typ 2) | *q_d* | … | kN/m² |
| Gebrauchslast (GZG) | *q_k* | … | kN/m² |
| Betonsorte | – | … (z. B. C30/37) | – |
| Stahlsorte | – | … (z. B. B500B) | – |
| Deckung unten / oben | *c_u* / *c_o* | … / … | mm |
| Stabdurchmesser | *d_s* | … | mm |

## 2. Modellaufbau & Ablauf

Die Schritte spiegeln den [Arbeitsablauf](../anwendung/ablauf.md) wider. Pro
Schritt ist ein Screenshot des realen Modells vorgesehen.

### 2.1 FE-Modell mit Schalenelementen aufbauen

Static-Structural-Analyse mit **Schalenelementen** (z. B. SHELL181) erstellen. In
den **Analysis Settings → Output Controls** die Ausgabe
**General Miscellaneous = Yes** aktivieren, damit der Solver die Schnittgrössen als
SMISC schreibt (Vorbedingungen: [Voraussetzungen](../installation/voraussetzungen.md)).

!!! note "Screenshot folgt"
    FE-Modell der Platte (Schalenelemente, Netz, Lasten und Auflager).

### 2.2 Geometrie über Named Selections gliedern

Die zu bemessenden Bereiche als **Named Selections** anlegen. Sie dienen als
Scope der Bemessung und tragen die bereichsweisen Material-/Geometriewerte
(siehe [Bereiche & Material](../anwendung/bereiche.md)).

!!! note "Screenshot folgt"
    Named Selections der Platte (Bemessungsbereiche).

### 2.3 Berechnung lösen

Modell lösen. Nach erfolgreichem Solve liegen die Schnittgrössen `nx`, `ny`,
`nxy`, `mx`, `my`, `mxy`, `vx`, `vy` als SMISC-Grössen vor (siehe
[Datenfluss & Einheiten](../referenz/datenfluss.md)).

!!! note "Screenshot folgt"
    Gelöstes Modell mit verfügbaren Schnittgrössen.

### 2.4 Bemessung einfügen und Geometrie scopen

In der Symbolleiste **StrucEngLib → Bemessung einfügen** wählen; im erzeugten
Resultat-Objekt die Geometrie über das Scope-Feld (Named Selections) verknüpfen.

!!! note "Screenshot folgt"
    StrucEngLib-Reiter mit dem Bemessungsresultat und gescopter Geometrie.

### 2.5 Eingaben festlegen

**Analysetyp**, **Modell / Fliessbedingung** und **Grenzzustand** wählen sowie
die Material-, Geometrie- und Bewehrungswerte global oder je Named Selection
über die Worksheet-Tabelle **Bereiche** setzen. Vollständige Feldliste:
[Eingaben-Referenz](../referenz/eingaben.md).

!!! note "Screenshot folgt"
    Worksheet-Tabelle *Bereiche* mit den Eingabewerten.

### 2.6 Auswerten und exportieren

Resultat auswerten (Evaluate) — das Ergebnis erscheint als elementweise Kontur im
Viewport. Über **Resultat-Export (Plots)** werden Schnittgrössen und
Elementkoordinaten für das externe Postprocessing ausgegeben (siehe
[Resultate, Plots & Export](../anwendung/resultate.md)).

!!! note "Screenshot folgt"
    Elementweise Bemessungs-Kontur im Mechanical-Viewport.

## 3. Drei Nachweise

Die drei Nachweise werden **getrennt** geführt: ein **plastischer** Pfad
(Tragsicherheit) und ein **elastischer** Pfad (Gebrauchstauglichkeit und
Ermüdung). Welcher Grenzzustand welchen Pfad auslöst, beschreibt die Seite
[Grenzzustände](../anwendung/grenzzustaende.md).

!!! warning "Pfade nicht vermischen"
    Tragsicherheit (plastisch) und die elastischen Nachweise (GZG / Ermüdung)
    beruhen auf unterschiedlichen Materialannahmen und werden **nie im selben
    Lauf** ausgewertet. Für jeden Nachweis ein eigenes Bemessungsresultat anlegen
    oder den Grenzzustand zwischen den Auswertungen umschalten.

### 3.1 GZ Typ 2 — Tragsicherheit (plastische Bemessung)

**Auswahl.** Grenzzustand **Tragsicherheit (GZ Typ 2)**; Modell nach gewünschtem
Detaillierungsgrad: einfaches Sandwichmodell (Regelfall), erweitertes
Sandwichmodell oder Normalmomentenfliessbedingung (siehe
[Grenzzustände](../anwendung/grenzzustaende.md), Theorie:
[Einfaches Sandwichmodell](../theorie/sandwich_einfach.md),
[Erweitertes Sandwichmodell](../theorie/sandwich_erweitert.md),
[Normalmomentenfliessbedingung](../theorie/normalmomente.md)). Ergebnis ist die
**erforderliche Bewehrung**.

Eingabe-Zusammenfassung (Platzhalterwerte ersetzen):

| Eingabe | Feld | Wert |
|---|---|---|
| Grenzzustand | `Grenzzustand` | Tragsicherheit (GZ Typ 2) |
| Modell | `Modell` | … (z. B. Einfaches Sandwichmodell) |
| Plattendicke | `h` | … mm |
| Beton | `BetonSorte` / `fcd` | … / … N/mm² |
| Stahl | `StahlSorte` / `fsd` | … / … N/mm² |
| Ausgabegrösse | `AusgabeGroesse` | … (z. B. `a_sx_inf`) |
| Ausgabeeinheit | `AusgabeEinheit` | … (z. B. `mm2_m`) |

!!! note "Screenshot folgt"
    Resultat-Kontur der erforderlichen Bewehrung (GZ Typ 2).

!!! note "Vom Nutzer bereitzustellen"
    Interpretation: massgebende Bewehrung *a_s* [mm²/mm], Ort des Maximums,
    gesetzte Flags (z. B. Betondruck, Querkraft- bzw. Dickengrenze) und ggf.
    Modellwechsel. Ausgabegrössen: [Ausgaben-Referenz](../referenz/ausgaben.md).

### 3.2 GZG — Gebrauchstauglichkeit (elastische Spannungsbegrenzung)

**Auswahl.** Elastischer Nachweispfad: die Bemessung wird linear-elastisch unter
**Gebrauchslasten** ausgewertet, und die resultierenden Spannungen werden gegen die
GZG-Grenzwerte begrenzt. Grundlage sind die elastischen Spannungen im gerissenen
Zustand (Zustand II): Stahlspannung *σ_s* und Betondruckspannung *σ_c* (Theorie:
[Elastische Spannungen](../theorie/elastische_spannungen.md)). Der Vergleich mit
den Grenzwerten erfolgt nachgelagert.

Eingabe-Zusammenfassung (Platzhalterwerte ersetzen):

| Eingabe | Feld | Wert |
|---|---|---|
| Lastniveau | – | Gebrauchslasten (GZG) |
| Modell | `Modell` | … |
| Ist-Bewehrung x / y | `t_As_x` / `t_As_y` | … / … mm²/mm |
| Beton | `fck` | … N/mm² |
| Stahl | `fsd` | … N/mm² |

!!! note "Screenshot folgt"
    Resultat-Kontur der elastischen Spannungen (GZG).

!!! note "Vom Nutzer bereitzustellen"
    Interpretation: maximale Stahl- und Betondruckspannung [N/mm²], Vergleich mit
    den GZG-Grenzwerten, Ort des Maximums. Grundlagen:
    [Elastische Spannungen](../theorie/elastische_spannungen.md),
    [Ausgaben-Referenz](../referenz/ausgaben.md).

### 3.3 GZ Typ 4 — Ermüdung (Spannungsschwingbreite Δσ_s)

**Auswahl.** Grenzzustand **Ermüdung (GZ Typ 4)** — ebenfalls elastischer Pfad.
Verglichen werden **zwei Lastzustände**: ein **Oberlast-** und ein
**Unterlast-Result-Set**, angegeben über die Felder *Result-Set Oberlast* und
*Result-Set Unterlast*. Ausgewertet wird die **Spannungsschwingbreite Δσ_s** des
Bewehrungsstahls (Theorie: [Ermüdung](../theorie/ermuedung.md)). Modi: *Nachweis*
(Δσ_s aus vorgegebener Ist-Bewehrung) oder *Bemessung* (erforderliche Bewehrung
aus zulässiger Schwingbreite Δσ_s,adm) — siehe
[Grenzzustände](../anwendung/grenzzustaende.md).

Eingabe-Zusammenfassung (Platzhalterwerte ersetzen):

| Eingabe | Feld | Wert |
|---|---|---|
| Grenzzustand | `Grenzzustand` | Ermüdung (GZ Typ 4) |
| Ermüdungsmodell | `ErmuedungTyp` | … (z. B. Einfaches Sandwichmodell) |
| Modus | `ErmuedungModus` | … (Nachweis / Bemessung) |
| Result-Set Oberlast | `Lastfall_Ober` | … |
| Result-Set Unterlast | `Lastfall_Unter` | … |
| Ist-Bewehrung x / y | `t_As_x` / `t_As_y` | … / … mm²/mm |
| zul. Schwingbreite | `Delta_sigma_adm` | … N/mm² (nur Modus *Bemessung*) |
| Ausgabegrösse | `AusgabeGroesseGZG` | … (z. B. `delta_sigma_max`) |

!!! note "Screenshot folgt"
    Resultat-Kontur der Spannungsschwingbreite Δσ_s (GZ Typ 4).

!!! note "Vom Nutzer bereitzustellen"
    Interpretation: massgebende Schwingbreite Δσ_s [N/mm²], Vergleich mit der
    zulässigen Schwingbreite, Ort des Maximums; bei Modus *Bemessung* die
    erforderliche Bewehrung. Ausgabegrössen:
    [Ausgaben-Referenz](../referenz/ausgaben.md).

## 4. Ergebnisdiskussion

!!! note "Vom Nutzer bereitzustellen"
    Plausibilitätsbetrachtung und erwartete Grössenordnungen des realen Beispiels:

    - **Tragsicherheit (GZ Typ 2)** — erwartete Bewehrungsgrössenordnung *a_s*
      [mm²/mm] und Lage des Maximums (Feldmitte, Stützung); Abgleich mit einer
      Handrechnung bzw. Erfahrungswerten.
    - **GZG** — erwartete Stahl-/Betondruckspannung [N/mm²] und Abstand zu den
      Grenzwerten.
    - **Ermüdung (GZ Typ 4)** — erwartete Schwingbreite Δσ_s [N/mm²] relativ zur
      zulässigen Schwingbreite.
    - **Quervergleich** — welcher Nachweis ist massgebend; Konsistenz der drei
      Nachweise untereinander.

## 5. Bereitstellungs-Checkliste

Die folgenden Inhalte trägt der Nutzer nach, sobald das ACT-Werkzeug fertig ist:

- [ ] **Workbench-Projekt (.wbpz)** — sauberes Projekt mit allen drei Nachweisen
  (GZ Typ 2, GZG, GZ Typ 4), inkl. der gesetzten Eingabewerte und der erwarteten
  Resultate.
- [ ] **Screenshot: FE-Modell** — Schalenmodell mit Netz, Lasten und Auflagern.
- [ ] **Screenshot: Named Selections** — die Bemessungsbereiche der Platte.
- [ ] **Screenshot: StrucEngLib-Reiter** — Bemessungsresultat mit gescopter
  Geometrie.
- [ ] **Screenshot: Worksheet-Tabelle** — Eingabewerte der Tabelle *Bereiche*.
- [ ] **Screenshot: Resultat-Contour je Nachweis** — eine Kontur für GZ Typ 2,
  GZG und GZ Typ 4.
- [ ] **Zahlenwerte** — Aufgabenstellung (Abschnitt 1) und die drei
  Eingabe-Zusammenfassungen (Abschnitt 3) mit realen Werten füllen.
- [ ] **Ergebnisdiskussion** — Abschnitt 4 mit Grössenordnungen und massgebendem
  Nachweis ausformulieren.
- [ ] **Optional: Interim-Datengrundlage** — das vorhandene `poc/`-Plattenmodell
  (`poc/test_model/`) als Zwischenstand verwenden, bis das finale Workbench-Projekt
  vorliegt.

### Asset-Konvention

Bilder unter einem Ordner `assets/` **neben dieser Seite** ablegen
(`docs/strucenglib_ansys/beispiel/assets/`) und nach dem Schema
`beispiel_<schritt>.png` benennen, z. B.:

- `beispiel_modell.png` — FE-Modell
- `beispiel_named_selections.png` — Named Selections
- `beispiel_reiter.png` — StrucEngLib-Reiter
- `beispiel_tabelle.png` — Worksheet-Tabelle
- `beispiel_contour_typ2.png` — Kontur GZ Typ 2
- `beispiel_contour_gzg.png` — Kontur GZG
- `beispiel_contour_typ4.png` — Kontur GZ Typ 4

!!! tip "Platzhalter ersetzen, sobald Assets vorliegen"
    Sobald die Bilder bereitstehen, wird der jeweilige Platzhalter
    `!!! note "Screenshot folgt"` durch einen Abbildungsblock ersetzt:

    ```markdown
    <figure markdown>
      ![](assets/beispiel_modell.png)
      <figcaption>FE-Modell der Platte (Schalenelemente).</figcaption>
    </figure>
    ```

    Erst dann darf ein Asset verlinkt werden — nie auf eine noch nicht vorhandene
    Datei verweisen.

## Weiter

- [Arbeitsablauf](../anwendung/ablauf.md)
- [Grenzzustände](../anwendung/grenzzustaende.md)
- [Eingaben-Referenz](../referenz/eingaben.md)
- [Ausgaben-Referenz](../referenz/ausgaben.md)
