# Claude Desktop für Fedora

Inoffizieller Fedora-44-x86_64-Build der originalen Claude-Desktop-Anwendung.
Angepasste Paketierung auf Grundlage von [aaddrick/claude-desktop-debian](https://github.com/aaddrick/claude-desktop-debian).

## Downloads

[Neueste RPM- und AppImage-Dateien](https://github.com/fischinger3-lab/claude-desktop-fedora/releases/latest)
werden nach einem erfolgreichen automatischen Build veröffentlicht.

RPM im Downloadordner installieren:

```bash
sudo dnf install ./claude-desktop-unofficial-*.rpm
xdg-mime default claude-desktop-unofficial.desktop x-scheme-handler/claude
```

Die veröffentlichten RPMs und Repository-Metadaten sind signiert. Für Updates
über DNF einmalig das Paket `claude-desktop-fedora-repo-1-1.noarch.rpm` aus dem
Release installieren. Es richtet das Fedora-Repository und den öffentlichen
Signaturschlüssel ein. Danach:

```bash
sudo dnf upgrade --refresh claude-desktop-unofficial
```

DNF kann nur erfolgreich gebaute und veröffentlichte Versionen installieren.
„Nichts zu tun“ bedeutet daher nicht automatisch, dass die neueste
Herstellerversion bereits im Fedora-Repository angekommen ist.

## Update-Automatik

GitHub Actions prüft alle sechs Stunden und kann über **Actions → Fedora Updates → Run workflow** manuell gestartet werden.
Der Build lädt das neueste amd64-Debian-Originalpaket von `downloads.claude.ai`,
prüft Größe und SHA-256, wendet die vorhandenen Linux-Anpassungen an und erstellt
RPM und AppImage auf Fedora 44. Bereits veröffentlichte vollständige Versionen
werden übersprungen. Bei Fehlern bleibt die letzte veröffentlichte Version erhalten.

Vor Veröffentlichung werden Resolver-Tests, bestehende gezielte Shell-Tests,
RPM-Inhalt und Sandbox-Rechte sowie der AppImage-Versionsaufruf geprüft.
Ein erfolgreicher Build garantiert keine funktionierende GUI-Anmeldung oder
Cowork-Sitzung. Änderungen an der Originalanwendung können manuelle Anpassungen
der Patches erfordern.

## Quellcode

`fedora-build-source-v4.zip` enthält die Buildskripte, Anpassungen, Tests und die
MIT-/Apache-Lizenztexte der Buildskripte. Das proprietäre Claude-Programm ist
nicht im Quellarchiv enthalten; es wird beim Build vom Hersteller geladen.
Der Workflow prüft vor dem Entpacken die SHA-256-Prüfsumme dieses Archivs.
Die Quellcode-Lizenz gilt nicht für die proprietäre Claude-Anwendung.

### Anpassungen für Claude 18.35363.2

Der Linux-Resolver für Organisationsplugins ist jetzt im Original enthalten
(`/etc/claude-desktop/org-plugins`). Nur bei exakt erkanntem Originalresolver
wird der alte Patch ausgelassen; ältere Versionen behalten ihre Anpassung.
Die KDE-Korrektur der Schnelleingabe setzt am neuen gemeinsamen Submit-Dispatcher
an und zeigt ein verborgenes Hauptfenster vor dem Fokussieren an.
`CLAUDE_TRAY_USE_DARK_ICON=1` beziehungsweise `0` bleibt unterstützt.
Die PR-Prüfung baut RPM, DEB und AppImage für 6.28899.2, 18.35363.2, 19.9903.1 und 19.39161.4 auf Fedora 44.

### Anpassungen für Claude 19

Der Cowork-Downloader hat einen dritten Optionsparameter erhalten. Der
bwrap-Patch erkennt diese neue Signatur zusätzlich zur alten Form und erhält
den vollständigen Originalcode einschließlich des Standardwerts. Regressionstests
prüfen die Linux-/bwrap-Bedingung, unveränderte andere Plattformen und wiederholtes
Patchen. Seit 19.39161.4 erkennt der Patch auch den Standardwert für den AbortController.
Unbekannte Parametersignaturen brechen den Build weiterhin ab.

Lokal bauen: Archiv in ein Verzeichnis ohne Leerzeichen entpacken,
`sudo dnf install rpm-build wget curl binutils tar xz zstd findutils nodejs npm`,
dann `bash build-fedora.sh`. Node mindestens 22.12; sonst wird ein lokaler
Node-Build heruntergeladen. Der npm-asar-Buildhelfer ist noch nicht fest
versioniert; vollständige bitgenaue Reproduzierbarkeit wird nicht zugesagt.

Geplante GitHub-Läufe können verzögert sein und bei längerer Repository-
Inaktivität deaktiviert werden. Der Workflow muss dann auf GitHub wieder
aktiviert werden. Keine Weitergabe persönlicher Tokens an die Buildskripte.

AppImage-Updates werden über die Release-Downloads verteilt; es ist keine automatische AppImage-Updatequelle eingebettet.

## AppImage mit Icon und Anmeldung installieren

Aus demselben Release AppImage, `claude-desktop.png` und `install-appimage.py`
in einen gemeinsamen Ordner laden. Dann ohne sudo ausführen:

```bash
python3 install-appimage.py ./claude-desktop-unofficial-*.AppImage
```

Die Installationshilfe kopiert das Programm an einen festen Ort unter
`~/.local/opt/claude-desktop/`, installiert das Original-Icon und schreibt den
Desktop-Eintrag `claude-fedora-appimage.desktop` mit einer gültigen `Icon=`-Angabe.
Ein vorhandener gleichnamiger Eintrag wird damit repariert. Persönliche
Claude-Profildaten werden nicht verändert. Künftige AppImage-Updates können
über denselben Befehl installiert werden. Für das RPM ist diese Hilfe nicht nötig.
