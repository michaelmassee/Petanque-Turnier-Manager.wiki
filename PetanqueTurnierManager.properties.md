# PetanqueTurnierManager.properties

Die Datei `PetanqueTurnierManager.properties` enthält globale Benutzereinstellungen des Plugins. Sie liegt im Heimatverzeichnis des Benutzers und gilt für alle PTM-Dokumente, die mit diesem Benutzerkonto geöffnet werden.

Die Datei kann direkt bearbeitet werden, komfortabler ist aber **PétTurnMngr → Info → Plugin Konfiguration**. Änderungen werden beim Speichern des Dialogs in die Properties-Datei geschrieben.

## Allgemeine Einstellungen

| Name | Werte | Beschreibung |
|---|---|---|
| `loglevel` | leer / `info` / `debug` | Protokollierungstiefe. Leer verwendet die Standardkonfiguration. |
| `backup` | `true` / `false` | Erstellt vor wichtigen Aktionen eine Sicherungskopie im Dokumentverzeichnis. |
| `autosave` | `true` / `false` | Speichert das Calc-Dokument nach Plugin-Aktionen automatisch. |
| `newversioncheck` | `true` / `false` | Aktiviert die Prüfung auf neue Versionen. |
| `prozessbox.automatisch.anzeigen` | `true` / `false` | Prozessfenster bei längeren Aktionen automatisch anzeigen. |
| `prozessbox.automatisch.schliessen` | `true` / `false` | Prozessfenster nach erfolgreicher Aktion automatisch schließen. |
| `performance.logging` | `true` / `false` | Zusätzliche Laufzeitmessungen protokollieren. |
| `startup.turnier.modus` | Turniersystem-ID | Optionaler Startmodus für interne/automatisierte Abläufe. |

## Webserver und Anzeige

Diese Werte werden normalerweise über den Webserver-Dialog gepflegt und müssen nicht manuell bearbeitet werden.

| Name | Werte | Beschreibung |
|---|---|---|
| `webserver_aktiv` | `true` / `false` | Merkt, ob der Webserver zuletzt aktiv war. |
| `webserver_composite_ports` | Portliste | Konfigurierte Ports für zusammengesetzte Webansichten. |
| `webserver_composite_*` | intern | Name, Zoom, Layout, Panels und Ausrichtung je Webansicht. |
| `startseite_port` | Portnummer | Port der Turnier-Startseite, Standard `9200`. |
| `startseite_aktiv` | `true` / `false` | Turnier-Startseite aktivieren. |
| `startseite_zoom` | Prozentwert | Zoom der Turnier-Startseite. |

## Timer

| Name | Werte | Beschreibung |
|---|---|---|
| `timer_letzte_dauer` | Sekunden/Minutenwert | Zuletzt verwendete Timerdauer. |
| `timer_letzter_port` | Portnummer | Zuletzt verwendeter Timer-Port. |
| `timer_letzte_bezeichnung` | Text | Zuletzt verwendete Timer-Bezeichnung. |
| `timer_hintergrundfarbe` | Farbwert | Hintergrundfarbe der Timer-Anzeige. |

## Beispiel

```properties
loglevel=debug
backup=true
autosave=true
newversioncheck=true
prozessbox.automatisch.anzeigen=true
prozessbox.automatisch.schliessen=true
performance.logging=false
```

## Hinweise

- Boolean-Werte werden als `true` oder `false` gespeichert.
- Unbekannte oder veraltete Webserver-Schlüssel werden beim Start teilweise automatisch migriert oder bereinigt.
- Turnierspezifische Einstellungen gehören nicht in diese Datei, sondern in das Konfigurationsblatt des jeweiligen Turnierdokuments.
