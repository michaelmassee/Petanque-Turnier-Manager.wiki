# Installation

## Video-Anleitung

[![Installation des Pétanque-Turnier-Managers](https://img.youtube.com/vi/yim81GRm-ZI/hqdefault.jpg)](https://www.youtube.com/watch?v=yim81GRm-ZI&t=43s)

Das Video startet direkt beim Installationsabschnitt.

---

## Systemvoraussetzungen

Um den Turnier-Manager reibungslos nutzen zu können, müssen folgende Voraussetzungen erfüllt sein:

* **LibreOffice:** ab Version 25.x (oder neuer)
* **Java (JRE/JDK):** ab Version 25
* **Betriebssystem:** Linux, Windows oder macOS 11 (Big Sur) oder neuer

---

## Empfohlen: Installation mit dem Installer

Lade das passende Installer-Paket aus den [GitHub Releases](https://github.com/michaelmassee/Petanque-Turnier-Manager/releases) herunter:

* **Linux:** `PetanqueTurnierManager-Installer-<version>-linux.AppImage`
* **Windows:** `PetanqueTurnierManager-Installer-<version>-windows.exe`
* **macOS (Apple Silicon, M1/M2/M3/…):** `PetanqueTurnierManager-Installer-<version>-macos-arm64.dmg`
* **macOS (Intel):** `PetanqueTurnierManager-Installer-<version>-macos-intel.dmg`

> **Hinweis (macOS):** Erfordert macOS 11 (Big Sur) oder neuer. macOS 10.15 (Catalina) und älter werden nicht unterstützt (Java-25-Laufzeit).

Starte den Installer und folge den Anweisungen. Der Installer richtet die Erweiterung für LibreOffice ein.

> **Fehlt LibreOffice oder eine passende Java-Version**, zeigt der Installer bei den Systemvoraussetzungen einen Download-Button an (auf allen drei Plattformen, inkl. macOS) und öffnet direkt die passende Download-Seite – z. B. „Java 25 (Temurin) herunterladen…“ → https://adoptium.net/temurin. Nach der Installation im Installer auf „Aktualisieren“ klicken.

---

## Alternative: Manuelle Installation

Die manuelle Einrichtung erfolgt in drei Schritten. Bitte achte darauf, dass die Architektur deiner Java-Version (32-Bit oder 64-Bit) zwingend mit deiner LibreOffice-Installation übereinstimmen muss.

### Schritt 1: Java installieren

Falls noch kein Java installiert ist, lade eine aktuelle Version herunter und installiere sie. Wir empfehlen:
* **Temurin Adoptium JDK (LTS):** [Kostenloser Download hier](https://adoptium.net/de/)
* **Oracle Java:** [Offizieller Download hier](https://www.oracle.com/java/technologies/downloads/)

**macOS – Temurin JDK 25 (empfohlen):**
Auf [adoptium.net](https://adoptium.net/de/) das passende `.pkg`-Paket wählen:
* Apple Silicon (M1–M4): **aarch64**
* Intel-Mac: **x64**

Nach der Installation liegt Temurin unter `/Library/Java/JavaVirtualMachines/temurin-25.jdk`. Erscheint es in LibreOffice (siehe Schritt 2) nicht automatisch in der Liste, diesen Pfad manuell über „Hinzufügen…“ auswählen:
`/Library/Java/JavaVirtualMachines/temurin-25.jdk/Contents/Home`

**Linux/Ubuntu – via SDKMAN (empfohlen für Entwickler):**
```bash
curl -s "https://get.sdkman.io" | bash
sdk install java 25-tem
```

> ⚠️ **Wichtig unter Linux: zusätzliches LibreOffice-Java-Paket erforderlich**
> Damit LibreOffice eine Java-Erweiterung wie den Pétanque-Turnier-Manager überhaupt laden kann, braucht es neben dem JDK/JRE die Java-UNO-Bridge von LibreOffice. Fehlt sie, erscheint beim Öffnen der `.oxt`-Datei die Fehlermeldung **„Could not create Java implementation loader“** — auch wenn Java korrekt installiert ist.
>
> | Distribution | Paketmanager | Befehl |
> |---|---|---|
> | Debian / Ubuntu / Mint | `apt` | `sudo apt-get install libreoffice-java-common` |
> | Fedora / RHEL / CentOS | `dnf` | kein separates Paket nötig – JRE genügt: `sudo dnf install java-latest-openjdk` |
> | openSUSE | `zypper` | kein separates Paket nötig – JRE genügt: `sudo zypper install java-11-openjdk` |
> | Arch Linux / Manjaro | `pacman` | kein separates Paket nötig – JRE genügt: `sudo pacman -S jre-openjdk` |
>
> **Hintergrund:** Nur Debian/Ubuntu-basierte Distributionen splitten LibreOffice in viele Einzelpakete und lagern die Java-Unterstützung dabei in das separate Paket `libreoffice-java-common` aus — dort ist es zudem nur als *„Empfiehlt“* (Recommends), nicht als harte Abhängigkeit eingetragen, weshalb es auf schlanken Systemen (Server, CI, manche WSL-Minimalinstallationen mit `--no-install-recommends`) fehlen kann. Fedora, openSUSE und Arch bündeln die Java-UNO-Bridge dagegen direkt in den LibreOffice-Hauptpaketen.

**Linux/Ubuntu – via apt (Temurin):**
```bash
# Adoptium-Repository einrichten (siehe https://adoptium.net/installation/linux/)
sudo apt-get install temurin-25-jdk
sudo apt-get install libreoffice-java-common
```

**macOS – via SDKMAN:**
```bash
curl -s "https://get.sdkman.io" | bash
sdk install java 25-tem
```
> Für macOS ist kein zusätzliches Paket nötig – `LibreOffice.app` bringt die Java-UNO-Bridge bereits mit.

> ⚠️ **macOS-Hinweis: Architektur muss übereinstimmen (arm64 vs. x86_64)**
> Ein `java -version`-Aufruf im Terminal funktioniert auf Apple Silicon auch mit der falschen Architektur, weil macOS per Rosetta übersetzt. LibreOffice lädt die JVM beim Aktivieren einer Extension aber direkt in-process (JNI) – dort führt ein Mismatch zur Fehlermeldung **„Could not create Java implementation loader“**, obwohl `java -version` zuvor unauffällig war.
>
> Prüfen im Terminal:
> ```bash
> file /Applications/LibreOffice.app/Contents/MacOS/soffice.bin   # Architektur von LibreOffice
> /usr/libexec/java_home -V                                        # installierte JVMs mit Architektur
> ```
> Passt die Architektur nicht zusammen, die jeweils andere Variante (arm64/aarch64 bzw. x64) von [adoptium.net](https://adoptium.net/de/) installieren und in LibreOffice neu auswählen.
>
> Ab der nächsten Installer-Version (nach 5.37.35) erkennt der **Pétanque Turnier Manager Installer** diesen Mismatch bereits bei den Systemvoraussetzungen automatisch und zeigt eine klare Fehlermeldung, bevor die Installation fehlschlägt.

> **Windows-Hinweis:** Die Bit-Version von Java muss zur Bit-Version von LibreOffice passen (beide 64-Bit oder beide 32-Bit).
> Fehlermeldung `Could not create Java implementation loader` → falsche Bit-Version.
> Details: https://newyear2006.wordpress.com/2018/08/12/beim-versuch-eine-libreoffice-erweiterung-hinzuzufgen-kommt-die-fehlermeldung-could-not-create-java-implementation-loader/

### Schritt 2: Java in LibreOffice aktivieren

Damit LibreOffice die Erweiterung ausführen kann, muss die Java-Laufzeitumgebung verknüpft werden:
1. Öffne **LibreOffice**.
2. Navigiere in der Menüleiste zu: `Extras` ▸ `Optionen` ▸ `LibreOffice` ▸ `Erweitert`. *(Unter macOS: `LibreOffice` ▸ `Einstellungen...`)*
3. Setze unter der Überschrift **„Java-Optionen“** ein Häkchen bei **„Eine Java-Laufzeitumgebung verwenden“**.
4. Wähle die installierte JRE aus der erscheinenden Liste aus.
   *(Sollte die Liste leer sein, klicke auf „Hinzufügen“ und wähle den Ordner deiner Java-Installation manuell aus.)*
5. Bestätige die Einstellungen mit `OK` und starte LibreOffice zur Sicherheit einmal neu.

### Schritt 3: Die Erweiterung installieren

1. Lade die aktuellste Version der Erweiterung (Dateiname: `PetanqueTurnierManager-vx.xx.oxt`) aus dem Bereich [Releases](https://github.com/michaelmassee/Petanque-Turnier-Manager/releases) herunter.
2. Doppelklicke auf die `.oxt`-Datei. LibreOffice öffnet automatisch den **Extension Manager** und fragt nach der Installation.
3. Bestätige die Installation und akzeptiere (falls nötig) die Lizenzbedingungen.
4. Schließe den Extension Manager. Die Installation ist nun abgeschlossen!

> **Update auf eine neue Version oder zurück zu einer alten:** siehe [Update und Version zurücksetzen](Update-und-Version-zuruecksetzen). Nicht kurz vor Turnierbeginn updaten!

Alternativ: [Offizielle Anleitung zum Installieren einer Extension](https://help.libreoffice.org/Common/Extension_Manager/de#So_installieren_Sie_eine_Extension)

---

## LibreOffice installieren

Falls noch kein LibreOffice installiert ist:

* **Windows:** https://de.libreoffice.org/download/libreoffice-fresh/
* **Linux/Ubuntu (aktuell via PPA):**
  ```bash
  sudo add-apt-repository ppa:libreoffice/ppa
  sudo apt-get update
  sudo apt-get install libreoffice libreoffice-l10n-de libreoffice-help-de
  ```
* **macOS:** https://de.libreoffice.org/download/libreoffice-fresh/

---

## Java in LibreOffice konfigurieren

Falls Java nicht automatisch erkannt wird:
**Extras → Optionen → LibreOffice → Erweitert → Java-Optionen**
Die installierte JRE/JDK auswählen und LibreOffice neu starten.
