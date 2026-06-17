# Installation (Paket)

Dies ist der empfohlene Weg, die StrucEngLib-Extension zu installieren: das
veröffentlichte Paket herunterladen und über den Extension Manager von ANSYS
Mechanical installieren. Es ist keine Anpassung von Quelldateien nötig.

Vorab sollten die [Voraussetzungen](voraussetzungen.md) erfüllt sein
(ANSYS Mechanical 2026 R1, aktivierte SMISC-Ausgabe).

## 1. Paket herunterladen

Das Paket wird als Release von
[StrucEng-Library/ANSYS-Plugins](https://github.com/StrucEng-Library/ANSYS-Plugins)
bereitgestellt – entweder als binäre Extension (`.wbex`) oder als ZIP-Archiv des
Scripted-Extension-Ordners.

!!! warning "Download-Link folgt"
    Aktuell existiert noch kein veröffentlichter Release. Sobald verfügbar, wird das
    Paket unter
    <https://github.com/StrucEng-Library/ANSYS-Plugins/releases>
    bereitgestellt. Bis dahin ist die
    [Entwickler-Installation](entwickler.md) der gültige Weg.

## 2. Extension installieren

ANSYS unterscheidet zwei Paketformen. Die Schritte hängen davon ab, ob das Paket als
binäre `.wbex`-Datei oder als Ordner (Scripted Extension) vorliegt.

### Variante A – Binäre Extension (`.wbex`)

1. ANSYS Mechanical (bzw. Workbench) starten.
2. Im Menü **Extensions** den Eintrag **Install Extension** wählen. Alternativ über die
   **ACT Start Page** im grafischen **Extension Manager** auf das **Plus-Symbol (+)**
   klicken.
3. Im **Open**-Dialog die heruntergeladene `.wbex`-Datei auswählen und mit **Open**
   bestätigen.

Die Extension wird dabei in das benutzerspezifische Verzeichnis
`%AppData%\Ansys\v261\ACT\extensions` installiert.

!!! note "Screenshot folgt"
    Screenshot des Menüs **Extensions → Install Extension** und des **Open**-Dialogs
    mit ausgewählter `.wbex`-Datei.

### Variante B – Scripted Extension (Ordner / ZIP)

1. Das heruntergeladene ZIP-Archiv entpacken.
2. In Workbench unter **Tools → Options → Extensions** das Verzeichnis des entpackten
   Ordners als zusätzlichen Suchpfad hinzufügen; oder in der **ACT Start Page** über
   **Manage Extensions** das Zahnrad-Symbol und **Add Folder** den Ordner einbinden.

!!! note "Screenshot folgt"
    Screenshot von **Tools → Options → Extensions** mit eingetragenem Extension-Ordner.

??? info "Wohin gehört der Extension-Ordner?"
    ACT lädt Extensions aus dem benutzerspezifischen Verzeichnis
    `%AppData%\Ansys\v261\ACT\extensions` sowie aus zusätzlich konfigurierten
    Suchpfaden. Ein manuell entpacktes Paket kann auch direkt in dieses Verzeichnis
    kopiert werden – genau das automatisiert die
    [Entwickler-Installation](entwickler.md).

## 3. Extension aktivieren

Nach der Installation muss die Extension im **Extension Manager** geladen/aktiviert
werden:

1. Den **Extension Manager** öffnen (über die **ACT Start Page** bzw. das Menü
   **Extensions**).
2. Den Eintrag **StrucEngLib** aktivieren (laden).

Ist die Extension aktiv, erscheint in Mechanical die Symbolleiste **StrucEngLib** mit
den Einträgen zum Einfügen einer Bemessung und zum Resultat-Export.

!!! note "Screenshot folgt"
    Screenshot des Extension Managers mit aktiver **StrucEngLib**-Extension und der
    eingeblendeten **StrucEngLib**-Symbolleiste.

!!! tip "Symbolleiste erscheint nicht?"
    Wird die **StrucEngLib**-Symbolleiste nach dem Aktivieren nicht angezeigt,
    Mechanical neu starten und im Extension Manager prüfen, ob die Extension geladen
    ist. Hinweise zur Fehlersuche finden sich auch in der
    [Entwickler-Installation](entwickler.md).

## Weiter

Mit installierter Extension geht es weiter beim
[Ablauf einer Bemessung](../anwendung/ablauf.md).
