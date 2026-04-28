# Dänisches System

> **Hinweis:** Dieses Turniersystem ist in der aktuellen Version des Petanque-Turnier-Managers noch nicht implementiert. Die Beschreibung dient als fachliche Referenz.

## Grundkonzept

Das Dänische System ist ein Rundensystem ohne Ausscheiden. Es ähnelt dem [Schweizer System](Schweizer-System), unterscheidet sich jedoch in einem wesentlichen Punkt: **Rematches (Wiederbegegnungen) sind erlaubt**.

Wesentliche Merkmale:
- Runde 1: freie Auslosung
- Ab Runde 2: Paarung nach Ranglistenplatz (1 vs 2, 3 vs 4, 5 vs 6 …)
- Rematches werden **nicht** verhindert
- Alle Teams spielen alle Runden

## Paarungslogik

Nach jeder Runde wird die Rangliste aktualisiert und die nächste Runde direkt nach Platzierung gepaart:

| Platz | Gegner |
|---|---|
| 1 | 2 |
| 3 | 4 |
| 5 | 6 |
| … | … |

## Rangliste & Feinwertung

Sortierung nach:
1. **Siege**
2. **Punktedifferenz**
3. Optional: Buchholz, Feinbuchholz oder Schochzahlen (konfigurierbar)

## Freilos-Regeln

Bei ungerader Teamzahl:
- Runde 1: Freilos an zufälliges Team
- Ab Runde 2: Freilos an das schwächste Team der Tabelle
- Kein Team erhält zwei Freilose, solange es Alternativen gibt
- Freilos wird als Sieg **13:7** gewertet; BHZ/FBHZ = 0

## Empfohlene Rundenanzahl

| Teams | Runden |
|---|---|
| bis 16 | 4 |
| bis 32 | 5 |
| bis 64 | 6 |
| bis 128 | 7 |

## Unterschied zum Schweizer System

| Merkmal | Dänisches System | Schweizer System |
|---|---|---|
| Rematches | erlaubt | verboten |
| Paarungsalgorithmus | sehr einfach | komplex |
| Fairness | mittel | sehr hoch |

## Menü-Workflow

| Menüpunkt | Beschreibung |
|---|---|
| Start | Neues Turnier anlegen |
| Neue Meldeliste | Meldeliste anlegen |
| Neue Spielrunde | Nächste Runde generieren |
| Rangliste | Rangliste erstellen |
