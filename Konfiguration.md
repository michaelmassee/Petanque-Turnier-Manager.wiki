# Konfiguration

## Globale Plugin-Einstellungen

Die globalen Einstellungen werden in der Datei `~/.petanqueTurnierManager.properties` gespeichert (Heimatverzeichnis des Benutzers).

| Property | Werte | Beschreibung |
|---|---|---|
| `loglevel` | `""` / `"info"` / `"debug"` | Protokollierungstiefe |
| `backup` | `true` / `false` | Backup vor wichtigen Aktionen erstellen |
| `autosave` | `true` / `false` | Automatisch speichern nach jeder Aktion |
| `newversioncheck` | `true` / `false` | Neue-Version-Prüfung immer aktiv (für Entwickler) |

Diese Datei kann auch über das Menü **PétTurnMngr → Info → Plugin Konfiguration** bearbeitet werden.

---

## Konfigurationsmenü

Das Konfigurationsmenü ist über **PétTurnMngr → Konfiguration** erreichbar:

| Menüpunkt | Beschreibung |
|---|---|
| Turnier | Turnierspezifische Optionen (je nach Turniersystem) |
| Kopf-/Fußzeilen | Kopf- und Fußzeilentexte konfigurieren |
| Farben | Hintergrundfarben der Tabellen anpassen |
| Update Dokument Plugin-Version | Versionsstempel im Dokument aktualisieren |

---

## Allgemeine Optionen (alle Turniersysteme)

### Farben

| Option | Beschreibung |
|---|---|
| Meldeliste Hintergrund Gerade | Hintergrundfarbe der geraden Datenzeilen in der Meldeliste |
| Meldeliste Hintergrund Ungerade | Hintergrundfarbe der ungeraden Datenzeilen in der Meldeliste |
| Meldeliste Header | Hintergrundfarbe der Kopfzeile in der Meldeliste |
| Rangliste Hintergrund Gerade | Hintergrundfarbe der geraden Zeilen in der Rangliste |
| Rangliste Hintergrund Ungerade | Hintergrundfarbe der ungeraden Zeilen in der Rangliste |
| Rangliste Header | Hintergrundfarbe der Kopfzeile in der Rangliste |
| Spielrunde Hintergrund Gerade | Hintergrundfarbe der geraden Zeilen in der Spielrunde |
| Spielrunde Hintergrund Ungerade | Hintergrundfarbe der ungeraden Zeilen in der Spielrunde |
| Spielrunde Header | Hintergrundfarbe der Kopfzeile in der Spielrunde |

### Weitere Optionen

| Option | Typ | Beschreibung |
|---|---|---|
| Zeige Arbeitsspalten | Boolean | Interne Hilfsspalten einblenden (für Debugging) |
| Fußzeile links | Text | Linker Fußzeilentext (auf allen Blättern) |
| Fußzeile mitte | Text | Mittlerer Fußzeilentext |

---

## Info-Menü

Das Info-Menü ist über **PétTurnMngr → Info** erreichbar:

| Menüpunkt | Beschreibung |
|---|---|
| Release-Infos | Versionsinformationen und Änderungsprotokoll anzeigen |
| Plugin herunterladen | Neue Version vom GitHub herunterladen |
| Neueste Version direkt installieren | Plugin direkt aktualisieren (ohne Browser) |
| Logfile anzeigen | Logdatei in einem Textfenster anzeigen |
| Plugin Konfiguration | `~/.petanqueTurnierManager.properties` bearbeiten |
| Protokoll-Fenster anzeigen | Prozessausgabe-Fenster (ProcessBox) öffnen |

---

## Verarbeitung abbrechen

Über **PétTurnMngr → Verarbeitung abbrechen** kann eine laufende Operation unterbrochen werden. Dieser Menüpunkt ist nur während einer aktiven Operation verfügbar.
