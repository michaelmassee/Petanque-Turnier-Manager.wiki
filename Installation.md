# Installation

## Empfohlen: Installation mit dem Installer

Lade das passende Installer-Paket aus den [GitHub Releases](https://github.com/michaelmassee/Petanque-Turnier-Manager/releases) herunter:

* **Linux:** `PetanqueTurnierManager-Installer-<version>-linux.AppImage`
* **Windows:** `PetanqueTurnierManager-Installer-<version>-windows.exe`
* **macOS (Apple Silicon, M1/M2/M3/…):** `PetanqueTurnierManager-Installer-<version>-macos-arm64.dmg`
* **macOS (Intel):** `PetanqueTurnierManager-Installer-<version>-macos-intel.dmg`

> **Hinweis (macOS):** Erfordert macOS 11 (Big Sur) oder neuer. macOS 10.15 (Catalina) und älter werden nicht unterstützt (Java-25-Laufzeit).

Starte den Installer und folge den Anweisungen. Der Installer richtet die Erweiterung für LibreOffice ein.

---

## Alternative: Manuelle Installation

### Voraussetzungen

- **Java 25** (Temurin/Adoptium empfohlen)
- **LibreOffice 25.x** (ab Version 7.x funktioniert ebenfalls)
- **Betriebssystem:** Linux, Windows oder **macOS 11 (Big Sur) oder neuer** (macOS 10.15 Catalina und älter werden nicht unterstützt)

### Schritte

1. Aktuellste `.oxt`-Datei von der [Releases-Seite](https://github.com/michaelmassee/Petanque-Turnier-Manager/releases) herunterladen (`PetanqueTurnierManager-vx.xx.oxt`)
2. In LibreOffice: **Extras → Extension Manager → Hinzufügen** und die `.oxt`-Datei auswählen
3. LibreOffice neu starten – das Menü **PétTurnMngr** erscheint automatisch in Calc

Alternativ: [Offizielle Anleitung zum Installieren einer Extension](https://help.libreoffice.org/Common/Extension_Manager/de#So_installieren_Sie_eine_Extension)

---

## Windows

**Java 25 installieren:**
Temurin (Adoptium) empfohlen: https://adoptium.net/

> **Hinweis:** Die Bit-Version von Java muss zur Bit-Version von LibreOffice passen (beide 64-Bit oder beide 32-Bit).
> Fehlermeldung `Could not create Java implementation loader` → falsche Bit-Version.
> Details: https://newyear2006.wordpress.com/2018/08/12/beim-versuch-eine-libreoffice-erweiterung-hinzuzufgen-kommt-die-fehlermeldung-could-not-create-java-implementation-loader/

**LibreOffice installieren:**
https://de.libreoffice.org/download/libreoffice-fresh/

---

## Linux / Ubuntu

**LibreOffice (aktuell via PPA):**
```bash
sudo add-apt-repository ppa:libreoffice/ppa
sudo apt-get update
sudo apt-get install libreoffice libreoffice-l10n-de libreoffice-help-de
```

**Java 25 via SDKMAN (empfohlen für Entwickler):**
```bash
curl -s "https://get.sdkman.io" | bash
sdk install java 25-tem
```

**Java 25 via apt (Temurin):**
```bash
# Adoptium-Repository einrichten (siehe https://adoptium.net/installation/linux/)
sudo apt-get install temurin-25-jdk
```

**LibreOffice Java-Integration:**
```bash
sudo apt-get install libreoffice-java-common
```

---

## macOS

> **Mindestversion:** macOS 11 (Big Sur) oder neuer. macOS 10.15 (Catalina) und älter werden nicht unterstützt, da Java 25 dort nicht läuft.

**Installer (empfohlen)** – passendes DMG aus den [Releases](https://github.com/michaelmassee/Petanque-Turnier-Manager/releases) laden:

- Apple Silicon (M1/M2/M3/…): `PetanqueTurnierManager-Installer-<version>-macos-arm64.dmg`
- Intel-Mac: `PetanqueTurnierManager-Installer-<version>-macos-intel.dmg`

**Java 25 via SDKMAN:**
```bash
curl -s "https://get.sdkman.io" | bash
sdk install java 25-tem
```

Oder Temurin-Installer herunterladen: https://adoptium.net/

**LibreOffice:**
https://de.libreoffice.org/download/libreoffice-fresh/

Nach der Installation: LibreOffice → Einstellungen → LibreOffice → Erweitert → Java-Laufzeitumgebung auswählen.

---

## Java in LibreOffice konfigurieren

Falls Java nicht automatisch erkannt wird:
**Extras → Optionen → LibreOffice → Erweitert → Java-Optionen**
Die installierte JRE/JDK auswählen und LibreOffice neu starten.
