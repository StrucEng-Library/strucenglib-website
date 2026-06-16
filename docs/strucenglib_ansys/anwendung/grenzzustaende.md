# Grenzzustände

Die Extension kennt zwei strikt getrennte Nachweispfade. Der **Grenzzustand** wird
global pro Lauf gewählt und entscheidet, welcher Pfad ausgewertet wird:

- **Tragsicherheit (GZ Typ 2)** – plastische Bemessung der erforderlichen
  Bewehrung.
- **Ermüdung (GZ Typ 4)** – elastische Auswertung der Spannungsschwingbreite
  Δσ_s.

!!! warning "Nicht im selben Lauf"
    Tragsicherheit und Ermüdung werden **nie gemeinsam** ausgewertet. Sie beruhen
    auf unterschiedlichen Annahmen (plastisch vs. elastisch) und unterschiedlichen
    Eingaben. Für beide Nachweise legen Sie separate Bemessungsresultate an oder
    schalten den Grenzzustand zwischen zwei Auswertungen um.

## Tragsicherheit (GZ Typ 2, plastisch)

Im Tragsicherheitsnachweis wird aus den Schnittgrössen die **erforderliche
Bewehrung** ermittelt. Es stehen drei Modelle zur Wahl:

- **Einfaches Sandwichmodell** – die Platte wird in zwei Deckel und einen Kern
  zerlegt; die Druckfeldfestigkeit wird über `k_c` (Default 0.55) reduziert.
  Theorie: [Einfaches Sandwichmodell](../theorie/sandwich_einfach.md).
- **Erweitertes Sandwichmodell** – verfeinerte Sandwich-Auswertung, optional mit
  Mindestbewehrung. Theorie: [Erweitertes Sandwichmodell](../theorie/sandwich_erweitert.md).
- **Normalmomentenfliessbedingung** – Auswertung über die Normalmomente.
  Theorie: [Normalmomentenfliessbedingung](../theorie/normalmomente.md).

Ergänzend kann der **Querkraftnachweis** geführt werden, je nach Modell mit dem
vereinfachten bzw. dem SIA-262-Verfahren (`sia262`); siehe
[Querkraftnachweis](../theorie/querkraft.md). Ausgabegrössen sind die
erforderlichen Bewehrungsquerschnitte (`a_sxu`, `a_syu`, `a_sxo`,
`a_syo`, `a_sz`) bzw. der Bemessungsstatus; die Einheit ist wählbar
(cm²/m, mm²/m, mm²/mm).

## Ermüdung (GZ Typ 4, elastisch)

Im Ermüdungsnachweis werden **elastische Spannungen** und daraus die
Spannungsschwingbreite **Δσ_s** des Bewehrungsstahls ausgewertet. Es werden zwei
Lastzustände verglichen: ein **Oberlast-** und ein **Unterlast-Result-Set**, die
über die Felder *Result-Set Oberlast* und *Result-Set Unterlast* angegeben werden.
Theorie: [Elastische Spannungen](../theorie/elastische_spannungen.md) und
[Ermüdung](../theorie/ermuedung.md).

Als Ermüdungsmodell stehen das **einfache Sandwichmodell** und die
**Normalmomentenfliessbedingung** zur Wahl. Die Ist-Bewehrung `a_sx`/`a_sy` wird je
Bereich angegeben (siehe [Bereiche & Material](bereiche.md)).

Zwei Modi sind möglich:

- **Nachweis** – aus einer vorgegebenen Ist-Bewehrung wird die vorhandene
  Schwingbreite Δσ_s berechnet (Ausgabe z. B. `delta_sigma_max`,
  `delta_sigma_sx`, `delta_sigma_sy`).
- **Bemessung** – aus einer zulässigen Schwingbreite Δσ_s,adm wird die
  erforderliche Bewehrung `a_s` ermittelt (Ausgabe `a_sx_erf`, `a_sy_erf`). Die
  zulässige Schwingbreite wird im Feld *zul. Schwingbreite Δσ_s,adm* eingegeben.

!!! note "Ist-Bewehrung im Nachweismodus"
    Der Nachweismodus setzt die Ist-Bewehrung `a_sx`/`a_sy` je Bereich voraus.
    Elemente ohne zugeordnete Bereichszeile können nicht ausgewertet werden und
    bleiben ohne Wert.

## Welcher Nachweis wann?

!!! tip "Entscheidungshilfe"
    - **Erforderliche Bewehrung unter Bemessungslasten** → Tragsicherheit
      (GZ Typ 2). Modellwahl nach gewünschtem Detaillierungsgrad: einfaches
      Sandwichmodell für den Regelfall, erweitertes Modell oder
      Normalmomentenfliessbedingung für die verfeinerte Auswertung.
    - **Spannungsschwingbreite eines vorhandenen Bewehrungsbilds prüfen** →
      Ermüdung (GZ Typ 4), Modus *Nachweis*.
    - **Erforderliche Bewehrung aus einer zulässigen Schwingbreite ableiten** →
      Ermüdung (GZ Typ 4), Modus *Bemessung*.

Einen Überblick über die Modelle und ihre theoretischen Grundlagen gibt die
[Theorie-Übersicht](../theorie/uebersicht.md).

## Weiter

- [Bereiche & Material je Named Selection](bereiche.md)
- [Resultate, Plots & Export](resultate.md)
- [Theorie-Übersicht](../theorie/uebersicht.md)
