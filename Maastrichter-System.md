# Maastrichter System

## Grundkonzept

Das Maastrichter System kombiniert eine **Schweizer Vorrunde** (3 Runden) mit einer anschließenden **Aufteilung in leistungsbasierte K.O.-Felder** (A, B, C, D). Es eignet sich für mittelgroße bis große Turniere und erzeugt faire Leistungsgruppen.

Ablauf:
1. Vorrunde: 3 Schweizer Runden
2. Aufteilung nach Siegen:
   - 3 Siege → A-Turnier
   - 2 Siege → B-Turnier
   - 1 Sieg → C-Turnier
   - 0 Siege → D-Turnier
3. K.O.-Phase in jedem Feld (mit Cadrage falls nötig)

## Schweizer Vorrunde

Die Paarungsregeln der Vorrunde folgen dem [Schweizer System](Schweizer-System).

Score-Pyramide nach 3 Runden (typisch):

| Siege | Anzahl Teams | → Feld |
|---|---|---|
| 3:0 | 1–2 | A |
| 2:1 | 3–6 | B |
| 1:2 | 3–6 | C |
| 0:3 | 1–2 | D |

## Aufteilung in A/B/C/D

**Standard (Viertel-Aufteilung):** Die Gesamtrangliste wird von oben nach unten in vier gleich große Gruppen aufgeteilt. Entscheidend ist die Ranglistenposition, nicht allein die Siegbilanz.

**Alternative bei großen Feldern:** Strikte Aufteilung nach Sieganzahl (3:0 → A, 2:1 → B usw.). Falls Felder ungerade sind, wird per Cadrage ausgeglichen.

## Cadrage-Berechnung

```
Ziel      = größte Zweierpotenz ≤ Feldgröße
Differenz = Feldgröße − Ziel
Cadrage   = 2 × Differenz Teams spielen Ausscheidungsrunde
```

## Empfohlene Teilnehmerzahl

12–60 Teams. Optimal bei ca. 20–40 Teams.

## Menü-Workflow

| Menüpunkt | Beschreibung |
|---|---|
| Start | Neues Turnier anlegen |
| Neue Meldeliste | Meldeliste anlegen |
| Neue Spielrunde | Schweizer Runde generieren |
| ABCD-KO-Phase | K.O.-Felder aufstellen und spielen |
| Rangliste | Gesamtrangliste erstellen |
