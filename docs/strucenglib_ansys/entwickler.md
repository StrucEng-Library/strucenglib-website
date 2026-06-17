# Entwickler & Quellcode

Diese Seite richtet sich an Entwicklerinnen und Entwickler sowie an alle, die zur
Dokumentation beitragen möchten.

## Architektur

Die Extension ist in drei Schichten aufgebaut, mit klarer Abhängigkeitsrichtung
von oben nach unten:

1. **Bibliothek `struceng_lib`** — die reine Mechanik (Sandwichmodelle,
   Normalmomenten-Fliessbedingung, Querkraft, elastische Spannungen, Ermüdung).
   Frei von ANSYS-Abhängigkeiten und umfangreich mit pytest abgedeckt.
2. **Extension-Kern `extension/StrucEngLib/`** — Adapter und Bemessungs-Pipeline
   pro Element. Diese Schicht ist ExtAPI-frei: sie kennt keine
   ANSYS-Mechanical-Objekte und ist dadurch eigenständig testbar.
3. **`main.py` (ExtAPI-Controller)** — die einzige Schicht mit Zugriff auf die
   ExtAPI von ANSYS Mechanical. Sie liest die Eingaben aus dem Worksheet, liest
   die Schnittgrössen (SMISC) und steuert die Element-Schleife sowie die
   Resultat-Contour.

!!! note "Contour == Bibliotheks-Direktaufruf"
    Die im Viewport dargestellte Contour entspricht genau einem direkten Aufruf
    der Bibliothek `struceng_lib` mit denselben Eingaben. Es gibt damit eine
    einzige Quelle der Wahrheit: das, was angezeigt wird, ist exakt das, was die
    geprüfte Bibliothek berechnet — ohne separate Anzeigelogik, die abweichen
    könnte.

## Quellcode & Distribution

!!! note "Code-Veröffentlichung folgt"
    Quellcode-Veröffentlichung und Releases erfolgen über das offizielle
    Repository der Organisation:
    [StrucEng-Library/ANSYS-Plugins](https://github.com/StrucEng-Library/ANSYS-Plugins).
    Veröffentlichung und Releases folgen.

Die Dokumentation (dieses Wiki) wird im Website-Repository gepflegt:
[StrucEng-Library/strucenglib-website](https://github.com/StrucEng-Library/strucenglib-website).

## Mitwirken

Beiträge zur Dokumentation erfolgen per Pull Request auf das
[Website-Repository](https://github.com/StrucEng-Library/strucenglib-website).

Für die lokale Vorschau wird die Dokumentation mit MkDocs (Material) gebaut:

```
mkdocs serve
```

Anschliessend ist die Vorschau unter `http://127.0.0.1:8000` erreichbar.

## Teststatus

Die Bibliothek `struceng_lib` ist umfangreich mit Unit-Tests (pytest) abgedeckt;
die mechanischen Modelle und Nachweise werden gegen die Literatur- und
Normreferenzen geprüft.

Die Validierung in der Anwendung (in ANSYS Mechanical selbst — Reiter, Reader,
Contour) wird davon getrennt geführt und fortlaufend ergänzt.
