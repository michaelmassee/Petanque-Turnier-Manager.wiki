# Webserver – Live-Anzeige im Browser

Der integrierte Webserver ermöglicht die Live-Anzeige von Turnierdaten in einem beliebigen Webbrowser – ideal für Anzeigetafeln, Projektoren oder Zuschauer-Displays. Nach dem Starten überträgt der Server Tabellenänderungen automatisch und in Echtzeit an alle verbundenen Browser.

---

## Übersicht

| Eigenschaft | Beschreibung |
|---|---|
| Protokoll | HTTP + Server-Sent Events (SSE) |
| Gleichzeitige Ports | Unbegrenzt (je Port ein eigenes Sheet) |
| Browser-Unterstützung | Alle modernen Browser (Chrome, Firefox, Safari, Edge) |
| Netzwerk | Lokal oder im LAN/WLAN erreichbar |
| Aktualisierung | Automatisch bei jeder Berechnung – kein Reload nötig |

---

## Schnellstart

1. Turnier-Dokument öffnen und mindestens eine Spielrunde bzw. Rangliste erstellen
2. **PétTurnMngr → Webserver → Konfiguration...** öffnen
3. Port und Tabellentyp einstellen, **Hinzufügen** klicken
4. Dialog schließen
5. **PétTurnMngr → Webserver → Web-Server starten**
6. **PétTurnMngr → Webserver → URL 1** – öffnet die Anzeige direkt im Browser

---

## Konfiguration

Der Konfigurationsdialog ist über **PétTurnMngr → Webserver → Konfiguration...** erreichbar.

### Port-Einstellungen (pro Port)

| Einstellung | Werte | Standard | Beschreibung |
|---|---|---|---|
| Port | 1 – 65535 | 9000 | TCP-Port des HTTP-Servers |
| Tabellentyp | siehe unten | `SPIELTAG_RANGLISTE` | Welches Sheet angezeigt wird |
| Zoom | 10 – 500 % | 100 % | Darstellungsgröße im Browser |
| Zentrieren | Ja / Nein | Nein | Tabelle horizontal zentrieren |

### Globale Einstellungen

| Einstellung | Beschreibung |
|---|---|
| Seitenname in Kopfzeile anzeigen | Zeigt den Sheetnamen zusätzlich im Kopfbereich an |

---

## Tabellentypen

| Schlüssel | Beschreibung |
|---|---|
| `SPIELTAG_RANGLISTE` | Aktuellste Spieltag-Rangliste (Supermêlée) – **Standard** |
| `SPIELTAG_TEILNEHMER` | Teilnehmerliste des aktiven Spieltags (Supermêlée) |
| `SPIELTAG_AKTUELLE_SPIELRUNDE` | Aktuelle Supermêlée Spielrunde |
| `SUPERMELEE_ENDRANGLISTE` | Supermêlée Endrangliste |
| `SCHWEIZER_RANGLISTE` | Schweizer System – Rangliste |
| `SCHWEIZER_SPIELRUNDE` | Schweizer System – aktuellste Spielrunde |
| `SCHWEIZER_AKTUELLE_SPIELRUNDE` | Schweizer System – laufende Spielrunde |
| `TEILNEHMER` | Meldeliste / Teilnehmerliste (alle Systeme außer Supermêlée) |
| `JGJ_RANGLISTE` | Jeder-gegen-Jeden – Rangliste |
| `LIGA_RANGLISTE` | Liga – Rangliste |

---

## Menü-Referenz

Das Webserver-Menü ist unter **PétTurnMngr → Webserver** zu finden:

| Menüpunkt | Beschreibung |
|---|---|
| Konfiguration... | Ports, Tabellentypen und Anzeigeoptionen einstellen |
| Web-Server starten | Alle konfigurierten Ports starten |
| Web-Server stoppen | Alle laufenden Server beenden |
| URL 1 – URL 10 | Direktzugriff: öffnet die jeweilige Server-URL im Browser |

Die URL-Einträge werden dynamisch befüllt und zeigen Port und Sheetname an (z. B. `http://hostname:9000 – Spielrunde 3`). Nicht belegte Slots sind ausgegraut.

---

## Live-Aktualisierung

Der Browser verbindet sich einmalig über eine SSE-Verbindung (Server-Sent Events) und empfängt danach alle Änderungen automatisch:

- **Erster Aufruf:** Vollständiger Tabelleninhalt wird übertragen
- **Jede Berechnung:** Nur geänderte Zellen werden nachgeliefert (Delta-Update)
- **Verbindungsabbruch:** Browser verbindet sich automatisch neu (Retry alle 30 Sekunden) und erhält sofort den aktuellen Vollzustand

Es ist kein manuelles Neuladen der Seite notwendig.

---

## Tipps

### Mehrere Ports gleichzeitig

Für Turniere mit Projektor und separatem Anzeigebildschirm können z. B. zwei Ports konfiguriert werden:

| Port | Tabellentyp | Zweck |
|---|---|---|
| 9000 | `SPIELTAG_RANGLISTE` | Anzeigebildschirm – Rangliste |
| 9001 | `SPIELTAG_AKTUELLE_SPIELRUNDE` | Projektor – laufende Paarungen |

### Netzwerk-URL ermitteln

Der Server ist unter der IP-Adresse des Rechners im lokalen Netzwerk erreichbar. Die genaue URL wird im Menü unter **URL 1** bis **URL 10** angezeigt.

Beispiel: `http://192.168.1.42:9000`

### Zoom für Projektor

Für große Bildschirme empfiehlt sich ein Zoom-Wert von 150 – 200 %, damit die Tabelle auch aus größerer Entfernung gut lesbar ist.

### Verbindung über Mobilgerät

Solange Laptop und Mobilgerät im selben WLAN sind, kann die Anzeige auch auf einem Smartphone oder Tablet geöffnet werden – einfach die Netzwerk-URL eingeben.

---

## Erweiterte Anzeigen

Für Ansichten mit mehreren Inhalten pro Seite (z. B. Rangliste + laufende Spielrunde + Timer
nebeneinander) siehe [Composite Views](Composite-Views). Für dauerhaft stabile URLs, die auch bei
Portwechseln gleich bleiben (praktisch für fest verkabelte Anzeigebildschirme), siehe
[Webserver-Regie](Webserver-Regie). Für eine öffentliche Willkommensseite mit Turnierlogo und
Live-Teilnehmerzahl siehe [Turnier-Startseite](Turnier-Startseite).
