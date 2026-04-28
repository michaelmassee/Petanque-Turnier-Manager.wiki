# Maastrichter System

## Grundkonzept

Das Maastrichter System kombiniert eine **Schweizer Vorrunde** (3 Runden) mit einer anschließenden **Aufteilung in leistungsbasierte K.O.-Felder**. Es eignet sich für mittelgroße bis große Turniere.

Ablauf:
1. Vorrunde: 3 Schweizer Runden (Paarung nach [Schweizer System](Schweizer-System)-Regeln)
2. Aufteilung in Finalfelder (A, B, C, D …) nach Gesamtrangliste
3. K.O.-Phase in jedem Feld (mit Cadrage falls nötig)

## Finalgruppen-Einteilung (Implementierung)

> **Hinweis:** Die Software teilt die Teams **gleichmäßig** aus der Gesamtrangliste auf — nicht strikt nach Sieganzahl. Teams werden nach Schweizer-Kriterien (Siege → BHZ → FBHZ → Differenz) gesamtsortiert und dann gleichmäßig in Gruppen aufgeteilt (max. Gruppengröße als Parameter).
>
> Das bedeutet: Teams mit unterschiedlicher Sieganzahl können in derselben Finalgruppe landen.

Die klassische Spezifikation (3 Siege → A, 2 Siege → B, 1 Sieg → C, 0 Siege → D) wird damit nicht exakt umgesetzt.

## Cadrage-Berechnung

```
Ziel      = größte Zweierpotenz ≤ Feldgröße
Differenz = Feldgröße − Ziel
Cadrage   = 2 × Differenz Teams spielen Ausscheidungsrunde
```

## Menü-Workflow

| Menüpunkt | Beschreibung |
|---|---|
| Start (neues Turnier) | Neue Meldeliste erstellen |
| Meldeliste Aktualisieren | Teamliste bearbeiten |
| Neue Vorrunde | Nächste Schweizer Vorrunde generieren |
| Vorrunde neu auslosen | Aktuelle Vorrunde neu auslosen |
| Vorrunden-Rangliste | Rangliste nach der Vorrunde erstellen |
| Finalrunden erstellen | K.O.-Felder (A/B/C/D) aufstellen |
| Teilnehmerliste | Teilnehmerliste anzeigen |

## Konfiguration

| Option | Typ | Beschreibung |
|---|---|---|
| Meldeliste Formation | Auswahl | TETE / DOUBLETTE / TRIPLETTE |
| Spielplan Team Anzeige | Auswahl | NR=Nummer, NAME=Name |
| Spielrunde Spielbahn | Auswahl | X=keine, L=leer, N=nummeriert, R=zufällig |
| Schweizer Ranking Modus | Auswahl | Mit Buchholz / Ohne Buchholz |
| KO Gruppen-Größe | Ganzzahl | Maximale Teamanzahl pro Finalfeld |
