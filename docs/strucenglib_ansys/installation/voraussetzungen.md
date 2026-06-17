# Voraussetzungen

Diese Seite fasst zusammen, was vor der Installation der StrucEngLib-Extension
für ANSYS Mechanical vorhanden und korrekt eingestellt sein muss.

## ANSYS Mechanical

Die Extension ist eine ACT-Erweiterung (Ansys Customization Toolkit) für
**ANSYS Mechanical 2026 R1 (v261)**. Diese Zielversion wird vorausgesetzt; ältere
Versionen werden nicht unterstützt.

[ANSYS Mechanical](https://www.ansys.com/products/structures/ansys-mechanical) ist
proprietäre Software und benötigt eine gültige Lizenz.

!!! note "Andere Versionen"
    Die Extension richtet sich an v261. Das Entwickler-Deployment legt die Erweiterung
    im versionsspezifischen Verzeichnis `%AppData%\Ansys\v261\ACT\extensions` ab
    (siehe [Installation (Entwickler)](entwickler.md)). Für eine andere ANSYS-Version
    müsste der Pfad entsprechend angepasst und die Kompatibilität geprüft werden.

## Schnittgrössen-Ausgabe aktivieren (SMISC)

Die Bemessung wertet die Schnittgrössen der Schalenelemente aus. Diese werden in
ANSYS nur dann geschrieben, wenn die Ausgabe der allgemeinen Element-Zusatzgrössen
(General Miscellaneous, SMISC) aktiviert ist.

Aktivierung in Mechanical:

1. Im Modellbaum **Analysis Settings** auswählen.
2. Abschnitt **Output Controls** öffnen.
3. **General Miscellaneous** auf **Yes** stellen.

!!! warning "Ohne SMISC keine Schnittgrössen"
    Ist **General Miscellaneous** nicht auf **Yes** gesetzt, schreibt der Solver keine
    Element-Schnittgrössen. Die Extension kann dann keine inneren Kräfte/Momente
    einlesen und die Bemessung schlägt fehl oder liefert leere Resultate.

## Schalenelemente

Die Auswertung setzt **Schalenelemente mit Schnittkraft-Ausgabe** voraus
(z. B. SHELL181). Aus den Schnittgrössen dieser Elemente werden die für die
Bemessung benötigten Momente und Membrankräfte gewonnen.

Welche Grössen aus dem ANSYS-Modell gelesen und wie sie weiterverarbeitet werden,
beschreibt der [Datenfluss](../referenz/datenfluss.md).

## Nächste Schritte

- **Empfohlen:** Installation über das veröffentlichte Paket →
  [Installation (Paket)](paket.md)
- **Entwicklung / Übergangslösung:** direktes Deployment des `extension/`-Ordners →
  [Installation (Entwickler)](entwickler.md)
