# FritzBox 6591 Cable – Custom Firmware mit Freetz-NG

Dieses Repository enthält eine vorkonfigurierte Dev-Container-Umgebung zum Erstellen einer Custom Firmware für die AVM FritzBox 6591 Cable auf Basis von [Freetz-NG](https://github.com/Freetz-NG/freetz-ng) und dem Docker-Image [pfichtner/freetz](https://github.com/pfichtner/pfichtner-freetz).

Das Ziel ist es, eine eigene, reproduzierbare Firmware-Umgebung mit einem passenden Geräteprofil für die FritzBox 6591 Cable bereitzustellen.

---

## Voraussetzungen

| Werkzeug | Hinweis |
|---|---|
| [Docker](https://docs.docker.com/engine/install/) | Die Docker Engine muss laufen; der aktuelle Benutzer muss Mitglied der Gruppe `docker` sein |
| [VS Code](https://code.visualstudio.com/) | Ab Version 1.74 |
| [Dev Containers Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) | Erweiterung `ms-vscode-remote.remote-containers` installieren |
| Git | Für das Klonen und Aktualisieren von Freetz-NG |
| ≥ 8 GB freier Speicher | Build-Artefakte, Downloads und Toolchain benötigen viel Platz |
| Case-sensitive Dateisystem | Das Verzeichnis, in dem `freetz-ng` liegt, muss case-sensitive sein (auf Linux standardmäßig erfüllt; auf macOS ggf. eigenes APFS-Volume mit `case-sensitive` anlegen) |

---

## Schnellstart

### 1. Repository klonen und öffnen

```bash
git clone <dieses-repo> freetz
cd freetz
code .
```

### 2. Im Dev Container öffnen

VS Code zeigt automatisch eine Benachrichtigung an:

> Folder contains a Dev Container configuration file. Reopen in Container?

Auf „Reopen in Container“ klicken – oder über die Command Palette:

```text
Ctrl+Shift+P → Dev Containers: Reopen in Container
```

Beim ersten Start:

1. Das Docker-Image `pfichtner/freetz` wird heruntergeladen (ca. 700 MB, einmalig).
2. Ein Container wird gestartet; der `builduser` erhält automatisch die UID des Host-Benutzers.
3. Das Freetz-NG-Repository wird in `/workspace/freetz-ng` geklont.
4. Fehlende Build-Voraussetzungen werden automatisch ergänzt.

---

## Firmware erstellen

Alle folgenden Befehle werden im integrierten Terminal des Dev Containers ausgeführt.

### 3. In das Freetz-NG-Verzeichnis wechseln

```bash
cd /workspace/freetz-ng
```

### 4. Standardkonfiguration für die FritzBox 6591 Cable laden

```bash
cp /workspace/fritz6591-cable.config /workspace/freetz-ng/.config
make oldconfig
```

Damit werden die passenden Werte aus der mitgelieferten Konfiguration übernommen und fehlende Optionen mit Standardwerten ergänzt.

### 5. Optional: Konfiguration manuell anpassen

```bash
make menuconfig
```

Ein curses-basiertes Menü öffnet sich. Für die FritzBox 6591 Cable sind diese Punkte wichtig:

#### Zielgerät auswählen

```text
Firmware → Target → AVM FritzBox 6591 Cable
```

#### Empfohlene Grundkonfiguration

| Kategorie | Einstellung |
|---|---|
| Target | `AVM FritzBox 6591 Cable` |
| Firmware Version | Passende AVM-Firmware-Version auswählen (z. B. `07.57`) |
| Packages | Nur benötigte Pakete aktivieren |
| Busybox | Standardmäßig ausreichend; bei Bedarf Applets erweitern |

> Tipp: Mit `?` im Menü wird die Hilfefunktion für die aktuell ausgewählte Option angezeigt.

Konfiguration speichern und das Menü schließen.

### 6. Originales AVM-Firmware-Image vorbereiten

Freetz-NG benötigt das originale AVM-Firmware-Image als Grundlage für den Build. Wenn die URL in der Konfiguration hinterlegt ist, wird das Image beim Build automatisch heruntergeladen. Alternativ kann das Image manuell in das Download-Verzeichnis gelegt werden:

```bash
mkdir -p /workspace/freetz-ng/dl

# Image manuell hineinkopieren (Name muss exakt dem Konfigurationsnamen entsprechen)
# Beispiel: fritz.os-06.83-de-6591-Cable.image
cp /pfad/zum/image /workspace/freetz-ng/dl/
```

Die aktuelle AVM-Firmware für die FritzBox 6591 Cable ist auf der [AVM-Downloadseite](https://download.avm.de/fritzbox/fritzbox-6591-cable/deutschland/fritz.os/) verfügbar.

### 7. Firmware bauen

```bash
make
```

Der erste Build dauert je nach Hardware 30–90 Minuten, da die Toolchain und alle Abhängigkeiten kompiliert werden müssen. Nachfolgende Builds sind deutlich schneller.

Das fertige Firmware-Image liegt anschließend unter:

```text
/workspace/freetz-ng/images/
```

---

## Firmware auf die FritzBox flashen

> Achtung: Das Flashen einer Custom Firmware kann die Garantie erlöschen lassen und im Fehlerfall die FritzBox unbenutzbar machen. Das geschieht auf eigene Gefahr.

### Über das AVM-Webinterface (empfohlen)

1. Image aus dem Container in die WSL kopieren
- ```docker ps``` -> ID des Devcontainer ermitteln
- ```docker cp <Container ID>:/workspace/freetz-ng/images/latest.image ~/freetz.latest.image```
2. Die Weboberfläche von Freetz-NG aufrufen: `http://192.168.0.1/cgi-bin/freetz_status`
3. Im Menü `System → Firmware-Update` die Datei auswählen.
4. Das erzeugte `.image`-File aus dem Verzeichnis `images/` hochladen.
5. Update bestätigen und warten, bis der Neustart abgeschlossen ist.

### Über FTP (Recovery)

Falls die FritzBox nicht mehr über das Webinterface erreichbar ist:

1. FritzBox in den Recovery-Modus versetzen (Recover-Taste beim Einschalten gedrückt halten).
2. PC mit LAN-Kabel verbinden und eine statische IP vergeben, z. B. `192.168.178.2`.
3. FTP-Verbindung zu `192.168.178.1` herstellen (User: `adam2`, Passwort: `adam2`).
4. Firmware-Image per FTP übertragen (binär, passive mode).

---

## Konfiguration sichern und wiederverwenden

Die eigene Konfiguration kann in diesem Repository gespeichert werden:

```bash
cp /workspace/freetz-ng/.config /workspace/fritz6591-cable.config
```

Beim nächsten Checkout oder erneuten Build:

```bash
cd /workspace/freetz-ng
cp /workspace/fritz6591-cable.config /workspace/freetz-ng/.config
make oldconfig
```

Damit werden neue Optionen mit Standardwerten ergänzt und die vorhandene Konfiguration beibehalten.

---

## Build-Artefakte bereinigen

```bash
# Nur Images und temporäre Dateien löschen, Toolchain bleibt erhalten
make clean

# Alles löschen inklusive Toolchain; der nächste Build dauert wieder länger
make dirclean
```

---

## Troubleshooting

| Problem | Lösung |
|---|---|
| `Too many open files` beim Entpacken | `--ulimit nofile=262144:262144` ist im Dev Container bereits gesetzt |
| Build schlägt fehl wegen fehlender Pakete | `AUTOINSTALL_PREREQUISITES=y` ist gesetzt; ggf. `make prereq` manuell ausführen |
| `Permission denied` auf Dateien | UID-Mapping prüfen; das Dev Container liest die UID automatisch aus `/workspace` |
| Freetz-NG unterstützt FritzBox 6591 nicht | Sicherstellen, dass das aktuelle Freetz-NG verwendet wird: `git -C /workspace/freetz-ng pull` |
| Build auf Apple Silicon (M1/M2) | `--platform linux/amd64` zu den `runArgs` in `devcontainer.json` hinzufügen |

---

## Weiterführende Links

- [Freetz-NG GitHub](https://github.com/Freetz-NG/freetz-ng)
- [pfichtner/freetz Docker-Image](https://github.com/pfichtner/pfichtner-freetz)
- [Docker Hub: pfichtner/freetz](https://hub.docker.com/r/pfichtner/freetz/)
- [AVM FritzBox 6591 Cable Downloads](https://download.avm.de/fritzbox/fritzbox-6591-cable/deutschland/fritz.os/)
- [Freetz-NG Wiki](https://freetz-ng.github.io/)

---

## Hinweise

- Dieses Repository eignet sich für schnelle und reproduzierbare Builds im Dev Container.
- Die Konfigurationen sind auf die FritzBox 6591 Cable zugeschnitten, können aber nach Bedarf angepasst werden.
- Wenn du die Firmware für den produktiven Einsatz auf deiner FritzBox bereitest, prüfe nach jedem Schritt die Zielgeräte- und Versionseinstellungen sorgfältig.
