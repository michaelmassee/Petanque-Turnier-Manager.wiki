# WhatsApp

Turnier-Inhalte (Teilnehmerliste, aktuelle Spielrunde, Rangliste, ein beliebiges Blatt oder eine
freie Zellauswahl) lassen sich direkt aus Calc heraus als Bild in einen WhatsApp-Chat posten —
ohne Umweg über Screenshot-Tools oder manuelles Fotografieren des Bildschirms.

## Warum?

Für viele Turniere existiert bereits eine eigene WhatsApp-Gruppe (Teilnehmer, Verein, Helfer).
Mit dieser Funktion lässt sich die aktuelle Teilnehmerliste, die nächste Spielrunde oder die
laufende Rangliste mit einem Klick direkt aus Calc in genau diese Gruppe posten.

**Wichtige Einschränkung:** Das Feature braucht eine bestehende Internetverbindung — die lokale
WhatsApp-Bridge verbindet sich über das Internet mit WhatsApp, sowohl beim einmaligen Login als
auch bei jedem einzelnen Post. Ist am Turnierort kein oder nur unzuverlässiges Internet
verfügbar (z. B. auf abgelegenen Boulodromes), lässt sich WhatsApp-Posting nicht nutzen. Alle
übrigen PTM-Funktionen (Turnierverwaltung, Auslosung, Ranglisten, Export) bleiben davon
unberührt und funktionieren weiterhin komplett offline.

## Video

