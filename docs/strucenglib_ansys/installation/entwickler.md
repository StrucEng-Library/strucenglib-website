# Installation (Entwickler)

Dieser Weg installiert die Extension direkt aus den Quelldateien, ohne ein
veröffentlichtes Paket. Er ist gedacht für die Entwicklung und als Übergangslösung,
solange noch kein Release verfügbar ist.

!!! note "Für wen ist dieser Weg?"
    Dies ist der Entwickler- und Übergangspfad. Endanwenderinnen und Endanwender
    sollten den empfohlenen Weg über das veröffentlichte Paket nutzen →
    [Installation (Paket)](paket.md).

Vorab sollten die [Voraussetzungen](voraussetzungen.md) erfüllt sein
(ANSYS Mechanical 2026 R1, aktivierte SMISC-Ausgabe).

## 1. Repository beziehen

Das Repository wird unter
[StrucEng-Library/ANSYS-Plugins](https://github.com/StrucEng-Library/ANSYS-Plugins)
bereitgestellt. Das Repository klonen oder als ZIP herunterladen und entpacken.

Relevant ist der Ordner `extension/` mit folgendem Inhalt:

- `StrucEngLib.xml` – das ACT-Manifest (Scripted Extension; verweist auf das
  Python-Skript und den Bild-/Icon-Ordner).
- `StrucEngLib/` – der Python-Code der Extension.
- `deploy_extension.ps1` – PowerShell-Skript, das die Extension in das
  ACT-Verzeichnis kopiert.

## 2. Extension deployen

Das mitgelieferte Skript `deploy_extension.ps1` kopiert das Manifest und den
Code-Ordner in das benutzerspezifische ACT-Extensions-Verzeichnis.

Aufruf aus PowerShell im Repository-Wurzelverzeichnis:

```powershell
powershell -ExecutionPolicy Bypass -File extension\deploy_extension.ps1
```

Das Skript führt dabei folgende Schritte aus:

1. Zielverzeichnis bestimmen: `%AppData%\Ansys\v261\ACT\extensions`.
2. Das Verzeichnis anlegen, falls es noch nicht existiert.
3. `StrucEngLib.xml` in das Zielverzeichnis kopieren (vorhandene Datei wird
   überschrieben).
4. Den Ordner `StrucEngLib/` rekursiv in das Zielverzeichnis kopieren (bestehender
   Inhalt wird überschrieben).

Nach erfolgreichem Lauf gibt das Skript den Zielpfad aus und erinnert daran, die
Extension in Workbench zu aktivieren.

!!! note "Manueller Weg ohne Skript"
    Alternativ den Inhalt von `extension/` (also `StrucEngLib.xml` und den Ordner
    `StrucEngLib/`) manuell nach `%AppData%\Ansys\v261\ACT\extensions` kopieren.
    Das entspricht exakt dem, was das Skript automatisiert.

!!! warning "ExecutionPolicy"
    Schlägt der Aufruf wegen der Ausführungsrichtlinie fehl, stellt
    `-ExecutionPolicy Bypass` (wie oben gezeigt) sicher, dass das Skript trotzdem
    läuft, ohne die systemweite Richtlinie dauerhaft zu ändern.

## 3. Extension laden und aktivieren

1. ANSYS Mechanical (bzw. Workbench) starten.
2. Den **Extension Manager** öffnen (über die **ACT Start Page** bzw. das Menü
   **Extensions**).
3. Den Eintrag **StrucEngLib** aktivieren (laden).

Ist die Extension aktiv, erscheint in Mechanical die Symbolleiste **StrucEngLib**.

!!! note "Screenshot folgt"
    Screenshot des Extension Managers mit aktiver **StrucEngLib**-Extension.

## Fehlersuche

!!! tip "Extension erscheint nicht im Extension Manager"
    - Prüfen, ob `StrucEngLib.xml` **und** der Ordner `StrucEngLib/` zusammen im
      Verzeichnis `%AppData%\Ansys\v261\ACT\extensions` liegen.
    - Sicherstellen, dass die ANSYS-Version mit dem Pfad übereinstimmt (`v261`).
      Bei einer anderen Version den Zielpfad im Skript bzw. beim manuellen Kopieren
      anpassen.
    - Mechanical nach dem Deployment neu starten.
    - Alternativ den Extension-Ordner über **Tools → Options → Extensions** als
      zusätzlichen Suchpfad eintragen.

??? info "Binäres Paket erzeugen (.wbex)"
    Aus der Scripted Extension lässt sich im Extension Manager über
    **Extensions → Build Binary Extension** eine binäre `.wbex`-Datei erzeugen, die an
    Endanwender weitergegeben werden kann (siehe
    [Installation (Paket)](paket.md)). Das Erstellen einer binären Extension erfordert
    eine ACT-Lizenz; das Ausführen einer fertigen `.wbex`-Datei hingegen nicht.

## Weiter

Mit installierter Extension geht es weiter beim
[Ablauf einer Bemessung](../anwendung/ablauf.md).
