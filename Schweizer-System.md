# Schweizer System

## Grundkonzept

Beim Schweizer System spielen feste Teams gegeneinander. Die Paarungen werden nach dem aktuellen Ranglistenstand berechnet: Gleichstarke Teams spielen gegeneinander.

- Mindestanzahl: **6 Teams**
- Keine Ausscheidung – alle Teams spielen alle Runden
- Runde 1: Auslosung (unter Berücksichtigung von Setzpositionen)
- Ab Runde 2: Sieger gegen Sieger, Verlierer gegen Verlierer

## Auswertungskriterien

Die Rangliste wird nach folgenden Kriterien sortiert (in dieser Reihenfolge):

1. **Siege** (Anzahl gewonnener Spiele)
2. **Buchholz** (Summe der Siege der Gegner)
3. **Feinbuchholz** (Summe der Buchholz-Werte der Gegner)
4. **Punktedifferenz** (Kugelpunkte: gewonnene minus verlorene Punkte)
5. **Direktvergleich** (Ergebnis aus dem direkten Aufeinandertreffen)
6. **Los** (bei vollständiger Gleichheit)

### Variante „Ohne Buchholz"

In dieser Variante werden Buchholz und Feinbuchholz übersprungen:

1. Siege
2. Punktedifferenz
3. Punkte+ (Gesamtzahl gewonnener Kugelpunkte)

## Menü-Workflow

| Menüpunkt | Beschreibung |
|---|---|
| Start | Neues Turnier anlegen |
| Neue Meldeliste | Meldeliste anlegen |
| Meldeliste aktualisieren | Einträge bearbeiten |
| Neue Spielrunde | Nächste Runde generieren (Paarungen berechnen) |
| Spielrunde neu auslosen | Aktuelle Runde neu auslosen |
| Rangliste | Rangliste generieren |
| Rangliste sortieren | Rangliste sortieren |

## Konfiguration

| Option | Typ | Standard | Beschreibung |
|---|---|---|---|
| Meldeliste Formation | Auswahl | TRIPLETTE | TETE / DOUBLETTE / TRIPLETTE |
| Meldeliste Teamname | Auswahl | J | J=Ja, N=Nein |
| Meldeliste Vereinsname | Auswahl | N | J=Ja, N=Nein |
| Spielplan Team Anzeige | Auswahl | NR | NR=Nummer, NAME=Name |
| Spielrunde Spielbahn | Auswahl | X | X=keine, L=leer, N=nummeriert, R=zufällig |
| Schweizer Ranking Modus | Auswahl | — | Mit Buchholz / Ohne Buchholz |

## Paarungsregeln

- Ein Team darf im gesamten Turnier **nicht zweimal gegen dasselbe Team** spielen
- Falls keine perfekte Paarung möglich ist, wird das Team mit der niedrigsten Priorität ein zweites Mal gepaart
- Freilose werden vergeben, wenn eine ungerade Anzahl von Teams vorliegt (das Team mit der schlechtesten Ranglistenposition bekommt das Freilos)