[![PTM Update v5.37.0: Ergebnisse direkt per WhatsApp an Spieler & Gruppen senden](https://img.youtube.com/vi/_hkxscYmBhw/maxresdefault.jpg)](https://www.youtube.com/watch?v=_hkxscYmBhw)

## Installation

Ein separates Zusatzmodul ist nicht nötig — die Einrichtung erfolgt automatisch beim ersten
Gebrauch:

1. Beim ersten Klick auf **Login / QR-Code** (Optionsseite, siehe [Konfiguration](#konfiguration))
   oder beim ersten Versuch, etwas zu posten, erscheint der Dialog **„WhatsApp-Unterstützung
   einrichten"**:
   > Für WhatsApp wird ein lokales Zusatzmodul benötigt. Portable Node.js und die WhatsApp-Bridge
   > werden in `~/.petanqueturniermanager/whatsapp/` installiert. Jetzt einrichten?
2. Nach Bestätigung lädt PTM eine portable Node.js-Laufzeit herunter, prüft deren Prüfsumme und
   installiert anschließend die WhatsApp-Bridge (Node-Abhängigkeiten) — beides ausschließlich im
   Benutzerprofil, ohne Eingriff ins System. Der Status wird währenddessen live angezeigt
   (Download, Einrichtung, Bridge-Installation).
3. Danach startet PTM bei Bedarf automatisch einen lokalen Bridge-Prozess (nur auf `localhost`
   erreichbar, kein offener Netzwerkport nach außen).
4. Abschließend **Login / QR-Code** erneut klicken: Der QR-Code öffnet sich im Standardbrowser —
   mit dem Smartphone (WhatsApp → Verknüpfte Geräte → Gerät hinzufügen) scannen, fertig.

**Voraussetzungen:**
- Internetverbindung (Erstinstallation und laufender Betrieb)
- Windows, Linux oder macOS — dieselben Plattformen wie PTM selbst
- Kein separat zu installierendes Node.js nötig — PTM bringt eine eigene portable Version mit

Wird die Einrichtung im Dialog abgebrochen, bleibt WhatsApp-Posting schlicht deaktiviert; die
Einrichtung kann jederzeit erneut über **Login / QR-Code** gestartet werden.

## Manuelle Installation der Bridge

Schlägt die automatische Einrichtung fehl — typische Meldung: „Portable Node.js konnte nicht
installiert werden" bzw. „Verbindung zu https://nodejs.org/... fehlgeschlagen" — obwohl
`https://nodejs.org` im normalen Browser problemlos erreichbar ist, steckt die Ursache fast immer
**nicht** in einer fehlenden Internetverbindung, sondern in einer Eigenheit der Java-Laufzeit von
LibreOffice, die von der des Browsers abweicht: eine TLS-Zertifikatsprüfung, die dem
Browser-Truststore vertraut, aber nicht dem der JVM, ein IPv6-Pfad, der im Browser per
Happy-Eyeballs übersprungen wird, aber in Java hängen bleibt, oder ein HTTP/2-Verhalten, das an
CDN-Edges/Proxies anders reagiert als das des Browsers. PTM versucht seit Version 5.37.x, den
Download automatisch bis zu dreimal zu wiederholen — hilft das nicht, lässt sich Node.js und die
Bridge auch komplett manuell einrichten.

Es gibt drei Wege, in aufsteigender Reihenfolge des Aufwands:

### Weg A — vorhandenes System-Node.js nutzen (einfachster Weg)

PTM sucht beim Start automatisch nach einem `node`-Programm im `PATH` (Mindestversion 20), bevor
es überhaupt an einen Download denkt. Ist bereits ein Node.js installiert oder lässt sich eines
regulär nachinstallieren, ist damit nichts weiter zu tun:

1. Node.js ≥ 20 installieren — z. B. über den Installer von https://nodejs.org, den
   Paketmanager der Distribution (`apt install nodejs npm`, `dnf install nodejs`, …) oder `nvm`.
2. Prüfen, dass `node` in genau der Umgebung im `PATH` liegt, aus der LibreOffice gestartet wird:
   ```
   node --version
   ```
   in demselben Terminal ausführen, aus dem LibreOffice startet. Wird LibreOffice über ein
   Desktop-Icon gestartet, hat es unter Umständen einen minimalen `PATH` ohne die
   Shell-Profil-Ergänzungen (`.bashrc`/`.profile`) — im Zweifel LibreOffice testweise direkt aus
   einem Terminal starten (`soffice` bzw. `soffice.exe`).
3. **Login / QR-Code** in der PTM-Optionsseite erneut klicken. PTM findet das System-Node.js
   automatisch, kein Download nötig.

### Weg B — portables Node.js manuell platzieren

Ohne System-Node.js lässt sich exakt das Archiv, das PTM sonst automatisch herunterlädt, auch von
Hand besorgen und an die erwartete Stelle legen:

1. Die von PTM erwartete Node-Version steht im Logfile (Meldung „Portable Node.js konnte nicht
   installiert werden: …node-v**22.22.2**-…") bzw. lässt sich im Zweifel direkt bei
   https://nodejs.org/dist/ nachsehen (aktueller PTM-Standard: `22.22.2`, LTS-Zweig).
2. Passendes Archiv unter `https://nodejs.org/dist/v<VERSION>/` herunterladen:

   | Plattform | Dateiname |
   |---|---|
   | Linux x64 | `node-v<VERSION>-linux-x64.tar.xz` |
   | Linux arm64 | `node-v<VERSION>-linux-arm64.tar.xz` |
   | macOS Intel | `node-v<VERSION>-darwin-x64.tar.gz` |
   | macOS Apple Silicon | `node-v<VERSION>-darwin-arm64.tar.gz` |
   | Windows x64 | `node-v<VERSION>-win-x64.zip` |

3. Archiv entpacken und den entstandenen Ordner (z. B. `node-v22.22.2-linux-x64`) **komplett,
   unverändert** verschieben nach:
   - Linux/macOS: `~/.petanqueturniermanager/whatsapp/runtime/`
   - Windows: `%APPDATA%\PetanqueTurnierManager\whatsapp\runtime\`

   Ergebnis muss z. B. so aussehen: `~/.petanqueturniermanager/whatsapp/runtime/node-v22.22.2-linux-x64/bin/node`
   (Windows: `...\node-v22.22.2-win-x64\node.exe`).
4. **Login / QR-Code** erneut klicken — PTM erkennt das vorhandene Node.js in diesem Verzeichnis
   und überspringt Download und Prüfsummenprüfung komplett.

### Weg C — Node-Pfad explizit vorgeben

Statt der festen Verzeichnisstruktur aus Weg B lässt sich auch ein beliebiger, bereits
vorhandener Node-Pfad direkt vorgeben:

- Umgebungsvariable `PTM_WHATSAPP_NODE=/pfad/zu/node` setzen, bevor LibreOffice gestartet wird,
  oder
- JVM-Systemeigenschaft `ptm.whatsapp.node.path=/pfad/zu/node` (z. B. über die
  LibreOffice-Java-Startoptionen unter Extras → Optionen → LibreOffice → Erweitert →
  „Java-Startparameter zur Klassenpfad-Verwendung").

### Falls zusätzlich die Bridge-Abhängigkeiten fehlschlagen

Node.js allein reicht nicht — anschließend installiert PTM per `npm ci` noch die
JavaScript-Abhängigkeiten der Bridge (Zugriff auf `registry.npmjs.org`, unabhängig vom
Node-Download). PTM installiert dabei zuerst in den Nebenordner `bridge-neu` und übernimmt ihn erst
nach Erfolg als `bridge`. Schlägt auch das fehl:

1. Sicherstellen, dass der Nebenordner existiert (wird beim fehlgeschlagenen Versuch automatisch
   angelegt und bleibt dann liegen): `~/.petanqueturniermanager/whatsapp/bridge-neu/`
   (Windows: `%APPDATA%\PetanqueTurnierManager\whatsapp\bridge-neu\`).
2. Manuell im Terminal in diesen Ordner wechseln und ausführen:
   ```
   npm ci --omit=dev
   ```
   (mit dem `npm`, das neben dem in Weg A/B/C verwendeten `node` liegt, bzw. dem System-`npm`,
   falls im `PATH`).
3. **Login / QR-Code** erneut klicken — PTM erkennt die fertig installierten `node_modules`,
   übernimmt den Ordner und überspringt die eigene Installation.

### Aktualisierung der Bridge

Bringt eine neue PTM-Version geänderte Bridge-Abhängigkeiten mit (z. B. eine neue Version der
WhatsApp-Bibliothek), installiert PTM die Bridge beim nächsten Login oder Post automatisch neu
(Statuszeile bzw. Meldungsfenster: „WhatsApp-Bridge wird aktualisiert…“). Eine noch laufende ältere
Bridge wird dafür beendet, die WhatsApp-Anmeldung bleibt erhalten. Klappt die Neuinstallation nicht
(z. B. ohne Internet), arbeitet PTM mit der bisherigen Bridge weiter und versucht es beim nächsten
Mal erneut.

## Konfiguration

Erreichbar über **Extras → Optionen → PétTurnMngr → WhatsApp-Chats für Turnier-Posts**.

### Chat-Liste

| Element | Beschreibung |
|---|---|
| Liste der Chats | Zeigt alle konfigurierten WhatsApp-Chats (Name, Typ, ggf. Favorit-Markierung) |
| Hinzufügen | Fügt Chats hinzu, die über **Chats aktualisieren** aus der Bridge geladen wurden |
| Bearbeiten | Bearbeitet den ausgewählten Chat-Eintrag |
| Klonen | Legt eine Kopie des ausgewählten Chat-Eintrags an |
| Löschen | Entfernt den ausgewählten Chat-Eintrag aus der Liste |
| Favorit | Markiert den ausgewählten Chat als Favorit |
| Login / QR-Code | Startet die WhatsApp-Bridge (inkl. Erstinstallation falls nötig) und zeigt bei Bedarf den QR-Code zum Verbinden des WhatsApp-Kontos |
| Chats aktualisieren | Lädt die aktuelle Chat-Liste aus dem verbundenen WhatsApp-Konto und gleicht sie mit der lokalen Liste ab |
| Status-Zeile | Zeigt den aktuellen Bridge-/Verbindungsstatus, z. B. „Bereit. Login starten oder Chats aktualisieren.", „WhatsApp verbunden.", „WhatsApp nicht verbunden: …" |

### Favoriten

Sind ein oder mehrere Chats als **Favorit** markiert, zeigt der Chat-Auswahl-Dialog beim Posten
(siehe unten) ausschließlich die favorisierten Chats zur Auswahl an. Ist kein Favorit gesetzt,
stehen alle konfigurierten Chats zur Auswahl. Praktisch, um z. B. aus vielen bekannten Chats
gezielt nur die für Turnier-Posts relevante Gruppe anzubieten.

### Chat-Auswahl-Dialog (beim Posten)

Beim Klick auf eine der Post-Aktionen (siehe [Funktionen](#funktionen)) erscheint der Dialog
**„WhatsApp-Chat auswählen"**:

| Element | Beschreibung |
|---|---|
| Zielchat | Auswahl aus den Favoriten (bzw. allen Chats, falls keine Favoriten gesetzt sind) |
| Kopf-/Fußzeile einschließen | Checkbox, standardmäßig **aus**; bestimmt, ob die im Turnier konfigurierten Kopf-/Fußzeilentexte (siehe [Konfiguration](Konfiguration), Abschnitt „Kopf- und Fußzeilen") im geposteten Bild mit erscheinen |

Die zuletzt getroffene Auswahl (Chat + Kopf-/Fußzeile-Einstellung) wird pro Dokument gemerkt und
beim nächsten Post vorausgewählt. Ein Klick auf **Abbrechen** bricht den Post-Vorgang ohne
Fehlermeldung ab.

## Funktionen

Alle Aktionen sind sowohl über das Menü **PétTurnMngr → WhatsApp** als auch über die
WhatsApp-Toolbar erreichbar. Jede Aktion rendert den jeweiligen Inhalt als Bild (PNG, exakt auf
den tatsächlichen Inhalt zugeschnitten) und öffnet danach den Chat-Auswahl-Dialog.

### Teilnehmerliste posten

Postet die aktuelle Teilnehmerliste (Meldeliste) des Turniers.

### Aktuelle Spielrunde posten

Postet die aktuell laufende Spielrunde. Je nach Turniersystem heißt die Aktion im Post-Titel
unterschiedlich: bei **Jeder gegen Jeden**, **Liga** und **Trip-Tête** erscheint sie als
„Spielplan", bei **K.-o.-System** als „Turnierbaum", bei den übrigen Systemen als „Aktuelle
Spielrunde".

### Rangliste posten

Postet die aktuelle Rangliste. Vor dem Rendern wird die Rangliste bei Bedarf automatisch neu
berechnet, damit der Post immer den aktuellen Stand zeigt.

### Aktuelles Blatt posten

Postet das gerade aktive Tabellenblatt (das im Dokument sichtbare Blatt), unabhängig vom
Turniersystem — praktisch für Blätter, die keine eigene Post-Aktion haben.

### Selektion posten

Postet nur den aktuell markierten Zellbereich des aktiven Blatts. Voraussetzungen:
- Es muss vor dem Klick eine Zellauswahl bestehen (`whatsapp.post.fehler.keine.selektion`, falls
  nicht).
- Es wird nur ein einzelner, zusammenhängender Bereich unterstützt — eine Mehrfachauswahl
  (mehrere getrennte Bereiche mit gedrückter Strg-Taste) führt zu einer Fehlermeldung
  (`whatsapp.post.fehler.mehrfachselektion`).

### Gemeinsame Voraussetzungen aller Aktionen

- Es muss mindestens ein WhatsApp-Chat konfiguriert sein (siehe [Konfiguration](#konfiguration)).
- Das jeweilige Blatt muss für das Turnier bereits erzeugt worden sein — bei Teilnehmerliste,
  Spielrunde und Rangliste wird das zugehörige Blatt automatisch gesucht; existiert es noch
  nicht, erscheint ein Hinweis, es zunächst über das PétTurnMngr-Menü anzulegen.

## Status in der Sidebar

Ab Version 5.40.52 zeigt das Panel **PTM Info** der [Sidebar](Sidebar) den Zustand der
WhatsApp-Verbindung (verbunden, Anmeldung nötig, abgelehnt, nicht gestartet …), sobald
WhatsApp-Chats konfiguriert sind. Details und alle Zustände: [Sidebar › WhatsApp-Zeile](Sidebar#panel-1--ptm-info).

## Fehlerbehandlung

| Meldung | Ursache | Lösung |
|---|---|---|
| „WhatsApp ist noch nicht verbunden (Status: …). Bitte unter Extras > Optionen > PétTurnMngr > WhatsApp-Chats auf „Login / QR-Code" klicken und anmelden." | Die Bridge läuft (noch) nicht oder das WhatsApp-Konto ist nicht verbunden | Optionsseite öffnen, **Login / QR-Code** klicken und den QR-Code erneut scannen |
| „Es sind noch keine WhatsApp-Chats konfiguriert. Bitte unter Extras > Optionen > PétTurnMngr > WhatsApp-Chats einrichten." | Die Chat-Liste ist leer | Auf der Optionsseite **Chats aktualisieren** klicken (lädt Chats aus dem verbundenen Konto) und mindestens einen Chat mit **Hinzufügen** übernehmen |
| „{Blattname}" wurde für dieses Turnier noch nicht erzeugt. Bitte zuerst über das PétTurnMngr-Menü anlegen und dann erneut versuchen." | Das für die Aktion benötigte Blatt (z. B. Rangliste) existiert im Dokument noch nicht | Das Blatt zunächst regulär über das PétTurnMngr-Menü erzeugen, dann die Post-Aktion erneut ausführen |
| „Bitte zuerst Zellen markieren, die gepostet werden sollen." | **Selektion posten** wurde ohne aktive Zellauswahl aufgerufen | Gewünschten Zellbereich markieren, dann erneut posten |
| „Mehrfachauswahl wird nicht unterstützt. Bitte einen einzelnen zusammenhängenden Bereich auswählen." | Bei **Selektion posten** war mehr als ein getrennter Bereich markiert | Nur einen zusammenhängenden Bereich markieren |
| WhatsApp-Bridge-Prozess startet nicht / bricht ab | Häufig ein blockierter Port, eine unterbrochene Erstinstallation oder fehlende Internetverbindung | LibreOffice neu starten und erneut versuchen; bei dauerhaftem Fehler das Verzeichnis `~/.petanqueturniermanager/whatsapp/` löschen, damit die Einrichtung beim nächsten Login-Versuch neu durchläuft |
| „Portable Node.js konnte nicht installiert werden" / „Verbindung zu https://nodejs.org/... fehlgeschlagen" trotz erreichbarem nodejs.org im Browser | JVM-spezifisches Netzwerkproblem (TLS-Truststore, IPv6, HTTP/2-Interop) statt echtem Verbindungsausfall | Siehe [Manuelle Installation der Bridge](#manuelle-installation-der-bridge) — Node.js manuell bereitstellen (System-Node.js oder portables Archiv); PTM wiederholt einen fehlgeschlagenen Download seit Version 5.37.25 zusätzlich automatisch bis zu dreimal |
| „WhatsApp-Bridge-Abhängigkeiten konnten nicht installiert werden (Exit-Code 127)" mit `/usr/bin/env: »node«: Datei oder Verzeichnis nicht gefunden` — obwohl Node.js und die Bridge-Dateien laut Log erfolgreich heruntergeladen wurden | **Bekannter, seit Version 5.37.25 behobener Bug:** `npm` ruft intern `node` über das Shebang `#!/usr/bin/env node` auf; `env` sucht dabei über `PATH`, nicht relativ zum npm-Skript. Das portable Node-Verzeichnis fehlte im `PATH` des `npm install`-Prozesses | Auf Version 5.37.25 oder neuer aktualisieren (siehe [Installation](Installation)) und **Login / QR-Code** erneut klicken — kein manueller Eingriff mehr nötig |
| „WhatsApp hat die Verbindung abgelehnt (405)“ bzw. ältere Meldung „WhatsApp nicht verbunden: disconnected:405“ | WhatsApp lehnt die Version der Bridge ab. Bis PTM 5.40.50 meldete sich die Bridge mit einer fest eingebauten WhatsApp-Version, die WhatsApp inzwischen nicht mehr akzeptiert ([#45](https://github.com/michaelmassee/Petanque-Turnier-Manager/issues/45)) | Auf PTM 5.40.51 oder neuer aktualisieren und **Login / QR-Code** klicken — die Bridge wird automatisch aktualisiert, ab dann fragt sie die aktuelle WhatsApp-Version bei jedem Start selbst ab |
| Empfänger sehen statt des Posts „Es wird auf diese Nachricht gewartet. Das kann einen Moment dauern.“ | Das Handy des Empfängers konnte die verschlüsselte Nachricht nicht sofort entschlüsseln und fordert sie bei der Bridge erneut an. Bis PTM 5.40.51 konnte die Bridge solche Nachfragen nur wenige Minuten und nur bis zur nächsten Neuverbindung beantworten | Auf PTM 5.40.52 oder neuer aktualisieren. Die Bridge merkt sich gesendete Nachrichten dann bis zu 7 Tage (auch über einen Neustart hinweg) und liefert sie bei Nachfrage nach. Gilt für neue Posts — bereits hängende Nachrichten lassen sich nicht nachliefern, dann den Post einfach wiederholen |
| Setup-Dialog wurde abgebrochen | Der Einrichtungsdialog wurde mit „Nein" beantwortet | **Login / QR-Code** erneut klicken und den Dialog diesmal bestätigen |

Alle Post-Vorgänge protokollieren Fehler zusätzlich im PTM-Logfile (siehe
[Konfiguration → Log-Level](Konfiguration#globale-plugin-einstellungen)) — bei unklaren Fehlern
hilft ein Blick dorthin.

Ab Version 5.40.52 schreibt auch die WhatsApp-Bridge selbst Warnungen ins PTM-Logfile (sichtbar bei
Log-Level „debug“). Dort steht z. B. „Nachricht … für einen Empfänger erneut bereitgestellt“, wenn ein
Handy eine Nachricht nachgefordert hat und die Bridge sie liefern konnte.

## Siehe auch

- [Konfiguration](Konfiguration) — globale Plugin-Einstellungen und Kopf-/Fußzeilen-Texte
- [Webserver](Webserver) — alternativer Weg, Turnierdaten öffentlich zugänglich zu machen (statt
  aktiv zu posten)
