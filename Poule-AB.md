# Poule-A/B-System

## Grundkonzept

Das Poule-A/B-System kombiniert eine strukturierte Vorrunde in Poules mit einem anschließenden A- und B-K.O.-Turnier. Es ist das Standardformat vieler Pétanque-Meisterschaften und regionaler Wettbewerbe.

- Standard-Poule: **4 Teams** (bei ungerader Gesamtzahl auch 3er-Poules)
- Mindestens 2–3 Spiele pro Team in der Vorrunde
- Klare Trennung in A- und B-Feld nach der Vorrunde
- Wiederbegegnungen in der Vorrunde werden vermieden

## Ablauf der Vorrunde (Double-Elimination-Light)

Jede 4er-Poule spielt nach folgendem Muster:

| Runde | Spiel | Ergebnis |
|---|---|---|
| Runde 1 | Team 1 vs Team 2 (Spiel A), Team 3 vs Team 4 (Spiel B) | — |
| Runde 2 | Siegerspiel (A-Sieger vs B-Sieger), Verliererspiel (A-Verlierer vs B-Verlierer) | Platz 1 → A-Turnier |
| Runde 3 | Barrage (Verlierer Siegerspiel vs Gewinner Verliererspiel) | Platz 2 → A / Platz 3 → B |

**Endergebnis pro Poule:**

| Platz | Bilanz | K.O.-Turnier |
|---|---|---|
| 1 | 2:0 | A-Turnier |
| 2 | 2:1 | A-Turnier |
| 3 | 1:2 | B-Turnier |
| 4 | 0:2 | B-Turnier |

## 3er-Poule (Sonderfall)

Bei ungerader Teamzahl entstehen 3er-Poules (Jeder gegen Jeden, 3 Spiele):

- Platz 1 und 2 → A-Turnier
- Platz 3 → B-Turnier

Tie-Break: Siege → Punktdifferenz → Direktvergleich

## Cadrage (Zwischenrunde)

Wenn ein K.O.-Feld keine Zweierpotenz ergibt, wird eine Cadrage gespielt:

```
Ziel       = größte Zweierpotenz ≤ Teamanzahl
Differenz  = Teamanzahl − Ziel
Cadrage    = 2 × Differenz Teams spielen eine Ausscheidungsrunde
```

## Menü-Workflow

| Menüpunkt | Beschreibung |
|---|---|
| Start (neues Turnier) | Neues Turnier anlegen |
| Spielsystem-Beschreibung | Kurzbeschreibung der Poule-A/B-Regeln anzeigen |
| Meldeliste Aktualisieren | Einträge bearbeiten |
| Teilnehmer | Teilnehmerliste anzeigen |
| Checkin Liste | Check-in-Liste verwalten |
| Vorrunde erstellen | Poule-Vorrunde generieren |
| Poule Spielpläne erstellen | Spielpläne für alle Poules erstellen |
| Rangliste Vorrunde | Rangliste nach der Vorrunde erstellen |
| KO-Runden erstellen | A/B-K.O.-Bäume aufstellen |

## Bedienung in der Praxis

1. **Start (neues Turnier)** ausführen und Teams erfassen.
2. **Meldeliste Aktualisieren** ausführen, wenn Teams geändert wurden.
3. **Vorrunde erstellen** erzeugt die Poule-Zuordnung.
4. **Poule Spielpläne erstellen** erzeugt die Spiele je Poule.
5. Vorrundenergebnisse in den Poule-Spielplänen eintragen.
6. **Rangliste Vorrunde** berechnen. Sie entscheidet, welche Teams in A oder B weiterspielen.
7. **KO-Runden erstellen** erzeugt die A/B-K.O.-Bäume inklusive Cadrage, falls nötig.

Die K.O.-Runden sollten erst erstellt werden, wenn alle Vorrundenergebnisse vollständig sind.

## Konfiguration

| Option | Typ | Standard | Beschreibung |
|---|---|---|---|
| Meldeliste Formation | Auswahl | TRIPLETTE | TETE / DOUBLETTE / TRIPLETTE |
| Meldeliste Teamname | Auswahl | J | Teamnamen in der Meldeliste anzeigen |
| Meldeliste Vereinsname | Auswahl | N | Vereinsnamen in der Meldeliste anzeigen |
| Spielplan Bahnspalte | Auswahl | N | Leere Bahnspalte im Poule-Spielplan anzeigen |
| Check-in-Liste Sortierung | Auswahl | Name | Sortierung der Check-in-Liste |
| Teilnehmerliste Sortierung | Auswahl | Name | Sortierung der Teilnehmerliste |
| Tab-Farbe Poule-Vorrunde | Farbe | Systemfarbe | Tabellenreiter der Poule-Vorrunde |
| Tab-Farbe Poule-Vorrunden-Rangliste | Farbe | Systemfarbe | Tabellenreiter der Vorrunden-Rangliste |
| Turnierbaum Farben | Farbe | Standardfarben | Farben der späteren A/B-K.O.-Bäume |
