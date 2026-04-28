# Monrad-System

> **Hinweis:** Dieses Turniersystem ist in der aktuellen Version des Petanque-Turnier-Managers noch nicht implementiert. Die Beschreibung dient als fachliche Referenz.

## Grundkonzept

Das Monrad-System ist ein nicht-ausscheidendes Rundensystem aus dem Schachsport Skandinaviens. Es ist eng verwandt mit dem [Schweizer System](Schweizer-System), verwendet jedoch eine **streng lineare Paarung** statt Scoregruppen.

Wesentliche Merkmale:
- Alle Teams spielen alle Runden
- Paarung nach Ranglistenplatz: 1 vs 2, 3 vs 4, 5 vs 6 …
- Rematches werden **vermieden** (aber akzeptiert wenn unvermeidbar)
- Einfacherer Algorithmus als Schweizer System

## Unterschiede zu verwandten Systemen

| Merkmal | Monrad | Schweizer | Dänisch |
|---|---|---|---|
| Paarungen | 1 vs 2, 3 vs 4 | Scoregruppen | 1 vs 2, 3 vs 4 |
| Rematches | vermeiden | verboten | erlaubt |
| Algorithmus | einfach | komplex | sehr einfach |
| Fairness | gut | sehr hoch | mittel |

Monrad = **Mischung aus Schweizer (keine Rematches) und Dänisch (lineare Paarung)**.

## Paarungslogik

**Runde 1:** Zufällige Auslosung oder Setzliste (obere vs. untere Hälfte).

**Ab Runde 2:**
1. Rangliste sortieren nach: Siege → Startnummer (bei Gleichstand)
2. Paarung: Rang 1 vs 2, Rang 3 vs 4, usw.
3. Falls eine Paarung ein Rematch wäre: nächstmögliche Alternative wählen

## Auswertungskriterien

1. **Siege**
2. **Punktedifferenz**
3. Optional: Buchholz / Feinbuchholz

## Empfohlene Rundenanzahl

| Teams | Runden |
|---|---|
| bis 16 | 4 |
| 17–32 | 5 |
| 33–64 | 6 |

## Menü-Workflow

| Menüpunkt | Beschreibung |
|---|---|
| Start | Neues Turnier anlegen |
| Neue Meldeliste | Meldeliste anlegen |
| Neue Spielrunde | Nächste Runde generieren |
| Rangliste | Rangliste erstellen |
