# Liga

## Grundkonzept

Das Liga-System verwendet feste Teams und einen **vorab generierten Spielplan** (Rundenspielplan). Jedes Team spielt gegen jedes andere Team in einem festgelegten Modus.

- Feste Teams über das gesamte Turnier
- Spielplan wird vor dem Turnier komplett generiert
- Unterstützt Gruppen (mehrere Ligen)
- HTML- und PDF-Export der Rangliste

## Auswertungskriterien

1. **Siege** (Anzahl gewonnener Spiele)
2. **Kugeldifferenz** (gewonnene minus verlorene Kugelpunkte)
3. **Direktvergleich** bei Punktgleichheit

## Menü-Workflow

| Menüpunkt | Beschreibung |
|---|---|
| Start | Neues Turnier anlegen (neue Meldeliste erstellen) |
| Spielsystem-Beschreibung | Kurzbeschreibung der Liga-Regeln anzeigen |
| Meldeliste aktualisieren | Teamliste bearbeiten |
| Spielplan | Spielplan generieren |
| Rangliste | Rangliste generieren |
| Rangliste sortieren | Rangliste sortieren |
| Terminliste nach Teilnehmer | Terminliste pro Teilnehmer erzeugen |
| Direktvergleich | Direktvergleich anzeigen |

## Bedienung in der Praxis

1. **Start** ausführen und die Liga-Meldeliste erstellen.
2. Teams eintragen. Teamname und optional Verein/Lizenzdaten werden aus der Meldeliste in Spielplan und Rangliste übernommen.
3. **Meldeliste aktualisieren** ausführen, wenn Teams ergänzt, gelöscht oder sortiert wurden.
4. **Spielplan** generieren. Der Rundenspielplan wird vollständig vorab erstellt.
5. Ergebnisse in den Spielplan eintragen.
6. **Rangliste** berechnen und anschließend bei Bedarf **Rangliste sortieren** ausführen.
7. Bei Gleichständen den **Direktvergleich** öffnen.
8. Zum Veröffentlichen PétTurnMngr → **Export** → **Export in Verzeichnis** bzw. **FTP/SFTP hochladen** ausführen (allgemeiner Export-Menüpunkt, nicht Liga-spezifisch).

Der Spielplan sollte nach Turnierbeginn nicht mehr neu erzeugt werden, wenn bereits Ergebnisse eingetragen wurden.

## Konfiguration

| Option | Typ | Standard | Beschreibung |
|---|---|---|---|
| Gruppenname | Text | (leer) | Gruppen-/Liganame |
| Download URL | Text | (leer) | Basis-URL für Downloads |
| Freispiel Punkte + | Integer | 13 | Konfigurationsoption für ein Freilos (in der Liga-Rangliste derzeit ohne erkennbare Auswirkung) |
| Freispiel Punkte - | Integer | 7 | Konfigurationsoption für ein Freilos (in der Liga-Rangliste derzeit ohne erkennbare Auswirkung) |
| Kopfzeile Links | Text | (leer) | Linker Kopfzeilentext |
| Kopfzeile Mitte | Text | (leer) | Mittlerer Kopfzeilentext |
| Kopfzeile Rechts | Text | (leer) | Rechter Kopfzeilentext |
| Spielplan Hintergrund Gerade/Ungerade | Farbe | Standardfarben | Zeilenfarben im Spielplan |
| Spielplan Header | Farbe | Standardfarbe | Kopfzeilenfarbe im Spielplan |

Zusätzlich stehen die allgemeinen Meldelisten-, Ranglisten-, Fußzeilen- und Tab-Farben aus [Konfiguration](Konfiguration) zur Verfügung.

## Export

Die Liga-Rangliste kann über den allgemeinen Export-Menüpunkt (PétTurnMngr → Export) als HTML und PDF exportiert werden. Die exportierten Dateien enthalten:

- Gruppenname und Logo (sofern konfiguriert)
- Vollständige Rangliste mit allen Ergebnissen
- Direktvergleichs-Tabelle
