# Turnier-Startseite

## Was ist die Turnier-Startseite?

Die Turnier-Startseite ist eine eigene, öffentliche Webseite (eigener HTTP-Port) mit
Turnierlogo, Turniername/-beschreibung und einer live aktualisierten Teilnehmer-/Checkin-Anzahl –
gedacht als Willkommens- bzw. Info-Bildschirm am Turnierort, unabhängig von den einzelnen
Ranglisten-/Spielrunden-Anzeigen des normalen [Webservers](Webserver).

Sie kann außerdem als Quelle in der [Webserver-Regie](Webserver-Regie) und als Panel-Typ
„Turnierstartseite" in einem [Composite View](Composite-Views) verwendet werden.

## Konfigurieren

**PétTurnMngr → Konfiguration → Turnier Startseite** öffnet den Konfigurationsdialog:

| Feld | Beschreibung |
|---|---|
| Beim Webserver-Start automatisch aktivieren | Startet die Startseite automatisch mit, sobald der Webserver gestartet wird |
| Checkin-Listen anzeigen (angemeldet/Checkin) | Zeigt auf der Startseite die Anzahl angemeldeter und eingecheckter Teilnehmer |
| Port | TCP-Port der Startseite (1–65535) |
| Zoom | Darstellungsgröße |
| Turnierlogo | Bild-URL oder lokale Bilddatei (png, jpg, gif, svg, webp); über „…" per Dateiauswahl wählbar |
| Turnierbeschreibung | Freitext, der auf der Startseite angezeigt wird |
| Animation der Beschreibung | Keine, Einblenden, Einschieben, Schreibmaschine, Laufschrift, Pulsieren, Blinken, Zoom, Welle, Leuchten, Kippen, Springen oder Drehen |
| Textfarbe der Beschreibung | Farbe des Beschreibungstexts |

Port und Aktiv-Status gelten pro Rechner (LibreOffice-Konfiguration); Logo-URL und
Turnierbeschreibung werden im Turnierdokument gespeichert (Dokumenteigenschaften) und reisen so
mit der Datei mit.

## Bedienung in der Praxis

1. **PétTurnMngr → Konfiguration → Turnier Startseite** öffnen und Logo, Turnierbeschreibung
   sowie Port festlegen.
2. „Beim Webserver-Start automatisch aktivieren" einschalten, oder die Startseite separat starten.
3. **PétTurnMngr → Webserver → Web-Server starten** ausführen.
4. Die Startseite ist unter `http://host:<Port>/` erreichbar und aktualisiert die
   Teilnehmer-/Checkin-Anzahl automatisch bei Änderungen im Dokument.
