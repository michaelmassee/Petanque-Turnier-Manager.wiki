# PetanqueTurnierManager.properties

> **Hinweis:** Diese Datei ist inzwischen nur noch ein **Legacy-Fallback**. Primär speichert PTM
> die globalen Plugin-Einstellungen in der LibreOffice-Benutzerkonfiguration (LO-Benutzerprofil),
> bearbeitbar über **Extras → Optionen → PétTurnMngr → Plugin Konfiguration** – siehe
> [Konfiguration](Konfiguration#globale-plugin-einstellungen). Diese Datei wird nur noch verwendet,
> wenn die LibreOffice-Konfiguration ausnahmsweise nicht verfügbar ist. Ein bereits vorhandener
> Altbestand aus dieser Datei wird beim ersten Start nach einem Update einmalig automatisch in die
> LibreOffice-Konfiguration übernommen; danach wird die Datei nicht mehr aktiv gepflegt.

Die Datei `PetanqueTurnierManager.properties` liegt im Heimatverzeichnis des Benutzers und gilt
(sofern als Fallback aktiv) für alle PTM-Dokumente, die mit diesem Benutzerkonto geöffnet werden.
Sie kann direkt als Textdatei bearbeitet werden, was aber im Regelfall nicht nötig ist.

## Allgemeine Einstellungen

| Name | Werte | Beschreibung |
|---|---|---|
| `loglevel` | leer / `error` / `warn` / `info` / `debug` / `trace` | Protokollierungstiefe. Leer entspricht `info`. |
| `backup` | `true` / `false` | Erstellt vor wichtigen Aktionen eine Sicherungskopie im Dokumentverzeichnis. |
| `autosave` | `true` / `false` | Speichert das Calc-Dokument nach Plugin-Aktionen automatisch. |
| `newversioncheck` | `true` / `false` | Dev-Option „Neue-Version-Prüfung immer aktiv". Nicht mehr über die Options-UI erreichbar (Checkbox entfernt), nur noch per System-Property `-Dde.petanqueturniermanager.newVersionCheck=true` erzwingbar. |
| `auto.update.dialog.beim.start` | `true` / `false` | Beim Start automatisch auf neue Version prüfen und bei Verfügbarkeit den Update-Dialog anzeigen. Standard: aktiv. |
| `prozessbox.automatisch.anzeigen` | `true` / `false` | Prozessfenster bei längeren Aktionen automatisch anzeigen. Standard: aktiv. |
| `prozessbox.automatisch.schliessen` | `true` / `false` | Prozessfenster nach erfolgreicher Aktion automatisch schließen. Standard: aktiv. |
| `performance.logging` | `true` / `false` | Zusätzliche Laufzeitmessungen protokollieren. |
| `startup.turnier.modus` | Turniersystem-ID | Optionaler Startmodus für interne/automatisierte Abläufe. |
| `mein.verein` | Vereinsname | „Mein Verein“ aus der Spieler-Datenbank (bereinigter Name, Schreibweise der DB). Leer = kein Verein. Bearbeitbar unter **Extras → Optionen → PétTurnMngr → Mein Verein**. |
| `mein.verein.spielfuehrer.ordner` | Ordnerpfad | Startordner der Auswahl beim Erstellen und Einlesen der Spielführer-Dateien (Training). Leer = Standard der Dateiauswahl. |

## Webserver und Anzeige

Diese Werte werden normalerweise über die entsprechenden Optionsseiten gepflegt und müssen nicht
manuell bearbeitet werden. Composite Views selbst werden inzwischen primär als JSON-Struktur in der
LibreOffice-Konfiguration gespeichert (siehe [Composite-Views](Composite-Views)); die
`webserver_composite_*`-Schlüssel hier existieren nur noch für den Legacy-Fallback-Pfad.

| Name | Werte | Beschreibung |
|---|---|---|
| `webserver_aktiv` | `true` / `false` | Merkt, ob der Webserver zuletzt aktiv war. |
| `webserver_composite_ports` | Portliste | Konfigurierte Ports für zusammengesetzte Webansichten (Legacy-Fallback). |
| `webserver_composite_*` | intern | Name, Zoom, Layout, Panels und Ausrichtung je Webansicht (Legacy-Fallback). |
| `startseite_port` | Portnummer | Port der Turnier-Startseite, Standard `9200`. |
| `startseite_aktiv` | `true` / `false` | Turnier-Startseite aktivieren. |
| `startseite_zoom` | Prozentwert | Zoom der Turnier-Startseite. |

## Beispiel

```properties
loglevel=debug
backup=true
autosave=true
prozessbox.automatisch.anzeigen=true
prozessbox.automatisch.schliessen=true
performance.logging=false
```

## Hinweise

- Boolean-Werte werden als `true` oder `false` gespeichert.
- Unbekannte oder veraltete Schlüssel (z. B. von einem früheren, inzwischen entfernten globalen
  Timer-Feature) werden beim Start automatisch bereinigt.
- Turnierspezifische Einstellungen gehören nicht in diese Datei, sondern in das Konfigurationsblatt des jeweiligen Turnierdokuments.
