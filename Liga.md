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
| Meldeliste aktualisieren | Teamliste bearbeiten |
| Spielplan | Spielplan generieren |
| Rangliste | Rangliste generieren |
| Rangliste sortieren | Rangliste sortieren |
| Direktvergleich | Direktvergleich anzeigen |
| Export PDF und HTML | Rangliste als PDF und HTML exportieren |

## Konfiguration

| Option | Typ | Standard | Beschreibung |
|---|---|---|---|
| Gruppenname | Text | (leer) | Gruppen-/Liganame |
| Liga-Logo URL | Text | (leer) | URL zum Logo-Bild (für Export) |
| Download URL | Text | (leer) | Basis-URL für Downloads |
| Kopfzeile Links | Text | (leer) | Linker Kopfzeilentext |
| Kopfzeile Mitte | Text | (leer) | Mittlerer Kopfzeilentext |
| Kopfzeile Rechts | Text | (leer) | Rechter Kopfzeilentext |

## Export

Die Liga-Rangliste kann als HTML und PDF exportiert werden. Die exportierten Dateien enthalten:

- Gruppenname und Logo (sofern konfiguriert)
- Vollständige Rangliste mit allen Ergebnissen
- Direktvergleichs-Tabelle
