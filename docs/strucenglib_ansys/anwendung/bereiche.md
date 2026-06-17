# Bereiche & Material je Named Selection

Material-, Geometrie- und Bewehrungskennwerte können je **Named Selection**
unterschiedlich gesetzt werden. Dazu dient die Arbeitstabelle (Worksheet)
**Bereiche** im Bemessungsresultat. Der **Grenzzustand** wird dabei nicht je
Bereich, sondern **global** für den gesamten Lauf gewählt
(siehe [Grenzzustände](grenzzustaende.md)).

## Konzept

Jede Zeile der Bereiche-Tabelle bezieht sich auf genau eine Named Selection und
trägt die für diese Region gültigen Kennwerte: Beton- und Stahlsorte, `f_cd`,
`f_ck`, `f_yd`, die Plattengeometrie (`h`, `cu`, `co`, `d1`–`d4`), die
Bewehrungswinkel sowie – für den Ermüdungsnachweis – die Ist-Bewehrung `a_sx`
und `a_sy`. Beim Auswerten wird jedes Element der Named Selection zugeordnet, in
der es liegt, und mit der zugehörigen Zeilenkonfiguration bemessen.

Global (also nicht je Zeile, sondern in den Eigenschaften des Resultats) bleiben:
der Grenzzustand, das Modell bzw. der Ermüdungstyp, der Modus
(Nachweis/Bemessung) sowie die Wahl der Ausgabegrösse und -einheit.

!!! note "Screenshot folgt"
    Worksheet *Bereiche (Material/Geometrie/Bewehrung je Named Selection)* mit
    einer Zeile je Region.

Die vollständige Spaltenliste der Tabelle und die globalen Eigenschaftsfelder
sind in der [Eingaben-Referenz](../referenz/eingaben.md) dokumentiert; sie werden
hier bewusst nicht wiederholt.

## Leere Tabelle: globale Einzelkonfiguration

Bleibt die Bereiche-Tabelle **leer**, wird das Modell mit einer einzigen,
globalen Konfiguration bemessen. Die Kennwerte stammen dann aus den
Eigenschaftsfeldern des Resultats (Plattendicke, Deckungen, Stabdurchmesser,
Material, k_c usw.). Das ist der einfachste Fall: ein Bauteil, ein Satz von
Kennwerten.

!!! note "Einheitliches Bauteil"
    Solange Geometrie und Material über die ganze Platte gleich sind, genügt die
    leere Tabelle mit den globalen Feldern. Die Bereiche-Tabelle ist nur nötig,
    wenn sich Kennwerte regionsweise unterscheiden.

!!! warning "Ermüdung braucht Bereiche"
    Im Grenzzustand Ermüdung (GZ Typ 4) ist die Ist-Bewehrung `a_sx`/`a_sy`
    erforderlich. Diese wird ausschliesslich über die Bereiche-Tabelle geführt –
    Elemente ohne zugeordnete Zeile erhalten dort keinen Wert. Details auf der
    Seite [Grenzzustände](grenzzustaende.md).

## Überlappende Bereiche: Zeilenpriorität

Liegt ein Element in mehreren Named Selections, die in der Tabelle aufgeführt
sind, entscheidet die **Reihenfolge der Tabellenzeilen**: Es gewinnt der in der
Tabelle **weiter oben** stehende Bereich. Ein Element wird also genau der ersten
(obersten) Zeile zugeordnet, deren Named Selection es enthält; spätere Zeilen
überschreiben diese Zuordnung nicht.

!!! tip "Reihenfolge gezielt nutzen"
    Ordnen Sie speziellere Regionen über allgemeinere an. Steht z. B. eine kleine
    Verstärkungszone oberhalb einer flächigen Feldregion, erhalten die Elemente der
    Verstärkungszone deren Kennwerte, auch wenn sie zugleich Teil der Feldregion
    sind.

Elemente, die in **keiner** der aufgeführten Named Selections liegen, sind keiner
Zeile zugeordnet. Im Tragsicherheitsnachweis werden sie mit der globalen
Standardkonfiguration (den Eigenschaftsfeldern) bemessen; im Ermüdungsnachweis
bleiben sie ohne Wert.

## Weiter

- [Grenzzustände](grenzzustaende.md)
- [Eingaben-Referenz](../referenz/eingaben.md)
- [Resultate, Plots & Export](resultate.md)
